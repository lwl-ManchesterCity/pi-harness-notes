# Week 6 最终复习总结：pi-ai 消息与流式模型边界

Week 6 学习的是 Pi 与模型服务商之间的请求和响应处理。可以把 pi-ai 理解为 Agent 与服务商之间的桥梁：发送时转换消息格式并准备请求，返回时读取流式数据、转换事件，再交给 Agent。

```text
Agent → pi-ai → 模型服务商 → pi-ai → Agent
```

## 1. 在前五周运行链路中的位置

```text
用户输入 → CLI / AgentSession（Week 1、3）
→ 根据 Session 当前分支整理上下文，必要时压缩（Week 5）
→ Agent.prompt() → Agent Loop（Week 2）
→ streamAssistantResponse()
    ├── 消息转换与上下文整理          【Week 6】
    ├── 查找 Provider、准备认证与设置 【Week 6】
    ├── 构建并发送模型请求            【Week 6】
    ├── 读取服务商响应、累积 output   【Week 6】
    └── 交付 Pi 事件和最终消息        【Week 6】
→ 根据模型回复判断是否调用工具（Week 2）
    ├── 有工具调用 → Hook / 工具执行 / MCP（Week 4）
    │   → toolResult 加入上下文 → 再次请求模型
    └── 无工具调用 → 根据队列决定继续或结束
→ AgentSession 记录已完成的消息及运行结果（Week 3、5）
```

前五周已经学过 Agent 如何运行、保存历史和执行工具。Week 6 补全了其中的模型调用过程。

## 2. 准备三个主要参数：model、context、options

```text
AgentMessage[]
→ transformContext()（可选，调整请求上下文）
→ convertToLlm() → Message[]
→ normalizeContext() → llmContext
→ streamFunction(model, llmContext, options)
→ ModelRuntime.streamSimple()
```

`model` 表示使用哪个模型，`context` 是模型要看到的消息，`options` 是 thinking、认证、请求控制等设置。`streamFn` 在创建 Agent 时作为函数保存，需要模型回复时才执行。

Agent 内部允许存在产品自定义消息。`convertToLlm()` 转为 pi-ai 的统一 `Message[]`，包含 system、user、assistant 和 toolResult。`normalizeContext()` 将单独提供的 systemPrompt 和 tools 合入消息数组；两者都没有单独提供时，沿用原消息。

## 3. 查找 Provider，准备请求设置

```text
model.provider（例如 anthropic）
→ 查到对应的 Provider 对象
→ getAuth() 查找并整理凭据 → resolution
→ 合并认证信息与本次请求设置
→ 返回 { provider, model, options }
→ 与 transcript 一起交给 provider.streamSimple()
→ Provider 交给对应 API 实现
```

`model.provider` 是标识，`provider` 是实际负责调用的对象。`resolution` 是认证准备的中间结果，其 API key、认证请求头、服务地址等相关信息被合并到 model 和 options 中。找不到 Provider 或认证配置时，请求准备失败。

## 4. 上下文的两层转换与请求体组装

```text
Agent 内部消息
  ↓ convertToLlm() + normalizeContext()
pi-ai 统一消息上下文
  ↓ resolveTranscript() + buildParams()
服务商能够接收的请求体
```

第一层让不同 Agent 使用统一消息格式，第二层适配具体服务商。实际路径中 ModelRuntime 也会调用 normalizeContext；如果消息已整理好且无单独的提示词和工具，便沿用已有消息数组。

例如，用户说“解释这个函数”，系统提示词是“你是编程助手”。假设经过第一层转换，得到：

```ts
{
  messages: [
    { role: "system", content: "你是编程助手", timestamp: 0 },
    { role: "user", content: "解释这个函数", timestamp: 123 }
  ]
}
```

Anthropic API 实现根据模型能力决定是否合并中途 system 消息。需要合并时，按历史顺序连接系统文本，按名称更新或删除 sections，并按工具添加、移除记录计算当前工具集合。

