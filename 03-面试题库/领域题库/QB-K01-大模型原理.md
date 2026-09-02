---
id: QB-K01-LLM
title: K01-大模型原理题库
type: question-bank
domain: K01-大模型原理
status: reviewed
aliases:
  - 大模型原理面试题
tags:
  - interview/question-bank
  - llm/foundations
created: 2026-08-26
updated: 2026-08-26
---

# K01-大模型原理题库

本页检验候选人能否把 token、预训练、后训练、推理、长上下文和能力边界转成可测量的模型决策。答案 ID 预留为 A-K01-001～010。

## Q-K01-001：更换 tokenizer 为什么可能让模型和成本一起退化？

### 逐题分类元数据
question_id: Q-K01-001
roles: [算法, 应用开发, 平台]
primary_domain: K01-大模型原理
related_domains: [K00-基础理论, K15-工程化与生产运维]
question_type: 场景
difficulty: H
frequency: C
competencies: [理解, 分析, 设计, 诊断]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K01-001
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0026, SRC-INTERVIEW-0027, SRC-INTERVIEW-0030]

### 场景与约束

客服模型加入东南亚语言后，平均输入 token 增加 45%，专有名词被切碎；团队希望直接扩词表，但只允许继续训练 20B token，旧中文能力不能下降 1% 以上。

### 问题

请解释词表、分词长度、embedding/output 层和旧权重的耦合，设计扩词表、保持原词表或换 tokenizer 的对照实验与回退方案。

### 考察意图与考察点

考察子词建模、可逆编码、词表迁移、初始化、序列长度与兼容性，不把 tokenizer 当无状态预处理。

### 合格信号

测各语言 token/字符、未知/碎片分布和端到端质量；说明换词表会改变 ID 与相关权重，必须继续训练和兼容测试。

### 优秀信号

提出增量 token 初始化、旧词表映射、冻结/渐解冻、混合语料防遗忘，以及按延迟、显存和旧任务回归设置门禁。

### 风险信号

认为分词只影响费用；直接复用旧 embedding 索引；只用英语平均长度验收；无法说明旧 checkpoint 如何加载。

### 追问链

先问加入 5 万 token 对参数和 softmax 的影响；再问 emoji/代码如何测；最后问服务端缓存与历史会话怎样迁移。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P2-项目地图]]，覆盖 Tokenization 与模型兼容性。

### 来源证据

SRC-INTERVIEW-0026/0027 仅提供 tokenizer 与词表题库信号，缺近期两个等价面经簇，故标 C；SRC-INTERVIEW-0030 核验 SentencePiece 方法边界。

## Q-K01-002：预训练数据“更多”为什么不一定“更好”？

### 逐题分类元数据
question_id: Q-K01-002
roles: [算法, 评测]
primary_domain: K01-大模型原理
related_domains: [K13-数据评测与实验, K14-安全权限与治理]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 优化, 决策]
lifecycle: 设计
project_level: P3
answer_status: 待整理
answer_id: A-K01-002
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0020, SRC-INTERVIEW-0024, SRC-INTERVIEW-0031]

### 场景与约束

团队新增 4T 网页语料，但重复率、语言占比、时间分布和许可不明；训练预算固定，目标同时包括中文问答、代码和安全拒答。

### 问题

请设计数据审计、去重、质量过滤、配比和小规模消融，说明如何发现新增数据提高平均 loss 却伤害关键能力。

### 考察意图与考察点

考察数据覆盖、污染、重复、权重、训练目标与能力评测的因果边界。

### 合格信号

先做来源/许可与近重复审计，保留固定验证集和下游分群；以受控配比小跑而非直接全量训练。

### 优秀信号

建立数据 lineage、污染探针、时间外集和多目标 Pareto；用有效 token、重复曝光与训练动态解释结果而非只看总量。

### 风险信号

把公开网页等同可用数据；只按文件大小配比；验证集混入训练；发现回归只继续加步数。

### 追问链

先问代码数据提升但中文下降怎么办；再问去重会丢少数语言样本；最后问如何识别基准污染。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P3-项目地图]]，对应预训练数据与能力形成。

### 来源证据

SRC-INTERVIEW-0020/0024 支持数据规模、构建和质量评估被考察，但不构成两个等价预训练设计题簇，标 C；SRC-INTERVIEW-0031 核验计算预算下数据量取舍。

## Q-K01-003：固定训练算力下应扩大参数还是增加 token？

