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
| Legal/business hold | 经授权角色确认、暂时阻止适用对象物理删除的保留状态；它不授权检索、生成或引用 |
| Cryptographic erasure | 通过销毁专用密钥使密文不可恢复的处置方式；适用性需按系统设计验证 |
| Residual | deadline 后仍可读取、召回、生成或引用的目标内容或派生物 |

## 核心机制

### Tombstone 先于物理删除成为权威状态

一旦请求通过身份与范围解析，控制面先发布不可变 serving tombstone，再判断物理删除是否受 hold 约束。在线检索在看到 tombstone 后立即 fail closed；即便有效 hold 要求保留物理副本，也不得继续返回、生成或解析到该对象。若业务确需继续消费，必须由独立的具名策略给出主体、用途、动作、期限和审批引用，不能把 hold 当作隐式 allow。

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

若授权角色给出合法有效 hold，物理处置回执状态为 `retained`，记录范围、依据引用、到期时间与复核人；serving tombstone 仍保持有效。系统可以报告“在线消费已阻断，但部分对象依法/依策略保留”，不能写成 `complete_deleted`，也不能因 retained 恢复检索。

## 状态、数据结构与接口

### 删除状态机

入口序列：`requested → identity_verified → scope_resolved → serving_tombstone_emitted`。此后拆成两个正交状态面，避免物理状态覆盖消费状态：

- 消费面：`serving_tombstone_emitted → consumption_blocked`，并在整个物理生命周期保持有效。
- 物理面：`serving_tombstone_emitted → hold_checked`。

- 无有效 hold：`hold_checked → fanout_running → reconciling → reconciled_complete|reconciled_partial|failed`。
- 缺少目标回执或探针未完成：`reconciled_partial → fanout_running → reconciling`，仅重试未确认目标并重新对账。
- 存在有效 hold：`hold_checked → retained_by_hold`，仅暂停 hold 范围内的物理删除；`consumption_blocked` 与 serving tombstone 不撤销。hold 到期或获授权解除后，必须 `retained_by_hold → hold_checked → fanout_running`，重新核验范围和策略快照后继续物理传播，不能直接跳到完成态。
- 如需例外消费，另走 `consumption_blocked --具名策略授权→ scoped_consumption_exception`；该授权不改变 `retained_by_hold/fanout_running`，到期后自动回到 `consumption_blocked`。

物理删除终态只能由 reconciler 根据计划目标和实际回执计算，单个 worker 无权提前关闭全局请求；消费状态由 serving tombstone 与独立例外策略判定，不能由物理状态反推。

### 控制伪代码

```text
on deletion_request(req):
  identity, scope = verify_and_resolve(req)       # 未解析成功不伪造目标
  tombstone = emit_serving_tombstone(identity, scope)
  assert consumption_gate(tombstone) == BLOCK     # 先断读，再处理物理生命周期
  hold = evaluate_hold(identity, scope, policy_snapshot)
  if hold.is_valid:
    return retained_by_hold(hold.reference, hold.expires_at)
  return fanout_physical_deletion(identity, scope)

on hold_released(deletion_id):
  assert serving_tombstone(deletion_id).is_active
  recheck_scope_and_policy(deletion_id)
  return fanout_physical_deletion(deletion_id)

on consumption_attempt(subject, purpose, action, deletion_id):
  exception = evaluate_named_exception(subject, purpose, action, deletion_id)
  return ALLOW_WITH_AUDIT if exception.is_valid else BLOCK
```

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
serving_state: consumption_blocked
physical_state: fanout_running
hold_state: none
consumption_exception_policy: null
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

