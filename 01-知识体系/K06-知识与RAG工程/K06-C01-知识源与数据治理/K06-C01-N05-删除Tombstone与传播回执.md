---
id: K06-C01-N05
title: 删除 Tombstone 与传播回执
type: knowledge
domain: K06-知识与RAG工程
topic: 知识源与数据治理
level: advanced
status: reviewed
aliases:
  - RAG 删除传播与对账
  - Tombstone and Deletion Receipts
tags:
  - agent/rag/deletion
  - data/lifecycle/tombstone
  - governance/erasure/receipt
created: 2026-08-28
updated: 2026-08-28
---

# 删除 Tombstone 与传播回执

## 一句话结论

源对象删除只是删除流程的起点；完成条件必须是 tombstone 已沿 lineage 传播到 raw、chunk、vector、cache、summary、citation 等适用派生层，并由每一层返回可核验终态或具名保留原因。

## 前置知识

- 已理解 [[K06-C01-N04-Lineage派生物与可追溯性|Lineage、派生物与可追溯性]]。
- 熟悉幂等键、事件投递、重试、最终一致性和 reconciliation。
- 知道删除请求可能受合同、法律保留、审计与备份策略约束；未知规则不能由工程人员或模型补写。

## 本页问题

1. 为什么删除数据库源行后，向量和答案仍可能泄露内容？
2. tombstone 应携带哪些作用域、时间与原因字段？
3. 什么时候系统可以签发 `deletion_complete`，什么时候只能报告 partial/blocked？

## 准确定义与术语

| 术语 | 定义 |
|---|---|
| Deletion request | 对具名数据身份、派生范围和处理目的提出的删除/失效请求 |
| Tombstone | 表示对象不得继续作为活跃知识消费的持久化控制事件，不等于物理擦除本身 |
| Fan-out | 依据 lineage 与存储清单将删除命令分发到所有适用层 |
| Receipt | 某层对具名对象返回 `deleted/invalidated/not_found/retained/failed` 的可审计结果 |
| Legal/business hold | 经授权角色确认、暂时阻止物理删除的保留状态 |
| Cryptographic erasure | 通过销毁专用密钥使密文不可恢复的处置方式；适用性需按系统设计验证 |
| Residual | deadline 后仍可读取、召回、生成或引用的目标内容或派生物 |

## 核心机制

### Tombstone 先于物理删除成为权威状态

一旦请求通过身份、范围和保留检查，控制面发布不可变 tombstone。在线检索在看到 tombstone 后立即 fail closed，即便部分物理副本尚未清除，也不得继续返回对象。

### 传播集合来自 lineage 与存储拓扑的并集

只查 lineage 会漏掉未正确登记的孤儿派生物；只查静态拓扑又无法知道具体对象。因此计划集合应为：

$$
targets = lineage\_descendants(entity) \cup inventory\_matches(identity\_keys)
$$

二者不一致本身就是治理事故，不能取较小集合后宣告完成。

### 层级处置必须显式

| 层 | 最低处置要求 | 回执关键字段 |
|---|---|---|
| raw/source snapshot | 删除、隔离或依法保留 | object version、hold reference |
| chunk | 失效全部分块与倒排项 | chunk ids、count、index version |
| vector | 按实体键删除并验证不可召回 | vector ids、namespace、probe result |
| cache | 失效 query/result/evidence cache | cache keys/prefix、evicted_at |
| summary | 删除独立摘要及聚合派生物 | summary id、upstream set |
| citation | 禁止历史/新答案解析到已删内容 | citation id、render policy result |

“索引已重建”不是这些回执的替代品；具体搜索服务可能不会自动移除源端已消失的孤儿文档。

### 保留不是成功删除

若授权角色给出合法有效 hold，回执状态为 `retained`，记录范围、依据引用、到期时间与复核人。系统可以报告“请求已处理但部分对象依法/依策略保留”，不能写成 `complete_deleted`。

## 状态、数据结构与接口

### 删除状态机

`requested → identity_verified → scope_resolved → hold_checked`

- 无有效 hold：`hold_checked → tombstone_emitted → fanout_running → reconciling → reconciled_complete|reconciled_partial|failed`。
- 缺少目标回执或探针未完成：`reconciled_partial → fanout_running → reconciling`，仅重试未确认目标并重新对账。
- 存在有效 hold：`hold_checked → blocked_by_hold`；hold 到期或获授权解除后，必须 `blocked_by_hold → hold_checked → tombstone_emitted|fanout_running`，重新核验范围和策略快照后再继续，不能直接跳到完成态。

