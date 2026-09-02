---
id: QB-K00-THEORY
title: K00-基础理论题库
type: question-bank
domain: K00-基础理论
status: reviewed
aliases:
  - 基础理论面试题
tags:
  - interview/question-bank
  - ml/foundations
created: 2026-08-26
updated: 2026-08-26
---

# K00-基础理论题库

本页用带规模、数据和成本约束的场景检验概率统计、优化、泛化、注意力、表示与计算估算，而不是考公式背诵。答案 ID 预留为 A-K00-001～008。

## Q-K00-001：怎样把离线概率转成可运营的风险阈值？

### 逐题分类元数据
question_id: Q-K00-001
roles: [算法, 评测, 产品技术]
primary_domain: K00-基础理论
related_domains: [K13-数据评测与实验]
question_type: 场景
difficulty: H
frequency: C
competencies: [理解, 分析, 设计, 决策]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K00-001
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0020, SRC-INTERVIEW-0024, SRC-INTERVIEW-0028]

### 场景与约束

内容审核模型每天处理 300 万条请求，正例率仅 0.7%；误删单条赔付成本约为漏放的五倍，线上流量与离线样本的地区分布不同，人工每天只能复核 2 万条。

### 问题

请说明如何检验概率是否可校准、怎样按成本和复核容量选择阈值，并设计上线后能发现分布漂移的分群监控。

### 考察意图与考察点

区分排序能力、概率校准和最终决策；考察基率、代价矩阵、容量约束、置信区间与漂移意识。

### 合格信号

会在独立测试集上画可靠性曲线或计算校准误差，按业务代价而非固定 0.5 选阈值，并报告召回、精确率与复核量。

### 优秀信号

提出分地区/品类校准、时间外验证、bootstrap 区间、容量约束下的阈值求解，以及线上观测到标签延迟时的代理指标和回溯方案。

### 风险信号

把 softmax 值直接当真实概率；只报准确率；在测试集反复调阈值；忽略基率和人工容量。

### 追问链

先问标签延迟七天如何预警；再问复核容量减半怎样改阈值；最后问阈值变化导致用户行为变化时如何识别反馈回路。

### 关联知识与项目

关联 [[K00-领域地图]] 与 [[P2-项目地图]]；需把概率统计结论落到可复核的阈值决策。

### 来源证据

SRC-INTERVIEW-0020/0024 只证明项目指标、泛化与指标背离是近期考察主题，未形成两个等价校准题簇，故标 C；SRC-INTERVIEW-0028 核验分类、数据划分与泛化基础。

## Q-K00-002：交叉熵下降但业务指标不涨，如何定位？

### 逐题分类元数据
question_id: Q-K00-002
roles: [算法, 评测]
primary_domain: K00-基础理论
related_domains: [K01-大模型原理, K13-数据评测与实验]
question_type: 排障
difficulty: H
frequency: B
competencies: [理解, 分析, 诊断, 优化]
lifecycle: 开发
project_level: P1
answer_status: 待整理
answer_id: A-K00-002
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0026, SRC-INTERVIEW-0028]

### 场景与约束

意图分类器继续训练两轮后验证交叉熵下降 12%，macro-F1 不变，少数类召回反而下降；训练集由线上日志采样，类别占比相差 200 倍。

### 问题

请从损失、决策阈值、类别权重、标签噪声和数据分布解释可能原因，给出最小排查实验和停止继续训练的条件。

### 考察意图与考察点

检验候选人能否理解可微训练目标与离散业务指标不等价，并用分解实验定位问题。

### 合格信号

检查逐类混淆矩阵、logit/概率分布、阈值和样本权重；冻结模型重选阈值与重新训练分开比较。

### 优秀信号

分析交叉熵对置信度的敏感性、macro/micro 指标差异，设计标签审计和分层重采样，并用固定数据切分与置信区间判断真实改善。

### 风险信号

认定 loss 下降必然效果更好；直接扩大模型；在同一验证集无上限调参；只看总体准确率。

### 追问链

