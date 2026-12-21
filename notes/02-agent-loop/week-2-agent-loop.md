# Week 2 最终复习总结：单 Agent Loop

本周目标：理解一次用户输入如何经过模型、工具、工具结果再回到模型，并最终结束 Agent 运行，为以后设计 Multi-Agent Coding Agent 打基础。

## 1. 用户输入与运行初始化

```text
用户输入
→ Agent.prompt()
→ 检查 activeRun
→ 整理用户消息
→ runPromptMessages()
→ runAgentLoop()
```

用户发出消息后，Agent 首先判断当前是否已经在运行。

- 正在运行：拒绝重复启动，上层可以选择将消息加入 steering 或 follow-up 队列。
- 没有运行：整理用户输入，准备上下文和运行配置，进入 `runAgentLoop()`。

正式进入循环前，需要准备以下数据：

| 数据 | 内容 |
| --- | --- |
| `initialMessages` | 本次最初需要加入的消息 |
| `currentContext.messages` | 已有历史和本次新增消息 |
| `currentContext.tools` | 当前可执行工具 |
| `newMessages` | 本次运行新增的所有消息 |
| `config` | 模型、思考等级、运行回调等配置 |

其中 `newMessages` 起初是 `initialMessages` 的数组副本。模型回复和工具结果会随着运行推进逐步追加。

准备完成后，发出 `agent_start`、`turn_start` 等事件，进入 `runLoop()`。

另外，`agentLoop()` 是返回 `EventStream` 的入口，它也调用 `runAgentLoop()`。实际的 `Agent.prompt()` 路径通过 `runPromptMessages()` 直接进入 `runAgentLoop()`。

## 2. 进入真正的 Agent 循环

```text
runLoop()
│
├── 内层循环
│   ├── 请求模型
│   ├── 执行工具
│   ├── 处理工具结果
│   └── 处理 steering
│
└── 内层结束后
    ├── 检查 follow-up
    ├── 检查显式继续
    └── 决定是否开启下一轮外层循环
```

两类队列消息的区别在于处理时机。

| steering | follow-up |
| --- | --- |
| 中途调整当前任务方向 | 当前任务结束后处理后续请求 |
| 内层循环读取 | 内层结束后读取 |
| 例如：不要修改文件，只分析 | 例如：分析结束后再总结三点 |

两者都由外部代码主动加入对应队列。两个队列默认每次取出一条消息，也可以配置为一次取出全部。

## 3. 准备请求并获取模型输出

```text
准备当前上下文和配置
→ prepareNextTurn()（已有上一轮结果时，可选）
→ 合并需要加入的消息
→ prepareRequest()（可选）
→ streamAssistantResponse()
→ transformContext()（可选）
→ convertToLlm()
→ streamFunction()
→ 模型流式生成
→ 返回完整 AssistantMessage
```

每次请求模型前，Pi 都允许更新上下文、模型和思考等级，并将内部消息转换为模型请求所使用的格式。

模型流式生成期间：

- 开始生成时，将初始消息加入上下文。
- 持续生成时，替换上下文中这条消息。
- 生成结束时，保存最终消息并返回给 `runLoop()`。

`runLoop()` 再将完整的 assistant 消息加入 `newMessages`。

## 4. 根据模型输出判断是否执行工具

```text
AssistantMessage
        ↓
检查结束原因
├── error / aborted → 结束运行
└── 其他情况
        ↓
检查是否包含 toolCall
├── 有 → 进入工具调用流程
└── 无 → 进入本轮结束判断
```

例如模型决定读取文件，会在 assistant 消息中产生类似这样的工具请求：

```ts
{
    type: "toolCall",
    id: "call_1",
    name: "read",
    arguments: { path: "package.json" }
}
```

Pi 根据这条请求找到对应工具并执行。如果模型输出因长度限制被截断，则为相关工具调用生成错误结果，避免执行可能不完整的工具参数。

## 5. 执行工具并返回结果

```text
executeToolCalls()
→ 选择顺序或并行执行
→ 准备工具及参数
→ 执行工具
→ 整理执行结果
→ 生成 toolResult
→ 返回 { messages, terminate }
```

工具是否执行成功，以及是否要求终止后续模型请求，是两个独立判断。

| 字段 | 职责 |
| --- | --- |
| `isError` | 工具是否执行出错 |
| `terminate` | 是否要求停止因工具结果触发的后续模型请求 |

即使工具执行失败，错误信息也可以作为 `toolResult` 返回给模型，让模型重新判断。

只有至少处理过一个工具，且所有已处理的工具都要求 `terminate: true`，整批工具的 `terminate` 才为 `true`。这一判断与工具执行是否成功、事务原子性无关。

随后：

```ts
hasMoreToolCalls = !executedToolBatch.terminate;
```

工具结果会写入两个数组：

```text
toolResult
├── currentContext.messages → 供下一次模型请求使用
└── newMessages             → 保存本次新增记录
```

至此，模型与工具形成闭环：

```text
模型 → toolCall → 工具执行 → toolResult → 模型
```

## 6. 判断是否继续整个循环

每轮结束后，调用可选的 `finishTurn()`，并发出 `turn_end` 事件。

```text
finishTurn()
│
├── action: "end" → 直接结束
│
└── 其他情况
    ↓
    是否有工具结果需要继续或 steering 消息？
    ├── 有 → 内层循环继续
    └── 无
        ↓
        是否有 follow-up？
        ├── 有 → 外层循环继续
        └── 无
            ↓
            是否显式要求继续？
            ├── 是 → 外层循环继续
            └── 否 → agent_end
```

因此，模型没有生成新的工具调用时，还需要检查其他继续条件，才能决定是否结束整个 Agent Loop。

最终 `runAgentLoop()` 返回本次运行的 `newMessages`。

## 7. 贯穿整个运行过程的事件和取消机制

```text
Agent Loop 产生事件
→ processEvents()
→ 更新 Agent 内部状态
→ 通知外部监听者
```

外部可以通过事件知道模型正在生成内容、工具正在执行，以及 Agent 是否已经结束。`EventStream` 则提供持续读取过程事件和取得最终新增消息的方式。

同一个 `AbortSignal` 会传给模型请求和工具执行，使两者能够感知取消状态。

## Week 2 核心设计收获

| 设计 | 解决的问题 |
| --- | --- |
| Agent Loop | 管理模型与工具的持续交互 |
| 两份消息记录 | 区分完整工作上下文与本次新增消息 |
| 内外层循环 | 管理当前任务与后续任务 |
| steering / follow-up | 支持运行中调整方向和排队请求 |
| AgentEvent | 让外部观察运行过程 |
| EventStream | 区分运行过程事件与最终消息结果 |
| AbortSignal | 在一次运行中传递取消状态 |
| finishTurn | 允许外部控制运行的继续与结束 |

## 学习范围与验收

工具参数校验、并行执行内部实现、具体 Provider 请求和测试文件暂未深入。工具执行准备和收尾函数掌握到调用关系与职责层面。

Week 2 的主链已经通过复述与理解对齐完成验收。能够从用户输入讲到模型请求、工具执行、结果回写以及循环结束，并理解各个阶段之间的数据关系。

下一周进入 AgentSession 包装层，理解它如何在单 Agent Loop 之上管理用户输入和会话。