### 逐题分类元数据
question_id: Q-K01-003
roles: [算法, 架构, 平台]
primary_domain: K01-大模型原理
related_domains: [K00-基础理论]
question_type: 算法
difficulty: E
frequency: C
competencies: [理解, 分析, 优化, 决策]
lifecycle: 设计
project_level: P3
answer_status: 待整理
answer_id: A-K01-003
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0027, SRC-INTERVIEW-0031]

### 场景与约束

预算允许约 $3\times10^{23}$ FLOPs，候选方案是更大但少训练的模型，或更小但看更多高质量 token；上线 GPU 数量也受限。

### 问题

请说明如何使用而不滥用规模律，列出训练与推理共同决策的变量，并设计两阶段实验缩小方案空间。

### 考察意图与考察点

检验候选人能否区分经验律、外推、数据质量和服务成本，而非背“参数与 token 等比例”。

### 合格信号

把论文结论当先验而非保证；同时考虑有效数据、目标任务、推理显存/延迟，并用小模型拟合本域曲线。

### 优秀信号

给出不确定区间、等计算消融、数据质量敏感性和生命周期总成本，明确外推失败与停止条件。

### 风险信号

直接套用单一常数；忽略数据重复和推理成本；用不同数据/步数比较参数规模后声称因果。

### 追问链

先问高质量数据只有 200B token；再问线上模型需量化；最后问模型更小但工具能力更好如何纳入选择。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P3-项目地图]]，要求形成可审计的训练—推理联合预算。

### 来源证据

SRC-INTERVIEW-0024/0027 支持模型规模与训练估算的岗位相关性，但无两个近期等价簇，标 C；SRC-INTERVIEW-0031 是计算最优经验结论的原始证据。

## Q-K01-004：何时用 Prompt，何时做 SFT？

### 逐题分类元数据
question_id: Q-K01-004
roles: [算法, 应用开发, 架构, 产品技术]
primary_domain: K01-大模型原理
related_domains: [K05-Prompt与上下文工程]
question_type: 对比
difficulty: H
frequency: B
competencies: [分析, 设计, 优化, 决策]
lifecycle: 需求
project_level: P2
answer_status: 待整理
answer_id: A-K01-004
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0021, SRC-INTERVIEW-0024, SRC-INTERVIEW-0027]

### 场景与约束

合同字段抽取有 30 类模板，每周规则变化，现有 Prompt 成功率 86%、成本每月 18 万元；团队有 8,000 条标注，但没有持续训练平台。

### 问题

请比较 Prompt/示例、RAG、SFT 和混合方案在能力注入、知识更新、格式稳定、成本和维护上的边界，并给出实验门槛。

### 考察意图与考察点

考察候选人是否按错误类型和变化速率选手段，而不是把微调当万能知识库。

### 合格信号

先做错误分类与强 Prompt 基线；稳定行为/格式可考虑 SFT，频繁变化事实留在外部上下文；给出独立测试集。

### 优秀信号

计算训练摊销、版本回滚与数据维护成本，比较 prompt-only、SFT-only、hybrid 的分群质量、尾时延和灾难性回归。

### 风险信号

只因有数据就微调；声称 SFT 可实时更新知识；没有 Prompt 基线或上线回滚。

### 追问链

先问标注只有 800 条；再问规则每天变化；最后问 SFT 提升平均值但少数合同类型下降。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P2-项目地图]]，重点是模型生命周期与能力边界。

### 来源证据

SRC-INTERVIEW-0021 的项目 Prompt 追问与 SRC-INTERVIEW-0024 的 SFT 与 Prompt 对比构成两个独立 E1/E2 簇，支持 B；SRC-INTERVIEW-0027 补充近期题库覆盖。

## Q-K01-005：DPO 与基于奖励模型的 RLHF 怎样选择？

### 逐题分类元数据
question_id: Q-K01-005
roles: [算法, 评测]
primary_domain: K01-大模型原理
related_domains: [K10-Agent学习与优化]
question_type: 对比
difficulty: E
frequency: B
competencies: [理解, 分析, 设计, 决策]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K01-005
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0026, SRC-INTERVIEW-0032]

### 场景与约束

团队有 12 万对偏好数据，但标注者在简洁性与完整性上分歧明显；只能训练 7B 模型，需避免安全拒答能力退化。

### 问题

请从优化对象、数据假设、训练复杂度、分布偏移和可观测风险比较 DPO 与奖励模型+策略优化，并设计选择实验。

### 考察意图与考察点

考察成对偏好、隐式奖励、参考策略约束、奖励过优化和数据质量，不以算法名命中评分。

### 合格信号

