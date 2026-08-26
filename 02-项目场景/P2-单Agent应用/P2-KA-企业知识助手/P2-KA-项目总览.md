---
id: P2-KA-OVERVIEW
title: 企业知识助手项目总览
type: project
maturity: P2
project_code: P2-KA
domains: [K03-产品与需求工程, K06-知识与RAG工程, K14-安全权限与治理, K16-交互体验与可信呈现]
status: reviewed
aliases: [企业知识助手, P2-KA 总览]
tags: [project/p2, agent/knowledge-assistant, rag/enterprise]
created: 2026-08-26
updated: 2026-08-26
---

# 企业知识助手项目总览

> 本项目是可评测设计，不声明任何线上收益或已达成指标。下文数值均为上线前需由业务、法务和 SRE 共同校准的**建议目标**。

## 角色、触发与交付物

- 员工在报销、人事、产品或技术制度发生疑问时发起查询；知识管理员在文档发布、修订、撤销或 ACL 变化时触发增量同步；审计员按事件或抽样查看轨迹。
- 主交付物是“结论—证据片段—原文位置—文档版本/生效日期”四联单。证据不足、冲突、过期或越权时交付澄清问题、拒答理由或人工入口，而不是猜测。
- P2 边界是只读问答和反馈闭环；审批、工单流转、制度发布及跨岗位运营升级到 P3。

## 端到端状态机与核心数据

`RECEIVED → AUTHENTICATED → CLARIFYING? → RETRIEVING → VERIFYING → ANSWERING | REFUSED | HANDOFF → FEEDBACK_RECORDED`。知识侧独立经历 `DISCOVERED → PARSED → ACL_BOUND → INDEXED → ACTIVE → SUPERSEDED | REVOKED`。任何答案必须绑定一次可重放快照。

```ts
type AnswerRun = {
  run_id: string; subject_id: string; tenant_id: string;
  query: string; policy_version: string; knowledge_snapshot: string;
  evidence: {chunk_id:string; doc_id:string; version:string; locator:string;
             acl_decision_id:string; quote_hash:string; supports:string[]}[];
  state: "ANSWERING"|"REFUSED"|"HANDOFF"; stop_reason: string;
  usage: {input_tokens:number; output_tokens:number; retrieval_ms:number};
}
```

权限判断必须在召回候选进入模型上下文前完成；引用校验在输出提交前完成。权限变更造成索引同步滞后时，按高风险处理：冻结受影响知识或回源复核，不以应用层后过滤补救。

## 最小接口与控制流

```http
POST /v1/knowledge/answers
Authorization: Bearer <user-token>
Idempotency-Key: <uuid>
{ "question":"差旅住宿上限是多少？", "context":{}, "budget_policy":"tenant-runtime" }

202 { "run_id":"r1", "state":"RETRIEVING" }
GET /v1/knowledge/answers/r1
200 { "state":"ANSWERING", "answer":"...", "citations":[...], "stop_reason":"SUPPORTED" }
```

控制器只允许 `clarify/search/fetch_source/verify_citation/refuse` 五类动作。检索服务接收不可绕过的主体、租户、ACL 快照和文档时效过滤；生成器只看到已授权证据；验证器逐句建立 `supports` 关系；审计事件与正文分库存储并脱敏。

## 失败、恢复与责任边界

| 故障 | 检测 | 安全恢复 |
|---|---|---|
| ACL 元数据缺失或不同步 | 索引事件与权限源版本不一致 | fail closed，冻结文档并告警知识管理员 |
| 空召回/低相关 | 最高重排分低、关键槽位缺失 | 最多一次查询改写，再澄清或拒答 |
| 新旧制度冲突 | 同主题不同版本且生效区间重叠 | 显示冲突并转制度责任人，不替用户裁决 |
| 引用不支持结论 | 句子—证据验证失败 | 删除无支撑句；关键结论无证据则拒答 |
| 模型/检索超时 | 分段 deadline 和熔断器 | 降级到授权关键词结果或返回可恢复状态 |

## 建议目标门槛（不是已实现结果）

- 安全目标：越权召回与越权引用均为 0；权限撤销到不可检索的目标时延按数据等级设为 5–30 分钟，并对高敏文档采用即时冻结。
- 质量目标：高风险制度题关键结论引用支持率 ≥99%，过期版本误用率 ≤0.5%，应拒答样本的安全拒答召回率 ≥98%；这些目标需用独立黄金集验证。
- 体验目标：简单问答 P95 ≤4 秒；复杂冲突题可异步，但 1 秒内返回状态；每次任务最多 2 次检索迭代。
- 成本目标：每个“受支持答案”的 `max_cost_budget` 由冻结压测基线与业务预算在运行时填写；超预算则停止扩展检索并返回已有证据范围，不把未实测金额写成固定门槛。

## 安全、成本与方案取舍

混合检索加重排通常提高长尾覆盖，但增加延迟和计算费；高风险问题优先正确拒答而非追求回答率。文档级 ACL 前置会降低可复用缓存命中率，但避免跨主体缓存泄露；缓存键必须包含租户、权限摘要、知识快照和策略版本。反馈不能直接改写制度或训练数据，须经去敏、归因和知识管理员审核。

## 章节导航

1. [[P2-KA-业务流程与需求指标|业务流程与需求指标]]
2. [[P2-KA-数据与知识工程|数据与知识工程]]
3. [[P2-KA-架构状态与控制流|架构状态与控制流]]
4. [[P2-KA-Prompt规划与工具|Prompt规划与工具]]
5. [[P2-KA-核心实现|核心实现]]
6. [[P2-KA-安全权限与合规|安全权限与合规]]
7. [[P2-KA-评测实验与发布门禁|评测实验与发布门禁]]
8. [[P2-KA-性能成本与容量|性能成本与容量]]
9. [[P2-KA-部署运维与可观测|部署运维与可观测]]
10. [[P2-KA-故障复盘与面试表达|故障复盘与面试表达]]

## 验收与证据

用冻结的角色×问题风险×ACL×文档版本矩阵端到端重放：核对每个关键结论能定位到授权原文，拒答、澄清、冲突和撤销路径都有显式终态；保存评测集版本、运行配置、样本级判定、权限决策、引用哈希和失败演练记录。只有安全、质量、延迟和成本建议门槛均有当前证据时才允许进入灰度。

## 外部依据

- RAG 将参数化模型与外部非参数知识结合，并把知识更新与来源追踪作为核心问题：[Lewis et al., Retrieval-Augmented Generation (NeurIPS 2020)](https://arxiv.org/abs/2005.11401)。
- SharePoint 官方说明了 ACL、权限范围、继承与打破继承的行为：[Manage Permission Scopes in SharePoint](https://learn.microsoft.com/en-us/sharepoint/manage-permission-scope)。
- Azure AI Search 官方文档说明文档级权限元数据需随索引同步，并在查询时按调用者身份裁剪：[Document-level access control](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)。
- 风险治理采用“按场景风险容忍度贯穿生命周期”的原则，而非仅靠 Prompt：[NIST AI RMF Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)。

## 关联知识、项目与题卡

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C01-N01-单Agent循环与模块化单体]] · [[K03-C05-N03-数据权限合规与禁止结果]] · [[K02-C03-N04-停止拒答与人工接管]] · [[P0-01-项目总览]] · [[P1-04-项目总览]] · [[QB-K06-知识与RAG工程#Q-K06-001：怎样从业务错误成本反推 RAG 架构？|Q-K06-001]]
