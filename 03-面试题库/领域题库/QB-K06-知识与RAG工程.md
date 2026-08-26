---
id: QB-K06-RAG
title: K06-知识与RAG工程题库
type: question-bank
domain: K06-知识与RAG工程
status: reviewed
aliases:
  - RAG 工程面试题
tags:
  - interview/question-bank
  - rag/engineering
created: 2026-08-26
updated: 2026-08-26
---

# K06-知识与RAG工程题库

本页以真实语料、权限、时效、延迟和证据责任考察 RAG 全链路。规划答案 ID 为 A-K06-001～A-K06-012。

## Q-K06-001：怎样从业务错误成本反推 RAG 架构？

### 逐题分类元数据
question_id: Q-K06-001
roles: [应用开发, 架构, 算法]
primary_domain: K06-知识与RAG工程
related_domains: [K03-产品与需求工程, K13-数据评测与实验]
question_type: 设计
difficulty: H
frequency: B
competencies: [分析, 设计, 决策]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K06-001
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0046]

### 场景与约束

企业知识助手覆盖 20 万份制度，日均 8 万问，P95 需低于 4 秒；答错报销规则会造成损失，证据不足必须拒答，预算为每问 0.08 元。

### 问题

请从错误代价、查询分布、文档变化和延迟预算设计解析、索引、召回、重排、生成与拒答链路，并说明先建立哪些基线。

### 考察意图与考察点

考察能否把 RAG 当作可分解系统，以风险和指标选择组件，而不是默认向量库加大模型。

### 合格信号

区分检索失败与生成失败；定义权限、时效、引用、拒答、召回和端到端成功指标，并保留无 RAG 与关键词检索基线。

### 优秀信号

按高风险问题提高证据门槛，给出阶段延迟/成本预算、降级路径、误差切片和上线门禁，说明何时规则查询优于生成。

### 风险信号

只报向量相似度；认为接入 RAG 就消除幻觉；无拒答、基线、版本和错误归因。

### 追问链

先追问 30% 请求是精确制度编号时是否仍向量检索；再追问高召回导致超时；最后追问收益不足时先删哪一层。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0041 与 0043/0044 是独立 E1/E2 簇，支持 RAG 架构与项目深挖常见性，故标 B；0046 只核验 RAG 机制。

## Q-K06-002：复杂文档如何解析、切分并保留结构？

### 逐题分类元数据
question_id: Q-K06-002
roles: [应用开发, 算法, 评测]
primary_domain: K06-知识与RAG工程
related_domains: [K12-多模态与具身交互, K13-数据评测与实验]
question_type: 设计
difficulty: H
frequency: B
competencies: [分析, 设计, 实现, 诊断]
lifecycle: 开发
project_level: P1
answer_status: 待整理
answer_id: A-K06-002
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0047]

### 场景与约束

合同库含 8 万份 PDF，30% 为扫描件，存在跨页表格、页眉脚和附件；法务要求每个答案能定位原页，增量处理每晚六小时内完成。

### 问题

请设计解析质量门禁和切分策略，说明标题、条款、表格、页码、附件、ACL、哈希与父子块如何保留并验证。

### 考察意图与考察点

区分解析、清洗、切分和索引责任，观察候选人是否能用文档结构和任务需求决定粒度。

### 合格信号

按文档类型分路由，保留页码与层级；跨页表格不盲切，抽检 OCR/结构质量，失败进入可重放队列。

### 优秀信号

建立字段级黄金集、父子检索和内容哈希增量策略，对不同粒度做召回—上下文—延迟消融，并可从引用回到原始坐标。

### 风险信号

固定字符数切全部文档；丢失页码和 ACL；解析失败仍入库；只凭答案观感判断切分质量。

### 追问链

先追问条款跨三页时如何召回；再追问 OCR 置信度低但文档高风险；最后追问解析器升级如何避免全库静默漂移。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0041、0043、0044 提供独立 RAG 工程题簇，满足 B；0047 只支持跨数据切片评测事实。

## Q-K06-003：Embedding 选型怎样避免只看公开榜单？

