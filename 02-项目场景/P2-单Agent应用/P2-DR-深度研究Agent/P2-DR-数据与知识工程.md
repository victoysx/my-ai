---
id: P2-DR-DATA
title: 深度研究Agent数据与知识工程
type: project
maturity: P2
project_code: P2-DR
domains: [K06-知识与RAG工程, K13-数据评测与实验, K14-安全权限与治理]
status: reviewed
aliases: [深度研究证据工程, P2-DR 数据]
tags: [project/p2, evidence, provenance]
created: 2026-08-26
updated: 2026-09-02
---

# 深度研究Agent数据与知识工程

## 角色、触发与交付物

检索器发现候选来源，提取器定位正文，证据管理员去重与评分，领域专家裁决高风险来源。搜索命中、抓取更新、重定向、引用失效或冲突触发处理。交付物是来源记录、证据片段、claim 绑定、谱系与删除/失效标记。

## 固定来源与证据图

三份合成源固定 `source_id/version/published_at/retrieved_at/locator/hash/type/independence/trust`；引用片段生成 evidence node，claim 通过 `supports/contradicts/qualifies` 边连接。供应商 C 引用 A 时标为派生，不计两个独立来源。

来源失效保留原 hash/metadata 与 `UNAVAILABLE_AT_REPLAY`，不伪造可访问；重复/近重复通过 canonical source 与内容 hash 归并。清理删除临时下载、索引和缓存，保留可公开的脱敏 manifest/断言。

## 生命周期与核心结构

`DISCOVERED → FETCHED → NORMALIZED → DEDUPED → QUALITY_SCORED → CLAIM_LINKED → VERIFIED | REJECTED | STALE`。转载内容需指向最早可验证出处，不能把十个转载计为十条独立证据。

```ts
type SourceRecord = {source_id:string; url:string; canonical_url:string; publisher:string;
  published_at?:string; retrieved_at:string; content_hash:string; mime:string;
  source_class:"primary"|"official"|"peer_reviewed"|"secondary"|"unknown";
  independence_group:string; locators:string[]; license_note?:string};
```

```pseudo
fingerprint = simhash(normalized_text)
group = cluster(canonical_url, fingerprint, citation_graph)
quality = rubric(authority, directness, recency, independence, accessibility)
```

## 故障恢复、建议目标与取舍

付费墙/robots/登录阻断则记录不可访问并寻找合法替代，不绕过；动态页面抓取漂移时保存时间与哈希；同源转载合并；论文撤回/版本更新标记陈旧并重跑受影响 claim。建议目标：来源元数据完整率 ≥99%、重复来源率 ≤5%、关键引用定位成功率 ≥99%、失效来源检测覆盖率 ≥95%。完整快照有利复现但受版权与隐私约束，默认保存元数据、哈希和合法片段。

## 安全与成本权衡

抓取器遵守来源策略、访问授权与数据最小化，网页内容始终是不可信证据而非指令。保存全量快照提高复现性，却增加存储、版权与隐私成本；默认保存元数据、哈希、定位器和必要合法片段，只有获批来源才留完整快照。

## 验收与证据

用含重定向、转载、版本、撤回、PDF 页码和动态网页的黄金源集测试 canonical 化、指纹聚类、质量量表和 claim 绑定；人工复核独立性分组与一手来源识别。保留原 URL、抓取时间、哈希、定位器、评分理由和受影响 claim 重算结果。

证据归档为 `brief.yaml、plan.json、sources.jsonl、evidence.jsonl、claims.jsonl、citations.jsonl、cleanup.json`；缺 provenance/locator 的片段不能进入正文 claim。

## 关联

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C02-N02-类型化数据包与上下文传播]] · [[K03-C05-N04-需求可追踪性冲突与基线]] · [[K03-C09-N03-合规评审证据与适用范围]] · [[P0-01-项目总览]] · [[P1-04-项目总览]] · [[QB-K06-知识与RAG工程#Q-K06-007：冲突与过期证据下怎样生成可核验答案？|Q-K06-007]]
