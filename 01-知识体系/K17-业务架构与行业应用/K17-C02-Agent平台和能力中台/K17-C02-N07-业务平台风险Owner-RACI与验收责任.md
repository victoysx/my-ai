---
id: K17-C02-N07
title: 业务平台风险Owner-RACI与验收责任
type: knowledge
domain: K17-业务架构与行业应用
topic: Agent平台和能力中台
level: advanced
status: reviewed
aliases: [Agent平台RACI, Platform Responsibility Model]
tags: [platform/raci, governance/acceptance]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 业务平台风险 Owner RACI 与验收责任

## 一句话结论

平台统一身份、契约和运行能力，但不吞掉业务责任：业务 owner 对目标、流程、数据用途和场景验收负责，平台 owner 对共享能力契约与运行负责，风险/数据/专业 owner 对各自门禁负责，最终决定不能落给“Agent”或无责任的委员会。

## 前置知识

- [[K17-C02-N02-能力服务目录OwnerSLO成本版本与退役契约|能力服务目录]]。
- [[K14-领域地图|安全、权限与治理]]：授权、审计和风险门禁。
- [[K17-C16-N02-组织职责决策权与人机RACI|组织决策权与 RACI]]：组织级责任。

## 责任对象

| 角色 | Accountable 范围 | 不应被转嫁的责任 |
|---|---|---|
| business owner | 业务结果、用户流程、SoR、数据用途、严重错误、场景验收 | 不能让平台替业务风险接受 |
| platform product owner | 用户组合、目录边界、路线图、采用、支持和退役 | 不替应用定义行业语义 |
| platform engineering/ops | 契约实现、SLO、故障、迁移和成本证据 | 不声明业务回答正确 |
| capability owner | 模型/知识/工具/评测条目的语义、版本和限制 | 不自动批准所有场景使用 |
| risk/security/privacy owner | 控制、例外、事件和风险接受流程 | 不代业务决定价值 |
| data owner | 数据来源、用途、质量、访问和生命周期 | 不因进入平台失去所有权 |
| professional owner | 法律、医疗、财务等专业复核与接管 | 不被通用平台指标替代 |
| user/support owner | 培训、反馈、接管和体验 | 不承担无权限的最终批准 |

## 验收分层

```text
平台验收：契约 / 隔离 / SLO / 成本 / 迁移 / 支持
能力验收：模型 / 知识 / 工具 / 评测条目的限定质量
场景验收：业务正确 / 权限 / 专业责任 / 人机流程 / 价值
```

一层通过不能推导另一层通过。RACI 必须落到命名岗位/队列、决策对象、替补和升级路径；“多方共同负责”常等于无人 accountable。

## 最小可验证示例

平台检索服务达到 SLO，但客服应用使用了过期退款政策。平台 owner 负责版本传播/目录契约是否失效；知识 owner 负责政策条目；客服 business owner 负责适用和场景验收。不能用“平台绿灯”免除客服错误承诺责任。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 平台吞业务责任 | 所有事故都派给平台 | 对照决策对象与 owner |
| 委员会无人负责 | 例外长期不决 | 指定单一 accountable |
| 技术 SLO 冒充验收 | 服务可用但业务错误 | 分层验收证据 |
| RACI 只有文档 | 事故时找不到人 | 演练 owner/替补/升级 |

## 验证清单

- [ ] 每个能力、场景、数据和风险有单一 accountable owner。
- [ ] 平台、能力和业务验收证据分层。
- [ ] 业务 owner 保留语义、用途、专业和价值责任。
- [ ] owner、替补、决策时限和升级路径经过演练。
- [ ] Agent、模型或平台指标未被列为最终责任主体。

## P0–P4 与项目连接

- P0：标出场景与能力 owner，不让 Agent 承担责任。
- P1：为共享能力建立三层验收表。
- P2：演练事故、例外和接管 RACI。
- P3：跨应用验证 owner 交接和升级。
- P4：治理平台组合但保留业务/accountable 边界。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-002：什么时候应建设 Agent 平台，哪些能力必须留在应用侧？|Q-K17-002]] · [[QB-K17-业务架构与行业应用#Q-K17-012：Agent 上线后如何重设计岗位分工、培训和升级路径？|Q-K17-012]]

回答用具体决策对象说明业务/platform/risk owner，而不是泛称“协同负责”。

## 参考资料

1. ISO, [ISO/IEC 42001:2023 AI management systems](https://www.iso.org/standard/81230.html)，核验日期：2026-09-02。**范围与外推边界**：管理体系标准提供组织治理框架，不表示任何组织已认证，也不直接给出 Agent 平台 RACI。
2. NIST, [AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)，核验日期：2026-09-02。**范围与外推边界**：强调治理与角色责任，不替组织分配具体业务/平台决策权。

## 相关导航

上级：[[K17-C02-章节导读|Agent平台和能力中台]]

前后：[[K17-C02-N06-PavedRoadEscapeHatch与例外治理]] · [[K17-C02-N08-平台迁移弃用回滚双轨与Unknown状态]]

相关：[[K17-C16-N02-组织职责决策权与人机RACI]] · [[Wiki首页]]
