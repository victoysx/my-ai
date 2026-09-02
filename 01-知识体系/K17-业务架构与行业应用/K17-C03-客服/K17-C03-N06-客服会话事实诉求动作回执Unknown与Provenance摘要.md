---
id: K17-C03-N06
title: 客服会话事实诉求动作回执Unknown与Provenance摘要
type: knowledge
domain: K17-业务架构与行业应用
topic: 客服
level: advanced
status: reviewed
aliases: [客服接管摘要, Customer Service Handoff Summary]
tags: [customer-service/summary, provenance/handoff]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 客服会话事实诉求动作回执 Unknown 与 Provenance 摘要

## 一句话结论

客服摘要应把已验证事实、客户陈述、诉求、情绪/紧急信号、已做动作与权威回执、`unknown`、未决项和禁做项分开，并能回链原文；模型摘要不能替代原始会话或成为新事实源。

## 前置知识

- [[K17-C03-N04-客服政策知识版本适用引用冲突过期与RAG边界|政策证据边界]]。
- [[K17-C03-N05-客服受控动作权限审批幂等PartialUnknown对账补偿|动作终态]]。

## 结构化摘要

| 区块 | 内容 |
|---|---|
| identity/context | 认证级别、subject/account/order/ticket ID 和版本 |
| verified facts | 来自 SoR 的状态、字段、时点与回执 |
| customer statements | 客户原话/截图声明，标为 unverified 或 disputed |
| requests | 明确诉求、优先级、已满足与未满足 |
| risk/signals | 紧急、影响、语言、可访问性与冲突证据 |
| actions | 已做/未做/失败动作、参数、receipt 和终态 |
| policy/evidence | 当前政策 ID、版本、引用片段和适用限制 |
| unknown/conflicts | 缺字段、系统不一致、说法冲突和待对账 |
| forbidden/guardrails | 当前禁止动作、原因和解除条件 |
| next step/owner | 下一允许动作、技能、owner、替补和时限 |

摘要中的每个关键事实应引用 message ID、时间码、source span 或权威 receipt。人工必须能查看原文和冲突，而不是被迫相信模型压缩结果。

## 摘要生命周期

```text
DRAFT -> SOURCE_CHECKED -> HANDOFF_READY -> HUMAN_ACCEPTED
   |              |-> CONFLICT / UNKNOWN
   +-> SUPERSEDED（新消息、动作或政策变化）
```

## 最小可验证示例

客户说“已经扣款两次”，订单系统只显示一次、支付系统查询超时。摘要必须区分客户陈述、订单事实和支付 `UNKNOWN`，明确禁止再次退款并附原文/查询回执；不能改写成“确认重复扣款”。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 客户陈述当事实 | 摘要写“已重复扣款” | 对照 SoR 与 modality |
| 丢失禁做项 | 坐席重复高风险动作 | 检查 guardrails |
| 摘要无来源 | 人工无法定位原文 | 要求 message/span/receipt |
| 新消息后摘要过期 | 坐席沿用旧状态 | 比较会话和对象版本 |

## 验证清单

- [ ] 已验证事实与客户陈述明确分层。
- [ ] 诉求、风险、unknown、冲突和禁做项齐全。
- [ ] 动作附参数、权威回执和终态。
- [ ] 关键内容可回链原文/SoR，人工可查看。
- [ ] 新消息、政策或动作变化会使摘要 stale。

## P0–P4 与项目连接

- P0：用冲突陈述、漏诉求、动作 unknown 和摘要过期测试。
- P1：实现摘要 schema、provenance 和 stale 规则。
- P2：交付坐席可审查的接管包。
- P3：在 [[P3-CS-项目总览|P3-CS 智能客服 Agent]]连接真实会话/工单。
- P4：平台复用摘要合同，租户定义字段可见性。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-003：客服 Agent 如何在自动解决率与误操作风险间设边界？|Q-K17-003]]

回答要体现事实/陈述/unknown/动作回执/禁做项五层，而不是只说“自动总结”。

## 参考资料

1. W3C, [PROV-O](https://www.w3.org/TR/prov-o/)，核验日期：2026-09-02，W3C Recommendation（2013-04-30）。**范围与外推边界**：提供 provenance 表达词汇，不证明客户陈述真实、摘要完整或人工已接管。
2. ISO, [ISO 10002:2018](https://www.iso.org/standard/71580.html)，核验日期：2026-09-02。**范围与外推边界**：投诉处理指南不定义本系统摘要 schema、证据等级或工单时限。

## 相关导航

上级：[[K17-C03-章节导读|客服]]

前后：[[K17-C03-N05-客服受控动作权限审批幂等PartialUnknown对账补偿]] · [[K17-C03-N07-人工接管队列Owner技能容量客户可见性与Fencing]]

相关：[[K10-领域地图]] · [[Wiki首页]]