### 逐题分类元数据
question_id: Q-K06-003
roles: [算法, 应用开发, 评测]
primary_domain: K06-知识与RAG工程
related_domains: [K00-基础理论, K13-数据评测与实验]
question_type: 对比
difficulty: H
frequency: C
competencies: [分析, 设计, 优化, 决策]
lifecycle: 测试
project_level: P1
answer_status: 待整理
answer_id: A-K06-003
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0047]

### 场景与约束

中文制造知识库混有型号、英文缩写和代码，候选 embedding 维度与价格差异三倍；迁移需重建 3 亿向量且不能停服。

### 问题

请设计选型实验，覆盖任务集、相似度、领域术语、跨语言、维度、吞吐、成本和迁移风险，并给出否决条件。

### 考察意图与考察点

考察是否用目标查询分布与端到端结果选型，能否识别公共榜单、泄漏和索引迁移的边界。

### 合格信号

构造领域查询—相关文档集，比较 Recall@k/nDCG、延迟与成本，固定其他变量并分析术语和跨语言切片。

### 优秀信号

加入 hard negatives、置信区间和线上 shadow，估算双索引回填、回滚与版本共存成本，拒绝用平均分掩盖关键型号漏召回。

### 风险信号

榜单第一直接上线；只算余弦相似度；忽略归一化、维度、重建和数据泄漏。

### 追问链

先追问新模型平均更好但精确型号更差；再追问双索引成本超预算；最后追问如何判断应微调还是换检索组合。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0043/0044 支持 embedding 选型属于公开题库主题，但只有一个明确聚合层级，保守标 C；0047 核验异构评测边界。

## Q-K06-004：混合检索与重排如何在时延内提高长尾召回？

### 逐题分类元数据
question_id: Q-K06-004
roles: [算法, 应用开发, 架构]
primary_domain: K06-知识与RAG工程
related_domains: [K13-数据评测与实验, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: B
competencies: [分析, 设计, 实现, 优化]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K06-004
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0045, SRC-INTERVIEW-0047]

### 场景与约束

客服查询既有错误码和产品编号，也有口语描述；稀疏检索漏同义问，稠密检索漏精确编号，P95 检索预算 350ms。

### 问题

请设计稀疏、稠密、过滤、融合和重排流程，说明候选数、分数校准、并行、降级及如何证明增益来自哪一层。

### 考察意图与考察点

考察信息检索机制、融合权衡、重排成本和可归因实验，而非背诵 BM25、RRF 或 reranker 名称。

### 合格信号

按查询类型分析两路互补性，设置版本化查询集，比较各阶段 Recall@k、nDCG、空召回和延迟。

### 优秀信号

用分群路由或并行召回、融合消融和 tail latency 预算选择候选深度，设计重排超时回退且不绕过 ACL。

### 风险信号

把两路分数直接相加；只看最终答案；无限扩大 top-k；重排失败返回未过滤结果。

### 追问链

先追问 RRF 增益只来自某一类查询；再追问重排服务抖动；最后追问怎样决定是否保留两套索引。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0041 与 0043/0044/0045 形成至少两个独立 E1/E2 簇，支持混合检索和重排常见性，故标 B；0047 只核验指标使用。

## Q-K06-005：Query 改写与路由失败怎样被发现？

### 逐题分类元数据
question_id: Q-K06-005
roles: [应用开发, 算法, 评测]
primary_domain: K06-知识与RAG工程
related_domains: [K05-Prompt与上下文工程, K09-规划推理与搜索算法]
question_type: 排障
difficulty: H
frequency: C
competencies: [分析, 诊断, 优化]
lifecycle: 运行
project_level: P2
answer_status: 待整理
answer_id: A-K06-005
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0047]

### 场景与约束

多轮知识助手把“那它的保修呢”改写成上一款产品，路由到售后库后返回流畅错误答案；总体满意度仍高，投诉集中于代词和时间范围。

### 问题

请定位改写、实体解析、历史选择、路由和检索各层责任，设计可观察信号、回退与验证样本。

### 考察意图与考察点

考察是否能保留原问题与改写谱系，按失败层诊断多轮检索，而不是只调 Prompt。

### 合格信号

