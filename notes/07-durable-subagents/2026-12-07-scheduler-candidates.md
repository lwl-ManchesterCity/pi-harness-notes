# 2026-12-07：调度检查与候选任务

## 调度标记与候选集合

`#kick()` 设置的 `#dirty` 是调度器整体的“需要检查”标记，不是给某个任务单独打标。`#drain()` 调用 `#reserve()` 检查 scheduler 维护的 `#runnable` 候选集合，符合条件的任务才会启动。

`#track()` 根据已提交的任务记录更新集合：`pending`、`running`、`waiting` 都可能加入候选；`completing` 不在候选集合中，`terminal` 被移出。加入候选只表示需要检查，不保证任务可以运行。

## 等待任务重新成为候选

**假设**父任务 202 等待子任务 203：

```text
父任务 202 提交 waiting 状态，等待 203
  → scheduler 记录等待关系，并将 202 加入候选
  → #kick() 标记需要检查
  → #reserve() 发现 203 尚未结束，暂时移出候选 202

子任务 203 提交 terminal 状态
  → #track() 从 #waiters 找到等待 203 的任务 202
  → 将 202 加回 #runnable
  → #kick() 请求再次检查
  → #reserve() 再判断 202 是否可以运行
```

`#waiters` 保存等待关系；子任务结束时，`#waiters.get(id)` 找到等待它的任务，`#runnable.add(waiter)` 将这些任务加入候选。调度检查还可由 `resume()` 等其他情况触发，不仅由任务状态变化触发。

## 从候选检查到启动

以正常生成任务为例：

```text
任务变化提交 → scheduler 收到通知 → #kick() 请求检查
  → #drain() 调用 #reserve() 检查候选任务
  → 检查记录是否存在、是否收尾、是否已有执行；不适合则跳过
  → 检查是否仍在等待其他工作；是则暂时移出候选
  → 根据当前任务的取消标记选择 run 或 abort
  → 正常运行时检查上级是否有取消意图；有则等待取消传播
  → 根据任务类型从 registry 查找可用任务定义
  → 预留任务：当前例子 pending → running，checkpoint 保持 prepare
  → 创建 invocation，放入 reservations 列表
  → #reserve() 返回列表；#drain() 逐个交给 #start()
  → #start() 根据 mode 调用 #run() 或 #runAbort()
```

这是正常主路径；定义不可用时取消处理等边缘情况未深入。任务版本迁移可能改变 checkpoint，因此“保持 prepare”只适用于当前例子。`invocation` 是任务本次执行的信息，`reservations` 收集准备交给 `#drain()` 的预留结果。

## 执行 checkpoint 对应的阶段

任务定义中的 `phases` 写明每个阶段执行的代码，例如 `GenerationTask` 的 `prepare` 和 `request`。任务记录中的 checkpoint 保存当前阶段，例如 `{ phase: "prepare", attempt: 1 }`。scheduler 的 `#run()` 根据 `checkpoint.phase` 找到并执行定义中对应的阶段函数：任务定义提供代码，checkpoint 表示当前进度。

### prepare 到 request 的顺序

```text
① scheduler 取出执行前的 checkpoint：prepare
② 执行 prepare 阶段
③ prepare 内部通过 commit 提交新 checkpoint：request
④ prepare 返回
⑤ scheduler 把步骤 ① 的旧 checkpoint 记到 previous
⑥ 下一轮将 previous 和当前已保存的 checkpoint 比较
```

下一阶段由任务阶段代码提交，而不是 scheduler 保存 `previous` 后才修改。阶段正常返回且任务仍在运行时，checkpoint 变化表示有持久化进展，可以继续；如果完整 checkpoint 没变化，scheduler 将任务标为 `faulted`，避免阶段反复运行而没有进展。任务进入 waiting 或结束时按对应状态处理，不套用这一比较。

比较的是整个 checkpoint，而不是只比较 `phase`。**假设例子**：一个自定义任务的 checkpoint 从 `{ phase: "check", index: 0 }` 变为 `{ phase: "check", index: 1 }`，阶段名没变，但进度字段变化，也属于进展。这个 `index` 是示例字段，不是 `GenerationTask` 的实际字段。

## 阶段之间检查任务定义

任务阶段正常推进后，scheduler 刷新 registry 快照，并通过任务类型重新查找定义。任务运行期间 registry 中该类型对应的定义可能被替换；若定义没有变化，继续用当前定义执行下一阶段。若有变化，后续代码判断能否交给新定义。新定义指执行代码的定义被替换，不是创建新任务或修改 checkpoint。

## request 阶段与状态位置

`prepare` 已通过 commit 保存 `request` checkpoint，包含尝试次数、模型、上下文截止位置和请求选项。scheduler 按 checkpoint 的 `phase` 调用 `request` 阶段，request 先读取这些信息。

两处状态要区分：Task checkpoint 保存 `phase: "request"`、`attempt` 和请求信息；Conversation 的 `LiveDoc` 保存当前生成状态。进入 request 时，Pi 在一次 commit 中处理可能存在的旧部分回复，并设置 `live.generation = { attempt }`。这一步记录当前尝试次数，并非重新把 checkpoint 更新为 request。

## 下次阅读位置

`packages/durable/src/harness/generation.ts` 的 `request` 阶段：已看到读取 checkpoint 和更新 `LiveDoc`；接下来追踪请求准备。
