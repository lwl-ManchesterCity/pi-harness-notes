# Week 5 最终复习总结：Session、Context 与 Compaction

本周在前四周的 Agent Loop 基础上，进一步理解 Pi 如何保存完整的会话历史、根据当前分支整理模型需要的上下文，以及对话过长时怎样压缩内容并继续运行。

## 1. 五项能力在完整运行链路中的位置

```text
启动 Pi → 创建 AgentSession、Agent、SessionManager
→ 创建新 Session 或加载已有 Session 文件【Session 持久化】
→ 根据 leafId 找到当前分支【分支管理】
→ 读取已有摘要和修改记录，整理上下文【上下文投影】
→ 用户输入 → _prepareRun()（必要时先检查压缩）
→ Agent Loop
    ├── 用户消息结束 → 保存记录【Session 持久化】
    ├── 准备当前上下文 → 请求模型
    ├── assistant 消息结束 → 保存记录
    ├── 执行工具 → toolResult 消息结束 → 保存记录
    ├── 按需追加消息修改记录【context_edit】
    ├── 下一轮准备时按需检查压缩【Compaction】
    └── 更新上下文 → 继续请求模型
→ Agent 运行结束
→ 检查溢出恢复和提前压缩，决定是否继续
→ 等待下一次用户输入
```

用户也可以主动切换历史分支，更新当前所在位置，按需携带旧分支摘要，再使用新的上下文继续 Agent Loop。

| 能力 | 解决的问题 |
| --- | --- |
| Session 持久化 | 程序关闭后怎样恢复之前的工作 |
| 分支管理 | 在同一个会话中选择哪条历史路径 |
| context_edit | 如何替换或省略当前上下文中的消息 |
| Compaction | 对话越来越长时如何腾出模型上下文空间 |
| 上下文投影 | 如何结合当前分支、摘要、修改记录，得到 Agent 需要的消息 |

## 2. 启动时恢复 Session，找到当前分支

可以通过 sessionId 查找对应的 Session 文件，也可以直接使用已知路径。一个 Session 文件中可以保存多个分支，所以找到文件后还需要确定当前所在的记录位置。

假设 Session 文件保存了以下历史：

```text
       ┌── B
A ─────┤
       └── C ── D ← leafId
```

| 字段 | 用途 |
| --- | --- |
| `sessionId` | 标识整个会话，可用于定位对应文件 |
| `entryId` | 标识会话中的一条记录 |
| `leafId` | 标识当前所在的记录 |
| `parentId` | 标识当前记录的父记录 |

```text
找到已有 Session 文件
→ loadEntriesFromFile() 读取并解析 JSONL
→ _loadEntries() 恢复记录和 sessionId
→ _buildIndex() 重建记录索引，恢复 leafId
→ buildSessionPath() 沿 parentId 回溯
→ D → C → A，反转得到 [A, C, D]
```

加载时，Pi 按文件记录顺序重建索引，将最后一条非 header 记录设为 leafId。运行期间追加记录或进行分支导航也会更新 leafId。B 仍然保存在历史中，但当前分支为 A、C、D。

<details>
<summary>文件加载与恢复的细节</summary>

`loadEntriesFromFile()` 分块读取字节，将解码后的文字拼接到 pending，从中提取完整 JSONL 行进行解析，成功解析的记录加入 entries。未完成的一行留在 pending 中，下一块继续拼接。读取结束时也会尝试解析剩余尾部。

Session header 保存整个 Session 的基本信息。文件加载通过基本检查后，必要时会补末尾换行符，以便后续追加。`_loadEntries()` 接管记录数组并恢复 Session ID，必要时迁移旧格式。加载成功后，flushed 为 true。内存模式也可以直接接收已有记录。

</details>

## 3. 整理当前上下文，并在运行中保存消息

`buildSessionProjection()` 根据当前 Session 状态构建上下文。

```text
完整 Session 记录
→ 找到当前分支
→ buildContextEntries() 使用已有压缩记录选择保留范围
→ 收集 context_edit 并按 targetId 建立查找表
→ projectContextEntry() 将记录转换为消息并应用修改
→ 合并 messages
→ Agent Context
→ convertToLlm()
→ pi-ai Provider 构建模型请求
```

投影中的每项包含 `sourceEntry`（原始记录）与 `messages`（对应的上下文消息）。最终合并的消息用于 Agent 运行。模型和思考级别也从当前分支读取。