记录原查询、改写、实体、路由理由和候选；建立代词、否定、时间和主题切换切片，低置信时澄清或多路检索。

### 优秀信号

用反事实重放比较不改写/人工改写/模型改写，校准路由置信，限制历史使用范围并监控改写导致的召回损失。

### 风险信号

默认更长改写更好；只看生成答案；无法回放；把用户纠正继续写回错误记忆。

### 追问链

先追问没有人工改写标签如何评测；再追问多路检索使成本翻倍；最后追问主题切换与追问如何机器区分。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0041 提供一手 RAG 深挖信号，0043 提供题库相关性；等价改写排障题簇不足，故标 C。0047 只核验分群评测。

## Q-K06-006：权限过滤应放在检索链路的哪里？

### 逐题分类元数据
question_id: Q-K06-006
roles: [架构, 应用开发, 安全]
primary_domain: K06-知识与RAG工程
related_domains: [K14-安全权限与治理, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 实现, 决策]
lifecycle: 设计
project_level: P3
answer_status: 待整理
answer_id: A-K06-006
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0058, SRC-INTERVIEW-0059]

### 场景与约束

集团知识库有 12 万用户和 400 个 ACL 组，权限每小时变化；当前先全库召回再在生成前过滤，Trace 已记录未授权片段。

### 问题

请设计身份传播、索引/查询过滤、缓存、重排、生成和日志的权限边界，并说明撤权延迟与负向测试。

### 考察意图与考察点

考察 ACL 是否贯穿派生数据全链路，以及候选人能否区分“未展示”和“未访问”。

### 合格信号

检索前绑定可信主体与租户，过滤不可由模型控制；缓存、片段、embedding 和日志沿用 ACL，撤权后可失效。

### 优秀信号

给出属性/关系策略、索引策略版本、deny by default、跨租户负测、权限变更 SLA 与不记录敏感候选的可观测方案。

### 风险信号

只在答案层过滤；相信模型不引用；共享缓存无租户键；把完整候选写入调试日志。

### 追问链

先追问 ACL 过滤导致空召回如何表达；再追问权限组爆炸；最后追问撤权后旧会话和已生成摘要如何处理。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040 是权限安全一手信号，0043 仅增强工程相关性，未形成两个等价检索权限题簇，故标 C；0058/0059 核验风险控制。

## Q-K06-007：冲突与过期证据下怎样生成可核验答案？

### 逐题分类元数据
question_id: Q-K06-007
roles: [应用开发, 评测, 产品技术]
primary_domain: K06-知识与RAG工程
related_domains: [K13-数据评测与实验, K16-交互体验与可信呈现]
question_type: 场景
difficulty: H
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K06-007
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0046, SRC-INTERVIEW-0048]

### 场景与约束

同一差旅政策存在总部 2026 版、地区补充和未撤下的 2024 版；系统把三者拼接后给出唯一结论，财务无法判断适用版本。

### 问题

请设计来源权威性、适用范围、版本、冲突识别、引用粒度、拒答与人工升级规则，并说明如何评测引用真的支持结论。

### 考察意图与考察点

考察证据治理与生成忠实性，识别“有引用”不等于引用存在、适用且支持陈述。

### 合格信号

元数据保存 owner、生效/失效日期、地区与版本；冲突不静默融合，答案逐项绑定片段并明确不确定性。

### 优秀信号

定义权威排序与不可自动裁决条件，评测 citation correctness/completeness、时间切片和冲突拒答，并保留最终适用性 owner。

### 风险信号

按向量分数选“最新”；引用文档标题不定位片段；用 LLM 自信度判断政策有效性。

### 追问链

先追问新文档发布日期晚但尚未生效；再追问两个权威来源冲突；最后追问用户要求“只给结论”时如何处理。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0041/0043 支持 RAG 项目与工程题相关性，但冲突证据题缺少两个直接簇，故标 C；0046/0048 核验检索生成与忠实性评测边界。

## Q-K06-008：增量索引、删除和版本回滚如何保证一致？

### 逐题分类元数据
question_id: Q-K06-008
roles: [架构, 应用开发, 平台]
primary_domain: K06-知识与RAG工程
related_domains: [K04-Agent系统架构, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: C
competencies: [设计, 实现, 诊断, 优化]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K06-008
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0047]

