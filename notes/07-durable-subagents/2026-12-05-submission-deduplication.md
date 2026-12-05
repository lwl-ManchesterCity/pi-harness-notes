# 2026-12-05：输入提交去重

## 今天的目标

沿 `admitSubmission()` 继续追踪输入怎样被接收。

## requestId 去重

调用者可以为输入提供 `requestId`。Pi 用会话 ID 和请求 ID 在当前 storage 中查找已有提交；使用 SQLite storage 时查询 SQLite 数据库。

```text
检查 requestId
  ├─ 找到旧提交 → 类型一致：返回旧提交的 ID，函数结束
  │              类型不一致：报错
  └─ 没找到旧提交，或没有提供 requestId → 继续处理新提交
```

例如，调用者重试同一个会话中的 `requestId: "read-001"` 时，Pi 可以复用已接收的提交，避免再次创建。`return existing.id` 结束函数，因此不会进入后面的新提交处理。

## 仅用于显示的 write

`input` 是交给 Agent 处理的输入；`write` 写入一条 Entry，其中有些 Entry 只供应用读取和显示，不改变模型看到的内容。

例如，`{ type: "write", entry: { kind: "app.notice", data: { text: "Worker 已启动" } } }` 可以作为界面提示。`isDisplayOnly()` 判断 Entry 是否没有 `model`、`head` 和 `edits` 三个字段：都未提供时，这条记录不添加模型消息，也不改变模型上下文的起点或内容。

在 `admitSubmission()` 中，仅显示的 write 还需满足没有排队的 reset，才会直接追加记录；普通 `input` 不进入该分支。

## 判断会话是否忙碌

Pi 接收新输入时，新输入对应的 Agent 工作还没有开始。这里读取会话的 `LiveDoc`，通过 `live.run` 是否存在判断会话中是否已有运行中的工作。

```text
新输入到达
  → 检查会话是否正在处理之前的输入
  → 根据忙碌状态和选项安排或拒绝新输入
  → 被接收的输入通过 storage 提交
  → 后续 Agent 才处理这条输入
```

例如 Agent 正在处理“修改登录功能”时，又收到“检查测试”，此时会话是忙碌的。这个判断不是决定是否保存所有事件；它为后续处理新输入的分支提供条件。它也发生在之前学过的 `Agent → pi-ai → 服务商` 模型请求链路之前。

当输入明确设置 `whenBusy: "reject"` 且会话忙碌时，Pi 抛出 `ConversationBusy` 并拒绝输入；这是可选规则。未设置该选项时不会由这一分支拒绝，忙碌输入进入后续排队处理。

日常 Pi CLI 使用 `AgentSession → pi-agent-core`；本周的 `pi-durable` 是另一套 Harness，把任务状态、等待和所有权持久化。两者都可以调用模型和工具，但不能直接把 durable 的 `whenBusy` 规则当作 CLI 的实现。此处的 `busy` 是会话是否有运行中的工作，不是某个子任务的状态。

## 队列、Entry 与子 Agent 回传

会话忙碌且输入未被拒绝时，Pi 创建 `queued` 提交记录，将内容放入会话的 `pi.inbox`，返回带提交 ID 的句柄。句柄可用于查询状态或等待结果；返回句柄不表示输入已处理完。

之后 `applyBoundary()` 在合适的时机选取排队输入，调用 `appendInput()` 把内容追加为目标 Conversation 的 Entry，并把提交 ID 与 Entry ID 关联。排队输入被撤回或取消时可能不会成为 Entry。

**假设例子**：子 Agent 的回答先属于子 Conversation。要让主 Agent 知道，需要回传代码读取回答，并向主 Conversation 提交；主会话再按自己的状态接收或安排。后台 Reporter 的具体实现留待后续验证。

## 阅读位置

已看到 `packages/durable/src/harness/inbox.ts` 的 `applyBoundary()` 将选中的输入追加为 Entry；下次继续追踪后续状态变化。
