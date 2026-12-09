# 2026-12-09：GenerationTask 与工具回合

## 层级关系

```text
Harness
  └─ Conversation
       ├─ Entries：输入、模型回复、工具结果
       └─ GenerationTask：模型生成任务
            ├─ ToolTask：第一个工具调用
            └─ ToolTask：第二个工具调用
```

GenerationTask 拥有它创建的 ToolTask；scheduler 调度各个任务。串行时，尚未创建 ToolTask 的调用 ID 保存在 checkpoint 的 `pending` 中。

## 输入到工具回合的主链

```text
Conversation 接收输入 → 创建 GenerationTask → scheduler 启动
  → prepare 准备请求 → request 经 pi-ai 请求模型
  → classify 判断回复
      ├─ 普通回答 → answer() 记录回答并结束当前运行
      └─ 工具调用 → 创建 ToolTask → GenerationTask 保存 checkpoint 并等待
          → 工具结束 → 从 tools 阶段继续
          → 串行时 pending 有下一项：创建下一个 ToolTask，再次等待
          → pending 空：finishToolRound() 处理工具回合结果
          → 根据结果与控制信息结束运行，或交给下一次 GenerationTask
```

GenerationTask 负责编排生成和工具回合，具体工具由 ToolTask 执行。等待的 GenerationTask 和执行中的 ToolTask 是不同任务；等待状态与 checkpoint 在工具完成之前提交，以便恢复。

## 工具输出与任务 outcome

对于模型发起的工具调用，ToolTask 结束时会在同一次 commit 中把工具输出写入 Conversation 的 tool-result Entry，并保存 Task 的 terminal outcome。两者各有用途：Entry 保存模型后续可读取的工具输出；Task outcome 保存完成、失败或取消等结果，以及关联的 Entry ID 和可能的 control。

**假设例子**：read 读取 `login.ts`，输出 `export function login() { ... }`：

```text
Conversation 的工具结果 Entry：
  Entry ID：456
  工具：read
  输出：export function login() { ... }

ToolTask 记录：
  任务 ID：301
  状态：terminal，outcome 为 completed
  结果 Entry 的 ID：456
```

`runtime.outcomes([301])` 读取的是任务 outcome，不是直接读取文件内容。嵌套工具调用的结果保存方式不同，这里仅讨论模型发起的工具调用。

## outcome 与 terminate 的两层判断

```text
所有 ToolTask 结束 → 读取 outcome
  → completed 的模型工具任务：取出可选 control；其他状态不取
  → 检查本轮是否所有工具都要求 terminate
      ├─ 是 → 后续结束当前运行
      └─ 否 → 不因 terminate 结束运行
```

`terminate` 为 true 要求本轮至少有一个工具调用，且每个调用都有 Task ID、对应 control 的 `terminate` 均为 true。Task 的 `completed` 只说明任务以该状态结束，不代表整个运行要结束，也不等同于工具输出没有错误。例如 read 的 Task completed 但没有 terminate，整个运行不会因此结束。

## terminate 与 handoff

`finishToolRound()` 从 completed 工具任务提取 control。工具可以返回 `handoff` 交接文字；Pi 将其写成 reset 记录的用户消息，作为新上下文起点，并结束当前运行。handoff 不会单独自动启动后续运行；该分支在选中了等待中的输入时才开始下一次运行。

```text
terminate 为 true 或存在 handoff？
  ├─ 是 → 如有 handoff，先写入 reset 和交接文字
  │      → 处理 final 队列 → 结束当前运行 → 如有选中输入则开始下一次运行
  └─ 否 → 处理 postTools 队列，继续普通工具回合路径
```

两者可以同时出现；即使 terminate 为 true，只要有 handoff，代码仍处理 handoff。工具普通返回后模型可能继续处理结果，不需要 handoff；handoff 是工具返回的交接指示，不是 Pi 直接从模型回复读取的意图。

## 工具结束后为什么需要新的 GenerationTask

```text
GenerationTask 1：模型要求调用 read
  → ToolTask：执行 read，取得文件内容并写入工具结果 Entry
  → GenerationTask 2：读取上下文中的工具结果并请求模型
  → 模型决定回答或继续调用工具
```

ToolTask 负责执行工具；GenerationTask 负责模型生成。工具结束且没有 terminate、handoff 或选中的 reset 时，当前运行交给新的 GenerationTask，以便模型处理工具结果。若模型再次要求工具，之后才创建新的 ToolTask。

原 GenerationTask 随后以 terminal/completed 结束，但这不代表整个用户运行结束：新 GenerationTask 继续处理原输入，例如读取工具结果后再请求模型。用户不需要重新提交原输入；工具期间选中的新输入也可能加入当前运行。

`handOver()` 只在当前运行仍属于旧任务时，将 `live.run.taskId` 改为新任务 ID，原运行的 inputs 保留。它不复制工具输出：模型发起的 ToolTask 已将输出或错误信息写入同一 Conversation 的 tool-result Entry，新 GenerationTask 再从上下文中读取并交给模型。旧 ToolTask 的 outcome（完成、失败或取消等）由上一轮 GenerationTask 读取，用于处理工具回合和 control；不是通过 handOver 把整个 outcome 交给新任务。

**普通继续路径的条件与数据**：本轮不是所有工具都明确要求 `terminate: true`，没有工具提供 `handoff`，且 postTools 队列处理没有选中 reset 时，创建新的 GenerationTask 继续原运行。新任务读取按上下文规则整理的 Conversation Entries，可能包括原用户输入、模型发出的工具调用和工具结果，再请求模型；不一定包含全部历史。旧任务已读取 ToolTask outcome/control 决定路径，模型能够看到的工具错误取决于 tool-result Entry 的内容。

`handoff` 是工具可返回的交接文字；有 handoff 时写入带该用户消息的 reset，结束当前运行。reset 使后续模型上下文从新的记录开始，不删除之前的 Conversation 历史。仅有 handoff 不会自动开始新运行；此分支若选中了排队输入，才为这些输入开始新运行。

## 回看 ToolTask 的 call 阶段

旧 GenerationTask 保存包含工具调用的 assistant Entry 后，创建 ToolTask；模型发起的工具任务 input 保存 assistant Entry ID 和 call ID。GenerationTask 提交 waiting 状态，scheduler 启动 ToolTask，其初始 checkpoint 为 `call`。

```text
GenerationTask：waiting
  └─ ToolTask：进入 call
       → readCall() 用 assistant Entry ID 找到模型回复
       → 用 call ID 找到其中的工具调用（名称和参数）
       → 后续查找并执行工具
```

例如 Entry 456 包含 `call-1: read({ path: "login.ts" })`；ToolTask 的 input 保存 `assistant: 456` 和 `callId: "call-1"`，无需再次请求模型就能找回工具调用。新 GenerationTask 是工具回合结束后、满足普通继续条件时才创建的不同任务。

## 阅读位置

已回看到 `tool.ts` 的 `call` 阶段和 `readCall()`；接下来追踪工具查找和执行。