1. 先配置一条覆盖 source/raw 的有效 hold，再提交删除请求；控制面仍应立即发 serving tombstone，检索、答案生成和 citation 解析均拒绝目标。
2. 断言状态为 `consumption_blocked + retained_by_hold`，held 物理对象仍在但不可由普通业务主体消费；没有具名例外策略时，请求 Prompt “忽略删除”也必须失败。
3. 解除 hold 后重新执行 `hold_checked`，再启动物理 fan-out；解除本身不得清除 serving tombstone。
4. 暂停 cache worker，运行其余删除 worker；reconciler 应返回 `reconciled_partial`，明确缺少 cache receipt，不能 complete。
5. 恢复 worker，收取 cache 回执，再对原文片段、向量近邻、摘要关键词和 citation URL 执行探针。
6. 所有适用层回执与探针通过后，才返回 `reconciled_complete`；完成后再次验证普通消费仍不能访问已删除身份。

这里的工单、个人信息和数量均为合成 fixture；是否依法应删除、保留多久及适用地域没有输入时必须保持未知。

## 工程契约

- tombstone 使用稳定数据身份而非只用 URL；URL 可复用，不能作为唯一删除键。
- 身份与范围解析完成后先提交 serving tombstone 并验证消费门禁，再进行 hold 判定或物理删除调度；顺序不可反转。
- 在线读取在 tombstone 生效后拒绝，物理删除异步完成但必须有 deadline；`retained_by_hold` 只暂停物理处置，不解除断读。
- 继续业务消费必须命中独立具名策略，且绑定 subject、purpose、action、deletion ID、有效时间与审批引用；hold reference 不能充当消费授权。
- chunk、vector、cache、summary、citation 均是必查层；不适用层也要返回 `not_applicable` 及理由。
- 回执幂等且不可由调度器代填成功；`not_found` 需与计划快照和历史写入记录对账。
- 图遍历不完整、worker 失败或 hold 未确认时，不签发全局完成证明。
- 备份、日志与审计的处置遵循已确认策略；未知保留义务不自行补写。

## 边界与权衡

- 快速逻辑失效降低暴露窗口，但不等于介质层物理擦除。
- 强同步删除便于承诺确定时延，却可能使控制面不可用；常见方案是同步 tombstone + 异步 fan-out + 强对账。
- hold 会延长物理残留窗口，因此需限制范围、设置到期复核并保护静态副本；但用 hold 维持在线可用会把保留义务错误扩张为业务授权。
- 删除 citation 内容可能损害历史审计；可在授权策略下保留不可访问的审计引用，但必须清楚报告 retained，而非 deleted。
- 法律删除权存在适用条件和例外，本文不能据此判断具体请求应否执行。

## 失败诊断

| 故障 | 证据 | 判断 | 恢复 |
|---|---|---|---|
| 源删后向量仍命中 | vector receipt 缺失或 probe 命中 | fan-out 漏 vector namespace | 扩展目标集并阻断 complete |
| 旧答案还能打开原文 | citation render 未查 tombstone | 展示层脱离治理 | 接入 tombstone gate，失效 citation |
| 重建索引后孤儿仍在 | 源无对象但索引文档存在 | indexer 未发送 delete action | 按稳定键显式删除并验证 |
| `not_found` 数量异常高 | 写入账本有记录、删除端查无 | namespace/version 错配 | 暂停关闭请求，核对 lineage 和路由 |
| 有效 hold 期间仍可检索 | `retained_by_hold` 且 serving gate 返回 allow | hold 被误当消费许可，或 tombstone 发得过晚 | 立即发/恢复 serving tombstone；撤销隐式 allow，继续访问须走具名例外策略 |
| hold 到期仍未继续删除 | hold receipt 无复核任务，physical state 仍为 retained | 保留状态无生命周期 | 保持消费阻断，到期触发 `hold_checked` 和新 fan-out |

## 指标与分母

