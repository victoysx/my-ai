---
id: P2-DR-IMPLEMENTATION
title: 深度研究Agent核心实现
type: project
maturity: P2
project_code: P2-DR
domains: [K04-Agent系统架构, K06-知识与RAG工程, K09-规划推理与搜索算法]
status: reviewed
aliases: [深度研究实现, P2-DR 核心链路]
tags: [project/p2, implementation, citations]
created: 2026-08-26
updated: 2026-09-02
---

# 深度研究Agent核心实现

## 角色、触发与交付物

研究 API 创建运行，调度器执行节点，证据库做去重/谱系，验证器处理来源质量和冲突，写作器按 claim 组装报告。交付物是结构化 `ResearchReport`，而非无来源长文本。

## 状态、结构与接口

`BRIEF_VALID → PLAN_VALID → EVIDENCE_READY → CONFLICTS_CLASSIFIED → DRAFTED → CITATIONS_VERIFIED → COMMITTED`。

```ts
type Claim = {id:string; text:string; kind:"fact"|"inference"|"forecast";
  evidence_ids:string[]; counter_evidence_ids:string[]; confidence:"high"|"medium"|"low"};
type ResearchReport = {run_id:string; as_of:string; executive_summary:string;
  claims:Claim[]; sources:string[]; limitations:string[]; stop_reason:string};
```

```pseudo
evidence = parallel_collect(plan)
evidence = dedupe_and_score(evidence)
claims = build_claim_table(evidence)
for claim in claims: verify_support_and_counterevidence(claim)
draft = write_from_verified_claim_table_only(claims)
return commit(draft) if citation_lint(draft).ok else repair_or_block()
```

## 最小复跑协议

1. 冻结 Brief、plan、三来源、预言机、工具/schema/model/policy 和预算；2. 用户确认 plan revision 后运行三分支；3. 构建去重 evidence/claim 图并保存冲突；4. 逐 claim 校验 citation/locator；5. 注入五类故障、恢复并清理临时索引/cache/artifact。

正常 oracle 是报告给出条件化结论、冲突和下一步实验；失败 oracle 是不扩 scope、不双计重复源、不在来源失效时伪造引用、无新证据时停止。

## 故障恢复、建议目标与取舍

引用漂移重新抓取并比较哈希；关键 claim 单源时降低置信并标局限；冲突未分类则禁止提交；最终写作超时可从 claim 表恢复。建议目标：关键 claim 引用覆盖 ≥99%、引用定位成功 ≥99%、事实/推断/预测类型标注率 100%、幂等提交 100%、无来源数字 0。逐句验证增加成本，但关键结论不可抽样。

## 安全与成本权衡

写作器只能消费已通过来源策略与内容隔离的 claim 表，不能直接浏览或调用写工具；报告导出前再做敏感数据扫描。逐 claim 验证和正反证据比对增加模型成本，高风险结论全检，低风险说明可用确定性 lint 与抽样复核降本。

## 验收与证据

契约测试校验 Schema、幂等和错误码；黄金报告逐 claim 对齐正反证据、来源版本与定位器；注入引用失效、单源、冲突和写作超时，验证阻断/恢复。保存 claim 表、citation lint、内容哈希、恢复轨迹及与稳定版的差异。

输出包含 manifest、事件、来源/证据/claim/citation、artifact 和结构化 diff，另一实现可用同包复算关键谓词。

## 关联

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C08-N02-API事件契约版本与兼容]] · [[K04-C02-N02-类型化数据包与上下文传播]] · [[K02-C04-N04-结果验证与状态提交]] · [[P0-01-项目总览]] · [[P1-04-项目总览]] · [[QB-K16-交互体验与可信呈现#Q-K16-006：引用怎样证明“这句话由这段证据支持”？|Q-K16-006]]
