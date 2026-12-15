# 2026-12-14：模型工具列表检查

模型请求中提供了一组可调用工具，但模型生成的回复仍可能包含未提供的工具名。`startToolRound()` 先检查调用名称是否在本次请求提供的 `offered` 列表中；不在则写入 `tool_unavailable` 结果，不为该调用创建 ToolTask。这是验证模型回复，不是检查工具列表之后是否变化。

例如本次提供 `[read, write]`，模型却要求调用 `bash`，Pi 会拒绝这次工具调用。ToolTask 启动后还会从当前 Agent 工具列表中查找具体工具；两次检查的对象和时间不同。

## ToolTask 的 checkpoint.phase

checkpoint 是任务进度数据，`phase` 是其中的字段；“ToolTask 的 phase”即该 ToolTask 的 `checkpoint.phase`。正常路径：新建时 checkpoint 为 `{ phase: "call" }`，完成准备和校验后提交 `{ phase: "execute", arguments, replay }`，工具结束后 Task 进入 terminal；terminal 是 Task 状态，不是 phase。

正常情况下 `call` 保存 execute checkpoint 后直接执行工具；若执行途中中断并恢复，scheduler 根据保存的 execute checkpoint 进入 `execute` 恢复阶段，检查是否允许重跑。GenerationTask 与 ToolTask 各自有 checkpoint；二者区别已记在 12 月 10 日笔记。

## 前台 subagent 示例：结果回传

`22-subagent-foreground.ts` 定义 `subagent` 工具，主 Agent 传入任务文字。工具创建子 Conversation，向它提交输入并等待子 Agent 回答。

```text
子 Agent 回答 → 保存为子 Conversation 的 assistant Entry
  → subagent 工具读取该 Entry 并返回文本
  → 工具结果写入主 Conversation 的 tool-result Entry
```

子会话保留子 Agent 的原始回答；主会话保留工具返回的结果。前台工具调用会等待子会话的工作完成。

### 查找或创建子 Conversation

首次执行和恢复后重跑都会按 `api.taskId` 查询由当前 subagent ToolTask 拥有的子 Conversation：找到则复用，找不到则创建并指定该 ToolTask 为所有者。这里查找和复用的是子 Conversation，ID 是本次工具任务的 ID，不是主 Agent ID；不同工具调用可拥有不同子会话。

重跑仍遵循 ToolTask 的双重 safe 判断：执行前保存的 replay 和恢复时当前工具定义均为 safe 才能重跑。子会话查找是进入 execute 后的应用逻辑；后续 submission 使用稳定 requestId 避免重复投递，需继续读代码确认。

### 子会话继承与扩展选择

新建的 task-owned 子 Conversation 复制拥有者所在会话的 Agent 配置，包括模型、工具和选中的扩展。此示例的主会话选择了示例定义的 `Subagent` 扩展，因此子会话起初也继承它；示例显式移除该扩展，让子 Agent 不再被提供这个 subagent 工具。并非所有子 Agent 强制不能继续派生，而是按任务选择需要的能力。