### 场景与约束

每天 5 万文档变更经解析、切分、embedding 和两类索引，删除请求要求 24 小时内生效；一次失败造成旧块与新块同时可检索。

### 问题

请设计文档版本、内容哈希、事件、幂等、原子可见性、墓碑、回填、对账与回滚，说明读请求绑定哪个知识快照。

### 考察意图与考察点

考察 RAG 数据面的一致性和可恢复性，而非把索引更新当一次 upsert。

### 合格信号

稳定文档/块 ID 与版本，流水线幂等；新版本完整后切换可见性，删除贯穿派生数据，并有失败队列和对账。

### 优秀信号

使用 manifest/别名或版本快照实现原子发布，记录谱系和水位，双读抽检、延迟 SLO、删除证明与模型/索引兼容回滚。

### 风险信号

覆盖写无版本；重跑产生重复块；只删原文不删缓存向量；无法回答某次答案用哪版知识。

### 追问链

先追问 embedding 模型升级需全量回填；再追问删除与查询并发；最后追问旧快照因审计需保留但用户要求删除。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0041 是 RAG 系统深挖一手信号，0043 提供工程题库相关性；等价增量一致性题证据不足，故标 C。0047 只支持版本化评测资产。

## Q-K06-009：什么情况下 Graph RAG 值得替代或补充向量检索？

### 逐题分类元数据
question_id: Q-K06-009
roles: [算法, 架构, 应用开发]
primary_domain: K06-知识与RAG工程
related_domains: [K00-基础理论, K13-数据评测与实验]
question_type: 对比
difficulty: E
frequency: B
competencies: [分析, 设计, 优化, 决策]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K06-009
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0042, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0047]

### 场景与约束

尽调系统要回答跨公司、人员、交易和时间的多跳问题；知识图谱构建会新增实体对齐与更新成本，现有混合检索已满足 80% 单跳查询。

### 问题

请比较向量、混合和 Graph RAG 的适用问题、证据路径、构建成本与失败模式，并设计能否上线的对照实验。

### 考察意图与考察点

考察候选人是否从关系结构和多跳需求选择图，而不是因技术热度替换成熟检索。

### 合格信号

仅对实体关系和多跳切片引入图，保留原文证据；评测实体链接、路径召回、答案正确、延迟与维护成本。

### 优秀信号

设计向量召回加图扩展/图路由的混合方案，分析错误传播、时间版本和图不完备，设定相对基线无净增益即退出。

### 风险信号

声称图天然可解释或无幻觉；忽略实体消歧、边来源和增量更新；只展示漂亮图谱。

### 追问链

先追问图路径正确但原文已过期；再追问 95% 查询不需多跳；最后追问图构建错误怎样从答案追溯。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0042 一手直接出现 GraphRAG 比较，0043/0044 为独立公开题库簇，达到 B；0047 只核验分群对照思想。

## Q-K06-010：Agentic RAG 的检索循环怎样预算和停止？

### 逐题分类元数据
question_id: Q-K06-010
roles: [算法, 架构, 应用开发]
primary_domain: K06-知识与RAG工程
related_domains: [K09-规划推理与搜索算法, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: D
competencies: [分析, 设计, 优化, 决策]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K06-010
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0046, SRC-INTERVIEW-0047, SRC-INTERVIEW-0048]

### 场景与约束

研究 Agent 可自主改写、换源、验证和继续检索，但复杂问题平均调用 18 次，5% 任务循环到预算上限且仍给出无依据结论。

### 问题

请定义检索动作空间、证据状态、继续/停止判据、预算分配、重复检测和部分交付，说明如何证明自治优于固定流水线。

### 考察意图与考察点

考察前沿 Agentic RAG 的可控性、边际信息价值和验证，而非把循环次数交给模型自由决定。

### 合格信号

限制源和动作，记录证据缺口与已查查询；设步数、时间、成本和最小证据门槛，预算耗尽时拒答或报告缺口。

### 优秀信号

