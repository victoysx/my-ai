---
id: K08-C03-N02
title: Episode 身份、主体、场景边界、时间与时态
type: knowledge
domain: K08-记忆与状态
topic: 情景记忆
level: advanced
status: reviewed
aliases:
  - Episode Identity and Boundary
  - 情景事件分段
tags:
  - agent/memory
  - memory/episodic
  - data/temporal
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Episode 身份、主体、场景边界、时间与时态

## 一句话结论

Episode identity 由主体、场景、事件边界规则和来源集合共同确定；开始/结束、时区、观察时点与不确定性必须显式记录，不能仅靠相邻日志或同一 Trace ID 推断“这是同一事件”。

## 身份键

```text
episode_key = hash(
  tenant_id,
  subject_id,
  scene_type,
  boundary_policy_version,
  root_source_ids,
  declared_start_or_trigger
)
```

这个键用于稳定识别候选，不是内容真伪证明。不能仅用摘要文本 hash 合并：同文本可能属于不同主体/场景，同一事件也可能有多种合法摘要。

## 边界维度

| 维度 | 必须回答 | 常见错误 |
|---|---|---|
| 主体 | 谁经历/拥有这个 episode，tenant 是谁 | 把服务账号当最终用户 |
| Actor | 谁/什么执行了动作 | 把调度器、模型和业务主体混成一人 |
| 场景 | 哪个业务/任务/资源范围 | 同名资源跨环境串联 |
| 开始 | 哪个 trigger 或前置状态开启 | 用第一条采集到的日志冒充开始 |
| 结束 | 哪个业务 postcondition/终态/截止规则关闭 | 按最后一条日志自动成功 |
| 时间 | 事件时间、观察时间、offset/zone | 无时区本地时间或 ingestion time 冒充 event time |
| 不确定性 | 哪些段落缺失、乱序或终态 unknown | 用流畅叙事填空 |

## 局部时态字段

```yaml
time:
  trigger_at: 2026-09-02T08:05:00+08:00
  started_at: 2026-09-02T08:05:03+08:00
  ended_at: null
  observed_at: 2026-09-02T08:06:14+08:00
  offset: "+08:00"
  zone_annotation: "Asia/Shanghai"
  temporal_status: ongoing|closed|unknown
  ordering_basis: source_sequence_and_timestamps
```

RFC 3339 表达一个 instant，不覆盖 interval；RFC 9557 提供可选时区/附加信息语法。Episode 的区间、业务时态和 ordering basis 是应用扩展。完整 event/ingest/valid/transaction time 与乱序一致性归 [[K08-C12-章节导读|C12]]。

## 边界状态机

```text
unbounded
  → trigger_found
  → opened(start evidence)
  → accumulating
  → close_candidate(end evidence)
  → closed | ongoing | terminal_unknown | boundary_conflicted
```

关闭 episode 要求符合 scene-specific contract 的 end evidence。工具 transport timeout、Trace span 结束或按钮消失均不自动代表业务终态。

## 场景边界策略

不同场景必须版本化定义：

- 客服：一次用户意图到问题解决/转人工/明确中止；
- 运维：告警 trigger 到健康/回滚/人工接受风险/unknown 截止；
- 研究：问题范围冻结到交付或证据不足终止；
- 交易：业务 intent 到 receipt/对账终态，不能按 HTTP response 关闭。

无通用“30 分钟静默即结束”规则；时间窗和分段阈值都应标 `contract/policy/calibration_required`。

## 最小可验证例子

两条相邻报警日志来自服务 A 和同名测试服务 A；中间有一个 Trace 指向测试环境。正确分段必须依据 tenant/environment/resource、trace links 和 trigger 证据拆成两个 episode，不能按时间相邻合并。

另一个工具调用已发出、response timeout，但业务系统稍后出现成功 receipt：episode 应先为 `terminal_unknown`，收到 receipt 后以新 revision 关闭；不能回写历史说 timeout 时已经知道成功。

## 事件发生与因果

时间顺序只支持 `before/after/concurrent/unknown`。即使 B 紧跟 A，也只说明顺序；“A 导致 B”需要机制、干预/反事实或领域 verifier 的额外证据。C03 只保存 `causal_claim_status: hypothesis|supported|rejected|unknown`，不自动证明因果。

## 常见失败与排查

- **同 Trace 即同 episode**：检查 Trace 是否跨多个业务意图/资源。
- **同一用户连续消息全合并**：检查 intent/scene 边界和显式关闭。
- **采集时间冒充发生时间**：对比 timestamp/observed timestamp/source sequence。
- **无 offset 时间可排序**：隔离或用来源规则补充，不能猜时区。
- **span end 冒充业务 end**：查询外部 postcondition/receipt。

## 指标与分母

- **边界一致率**：分子为 subject/scene/start/end 与冻结人工/业务裁决一致的 episode 数；分母为有完整边界真值的候选数；真值缺失项单列。
- **时间字段完整率**：分子为适用 event/observed time、offset/zone、temporal status 均可判定的 episode 数；分母为进入策略门的 episode 候选数。
- **终态误闭合率**：分子为无合格 end evidence 却标 closed/success/failed 的 episode 数；分母为被标 closed 的 episode 数。

## 验证清单

- [ ] identity 不依赖摘要文本或单一 Trace ID。
- [ ] subject/actor/tenant/scene/resource 分开。
- [ ] start/end 各自有 source evidence 和 boundary policy version。
- [ ] 时间含 offset/zone 或明确 unknown，不猜时区。
- [ ] 顺序与因果声明分开，unknown 可保留。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：注入同名跨环境、乱序日志和迟到 receipt 测分段。
- [[OC-P0-03-项目总览|OpenClaw 案例]]：对运行轨迹做 episode 边界实验，不外推其任务模型。
- 面试题：[[QB-K08-记忆与状态#Q-K08-005：过期与冲突记忆如何更新而不静默覆盖？|Q-K08-005]]。

## 权威资料与事实边界

- [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339.html)（Standards Track，2002；核验：2026-09-02）：定义 Internet timestamp 表示一个 instant；不描述 interval 或 episode 业务边界。
- [RFC 9557](https://www.rfc-editor.org/rfc/rfc9557.html)（Standards Track，2024；核验：2026-09-02）：扩展 RFC 3339 以附加时区等信息并更新相关解释；不定义业务时态。
- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 Activity 的 start/end、Entity/Agent 和 provenance 关系；本文 episode identity/boundary policy 是领域扩展。

## 关联导航

[[K08-C03-N01-情景记忆与事件日志Trace案例语义事实边界|上一页：对象边界]] · [[K08-C03-章节导读|章节导读]] · [[K08-C03-N03-Episode-Envelope行动结果证据治理字段|下一页：Episode Envelope]] · [[K08-C12-章节导读|时间一致性]] · [[K08-领域地图]]
