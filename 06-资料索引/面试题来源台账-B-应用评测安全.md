---
id: RES-INTERVIEW-LEDGER-B
title: 面试题来源台账 B 应用评测安全
type: resource
status: reviewed
aliases:
  - 应用评测安全面试来源台账
tags:
  - interview/evidence
  - resource/ledger
created: 2026-08-26
updated: 2026-08-26
---

# 面试题来源台账 B 应用评测安全

本页只登记 K06、K07、K08、K13、K14 题卡使用的最小公开元数据。E1/E2 用于判断主题是否实际出现或具有常见性信号；E4 只核验技术事实。观察窗口为 2026-08-26，同一转载链只计一个 source_cluster。

## SRC-INTERVIEW-0040：B 端 Coding Agent 一手面试记录

### 来源元数据
source_id: SRC-INTERVIEW-0040
source_type: firsthand-interview
title: Agent凉经
url: https://www.nowcoder.com/feed/main/detail/d4ab48806d4b4932a9ea9fec95392da8
language: zh-CN
roles: [应用开发, 架构, 评测, 安全]
company_or_industry: B端软件/Coding Agent
published_at: 2026-07-06
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E1
source_cluster: nowcoder-b2b-coding-agent-202607

### 支持范围

公开记录直接覆盖工具定义到调用、失败恢复、过时记忆污染、RAG/Memory/Context 边界、benchmark 与指标、错误 patch 回滚，以及团队化后的权限、安全、审计和敏感信息泄露。

### 版权与可靠性边界

只登记主题级摘要，不复制题面和回答；个人面经不能代表公司统一题库，也不能单独证明高频。

## SRC-INTERVIEW-0041：字节大模型应用开发一手面试记录

### 来源元数据
source_id: SRC-INTERVIEW-0041
source_type: firsthand-interview
title: 字节大模型应用开发一面，面傻了
url: https://www.nowcoder.com/discuss/916420927619928064
language: zh-CN
roles: [应用开发, 算法, 架构]
company_or_industry: 字节跳动/大模型应用
published_at: 2026-08-10
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E1
source_cluster: nowcoder-byte-llm-app-202608

### 支持范围

公开摘要显示面试沿 Agent、RAG、系统稳定性和项目实现连续深挖，可作为应用层检索、状态和可靠性问题实际出现的独立信号。

### 版权与可靠性边界

候选人复盘可能省略上下文；只用于证明考察主题，不把候选人回答当技术事实。

## SRC-INTERVIEW-0042：Go Agent 小厂一面复盘

### 来源元数据
source_id: SRC-INTERVIEW-0042
source_type: firsthand-interview
title: 小厂agent复盘
url: https://www.nowcoder.com/feed/main/detail/a23c13d17e12492ebbe4c812215802ab
language: zh-CN
roles: [应用开发, 架构]
company_or_industry: 软件公司/Go Agent
published_at: 2026-04-20
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E1
source_cluster: nowcoder-go-agent-startup-202604

### 支持范围

记录直接出现 GraphRAG、多跳与向量检索比较、共享状态、一致性、函数调用、容错、证据溯源和测试验证等追问。

### 版权与可靠性边界

只抽象能力主题；个人补充答案不参与事实核验，单个小厂样本不外推行业频率。

## SRC-INTERVIEW-0043：Agent 工程全链路追问题库

### 来源元数据
source_id: SRC-INTERVIEW-0043
source_type: public-question-bank
title: Agent 工程面试全链路追问清单
url: https://www.gankinterview.cn/en/blog/ai-agent-engineering-interview-tool-callingmemoryragplanning--executionfailure-r
language: zh-CN
roles: [应用开发, 架构, 平台]
company_or_industry: 面试服务/AI工程
published_at: 2025-12-29
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E2
source_cluster: gank-agent-engineering-202512

### 支持范围

独立公开题库覆盖混合检索、重排、工具 Schema 与失败恢复、长短期记忆、状态管理、自动评测、成本时延和安全边界，支持中高级工程主题的常见性。

### 版权与可靠性边界

