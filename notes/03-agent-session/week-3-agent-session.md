# Week 3 最终复习总结：AgentSession 与上下文管理

Week 3 是 Week 1 和 Week 2 主链的拓展。Week 1 已经理解 Pi 如何启动并创建 Agent；Week 2 已经理解 Agent 如何请求模型、执行工具并循环处理结果。本周重点理解 Pi 如何在底层 Agent 外面管理会话历史、上下文和整个任务的运行过程，为以后设计 Multi-Agent Coding Agent 打基础。

```text
Week 1：创建 Agent、AgentSession、SessionManager
    ↓
Week 3：AgentSession 接收输入，准备任务
    ↓
Week 2：Agent Loop 执行任务
    ↕
Week 3：保存消息、构建每次模型请求的上下文
    ↓
Week 3：检查重试、压缩、排队消息和中止，决定继续或结束
```

本周复习围绕两个重点：上下文如何组织，以及底层 Agent 运行前后如何被管理。

## 1. 上下文如何组织

### 1.1 Agent 产生消息，SessionManager 保存会话历史

Agent 在运行过程中发出事件，AgentSession 接收这些事件。在 `message_end` 时，完成的普通消息被交给 `SessionManager.appendMessage()`；自定义消息有对应的 `appendCustomMessageEntry()` 保存路径。

| 消息类型 | 产生时机 |
| --- | --- |
| user | 用户消息进入 Agent |
| assistant | 模型生成回复，包括工具调用 |
| toolResult | 工具执行完成后产生结果 |
| system | 系统提示词或工具声明等发生更新 |
| custom | 扩展提供自定义消息 |

```text
message_end
→ AgentSession._handleAgentEvent()
→ SessionManager.appendMessage()（普通消息）
→ 将 message 包装为 entry
→ _appendEntry()
    ├── 加入 fileEntries
    ├── 用 byId 建立 ID 到记录的查找关系
    ├── 将 leafId 更新为新记录 ID
    └── _persist() 尝试保存到文件
```

`fileEntries` 是内存中的全部 session 记录，`sessionFile` 是持久保存记录的文件路径。启用保存且有文件路径时，首次出现用户或 assistant 消息会触发初始文件写入，写入当前所有记录；之后只追加新记录。退出 Pi 后，可以通过已保存的 session 文件恢复历史。

### 1.2 根据当前分支和历史构建上下文

假设同一个 session 有两条分支，当前停在 D：

```text
A → B → C
    └─→ D ← leafId
```

Session 保留所有记录，但当前分支是 A、B、D。请求模型前，AgentSession 通过请求准备函数调用 `buildSessionProjection()`，组织本次上下文。

```text
entries、leafId、byId
→ buildSessionPath() 沿 parentId 回溯并反转，得到当前分支
→ 读取分支中的模型和思考级别记录
→ buildContextEntries() 根据已有压缩记录选出上下文记录
→ 收集 context_edit 修改指示
→ projectContextEntry() 生成各记录对应的消息
→ 合并消息，得到 AgentMessage[]
→ convertToLlm() 转换为模型请求使用的 Message[]
→ Agent Loop 请求模型
```

压缩后的上下文由三部分组成。例如 A → B → C → D（最新压缩记录）→ E，假设 `firstKeptEntryId` 指向 B，则选出的记录是 `[D, B, C, E]`：

- D：最新压缩摘要所在的记录。
- B、C：压缩前，从保留起点开始需要保留的旧记录（其中旧 system 消息会跳过）。
- E：压缩之后新增的记录。

后续投影还会过滤非首位的旧压缩记录，并按 `context_edit` 指示替换或排除消息。上下文修改是新增一条修改记录，原始历史仍然保留。例如把 A 的「你好」替换成「请检查代码」后，模型上下文使用替换后的 A，同时保留当前分支中其他符合条件的消息。

`convertToLlm()` 负责保留普通模型消息，将 custom、bash 执行记录、分支摘要和压缩摘要转换为模型消息，并过滤被排除的内容。

| 容易混淆的操作 | 含义 |
| --- | --- |
| 上下文构建 | 每次请求前整理当前分支需要使用的消息 |
| 上下文压缩 | 判断是否需要压缩，符合条件时生成摘要并保存压缩记录 |

每次请求都会准备当前上下文，但压缩只在符合条件时执行。`_checkCompaction()` 在需要时也会执行压缩，其布尔返回值表示是否需要继续 Agent。

### 1.3 稳定上下文前缀与 Prompt Cache

本次复习中进一步对齐了一个设计思路：让 System Prompt、Tool Schema 和已有历史消息尽量保持稳定顺序，后面不断追加新消息，有利于模型服务复用相同的输入前缀。