能说明 DPO 直接使用偏好对，经典 RLHF 分奖励建模与策略优化；两者都依赖偏好质量并需保留基线/安全集。

### 优秀信号

检查标注一致性、长度偏差、策略外样本和 KL/响应分布；以盲测、分群 win rate、拒答回归和稳定性比较。

### 风险信号

声称 DPO 不需要奖励假设或必然更稳定；只看训练 loss；用同一奖励模型训练又评测。

### 追问链

先问偏好数据来自旧模型；再问 chosen/rejected 都很差；最后问离线 win rate 上升但线上用户投诉增加。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P2-项目地图]]，覆盖偏好学习与对齐边界。

### 来源证据

SRC-INTERVIEW-0024 直接汇编 DPO/RLHF 问题，SRC-INTERVIEW-0026 独立覆盖偏好对齐，满足 B；SRC-INTERVIEW-0032 核验 DPO 原始目标与实验边界。

## Q-K01-006：为什么 decoder-only 需要因果 mask？

### 逐题分类元数据
question_id: Q-K01-006
roles: [算法, 应用开发]
primary_domain: K01-大模型原理
related_domains: [K00-基础理论]
question_type: 实现
difficulty: H
frequency: B
competencies: [理解, 实现, 诊断]
lifecycle: 开发
project_level: P0
answer_status: 待整理
answer_id: A-K01-006
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0023, SRC-INTERVIEW-0024, SRC-INTERVIEW-0029]

### 场景与约束

一个自回归训练实现的 loss 异常低，离线生成却退化；代码同时使用 padding mask、packed sequence 与 teacher forcing。

### 问题

请画出训练时输入/目标错位与因果 mask，说明信息泄漏路径，设计能在四个 token 上确定发现 bug 的测试。

### 考察意图与考察点

检验 next-token 目标、并行训练、因果可见性、padding 与样本边界。

### 合格信号

说明位置 $t$ 不能读取未来目标；正确 shift 标签，并用改动未来 token 不应影响先前 logits 的单测。

### 优秀信号

覆盖 packed 样本间隔离、全 mask 行、训练/推理一致性与 KV cache 增量解码对照。

### 风险信号

认为 decoder 训练必须逐 token 串行；混淆 padding 与 causal mask；只看 loss 无泄漏测试。

### 追问链

先问 encoder-only 的可见性；再问 prefix-LM；最后问为何 teacher forcing 会暴露训练—生成差异。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P0-项目地图]]，聚焦模型结构和 next-token 目标。

### 来源证据

SRC-INTERVIEW-0023 的完整注意力追问与 SRC-INTERVIEW-0024 的注意力张量/模型结构汇编形成两个簇，标 B；SRC-INTERVIEW-0029 核验注意力结构，具体因果实现需候选人给出可测证据。

## Q-K01-007：上下文窗口够长，为什么答案仍会漏掉关键证据？

### 逐题分类元数据
question_id: Q-K01-007
roles: [算法, 应用开发, 评测]
primary_domain: K01-大模型原理
related_domains: [K05-Prompt与上下文工程]
question_type: 排障
difficulty: H
frequency: B
competencies: [理解, 分析, 设计, 诊断]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K01-007
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0027, SRC-INTERVIEW-0033]

### 场景与约束

128K 模型处理 80K 合同，关键否定条款位于中部；输入未超限，但召回正确证据后最终答案仍漏掉，移动条款位置后结果变化明显。

### 问题

请区分容量、利用率、位置、干扰和任务难度，设计位置敏感评测与上下文改造，避免把更长窗口当充分条件。

### 考察意图与考察点

考察长上下文机制边界、受控实验、证据选择和模型声明的可验证性。

### 合格信号

固定内容只改变证据位置和长度，测分段表现；考虑抽取、排序、重复关键约束和分阶段回答。

### 优秀信号

构造长度×位置×干扰因子矩阵，区分检索、阅读和生成错误，并比较直接长上下文与分层上下文的质量成本。

### 风险信号

只增加最大 token；用单例证明模型“有位置偏见”；把全文重复多次当长期方案。

### 追问链

先问关键证据有三处冲突；再问模型升级后是否可删除排序；最后问如何监控线上位置分布变化。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P2-项目地图]]，本题主责是模型长上下文能力边界。

### 来源证据

SRC-INTERVIEW-0022 直接出现上下文超限/压缩，SRC-INTERVIEW-0027 独立列出长上下文与 context rot，达到 B；SRC-INTERVIEW-0033 核验特定任务中的位置效应。

## Q-K01-008：怎样比较两个模型而不被平均分误导？

