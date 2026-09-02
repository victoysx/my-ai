---
id: K07-C12-N09
title: 跨系统 Partial、Unknown、对账与补偿边界
type: knowledge
domain: K07-工具调用与协议
topic: 数据库、API 与企业系统集成
level: advanced
status: reviewed
aliases:
  - 企业集成部分成功对账
  - 跨系统 Unknown 收束
tags:
  - agent/integration
  - enterprise/reconciliation
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 跨系统 Partial、Unknown、对账与补偿边界

## 一句话结论

跨系统任务必须逐系统记录预期、attempt、提交点、receipt 和权威状态；partial 是已知发生集合不完整，unknown 是证据不足，二者都不能用“整体失败”覆盖，更不能靠补偿假装物理回滚。

## 适配器事实表

| step | system | intent | attempt | observed technical result | business receipt | authoritative status |
|---|---|---|---|---|---|---|
| 1 | CRM | update lead | a1 | HTTP 200 | lead/v8 | committed |
| 2 | ERP | create draft | a2 | timeout | none | unknown |
| 3 | mail | send notice | not sent | none | none | not_started |

只有逐步事实才能决定：继续、查询、冻结、补偿、人工。总状态可为 `succeeded/failed/partial/unknown/compensating/needs_human`，但必须保留各 step 原状态。

## 对账优先级

1. 目标系统业务 id/idempotency key/资源 version 查询；
2. 供应商异步 task/status endpoint；
3. 事件/inbox/outbox/CDC 与目标账本交叉核对；
4. 适配器 attempt/transport 日志只定位发送过程，不能自证提交；
5. 无法收敛时保留 unknown 并交接具名 owner。

timeout 不等于未执行。HTTP 504、连接 reset 或客户端取消都可能发生在下游提交后；只有权威查询能否定/确认副作用。

## Partial 与补偿边界

- **partial**：某些 step 明确成功/失败，整体不变量未满足；列出已发生与未发生。
- **unknown**：至少一个可能越过提交点的 step 无法确认；在查询前不得自动做可能冲突的补偿/重试。
- **compensation**：新的领域动作，可能因状态、权限、费用、时间和外部受众无法恢复原状，也可能失败。
- **manual repair**：具名 owner 基于事实表选择前向完成、业务补偿、接受残余影响或升级事故。

通用 Saga、补偿状态机和多账本恢复的权威定义在 [[K07-C07-章节导读|C07]]；本页只规定企业适配器必须提供哪些映射键和动态证据。

## 最小可验证场景

Agent 更新 CRM 后创建 ERP 草稿，ERP 响应 timeout。系统冻结后续邮件，通过业务键查询 ERP；若发现草稿已创建，记录 receipt 并继续；若仍未知，交给人工。即使撤销 CRM，也标记为新补偿动作，保留原更新和通知未发的事实。

## 工程契约

- 每个系统有独立 intent/attempt/receipt/status/query locator 和 owner。
- 内部 workflow 状态不覆盖外部权威状态；差异进入 reconciliation case。
- unknown 不换键盲重试，也不提前宣称补偿成功。
- compensation receipt 与主动作 receipt 并列，原事实不可篡改。
- 用户可见结果明确 completed/failed/pending/unknown 项、残余影响和下一责任人。

## 指标与分母

- **跨系统对账一致率**：分子为内部 step 状态与全部可查询外部权威状态一致的事务数；分母为至少越过一个外部提交点且到达对账窗口的事务数；unknown 保留。
- **未决年龄**：对 `unknown/partial/compensating` case 报 P50/P95/最大值和右删失积压；窗口、升级门槛 `calibration_required`。

## 验证清单

- [ ] 每个系统逐步保存 attempt、receipt 和权威查询键。
- [ ] timeout 不被解释为未执行。
- [ ] partial 与 unknown 不混成普通失败。
- [ ] 补偿被描述为可能失败的新业务动作，不是 rollback。
- [ ] 人工接管包含残余影响和具名 owner。

## 项目与面试映射

- [[P1-05-契约与接口|P1]]：实现 IntegrationStepLedger 与 ReconciliationCase。
- [[P3-项目地图|P3]]：在 CRM/ERP/通知三系统工作流演练提交边界故障。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-006：跨系统部分成功怎样补偿并保留责任？|Q-K07-006]]。

## 权威资料与事实边界

- [RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)（英文，核验：2026-09-02）：定义 HTTP status/timeout 等协议语义；不定义企业业务提交点或补偿。
- [CloudEvents 1.0.2](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md)（英文，核验：2026-09-02）：事件表达 occurrence/context，且同一 occurrence 可产生多个 event；不能单独证明跨系统终态一致。

## 关联导航

[[K07-C12-N08-Webhook事件CDC异步一致性与重放|上一页：事件集成]] · [[K07-C12-章节导读|章节导读]] · [[K07-C12-N10-合同测试故障注入观测安全与发布门禁|下一页：发布门禁]] · [[K07-C06-N05-未知结果状态查询对账与责任边界|单调用 Unknown]] · [[K07-C07-章节导读|事务与补偿]]
