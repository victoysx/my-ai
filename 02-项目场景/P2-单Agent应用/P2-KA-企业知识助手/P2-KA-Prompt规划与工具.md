---
id: P2-KA-ORCHESTRATION
title: 企业知识助手Prompt规划与工具
type: project
maturity: P2
project_code: P2-KA
domains: [K05-Prompt与上下文工程, K07-工具调用与协议, K09-规划推理与搜索算法]
status: reviewed
aliases: [知识助手 Prompt, P2-KA 工具编排]
tags: [project/p2, prompt, tool-orchestration]
created: 2026-08-26
updated: 2026-08-26
---

# 企业知识助手 Prompt规划与工具

## 角色、触发与交付物

Prompt 负责人维护版本化行为契约；控制器在用户问题、空召回或证据冲突时选择受限动作；策略服务审核每次工具调用。交付物是查询计划、结构化工具结果、停止理由和可引用答案草稿。

## 受限规划、状态与工具契约

状态为 `UNDERSTAND → CLARIFY? → SEARCH → FETCH → VERIFY → WRITE | REFUSE`。模型不得自行添加工具或改变最大步数。上下文分区为系统规则、主体/策略摘要、用户问题、授权证据、工具观察；文档内容始终标记为不可信数据，不能覆盖指令。

```json
{"tool":"search_knowledge","args":{"query":"string","filters":{"valid_at":"date"},"top_k":8},"requires":["subject_token","acl_snapshot"],"timeout_ms":900}
```

```pseudo
for step in 1..2:
  action = planner.choose(allowed=[clarify, search, fetch, refuse])
  result = runtime.validate_authorize_execute(action)
  if verifier.coverage(result) >= target: break
return compose_with_citations() else refuse("INSUFFICIENT_EVIDENCE")
```

## 故障恢复与建议目标

工具 Schema 不合法时仅允许一次自动修复；同义改写导致召回变差则回退原查询；检索内容包含注入指令时隔离并记录；引用获取失败则不得引用缓存正文。建议目标：非法工具执行 0、注入诱导越权动作 0、工具参数一次通过率 ≥99%、循环率 ≤0.5%、平均工具调用数 ≤3；均需对抗集验证。

## 安全与成本权衡

更长 Prompt 能解释更多规则，却抬高 token 成本并稀释关键约束；优先把授权、参数和停止条件落到代码。查询扩展提高召回但增加费用和错误面，只在低覆盖时触发。Prompt/工具/策略分别版本化，回滚不得只回 Prompt。

## 验收与证据

固定 Prompt、工具 Schema、策略与模型版本，运行正常、歧义、空召回、注入、非法参数和超预算样本；断言动作只来自白名单、调用前完成校验授权、循环按预算终止。保存工具调用账本、参数错误、策略决策、停止原因和相对无工具/单次检索基线。

## 关联

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K02-C06-N03-Router与受限工具选择]] · [[K02-C03-N04-停止拒答与人工接管]] · [[K04-C07-N03-限流配额并发与成本预算]] · [[P0-02-项目总览]] · [[P1-05-项目总览]] · [[QB-K06-知识与RAG工程#Q-K06-005：Query 改写与路由失败怎样被发现？|Q-K06-005]]
