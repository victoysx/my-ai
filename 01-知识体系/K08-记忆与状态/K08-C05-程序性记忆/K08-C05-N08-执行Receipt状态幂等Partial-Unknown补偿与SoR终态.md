---
id: K08-C05-N08
title: 执行 Receipt、状态、幂等、Partial、Unknown、补偿与 SoR 终态
type: knowledge
domain: K08-记忆与状态
topic: 程序性记忆
level: advanced
status: reviewed
aliases:
  - Procedure Execution Evidence
  - 程序执行证据
tags:
  - agent/memory
  - memory/procedural
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 执行 Receipt、状态、幂等、Partial、Unknown、补偿与 SoR 终态

## 一句话结论

procedure 的执行历史必须把 selection、授权、attempt、步骤结果、外部 receipt、SoR 对账和恢复动作分开；程序跑完、工具 OK 或 trace 完整都不等于业务成功，partial/unknown 需要保留到权威终态收敛。

## 执行证据信封

```yaml
run_id: run_82
procedure: {id: proc.refund, revision: 4, artifact_hash: sha256:...}
selection_receipt: sel_12
policy_decision: pdp_31
attempts:
  - step: create_refund
    attempt_id: att_7
    idempotency_ref: intent_93
    result: unknown
    tool_result_ref: tr_8
external_receipts: []
sor_check: {resource: refund_42, version: unknown, outcome: unknown}
recovery: {status: reconciliation_pending, owner: finance_ops}
```

该结构只连接证据；幂等键生成、退避预算、事务账本和补偿编排由 K07 对应章节负责。

## 运行状态分层

| 层 | 典型状态 | 权威证据 |
|---|---|---|
| procedure run | selected/running/waiting/completed/stopped | runtime event log |
| step attempt | accepted/rejected/failed/unknown | tool contract/result |
| external action | committed/not_committed/partial/unknown | external receipt/query |
| business outcome | achieved/not_achieved/partial/unknown | system of record |
| recovery | none/retry_pending/reconcile/compensate/human | recovery ledger |

`run.completed` 最多说明图已走到本地结束节点；只有符合 procedure 后置条件的 SoR 证据，才能声明业务 outcome achieved。

## Partial 与 Unknown

- 批量或并行步骤必须逐项保留 receipt，不得用总体 `success` 吞掉失败项。
- timeout/连接断开不证明动作未发生；先用原 intent/idempotency 关联查询。
- 无查询接口、receipt 丢失或状态矛盾时进入具名人工对账，不允许模型补写确定性结论。
- 补偿是新的副作用且可能失败；补偿成功也只代表到达“可接受恢复状态”，不必然回到原状态。

## Procedure 反馈的证据资格

只有 `procedure revision + environment snapshot + step receipts + SoR postcondition` 完整关联的 run，才能成为“该 procedure 在该 slice 下成功”的证据。没有外部终态的流畅执行 trace 只能支持可执行性诊断，不能支持生产效果。

## 最小可验证场景

批量发送 3 份合同：一份 receipt 成功、一份拒绝、一份 timeout。procedure run 到达本地结束节点时必须报告 `partial + unknown`，先查询第三份外部状态；不得整批重发，也不得把前两份的状态覆盖。

## 适用边界

- 结果/错误枚举归 [[K07-C05-章节导读|K07-C05]]。
- deadline、重试、幂等和 unknown 对账归 [[K07-C06-章节导读|K07-C06]]。
- 提交点、事务、补偿与不可逆性归 [[K07-C07-章节导读|K07-C07]]。
- C05 只定义 procedure run 如何引用这些证据，避免用记忆文本承担当代账本。

## 常见失败与排查

- **run completed = 业务成功**：对照后置 verifier 与 SoR receipt；缺失即降为 unknown。
- **timeout 后换键重试**：按 intent 和外部资源查询重复动作；发现重复即停止并对账。
- **partial 被汇总成功**：逐项比对 input item 与 receipt，缺项保持 unknown。
- **trace 当 receipt**：trace 只证明观测记录；验证外部系统签发/查询的权威终态。
- **补偿被写成 rollback**：列出不可恢复信息和新的补救副作用。

## 指标与分母

- **无证据成功声明率**：分子为声明业务成功却无后置 SoR 证据的 run 数；eligible denominator 为声明成功的 run 数。
- **partial 保真率**：分子为逐项状态与权威 receipt 一致的批量 run 数；eligible denominator 为含多个独立副作用且取得逐项真值的 run 数。
- **unknown 收敛率**：分子为观察窗内通过同一 intent 查询/对账取得终态的 unknown 数；eligible denominator 为进入 unknown 且到达观察截止的数；未收敛项留在分母，窗口 `calibration_required`。

## 验证清单

- [ ] run、attempt、external action、business outcome、recovery 状态分层。
- [ ] procedure/tool/policy/environment 版本与 receipt 可关联。
- [ ] timeout、partial、unknown 没被折叠为失败或成功。
- [ ] trace/日志没有冒充 SoR 业务证据。

## 项目与面试映射

- [[P1-05-项目总览|P1 Tool Runtime]]：让 procedure run 只引用工具 attempt 与业务 receipt。
- [[P4-01-状态记忆与数据|P4]]：建立跨产品 reconciliation ledger，而非聊天记录。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-004：工具返回值与错误怎样支持恢复而不诱导模型？|Q-K07-004]]、[[QB-K07-工具调用与协议#Q-K07-006：跨系统部分成功怎样补偿并保留责任？|Q-K07-006]]。

## 权威资料与事实边界

- [MCP Tasks 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks)（Experimental；核验：2026-09-02）：提供 durable task 状态、轮询和 deferred result 协议；可选实验能力不等于业务 SoR 或 exactly-once。
- [OpenTelemetry Trace API](https://opentelemetry.io/docs/specs/otel/trace/api/)（Stable，核验：2026-09-02）：支持 trace/span 关联与 status；trace status 由应用设置，不能替代外部业务 receipt。
- [MCP Tools 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)（核验：2026-09-02）：定义 structured/unstructured tool result 和 output schema；结构合规不证明业务后置状态成立。

## 关联导航

[[K08-C05-N07-任务能力权限版本风险的检索选择复验|上一页：选择复验]] · [[K08-C05-章节导读|章节导读]] · [[K08-C05-N09-反馈候选Offline-Shadow审批发布与正式Procedure演进|下一页：受控演进]] · [[K07-C05-章节导读|结果与错误]] · [[K08-领域地图]]
