# 2026-11-28：分支摘要记录

切换分支时如已生成摘要，`navigateTree()` 将新位置、旧分支摘要及附加信息交给 `branchWithSummary()`。它在新位置之后追加一条 `branch_summary` Session 记录，返回新记录 ID；调用方再用 `getEntry(id)` 取回完整的摘要记录，不是取回旧分支的完整原文。

假设从 D 切换到 C，新摘要记录的 `parentId` 指向 C，表示它接在 C 后面；它自己也有独立的 ID。沿摘要记录向父记录回溯即可还原新分支路径，旧分支 D 的原记录仍保留。

`branchWithSummary()` 先检查新位置存在（根位置除外），保存旧 leaf ID 为 `fromId`，切换到新位置，然后创建摘要记录：`parentId` 是新位置，`fromId` 是离开的旧位置。`_appendEntry()` 将记录加入内存、更新索引和 `leafId`，启用持久化时还会经 `_persist()` 写入文件，最后返回摘要记录 ID。

`leafId` 是当前 Session 中当前位置的记录 ID，不是文件 ID。追加摘要后它指向摘要记录；构建上下文可从该记录沿 parentId 回溯，后续新记录通常接在该位置之后。内存模式不写文件。

导航更新 Session 后，`_refreshFinalizedContext()` 根据当前 SessionManager 的记录和 `leafId` 重建消息并更新 Agent 上下文，避免继续使用切换前分支的消息。

## 自动压缩检查入口

`_checkCompaction()` 接收 assistant 消息以检查回复状态和用量；当前上下文及分支记录从 AgentSession 持有的 Agent 和 SessionManager 获取，不必作为完整 context 参数传入。

提交新提示前，`_prepareRun()` 先查找当前消息中最近的 assistant 回复；找到才传给 `_checkCompaction()`，没有则跳过这个检查。运行结束后的检查使用本次 assistant 回复及工具结果。请求准备过程中还有独立的阈值检查路径，不能将“没有上一条回复”理解为所有检查都不会发生。

`_checkCompaction()` 先检查自动压缩是否启用；未启用则返回 false。接着检查中止回复：如果 `skipAbortedCheck` 为 true 且 assistant 的 stopReason 是 `aborted`，就跳过本次检查；开关为 false 时，即使回复中止也继续检查。提交新提示前的调用传 false，运行结束后的调用传 true。