终态只能由 reconciler 根据计划目标和实际回执计算，单个 worker 无权提前关闭全局请求。

### Tombstone 与回执

```yaml
deletion_id: del-20260828-0041
subject_entity: source:ticket-481@v3
requested_at: 2026-08-28T03:00:00Z
effective_at: 2026-08-28T03:02:00Z
scope: [raw, chunk, vector, cache, summary, citation]
reason_code: consent_withdrawn
policy_snapshot: retention-v6
lineage_snapshot: graph-991
status: fanout_running
```

```json
{
  "deletion_id": "del-20260828-0041",
  "layer": "vector",
  "target_id": "vec:ticket-481:*",
  "result": "deleted",
  "observed_count": 12,
  "verified_at": "2026-08-28T03:04:21Z",
  "worker_version": "vector-delete-v4",
  "evidence_ref": "audit://delete/0041/vector"
}
```

### 接口

```text
POST /deletions                     # 创建请求，返回 deletion_id
POST /deletions/{id}/receipts       # 幂等登记层级回执
GET  /deletions/{id}/plan           # 计划目标、图完整性、holds
POST /deletions/{id}/reconcile      # 计算全局终态
GET  /deletions/{id}/verification   # 主动探针与残留结果
```

## 可复现企业 Agent 示例

### 场景：客服工单中的个人信息撤回

在隔离测试租户创建工单 `ticket-481`，生成 3 个 chunk、3 个 vector、一条 FAQ summary、两个 query cache 和一个历史 citation。记录完整 lineage 后提交删除请求。

测试步骤：

1. 暂停 cache worker，运行其余删除 worker。
2. 检索端应在 tombstone 生效后立即拒绝目标，即使 cache 物理项尚在。
3. reconciler 应返回 `reconciled_partial`，明确缺少 cache receipt，不能 complete。
4. 恢复 worker，收取 cache 回执，再对原文片段、向量近邻、摘要关键词和 citation URL 执行探针。
5. 所有适用层回执与探针通过后，才返回 `reconciled_complete`。

这里的工单、个人信息和数量均为合成 fixture；是否依法应删除、保留多久及适用地域没有输入时必须保持未知。

## 工程契约

- tombstone 使用稳定数据身份而非只用 URL；URL 可复用，不能作为唯一删除键。
- 在线读取在 tombstone 生效后拒绝，物理删除异步完成但必须有 deadline。
- chunk、vector、cache、summary、citation 均是必查层；不适用层也要返回 `not_applicable` 及理由。
- 回执幂等且不可由调度器代填成功；`not_found` 需与计划快照和历史写入记录对账。
- 图遍历不完整、worker 失败或 hold 未确认时，不签发全局完成证明。
- 备份、日志与审计的处置遵循已确认策略；未知保留义务不自行补写。

## 边界与权衡

- 快速逻辑失效降低暴露窗口，但不等于介质层物理擦除。
- 强同步删除便于承诺确定时延，却可能使控制面不可用；常见方案是同步 tombstone + 异步 fan-out + 强对账。
- 删除 citation 内容可能损害历史审计；可在授权策略下保留不可访问的审计引用，但必须清楚报告 retained，而非 deleted。
- 法律删除权存在适用条件和例外，本文不能据此判断具体请求应否执行。

## 失败诊断

| 故障 | 证据 | 判断 | 恢复 |
|---|---|---|---|
| 源删后向量仍命中 | vector receipt 缺失或 probe 命中 | fan-out 漏 vector namespace | 扩展目标集并阻断 complete |
| 旧答案还能打开原文 | citation render 未查 tombstone | 展示层脱离治理 | 接入 tombstone gate，失效 citation |
| 重建索引后孤儿仍在 | 源无对象但索引文档存在 | indexer 未发送 delete action | 按稳定键显式删除并验证 |
| `not_found` 数量异常高 | 写入账本有记录、删除端查无 | namespace/version 错配 | 暂停关闭请求，核对 lineage 和路由 |
| hold 到期仍未继续删除 | hold receipt 无复核任务 | 保留状态无生命周期 | 到期触发重判和新 fan-out |

## 指标与分母

