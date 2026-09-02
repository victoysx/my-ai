---
id: K04-C10-N04
title: Saga补偿不可逆与未知结果
type: knowledge
domain: K04-Agent系统架构
topic: 幂等重试和补偿
level: advanced
status: reviewed
aliases:
  - Agent Saga恢复
  - 补偿与人工修复
tags:
  - consistency/saga
  - reliability/compensation
  - operations/manual-remediation
created: 2026-08-24
updated: 2026-08-24
---

# Saga补偿不可逆与未知结果

## 一句话结论

Saga 把长业务流程拆成可独立提交的本地事务，并在失败后选择继续正向完成或执行新的补偿事务；补偿不抹去历史、可能不可逆或失败，任何 unknown 步骤必须先对账，无法证明自动恢复安全时转入有 owner、有证据的人工修复。

## 前置知识

- [[K04-C08-N01-模块责任状态所有权与服务边界]]：每个 Saga 步骤只由本地状态 owner 提交。
- [[K04-C09-N01-检查点内容与一致性切面]]：恢复点包含步骤、动作账本、版本和控制纪元。
- [[K04-C10-N01-错误分类与重试资格]]：unknown 不能被当作明确失败。
- [[K04-C10-N02-幂等键去重窗口与并发]]：forward 与 compensation action 都需独立幂等身份。

## 解决的问题

退款已提交、通知失败、工单又已关闭时，不存在一个跨系统 ACID rollback。机械按逆序调用“undo”可能在退款其实 unknown 时再扣款，或在用户已收到邮件后假装历史被撤销。对于生产变更，删除数据、触发外部发布或人类已经行动的步骤更无法还原。

本页设计可恢复 Saga：每一步的本地事务、权威结果、补偿语义和不可逆点明确；协调器持久化决策但不篡改各 owner；失败时优先选择能完成业务目标的 forward recovery，补偿与人工修复均作为新动作审计。

## 准确定义与术语

| 术语 | 定义 | 关键限制 |
|---|---|---|
| saga | 可交错执行的一系列本地事务及其失败恢复协议 | 不提供全局隔离/原子可见性 |
| forward action | 推进目标的一个本地业务事务 | 有独立 owner/action ID |
| compensating action | 对已提交影响进行业务修正的新事务 | 不等于物理回滚 |
| forward recovery | 修复条件后继续完成剩余目标 | 常适合不可逆/昂贵撤销步骤 |
| backward recovery | 对已完成步骤执行补偿以回到可接受业务状态 | 未必回到原始状态 |
| pivot | 之后不能安全补偿或应承诺完成的关键点 | 之前/之后策略不同 |
| compensable step | 有获批补偿可将业务带到可接受状态的步骤 | 补偿本身可能失败 |
| retriable step | 在幂等和预算约束下可继续尝试到完成的步骤 | 不代表无限重试 |
| irreversible step | 物理、法律、外部或人类影响无法真正撤回 | 只能缓解/补救/人工 |
| manual remediation | 自动协议无法证明安全时，由授权人员按 runbook 修复 | 需 fencing、审批和审计 |

## 核心机制

### 1. 为每步定义 forward、compensation 与 authority

```yaml
# 模拟教学 Saga 定义，不是真实流程
saga_step:
  step_id: close_ticket_demo
  owner: ticket_domain_demo
  forward_action: CloseTicket
  forward_idempotency_scope: ticket_demo
  authoritative_query: GetTicketState
  compensation_action: ReopenTicket
  compensation_preconditions:
    - ticket_not_merged_demo
  irreversible_effects:
    - notification_already_seen_possible_demo
  timeout_result: unknown
  approval_state: blocked_not_ready
```

每步记录输入版本、action ID、owner reference、前置/后置条件、错误分类、补偿和人工 runbook。示例均为模拟；真实权限和自动化策略未批准时为 `blocked_not_ready`。

### 2. 协调器保存状态机，不冒充 owner

```mermaid
stateDiagram-v2
    [*] --> executing
    executing --> waiting: async/approval
    waiting --> executing: fact received
    executing --> reconciling: result unknown
    reconciling --> executing: authority confirms safe continuation
    executing --> compensating: failure policy
    compensating --> compensated
    compensating --> remediation_required: compensation failed/expired
    executing --> completed
    reconciling --> remediation_required: cannot prove result
```

协调器状态是流程视图；步骤是否成功由对应 owner 及外部权威证明。消息 ACK、worker finished 或模型文本不能直接推进业务终态。

### 3. unknown 先对账，再决定方向

对已发送步骤保存 action ID、payload digest、owner operation ref 和 send state。按权威查询得到：已完成则继续；明确未执行且仍符合前置条件才可重试；明确拒绝则按策略停止/补偿；仍 unknown 则等待、升级或人工。不得同时发 forward retry 与 compensation，避免两个方向都生效。

### 4. 优先 forward recovery 的条件

当已完成影响不可逆、补偿风险更高、目标仍合法且剩余步骤可安全执行时，修复依赖/权限后继续正向完成通常更合理。例如生产配置已部分发布，优先完成一致发布或受控修复，而非盲目回滚到已不存在的旧环境。

