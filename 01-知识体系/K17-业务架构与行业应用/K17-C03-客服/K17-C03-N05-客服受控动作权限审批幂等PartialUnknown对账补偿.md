---
id: K17-C03-N05
title: 客服受控动作权限审批幂等PartialUnknown对账补偿
type: knowledge
domain: K17-业务架构与行业应用
topic: 客服
level: advanced
status: reviewed
aliases: [客服动作安全合同, Customer Service Controlled Actions]
tags: [customer-service/action, reliability/reconciliation]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 客服受控动作权限审批幂等 Partial Unknown 对账补偿

## 一句话结论

退款、改签和账户变更必须绑定认证主体、业务对象与版本、金额/权益、原因、政策、批准和幂等意图；工具返回 accepted 不等于外部成功，`PARTIAL/UNKNOWN` 必须先对账，补偿是新的受控动作而不是历史回滚。

## 前置知识

- [[K17-C03-N02-客服身份AccountOrderTicket-SoR与最小披露|身份与对象 SoR]]。
- [[K07-领域地图|工具调用与协议]]：调用层结果语义。
- [[K17-C06-N06-跨系统PartialUnknown对账补偿与异常队列|跨系统长事务]]。

## 动作合同

| 字段 | 要求 |
|---|---|
| actor/subject/tenant | 执行主体与客户主体分开记录 |
| action/object/version | 退款/改签/变更作用于哪个当前对象 |
| amount/entitlement | 金额、币种、数量、权益和影响范围 |
| policy/exception | 适用政策版本、条款、例外与理由 |
| approval | 批准主体、权限范围、对象 hash、有效期 |
| operation/idempotency | 业务意图、尝试、去重作用域和期限 |
| receipt | 权威系统结果、对象新版本和资金/权益状态 |
| reconcile | 超时后查询哪些 SoR 证明效果 |
| compensation | 可执行修正动作、残留影响和 owner |

金额/权益阈值和批准时限必须来自 `contract`/`policy`；无现场证据写 `calibration_required`。

## 终态

```text
PREVIEWED -> CONFIRMED -> SUBMITTING -> SUCCEEDED
                              |-> FAILED
                              |-> PARTIAL
                              |-> UNKNOWN -> RECONCILE / HUMAN_QUEUE
```

重试成功只证明某次请求返回成功，不证明全链路唯一业务效果。退款到账、票务重开、账户同步等下游状态需分别对账；补偿也可能失败或无法消除客户已收到的通知。

## 最小可验证示例

退款接口超时，客服看到 accepted 事件但余额未确认。Agent 应停在 `UNKNOWN`，查询退款单、支付和订单 SoR；在未确认前禁止再次退款。若重复退款已发生，纠正需新批准并保留客户通知与资金残留。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| accepted 当成功 | 客户未到账/订单未更新 | 对账各权威系统 |
| 超时盲重试 | 重复退款/改签 | 查幂等作用域和操作日志 |
| 批准不绑对象 | 金额变更后仍复用 | 比较对象 hash/version |
| 补偿冒充回滚 | 通知/费用仍残留 | 列出不可逆影响 |

## 验证清单

- [ ] 主体、对象、版本、金额/权益和政策固定。
- [ ] 批准绑定最终动作参数与有效期。
- [ ] 幂等键绑定业务意图而非传输 attempt。
- [ ] accepted、succeeded、partial、unknown 明确分离。
- [ ] 对账、补偿、人工队列和停止经过演练。

## P0–P4 与项目连接

- P0：注入超时、迟到回执、重复退款和补偿失败。
- P1：实现动作台账、幂等、终态与对账器。
- P2：只对白名单低影响动作逐次确认。
- P3：在 [[P3-CS-项目总览|P3-CS 智能客服 Agent]]连接订单/退款 SoR。
- P4：平台复用动作合同，租户维护权益和批准 policy。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-003：客服 Agent 如何在自动解决率与误操作风险间设边界？|Q-K17-003]] · [[QB-K17-业务架构与行业应用#Q-K17-006：办公自动化如何处理跨系统长事务和部门交接？|Q-K17-006]]

回答按“对象/权限—批准—幂等—终态—对账—补偿”展开。

## 参考资料

1. IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)，核验日期：2026-09-02，Standards Track（2022-06）。**范围与外推边界**：HTTP 方法幂等和响应语义不保证客服业务操作唯一、退款到账或跨系统原子性。
2. OMG, [BPMN 2.0.2](https://www.omg.org/spec/BPMN)，核验日期：2026-09-02。**范围与外推边界**：可表达补偿与流程，不定义企业退款规则或恢复原状保证。

## 相关导航

上级：[[K17-C03-章节导读|客服]]

前后：[[K17-C03-N04-客服政策知识版本适用引用冲突过期与RAG边界]] · [[K17-C03-N06-客服会话事实诉求动作回执Unknown与Provenance摘要]]

相关：[[K07-领域地图]] · [[Wiki首页]]
