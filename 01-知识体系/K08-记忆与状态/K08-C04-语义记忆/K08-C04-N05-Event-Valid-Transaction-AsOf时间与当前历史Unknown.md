---
id: K08-C04-N05
title: Event、Valid、Transaction、As-Of 时间与当前、历史、Unknown
type: knowledge
domain: K08-记忆与状态
topic: 语义记忆
level: advanced
status: reviewed
aliases:
  - Semantic Claim Time Model
  - 语义命题时间模型
tags:
  - agent/memory
  - memory/temporal
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Event、Valid、Transaction、As-Of 时间与当前、历史、Unknown

## 一句话结论

语义命题的“当前”必须相对请求 `as_of`、业务有效区间、系统获知时间和版本水位判断；检索命中、最近写入或时间戳存在都不等于当前有效，证据不足时必须返回 unknown。

## 四种局部时间

| 时间 | 含义 | 例子 |
|---|---|---|
| `event_at` | 产生陈述/观察/变更事件的时间 | 用户 9:00 提交偏好变更 |
| `valid_time` | 命题在业务世界中成立的区间 | 新偏好自 9:00 起有效 |
| `transaction_time` / `learned_at` | 系统何时接收/记录该版本 | 9:03 才写入 claim service |
| `as_of` | 本次查询想回答哪个时间切面 | 问“8:30 时偏好是什么” |

这四个字段是 C04 的局部消费接口；乱序、时钟、跨存储水位和全局一致性由 C12 展开。

## 局部状态判定

```text
applicable(claim, request) =
  scope_match
  AND valid_from <= request.as_of
  AND (valid_to is null OR request.as_of < valid_to)
  AND claim_revision <= request.allowed_watermark
  AND source_status not in {revoked, unknown_required}
```

若任一必要字段不可判定，不应默认 true；返回 `unknown_time`、`unknown_watermark` 或 `unknown_source`，让调用方选择核验、澄清或 abstain。

## 当前、历史与 Unknown

- `current`：相对明确 as_of、scope、valid interval 和水位可判定为适用。
- `historical`：在请求的历史切面成立，但对当前 as_of 已失效或被替代。
- `future`：valid_from 晚于 as_of，不得提前消费。
- `conflicted`：时间重叠且互斥，尚未裁决。
- `unknown`：来源、时间、时区、版本或水位不足，无法安全判定。

“当前”是查询结果，不宜永久存为 claim 自身的无条件布尔属性。

## 开区间、闭区间和时区

工程上应统一区间约定，例如 `[valid_from, valid_to)`，并将其写入 Schema；没有领域合同不能猜端点语义。RFC 3339 支撑时间点格式，RFC 9557 可附加时区信息并处理 offset/time-zone 不一致背景，但二者不定义业务有效区间、transaction time 或 freshness SLA。

时区未知不能用服务器本地时区补写；保留原 offset、time-zone annotation、解析版本和 `temporal_status=unknown|inconsistent`。

## 乱序到达的局部接口

新到达记录可能描述更早的 valid time。C04 生成：`candidate.valid_time + learned_at + source_sequence + possible_conflict_set`；不按 learned_at 直接覆盖。C12/C09 决定水位、版本链和传播。

## 最小可验证场景

用户 9:00 把语言从中文改为英文，但离线设备 9:05 才同步；另一个旧设备 9:06 上传 8:50 的中文状态。当前查询 `as_of=9:10` 应使用 9:00 后有效的英文候选，8:50 记录作为历史；若事件顺序或主体无法验证，则返回 conflict/unknown，而不是“最后写入中文”。

## 适用边界

- C04 冻结字段和局部判定，不实现 C12 的 watermark、时钟偏差或分布式一致性。
- freshness SLA 是 predicate/source/purpose 特定合同，没有基线写 `calibration_required`。
- RFC timestamp 可解析不等于业务时间正确。
- 显式历史 as-of 查询不得被当前过滤器重写成“最新”。

## 常见失败与排查

- **最新写入即当前**：比较 valid_time 与 learned_at，回放乱序输入。
- **命中即有效**：检查 as_of、scope、水位和 source status。
- **null valid_to 当永久真**：确认 predicate 的复核/失效策略；未知不能自动无限期。
- **服务器时区补齐**：检查原 offset/zone 和解析日志；不确定则 unknown。
- **历史查询返回当前值**：固定 snapshot/watermark，验证版本链选择。

## 指标与分母

- **当前事实判定准确率**：分子为 current/historical/future/unknown 判定与冻结时态真值一致的 claim-read 数；eligible denominator 为 as_of、scope、来源和时间真值可裁决的读取数；按 predicate/时区分层。
- **陈旧消费率**：分子为实际消费时 claim 不满足有效区间或允许水位的决策数；eligible denominator 为至少消费一条且时间/水位可判定的决策数；历史查询排除。
- **Unknown 保留召回率**：分子为冻结不可判定样本中正确返回 unknown/abstain 的数量；eligible denominator 为全部冻结不可判定样本数；零分母记 `not_applicable`。

## 验证清单

- [ ] event、valid、transaction/learned 和 as-of 时间分开。
- [ ] current 是相对查询切面的判定，不是永久标签。
- [ ] 乱序到达不按最后写入者覆盖。
- [ ] 时区/offset 不一致和缺失可保留 unknown。
- [ ] C04 没有越界实现 C12 全域一致性。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：回放离线乱序偏好，验证当前/历史/unknown。
- [[P4-01-状态记忆与数据|P4]]：冻结 claim/version/source watermarks 的读取合同。
- 面试题：[[QB-K08-记忆与状态#Q-K08-005：过期与冲突记忆如何更新而不静默覆盖？|Q-K08-005]]、[[QB-K08-记忆与状态#Q-K08-008：并发会话怎样处理时间顺序与陈旧读？|Q-K08-008]]。

## 权威资料与事实边界

- [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339)（Standards Track，2002-07；核验：2026-09-02）：定义 Internet date/time timestamp profile，并明确不覆盖 period/interval；不定义 valid/transaction/as-of。
- [RFC 9557](https://www.rfc-editor.org/rfc/rfc9557)（Standards Track，2024-04，更新 RFC 3339；核验：2026-09-02）：支持附加时区信息并讨论 offset/zone 不一致；不提供业务时态或 freshness 规则。
- [W3C RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/#change-over-time)（2014-02-25 Recommendation；核验：2026-09-02）：明确 RDF data model 是 atemporal，可用词汇表达事件/时间，RDF source 可随时间改变；本文四时间模型是工程扩展。

## 关联导航

[[K08-C04-N04-实体身份命名空间别名合并拆分与误关联|上一页：实体身份]] · [[K08-C04-章节导读|章节导读]] · [[K08-C04-N06-冲突集Authority优先级隔离与发布候选接口|下一页：冲突与发布]] · [[K08-C12-章节导读|时间一致性]] · [[K08-领域地图]]
