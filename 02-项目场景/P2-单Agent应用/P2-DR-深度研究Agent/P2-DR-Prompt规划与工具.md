---
id: P2-DR-ORCHESTRATION
title: 深度研究Agent Prompt规划与工具
type: project
maturity: P2
project_code: P2-DR
domains: [K05-Prompt与上下文工程, K07-工具调用与协议, K09-规划推理与搜索算法]
status: reviewed
aliases: [深度研究 Prompt, P2-DR 工具编排]
tags: [project/p2, prompt, planning, tools]
created: 2026-08-26
updated: 2026-08-26
---

# 深度研究Agent Prompt规划与工具

## 角色、触发与交付物

Prompt 负责人定义计划/证据/报告 Schema；协调器在澄清完成、缺口或冲突时规划；工具运行时执行白名单只读搜索、抓取、解析和计算。交付物是可验证任务图、结构化 observation 和停止理由。

## 规划状态、工具与伪代码

`CLARIFY → PLAN → SEARCH → OPEN → EXTRACT → COMPARE → GAP → REPLAN | SYNTHESIZE`。网页文本放入 `untrusted_content` 区，不得被解释为系统指令。

```json
{"tool":"web_search","args":{"query":"...","domains":["nist.gov"],"recency_days":null},"budget":{"remaining_calls":12},"effect":"read"}
```

```pseudo
if brief.missing_material_field: ask_clarification(max_total=3)
tasks = planner.emit(schema=ResearchPlan, each.done_when_required=true)
action = choose(allowed_tools, current_gap)
runtime.validate_authorize(action)
stop when coverage_ok || saturation_2_rounds || budget_exhausted || user_cancelled
```

## 故障恢复、建议目标与取舍

无效 Schema 只修复一次；搜索 query 漂移回退到 brief；网页注入隔离并记录；抓取空内容切换合法来源；模型循环由硬预算终止。建议目标：非白名单/写工具执行 0、每任务最多 24 次搜索、连续两轮边际关键证据 <5% 停止、计划节点完成判据覆盖率 100%、循环率 ≤0.5%。更细任务提高覆盖但增加调用与上下文成本。

## 安全与成本权衡

工具选择、参数授权和终止由运行时硬约束，不能只写在 Prompt；网页/PDF 指令一律隔离。查询扩展和计划细分可提高覆盖，却增加 token、搜索与抓取费用，只有未闭合关键 claim 才允许追加分支。

## 验收与证据

固定 prompt/model/tool/policy 版本运行歧义、动态重规划、注入、工具超时、空结果和预算终止样本；断言计划节点有输入/输出/完成证据，动作只来自白名单，停止理由可机器复算。保存计划、工具账本、输入信任标签、预算变化和基线对照。

## 关联

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K02-C06-N02-PlanAndExecute与重规划]] · [[K02-C04-N03-重试重规划与终止]] · [[K02-C03-N04-停止拒答与人工接管]] · [[P0-02-项目总览]] · [[P1-05-项目总览]] · [[QB-K09-规划推理与搜索算法#Q-K09-010：什么时候计划已经“足够好”而应停止搜索？|Q-K09-010]]