当 Agent 产生新消息时，先加入 SessionManager 的内存状态，再根据配置持久化到文件。

```text
message_end
→ AgentSession._handleAgentEvent()
→ appendMessage()（普通消息）或 appendCustomMessageEntry()
→ 创建 entry，设置新 id 和 parentId = 当前 leafId
→ _appendEntry()
    ├── fileEntries.push(entry)
    ├── byId.set(entry.id, entry)
    ├── leafId = entry.id
    └── _persist(entry)
→ 返回记录 ID，关联消息对象与记录 ID
```

`message_end` 确保在消息结束时处理，避免因为同一条消息的开始和更新事件而重复保存。消息对象与记录 ID 的关联用于后续根据消息定位历史记录，例如溢出恢复时定位失败的回复。

<details>
<summary>首次保存与后续追加</summary>

- 未启用持久化或无文件路径：保留在内存中。
- `flushed = false`：有用户或 assistant 消息后，创建文件并写入全部内存记录，成功后设为 true。
- `flushed = true`：将本次新增记录追加到已有 JSONL 文件。

新 Session 生成文件路径时可能尚未创建文件。恢复旧 Session 时使用原来的文件路径，因此可以跨天继续工作。

</details>

## 4. 按需修改消息，保留历史

如果某条消息需要替换或省略，例如溢出恢复时处理失败的 assistant 回复，Pi 可以追加 context_edit 记录。消息很大本身并不会必然触发自动修改。

假设原消息 C 是很长的工具结果，并且已经追加针对 C 的修改记录：

```text
context_edit
├── targetId = C 的记录 ID
└── replacement = 缩减后的内容

下一次构建上下文
→ 遍历选出的记录，找出修改记录
→ 按 targetId 保存到 edits 查找表
→ 处理 C 时根据它的 ID 查找对应修改
→ 使用替换后的消息
```

`replacement = null` 时，投影返回空消息数组，省略该条记录对应的消息。历史仍保留 C 和修改记录，所以以后重新加载 Session 时可以重建相应上下文。

## 5. 判断是否需要压缩，再决定切点

这是两个不同阶段。先确认是否需要压缩，再确定哪些旧消息用于摘要、哪些近期消息保留原文。

```text
提交新提示前 / Agent 运行结束后
→ _checkCompaction()
→ 检查 assistant 的模型、回复时间、投影状态及后续修改
→ 优先判断 overflow 或可恢复的截断
→ 未进入恢复时，计算当前上下文大小
→ shouldCompact()
→ 达到条件时进入 _runAutoCompaction()
```

请求准备和下一轮准备也有阈值检查路径，按需更新上下文。具体 Hook 与虚拟模型路由内部浅看。

<details>
<summary>判断依据与 token 估算</summary>

assistant 回复提供模型、结束状态和 token 用量。旧模型的溢出错误不能直接用于判断新模型；压缩前的旧回复用量也可能不再适用。后续出现 context_edit 时，需要考虑修改后的投影。

如果当前用量不可用，Pi 可以估算最近有效回复用量加后续消息大小；没有有效历史用量时，根据消息内容估算。估算若依赖最近压缩前的用量，需要避免直接拿旧大小判断当前阈值。

</details>

假设模型窗口为 100,000 token，当前上下文为 90,000，`reserveTokens` 为 16,384：

```text
90,000 > 100,000 - 16,384
→ 达到提前压缩阈值（threshold）
→ prepareCompaction()
→ findProjectedCutPoint()
```

寻找切点时，Pi 先得到已有压缩和修改生效后的投影，从前往后收集合法候选位置，再从最新消息往前累计 token。假设希望保留 20,000 token，投影中的各条消息大小为：

```text
A：30,000   B：40,000   C：5,000
D： 5,000   E： 5,000   F：5,000

从后往前累计：
F             →  5,000
E + F         → 10,000
D + E + F     → 15,000
C + D + E + F → 20,000

假设 C 是合法候选，选 C 为切点：
A → B │ C → D → E → F
      ↑
     切点
```

A、B 用于摘要，C 到 F 保留原文。工具结果不能直接作为候选切点，避免从工具结果开始而丢掉相应的工具调用。累计到保留目标后，选择第一个不早于当前位置的候选（找不到则使用最后一个候选），之后还可能调整位置。因此保留目标并不保证实际数量恰好等于设置值。