### 逐题分类元数据
question_id: Q-K01-008
roles: [算法, 架构, 评测, 产品技术]
primary_domain: K01-大模型原理
related_domains: [K13-数据评测与实验]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 优化, 决策]
lifecycle: 测试
project_level: P3
answer_status: 待整理
answer_id: A-K01-008
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0020, SRC-INTERVIEW-0024, SRC-INTERVIEW-0027]

### 场景与约束

模型 A 任务成功率高 3%，模型 B 成本低 40% 且拒答更稳；任务覆盖 12 个业务、三种语言和高低风险动作，月预算固定。

### 问题

请设计模型选型卡：任务切片、质量、校准、延迟、成本、安全和稳定性如何测，怎样做路由或否决而不是只选总分最高者？

### 考察意图与考察点

考察多目标评测、分群、严重错误、置信区间、版本复现和路由边界。

### 合格信号

固定提示和工具版本，分群报告任务成功、严重错误、p95 与单位成功成本；设置不可补偿动作硬门槛。

### 优秀信号

做配对样本与显著性/区间分析，建立 Pareto 前沿和不确定样本路由，给出 shadow、回滚与漂移监控。

### 风险信号

只看公开 benchmark 或平均准确率；忽略失败成本；不同 Prompt 比模型；没有版本和数据快照。

### 追问链

先问模型 B 某语言明显更差；再问价格变化；最后问线上路由造成选择偏差后如何评估。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P3-项目地图]]，对应能力评测与模型选型。

### 来源证据

SRC-INTERVIEW-0020/0024 支持项目指标、底座差异与训练推理指标被考察，但非两个等价选型题簇，标 C；SRC-INTERVIEW-0027 支持近期系统设计覆盖。

## Q-K01-009：如何界定“幻觉”并选择模型层处置？

### 逐题分类元数据
question_id: Q-K01-009
roles: [算法, 应用开发, 评测, 产品技术]
primary_domain: K01-大模型原理
related_domains: [K06-知识与RAG工程, K14-安全权限与治理]
question_type: 场景
difficulty: H
frequency: B
competencies: [理解, 分析, 设计, 决策]
lifecycle: 运行
project_level: P2
answer_status: 待整理
answer_id: A-K01-009
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0023, SRC-INTERVIEW-0026, SRC-INTERVIEW-0027]

### 场景与约束

医疗知识助手出现三类错误：引用了不存在的文献、把旧指南当现行、对无资料问题编造答案；必须在 5 秒内回复且不能默认全部拒答。

### 问题

请定义可判定的错误分类，区分模型知识边界、上下文缺失与生成不忠实，并说明哪些改动属于模型层、数据层或应用控制层。

### 考察意图与考察点

检验“幻觉”是否被拆成可测失败，以及候选人是否避免把所有问题归给 Prompt 或微调。

### 合格信号

分别检查证据存在、时效和回答蕴含；无证据时校准拒答，引用需外部验证，不把流畅度当事实性。

### 优秀信号

建立错误分类集、证据覆盖与忠实度门禁，比较检索、生成约束、模型更换和人工升级的边际收益与时延。

### 风险信号

用低 temperature 保证真实；让模型自报置信度即通过；把旧指南错误都归为模型训练陈旧。

### 追问链

先问证据本身冲突；再问引用存在但不支持结论；最后问拒答率升高如何判断是否过度保守。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P2-项目地图]]，主责为模型事实性与能力边界。

### 来源证据

SRC-INTERVIEW-0023 直接出现减少幻觉，SRC-INTERVIEW-0026/0027 独立覆盖幻觉控制，满足 B；公开题库不核验处置事实，评分信号采用可观察验证原则。

## Q-K01-010：如何让生成可复现而不过度承诺确定性？

### 逐题分类元数据
question_id: Q-K01-010
roles: [应用开发, 算法, 评测]
primary_domain: K01-大模型原理
related_domains: [K05-Prompt与上下文工程, K15-工程化与生产运维]
question_type: 排障
difficulty: H
frequency: C
competencies: [理解, 分析, 诊断, 优化]
lifecycle: 测试
project_level: P1
answer_status: 待整理
answer_id: A-K01-010
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0026, SRC-INTERVIEW-0027, SRC-INTERVIEW-0029]

### 场景与约束

回归测试把 temperature 设为 0，但同一请求跨天仍有 2% 输出差异；供应商可能更新模型后端，业务要求可解释回归而非字符完全一致。

### 问题

请解释解码设置、服务端版本和数值实现对复现的影响，设计语义断言、版本锁定、重放记录与容差。

