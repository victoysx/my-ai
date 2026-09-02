---
id: P2-DR-OVERVIEW
title: 深度研究Agent项目总览
type: project
maturity: P2
project_code: P2-DR
domains: [K05-Prompt与上下文工程, K06-知识与RAG工程, K09-规划推理与搜索算法, K13-数据评测与实验, K14-安全权限与治理]
status: reviewed
aliases: [深度研究Agent, P2-DR 总览]
tags: [project/p2, agent/deep-research, research/evidence]
created: 2026-08-26
updated: 2026-09-02
---

# 深度研究Agent项目总览

> 本项目描述一套可审查的研究闭环，不宣称替代专家判断，也不虚构节省时间、报告采用率或线上准确率。所有数值均是需通过实验校准的**建议目标**。

## 学习路线与固定研究夹具

`DR-DEMO-01` 的 ResearchBrief 是：“在 50k 篇企业文档条件下，对比混合检索 RAG 与长上下文方案，给出适用条件、风险和下一步实验；不做采购结论。”固定三类合成来源：可复核基准 A、方法论文/技术报告 B、供应商材料 C，包含一组结论冲突与一条重复证据。

学习顺序为 `Brief → 计划 diff/用户确认 → 并行检索 → 来源分级/去重 → claim-evidence 图 → 冲突保留 → 综合写作 → citation check → 交付/停止`。先跑正常链，再注入范围漂移、来源失效、重复证据、引用错配和高成本无新证据。

## 决策账本与证据等级

采用 Brief/计划显式确认，不让 Agent 静默扩题；采用 claim-evidence 图和冲突并列，不以多数来源投票；停止条件看边际新证据与预算，不追求“搜尽互联网”。证据分 E0 Brief/来源/版本、E1 计划/引用断言、E2 全研究 Trace/artifact、E3 经批准的真实检索运行与专家复核；当前不声明 E3 结果。

## 角色、触发与交付物

- 分析人员提出开放问题、受众、时间窗、截止时间与允许来源；研究负责人审阅计划；领域专家核验高风险结论；安全人员管理域名、数据和代码工具策略。
- 触发包含新研究请求、用户修改范围、来源失效、证据冲突、预算逼近或取消。
- 交付物是经确认的研究计划、来源清单、去重证据库、冲突与未知项、带逐句引用的综合报告、完整轨迹和停止理由。证据不足必须交付局限或未决问题。

## 状态机与关键数据结构

`INTAKE → CLARIFYING → PLAN_REVIEW → SEARCHING ⇄ GAP_ANALYSIS → VERIFYING → SYNTHESIZING → CITATION_CHECK → DELIVERED`；预算、无新增证据、取消或高风险冲突分别进入 `STOPPED_BUDGET/STOPPED_SATURATION/CANCELLED/HANDOFF`。并行分支只执行检索与提取，单一控制器拥有计划、预算和最终提交权，因此仍是 P2 单 Agent。

```ts
type ResearchRun = {
  run_id:string; question:string; scope:{audience:string; as_of:string; domains:string[]};
  plan:{version:number; tasks:{id:string; query:string; depends_on:string[]; done_when:string}[]};
  evidence:Evidence[]; conflicts:{claim:string; evidence_ids:string[]; status:string}[];
  budget:{deadline:string; max_searches:number; max_sources:number; max_tokens:number; max_cost:number};
  stop_reason:string; versions:{model:string; prompt:string; tools:string; policy:string};
}
type Evidence = {id:string; canonical_url:string; retrieved_at:string; published_at?:string;
  source_type:string; content_hash:string; locator:string; claim_ids:string[];
  quality:{authority:number; directness:number; recency:number; independence:number}};
```

## 最小接口与控制流

```http
POST /v1/research/runs
{ "question":"比较两条技术路线", "scope":{"as_of":"2026-08-26"},
  "source_policy":{"allow":["standards","papers","official-docs"]},
  "budget":{"max_searches":24,"max_sources":40,"max_minutes":20} }
202 { "run_id":"dr1", "state":"CLARIFYING" }
```