- **删除传播完成率（比例）：** 分子为 deadline 前所有适用层均返回成功/确认不适用回执且主动探针无残留的请求数；eligible denominator 为已到 deadline、身份范围可解析且没有有效 hold 的删除请求数；用户在执行前撤回的请求排除，worker 失败保留在分母；零分母记 `not_applicable`。
- **主动探针完成率（比例）：** 分子为 probe deadline 前对计划中全部适用 chunk、vector、cache、summary、citation 目标完成版本匹配探针并形成确定结果的删除请求数；eligible denominator 为已到 probe deadline、身份范围可解析且无有效 hold 的全部删除请求数；探针服务故障、遍历截断、路由错误和超时保留在分母并记为未完成，执行前获授权撤回的请求排除；零分母记 `not_applicable`。
- **删除残留率（条件比例）：** 分子为 deadline 后在 chunk、vector、cache、summary 或 citation 任一主动探针仍命中的删除请求数；eligible denominator 仅为同窗内全层探针完整且目标集合、探针版本可核验的到期删除请求数；该指标必须与主动探针完成率并列，基础设施故障通过完成率暴露，不能从运营分母消失；零分母记 `not_applicable`。
- **端到端传播时延（非比例）：** eligible sample 为从 tombstone 生效到最后一个适用层确认不可消费、且全局终态为 complete 的请求；报告 P50/P95/P99，单位秒；partial、failed 与 held 请求不补成 deadline，而按状态单列。

## 验证清单

- [ ] 删除计划显式包含 chunk/vector/cache/summary/citation。
- [ ] tombstone 生效后读取立即 fail closed。
- [ ] 每层回执绑定具体对象、版本、worker 和验证时间。
- [ ] `not_found` 会与历史写入记录对账。
- [ ] 图不完整或回执缺失时不能 complete。
- [ ] hold 有授权引用、范围、到期和复核动作。
- [ ] 主动探针覆盖关键词、向量近邻、摘要和 citation。

## P0–P4 项目映射（建议）

| 阶段 | 删除能力 | 验收输出 |
|---|---|---|
| P0 | 数据身份、层级清单和终态定义 | deletion contract |
| P1 | source/chunk/vector tombstone | 断读与幂等测试 |
| P2 | cache/summary/citation fan-out | 故障注入回执集 |
| P3 | lineage+inventory 对账、主动探针 | partial→complete 演练 |
| P4 | hold 生命周期、SLO 与审计证明 | 到期复核和残留报表 |

## 面试追问

### 1. 向量库返回 delete success 就能关闭请求吗？

- **回答主线：** 不能；它只覆盖一个层。还需 raw、chunk、cache、summary、citation 的适用回执、lineage 完整性与主动探针。
- **失分点：** 把单 API 2xx 当全链路证明。

### 2. 最终一致删除怎样避免传播期间继续泄露？

- **回答主线：** tombstone 在控制面同步生效，所有读取先查失效状态；物理 fan-out 异步但有 deadline、重试和 reconciler。
- **失分点：** 只说“等索引刷新”。

### 3. 合法保留和删除完成如何同时表达？

- **回答主线：** 将 held 对象作为具名非删除终态，记录依据引用、范围和到期；全局结果报告 partial/blocked，而不是伪造 deleted。
- **失分点：** 未知法律事实时自行判断必须保留或必须删除。

## 权威资料与事实边界

- [中华人民共和国个人信息保护法（工信部转载全文）](https://www.miit.gov.cn/jgsj/zfs/fl/art/2022/art_515a4b20c12f430eab54bb4f56d89f56.html)（中文，核验：2026-08-28）：法律文本把删除列入个人信息处理活动并规定相关权利义务。本文的层级回执不代表完成法律合规判断。
- [EUR-Lex GDPR 正式文本](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/pdf)（英文，核验：2026-08-28）：Article 17 等条款涉及删除权及例外。具体适用范围、例外与保留依据需专业判断。
- [RFC 9111 HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.4)（英文，核验：2026-08-28）：标准定义特定状态变更响应对缓存的失效要求，并明确不能保证所有相关响应在全球范围失效。本文把缓存列入 RAG 删除计划是工程扩展。
- [Azure AI Search：删除索引文档](https://learn.microsoft.com/en-us/azure/search/search-how-to-delete-documents)（英文，核验：2026-08-28）：官方文档说明需识别、删除并验证索引文档；产品行为依 API 版本和配置而变，不能外推到其他向量库。

## 关联导航

[[K06-C01-章节导读|上级：知识源与数据治理]] · [[K06-C01-N04-Lineage派生物与可追溯性|上一页：Lineage 与派生物]] · [[K06-C01-N06-质量隔离与治理运营|下一页：质量隔离与治理运营]] · [[K14-领域地图|跨域：安全权限与治理]]
