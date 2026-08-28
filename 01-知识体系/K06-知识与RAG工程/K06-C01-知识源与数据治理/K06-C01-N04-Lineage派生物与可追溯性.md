---
id: K06-C01-N04
title: Lineage、派生物与可追溯性
type: knowledge
domain: K06-知识与RAG工程
topic: 知识源与数据治理
level: advanced
status: reviewed
aliases:
  - RAG 数据血缘与派生图
  - Knowledge Lineage
tags:
  - agent/rag/lineage
  - data/provenance/derivation
  - observability/citation/trace
created: 2026-08-28
updated: 2026-08-28
---

# Lineage、派生物与可追溯性

## 一句话结论

RAG 的 lineage 必须把原始对象经过解析、chunk、embedding、索引、缓存和摘要直至答案 citation 的每次派生串成可查询图，否则无法解释答案、定位错版，也无法证明删除传播到哪里。

## 前置知识

- 已理解 [[K06-C01-N03-版本有效时间与来源冲突|版本、有效时间与来源冲突]]。
- 熟悉 chunk、embedding、vector index、reranker 与生成答案的基本链路。
- 知道 trace 表示一次运行观察，lineage 表示跨运行的派生关系；两者需关联但不等同。

## 本页问题

1. 一个 citation 怎样回到原文中的稳定字节或页码范围？
2. parser 或 embedding 升级后，哪些派生物必须重建？
3. 删除一份源文档时，怎样枚举 chunk、vector、cache、summary 和 citation？

## 准确定义与术语

| 术语 | 定义 |
|---|---|
| Provenance | 关于实体由谁、通过什么活动、在何时产生或使用的可交换描述 |
| Lineage | 面向数据派生与影响分析的 provenance 子图 |
| Entity | 原文版本、chunk、vector、摘要、索引记录或 citation 等可标识对象 |
| Activity | parse、chunk、embed、index、summarize、answer 等变换运行 |
| Agent | 执行或负责活动的人、服务、模型或组织角色 |
| Derivation edge | `output wasDerivedFrom input`，并绑定 activity/run/version |
| Citation anchor | 可回到不可变源版本的页码、段落、字符或结构路径 |

## 核心机制

### 图而不是字符串链

一个 chunk 可能来自多个表格单元，一份摘要可能组合多个 chunk，一个答案也可能引用多个来源。因此 lineage 是有向无环派生图（循环工作流需按版本/运行展开），不是单一 `parent_id`。

### 内容身份与处理身份分离

- `content_hash` 判断字节内容是否相同。
- `entity_id` 表示治理身份，即便内容相同、ACL 或有效时间不同也不能合并。
- `run_id` 标识一次活动执行。
- `transform_version` 固定 parser、chunker、embedding、Prompt 或代码版本。

### 引用必须穿透生成层

答案 citation 不应只保存“检索结果第 2 条”。它应保存 `answer_span → consumed_chunk → source_anchor → source_version`，并记录检索、重排和生成 run。模型文本声称“根据某文档”不构成 lineage 证据。

### 影响分析使用反向边

当 source version 被撤回或 parser 被判有 bug 时，从目标实体沿 `derived_from` 反向查询所有活跃派生物，形成重建、隔离或删除计划。查询结果必须能与回执集合对账。

## 状态、数据结构与接口

### 派生活动状态

`planned → started → inputs_bound → output_committed → lineage_committed|lineage_failed`

只有 `lineage_committed` 的输出可进入生产消费。若数据写成功但 lineage 写失败，输出进入隔离区，避免形成不可治理的“孤儿向量”。

### 边记录

```json
{
  "edge_id": "edge-9f7",
  "input_entity": "source:handbook@sha256:abc",
  "output_entity": "chunk:handbook:page12:para3@sha256:def",
  "activity": "chunk",
  "run_id": "run-018f",
  "transform_version": "chunker-v3.2.1",
  "generated_at": "2026-08-28T02:10:00Z",
  "anchor": {"page": 12, "paragraph": 3},
  "policy_snapshot": "policy-rag-v8"
}
```