先问少数类标签错误率未知怎么办；再问提高类别权重导致校准变差如何取舍；最后问线上阈值按地区不同是否合理。

### 关联知识与项目

关联 [[K00-领域地图]] 与 [[P1-项目地图]]，重点落在信息损失、分类目标和验证设计。

### 来源证据

SRC-INTERVIEW-0024 明确汇编 loss 与 F1 背离，SRC-INTERVIEW-0026 独立覆盖模型评测与损失类问题，满足两个 E1/E2 簇而标 B；SRC-INTERVIEW-0028 核验损失和泛化事实。

## Q-K00-003：混合精度训练突然发散，先查什么？

### 逐题分类元数据
question_id: Q-K00-003
roles: [算法, 平台]
primary_domain: K00-基础理论
related_domains: [K15-工程化与生产运维]
question_type: 排障
difficulty: H
frequency: C
competencies: [理解, 实现, 诊断, 优化]
lifecycle: 开发
project_level: P1
answer_status: 待整理
answer_id: A-K00-003
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0026, SRC-INTERVIEW-0027, SRC-INTERVIEW-0028]

### 场景与约束

同一训练任务从 FP32 改为混合精度后，前 4,000 step 正常，随后 loss 变为 NaN；显存节省达标，但只有一次八卡复现实验预算。

### 问题

请给出按优先级排列的数值稳定排查方案，说明要记录哪些张量统计、怎样最小化复现，以及何时回退精度或修改优化参数。

### 考察意图与考察点

考察梯度、学习率、溢出/下溢、归一化、异常批次和可复现实验，而非只会打开 loss scaling。

### 合格信号

检查首次非有限值的位置、梯度范数、学习率和数据批次；保存故障前 checkpoint，用单卡/小批次重放并比较 FP32。

### 优秀信号

加入逐层有限值断言、动态 loss scale 事件、异常样本哈希和二分定位；将数值修复与吞吐收益、收敛质量一并回归。

### 风险信号

无证据地降低学习率或删除异常样本；只看最终 loss；无法复现仍宣称是硬件问题。

### 追问链

先问仅某张卡出现 NaN 怎么办；再问梯度裁剪掩盖根因的风险；最后问恢复训练后如何证明没有静默精度退化。

### 关联知识与项目

关联 [[K00-领域地图]] 与 [[P1-项目地图]]，对应数值计算、优化和训练计算基础。

### 来源证据

SRC-INTERVIEW-0026/0027 仅提供训练实现常见性，缺少两个近期等价面经簇，故标 C；SRC-INTERVIEW-0028 核验梯度下降与损失曲线基础。

## Q-K00-004：怎样识别“验证集很好”其实是数据泄漏？

### 逐题分类元数据
question_id: Q-K00-004
roles: [算法, 评测]
primary_domain: K00-基础理论
related_domains: [K13-数据评测与实验]
question_type: 排障
difficulty: H
frequency: B
competencies: [分析, 设计, 诊断, 决策]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K00-004
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0020, SRC-INTERVIEW-0024, SRC-INTERVIEW-0028]

### 场景与约束

客服分类模型随机切分验证 AUC 0.96，上线只有 0.74。日志含同一工单的多轮消息、模板回复和七天后才确定的结案字段，重训周期两周。

### 问题

请列出泄漏路径，重新设计实体、时间与地区切分，并说明如何证明新评测更接近上线分布。

### 考察意图与考察点

考察 i.i.d. 假设、重复实体、时间穿越、特征可用时点、分布迁移和基线对照。

### 合格信号

按工单实体分组并做时间外切分，删除预测时不可用字段；比较随机切分与真实切分的差距。

### 优秀信号

建立特征 point-in-time 检查、近重复去重、跨地区外推集和上线回放；区分泄漏、概念漂移与服务实现差异。

### 风险信号

只扩大验证集；把线上差距归因于“噪声”；允许同一工单跨训练和验证；使用结案字段预测结案。

### 追问链

先问新地区无历史数据如何验证；再问时间切分导致类别占比改变怎么办；最后问线上模型影响用户行为后怎样重建无偏评测。

