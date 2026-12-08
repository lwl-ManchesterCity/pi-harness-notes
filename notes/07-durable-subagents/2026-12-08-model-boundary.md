# 2026-12-08：Durable 与模型调用边界

## 今天的目标

追踪 `GenerationTask` 的 `request` 阶段，区分 durable 的任务管理与 pi-ai provider 的模型请求。

## prepare 与 request

`prepare` 将模型、请求选项和 `cutoff` 等保存到 request checkpoint。`cutoff` 确定本次上下文读取的终点，不删除历史；上下文仍按 Conversation 的活动范围等规则生成。

`request` 从 checkpoint 取出这些信息，在 LiveDoc 中记录本次生成的 `attempt`，查找已注册的模型，再读取截至 cutoff 的消息。`beforeRequest` Hook 可以替换本次请求消息。`messages` 是发送内容，`options` 包含取消信号、provider 会话标识等执行设置。

## Durable、pi-ai 与 provider 的关系

```text
pi-durable 的 GenerationTask：管理任务进度，准备 model、messages、options
  → pi-ai 的模型接口和对应 provider
  → provider 准备服务商需要的请求并发送
  → 模型服务商
  → 回复经 pi-ai 返回 durable
```

Week 6 细看了 Anthropic provider 的请求准备和流式响应；Week 7 当前读的是 durable 的调用边界。durable 负责持久化任务、调度和恢复，provider 负责对接具体模型服务。两者在模型调用处通过 pi-ai 连接；不是 CLI 的 Agent Loop 一定要先经过 durable。

## 模型回复与工具任务

`streamResponse()` 返回模型回复后，`classify()` 区分工具调用和普通回答：结束原因为 `toolUse` 且回复中有工具调用时进入 `startToolRound()`；普通结束交给 `answer()`。延迟结果、错误重试等分支尚未深入。

工具回合先找出本次请求提供给模型的工具。模型调用未提供的工具时，Pi 写入 `tool_unavailable` 工具结果，不执行它。可用调用由 ToolTask 处理，并保存调用 ID、任务 ID 和状态。

**假设**模型调用两个可用工具：并行模式下这一轮可创建两个 ToolTask；串行模式下先创建第一个，后续调用先放在 `pending`，再依次创建。创建 Task 不等于立即执行，后续由 scheduler 调度。

## GenerationTask 等待工具

`startToolRound()` 为可立即启动的调用创建 ToolTask 后，在同一次 commit 中将 GenerationTask 设为 `waiting`，同时保存 `phase: "tools"` checkpoint。`on: tools` 是等待的任务 ID，`policy: "allSettled"` 表示等这些任务全部结束（不要求全部成功）。

```text
创建 ToolTask → 保存 waiting 和 tools checkpoint
  → scheduler 运行工具任务 → 等待工具结束 → 从 tools 阶段继续
```

checkpoint 在等待工具结果之前保存，因此进程中断后可以恢复等待状态。串行模式下尚未创建任务的调用保存在 checkpoint 的 `pending` 中。

### inbox 与工具 pending 的区别

Conversation 的 `inbox` 存放排队的提交，例如等待 Agent 处理的用户输入；也可以包含等待放入会话的 write。`GenerationTask` 的 `tools` checkpoint 中的 `pending` 则存放本轮串行工具调用中尚未创建 ToolTask 的调用 ID，两者不是同一个队列。

**假设例子**：用户输入“检查登录功能”先在 inbox 等待。模型处理后提出 read 和 bash；串行执行时先为 read 创建 ToolTask，bash 的调用 ID 暂存 pending，待 read 结束后再创建 bash 的 ToolTask。

## 阅读位置

已读到 `generation.ts` 的 `tools` 阶段读取 pending；接下来追踪下一个串行工具任务如何创建和等待。