属于面试准备材料而非招聘统计；本库不复制其问题或答案，也不采信其中未经官方来源核验的技术断言。

## SRC-INTERVIEW-0044：中文 Agent 288 题公开题库

### 来源元数据
source_id: SRC-INTERVIEW-0044
source_type: public-question-bank
title: AI Agent 面试 288 题合集
url: https://www.javabetter.cn/ai/video/
language: zh-CN
roles: [应用开发, 算法, 架构, 平台]
company_or_industry: 中文开发者社区
published_at: rolling
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E2
source_cluster: javabetter-agent-bank-202608

### 支持范围

公开题库按上下文与记忆、RAG、MCP、Agent、Harness 等主题组织，并将工具选择、项目实现和故障边界列为进阶内容，为多个目标域提供独立覆盖信号。

### 版权与可靠性边界

维护者声称的高频和公司标签未被逐条独立审计；频率只按一个 E2 来源簇计算。

## SRC-INTERVIEW-0045：2025—2026 Agent 开发公开题库

### 来源元数据
source_id: SRC-INTERVIEW-0045
source_type: public-question-bank
title: 2025-2026 AI Agent 开发岗面试题目与双视角答案详解
url: https://blog.51cto.com/u_16213657/14637080
language: zh-CN
roles: [应用开发, 架构, 算法]
company_or_industry: 51CTO/AI工程社区
published_at: 2026
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E2
source_cluster: 51cto-agent-interview-2026

### 支持范围

公开摘要明确覆盖 RAG、Tool Calling、Memory、MCP 和系统设计，可作为与前三个来源相互独立的题库主题覆盖信号。

### 版权与可靠性边界

页面正文抓取稳定性有限，故不用于精确题面或统计；只保留公开标题、URL 和主题摘要。

## SRC-INTERVIEW-0046：RAG 原始论文

### 来源元数据
source_id: SRC-INTERVIEW-0046
source_type: paper-or-standard
title: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks
url: https://arxiv.org/abs/2005.11401
language: en
roles: [算法, 应用开发, 架构]
company_or_industry: 学术研究/RAG
published_at: 2020-05-22
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: rag-paper-2005-11401

### 支持范围

核验检索器与生成器结合、外部非参数记忆和知识密集任务评测的原始定义；不证明任何 RAG 题高频。

### 版权与可靠性边界

论文结论受当时模型、数据和实验设置限制，生产题必须另行考察权限、版本、时延和运维。

## SRC-INTERVIEW-0047：BEIR 检索基准论文

### 来源元数据
source_id: SRC-INTERVIEW-0047
source_type: paper-or-standard
title: BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models
url: https://arxiv.org/abs/2104.08663
language: en
roles: [算法, 评测, 应用开发]
company_or_industry: 学术研究/信息检索
published_at: 2021-04-18
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: beir-paper-2104-08663

### 支持范围

核验跨异构数据集的零样本检索评测和单一数据集结论外推风险，支撑检索切片与基线设计。

### 版权与可靠性边界

BEIR 是检索基准，不直接衡量生成忠实性、引用正确性或业务收益。

## SRC-INTERVIEW-0048：RAGAS 原始论文

### 来源元数据
source_id: SRC-INTERVIEW-0048
source_type: paper-or-standard
title: RAGAS: Automated Evaluation of Retrieval Augmented Generation
url: https://arxiv.org/abs/2309.15217
language: en
roles: [评测, 算法, 应用开发]
company_or_industry: 学术研究/RAG评测
published_at: 2023-09-26
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: ragas-paper-2309-15217

### 支持范围

核验无参考答案场景下对检索上下文、回答忠实性与相关性的分解评测思路。

### 版权与可靠性边界

自动指标仍需在目标领域与人工判断校准，不能把框架分数直接当业务正确率。

## SRC-INTERVIEW-0049：MCP 2025-11-25 规范

### 来源元数据
source_id: SRC-INTERVIEW-0049
source_type: paper-or-standard
title: Model Context Protocol Specification 2025-11-25
url: https://modelcontextprotocol.io/specification/2025-11-25
language: en
roles: [应用开发, 架构, 平台, 安全]
company_or_industry: MCP开放协议生态
published_at: 2025-11-25
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: mcp-spec-20251125