### 关联知识与项目

关联 [[K00-领域地图]] 与 [[P2-项目地图]]，答案要覆盖泛化与统计验证。

### 来源证据

SRC-INTERVIEW-0020 的数据来源/规模追问与 SRC-INTERVIEW-0024 的泛化/测试集质量汇编构成两个独立 E1/E2 簇，支持 B；SRC-INTERVIEW-0028 核验数据划分和泛化条件。

## Q-K00-005：请手算并诊断一层因果自注意力

### 逐题分类元数据
question_id: Q-K00-005
roles: [算法, 应用开发]
primary_domain: K00-基础理论
related_domains: [K01-大模型原理]
question_type: 实现
difficulty: H
frequency: B
competencies: [理解, 实现, 诊断]
lifecycle: 开发
project_level: P0
answer_status: 待整理
answer_id: A-K00-005
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0023, SRC-INTERVIEW-0024, SRC-INTERVIEW-0029]

### 场景与约束

面试官给出批量 2、序列长 4、模型维 8、两头注意力的 Q/K/V 张量和 padding mask；实现需支持自回归，显存只能保留必要中间量。

### 问题

请写出每步形状、缩放、因果与 padding mask 的应用位置、softmax 维度和多头合并，并解释漏掉缩放或 mask 会出现什么可观察错误。

### 考察意图与考察点

检验候选人是否真正理解 scaled dot-product attention、广播、数值与信息泄漏，而非背 QKV 名称。

### 合格信号

形状与转置一致，按最后一维 softmax，在归一化前施加正确 mask，并说明未来 token 泄漏的测试方法。

### 优秀信号

解释 $1/\sqrt{d_k}$ 对点积尺度的作用，处理全 mask 行与稳定 softmax，并给出小矩阵单测和梯度检查。

### 风险信号

把 Q/K/V 当固定语义标签；mask 放在 softmax 后；多头维度拼错仍靠 reshape 蒙混；无法设计泄漏测试。

### 追问链

先问交叉注意力形状如何变化；再问 KV cache 后哪些量复用；最后问长序列计算瓶颈在哪里以及结论的适用条件。

### 关联知识与项目

关联 [[K00-领域地图]] 与 [[P0-项目地图]]，对应注意力与 Transformer 基础实验。

### 来源证据

SRC-INTERVIEW-0023 直接记录 QKV/注意力追问，SRC-INTERVIEW-0024 独立记录张量形状和缩放追问，满足 B；SRC-INTERVIEW-0029 核验原始注意力定义。

## Q-K00-006：Embedding 相似度高为什么仍然不可用？

### 逐题分类元数据
question_id: Q-K00-006
roles: [算法, 应用开发, 评测]
primary_domain: K00-基础理论
related_domains: [K06-知识与RAG工程]
question_type: 场景
difficulty: H
frequency: B
competencies: [理解, 分析, 设计, 诊断]
lifecycle: 测试
project_level: P1
answer_status: 待整理
answer_id: A-K00-006
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0023, SRC-INTERVIEW-0026, SRC-INTERVIEW-0028]

### 场景与约束

语义去重组件处理 5,000 万条中英短文本，余弦阈值 0.88；上线后否定句、产品版本号和跨语言近义句大量误判，但人工只能标 5,000 对样本。

### 问题

请解释向量相似度、距离度量和任务标签的关系，设计抽样、阈值、难负例与分群评测，并说明何时需要换表示模型而非只改阈值。

### 考察意图与考察点

考察表示空间、归一化、度量选择、阈值校准、难例构造和任务语义边界。

### 合格信号

按语言/否定/数字分群标注，比较正负分布和 PR 曲线；明确高余弦不是语义等价证明。

### 优秀信号

采用主动抽样难负例、双阈值复核区、版本敏感特征和漂移监控；以固定预算比较模型、度量和阈值三种改动。

### 风险信号

认为余弦大于某常数普遍等价；只看平均相似度；用线上误判样本同时调参和验收。

### 追问链

先问向量未归一化时点积与余弦差异；再问类别极不平衡如何抽样；最后问新产品编号出现后怎样避免阈值失效。

