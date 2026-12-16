# 2026-12-16：子 Agent 配置与后台名册

## 前台：子 Agent 的配置从哪里来

前台示例的 subagent 工具在 ToolTask 中先按自己的 taskId 查找所拥有的子 Conversation；已有则复用，没有才创建。创建时，子 Conversation 初始复制主 Conversation 的 Agent 配置，如模型、工作目录、扩展和工具。示例随后移除子会话的 Subagent 扩展，防止它继续调用这个工具。

```text
主会话的 Agent 配置 → 创建子 Conversation 并初始复制配置
  → 移除子会话的 Subagent 扩展 → 提交任务 → 子会话使用自己的配置处理
```

子会话有自己的对话记录；前台示例没有为子 Agent 起 reader 这个名字。

## 后台：谁查名册，名册在哪里

后台示例将子代理名称与子 Conversation ID 的映射保存在主 Conversation 的 Subagents 文档中。主模型调用 subagent 工具并传入 action、name 等参数；ToolTask 执行工具的 execute，由工具读取名册并检查名字。查找代码在工具中，名册数据在主会话文档中。

假设名册已经有 reader → Conversation 300：

```text
模型选择 spawn reader → 工具发现名字已存在 → 不创建，提示使用 send
模型选择 send reader  → 工具找到 Conversation 300 → 创建 Reporter 安排发送
```

send 找不到名字时返回提示，不会自动创建；spawn 不存在时才创建，并在事务内再次检查名字后写入名册。工具不会自动把 spawn 改成 send。前台按 ToolTask ID 查找它拥有的子会话；后台按名称查询主会话的名册。

## Reporter 如何把回答带回主会话

```text
Reporter 根据子 Conversation ID 找到子会话
  → 提交任务并等待 → 得到 settled
  → 正常回答时，用 settled.answer 的 Entry ID 读取子 Agent 回答
  → 整理报告，保存到 Reporter 自己的 checkpoint，进入 report 阶段
  → 取出报告：有报告则通过 main.submit() 提交给主 Conversation
  → 主会话正忙时按 followUp 等待当前回答后处理
```

例如 reader 的回答是“测试通过”，Reporter 会读取子会话中保存该回答的 assistant Entry，再将报告作为主会话的新输入提交。requestId 根据 Reporter ID 生成，用于避免重跑时重复提交报告。没有报告时不提交。

### 报告提交与 Reporter 完成是两件事

```text
有报告 → main.submit() 提交给主 Conversation → commit 保存 Reporter 为 completed
无报告 → 跳过 main.submit()                  → commit 保存 Reporter 为 completed
```

`main.submit()` 提交的是报告；`runtime.commit()` 保存的是 Reporter 自己的任务状态。只有正常走到 commit 才标记完成；如果提交过程中出错，不意味着已经完成。Reporter 提交报告后不等待主 Agent 处理完报告。

### 用取消理解 commit

假设 Reporter 202 正在运行，被取消后执行 abort 处理：

```text
Reporter 202：运行中
  → runtime.commit() 保存状态变化
  → Reporter 202：terminal（结束），outcome 为 aborted（被取消）
```

这里的 commit 可以理解为将任务状态变化正式保存到 Pi 的存储中；它和将报告内容提交给主会话的 main.submit() 不是同一步。正常完成时同样通过 commit 保存 completed。

## stop 反馈与 Reporter 回报

```text
主模型调用 subagent：stop reader
  → 工具从主会话名册找到 reader 的子 Conversation
  → 对子 Conversation 调用 abort()，停止当前回答和工具并清除排队消息
  → 工具返回 Stopped reader → Pi 将工具结果写入主 Conversation
```

子 Conversation 保留，之后仍可 send 新任务。Stopped reader 是 stop 工具的反馈，不经过 Reporter 的 main.submit()；子 Agent 的回答则由 Reporter 从子会话读取，作为新输入提交主会话。停止子 Conversation 当前工作与取消 Reporter 自身是不同对象上的操作。

## action 与 Reporter 的关系

后台示例由主模型选择 action，工具检查参数及名册后执行：

```text
spawn：名字不存在且提供消息 → 创建子会话和 Reporter，传递任务并等待回报
send：名字存在且提供消息   → 使用已有子会话，创建新的 Reporter 传话
stop：停止子会话当前工作   → 直接返回工具反馈，不创建 Reporter
status：查看子会话运行状态 → 直接返回工具反馈，不创建 Reporter
```

spawn 名字已存在或 send 名字不存在时返回提示，不创建 Reporter。status 读取子会话 LiveDoc：run 存在表示 working，否则是 idle；它只查看状态，不发起子任务。工具的操作反馈作为工具结果进入主 Conversation；子 Agent 的回答由 Reporter 作为新输入提交。