| 设置 | 默认值 | 用途 |
| --- | ---: | --- |
| `reserveTokens` | 16,384 | 提前压缩时为后续请求预留空间 |
| `keepRecentTokens` | 20,000 | 压缩时希望保留的近期原文大小 |

<details>
<summary>切点把同一轮对话分开怎么办</summary>

假设位置 0 是用户提问，位置 1 是 assistant 工具调用，位置 2 是工具结果，最终切点为位置 1。`firstKeptEntryIndex = 1` 表示从哪里保留，`turnStartIndex = 0` 表示被切开的轮次从哪里开始，`isSplitTurn = true` 表示切点位于一轮对话中间。压缩准备将被切掉的轮次前缀单独组织，帮助后面的保留消息拥有必要的背景。

特殊恢复场景中的切点移动已浅看，通用调整还会向前纳入相邻的、不产生上下文消息的记录。

</details>

## 6. 生成摘要、保存结果并继续 Agent

```text
prepareCompaction()
→ 确定待摘要消息、previousSummary、firstKeptEntryId
→ 扩展可取消或提供结果；默认走 compact()
→ 模型生成摘要
→ appendCompaction()
→ 将摘要和保留起点作为新记录加入 Session
→ _refreshFinalizedContext()
→ buildSessionProjection()
→ 更新 agent.state.messages
```

例如上一节的切点为 C：完整历史追加 Compaction，`firstKeptEntryId` 指向 C。重新构建的上下文为 `[摘要(A、B), C, D, E, F]`。原有历史继续保留。多次压缩时，最新压缩记录优先进入投影，保留范围内出现的旧压缩记录不再重复生成摘要消息。

| 压缩原因 | 后续运行 |
| --- | --- |
| threshold | 提前腾出空间，已完成的回答无需重试 |
| overflow | 已溢出或符合恢复条件的截断；未完成回复时，压缩成功后可以重试 |

同一次溢出恢复只允许一次压缩并重试。再次失败时通过事件报告错误，返回 false 结束此次恢复。自动压缩成功时，是否继续还受 `willRetry` 与排队消息影响。手动压缩同样会走准备、生成摘要、追加记录与刷新上下文的主链。

## 7. 切换分支时，复用同一套上下文构建能力

如果对当前方案不满意，可以导航到历史位置，形成新的分支。

```text
       ┌── D ── E（旧位置）
A ── H ┤
       └── B ── C（目标位置）

navigateTree()
→ collectEntriesForBranchSummary() 找到共同祖先 H
→ 收集离开路径的 D、E
→ 按需调用 generateBranchSummary() 生成摘要
→ 切换 leafId
→ 有摘要时调用 branchWithSummary() 追加 branch_summary
→ _refreshFinalizedContext()
→ 继续 Agent Loop
```

假设 C 为直接导航的目标，生成摘要 S 后，新路径为 A → H → B → C → S，S 的 parentId 指向 C，fromId 指向 E。选择用户消息重新编辑时则回到目标的父记录，并把原问题文字交给编辑器。分支摘要用于携带离开路径的进展；compaction 用于缩短当前上下文。

## 8. 三层数据与未来 Multi-Agent 设计

```text
完整 Session 记录（SessionManager 读写，按配置持久化）
→ 按 leafId 选择分支、应用摘要、应用 context_edit
→ Agent Context（AgentSession 构建更新，Agent Loop 使用和更新）
→ convertToLlm()、Provider 请求格式转换
→ 模型 payload（pi-ai Provider 构建，模型接收）
→ 模型回复与工具结果
→ message_end → 返回 Session 历史
```

SessionManager 和上下文投影把五项能力连接起来。未来实现 Multi-Agent Coding Agent 时，可以借鉴独立的执行历史、上下文管理和任务摘要来组织 Planner、Worker、Reviewer 的运行。Session 内的分支属于同一个历史记录树，子 Agent 的独立 transcript 及其协作方式属于后续学习内容。

本周重点已读：Session 追加与加载、分支路径、上下文投影、context_edit、压缩切点、分支摘要、自动压缩检查与执行主链。浅看或未深入：旧格式迁移细节、特殊溢出切点调整、摘要模型调用与重试内部实现、请求准备 Hook 的细节、相关文档与测试。日常阅读的源码位置和细节见本目录每日学习笔记。