### 支持范围

核验 MCP 的客户端、服务端、消息、生命周期、能力声明、工具与资源语义，以及明确的用户同意和工具安全边界。

### 版权与可靠性边界

使用固定协议版本；实验性能力必须在题卡中标 D 或明确版本，不能按未来稳定能力回答。

## SRC-INTERVIEW-0050：MCP 授权规范

### 来源元数据
source_id: SRC-INTERVIEW-0050
source_type: paper-or-standard
title: MCP Authorization Specification 2025-11-25
url: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization
language: en
roles: [平台, 架构, 安全]
company_or_industry: MCP开放协议生态
published_at: 2025-11-25
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: mcp-auth-spec-20251125

### 支持范围

核验 HTTP 传输上的资源服务器角色、受保护资源元数据、资源指示符、受众校验、PKCE、scope 最小化和禁止 token passthrough。

### 版权与可靠性边界

授权章节不替代业务级许可决策，也不适用于照搬到 stdio 传输；实现须绑定具体协议版本。

## SRC-INTERVIEW-0051：OpenAI Function Calling 官方指南

### 来源元数据
source_id: SRC-INTERVIEW-0051
source_type: official-documentation
title: Function calling
url: https://developers.openai.com/api/docs/guides/function-calling
language: en
roles: [应用开发, 架构]
company_or_industry: OpenAI/工具调用
published_at: rolling
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: openai-function-calling-202608

### 支持范围

核验工具声明、调用参数、并行调用、严格结构化输出和应用侧执行工具的接口事实。

### 版权与可靠性边界

供应商 API 行为会变化；Schema 合法不等于业务参数获授权，执行前仍需独立校验。

## SRC-INTERVIEW-0052：JSON Schema 2020-12 标准

### 来源元数据
source_id: SRC-INTERVIEW-0052
source_type: paper-or-standard
title: JSON Schema Draft 2020-12
url: https://json-schema.org/draft/2020-12
language: en
roles: [应用开发, 架构, 平台]
company_or_industry: JSON Schema标准
published_at: 2022-06-16
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: json-schema-2020-12

### 支持范围

核验结构化数据 Schema、验证词汇表、数组和动态引用等标准语义，支撑工具契约与参数验证。

### 版权与可靠性边界

具体模型或协议可能只支持标准子集，题卡要求候选人声明方言和实现限制。

## SRC-INTERVIEW-0053：MemGPT 原始论文

### 来源元数据
source_id: SRC-INTERVIEW-0053
source_type: paper-or-standard
title: MemGPT: Towards LLMs as Operating Systems
url: https://arxiv.org/abs/2310.08560
language: en
roles: [算法, 应用开发, 架构]
company_or_industry: 学术研究/Agent记忆
published_at: 2023-10-12
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: memgpt-paper-2310-08560

### 支持范围

核验分层记忆与虚拟上下文管理的研究设计，以及有限上下文下跨会话记忆的实验边界。

### 版权与可靠性边界

论文架构不是生产标准；用户同意、冲突、删除和多租户隔离仍需独立设计。

## SRC-INTERVIEW-0054：LongMemEval 记忆基准

### 来源元数据
source_id: SRC-INTERVIEW-0054
source_type: paper-or-standard
title: LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory
url: https://arxiv.org/abs/2410.10813
language: en
roles: [评测, 算法, 应用开发]
company_or_industry: 学术研究/长期记忆评测
published_at: 2024-10-14
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: longmemeval-paper-2410-10813

### 支持范围

核验信息抽取、多会话推理、时间推理、知识更新和拒答等长期记忆能力维度。

### 版权与可靠性边界

基准分数不能替代真实用户隐私、写入污染和业务任务收益评测。

## SRC-INTERVIEW-0055：LoCoMo 长期对话记忆基准