forward recovery 仍受新鲜审批、版本、deadline 和风险门约束；原批准范围失效时为 `blocked_not_ready`。

### 5. 补偿是独立、可失败、可重试的新 action

每个 compensation 有自己的 action ID、payload digest、owner、幂等、权限、retry budget 和权威查询，并关联 `compensates: forward_action_id`。补偿结果可能为 succeeded、rejected、unknown 或 failed；失败不会删除原步骤证据，而是进入下一个恢复/人工状态。

补偿次序通常考虑依赖逆序，但业务可并行或有自定义顺序。不能仅按代码 stack 逆序：库存释放可能可并行，资金返还可能需等取消确认，通知撤回可能根本不可能。

### 6. 显式识别 pivot 与不可逆影响

- 在 pivot 前尽量安排易补偿、可保留/预留的步骤。
- pivot 后步骤设计为可重试/forward recovery，减少半承诺状态。
- 不可逆步骤需更强审批、预演、范围限制和人工回退方案。
- “发送道歉邮件”“发起反向交易”“新建修复工单”是补救，不是抹掉已发生事件。

不可逆分类必须由业务/法律/运维 owner 确认，不能只由开发者看 API 名称决定。

### 7. 处理并发 Saga 与外部变化

补偿执行前重读 owner version 和前置条件；其他流程可能已修改同一订单、工单或生产资源。使用条件写/fencing 防止旧协调器覆盖新事实。若补偿前置条件不再成立，不强行恢复旧快照，转 alternative compensation 或人工裁决。

### 8. 人工修复是正式终态路径

人工队列项至少包含 tenant/task/run/saga/action 身份、当前 owner 状态、unknown/失败步骤、原始与补偿 action、审批/权限、证据引用、建议操作、禁止操作和 SLA owner。接管时提升 control epoch/租约，自动 worker 停止写；完成后由权威查询验证并记录决策者和结果。

真实人工响应时限、角色和权限均需批准；未批准为 `blocked_not_ready`。

## 最小可验证示例

> [!example] 模拟教学：退款与工单 Saga
> 状态、金额、动作与策略均非真实业务；自动补偿在 owner/权限/对账门通过前为 `blocked_not_ready`。

```yaml
saga_id: saga_demo_refund_4
steps:
  - forward: ApproveRefund
    result: succeeded
    action_id: act_demo_approve
    compensation: RevokeApproval
  - forward: SubmitRefund
    result: unknown
    action_id: act_demo_submit
    authority_ref: refund_demo_44
    compensation: SubmitReversal
  - forward: CloseTicket
    result: not_started
decision:
  next: reconcile_submit_refund
  forbidden:
    - retry_with_new_action_id
    - submit_reversal_before_authority_result
```

若对账证明退款已结算，流程可继续关闭工单或按业务决定新建反向交易；若证明未提交且批准仍有效，可用同 action 重试；持续 unknown 则人工升级。任何情况下都不能把“补偿计划已创建”报告成“资金已恢复”。

### 失败注入

- forward 提交成功后丢响应，验证协调器先 reconciling，不并发补偿。
- compensation 提交后 timeout，验证产生 compensation unknown 而非重复新 action。
- 补偿前外部 owner version 改变，验证条件写拒绝并转人工。
- 人工接管后旧 worker 恢复，验证 control epoch/fencing 拒绝其写入。
- 不可逆通知已被阅读，验证系统只记录补救，不宣称撤回历史。
- 恢复时使用旧 Saga 定义，验证 manifest/version 门禁要求迁移或原版本解释。

## 方案权衡与适用边界

- choreography 减少中央协调器依赖，但跨事件推断流程和补偿顺序更难；orchestration 提高可见性却可能成为控制瓶颈。
- forward recovery 能保留已投入工作，却可能延长不一致窗口；backward recovery 更快收敛但补偿可能昂贵或不真实。
- 预留/确认模式可减少补偿，但占用资源、需要过期和确认协议。
- 自动补偿缩短恢复时间，也扩大自动化权限和错误半径；高风险/不可逆步骤应更保守。
- Saga 提供原子性恢复意图，不天然提供隔离；其他事务可观察并改变中间状态。
- 人工修复不是系统失败的遮羞布，而是无法证明自动安全时的正式控制；仍需演练和容量规划。

## 常见失败与排查

| 失败 | 信号 | 排查与纠正 |
|---|---|---|
| 补偿当 rollback | 审计历史被覆盖 | compensation 新 action + 关联 |
| timeout 立即补偿 | forward 与 reverse 都生效 | unknown 先权威对账 |
| 所有步骤逆序 undo | 业务依赖/并行关系错误 | 每步定义补偿图与前置条件 |
| 补偿无幂等 | 恢复后重复反向动作 | 独立 action ledger/digest |
| 忽略不可逆影响 | 通知/发布被虚假“撤回” | pivot、缓解和人工方案 |
| 协调器写所有状态 | owner 事实被流程覆盖 | owner 查询/事实驱动推进 |
| 补偿失败无状态 | Saga 永久卡住 | unknown/failed/remediation 状态 |
| 人工与自动并发 | 修复被旧 worker 覆盖 | control epoch、租约和 fencing |