### 必需接口

```text
POST /lineage/events                 # 幂等写入 activity/entity/edge
GET  /lineage/upstream/{entity_id}   # citation 回溯
GET  /lineage/downstream/{entity_id} # 删除和影响分析
POST /lineage/verify                 # 检查断边、循环、版本与 anchor
```

事件写入使用 `run_id+output_entity` 幂等键。接口返回图版本和遍历截断标记；达到深度或节点上限时不能把不完整图表述为“全部派生物”。

## 可复现 RAG 示例

### 场景：解析器升级造成表格列错位

准备一份两页 PDF fixture，其中第二页有“地区/额度/有效期”三列表格。用 parser v1 和 v2 分别解析，同一原文版本生成两组 chunk 与 vector。

1. v1 故意把上海额度对齐到北京行；v2 保持正确列关系。
2. 查询“上海额度”，保存检索候选与答案 citation。
3. 对 v1 错误 citation 执行 upstream 查询，预期返回 source page、parser v1 run、chunker 与 embedding 版本。
4. 将 parser v1 标为 quarantined，执行 downstream 查询，预期枚举 v1 chunk、vector、cache 和相关答案 citation，不包含 v2 派生图。

该例可在本地用固定 PDF 与假 embedding ID 重放，验证的是派生关系与影响集合，不声称真实解析器准确率。

## 工程契约

- 所有生产派生实体先写数据，再以同一提交协议或 outbox 写 lineage；任一失败不得静默放行。
- 每条边绑定 input/output version、activity run 和 transform version。
- chunk anchor 指向不可变源版本；offset 算法变化需新建 anchor version。
- ACL、许可、有效时间和 tombstone 状态沿图传播，但 lineage 系统本身不能替代策略引擎。
- 下游遍历结果带 `complete=true|false`；不完整遍历不能签发删除完成回执。

## 边界与权衡

- 全字段级 lineage 最可解释但成本高；可按风险在 source→chunk→answer 保持强边，在低风险中间步骤使用批次边。
- 内容 hash 去重节省存储，却不能合并不同租户、许可或有效时间的治理身份。
- OpenLineage 关注 job/run/dataset 事件；RAG 的 chunk、citation 和策略继承需要自定义 facet 或旁路实体模型。
- citation 可追溯证明“用了什么证据”，不证明证据真实、获许可、相关或当前有效。

## 失败诊断

| 症状 | 最小观测 | 诊断 | 处置 |
|---|---|---|---|
| 答案只能回到搜索 URL | citation 无 source version/anchor | 引用是展示链接，不是 provenance | 重建 anchor 与版本化引用 |
| 删除影响集为空 | source 有 chunk，但无 outbound edge | lineage 先后顺序或 outbox 丢失 | 隔离孤儿并补偿写边 |
| parser bug 污染新索引 | transform version 未进实体键 | 不同处理版本被覆盖 | 新建派生实体并冻结旧图 |
| 跨租户 hash 被合并 | entity 只有 content hash | 内容身份替代治理身份 | entity key 加 tenant/rights/ACL |
| 图查询声称完成但被截断 | response 无 completeness 标志 | 遍历上限被隐藏 | 阻断删除完成并分页续查 |

## 指标与分母

