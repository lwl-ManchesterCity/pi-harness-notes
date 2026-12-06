# 2026-12-06：排队输入与生成任务

## 今天的目标

追踪排队输入如何进入 Conversation，以及 Pi 如何为它创建生成任务。

## 队列处理

`applyBoundary()` 先把选中的输入追加到 Conversation，关联原提交 ID 和新 Entry ID，再从 inbox 移除已处理项目。移除时按数组索引从大到小，避免删除前面的元素导致后续索引变化；这不是倒序处理输入。

## 两条不同的 Entry 与事务

**假设例子**：Agent 完成“修改登录功能”，而“检查测试”正在队列中等待。在 `answer()` 的这一条路径中，一次 `runtime.commit()` 可以包含：

1. 追加上一项工作的回答，例如“登录功能已修改”，生成 assistant Entry。
2. 从队列取出“检查测试”，生成另一条 user Entry，关联提交记录并从队列移除。
3. 结束上一项运行；如果取出后续输入，创建生成任务并更新 `live.run`。

这两条 Entry 不同：一条是上一项的回答，另一条是新输入。本次事务内的变化作为一组提交；提交失败时不会部分生效。之前已经成功提交的数据不属于这次事务，不会因此回滚。

## 从输入到任务的链路

下面的 ID 和内容是**假设例子**：

```text
① 队列里取出输入：提交 ID 101，“检查测试”
        ↓
② 为它创建 GenerationTask，Pi 分配任务 ID 202
        ↓
③ 组装任务记录：任务 202、所属 Conversation、初始 checkpoint prepare
        ↓
④ 放进本次事务，尚未正式保存
        ↓
⑤ 将任务 ID 202 返回给 startRun()
        ↓
⑥ startRun() 更新 live.run：任务 202 处理输入 101
        ↓
⑦ 外层 commit 提交这组变化
        ↓
⑧ scheduler 后续找到并启动可运行的任务
```

输入 ID 标识这次提交；任务 ID 标识生成任务。`GenerationTask` 的任务 `input` 是空对象，提交 ID 保存在 `live.run.inputs`。初始 checkpoint 为 `{ phase: "prepare", attempt: 1 }`，表示从准备阶段开始。创建任务不等于执行任务；scheduler 启动的具体过程尚未细读。

## Scheduler 监听提交

`TaskScheduler.open()` 通过 `session.observeCommits()` 注册回调。之后 Session 成功提交变化时，scheduler 的 `#observe()` 收到提交内容；其中包含任务创建或状态变化时，scheduler 可以更新对任务的跟踪。收到通知不等于任务已经启动，是否可运行仍需后续调度判断。

```text
scheduler.open() 注册监听
  → Session 成功提交任务变化
  → scheduler.#observe() 收到变化
  → 后续调度判断
```

监听持续有效：每次提交各自调用 `#observe()`；一次回调返回不代表停止监听。`#observe()` 对本次任务变化更新跟踪，然后通过 `#kick()` 请求重新检查是否有任务可运行。检查不等于必然启动；例如等待子任务的任务需要继续等待。任务变化也不是唯一的检查触发方式，`resume()` 同样会触发。

`#kick()` 先设置 `#dirty = true`，标记有变化需要检查；在调度已启用、未关闭且没有检查正在进行时，用 `queueMicrotask()` 安排 `#drain()`。这样当前同步的提交通知先处理完，再尽快异步检查；不是等待固定时间。正在检查或调度未启用等情况下，这次调用不会重复安排检查。

```text
任务状态变化并提交
  → scheduler 收到通知并标记需要检查
  → 当前通知处理结束
  → 已安排的 #drain() 执行调度检查
```

## 下次阅读位置

已读到 `packages/durable/src/harness/scheduler.ts` 的 `#kick()`；下次继续看 `#drain()` 如何检查和启动任务。
