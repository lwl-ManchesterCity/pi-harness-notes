# 2026-12-02：流式回复的耗时记录

## 调用链

```text
Anthropic 响应读取完成，交出累积好的 output
  ↓
stream.push(done 事件，携带 output)
  ↓
AssistantMessageEventStream.push()：先为最终消息记录耗时
  ↓
EventStream.push()：保存最终结果，并交付或缓存事件
  ↓
Agent 接收结束事件，并可通过 result() 取得最终消息
```

两个 `push` 是同一个事件流对象上的两层方法：前者处理助手消息的耗时，后者处理通用事件交付。`error` 结束事件也先为其携带的消息记录耗时。

## 请求前整理 Context

假设调用方提供：

```ts
{
  systemPrompt: "你是编程助手",
  messages: [{ role: "user", content: "你好", timestamp: 1 }],
  tools: [readTool]
}
```

`normalizeContext(context)` 整理后大致得到：

```ts
{
  messages: [
    { role: "system", content: "你是编程助手", toolsAdded: [readTool], timestamp: 0 },
    { role: "user", content: "你好", timestamp: 1 }
  ]
}
```

单独的 `systemPrompt` 和 `tools` 合成一条 system 消息，放在原消息前；原 user 消息保留。Provider 和 API 实现收到整理后的上下文，再转换为服务商格式。这是合并与重新组织，不是拆分消息；若没有单独的提示词和工具，则不会新建首条 system 消息。

## 对话中途的 system 消息

“是否支持对话中途的 system 消息”是指对话已经开始后，模型接口能否接收再插入的 system 消息。例如：

```text
system：你是编程助手
user：解释这个函数
assistant：这个函数用于读取文件
system：接下来的回复请使用中文  ← 对话中途的新 system 消息
user：继续解释
```

Anthropic API 实现在发送请求前调用 `resolveTranscript()`，根据模型的 `supportsMidConvoSystemMessages` 能力处理：支持则保留中途 system 消息的位置；不支持则把系统信息整理到开头。具体整理逻辑接下来结合源码阅读。

## system 消息的 sections

`sections` 是 system 消息中按名称保存的系统提示词部分。Coding Agent 根据配置生成，例如 `preamble`（助手职责）、`tools`（工具说明）、`rules`（规则）、`docs`（文档位置）、`project_context`（项目上下文）、`skills`、`cwd`（工作目录）和 `addendum`（追加提示词）；具体字段随配置变化。

模型不支持中途 system 消息时，`getCurrentSystemMessage()` 按历史顺序读取每条 system 消息的 `sections`，维护一份当前状态：同名值替换旧值，值为 `null` 时删除对应名称，没有提及的名称保持不变。最后将当前状态放入合成的开头 system 消息。例如先设置 `rules` 为“使用英文”，后设置为“使用中文”，最终保留“使用中文”，而非拼接两个版本。

注意区分 `message.sections`（当前 system 消息带来的更新）与局部变量 `sections`（按历史处理到目前为止的状态）。例如第一条设置 `rules = 使用英文`、`cwd = /project`，后一条仅设置 `rules = 使用中文`，最终保留新的 rules 和原有 cwd。

## 查找 Provider

`prepareRequest()` 用 `this.models.getProvider(model.provider)` 查找已注册的 Provider。`model.provider` 是标识，例如字符串 `"anthropic"`；返回的 `provider` 是对应的 Provider 对象，包含后续调用模型所需的方法。找不到时抛出错误，不继续准备请求。

```text
model.provider → 找到 provider 对象
  ↓
查找并整理认证信息 → resolution
  ↓
合并认证信息与本次请求的请求头等设置 → options
  ↓
返回 { provider, model, options }
  ↓
与 transcript 一起交给 Provider
  ↓
API 实现构建服务商请求体
```

`resolution` 是准备过程中的认证结果，可能包含 API key、请求头和服务地址；相关内容被整理到返回的 model 和 options 中。`transcript` 单独传给 Provider，不在 `prepareRequest()` 的返回对象里。

## Anthropic 请求体：分开系统提示与对话消息

Anthropic 的 `buildParams()` 接收整理后的上下文。它先取开头的 system 消息并生成系统提示文本，再准备剩余对话消息；后续分别填入请求的 `system` 和 `messages` 字段。

```text
Pi 消息：system → user → assistant
  ↓
系统提示文本：来自开头的 system
对话消息：user → assistant
```

对话消息也可能包含工具结果；若模型支持中途 system 消息，也可能包含中途 system 消息。此处只将开头的 system 消息分开。