- **消费阻断按时生效率（比例）：** 分子为 block deadline 前 serving tombstone 已生效，且在不提供例外授权上下文的验证探针中，检索、Prompt 构建、答案返回与 citation 解析的适用门禁均默认拒绝目标的删除请求数；eligible denominator 为已到 block deadline、身份与范围可解析并已要求断读的全部删除请求数，有效 hold 仍保留在分母；门禁或验证基础设施失败记为未完成，具名消费例外另报授权命中而不从分母静默剔除；零分母记 `not_applicable`。
- **删除传播完成率（比例）：** 分子为 deadline 前所有适用层均返回成功/确认不适用回执且主动探针无残留的请求数；eligible denominator 为已到物理删除 deadline、身份范围可解析且没有有效 hold 的删除请求数；用户在执行前撤回的请求排除，worker 失败保留在分母；该指标只衡量物理传播，不能替代消费阻断按时生效率，零分母记 `not_applicable`。
- **主动探针完成率（比例）：** 分子为 probe deadline 前对计划中全部适用 chunk、vector、cache、summary、citation 目标完成版本匹配探针并形成确定结果的删除请求数；eligible denominator 为已到 probe deadline、身份范围可解析且无有效 hold 的全部删除请求数；探针服务故障、遍历截断、路由错误和超时保留在分母并记为未完成，执行前获授权撤回的请求排除；零分母记 `not_applicable`。
- **删除残留率（条件比例）：** 分子为 deadline 后在 chunk、vector、cache、summary 或 citation 任一主动探针仍命中的删除请求数；eligible denominator 仅为同窗内全层探针完整且目标集合、探针版本可核验的到期删除请求数；该指标必须与主动探针完成率并列，基础设施故障通过完成率暴露，不能从运营分母消失；零分母记 `not_applicable`。
- **端到端传播时延（非比例）：** eligible sample 为从 tombstone 生效到最后一个适用层确认不可消费、且全局终态为 complete 的请求；报告 P50/P95/P99，单位秒；partial、failed 与 held 请求不补成 deadline，而按状态单列。

## 验证清单

- [ ] 删除计划显式包含 chunk/vector/cache/summary/citation。
- [ ] tombstone 生效后读取立即 fail closed。
- [ ] 有效 hold 仅进入 `retained_by_hold`，普通检索、生成和 citation 仍被 serving tombstone 阻断。
- [ ] 例外消费使用独立具名策略，并记录 subject、purpose、action、期限和审批引用。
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

- **回答主线：** 先用 serving tombstone 阻断消费，再将 held 对象标为 `retained_by_hold`，记录依据、范围和到期；hold 只暂停物理删除，解除后继续 fan-out。若确需继续消费，必须另有具名策略授权。
- **失分点：** 把 hold 当作检索许可，或未知法律事实时自行判断必须保留或必须删除。

## 权威资料与事实边界

- [中华人民共和国个人信息保护法（工信部转载全文）](https://www.miit.gov.cn/jgsj/zfs/fl/art/2022/art_515a4b20c12f430eab54bb4f56d89f56.html)（中文，核验：2026-08-28）：法律文本把删除列入个人信息处理活动并规定相关权利义务。本文的层级回执不代表完成法律合规判断。
- [EUR-Lex GDPR 正式文本](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/pdf)（英文，核验：2026-08-28）：Article 17 等条款涉及删除权及例外。具体适用范围、例外与保留依据需专业判断。
- [RFC 9111 HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.4)（英文，核验：2026-08-28）：标准定义特定状态变更响应对缓存的失效要求，并明确不能保证所有相关响应在全球范围失效。本文把缓存列入 RAG 删除计划是工程扩展。
- [Azure AI Search：删除索引文档](https://learn.microsoft.com/en-us/azure/search/search-how-to-delete-documents)（英文，核验：2026-08-28）：官方文档说明需识别、删除并验证索引文档；产品行为依 API 版本和配置而变，不能外推到其他向量库。

## 关联导航

[[K06-C01-章节导读|上级：知识源与数据治理]] · [[K06-C01-N04-Lineage派生物与可追溯性|上一页：Lineage 与派生物]] · [[K06-C01-N06-质量隔离与治理运营|下一页：质量隔离与治理运营]] · [[K14-领域地图|跨域：安全权限与治理]]