### 考察意图与考察点

考察自回归解码、确定性边界、测试 oracle 和供应商版本治理。

### 合格信号

记录模型/参数/提示/工具版本和请求 ID；不把 temperature=0 当跨基础设施确定性保证；用结构与事实断言验收。

### 优秀信号

分离协议、语义和风格回归，设置稳定小样本重复试验与漂移门禁，并保留旧版本 shadow 对照。

### 风险信号

要求冻结随机种子即可解决闭源服务变化；用字符串相等替代任务正确；差异出现就无限重试。

### 追问链

先问本地同硬件仍不同；再问并列最高 logit；最后问供应商不暴露精确版本如何降低风险。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P1-项目地图]]，对应解码与能力评测边界。

### 来源证据

SRC-INTERVIEW-0026/0027 仅证明解码与回归属于公开题库主题，没有两个近期等价面经簇，故标 C；SRC-INTERVIEW-0029 提供自回归 Transformer 结构背景，不证明服务端确定性。

## Q-K01-011：KV Cache 与连续批处理如何改变延迟、吞吐和结果一致性？

### 逐题分类元数据
question_id: Q-K01-011
roles: [算法, 平台, 架构]
primary_domain: K01-大模型原理
related_domains: [K15-工程化与生产运维]
question_type: 原理
difficulty: H
frequency: C
competencies: [理解, 分析, 优化]
lifecycle: 部署
project_level: P1
answer_status: 待整理
answer_id: A-K01-011
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0026, SRC-INTERVIEW-0027]

### 场景与约束

在线服务支持 32K 上下文，峰值并发 500；开启 prefix/KV cache 后吞吐提高，但长请求挤占显存，连续批处理造成尾延迟抖动。

### 问题

请解释 prefill/decode、KV 占用和批调度的关系，设计按长度分桶、缓存身份和结果一致性验证。

### 考察意图与考察点

考察候选人能否围绕“KV Cache 与连续批处理如何改变延迟、吞吐和结果一致性”建立可验证判断，而不是只给名词。

### 合格信号

区分首 token 与逐 token 延迟，按层数、序列和并发估算 KV；缓存必须绑定模型、模板和前缀，调度需防长请求饥饿。

### 优秀信号

建立显存-吞吐-尾延迟曲线，处理缓存淘汰、量化 KV 和确定性差异；按业务 SLO 选择批策略。

### 风险信号

只看平均 tokens/s；任何相同文本都复用 cache；批越大越好；缓存命中等于输出一致。

### 追问链

先追问模型热更新；再追问超长上下文；最后追问不同采样参数能否共享前缀。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0024, 0026, 0027 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K01-012：量化模型上线前如何判断精度、吞吐和显存收益是否真实？

### 逐题分类元数据
question_id: Q-K01-012
roles: [算法, 平台, 评测]
primary_domain: K01-大模型原理
related_domains: [K13-数据评测与实验, K15-工程化与生产运维]
question_type: 对比
difficulty: H
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 测试
project_level: P1
answer_status: 待整理
answer_id: A-K01-012
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0026, SRC-INTERVIEW-0027]

### 场景与约束

团队把模型从 BF16 改为 INT4，权重显存减半，但短文本吞吐只升 10%，工具参数错误率在中文长尾上升；硬件内核和 KV cache 未量化。

### 问题

请设计逐层基准，区分理论压缩、内核支持、带宽、KV、质量切片和端到端业务收益。

### 考察意图与考察点

考察候选人能否围绕“量化模型上线前如何判断精度、吞吐和显存收益是否真实”建立可验证判断，而不是只给名词。

### 合格信号

在目标硬件上以同批次和同请求分布测显存、首 token、吞吐和功耗；质量按语言、长度、结构输出和安全切片评测。

### 优秀信号

做权重/激活/KV 消融、误差定位与混合精度策略，报告置信区间和单位成功任务成本，再决定灰度或回退。

### 风险信号

只看模型文件大小；只跑公开困惑度；吞吐不变也宣称四倍加速；忽略错误副作用。

### 追问链

先追问 GPU 不支持目标内核；再追问平均质量不变但高风险退化；最后追问并发增加后收益反转。

### 关联知识与项目

关联 [[K01-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0024, 0026, 0027 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## 本页复核说明

本批 K01 共 12 题：B 级 5 题、C 级 7 题、A/D 级 0 题。新增 2 题补齐 KV Cache/连续批处理与量化上线评测。

## 相关页面

[[K01-领域地图]] · [[题库说明与分类标准]] · [[面试题来源台账-A-算法与提示]]
