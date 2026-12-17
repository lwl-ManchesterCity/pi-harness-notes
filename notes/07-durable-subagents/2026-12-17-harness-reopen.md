# 2026-12-17：Harness、Conversation 与重新打开

## 三者的区别

- Agent：根据配置请求模型、使用工具并处理任务；durable 示例通过 Conversation 的 Agent 配置和任务运行链路实现。
- Conversation：对话范围，提供输入提交入口，保存输入、回答及工具结果等记录；主会话与子会话各有记录。
- Harness：管理 Conversation、Task 和调度的运行环境，通过 Storage 读取及保存数据。

```text
Harness → 主 Conversation → 主 Agent 的配置与对话
        → 子 Conversation → 子 Agent 的配置与对话
        → Storage → 保存会话、任务等数据
```

关闭 Harness 是关闭这次运行环境，并不等于删除数据库；重新打开时连接原数据库，才能找回先前保存的记录。

## 后台示例模拟重启

```text
提交任务 → 等待新的 Reporter 被创建 → 关闭 Harness
  → 调用 open() 连接原来的 session.sqlite → 重新监听主会话
  → settle() 等待示例中的 Reporter 结束，再等待主会话空闲
```

示例的 directory 只创建一次，前后 open() 使用相同的数据库路径。代码在同一进程中关闭并重新打开 Harness，用于模拟重启；新的 Reporter 被创建不代表关闭时必然处在某个固定阶段。Reporter 具体从哪个 checkpoint 继续，需要再追踪恢复代码。

## 恢复时的任务状态和 checkpoint

重新打开时，调度器按状态扫描存储中尚未结束的任务，包括 pending、running、waiting 和 completing；不需要手动指定任务 ID。对其中 running 的记录，将 status 改为 pending，并保留原来的 checkpoint，后续调度时再检查是否可以运行。

**假设** Reporter 202 保存的 checkpoint 是 `{ phase: "report", report: "测试通过" }`：

```text
关闭前记录：status running，checkpoint 为 report 和报告内容
重新打开：  status 改为 pending，checkpoint 原样保留
后续调度：  条件满足时按保存的 report 阶段继续
```

status 表示任务的运行状态，checkpoint 保存任务的阶段及进度。Reporter 最后保存的阶段也可能是 deliver，而非 report；恢复从最后成功保存的 checkpoint 出发，不保证从中断时的代码行继续。waiting 等其他状态有各自处理，不能一概认为都会立即运行。

### 恢复逻辑简要总结

```text
创建 Reporter 并提交子任务 → 运行期间 commit 保存任务状态和 checkpoint
  → 环境关闭或程序退出 → 再次打开并连接原数据库
  → 找到未结束的任务 → 依据已保存的 checkpoint 和调度条件继续
  → Reporter 在需要时回报主 Conversation
```

设计多 Agent 系统时要保存任务记录和进度，并处理恢复时可能重复的操作。Reporter 用稳定 requestId 防止重复提交；工具是否能安全重跑还需要检查 replay 策略。最终从哪一阶段继续取决于最后成功保存的 checkpoint。

## 父子 Task 的状态与进度

24-child-tasks 示例中，Checkout 为每张卡创建 Payment 子任务，在一次 commit 中保存子任务及父任务的等待状态。假设任务编号如下：

```text
Checkout 100：status waiting，checkpoint 为 decide 与子任务 ID [101, 102]
  ├─ Payment 101：有自己独立的 status 和 checkpoint
  └─ Payment 102：有自己独立的 status 和 checkpoint
```

父任务的 status 表示当前在等待，checkpoint 指明之后进入 decide 并记录需要读取的支付任务；每个子任务自己的记录表示它自身的状态和进度。Payment 定义的 initial 提供初始 checkpoint，Pi 创建任务时使用。各任务的 commit 按任务记录保存，不会混为一条。

按父任务往下查看子任务是一种理解链路的方式，但 Pi 重新打开时实际按状态扫描未结束任务，不只是从父任务 checkpoint 一层层往下查。父任务等待的子任务都结束后，再读取 outcome 判断是否全部成功；结束可能是 completed、failed 或 aborted，不能等同于成功。本示例的 Checkout 已正常完成后，不需要再为了继续这次结账而检查子任务。

### 子任务失败与主动取消

```text
支付子任务失败 → failFast 取消其他尚未结束的支付 → 等它们结束
  → Checkout 判断结果 → 保存 terminal + failed（payment failed）

主动取消 Checkout → 取消它拥有的尚未结束支付 → 等它们结束
  → Checkout 执行 abort → 保存 terminal + aborted
```

支付任务被取消时，示例的 abort 会清理它已经产生的模拟扣款，再保存 aborted；已经 completed 的支付任务不通过这次取消重新执行 abort。上述结果针对 Checkout 示例，父任务的失败处理由其定义的逻辑决定。