### 来源元数据
source_id: SRC-INTERVIEW-0055
source_type: paper-or-standard
title: Evaluating Very Long-Term Conversational Memory of LLM Agents
url: https://arxiv.org/abs/2402.17753
language: en
roles: [评测, 算法, 应用开发]
company_or_industry: 学术研究/对话记忆
published_at: 2024-02-27
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: locomo-paper-2402-17753

### 支持范围

核验跨多会话的问答、事件摘要、时间与因果一致性评测设计及长上下文/RAG 的局限。

### 版权与可靠性边界

合成长对话经人工编辑但仍不等于真实产品分布，应与生产日志切片和隐私测试结合。

## SRC-INTERVIEW-0056：OpenAI 评测最佳实践

### 来源元数据
source_id: SRC-INTERVIEW-0056
source_type: official-documentation
title: Evaluation best practices
url: https://developers.openai.com/api/docs/guides/evaluation-best-practices
language: en
roles: [评测, 应用开发, 算法, 产品技术]
company_or_industry: OpenAI/模型与应用评测
published_at: rolling
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: openai-eval-best-practices-202608

### 支持范围

核验任务目标驱动、持续评测、自动评分与人工判断组合、比较式评分和评测数据演进等实践。

### 版权与可靠性边界

产品文档会演进，具体 grader 仍需目标领域校准；不把供应商建议当唯一评测方法。

## SRC-INTERVIEW-0057：AgentBench 原始论文

### 来源元数据
source_id: SRC-INTERVIEW-0057
source_type: benchmark-or-course
title: AgentBench: Evaluating LLMs as Agents
url: https://arxiv.org/abs/2308.03688
language: en
roles: [评测, 算法, 应用开发]
company_or_industry: 学术研究/Agent评测
published_at: 2023-08-07
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: agentbench-paper-2308-03688

### 支持范围

核验在多个交互环境中评估 Agent 推理、决策和指令遵循，以及分析轨迹失败类型的原始基准设计。

### 版权与可靠性边界

八类环境不能代表所有生产系统，排行不等于目标业务上的安全或收益。

## SRC-INTERVIEW-0058：NIST 生成式 AI 风险管理档案

### 来源元数据
source_id: SRC-INTERVIEW-0058
source_type: paper-or-standard
title: Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile
url: https://doi.org/10.6028/NIST.AI.600-1
language: en
roles: [安全, 架构, 平台, 产品技术, 评测]
company_or_industry: NIST/跨行业风险治理
published_at: 2024-07-26
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: nist-ai-600-1

### 支持范围

核验生成式 AI 风险在治理、映射、测量和管理全生命周期中的组织化处理方式。

### 版权与可靠性边界

属于自愿使用的跨行业框架，不替代具体司法辖区的法律意见、行业控制或风险接受决定。

## SRC-INTERVIEW-0059：OWASP GenAI LLM Top 10 2026

### 来源元数据
source_id: SRC-INTERVIEW-0059
source_type: paper-or-standard
title: OWASP GenAI LLM Top 10 2026
url: https://owasp.org/www-project-top-10-for-large-language-model-applications/
language: en
roles: [安全, 应用开发, 架构, 平台]
company_or_industry: OWASP/生成式AI安全
published_at: 2026-08-04
observed_at: 2026-08-26
verified_at: 2026-08-26
evidence_level: E4
source_cluster: owasp-genai-top10-2026

### 支持范围

核验 Prompt Injection、过度代理、敏感信息、供应链、向量与嵌入等生成式 AI 应用风险及分层缓解方向。

### 版权与可靠性边界

风险清单不是合规认证或完整威胁模型；每个项目仍需按资产、主体、数据流和动作面验证控制有效性。

## 使用规则

- B 级题必须至少引用两个独立 E1/E2 source_cluster；E4 数量不抬高频率。
- C 级题说明其一个实际出现簇或岗位相关推导；D 级用于协议实验能力或安全前沿。
- 题面均按本 Wiki 的场景和责任约束独立编写，不复制第三方题库正文。

## 相关页面

[[题库说明与分类标准]] · [[K06-领域地图]] · [[K07-领域地图]] · [[K08-领域地图]] · [[K13-领域地图]] · [[K14-领域地图]]
