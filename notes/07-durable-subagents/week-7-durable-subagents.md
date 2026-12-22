# Week 7 最终复习总结：Durable Harness 与 Multi-Agent 协作

Week 1–6 学习了一个 Agent 怎样接收输入、准备上下文、请求模型、执行工具，并不断根据结果继续工作。Week 7 将学习视角扩展到多个 Agent 怎样协作：主从 Conversation 怎样建立关系、主 Agent 怎样分配任务、子 Agent 怎样独立工作、结果怎样回传，以及任务怎样等待、取消和恢复。

## 1. Week 7 在前六周运行链路中的位置

```text
启动与装配 Agent、AgentSession（Week 1）
  → 【Week 7】Harness 管理多个 Conversation、Task 和 Storage
  → 用户输入与会话上下文（Week 3、5）
  → 【Week 7】Conversation 接收输入，持久化提交并处理排队
  → Agent Loop（Week 2）
  → 【Week 7】通过 GenerationTask 保存生成进度，由 Scheduler 调度
  → pi-ai → Provider → 模型服务商（Week 6）
  → 模型决定是否调用工具
  → 工具校验、Hook 和执行（Week 4）
  → 【Week 7】通过 ToolTask 记录独立的工具工作与执行进度
      ├─ 普通工具：执行并返回结果
      └─ Subagent 工具：安排子 Agent，并通过前台或后台方式回传回答
  → 保存工具结果、继续请求模型或结束当前运行（Week 2、3、5）
  → 【Week 7】通过任务状态、所有权及 checkpoint 管理等待、取消和恢复
```

这是两套运行机制的对应关系。当前 Pi CLI 使用 `pi-agent-core` 执行 Agent Loop；`pi-durable` 通过 GenerationTask 和 ToolTask 实现可持久化的生成与工具循环，两者都使用 `pi-ai` 连接模型服务商。Durable 的 Subagent 协作是在工具和扩展中实现的模式。

## 2. 主 Agent 接收任务，建立可调度的工作

假设用户要求修改登录功能，并让子 Agent 检查测试：

```text
主 Conversation.submit()
  → 检查 requestId、输入内容和会话忙碌情况
  → 输入可以开始处理时，保存用户 Entry 并创建 GenerationTask
  → commit 保存任务记录和 LiveDoc 中的当前运行信息
  → Scheduler 收到提交变化，检查并启动任务
  → prepare → request → pi-ai 请求模型
  → 模型决定调用 read 和 subagent 工具
  → 创建 ToolTask，GenerationTask 保存等待状态
```

Conversation 是输入提交和对话记录的范围，Agent 根据配置处理任务，Harness 管理整个运行环境。忙碌时接受的输入先进入 InboxDoc，在合适的运行边界成为 Entry。稳定的 requestId 用于避免重复提交。

例如主 GenerationTask 等待 read 和 subagent 两个工具任务，每个任务都有自己的 ID、status 和 checkpoint。工具阶段先找回模型的工具调用及参数，准备和校验参数，经过 Hook，再保存 execute checkpoint 后执行工具。串行回合中，尚未创建 ToolTask 的调用 ID 保存在本轮 checkpoint 的 pending 中。

## 3. 主从 Conversation 怎样建立关系、分配任务和传递结果

### 前台：主 Agent 等待子 Agent 的回答

```text
主模型调用 subagent
  → 工具在自己的 ToolTask 中查找已有子 Conversation
  → 没有则创建，并初始复制主会话 Agent 配置，按需调整工具和扩展
  → 将子 Conversation 的 ownership 指向当前 ToolTask
  → 通过子 Conversation.submit() 提交任务并等待
  → 子 Agent 请求模型、执行工具、继续请求模型
  → 子 Agent 回答保存为自己的 assistant Entry
  → 工具通过 settled.answer 的 Entry ID 读取回答
  → 作为工具结果返回主 Conversation
  → 主 Agent 继续处理
```

```text
主 Conversation
  └─ GenerationTask
       └─ subagent ToolTask
            └─ 子 Conversation
                 └─ 子 GenerationTask / ToolTask
```

主生成任务等待工具，工具等待子 Agent。初始配置可以复制，子会话自己保存对话记录和任务进度。

### 后台：主 Agent 继续，Reporter 负责回报

后台示例由主模型选择 subagent 工具的 action。工具执行时读取主 Conversation 的 Subagents 名册，例如 reader 对应子 Conversation 300。名册负责按名字定位子会话，ownership 则记录会话归谁拥有。

```text
spawn：名称不存在 → 创建后台 Anchor → 创建由 Anchor 拥有的子 Conversation
      → 配置子 Agent → 写入名册 → 创建后台 Reporter
send：名称存在 → 复用子 Conversation → 为这条消息创建新的 Reporter
stop：取消对应子 Conversation 的当前工作
status：读取子 Conversation 的 LiveDoc，检查是否有 run
```

spawn 名称已存在或 send 名称不存在时返回提示。工具返回启动、发送、停止或状态反馈，Pi 将它保存为主会话的工具结果；成功的 spawn 和 send 安排 Reporter，无需等待子 Agent 的最终回答。

