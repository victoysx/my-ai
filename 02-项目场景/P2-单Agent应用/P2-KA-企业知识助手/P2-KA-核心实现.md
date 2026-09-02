---
id: P2-KA-IMPLEMENTATION
title: 企业知识助手核心实现
type: project
maturity: P2
project_code: P2-KA
domains: [K04-Agent系统架构, K06-知识与RAG工程, K07-工具调用与协议]
status: reviewed
aliases: [知识助手实现, P2-KA 核心链路]
tags: [project/p2, implementation, rag]
created: 2026-08-26
updated: 2026-09-02
---

# 企业知识助手核心实现

## 角色、触发与交付物

应用服务在已认证请求到达时创建 run；检索/重排服务返回授权候选；生成服务只产结构化声明；验证服务提交最终答案。交付物包含 `AnswerEnvelope`、引用、拒答码和 trace，而不是单一文本。

## 状态机、数据结构与伪代码

`CREATED → FILTERED → RETRIEVED → RERANKED → DRAFTED → VERIFIED → COMMITTED`。任何阶段失败都以结构化错误退出，只有 `RETRYABLE_DEPENDENCY` 可从检查点重试。

```ts
type Claim = {claim_id:string; text:string; evidence_ids:string[]; critical:boolean};
type AnswerEnvelope = {run_id:string; status:"answered"|"refused"|"handoff";
  claims:Claim[]; citations:Record<string,{uri:string;version:string;locator:string;quote_hash:string}>;
  warnings:string[]; stop_reason:string};
```

```pseudo
answer(req):
  authz = policy.snapshot(req.subject)
  hits = retrieve(req.question, prefilter=authz, valid_at=now)
  if insufficient(hits): return refuse(NO_EVIDENCE)
  draft = generate(schema=AnswerEnvelope, context=hits)
  checked = verify_each_claim(draft, hits)
  return commit(checked) if checked.critical_coverage == 1 else refuse(UNSUPPORTED)
```

## 故障、恢复与建议目标

向量库不可用时可降级授权关键词检索；重排不可用时保留融合排序并降低置信；JSON 解析失败只重试一次；最终提交超时按 `run_id` 幂等读取。建议目标：关键 claim 无引用提交数 0、引用定位可访问率 ≥99%、同一幂等键多次请求结果一致率 100%、依赖降级后明确标记率 100%、P95 总延迟 ≤4 秒。

## 从零复跑协议

1. 冻结 `manifest.yaml`：主体、时钟、三份文档哈希、ACL etag、Prompt/模型/策略/工具 Schema 版本。
2. 重建 `ks-ka-demo-01`，先跑 search/read 探针，确认只有 v3 可见。
3. 提交固定问题，保存 `AnswerEnvelope` 与逐 claim 验证结果；确认前断言工具调用数为 0。
4. 发送绑定草稿哈希的确认事件，保存唯一 `FeedbackReceipt`；重复同一事件并断言 receipt 不变。
5. 执行失败注入并清理夹具命名空间；比较本次与基线的结构化 diff，而不是比较自然语言逐字相等。

推荐目录仅是证据契约示例：`inputs/manifest.yaml`、`expected/assertions.yaml`、`runs/<run_id>/events.jsonl`、`runs/<run_id>/answer.json`、`runs/<run_id>/receipts.jsonl`。实现可以换语言或框架，但这些信息不能丢。

## 安全与成本权衡

逐 claim 验证会增加一次模型或规则成本；金额、期限、资格等关键 claim 必须验证，低风险解释可抽样。原文链接使用短期签名且再次授权，禁止把内部 URI 当永久公开链接。结果缓存仅缓存证据 ID 与版本，读取时重做授权。

## 验收与证据

以契约测试覆盖请求、幂等、拒答和错误码，以黄金样本逐 claim 对齐证据 ID、版本、定位与哈希；故障注入向量库、重排、模型和提交超时，验证降级标记及重试不重复提交。保存响应包、引用回源结果、依赖故障轨迹和稳定版差异。

## 关联

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C08-N02-API事件契约版本与兼容]] · [[K02-C04-N04-结果验证与状态提交]] · [[K04-C10-N02-幂等键去重窗口与并发]] · [[P0-项目地图]] · [[P1-05-项目总览]] · [[QB-K06-知识与RAG工程#Q-K06-012：召回高但答案差时怎样做端到端误差归因？|Q-K06-012]]