构建请求体时，上下文的三部分分别组装：

```text
开头 system 文本 → params.system
其余对话消息 → convertMessages() → converted.messages → params.messages
工具声明 → 转换工具定义 → params.tools
```

假设普通 Anthropic 请求的简化结果如下（工具为空时可以省略 tools）：

```ts
{
  model: "claude-example",
  system: [{ type: "text", text: "你是编程助手" }],
  messages: [{ role: "user", content: "解释这个函数" }],
  max_tokens: 1024,
  stream: true
}
```

`converted.messages` 是第二部分的对话消息，开头 system 文本已单独取出。请求体和请求头准备好后，`onPayload` 如有配置可在发送前查看或修改请求体，随后 Anthropic 客户端发送 HTTP 请求。

## 5. 接收响应，逐条转换事件并累积消息

```text
发送 HTTP 请求 → 得到 response
→ onResponse（可选，通知 HTTP 响应到达）
→ push(start)
→ 从 response.body 逐条读取并解析服务商事件
→ 更新 output（持续累积的 AssistantMessage）
→ 转换为 Pi 事件并 push()
→ Agent 逐条读取事件
```

收到 HTTP response 时，模型输出仍可能在陆续生成。Pi 边读取边累积 output，并将每条转换完成的事件推送出去。

假设模型依次返回“你”“好”“呀”：

| Pi 事件 | 本次新增文字 delta | 推送时 output 的文字 |
| --- | --- | --- |
| text_delta | 你 | 你 |
| text_delta | 好 | 你好 |
| text_delta | 呀 | 你好呀 |
| text_end | 无 | 你好呀 |

`partial` 指向持续变化的 output；`text_end` 再携带该文字块的完整内容，用于通知块结束。服务商的临时 index 用来定位正在接收的内容块，结束后删除，正文保留。message_start 和 message_delta 还会为同一条 output 更新回复 ID、实际模型、用量和停止原因等信息。

## 6. EventStream：等待、交付与结束

服务商返回的内容先由 Pi 读取和转换，然后 `push(event)` 交给 EventStream，Agent 再通过 `for await` 读取。

```text
事件先到 → 放进 queue → 等 Agent 读取

Agent 先来 → queue 为空 → 保存 resolve，暂停等待
         → 事件到达 → push() 取出 resolve → 唤醒 Agent 并交付事件
```

如果 Agent 已暂停等待，仅将事件加入队列并不能自动唤醒它。因此需要 resolve 通知等待者。EventStream 处理生产与消费之间的速度差异。

结束时：

```text
服务商响应流读取完成
→ 检查取消状态和停止原因
  ├── 检查通过 → push(done，携带完整 output)
  └── 请求或读取异常 → push(error，携带错误消息)
→ EventStream 设置 done = true，保存最终消息，并交付结束事件
→ end() 通知仍在等待的消费者没有更多事件
→ Agent 通过 result() 取得最终 AssistantMessage
```

`this.done = true` 表示事件流已结束，但最后一条结束事件仍需交付。迭代器先读取剩余队列，再结束；这样 Agent 不会因为队列为空而一直等待。

Agent 收到 start 时加入初始助手消息，后续增量持续更新同一条消息。收到 done/error 后取得最终结果，完成上下文记录并发出 message_end，回到 Agent Loop 判断接下来的工作。

## 7. 对 Multi-Agent Coding Agent 的启发

```text
Planner  ─┐
Worker   ─┼→ 统一模型调用层 → 不同模型服务商
Reviewer ─┘
```

不同 Agent 可以拥有各自的模型、上下文、系统提示词及工具权限，同时共享模型调用和流式响应层。Agent 专注任务与工具循环，模型调用层负责处理不同服务商的请求和响应格式。

复习已掌握主链。认证内部、Provider 注册与懒加载、thinking 和工具调用的流式转换、缓存、重试属于浅看范围；OAuth、虚拟模型路由细节、模型目录生成和图像生成接口未深入。