```pseudo
clarify_until(scope.complete or max_questions=3)
plan = propose_and_confirm(scope)
parallel_for task in ready(plan): collect(task, policy, budget)
while gaps.material and budget.available and marginal_gain > stop_threshold:
  plan = revise_only_affected_tasks(plan, gaps)
verify_conflicts_and_source_independence()
report = synthesize_claims_with_evidence()
commit(report) only if citation_checker.passes()
```

## 失败、恢复与责任边界

搜索限流时按退避与来源优先级恢复；网页变化用抓取时间、内容哈希和快照引用定界；重复转载通过 canonical URL、内容指纹和引文链合并；关键来源互相冲突时呈现分歧并交专家，不用多数票掩盖；上下文溢出时保存证据表和摘要谱系，而非丢掉引用关系。取消终止新搜索，已完成证据可导出。

## 建议目标门槛（不是已实现结果）

- 关键结论可访问引用覆盖率 ≥99%，引用—结论支持准确率 ≥98%，不可访问来源占比 ≤1%；高风险结论至少有一条一手/官方证据，必要时要求两条独立来源。
- 来源重复率 ≤5%，已识别冲突的显式呈现率 100%，应澄清问题的澄清召回率 ≥95%。
- 研究任务最多 3 个澄清问题、24 次搜索、40 个入选来源、20 分钟；连续两轮无新增关键 claim 或边际新增证据 <5% 时停止。
- 成本按“通过引用检查的报告”归因；候选预算由场景设定，超限必须停止或请求用户扩容，不静默降质。

## 安全、成本与取舍

并行检索缩短墙钟时间，却放大搜索费用、重复与速率限制；按任务分支设置独立配额并在汇合时去重。更多来源不等于更可靠，优先原始资料、标准、官方文档与同行评审论文。网页、PDF 和工具返回都是不可信输入，不能修改系统规则或触发写操作。报告可复现性需要保存来源谱系，但正文与用户上传资料须最小化留存。

## 章节导航

1. [[P2-DR-业务流程与需求指标|业务流程与需求指标]]
2. [[P2-DR-数据与知识工程|数据与知识工程]]
3. [[P2-DR-架构状态与控制流|架构状态与控制流]]
4. [[P2-DR-Prompt规划与工具|Prompt规划与工具]]
5. [[P2-DR-核心实现|核心实现]]
6. [[P2-DR-安全权限与合规|安全权限与合规]]
7. [[P2-DR-评测实验与发布门禁|评测实验与发布门禁]]
8. [[P2-DR-性能成本与容量|性能成本与容量]]
9. [[P2-DR-部署运维与可观测|部署运维与可观测]]
10. [[P2-DR-故障复盘与面试表达|故障复盘与面试表达]]

## 验收与证据

用冻结研究任务集重放澄清、计划、并行检索、去重、质量评分、冲突核验、综合写作、引用检查和停止条件；人工逐 claim 核对引用定位与支持关系，并保存计划版本、查询/来源谱系、内容哈希、预算账本、终止原因和评分明细。只有关键门槛有当前证据且失败路径可复现时才可灰度。

## 外部依据

- OpenAI 官方说明 Deep Research 以计划、检索、分析、综合和可核查引用完成多步研究：[Deep research in ChatGPT](https://help.openai.com/en/articles/10500283-deep-research)。
- 官方系统卡明确讨论浏览型研究的 Prompt Injection、隐私、幻觉与评测风险：[Deep Research System Card](https://deploymentsafety.openai.com/deep-research)。
- ReAct 原始论文给出推理与外部行动交替、根据观察更新计划的基础范式：[Yao et al., ReAct](https://arxiv.org/abs/2210.03629)。
- W3C PROV-O 为实体、活动、主体及其来源关系提供可交换的溯源模型：[W3C PROV-O Recommendation](https://www.w3.org/TR/prov-o/)。
- 风险与发布门禁参考：[NIST AI RMF Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)。

## 关联知识、项目与题卡

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K02-C06-N02-PlanAndExecute与重规划]] · [[K04-C03-N03-并行分支汇合取消与竞态]] · [[K03-C06-N03-阈值验收者与发布判定]] · [[P0-01-项目总览]] · [[P1-04-项目总览]] · [[QB-K09-规划推理与搜索算法#Q-K09-001：怎样把开放目标分解成可验证任务图？|Q-K09-001]]
