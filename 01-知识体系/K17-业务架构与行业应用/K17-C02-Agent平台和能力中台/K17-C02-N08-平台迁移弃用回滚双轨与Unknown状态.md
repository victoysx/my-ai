---
id: K17-C02-N08
title: 平台迁移弃用回滚双轨与Unknown状态
type: knowledge
domain: K17-业务架构与行业应用
topic: Agent平台和能力中台
level: advanced
status: reviewed
aliases: [Agent平台迁移治理, Platform Migration Lifecycle]
tags: [platform/migration, reliability/rollback]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 平台迁移弃用回滚双轨与 Unknown 状态

## 一句话结论

平台迁移是业务对象、数据、权限、依赖、流量和责任的状态转换，不是“新服务返回 accepted/queued”就成功；必须支持兼容检查、shadow/双写或双读、逐租户切换、权威对账、回滚/前滚和 `PARTIAL/UNKNOWN` 人工处置。

## 前置知识

- [[K17-C02-N05-模型知识工具评测能力注册与兼容契约|能力注册与兼容]]。
- [[K15-领域地图|工程化与生产运维]]：灰度、发布与回滚实现。
- [[K17-C02-N07-业务平台风险Owner-RACI与验收责任|迁移责任]]。

## 迁移包

| 字段 | 要求 |
|---|---|
| tenant/application | 迁移主体、owner、风险和维护窗口 |
| source/target | 能力 ID、版本、区域、供应商和生命周期状态 |
| compatibility | schema、状态、身份、数据、策略、SLO 和限制差异 |
| data/state | 快照、映射、权限、校验和、增量同步与删除计划 |
| traffic | shadow、canary、读写 owner、切换和 fencing |
| acceptance | 平台、能力、业务三层验收与严重错误 |
| rollback/forward | 可逆范围、数据冲突、前滚和人工恢复 |
| receipts | 各步 accepted/applied/verified 回执与时间 |
| deprecation | 通知、支持窗口、强制停止和例外 |

窗口、误差和停止阈值来自 `contract`/`policy`；未校准写 `calibration_required`。

## 迁移状态

```text
PLANNED -> VALIDATED -> SHADOW -> CANARY -> CUTOVER_PENDING
   |          |           |          |-> PARTIAL / UNKNOWN
   |          |           |          |-> ROLLED_BACK / FORWARD_FIXED
   +-> BLOCKED / DEFERRED             +-> VERIFIED -> SOURCE_RETIRED
```

`accepted/queued` 仅是提交/排队状态。成功需要目标业务对象、权限、流量、质量/安全和下游依赖经权威对账；源能力退役还需确认无活动消费者和数据/密钥处置。

## 最小可验证示例

迁移知识索引时控制面显示 queued，部分租户数据已导入、ACL 尚未同步。整体应为 `PARTIAL`，禁止切换读取；对账文档数、权限负例和检索样本。若回滚，需处理迁移期间新增数据，不能只把流量指回旧服务。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| queued 当成功 | 数据/ACL 未生效 | 查 applied/verified 回执 |
| 双写无单一 owner | 新旧状态分叉 | 定义 write authority/fencing |
| 回滚只切流量 | 增量数据丢失 | 对账状态与前滚方案 |
| 弃用突然强推 | 业务无迁移时间 | 查通知、兼容和例外 |

## 验证清单

- [ ] 迁移包覆盖能力、数据、权限、依赖、流量与 owner。
- [ ] 兼容性含业务状态而非只有 schema。
- [ ] shadow/canary、单写权威与 fencing 明确。
- [ ] accepted/queued/partial/unknown/verified 分离。
- [ ] 回滚、前滚、源退役和数据处置经过演练。

## P0–P4 与项目连接

- P0：用离线夹具验证 schema/状态差异。
- P1：建立迁移包和权威对账。
- P2：运行 shadow/双轨和故障注入。
- P3：按租户 canary 并演练 rollback/forward fix。
- P4：运营弃用、迁移波次和未知异常队列。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-002：什么时候应建设 Agent 平台，哪些能力必须留在应用侧？|Q-K17-002]] · [[QB-K17-业务架构与行业应用#Q-K17-015：跨地区复制 Agent 时如何处理语言、流程和合规差异？|Q-K17-015]]

回答用状态机和权威对账说明迁移，不把 deploy/queued 当完成。

## 参考资料

1. CNCF TAG App Delivery, [Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/)，核验日期：2026-09-02。**范围与外推边界**：平台指导不定义 Agent 能力迁移状态或业务验收。
2. NIST, [AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)，核验日期：2026-09-02。**范围与外推边界**：生命周期风险管理框架不提供迁移窗口、回滚保证或固定门槛。

## 相关导航

上级：[[K17-C02-章节导读|Agent平台和能力中台]]

前后：[[K17-C02-N07-业务平台风险Owner-RACI与验收责任]] · [[K17-C02-N09-平台价值采用交付周期单位成本严重错误与停止门禁]]

相关：[[K15-领域地图]] · [[Wiki首页]]
