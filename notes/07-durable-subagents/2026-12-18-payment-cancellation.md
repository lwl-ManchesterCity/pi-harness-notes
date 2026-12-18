# 2026-12-18：取消支付与已完成支付的补偿

## 纠正：不是所有子任务的扣款都会被取消清理

此前“用户取消 Checkout → 子任务清理已有影响”说得不够准确，容易误解为所有子任务的扣款都会还原。实际需要区分任务状态。

**假设**取消 Checkout 时有两个支付任务：

```text
Payment A：已记下模拟扣款，但尚未 completed
  → 收到取消 → 执行自己的 abort
  → 从 charged 集合移除卡片，模拟退款 → 保存 aborted

Payment B：已经 completed，之前已记下模拟扣款
  → 本次取消不会再让 B 执行 abort
  → 示例没有另外展示对 B 进行退款
```

Payment 的模拟扣款是将卡片加入内存集合 charged；abort 会尝试删除该卡片。若尚未记入集合则没有扣款记录可删除。这是示例模拟行为，不是真实银行退款。

所以更准确的链路是：

```text
主动取消 Checkout → 取消它拥有的尚未结束支付任务
  → 被取消的支付任务通过自己的 abort 清理它已产生的模拟扣款
  → 等子任务结束 → Checkout 保存 aborted
```

如果某个支付已完成，是否退款由业务需求决定。如果业务要求整笔结账失败或取消时撤销所有已完成扣款，就需要额外设计补偿流程，例如为已成功扣款创建退款任务并等待结果。这个补偿方案是设计示例，不是当前源码已经实现的行为。任务失败触发 failFast 时，同样不能假定已经完成的支付会通过取消自动退款。

## 前台子 Agent 的等待与取消

前台示例中，主生成任务等待 subagent ToolTask；工具向子 Conversation 提交任务后等待回答，再返回工具结果。子 Conversation 创建时指定当前 ToolTask 为所有者。

```text
主 Conversation → subagent ToolTask 201 → 子 Conversation 300 → 子会话中的工作
```

取消 ToolTask 201 时，取消沿所有权传播到它拥有的子会话中的工作。已经结束的操作若需要撤销，仍须由具体业务设计补偿，不能假设取消会自动还原。

## 后台 Anchor 的创建与边界

后台示例中，主模型调用 subagent 工具并选择 spawn 新建 reader；工具检查名册确认名字不存在后，在一次提交中创建后台 Anchor、由 Anchor 拥有的子 Conversation，并记录名字到子会话的映射，同时创建后台 Reporter 处理消息。

```text
主 Conversation
  ├─ 后台 Anchor（background: true）
  │    └─ reader 的子 Conversation → 子 Agent 的工作
  └─ 后台 Reporter → 提交任务、等待回答、回报主会话
```

Anchor 是子 Conversation 的所有者，提供后台边界；它本身很快完成，Reporter 是另一个任务。主会话普通等待空闲和普通取消默认不跨过后台边界；这不意味着独立线程或进程。可通过 stop 直接取消子会话当前工作，也可显式要求取消跨后台边界。

子 Conversation 创建时记录 `ownership: { kind: "task", taskId: anchor }`。假设 Anchor ID 为 201、子 Conversation ID 为 300：子会话的 ownership 指向 Anchor 201，表示谁拥有它；主会话名册记录 reader → Conversation 300，用于按名字找到它。所有权和名册映射是两条不同信息。

send 给已有 reader 发消息时复用原有子 Conversation，不创建新 Anchor；检查通过后为这条消息创建新的后台 Reporter。stop 和 status 不创建 Anchor 或 Reporter；spawn 名字已存在时返回提示，不重复创建。