```text
主 Conversation
  ├─ GenerationTask
  │    └─ subagent ToolTask
  ├─ Anchor（background: true）
  │    └─ reader 子 Conversation
  │         └─ 子 Agent 的 Tasks
  └─ Reporter（background: true）
```

Anchor 提供后台所有权边界，自身很快完成。给已有子 Agent 发新消息时可以复用原来的 Anchor 和子 Conversation。Reporter 是处理一次消息的任务：

```text
Reporter：deliver
  → 向子 Conversation 提交任务并等待
  → 取得 settled，根据 settled.answer 读取回答 Entry
  → 检查回答是否已记录，整理报告并保存 report checkpoint
  → Reporter：report
  → 有报告则 main.submit() 提交给主 Conversation
  → 主会话忙时按 followUp 处理
  → commit 保存 Reporter 为 completed
```

无报告时跳过 main.submit()，正常走到最后同样保存 completed。main.submit() 提交的是报告内容，runtime.commit() 保存 Reporter 的任务状态。后台 Reporter 与主工具的实际执行时间可能交错；主工具可以在子 Agent 给出最终回答之前返回。

## 4. 处理工具回合，继续原来的任务

```text
ToolTask 执行结束
  → 整理输出与诊断信息，经过 afterTool Hook 和输出限制处理
  → commit 写入 tool-result Entry 并保存任务结束结果
  → Scheduler 收到任务变化，检查等待中的 GenerationTask
  → 等待条件满足，从 tools 阶段继续
  → 决定结束当前运行或创建新的 GenerationTask 再次请求模型
```

Entry 保存模型后续需要的消息和工具输出，outcome 保存任务结束结果及可能的关联 Entry ID，LiveDoc 保存会话当前运行状态。普通继续路径下，新 GenerationTask 读取 Conversation 的上下文，继续处理原来的输入。terminate、handoff 或选中的 reset 会影响继续和结束的选择，本周已了解其主要分支。

## 5. 父子任务怎样等待、取消和恢复

以 Checkout 创建多个 Payment 子任务为例，父任务创建子任务时同时保存自己的 waiting 状态、等待列表和 decide checkpoint。每个 Payment 有自己的状态与 checkpoint。全部子任务结束后，Checkout 读取 outcome 判断结账结果。

```text
全部支付 completed → Checkout 保存 completed
某个支付失败且使用 failFast → 取消其他尚未结束的支付
  → 等待子任务结束 → Checkout 保存 failed
用户主动取消 Checkout → 取消尚未结束的普通子任务
  → 被取消的支付清理自己的模拟扣款 → Checkout 保存 aborted
```

已经 completed 的支付不会通过这次取消重新执行 abort。如果业务要求退款，需要另外设计补偿流程。取消可以沿所有权向下传播；后台边界默认挡住主会话的普通取消和空闲等待。Conversation.abort() 可以显式传入 `{ background: true }` 跨越后台边界，影响取消发起时已有的相关后台工作。通过 stop 也可以直接取消指定子会话当前的工作。

任务执行期间使用 commit 持久化状态和进度。一次 commit 中有关联的变化一起保存，成功提交后再通知 Scheduler 和界面。重新打开 Harness 时：

```text
连接原来的数据库
  → 按状态扫描尚未结束的 Task
  → 原来 running 的任务改回 pending，保留 checkpoint
  → Scheduler 检查是否可以运行
  → 根据最后保存的 checkpoint 执行相应阶段
```

status 表示当前运行状态，checkpoint 保存当前阶段和继续需要的信息，outcome 记录任务的结束结果。Pi 恢复时实际扫描未结束的任务记录，父任务的 checkpoint 可以帮助理解等待关系，每个子任务仍有各自的进度。Reporter 用稳定 requestId 防止重复提交；内置 ToolTask 恢复 execute 阶段时，保存的 replay 和当前工具定义都为 safe 才允许重跑。

## 6. 对自己实现 Multi-Agent Coding Agent 的理解

我认为可以基于前六周学过的 pi-agent-core，作为主 Agent 和子 Agent 各自的执行引擎，再用 Week 7 的思路管理它们之间的协作。下面是未来的设计思路：

```text
主 Agent（Agent Loop）
  → 请求模型
  → 模型选择 subagent 工具
  → 建立子 Agent 的会话、上下文与所有权关系
  → 向子 Agent 分配任务
  → 子 Agent（Agent Loop）
       → 请求模型 → 执行工具 → 继续请求模型 → 得到回答
  → 前台工具返回或后台 Reporter 回报
  → 主 Agent 继续处理
```

每个 Agent 的基本执行循环仍然是前六周已经学过的逻辑。多 Agent 系统还需要维护会话关系、任务身份与执行进度、回报协议、等待和取消范围。若要求进程重启后继续，还需要明确持久化边界、恢复入口与重复执行的处理策略。Pi 当前的 Durable 实现以独立的任务阶段承载这些能力；未来复用 pi-agent-core 时，需要自行设计上述协作及持久化机制。

本周学习以逻辑主链为主。SQLite 底层事务细节、Scheduler 完整异常和迁移处理、Task Graph 内部实现以及 Durable 的特殊请求与压缩路径属于浅看或未深入内容。