## 验证清单

- [ ] 每个步骤有 owner、本地事务、forward action 和权威查询。
- [ ] forward/compensation action 均有独立 ID、digest、幂等与审计。
- [ ] Saga 状态与各 owner 业务状态分离且可关联。
- [ ] timeout/断连先进入 unknown 对账，不同时 forward retry 与 compensation。
- [ ] forward recovery、backward recovery 的选择条件和批准明确。
- [ ] compensation 前重验权限、版本、前置条件和外部变化。
- [ ] pivot、不可逆影响和补救限制由业务/风险 owner 确认。
- [ ] 补偿失败/unknown/过期均有下一状态与人工 owner。
- [ ] 人工接管具备证据包、control epoch、fencing 和权威验收。
- [ ] 模拟流程已标注；未批准补偿/人工门槛为 `blocked_not_ready`。

## 项目映射

- [[P0-项目地图|P0 最小可用 Agent]]：先用少量显式步骤账本与人工修复，不急于通用 Saga 引擎。
- [[P2-项目地图|P2 知识与检索 Agent]]：报告发布/通知失败可 forward 修复，证据删除等不可逆动作受门禁。
- [[P3-项目地图|P3 业务场景系统]]：退款、工单和审批分别由 owner 提供 forward/compensation/query 契约。
- [[P4-项目地图|P4 平台与多 Agent]]：平台提供 Saga state、action ledger、定时器、对账、fencing 与人工队列。

## 高频面试追问

1. **Saga 与分布式事务有什么区别？**
   - Saga 让本地事务逐步提交并以补偿恢复，不提供全局锁、瞬时原子可见或天然隔离。
2. **补偿是不是回滚？**
   - 不是；它是新的业务事务，只能把系统带到可接受状态，历史和外部影响仍存在。
3. **什么时候优先 forward recovery？**
   - 已完成影响不可逆/补偿更危险，且目标仍合法、剩余步骤可安全完成时。
4. **timeout 后能立即补偿吗？**
   - 不能；forward 可能已成功，需用同 action 对账，否则正反动作可能都生效。
5. **pivot 是什么？**
   - 流程中越过后不宜补偿、应承诺正向完成的关键步骤；其前安排可补偿步骤，其后偏可重试步骤。
6. **人工修复如何避免与自动流程冲突？**
   - 接管时提升 control epoch/fencing，冻结自动写，并以 owner 权威状态验收结果。

## 参考资料

1. Hector Garcia-Molina, Kenneth Salem, [Sagas](https://www.cs.princeton.edu/techreports/1987/070.pdf), 1987，访问日期：2026-08-24。原始论文定义长事务分解与补偿事务。**外推边界**：不直接提供现代微服务编排、Agent action ledger、权限、unknown 对账或人工运行手册。
2. Pat Helland, [Life beyond Distributed Transactions: an Apostate's Opinion](https://dl.acm.org/doi/10.1145/3012426.3025012), 2007（ACM Queue 重刊 2017），访问日期：2026-08-24。讨论实体边界、消息、不变性与跨事务协作。**外推边界**：观点论文不构成本项目 exactly-once、补偿正确性或产品批准。
3. Microsoft Azure Architecture Center, [Compensating Transaction pattern](https://learn.microsoft.com/azure/architecture/patterns/compensating-transaction), 访问日期：2026-08-24。讨论补偿步骤可失败、可并行、顺序不必简单逆序及人工介入。**外推边界**：云架构模式不定义本项目业务补偿语义、权限或执行阈值。
4. Microsoft Azure Architecture Center, [Saga distributed transactions pattern](https://learn.microsoft.com/azure/architecture/reference-architectures/saga/saga), 访问日期：2026-08-24。说明 choreography/orchestration 和补偿式跨服务事务。**外推边界**：参考架构不提供全局隔离，也不证明具体消息/数据库配置可靠。
5. Leslie Lamport, [Time, Clocks, and the Ordering of Events in a Distributed System](https://doi.org/10.1145/359545.359563), 1978，访问日期：2026-08-24。提供分布式事件偏序基础。**外推边界**：不定义 Saga 补偿次序、业务 owner 或人工修复。

## 相关导航

高频考点：[[A-K04-009-工具副作用的幂等未知结果与补偿]] · [[QB-K04-Agent系统架构#Q-K04-009：工具副作用如何处理幂等、未知结果与补偿？|题卡 Q-K04-009]] · [[高频问答]]

上级：[[K04-C10-章节导读|幂等重试和补偿]]

前后：[[K04-C10-N03-退避抖动重试预算与风暴]]

相关：[[K04-C09-N04-人工恢复审计与演练]] · [[K04-C08-N01-模块责任状态所有权与服务边界]] · [[K04-C06-N04-事件驱动一致性毒消息与重放]] · [[P3-项目地图|P3 业务场景系统]] · [[面试导航]]
