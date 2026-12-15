# 2026-12-15：子会话提交与 Agent 处理

## 子会话的查找与输入去重

前台 subagent 示例中，`api.taskId` 是当前 subagent ToolTask 的 ID，不是主 Agent 的 ID。工具执行时先按该 ID 查找它拥有的子 Conversation；找到就复用，未找到就创建。中断恢复时重跑的是原 ToolTask，重新进入相同的查找逻辑。

同一个 task ID 还用来生成稳定的 `requestId`，防止重跑时重复向子 Conversation 提交任务文字。子会话查找和 submission 去重是两个不同检查。

## Conversation 与 Agent 的关系

子 Agent 是任务的处理者；Conversation 提供提交入口并保存对话记录。示例通过子 Conversation 的 `submit()` 传入 `task` 文字，再等待回答；`api.taskId` 用于标识和去重，不是子 Agent 要处理的内容。

```text
子 Conversation.submit(task)
  → Pi 接收输入并由 scheduler 调度 GenerationTask
  → GenerationTask 使用子会话的 Agent 配置请求模型
  → 模型要求调用工具时创建 ToolTask
  → ToolTask 执行工具
  → 子 Agent 回答并保存为子会话 assistant Entry
```

这是一条逻辑链路，不表示 pi-durable 在 GenerationTask 后必然启动一个独立的 pi-agent-core Agent。子会话忙时输入也可能先排队；`submit()` 不直接启动某个工具。

## 子代理工具的回答与示例模型

`handle.submit(request)` 把任务文字提交给子 Conversation，`wait()` 等待该输入的最终结果；子 Agent 在等待期间可以执行生成和工具任务。成功后用 `settled.answer` 指向的 Entry ID 读取子会话回答，工具将文字作为 `output` 返回，并在 `details.conversationId` 附带子 Conversation ID 供界面关联。工具结果由后续流程写入主 Conversation。

ID 的方向要区分：创建前按当前 **subagent ToolTask 的 `api.taskId`** 查找由它拥有的子会话，并非用主 Conversation ID；找到或创建后得到子 Conversation ID，作为 `child` 用于提交并随 details 返回。同一个 ToolTask ID 还用于生成去重 requestId。

示例在未配置 OpenAI 密钥时使用 faux provider，预设三次回复：主模型调用 subagent（找三个质数）→ 子模型回答 2、3、5 → 主模型收到工具结果后总结。这是示例预设，并非真实模型响应写死。

## ToolTask 与子 Conversation 的创建顺序

```text
主模型决定调用 subagent → Pi 创建本次调用的 ToolTask
  → ToolTask 开始执行 → 按自己的 taskId 查找它拥有的子 Conversation
      ├─ 已有：复用
      └─ 没有：创建，并指定当前 ToolTask 为所有者
```

子 Conversation 收到输入后，同样按 durable 链路创建生成任务、请求模型，并在需要时创建工具任务。这里是所有权和执行关系的嵌套：`主 Conversation → subagent ToolTask → 子 Conversation → 子 GenerationTask`，不是工具通过 `executeTool()` 直接调用另一个工具的嵌套 ToolTask。

## 展示子会话与重跑复用

假设 subagent ToolTask ID 为 201，子 Conversation ID 为 300：

```text
界面展示：工具通过 api.details 发布 conversationId 300
  → 界面从工具更新事件取出 300，监听子会话

工具重跑：用自己的 taskId 201 查询它拥有的 Conversation
  → 找到 300 则复用，避免重复创建
```

details 是示例主动发布给界面的工具详情；重跑时的复用依据是会话所有权记录，不是读取 details。示例界面的 `print()` 打印 assistant 的 `message_end` 文本和 `tool_execution_start`；`tool_execution_update` 用于发现子会话，不直接打印该更新事件。

## LiveDoc、Entry 与界面事件

- **LiveDoc（`pi.live`）**：会话当前运行状态，例如当前 run 的任务和输入、生成的 attempt 与部分消息、工具状态和运行中输出及 details、嵌套工具、压缩状态。运行状态会更新或清理，不是完整对话历史。
- **Entry**：已写入 Conversation 的记录，例如用户输入、assistant 回答、tool-result。最终回答以 assistant Entry 保存；工具结果以 tool-result Entry 保存（模型发起的工具调用）。
- **界面事件**：根据提交后的状态和记录变化产生，通知界面发生了什么；界面自行选择如何展示，不是所有内容都永久保存在事件中。

常见 durable 事件包括 `tool_execution_start`（工具名称、调用 ID、参数）、`tool_execution_update`（可包含运行输出、details、诊断）、`tool_execution_end`（工具结束和可选结果）、`message_start`、`message_update`（生成变化）、`message_end`（包含 Entry）、`run_start`/`run_end`、`inbox_update` 和 `snapshot` 等。并非每次运行都有全部事件；前台示例只打印 assistant 消息结束和工具开始，工具更新用于发现子会话。

## 前台与后台：谁选择，谁等待

