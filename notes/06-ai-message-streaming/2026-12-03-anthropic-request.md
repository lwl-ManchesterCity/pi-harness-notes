# 2026-12-03：Anthropic 请求体

## 区分完整上下文和转换后的对话消息

`buildParams()` 先将开头的 system 消息分出：系统文本保存在 `initialSystemText`，其余消息保存在 `conversationMessages`。后者交给 `convertMessages()` 转成 Anthropic 消息格式，得到 `converted.messages`。

因此 `converted.messages` 不是包含开头 system 消息的完整上下文；它属于对话消息部分。系统文本在后续单独加入请求的 `system` 字段，工具声明也另行处理。支持中途 system 消息时，其余对话消息仍可能包含中途的 system 更新。

```text
context.messages
  ├─ 开头 system → initialSystemText → 请求的 system
  └─ 其余消息 → conversationMessages → convertMessages() → converted.messages → 请求的 messages
```

## 响应流与 output

请求得到 `response` 时，完整回复不一定已经到齐。Pi 从 `response` 的响应体流中等待并逐条读取事件，收到内容后逐步累积到 `output`。例如先读到“你”写入 output，再读到“好”追加；第二段在第一段写入时可能还未到达。

`for await` 等待下一条事件，响应流结束时循环结束；Anthropic 的实现还检查是否收到 `message_stop`，缺少时按错误处理，而不是当成正常完整回复。

## 两层流式读取

```text
服务商逐段返回数据
  ↓
Pi API 实现逐条读取、转换，并逐步累积 output
  ↓ push Pi 事件
Pi 的事件流
  ↓
Agent 逐条读取事件
```

第一层读取服务商原始响应；第二层读取 Pi 转换后的事件。回复结束后，最终 output 通过 done 事件和 result() 交付。

## 文字增量与文字块结束

假设文字块依次收到“你”“好”“呀”：最后一次 `text_delta` 的 `delta` 是“呀”，其 `partial` 指向的 output 此时已累积“你好呀”。随后 `text_end` 通知该文字块结束，它的 `content` 是最终完整文字“你好呀”，`partial` 也指向当前 output。

完整文字因此会再次出现在结束事件中：`text_delta` 通知本次新增内容，`text_end` 通知块结束并提供该块的最终文字；消费方不应把 `text_end.content` 当作新的增量再追加。`partial` 是持续变化的共享消息对象，不是固定的事件时刻快照。

## 内容块的临时编号

服务商用 `index` 表明事件属于哪个内容块。例如：编号 0 的文字块开始 → 编号 0 增加“你” → 编号 0 增加“好” → 编号 0 的块结束。Pi 根据编号找到同一文字块并追加内容。

块结束后，Pi 从块对象删除用于匹配的临时 `index`；删除的是编号，不是文字块或文字内容。Pi 事件中的 `contentIndex` 则是该块在 `output.content` 数组中的位置。
