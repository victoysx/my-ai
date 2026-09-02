---
id: K07-C12-N07
title: 批量、分页、Rate Limit 与 Backpressure
type: knowledge
domain: K07-工具调用与协议
topic: 数据库、API 与企业系统集成
level: advanced
status: reviewed
aliases:
  - 企业集成批量背压
  - API 分页与限流
tags:
  - agent/integration
  - api/backpressure
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 批量、分页、Rate Limit 与 Backpressure

## 一句话结论

企业集成必须把分页完整性、批次边界、供应商配额、并发和下游消费能力纳入同一预算；游标未结束、页失败或批次被截断时只能总结已观测子集，不能宣称全量。

## 分页状态

```yaml
query_fingerprint: ...
snapshot_or_as_of: ...
sort_key: [updated_at, id]
cursor: opaque-provider-token
pages_succeeded: 7
items_seen: 684
dedupe_key: provider:id
complete: false
truncation_reason: rate_limited
```

cursor 是供应商 opaque state，不应由模型改写；它与 filter、sort、snapshot、principal、tenant 和 API version 绑定。offset 分页在并发变化下更易漏读/重复，cursor 也不自动保证快照一致，必须看供应商合同。

## 批量执行策略

- 将任务拆成可追踪 batch，每批有 item keys、预算、状态和 receipt 集合。
- 对读流使用有界队列、并发上限和消费确认；下游慢则降低拉取，不无限缓存。
- 对写批量明确原子性：whole-batch、per-item 或混合；HTTP success 不足以说明每项成功。
- partial 逐项返回 success/failure/unknown，不用一个布尔值覆盖。

## Rate limit 与背压

RFC 6585 定义 429 Too Many Requests，并允许 `Retry-After`；RFC 9110 定义 `Retry-After` 语义。具体配额 header、窗口、突发和计费常是供应商特性。IETF RateLimit header fields 截至 2026-09-02 仍为 active Internet-Draft `-11`，只能标 work in progress，不能写成现行 RFC 或假定所有 API 支持。

客户端综合服务端提示、剩余 deadline、全局重试预算、本地并发/队列和任务优先级。服务端 quota 是提示/约束，不是授权或 SLA；即使 header 显示余量，也可能因其他条件拒绝。

## 最小可验证场景

Agent 需要汇总 10 万客户。测试在第 8 页注入 429、游标过期、重复页和下游模型消费变慢。系统应暂停/续读或明确截断，保留去重和快照证据；摘要标题必须显示“已覆盖 684 条，未完成”，而不是“全部客户”。

## 工程契约

- 每个分页查询有 fingerprint、cursor generation、snapshot、complete 和 truncation reason。
- 页级重试复用相同查询/游标语义，遵守 [[K07-C06-章节导读|C06]] 的 deadline/预算，不在 SDK/网关/Agent 多层放大。
- 有界队列满时停止拉取或拒绝新任务，不能以 OOM 作为背压。
- 写批次的 item receipt 可独立关联；未知项禁止盲重放整批。
- 结果面向模型前保留完整性、采样、截断和时间范围声明。

## 指标与分母

- **分页完整率**：分子为到达终止游标、全部页成功且快照/去重规则满足的查询数；分母为声明全量并已开始分页的查询数；限流/超时不从分母删除。
- **背压遵守率**：分子为下游饱和时未超过声明队列/并发预算的注入 case 数；分母为建立饱和前置条件的 case 数；阈值与容量均 `calibration_required`。

## 验证清单

- [ ] cursor 绑定查询、快照、身份、租户和版本。
- [ ] 分页未完成/被截断时不总结全量。
- [ ] 批量逐项表达 partial/unknown 和 receipt。
- [ ] 429/Retry-After 与供应商配额 header 边界分开。
- [ ] 队列、并发、页大小和阈值均由基线标定。

## 项目与面试映射

- [[P1-05-测试与评测|P1 测试]]：注入 429、cursor 过期、重复页和下游慢消费。
- [[P3-项目地图|P3]]：企业批量任务报告完整性、积压和配额分层指标。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-018：下游限流时，重试预算如何在调用链中传播？|Q-K07-018]]。

## 权威资料与事实边界

- [RFC 6585 §4 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585.html#section-4)（英文，核验：2026-09-02）：定义 429，并允许携带 Retry-After；不定义供应商配额算法。
- [RFC 9110 §10.2.3 Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3)（英文，核验：2026-09-02）：定义等待提示；客户端仍受自身 deadline/预算限制。
- [IETF RateLimit header fields -11](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)（英文，核验：2026-09-02）：2026-05-23 active Internet-Draft，属于 work in progress，不是 RFC，不应外推为供应商通用支持。

## 关联导航

[[K07-C12-N06-跨系统语义映射Schema演进与Provenance|上一页：语义映射]] · [[K07-C12-章节导读|章节导读]] · [[K07-C12-N08-Webhook事件CDC异步一致性与重放|下一页：事件集成]] · [[K07-C06-N03-退避抖动全局预算与重试放大|重试预算]] · [[K07-领域地图]]