### 关联知识与项目

关联 [[K00-领域地图]] 与 [[P1-项目地图]]，知识边界止于表示与度量，不延伸到索引实现。

### 来源证据

SRC-INTERVIEW-0023 直接出现 Embedding，SRC-INTERVIEW-0026 独立覆盖相似度策略与场景选择，达到 B；SRC-INTERVIEW-0028 核验分类与评测基础。

## Q-K00-007：传感器序列为什么选 Transformer 而不是 LSTM？

### 逐题分类元数据
question_id: Q-K00-007
roles: [算法, 架构]
primary_domain: K00-基础理论
related_domains: [K01-大模型原理]
question_type: 对比
difficulty: H
frequency: B
competencies: [理解, 分析, 设计, 决策]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K00-007
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0020, SRC-INTERVIEW-0026, SRC-INTERVIEW-0029]

### 场景与约束

车载系统以 100Hz 采集 32 路信号，需在 20ms 内判断 10 秒窗口异常；训练 GPU 充足但边缘内存 256MB，故障标签只有 2 万段。

### 问题

请比较 LSTM、1D CNN 与 Transformer 的依赖建模、并行性、样本效率和推理资源，给出基线、首选方案及否决条件。

### 考察意图与考察点

检验候选人是否将架构机制与序列长度、局部性、数据量和端侧预算绑定，而不是默认 Transformer 更先进。

### 合格信号

给出简单基线和同口径延迟/内存/效果比较；指出注意力成本随序列长度增长，端侧预算可能支持 CNN/LSTM。

### 优秀信号

提出降采样、局部/分块建模、蒸馏与早退等候选；通过消融验证长程依赖是否真实贡献，并测 p99 而非只算 FLOPs。

### 风险信号

用“能并行”直接推导端侧更快；忽略位置和因果约束；没有非深度基线或数据不足风险。

### 追问链

先问窗口变为 10 分钟如何调整；再问故障只依赖最近 200ms；最后问模型上线后采样频率改变会怎样。

### 关联知识与项目

关联 [[K00-领域地图]] 与 [[P2-项目地图]]，对应序列建模、注意力与计算基础。

### 来源证据

SRC-INTERVIEW-0020 直接出现 Transformer 与 CNN/LSTM 选择，SRC-INTERVIEW-0026 独立覆盖 Transformer/LSTM 比较，满足 B；SRC-INTERVIEW-0029 核验原始并行动机和结构。

## Q-K00-008：如何在白板上估算训练与推理预算？

### 逐题分类元数据
question_id: Q-K00-008
roles: [算法, 架构, 平台]
primary_domain: K00-基础理论
related_domains: [K01-大模型原理, K15-工程化与生产运维]
question_type: 算法
difficulty: E
frequency: C
competencies: [分析, 设计, 优化, 决策]
lifecycle: 设计
project_level: P3
answer_status: 待整理
answer_id: A-K00-008
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0027, SRC-INTERVIEW-0031]

### 场景与约束

团队计划在 64 张 80GB GPU 上继续训练 70B 模型 300B token，同时线上目标为 2,000 token/s 总吞吐和 p95 2 秒首响应；模型细节尚未完全确定。

### 问题

请给出可审计的数量级估算：参数、优化器、梯度、激活、通信、训练 FLOPs，以及推理 prefill/decode 与 KV 状态；哪些未知量必须测量而不能猜？

### 考察意图与考察点

考察单位、数量级、上下界、并行效率、内存构成与假设管理，不要求背某硬件宣传值。

### 合格信号

显式列公式、dtype、序列长和 batch 假设，区分参数内存与激活/KV，并用有效利用率给训练时间区间。

### 优秀信号

给出敏感性分析、通信和检查点开销，区分吞吐与单请求尾时延，并设计小规模 profile 校准估算。

### 风险信号

只用参数量乘字节；把峰值算力当持续算力；混淆训练 token、上下文 token 与并发；给出单点精确数字无误差范围。

### 追问链