前台示例中，主 GenerationTask 等待 subagent ToolTask；该工具又等待子 Agent 回答后才返回。后台示例中，工具创建后台工作后先返回，主 GenerationTask 等待的是工具调用本身，而不等待子 Agent 的最终回答；子 Agent 后续通过后台 reporter 回报。

两种方式都沿用 Task、Conversation、checkpoint 和 scheduler；开发者通过任务所有权、conversation-owned 任务的 `background` 选项和工具是否等待结果来设计边界，而非手动把 waiting 改为 running。后台是调度与等待边界，不承诺一定在独立线程或进程执行。

后台 Task 的 `background: true` 使普通 idle 等待和取消默认不跨过该边界。同一主 Conversation 可以有两类工作；若自行设计两种工具，模型可根据名称和描述选择，但必要时需要由程序约束。当前两个独立示例没有实现两种工具之间的自动选择。

## 后台子代理名册

后台示例的一个 `subagent` 工具可以按名称管理多个子代理；每个子代理有独立 Conversation。例如 reader 对应 Conversation 300，coder 对应 Conversation 301。主 Conversation 的 `Subagents` 文档保存名称到子会话信息的映射，便于之后按名称继续发送消息。工具是操作入口，Conversation 是子代理的对话范围，不是一会话对应一个不同工具。

### 新建并执行：spawn

**假设**用户说“让 reader 检查测试”，reader 还不存在，模型决定调用 `subagent`，参数为 `action: spawn`、`name: reader`、`message: 检查测试`：

```text
主模型选择 subagent 工具及参数
  → 创建并执行本次 subagent ToolTask
  → 工具查名册：reader 不存在
  → 一次 commit 中：
      ① 创建后台 Anchor Task 201，由主 Conversation 拥有
      ② 创建子 Conversation 300，由 Anchor 201 拥有
      ③ 配置子会话，并在名册记录 reader → Conversation 300
      ④ 创建后台 Reporter Task 202，由主 Conversation 拥有
  → 工具返回 Started reader，主 Agent 可以继续

Reporter 202 后续执行：
  → 向 Conversation 300 提交“检查测试”并等待回答
  → 子 Agent 处理；回答保存到子 Conversation 的 assistant Entry
  → Reporter 读取回答，把报告作为新输入提交给主 Conversation
```

工具返回和 Reporter 后续处理可能交错；关键是工具不等待子 Agent 的最终回答。Anchor 是子 Conversation 的所有者并提供后台边界；它很快结束，执行和回报这条消息的是另一个后台任务 Reporter。Anchor、Reporter 都由主 Conversation 拥有，并非 Reporter 拥有子 Conversation。

### Reporter 是双向传话的桥梁

**假设**任务是“检查测试”，reader 回答“测试通过”：

```text
Reporter 向 reader 的子 Conversation 提交“检查测试”
  → 等待子 Agent 处理
  → 子 Agent 的回答由 Pi 保存为子 Conversation 的 assistant Entry
  → Reporter 读取这条回答，整理报告
  → Reporter 把报告作为新输入提交给主 Conversation
```

要区分两种回到主 Conversation 的内容：`Started reader` 是 subagent 工具返回的启动反馈；“测试通过”是子 Agent 回答，由 Reporter 后续回报。二者执行时机可能交错，Reporter 并非只负责回传，它也负责向子会话提交任务。

#### settled 与回答 Entry ID

`submission.wait()` 返回的 `settled` 是这次输入的处理结果，不是 Entry ID。输入得到回答时，`settled.answer` 才是该回答的 Entry ID。

**假设** reader 完成后回答“测试通过”，回答的 Entry ID 为 456：

```text
reader 子 Conversation
  → assistant Entry 456：测试通过
  → Reporter 等待结束，得到 settled
  → settled.answer 为 456
  → Reporter 根据 456 读取 assistant Entry，取得“测试通过”
  → 准备报告，后续提交到主 Conversation
```

这里读的是子 Agent 的回答 Entry。如果 reader 处理中调用了 `read` 等工具，这些工具的输出是另外的 tool-result Entry，不是 `settled.answer` 指向的最终回答。若输入没有得到回答，`settled` 也可能表示未回答，不能按成功回答路径取 `answer`。

```text
主 Conversation
  ├─ subagent ToolTask：安排工作并返回
  ├─ 后台 Anchor 201
  │    └─ 子 Conversation 300：reader 的对话及其任务
  └─ 后台 Reporter 202：提交消息、等待回答、回报主会话
```

以上 ID 和消息是为了说明关系的假设；`spawn` 时如果名册已存在该名称，示例会提示使用 `send`，不会再次创建。

**假设 reader 已存在**：

```text
用户：让 reader 检查测试
  → 主 Agent 的模型决定调用 subagent 工具（例如 action: send）
  → subagent 工具代码查名册，找到 reader 的子 Conversation
  → 工具创建后台 Reporter；Reporter 向子 Conversation 提交任务
  → reader 子 Agent 处理任务
```

主模型决定调用并提供参数；实际查名册和创建 Reporter 的是 subagent 工具，提交消息的是 Reporter。若要新建 reader，需调用 `spawn`；`send` 找不到名字时返回提示，不会自动创建。
