# 2026-12-01：消息与流式模型边界

## 今天的目标

理解消息从 Agent 到 Provider，再从 Provider 返回 Agent 的转换链路。

## 调用链

```text
AgentMessage
  ↓ convertToLlm()
pi-ai 的统一 Message
  ↓ 根据 model 选择 Provider 和 API 实现
厂商要求的请求格式 → 发送请求

厂商返回的流式数据
  ↓ API 实现转换
pi-ai 的统一流式事件
  ↓ Agent 消费
更新 assistant 消息，最终得到完整结果
```

`convertToLlm()` 转换到 pi-ai 的统一消息类型；具体 API 实现再转换为厂商请求格式。流式事件的 `partial` 是持续变化的消息，最终结果由流的 `result()` 提供。

## Context、Provider 与 API 实现

```text
Pi 准备 Context（系统提示词、消息、工具声明）
  ↓
根据 model 找到选中的 Provider
  ↓
Provider 将请求交给对应的 API 实现
  ↓
API 实现将 Pi 内部数据转换为服务商要求的格式
  ↓
发送请求给模型服务商
  ↓
API 实现将服务商返回的数据转换为 Pi 的流式事件
```

Provider 是 Pi 内部的配置和调用入口；API 实现是负责转换和通信的代码模块，例如 `anthropic-messages.ts`。Context 是类型定义，真正的整理、转换与发送由后续代码完成。

## 请求与流式事件

```text
模型服务商返回流式数据
  ↓
Pi API 实现转换
  ↓
AssistantMessageEvent（Pi 的统一流式事件）
  ↓
Agent 接收
```

服务商返回的是自己的数据格式；Pi 的 API 实现转换后，Agent 消费统一事件。

事件通常按 `start` → 内容块的开始、增量、结束 → `done` 的顺序出现。请求失败以 `error` 结束；若请求准备阶段就失败，也可能直接收到 `error`，没有 `start`。

以 Anthropic 为例，`buildParams()` 准备请求参数，`client.beta.messages.create()` 发起请求并得到 `response`；`iterateAnthropicEvents(response, ...)` 再从响应流中逐个读出事件。

例子：回复开始事件、文字增量“你”、文字增量“好”、回复结束事件依次到达。循环每次拿到一条 `event`，不是一次拿到完整回复。

在 `message_start` 事件中，API 实现将 Provider 给的消息 ID 写入 `responseId`；如果 Provider 报告的实际模型与请求模型不同，就将实际模型写入 `responseModel`。这两个字段记录在 `AssistantMessage` 中，不负责选择模型。

```text
发送模型请求
  ↓
收到流式响应，逐步填充 AssistantMessage
  ↓
回复结束，得到完整 AssistantMessage
  ↓
Agent 接收并继续处理
```

流式过程中 Agent 也会接收增量事件并更新当前消息；结束时再接收最终消息。`AssistantMessage` 的类型定义只规定字段，不执行上述流程。

## 结束事件与迭代结束

Anthropic 的 `stream()` 一开始创建 `output: AssistantMessage`，其 `content` 初始为空。收到文字块开始事件时，把文字块加入 `output.content`；收到 `text_delta` 时，将新增文字追加到该文字块。响应读完后，`push({ type: "done", message: output, ... })` 把累积完成的消息放入结束事件。

因此事件是一条条到达的：`text_delta.delta` 是本次新增片段，而 `done.message` 是累积后的整条消息。事件流中 `return event.message` 取的是后者，不是最后一段文字。其他内容块和错误情况有各自处理，后续读 Provider 实现时再展开。

Anthropic 的实际正常链路：读取 Provider 响应的 `for await` 自然结束并通过检查后，API 实现先 `stream.push(done)`，再 `stream.end()`。`push(done)` 内部才将 Pi 事件流的 `done` 设为 `true`；不是这个状态让前面的 Provider 读取循环结束。读取或处理出错时，`catch` 先 `push(error)`，再 `end()`。

`push()` 收到结束事件时先设置 `this.done = true` 并保存最终结果，但仍交付或缓存该事件。迭代器优先读取队列，队列为空后才检查 `this.done` 并结束。因此 Agent 可以先收到结束事件，再结束迭代。

先记住两条相关通路：`push(done)` 让 Agent 收到回复结束事件；Agent 随后调用 `response.result()`，取得已累积完成的 `output`。事件流用 Promise 等待并传递最终消息；消息本身仍是 `AssistantMessage`。Promise 的内部机制暂不深入。

交付时的 `{ value: event, done: false }` 表示本次迭代有一个事件；它与事件流的 `this.done = true` 含义不同。

## 等待事件与唤醒

Agent 来取下一条事件时，如果队列为空且流未结束，迭代器把 Promise 的 `resolve` 放入 `waiting` 并暂停等待。仅把之后到达的事件放进队列不会自动唤醒已经暂停的 Agent，因此还需要通知机制。

API 实现调用 `push(event)` 时，若有等待者，`push` 取出之前保存的 `resolve` 并用事件调用它：同时唤醒等待中的 Agent 并交付事件。若没有等待者，事件则存入 `queue`，供 Agent 之后读取。`push` 的输入是事件，`resolve` 是唤醒和交付时使用的函数。

## Thinking 等级：纠正最初的理解

`thinkingLevel` 记录 Agent Loop 请求的 Pi 等级。API 实现按模型配置或自身规则映射为 Provider 使用的等级。`providerThinkingLevel` 在实现填写时记录实际使用的 Provider 原生等级，不是映射失败时使用的备用设置；它是可选字段，不保证每次都有。

假设 Pi 的 `medium` 被映射为 Provider 的 `high`，那么记录可能是 `thinkingLevel: "medium"`、`providerThinkingLevel: "high"`。具体映射和字段赋值还需在对应 API 实现中验证。

## 本周问题

Pi 为什么把 Agent Harness 与 Provider HTTP 实现分开？结合实际调用链回答。
