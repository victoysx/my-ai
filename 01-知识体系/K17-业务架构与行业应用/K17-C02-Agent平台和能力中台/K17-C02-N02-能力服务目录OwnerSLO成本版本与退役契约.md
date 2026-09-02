---
id: K17-C02-N02
title: 能力服务目录OwnerSLO成本版本与退役契约
type: knowledge
domain: K17-业务架构与行业应用
topic: Agent平台和能力中台
level: advanced
status: reviewed
aliases: [Agent能力目录, Capability Service Catalog]
tags: [platform/catalog, service/lifecycle]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 能力服务目录 Owner SLO 成本版本与退役契约

## 一句话结论

能力进入平台前必须成为可运营产品：目录项明确用户、边界、owner、输入输出、数据与副作用、SLO、单位成本、版本、支持和退役；“有 API”或“能调用模型”不等于可复用平台服务。

## 前置知识

- [[K17-C02-N01-平台化判定反平台化与停止条件|平台化判定]]。
- [[K15-领域地图|工程化与生产运维]]：通用运行指标与 SLO 实现。

## 目录项最小字段

| 字段 | 要求 |
|---|---|
| capability/service ID | 稳定标识、名称、成熟度和目录分类 |
| user/job | 谁为哪个任务使用，不适用什么 |
| owner/support | 产品、技术、运行、风险 owner 与支持路径 |
| contract | 输入、输出、状态、错误、副作用和版本 |
| dependency | 模型、知识、工具、评测、供应商和地域依赖 |
| data/security | 数据类别、租户、驻留、保留、密钥和权限 |
| SLO | 可用性、延迟、质量/安全信号与适用流量 |
| economics | 计量单位、直接/共享成本、配额和分摊 |
| lifecycle | preview、GA、deprecated、retired 与迁移窗口 |
| evidence | 兼容矩阵、演练、已知限制和最近核验时间 |

SLO 与成本阈值来自服务 `contract` 和负载测量；没有基线时写 `calibration_required`。目录页不得承诺未实测可用性、延迟或节省。

## 状态与责任

```text
PROPOSED -> PREVIEW -> SUPPORTED -> DEPRECATED -> RETIRED
    |          |           |-> SUSPENDED / INCIDENT_LIMITED
    +-> REJECTED           +-> SUPERSEDED
```

平台 owner 负责契约和运行证据；能力领域 owner 负责语义/模型/知识/工具内容；业务 owner 仍负责具体场景适用和验收。

## 最小可验证示例

“统一检索服务”只有 endpoint 和 QPS，没有租户数据边界、索引版本、质量限制或退役路径。它只能处于 `PROPOSED/PREVIEW`；补齐 owner、错误状态、SLO 适用范围和迁移证据后才可支持生产应用。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| API 冒充产品 | 接入后无人支持 | 查 user/job/owner/support |
| SLO 无适用范围 | 不同租户指标混算 | 固定流量、版本和依赖 |
| 成本只算 token | 日志、审核、异常遗漏 | 重建单位成本清单 |
| 无退役路径 | 旧版本永久运行 | 检查迁移、通知和数据处置 |

## 验证清单

- [ ] 目录项说明用户任务、非目标和成熟度。
- [ ] owner、支持、契约、依赖和数据边界完整。
- [ ] SLO/成本绑定版本、流量和计量单位。
- [ ] preview、deprecated、retired 有门禁和通知。
- [ ] 未把平台服务通过等同业务场景验收。

## P0–P4 与项目连接

- P0：起草目录项与非目标，不承诺生产 SLO。
- P1：验证输入输出、错误和版本契约。
- P2：试运行支持、计量和已知限制。
- P3：用真实租户验证 SLO 与支持流程。
- P4：运营完整服务目录与退役组合。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-002：什么时候应建设 Agent 平台，哪些能力必须留在应用侧？|Q-K17-002]] · [[QB-K17-业务架构与行业应用#Q-K17-016：平台能力如何计费、分摊并避免应用团队绕开治理？|Q-K17-016]]

回答用一条完整目录记录说明平台产品化，不只列组件名。

## 参考资料

1. CNCF TAG App Delivery, [Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/)，核验日期：2026-09-02。**范围与外推边界**：提供平台能力与产品思维指导，不定义本组织 Agent 服务目录、SLO 或退役时限。
2. FinOps Foundation, [Unit Economics](https://www.finops.org/framework/capabilities/unit-economics/)，核验日期：2026-09-02。**范围与外推边界**：提供单位经济性方法，不证明具体平台能力成本、收益或分摊公平。

## 相关导航

上级：[[K17-C02-章节导读|Agent平台和能力中台]]

前后：[[K17-C02-N01-平台化判定反平台化与停止条件]] · [[K17-C02-N03-控制平面数据平面与故障域边界]]

相关：[[K15-领域地图]] · [[Wiki首页]]