- **生产派生边完整率（比例）：** 分子为具有可解析 upstream entity、activity run 和 transform version 的生产派生实体数；eligible denominator 为观察窗内首次进入可检索或可引用状态的 chunk、vector、summary、cache record 与 citation 数；临时 sandbox 输出排除；零分母记 `not_applicable`。
- **Lineage verify 完成率（比例）：** 分子为在 verify deadline 前得到 `complete=true`、且断边/循环/版本/anchor 检查均形成确定结果的生产派生实体数；eligible denominator 为到达 verify deadline 的全部应验证生产派生实体数；遍历超时、图截断、验证服务故障和未知节点均保留在分母并记为未完成，临时 sandbox 输出排除；零分母记 `not_applicable`。
- **孤儿派生物率（条件比例）：** 分子为完整验证后确认无法回溯到 active 或合法保留 source version 的生产实体数；eligible denominator 仅为同窗内 `complete=true` 的生产派生实体数；该指标必须与 Lineage verify 完成率并列，不能用缩小后的条件分母代表全体生产实体，零分母记 `not_applicable`。
- **影响图遍历时延（非比例）：** eligible sample 为指定 source version、遍历返回 `complete=true` 且节点计数可核验的 downstream 查询；报告 P50/P95 和最大值，单位毫秒，并按节点数分桶；超时查询作为失败率另报而非补成 deadline。

## 验证清单

- [ ] 每个 citation 可回到 source version 与稳定 anchor。
- [ ] transform version 变化生成新派生实体。
- [ ] lineage 写失败的输出不会被在线检索。
- [ ] downstream 图覆盖 chunk/vector/cache/summary/citation。
- [ ] 图截断、循环或未知节点阻止“complete”结论。
- [ ] 同内容跨租户不会因 hash 去重扩大可见范围。

## P0–P4 项目映射（建议）

| 阶段 | Lineage 深度 | 验收方式 |
|---|---|---|
| P0 | 定义 entity/activity/edge 与稳定 ID | 小图手工核对 |
| P1 | source→chunk→vector 强边 | ingestion 回放 |
| P2 | 检索候选与 citation 回溯 | 答案 anchor 测试 |
| P3 | cache/summary 和策略快照入图 | parser bug 影响演练 |
| P4 | 跨系统图、删除对账与 SLO | 完整性扫描和大图压测 |

## 面试追问

### 1. 为什么日志不能替代 lineage？

- **回答主线：** 日志是运行事件流，未必提供稳定实体、版本和可查询派生边；lineage 需要跨运行保留输入输出关系和完整性语义。
- **失分点：** 只说“日志不好查”，没有指出身份与图关系。

### 2. 如何避免 lineage 写失败产生孤儿向量？

- **回答主线：** 事务/outbox、幂等事件、隔离状态和 reconcile 扫描；只有 lineage committed 输出能晋级生产。
- **失分点：** 依赖人工定期检查，没有门禁。

### 3. 相同内容 hash 可以共用一份 vector 吗？

- **回答主线：** 计算结果可物理复用，但治理实体必须按 tenant、rights、ACL、有效时间隔离，检索授权不能继承最宽边界。
- **失分点：** 只按 hash 全局去重导致串租。

## 权威资料与事实边界

- [W3C PROV Overview](https://www.w3.org/TR/prov-overview/)（英文，核验：2026-08-28）：PROV 家族提供 Entity、Activity、Agent 和派生等 provenance 模型。本文的 RAG 实体粒度与提交门禁是实现设计。
- [OpenLineage 官方文档](https://openlineage.io/docs/)（英文，核验：2026-08-28）：OpenLineage 定义 Dataset、Job、Run 及可扩展 facet 的事件模型。它不自动覆盖本文列出的 chunk、vector、cache、summary、citation。
- [OpenLineage Object Model](https://openlineage.io/docs/next/spec/object-model/)（英文，核验：2026-08-28）：页面说明运行态与设计态事件及数据集版本等 facet。使用 `next` 文档需固定具体实现版本，不能假设所有后端均已支持。
- [W3C DCAT 3](https://www.w3.org/TR/vocab-dcat-3/)（英文，核验：2026-08-28）：DCAT 区分 dataset 与 distribution 并提供版本关系；本文的在线影响图查询不由 DCAT 规范定义。

## 关联导航

[[K06-C01-章节导读|上级：知识源与数据治理]] · [[K06-C01-N03-版本有效时间与来源冲突|上一页：版本与冲突]] · [[K06-C01-N05-删除Tombstone与传播回执|下一页：删除与传播回执]] · [[K07-领域地图|跨域：可观测性与评测]]