```text
第一次请求：System Prompt + Tool Schema + 用户消息
第二次请求：System Prompt + Tool Schema + 用户消息 + assistant 回复 + ToolResult
            └──────────── 相同输入前缀 ────────────┘
```

如果模型服务支持前缀缓存，并且符合其缓存规则，第二次请求中的相同前缀有机会命中缓存，从而减少重复计算，可能降低输入费用和响应延迟。

Pi 中 `_preparePromptAndToolLoadout()` 比较系统提示词分段变化，`declareToolChanges()` 比较工具声明变化，在无需更新时避免产生重复的系统更新消息。这属于增量记录方式。上下文仍需要在每次请求前构建，缓存命中以及实际费用由模型服务决定。

具体 Provider 缓存策略、缓存预热和计费机制属于尚未深入的内容。

## 2. 底层 Agent 运行前后如何被管理

### 2.1 运行前：输入处理和任务准备

```text
InteractiveMode 接收用户输入
→ AgentSession.prompt(text, options)
    ├── 处理扩展命令、输入事件、skill 和 prompt 模板
    ├── Agent 正在运行：按配置进入 steering / follow-up 队列
    └── Agent 空闲：检查模型和认证
        ↓
    _startRun(trigger)
    → 标记运行开始，清除中止请求
    → _prepareRun(trigger)
        ├── 检查上下文是否需要压缩
        ├── 通知扩展 before_agent_start
        ├── 确定工具选择和系统提示词配置
        └── 将用户文本、图片和附加消息整理成 AgentMessage[]
    → agent.prompt(messages)
    → Week 2 的 Agent Loop
```

例如用户输入「帮我检查代码」，会被包装成包含 `role: "user"`、文本内容和时间的消息对象，再通过 `agent.prompt(messages)` 交给底层 Agent。工具及系统提示词配置也在这一阶段准备，按需要加入更新消息。

工具选择的优先级是扩展直接修改的配置优先；配置未被修改时，再同步 Agent 实际启用的工具。

### 2.2 运行中：消息记录和请求准备

底层 Agent Loop 继续按照 Week 2 的逻辑完成模型请求、工具执行、结果回写和循环。在此期间 AgentSession 通过事件接收完成消息并记录到 SessionManager。模型请求前，根据当前 session 状态构建上下文并转换消息格式。

### 2.3 运行后：判断是否继续，直到 Session 真正结束

```text
await agent.prompt(messages)
→ 底层 Agent 本次运行结束
→ _handlePostAgentRun()
    ├── 检查中止请求
    ├── 判断错误是否可重试、是否允许重试
    ├── 检查压缩及压缩后是否需要继续
    └── 检查剩余排队消息
→ 返回是否需要继续
    ├── true 且未中止 → await agent.continue() → 回到运行后检查
    └── false 且未中止 → _runBeforeSettleBoundary()
        ├── 扩展或队列要求继续，且上下文允许 → 再次运行
        └── 不再继续或中止 → 收尾 → agent_settled
```

两次等待的区别：`await _handlePostAgentRun()` 等待运行后的检查及可能的重试、压缩处理；`await agent.continue()` 等待 Agent 再运行一次并结束。异步等待期间用户可能中止，因此在继续 Agent 前要重新检查中止状态。

结束前扩展处理会将扩展返回的记录和暂存自定义消息写入 session，再生成当前上下文的判断信息。`_pendingCustomMessages` 与 Agent 的 steering、follow-up 队列分开管理。

最后由 `_startRun()` 收尾，清除本次失败响应和系统提示词配置、处理剩余暂存消息，并发出 `agent_settled`。一次用户任务可能包含多次底层 Agent 运行，因此 `agent_end` 表示一次底层运行结束，`agent_settled` 表示本次 Session 运行已经收尾。

## 3. Week 3 核心分工

| 组件 | 职责 |
| --- | --- |
| AgentSession | 管理输入、任务准备、运行状态、重试、中止和结束，接收运行事件 |
| Agent / Agent Loop | 执行底层模型与工具循环 |
| SessionManager | 保存历史记录，管理分支及构建当前上下文 |
| `convertToLlm()` | 将内部消息转换为模型请求使用的消息 |

学习范围：事件桥接已作概览；重试准备的主要判断已理解；压缩摘要生成及保留起点的选择、具体缓存机制和相关测试暂未深入。

Week 3 主链复习已完成。通过复述对齐了上下文构建与压缩、历史与请求上下文、一次底层运行与整个 Session 运行的区别。下一步进入 Week 4 复习。