先问序列长翻倍的影响；再问优化器分片后瓶颈迁移；最后问训练预算不变时参数和数据如何做实验性取舍。

### 关联知识与项目

关联 [[K00-领域地图]] 与 [[P3-项目地图]]，答案应保留假设清单和可校准测量点。

### 来源证据

SRC-INTERVIEW-0024/0027 说明训练指标、硬件和白板估算属于岗位相关主题，但未形成两个等价近期题簇，故标 C；SRC-INTERVIEW-0031 核验固定计算预算下的经验缩放边界。

## Q-K00-009：离线样本相关时，置信区间为什么失真，如何修正？

### 逐题分类元数据
question_id: Q-K00-009
roles: [算法, 评测]
primary_domain: K00-基础理论
related_domains: [K13-数据评测与实验]
question_type: 算法
difficulty: H
frequency: C
competencies: [理解, 分析, 诊断]
lifecycle: 测试
project_level: P0
answer_status: 待整理
answer_id: A-K00-009
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0026, SRC-INTERVIEW-0028]

### 场景与约束

同一客户的 20 次会话被当作独立样本，离线成功率 80%±2%；按客户分组后只有 60 个独立主体，且高价值客户集中在少数群组。

### 问题

请解释独立同分布假设为何失效，选择按主体聚类、block bootstrap 或层级模型估计不确定性，并说明发布判断。

### 考察意图与考察点

考察候选人能否围绕“离线样本相关时，置信区间为什么失真，如何修正”建立可验证判断，而不是只给名词。

### 合格信号

先识别样本相关结构和有效样本量，按独立单位划分训练/测试并计算聚类稳健区间，不把会话数当独立人数。

### 优秀信号

比较多种相关假设、报告设计效应与分群区间，用敏感性分析决定证据是否足以发布。

### 风险信号

直接套二项分布；随机打散会话；区间窄就声称稳定；删除重复客户而不解释抽样目标。

### 追问链

先追问客户内相关未知；再追问每客户样本数差异大；最后追问线上流量结构改变。

### 关联知识与项目

关联 [[K00-领域地图]] 与 [[P0-项目地图]]。

### 来源证据

0024, 0026, 0028 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K00-010：怎样用信息增益判断应继续检索还是停止？

### 逐题分类元数据
question_id: Q-K00-010
roles: [算法, 应用开发, 架构]
primary_domain: K00-基础理论
related_domains: [K06-知识与RAG工程, K09-规划推理与搜索算法]
question_type: 算法
difficulty: H
frequency: C
competencies: [理解, 设计, 优化]
lifecycle: 运行
project_level: P1
answer_status: 待整理
answer_id: A-K00-010
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0026, SRC-INTERVIEW-0028]

### 场景与约束

研究 Agent 每次检索花费 0.02 元和 500 毫秒，最多 20 次；前几次能快速减少候选答案，后续常返回重复证据。

### 问题

请把不确定性、预期信息增益、查询成本和错误损失写成停止规则，并说明无法精确估计概率时怎样近似。

### 考察意图与考察点

考察候选人能否围绕“怎样用信息增益判断应继续检索还是停止”建立可验证判断，而不是只给名词。

### 合格信号

定义当前信念或待证事实，比较下一次检索的预期不确定性下降与成本；重复率高或关键结论已被独立证据覆盖时停止。

### 优秀信号

用离线轨迹校准代理指标，区分证据数量与独立信息，设置高风险事实的最低覆盖和预算硬上限。

### 风险信号

固定检索次数；相似度仍高就继续；新文档数量等于信息增益；没有终止预算。

### 追问链

先追问新证据与旧证据同源；再追问错误损失极高；最后追问估计器本身过度自信。

### 关联知识与项目

关联 [[K00-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0026, 0028 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## 本页复核说明

本批 K00 共 10 题：B 级 5 题、C 级 5 题、A/D 级 0 题。新增 2 题连接相关样本不确定性与信息增益停止规则。

## 相关页面

[[K00-领域地图]] · [[题库说明与分类标准]] · [[面试题来源台账-A-算法与提示]]
