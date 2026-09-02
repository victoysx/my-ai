---
id: K17-C05-N06
title: CRM写入DiffSchemaOwnerCAS幂等回执与对账
type: knowledge
domain: K17-业务架构与行业应用
topic: 销售
level: advanced
status: reviewed
aliases: [CRM安全写入合同, CRM Controlled Write]
tags: [sales/crm-write, reliability/idempotency]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# CRM 写入 Diff Schema Owner CAS 幂等回执与对账

## 一句话结论

CRM 写入应提交字段级 diff，而不是重写整条对象；写入前校验 schema、owner、权限和 expected version，写入后保存幂等意图与权威回执。请求重试成功不等于唯一业务效果，`PARTIAL/UNKNOWN` 必须对账。

## 前置知识

- [[K17-C05-N05-会议邮件信号Provenance候选字段与人工确认|候选字段与人工确认]]。
- [[K07-领域地图|工具调用与协议]]：调用层超时与结果语义。
- [[K17-C06-N02-流程实例业务对象版本幂等与终态|业务终态]]。

## 写入变更包

| 字段 | 作用 |
|---|---|
| actor/tenant | 谁代表哪个租户写入 |
| object id/type | 目标 lead/account/contact/opportunity/activity |
| schema version | 校验字段类型、枚举和必填关系 |
| expected version | CAS/乐观锁，防止覆盖并发修改 |
| field diff | old、new、source、reviewer、reason |
| owner check | 确认字段/对象责任人及交接状态 |
| operation/idempotency | 关联同一业务意图和尝试 |
| receipt/result version | 权威系统实际结果和新版本 |
| reconcile query | 超时后如何确认效果 |

## 终态与补偿

```text
PREVIEWED -> CONFIRMED -> SUBMITTING -> SUCCEEDED
                              |-> FAILED
                              |-> PARTIAL
                              |-> UNKNOWN -> RECONCILE / HUMAN_QUEUE
```

重试前应查询权威对象和操作日志。若部分字段已写入，补偿是新的修正动作，必须基于最新版本、重新授权和审计；它不等于回滚历史，也不能删除原始证据。

## 最小可验证示例

销售确认修改阶段与 close date，但同事先更新了 owner。CAS 应拒绝旧版本写入并展示冲突；若服务器超时，先查询对象版本和操作回执，在 `UNKNOWN` 关闭前不得盲目重复提交。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 整对象覆盖 | 同事字段消失 | 检查 field diff 与 expected version |
| schema 漂移 | 枚举写入错误 | 校验 schema/version |
| 重试重复活动 | 一封邮件产生多条记录 | 查服务端幂等作用域与对账 |
| unknown 当成功 | UI 与权威对象不一致 | 查询 SoR 和 result version |

## 验证清单

- [ ] 写入前展示字段级 diff、来源和 owner。
- [ ] schema 与 expected version 在提交时校验。
- [ ] 幂等键绑定对象、动作、字段与版本意图。
- [ ] 权威回执和新对象版本被保存。
- [ ] `PARTIAL/UNKNOWN` 有对账、补偿和人工队列。

## P0–P4 与项目连接

- P0：模拟 schema 变化、并发写、超时和迟到回执。
- P1：实现 diff、CAS、幂等意图与终态台账。
- P2：只对白名单字段做人工确认写入。
- P3：在 [[P3-项目地图|P3-SALES 销售协同系统]]验证 CRM SoR。
- P4：平台复用写入合同，租户配置字段 owner 和权限。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-005：销售 Agent 写 CRM 时怎样保证数据与承诺边界？|Q-K17-005]] · [[QB-K17-业务架构与行业应用#Q-K17-006：办公自动化如何处理跨系统长事务和部门交接？|Q-K17-006]]

回答包含 diff、CAS、幂等、回执、unknown 对账，不能只说“调用 CRM API”。

## 参考资料

1. IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)，核验日期：2026-09-02，Standards Track（2022-06）。**范围与外推边界**：HTTP 方法幂等描述 intended effect，不保证 CRM 业务操作唯一、CAS 正确或跨系统原子性。
2. OMG, [BPMN 2.0.2](https://www.omg.org/spec/BPMN)，核验日期：2026-09-02。**范围与外推边界**：可表达事件与补偿，不提供具体 CRM 写入协议或业务回滚保证。

## 相关导航

上级：[[K17-C05-章节导读|销售]]

前后：[[K17-C05-N05-会议邮件信号Provenance候选字段与人工确认]] · [[K17-C05-N07-报价折扣条款配置有效性审批与承诺边界]]

相关：[[K07-领域地图]] · [[Wiki首页]]
