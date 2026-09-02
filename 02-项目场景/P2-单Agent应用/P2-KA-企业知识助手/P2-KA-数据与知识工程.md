---
id: P2-KA-DATA
title: 企业知识助手数据与知识工程
type: project
maturity: P2
project_code: P2-KA
domains: [K06-知识与RAG工程, K08-记忆与状态, K14-安全权限与治理]
status: reviewed
aliases: [知识助手数据工程, P2-KA 知识流水线]
tags: [project/p2, rag/data, acl]
created: 2026-08-26
updated: 2026-09-02
---

# 企业知识助手数据与知识工程

## 角色、触发与交付物

内容所有者发布或撤销制度，连接器检测内容/ACL 变更，知识管理员复核解析异常。交付物是带来源、结构、版本、生效区间、ACL 和删除墓碑的可检索块，以及失败队列和质量报告。

## 生命周期、状态机与结构

`DISCOVERED → HASHED → PARSED → QUALITY_CHECKED → ACL_RESOLVED → CHUNKED → INDEXED → ACTIVE`；修订进入 `SUPERSEDED`，删除进入 `REVOKE_PENDING → TOMBSTONED → PURGED`。索引写入以 `(tenant_id, doc_id, version, parser_version)` 幂等。

```ts
type KnowledgeChunk = {
  chunk_id:string; doc_id:string; version:string; parent_path:string[];
  text_hash:string; locator:{page?:number; heading?:string; offsets?:[number,number]};
  valid_from?:string; valid_to?:string; acl:{inherited_from?:string; principals:string[]};
  sensitivity:string; parser_version:string; embedding_version:string;
}
```

```pseudo
on_change(event):
  assert event.source_version > catalog.current_version
  doc = parse_and_gate(event.blob)
  acl = resolve_inheritance(event.object_path, event.acl_etag)
  atomic_swap(index.build(doc, acl), old_version)
```

## 最小知识夹具与重建顺序

`KA-DEMO-01` 只需要三个对象：`travel-policy-v3`（允许、生效）、`travel-policy-v2`（已撤销）、`finance-manager-annex`（当前主体拒绝）。每个对象固定正文哈希、版本、生效区间、ACL etag 与 locator；索引产物写入 `fixture_manifest.yaml`，不得以文件名或标题代替对象 ID。

可复现顺序为：清空夹具命名空间 → 导入原始样本 → 解析并核对哈希 → 解析 ACL 继承 → 写 v2 墓碑 → 构建 `ks-ka-demo-01` → 用同一主体执行 search/read 探针。预期只召回 v3；v2 与附件既不能进入模型上下文，也不能通过“无权访问某标题”的文本侧漏。

## 失败、恢复与目标门槛

OCR/表格结构不合格进入隔离区；ACL 无法解析则禁止索引；原文已撤销而索引未删除时先写 deny tombstone 再异步清理；解析器升级用 shadow index 对比并可整库回滚。建议目标：抽检字段/结构准确率 ≥98%，ACL 完整率 100%，删除墓碑写入 P95 ≤60 秒，增量任务可重放率 100%，重复块率 ≤1%；均为目标而非现状。

## 安全与成本权衡

细粒度块提高召回但扩大索引与 ACL 复制成本；父子块可兼顾定位和上下文。共享 embedding 缓存不得跨权限域；原始文件、派生文本和向量沿用同一数据分级与保留期限。过度打破 ACL 继承会增加权限同步与查询过滤成本，应保留 `inherited_from` 和源系统版本。

## 验收与证据

建立含扫描件、表格、父子继承、独立 ACL、修订和删除的黄金文档集，核对解析字段、页级定位、内容哈希、继承链与墓碑传播；执行解析器升级 shadow 对比和撤销竞态演练。证据包括源/派生哈希、质量抽检、索引 diff、ACL 判定和可重放失败队列。

教学夹具额外保存 `source-hashes.json`、`chunk-manifest.jsonl`、`acl-resolution.jsonl`、`tombstones.jsonl` 四份 E0/E1 证据。清理时删除夹具命名空间和临时签名链接，但保留脱敏 manifest 与断言结果，确保下一次从零重建而不是复用旧索引。

## 关联

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C02-N02-类型化数据包与上下文传播]] · [[K03-C05-N03-数据权限合规与禁止结果]] · [[K03-C05-N04-需求可追踪性冲突与基线]] · [[P0-项目地图]] · [[P1-04-项目总览]] · [[QB-K06-知识与RAG工程#Q-K06-002：复杂文档如何解析、切分并保留结构？|Q-K06-002]]
