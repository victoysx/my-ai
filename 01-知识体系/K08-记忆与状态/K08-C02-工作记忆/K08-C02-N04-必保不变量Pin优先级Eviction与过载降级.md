---
id: K08-C02-N04
title: 必保不变量、Pin、优先级、Eviction 与过载降级
type: knowledge
domain: K08-记忆与状态
topic: 工作记忆
level: advanced
status: reviewed
aliases:
  - Working Memory Eviction
  - 工作记忆过载降级
tags:
  - agent/memory
  - memory/eviction
  - reliability/degradation
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 必保不变量、Pin、优先级、Eviction 与过载降级

## 一句话结论

工作记忆容量不足时先保护任务不变量和可恢复引用，再按显式价值/成本/时效/依赖策略挤出可重载项；系统宁可降级、澄清或停止，也不能静默删除硬约束后继续动作。

## 三层保留类别

| 类别 | 例子 | 过载行为 |
|---|---|---|
| `must_keep` | 主体/租户、目标、硬约束、风险确认、当前动作前置、终止条件 | 不允许自动挤出；无法容纳则停止/拆任务 |
| `should_keep` | 已接受关键事实、冲突、阻塞问题、近期进度、外部 receipt 引用 | 可压缩表示，但必须保留来源和回源键 |
| `reloadable` | 已处理全文、低相关观察、可重取工具详情、中间草稿 | 可挤出，记录 reason 与 reload handle |

`pin` 是策略保护标签，不是“永久保存”。它仅对当前 task/阶段有效，必须包含 owner、reason、scope 和 expiry condition。

## 优先级函数

可以用可解释的多维序，而不是虚构一个普适分数：

```text
priority(x, step) = lexicographic(
  hard_gate(x),
  dependency_criticality(x, step),
  decision_risk(x),
  evidence_uniqueness(x),
  recency_or_validity(x),
  reload_cost(x),
  token_cost(x)
)
```

授权/主体/硬约束属于 hard gate，不能被“相关性更低”降权。各维权重和阈值是 `policy/calibration_required`，需按任务、模型和风险基线确定。

## Eviction 流程

1. 计算本次 projection 的最小必保集。
2. 对可重载项建立 `source_ref/reload_handle/digest`。
3. 删除重复派生物，不把同源摘要当独立证据。
4. 优先挤出已消费、过期、阶段无关且可重载的项。
5. 对 `should_keep` 只能做结构化收缩或引用化；摘要算法归 [[K08-C10-章节导读|C10]]。
6. 重新验证必保不变量、冲突和阻塞问题是否仍可见。
7. 仍超预算时进入 `degraded/blocked/budget_exhausted`，不得静默继续。

## Eviction Receipt

```yaml
eviction_id: ev_19
task_id: task_8f
from_revision: 12
item_id: obs_17
class: reloadable
reason: stage_completed_low_relevance
source_ref: fetch_31
reload_handle: doc://31#section-2
policy_version: wm-evict.v3
decided_by: context_manager
```

没有 receipt 的丢失无法区分策略挤出、更新 bug、序列化失败或越权过滤。

## 过载降级阶梯

```text
normal
  → deduplicate/refer
  → defer noncritical work
  → narrow current objective
  → ask clarification or approval
  → split task with explicit handoff
  → blocked/budget_exhausted
```

拆任务时传递最小状态合同和来源引用，不能把整个隐含 prompt 当交接包。子任务或新 task 也不能因此获得原 task 的全部权限。

## 最小可验证例子

任务有 6 项：租户、目标、不得外传、订单事实、三段网页正文、已完成检索 receipt。当预算缩小时：

- 租户、目标和不得外传保持 `must_keep`；
- 订单事实保留 proposition + resource version + receipt；
- 网页正文换成段落引用和 reload handle；
- 已完成检索只保留 receipt/结果索引；
- 若必保项本身超过预算，返回 blocked 并请求拆分，不删除“不得外传”。

## 与摘要压缩的边界

C02 定义“哪些不能丢、挤出时留下什么证据、何时停止”；C10 才定义摘要生成、层级压缩、保真比较、递归摘要和回源算法。把 `summarize(history)` 写进 C02 的核心状态更新会提前吞掉 C10。

## 常见失败与排查

- **最近优先覆盖硬约束**：检查 hard gate 是否在相关性排序之前。
- **无限 pin**：统计 pin owner/reason/expiry 缺失项，防止全部对象不可挤出。
- **摘要后无法回源**：检查 source_ref/reload_handle/digest。
- **挤出冲突只保留“最新事实”**：检查 conflict slot 是否属于 should_keep。
- **过载仍继续高风险动作**：检查 termination gate 是否消费 `budget_exhausted/degraded`。

## 指标与分母

- **必保项保留率**：分子为决策时版本正确且可见的 must_keep 项数；分母为该决策冻结的适用 must_keep 项数；零分母 `not_applicable`。
- **可恢复挤出率**：分子为拥有有效 source_ref/reload_handle/digest 的 eviction 数；分母为全部 eviction 数。
- **静默过载继续率**：分子为必保集无法容纳却仍产生业务动作的调用数；分母为检测到必保集超预算的调用数。

## 验证清单

- [ ] pin 含 owner、reason、scope 和退出条件。
- [ ] 主体、授权、硬约束不参与普通相关性竞争。
- [ ] eviction 有机器可读 receipt 和回源键。
- [ ] 冲突/未知不会因“节省 token”变成确定结论。
- [ ] 过载阶梯最终可以停止，而非无限压缩。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：逐步缩小预算，验证必保项和 reload handle。
- [[OC-P0-03-项目总览|OpenClaw 案例]]：观察长任务上下文裁剪，仅作为项目证据。
- 面试题：[[QB-K08-记忆与状态#Q-K08-002：长对话摘要怎样不丢失关键事实与约束？|Q-K08-002]]、[[QB-K08-记忆与状态#Q-K08-014：记忆分层存储如何权衡召回质量、延迟和成本？|Q-K08-014]]。

## 权威资料与事实边界

- [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)（2025-09-29；核验：2026-09-02）：支撑 context 是有限资源、逐调用策展与最小高信号 token 的厂商工程观点；本文 pin/priority/eviction 状态机不是其通用标准。
- [Lost in the Middle](https://arxiv.org/abs/2307.03172)（arXiv:2307.03172，2023；核验：2026-09-02）：在论文所测多文档 QA 和 KV retrieval 中显示相关信息位置会影响表现；不能外推所有模型、窗口或任务，也不提供挤出阈值。

## 关联导航

[[K08-C02-N03-Observation候选归一化来源校验与可见性|上一页：Observation 准入]] · [[K08-C02-章节导读|章节导读]] · [[K08-C02-N05-Canonical工作状态与逐调用Context投影|下一页：Canonical 与投影]] · [[K08-C10-章节导读|摘要与压缩]] · [[K08-领域地图]]
