---
id: K17-C02-N06
title: PavedRoadEscapeHatch与例外治理
type: knowledge
domain: K17-业务架构与行业应用
topic: Agent平台和能力中台
level: advanced
status: reviewed
aliases: [平台黄金路径与逃逸口, Paved Road Governance]
tags: [platform/paved-road, governance/exception]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# Paved Road Escape Hatch 与例外治理

## 一句话结论

Paved road 应把常见、安全、可运营的默认路径做得更容易，而不是强制所有业务同构；escape hatch 必须保留，但要有理由、风险 owner、范围、期限、补偿控制、复核和退出路径，统一不等于一刀切。

## 前置知识

- [[K17-C02-N01-平台化判定反平台化与停止条件|平台化与反平台化]]。
- [[K17-C02-N05-模型知识工具评测能力注册与兼容契约|能力注册与兼容]]。

## Paved road 产品合同

| 组成 | 平台应提供 |
|---|---|
| template/SDK | 版本化模板、示例、测试夹具和升级说明 |
| self-service | 身份、租户、配额、目录和环境自动开通 |
| secure defaults | 最小权限、隔离、日志脱敏、审批与停止默认值 |
| observability | 租户可见运行/质量/成本信号和问题定位 |
| support | 文档、owner、支持级别、反馈与已知限制 |
| feedback loop | 采用阻力、例外、缺口和平台路线图 |

默认路径的价值是降低认知和重复治理成本，不是消除应用选择。业务仍决定场景、数据、工作流、专业规则和最终验收。

## Escape hatch 契约

```text
REQUESTED -> RISK_REVIEW -> TEMPORARY_APPROVED -> MONITORED
     |            |-> REJECTED                 |-> NORMALIZED
     |                                        |-> EXTENDED
     +-----------------------------------------> EXPIRED / RETIRED
```

每个例外记录 capability/tenant、业务理由、平台缺口、风险、数据/权限、影响范围、owner、批准、到期、监测、应急停止、回归 paved road 或长期分叉条件。阈值与期限来自 `policy`，否则 `calibration_required`。

## 最小可验证示例

某医疗场景需要专属模型区域和人工复核，默认平台不支持。escape hatch 可允许隔离部署并保留统一身份/审计硬门禁；同时记录平台是否应产品化该差异。不能为“统一”强迫共享模型，也不能让例外绕过所有治理。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| paved road 变强制路 | 团队私下绕平台 | 分析认知/功能/审批阻力 |
| 例外永久化 | 到期不复核 | 查 owner、期限和退出条件 |
| 例外绕硬门禁 | 无身份/审计/停止 | 区分不可豁免控制 |
| 平台忽视逃逸信号 | 同类例外反复出现 | 聚类缺口并做产品决策 |

## 验证清单

- [ ] 默认路径覆盖自助、默认安全、观测和支持。
- [ ] 业务差异与不可豁免控制明确分离。
- [ ] 例外有 owner、范围、风险、期限和监测。
- [ ] 每个例外有回归、长期分叉或退役条件。
- [ ] 逃逸原因进入平台产品反馈而非只做审批统计。

## P0–P4 与项目连接

- P0：收集重复摩擦和例外，不先设计门户。
- P1：用模板与安全默认验证 paved road。
- P2：实现类型化 escape hatch 和复核。
- P3：以多个场景验证采用与逃逸原因。
- P4：持续调整平台边界、硬门禁与分叉组合。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-002：什么时候应建设 Agent 平台，哪些能力必须留在应用侧？|Q-K17-002]] · [[QB-K17-业务架构与行业应用#Q-K17-016：平台能力如何计费、分摊并避免应用团队绕开治理？|Q-K17-016]]

回答用“好走的默认路 + 有治理的逃逸口”，而不是“平台标准必须全部服从”。

## 参考资料

1. CNCF TAG App Delivery, [Platform Engineering Maturity Model](https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/)，核验日期：2026-09-02，滚动官方页面。**范围与外推边界**：强调人员、流程、政策和技术共同支撑平台结果，不给 Agent escape hatch 固定流程或成熟度结论。
2. CNCF TAG App Delivery, [Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/)，核验日期：2026-09-02。**范围与外推边界**：云原生平台指导不替代业务风险 owner 的例外决定。

## 相关导航

上级：[[K17-C02-章节导读|Agent平台和能力中台]]

前后：[[K17-C02-N05-模型知识工具评测能力注册与兼容契约]] · [[K17-C02-N07-业务平台风险Owner-RACI与验收责任]]

相关：[[K14-领域地图]] · [[Wiki首页]]