以新增独立证据/覆盖缺口的边际收益停止，检测重复与自证循环，和固定/单次检索基线比较质量、延迟、成本及失败分布。

### 风险信号

只设最大轮数；更多检索默认更好；允许 Agent 自己降低证据门槛；无来源去重和取消。

### 追问链

先追问关键来源不可访问；再追问新证据与已有来源同一转载簇；最后追问自治质量只提升 1% 但成本三倍。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0046—0048 仅提供 RAG 与评测的 E4 事实，没有近期两个面试簇；Agentic RAG 属专项前沿，故标 D。

## Q-K06-011：多模态 RAG 如何保证表格与图像证据可定位？

### 逐题分类元数据
question_id: Q-K06-011
roles: [应用开发, 算法, 评测]
primary_domain: K06-知识与RAG工程
related_domains: [K12-多模态与具身交互, K13-数据评测与实验]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 实现, 诊断]
lifecycle: 开发
project_level: P2
answer_status: 待整理
answer_id: A-K06-011
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0046]

### 场景与约束

设备手册含电路图、表格和扫描标注，文本 OCR 可召回但经常把行列或图例对应错；工程师要求答案定位到页和区域。

### 问题

请设计模态解析、统一/分离索引、跨模态召回、上下文组装、区域引用和质量评测，明确无法解析时如何降级。

### 考察意图与考察点

考察是否保留版面与模态关系，并把解析、检索、理解失败分开测量。

### 合格信号

表格与图像保留页码、坐标、标题和邻近文本；按任务路由，引用回到原区域，低置信解析不生成确定数值。

### 优秀信号

建立字段/单元格/图例级黄金集和跨模态 hard cases，比较文本化与原生模态路线的质量、成本、延迟并保留人工复核。

### 风险信号

全部转纯文本后宣称多模态；只测答案 BLEU；无法定位原区域；错误 OCR 数值直接进入结论。

### 追问链

先追问表格跨页；再追问图片更新而正文未变；最后追问多模态模型不可用时能否安全部分回答。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0041 是 RAG 应用一手信号，0043 提供题库相关性，但多模态等价题簇不足，故标 C；0046 仅核验 RAG 基本边界。

## Q-K06-012：召回高但答案差时怎样做端到端误差归因？

### 逐题分类元数据
question_id: Q-K06-012
roles: [评测, 算法, 应用开发]
primary_domain: K06-知识与RAG工程
related_domains: [K13-数据评测与实验, K05-Prompt与上下文工程]
question_type: 排障
difficulty: E
frequency: B
competencies: [分析, 诊断, 优化, 决策]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K06-012
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0047, SRC-INTERVIEW-0048]

### 场景与约束

离线 Recall@20 为 92%，但专家判定答案正确率只有 61%；团队争论是 embedding、重排、上下文拥挤还是模型忠实性问题，两周后要发版。

### 问题

请设计样本级诊断矩阵、反事实替换和发布判定，把解析、召回、排序、组装、生成、引用与数据问题逐层归因。

### 考察意图与考察点

考察检索指标与端到端结果的因果边界，以及能否用可复现实验定位而非集体调参。

### 合格信号

检查 gold evidence 是否存在及入候选/高位/上下文，分别测 context relevance、faithfulness、answer correctness 和引用支持。

### 优秀信号

用 oracle retrieval/oracle context/规则答案做反事实上限，聚类失败并给置信区间，修复后在冻结回归集和新鲜集验证，严重错误单独门禁。

### 风险信号

看到召回高就只调 Prompt；用同一模型生成和评分；只报总平均；两周内同时换所有组件。

### 追问链

先追问 gold evidence 标注本身不完整；再追问自动 Judge 与专家不一致；最后追问平均改善但高风险切片退化。

### 关联知识与项目

关联 [[K06-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0040/0041 一手簇与 0043/0044 题库簇独立支持评测和 RAG 深挖，达到 B；0047/0048 只核验分解指标事实。

## 本页复核说明

本批 K06 共 12 题：B 级 5 题、C 级 6 题、D 级 1 题、A 级 0 题。

## 相关页面

[[K06-领域地图]] · [[面试题来源台账-B-应用评测安全]] · [[题库说明与分类标准]]
