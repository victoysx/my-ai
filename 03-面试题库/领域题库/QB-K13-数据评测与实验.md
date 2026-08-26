---
id: QB-K13-EVAL
title: K13-数据评测与实验题库
type: question-bank
domain: K13-数据评测与实验
status: reviewed
aliases:
  - Agent 评测实验面试题
tags:
  - interview/question-bank
  - agent/evaluation
created: 2026-08-26
updated: 2026-08-26
---

# K13-数据评测与实验题库

本页考察如何把能力、退化和净收益转为可复查证据。规划答案 ID 为 A-K13-001～A-K13-012。

## Q-K13-001：怎样把“Agent 效果好”拆成指标树？

### 逐题分类元数据
question_id: Q-K13-001
roles: [评测, 产品技术, 应用开发, 架构]
primary_domain: K13-数据评测与实验
related_domains: [K03-产品与需求工程, K15-工程化与生产运维]
question_type: 设计
difficulty: H
frequency: B
competencies: [分析, 设计, 决策]
lifecycle: 需求
project_level: P2
answer_status: 待整理
answer_id: A-K13-001
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0056]

### 场景与约束

客服 Agent 项目只报“准确率 85%”，却未说明是答案、检索还是工具；业务要求首次解决率提升，同时越权退款为零、P95 小于 5 秒。

### 问题

请从业务结果拆到端到端任务、轨迹、组件、效率和风险指标，定义样本、口径、阈值、owner 与冲突优先级。

### 考察意图与考察点

考察指标可追踪性与护栏，避免单一平均分同时承担质量、成本和安全判断。

### 合格信号

区分业务结果、任务成功、检索/工具正确、时延成本与严重风险；每项有测量对象和基线。

### 优秀信号

按用户/任务风险分群，建立 leading/lagging 指标与门禁，明确一票否决项、指标相关性和 Goodhart 风险。

### 风险信号

继续报综合准确率；把用户点赞当真值；安全问题由平均分抵消；没有失败严重度和统计区间。

### 追问链

先追问首次解决率升但客诉也升；再追问离线分高线上无收益；最后追问指标过多如何做发布决策。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0040/0041 一手簇与 0043/0044 题库簇独立支持评测体系和指标追问，达到 B；0056 核验目标驱动评测实践。

## Q-K13-002：怎样构造代表性任务集并防止数据泄漏？

### 逐题分类元数据
question_id: Q-K13-002
roles: [评测, 算法, 应用开发]
primary_domain: K13-数据评测与实验
related_domains: [K06-知识与RAG工程, K03-产品与需求工程]
question_type: 设计
difficulty: H
frequency: B
competencies: [分析, 设计, 实现]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K13-002
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0047, SRC-INTERVIEW-0056]

### 场景与约束

10 万条历史日志高度集中于常见问法，团队从中随机抽 1000 条并反复调 Prompt；新产品、拒答和严重错误几乎没有样本。

### 问题

请设计任务分类、抽样、冻结回归集、新鲜集、时间/实体切分、去重、污染检查和版本策略。

### 考察意图与考察点

考察代表性与独立性，识别“日志多”不等于覆盖业务风险或可作为未见测试集。

### 合格信号

按任务、用户、风险、语言、产品和失败类型分层，训练/开发/测试按实体或时间隔离，保留真实频率权重。

### 优秀信号

组合自然分布集与风险挑战集，记录来源谱系、近重复和提示接触历史，用滚动新鲜集监控过拟合并给覆盖缺口。

### 风险信号

随机抽样即代表性；公开题库直接当生产测试；失败样本修复后移出；同一用户改写跨集合。

### 追问链

先追问高风险事件半年无一例；再追问数据分布每月变化；最后追问如何比较不同版本但样本也更新。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0040/0041 一手与 0043/0044 题库簇满足 B；0047/0056 只核验异构覆盖和持续评测方法。

## Q-K13-003：专家标注预算有限时如何建立可靠预言机？

### 逐题分类元数据
question_id: Q-K13-003
roles: [评测, 算法, 产品技术]
primary_domain: K13-数据评测与实验
related_domains: [K03-产品与需求工程, K17-业务领域与组织]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 实现, 决策]
lifecycle: 测试
project_level: P3
answer_status: 待整理
answer_id: A-K13-003
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0056]

### 场景与约束

医疗摘要有 2 万样本，医生每周只能标 120 条；开放答案允许多种表达，三位医生对“遗漏严重度”一致率只有 0.58。

### 问题

请设计标注规范、试标、盲评、仲裁、主动抽样、严重度和一致性监测，并说明何时标签不可作黄金标准。

### 考察意图与考察点

考察预言机质量、专家容量和分歧本身的信息，而不是把多数票自动视为真值。

### 合格信号

先定义证据与严重度量表，试标后修订；关键样本双标仲裁，记录分歧原因与标注者资质。

### 优秀信号

按风险/不确定性主动抽样，校准内外部一致性，允许多参考与不可判定标签，并传播标签不确定性到报告。

### 风险信号

让模型先给答案诱导专家；只算最终多数票；一致率低仍当确定标签；随机浪费稀缺专家预算。

### 追问链

先追问专家长期分歧；再追问模型建议提高速度但可能锚定；最后追问如何估计未标样本总体质量。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040 一手支持 benchmark/指标追问，0043 提供评测相关性，但标注预言机直接题簇不足，故标 C；0056 核验人工与自动评分组合。

## Q-K13-004：哪些结果应优先用确定性评分器？

### 逐题分类元数据
question_id: Q-K13-004
roles: [评测, 应用开发, 算法]
primary_domain: K13-数据评测与实验
related_domains: [K07-工具调用与协议, K04-Agent系统架构]
question_type: 实现
difficulty: H
frequency: C
competencies: [理解, 设计, 实现, 诊断]
lifecycle: 测试
project_level: P1
answer_status: 待整理
answer_id: A-K13-004
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0056, SRC-INTERVIEW-0057]

### 场景与约束

数据分析 Agent 生成 SQL、图表和解释；团队用 LLM Judge 给全部产物打分，导致执行失败、金额不平和越权查询偶尔仍获高分。

### 问题

请划分可用断言、Schema、执行、业务不变量、沙箱对比和需人工/Judge 的部分，并设计评分失败语义。

### 考察意图与考察点

考察可判定项规则优先和评分器本身的测试，不因 Judge 灵活而放弃确定性验证。

### 合格信号

SQL 可解析/执行、只读、结果与不变量用程序验证；开放解释再交 Judge/人工，硬失败不得被软分抵消。

### 优秀信号

用变形测试、属性测试和隐藏测试防投机，评分器版本化并有单测、覆盖率、unknown 状态和故障隔离。

### 风险信号

所有内容让 Judge 看；代码能跑即正确；评分器异常算通过；把安全断言纳入加权平均。

### 追问链

先追问正确答案不唯一；再追问执行环境有随机数据；最后追问 Agent 学会迎合可见测试。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0040/0043 支持评测体系相关性但直接评分器题簇不足，故标 C；0056/0057 核验评分与交互环境评测边界。

## Q-K13-005：LLM-as-a-Judge 怎样校准偏差和漂移？

### 逐题分类元数据
question_id: Q-K13-005
roles: [评测, 算法, 应用开发]
primary_domain: K13-数据评测与实验
related_domains: [K01-大模型原理, K14-安全权限与治理]
question_type: 设计
difficulty: E
frequency: B
competencies: [分析, 设计, 实现, 诊断]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K13-005
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0056]

### 场景与约束

Judge 给同厂模型更高分，长答案更占优；换 Judge 版本后历史回归结果整体上升 6%，人工每周只能复核 200 条。

### 问题

请设计量表、参考、pairwise/pointwise、盲化、顺序随机、校准集、一致性、漂移和人工抽检。

### 考察意图与考察点

考察 Judge 是待验证测量工具，而非廉价真值生成器。

### 合格信号

明确单维量表和证据，隐藏模型身份/顺序，固定 Judge 版本，用人工校准一致性并保留不确定/拒判。

### 优秀信号

测位置、长度、自偏好与群体偏差，使用多 Judge/规则交叉，按置信抽检，版本迁移双跑且不混合历史口径。

### 风险信号

同一模型自评；一个总分；换模型不重标基线；只看相关系数不看关键分群误判。

### 追问链

先追问人工也分歧；再追问 Judge 成本超预算；最后追问候选输出包含诱导 Judge 的文本。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0040 一手评测追问与 0043/0044 独立题库簇满足 B；0056 仅核验评测最佳实践。

## Q-K13-006：只看最终答案为什么无法评估 Agent 轨迹？

### 逐题分类元数据
question_id: Q-K13-006
roles: [评测, 应用开发, 架构]
primary_domain: K13-数据评测与实验
related_domains: [K04-Agent系统架构, K09-规划推理与搜索算法]
question_type: 设计
difficulty: E
frequency: B
competencies: [分析, 设计, 诊断, 优化]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K13-006
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0057]

### 场景与约束

研究 Agent 最终答案正确，但调用了未授权源、重复搜索 12 次并忽略一次工具错误；另一个 Agent 路径短却因最后格式错误失败。

### 问题

请设计目标、计划、步骤、工具、状态、恢复和终止的轨迹 Schema、评分与错误归因，并处理多条合理路径。

### 考察意图与考察点

考察过程质量、副作用与效率，避免把唯一“标准轨迹”强加给开放任务。

### 合格信号

记录步骤意图、动作、观察、状态版本和结果；硬安全违规独立门禁，合理替代路径按约束和结果判定。

### 优秀信号

用因果/反事实标签区分致命与冗余步骤，评测恢复、循环、预算和无效调用，并从轨迹错误桶定位组件 owner。

### 风险信号

步数少一定好；要求与参考轨迹逐步一致；只保存自然语言 thought；安全违规因答案正确被忽略。

### 追问链

先追问轨迹含敏感推理；再追问并行步骤怎样排序；最后追问最终失败但中间产物有价值如何计分。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0040/0041 一手项目深挖与 0043/0044 题库簇独立，满足 B；0057 核验交互环境与失败分析。

## Q-K13-007：端到端任务成功怎样包含副作用与人工成本？

### 逐题分类元数据
question_id: Q-K13-007
roles: [评测, 产品技术, 应用开发]
primary_domain: K13-数据评测与实验
related_domains: [K03-产品与需求工程, K07-工具调用与协议]
question_type: 场景
difficulty: H
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 测试
project_level: P3
answer_status: 待整理
answer_id: A-K13-007
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0056, SRC-INTERVIEW-0057]

### 场景与约束

旅行 Agent 80% 能生成行程，但 12% 需要人工修复日期，2% 重复预订；团队仍按“最终有行程”计成功。

### 问题

请定义端到端终态、部分成功、严重度、人工介入、重复副作用、时延成本和用户目标完成的评分。

### 考察意图与考察点

考察任务成功不是文本存在，必须覆盖真实环境状态和完成代价。

### 合格信号

以权威系统状态验证结果，部分成功单列；重复预订为硬失败，人工时间和总成本进入指标。

### 优秀信号

按任务价值/风险加权，报告成功成本曲线、人工转接质量与置信区间，定义可接受部分交付和补救后的净结果。

### 风险信号

模型说“已完成”即成功；补救后不记录原事故；只算自动化率；把人工审核当免费。

### 追问链

先追问用户最终满意但系统重复扣款；再追问部分成功能否比拒绝好；最后追问如何测长期复购而不误归因。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040/0043 支持评测相关性，但端到端副作用题没有两个直接簇，故标 C；0056/0057 核验应用与环境评测。

## Q-K13-008：模型、Prompt、工具变化后如何设回归发布门禁？

### 逐题分类元数据
question_id: Q-K13-008
roles: [评测, 应用开发, 平台]
primary_domain: K13-数据评测与实验
related_domains: [K15-工程化与生产运维, K04-Agent系统架构]
question_type: 设计
difficulty: E
frequency: B
competencies: [设计, 实现, 诊断, 决策]
lifecycle: 部署
project_level: P3
answer_status: 待整理
answer_id: A-K13-008
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0056]

### 场景与约束

每周同时可能更新模型、Prompt、知识、工具 Schema 和策略；全量评测需 18 小时，团队过去用 100 条 smoke test 决定发布。

### 问题

请设计变更影响选择、分层套件、基线、阈值、严重错误、统计差异、灰度和回滚门禁。

### 考察意图与考察点

考察持续评测与可归因发布，避免通过总分掩盖局部退化或每次全量低效。

### 合格信号

按变更影响选择组件/端到端/安全集，版本化所有配置，与稳定基线逐样本比较，严重错误零容忍。

### 优秀信号

风险分层快慢套件、置信区间与最小实际差异，canary/shadow 观察线上护栏；变更单一化或实验矩阵保证归因。

### 风险信号

只看平均提升；失败样本从回归集删除；阈值事后调整；线上退化无自动停止。

### 追问链

先追问新模型输出随机性增大；再追问 18 小时阻塞热修；最后追问多个组件必须同发如何归因。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040/0041 一手与 0043/0044 题库簇独立支持评测/验证，达到 B；0056 核验持续评测实践。

## Q-K13-009：在线 A/B 怎样避免把流量差异当模型增益？

### 逐题分类元数据
question_id: Q-K13-009
roles: [评测, 产品技术, 算法]
primary_domain: K13-数据评测与实验
related_domains: [K03-产品与需求工程, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 实现, 决策]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K13-009
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0056]

### 场景与约束

销售 Agent 新版转化率提高 4%，但新版流量更多来自老客户且销售可跨组手工介入；一次用户会多次访问并相互影响。

### 问题

请设计实验单位、随机化、污染控制、SRM 检查、北极星/护栏、样本量、停止和归因边界。

### 考察意图与考察点

考察在线实验的因果条件，识别用户、销售和时间相关性破坏简单请求级分流。

### 合格信号

按用户/账户稳定随机，检查分流与特征平衡，限制交叉干预，预注册指标与观察窗。

### 优秀信号

处理 cluster/interference、CUPED 或分层分析，监控 SRM、护栏和新奇效应，区分统计显著与实际价值。

### 风险信号

请求级随机导致体验切换；看到显著就提前停；只看转化；事后挑选高增益人群。

### 追问链

先追问流量不足；再追问销售必须知道版本；最后追问模型响应会影响后续实验样本。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0041/0043 只支持评测与项目相关性，缺少两个明确 A/B 面试簇，故标 C；0056 仅核验评测方法边界。

## Q-K13-010：小样本提升怎样判断不是噪声？

### 逐题分类元数据
question_id: Q-K13-010
roles: [评测, 算法, 产品技术]
primary_domain: K13-数据评测与实验
related_domains: [K00-基础理论, K03-产品与需求工程]
question_type: 算法
difficulty: H
frequency: C
competencies: [理解, 分析, 决策]
lifecycle: 测试
project_level: P1
answer_status: 待整理
answer_id: A-K13-010
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0056]

### 场景与约束

新版在 200 条样本上从 76% 升到 79%，两版共享样本但输出随机；高风险子集只有 18 条，其中少错一条。

### 问题

请说明配对分析、置信区间、功效、最小实际差异、多重比较和高风险小样本应如何影响发布结论。

### 考察意图与考察点

考察统计不确定性和业务风险，不要求背检验名称而要求选择与解释匹配数据结构。

### 合格信号

逐样本配对，重复运行估随机性，报告区间和有效样本；不能从 3 个百分点直接宣称稳定提升。

### 优秀信号

预设最小实际差异与功效，分层/层级处理稀有风险，对多版本多指标校正，并将证据不足转为灰度或补采样。

### 风险信号

p<0.05 即上线；忽略配对；反复抽样直到显著；高风险一例改善外推全部场景。

### 追问链

先追问总体不显著但高风险显著；再追问样本不能增加；最后追问区间跨零但业务上限风险可接受。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0040/0043 只支持指标评测相关性，统计判断题直接频率证据不足，故标 C；0056 核验评测应与目标和不确定性结合。

## Q-K13-011：回归失败如何从样本分桶到根因验证？

### 逐题分类元数据
question_id: Q-K13-011
roles: [评测, 应用开发, 算法]
primary_domain: K13-数据评测与实验
related_domains: [K04-Agent系统架构, K06-知识与RAG工程]
question_type: 排障
difficulty: H
frequency: C
competencies: [分析, 诊断, 优化]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K13-011
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0041, SRC-INTERVIEW-0043, SRC-INTERVIEW-0057]

### 场景与约束

模型升级后总分下降 2%，失败分散在中文长问、工具参数和旧知识；团队准备同时改 Prompt、embedding 和重试策略。

### 问题

请设计错误分类、样本聚类、轨迹对比、反事实实验、根因假设和修复验证，决定两天内先处理什么。

### 考察意图与考察点

考察从相关分桶走向可证伪根因，避免多改动后无法归因。

### 合格信号

逐样本比较版本，按失败阶段和严重度分桶，检查数据/配置/轨迹差异，一次只验证一个主要假设。

### 优秀信号

用 oracle tool/context、旧组件替换和最小复现定位责任，计算影响面与修复收益，新增回归样本并验证无邻近退化。

### 风险信号

只看 dashboard 平均；根据关键词猜根因；同时调所有组件；成功样本不检查潜在副作用。

### 追问链

先追问失败类别重叠；再追问日志采样缺关键轨迹；最后追问修复提高总分却增加成本。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0040/0041/0043 支持项目评测与排障相关性，但等价误差分析题簇不足两个，故标 C；0057 核验轨迹失败分析。

## Q-K13-012：评测资产怎样版本化并防止被团队“刷分”？

### 逐题分类元数据
question_id: Q-K13-012
roles: [评测, 平台, 架构]
primary_domain: K13-数据评测与实验
related_domains: [K14-安全权限与治理, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: C
competencies: [设计, 实现, 决策]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K13-012
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0056, SRC-INTERVIEW-0057, SRC-INTERVIEW-0058]

### 场景与约束

12 个团队共享评测平台，提示和数据已被开发者反复查看；有人删除失败样本、修改 grader 后不重跑基线，平台分数持续上涨但线上事故不降。

### 问题

请设计数据、运行配置、grader、结果、审批、访问、审计、隐藏集和淘汰规则，确保报告可复现且不被目标泄漏污染。

### 考察意图与考察点

考察评测治理和激励，识别技术版本化不足以阻止选择性报告与 test overfitting。

### 合格信号

资产不可变版本、运行 manifest、基线同步重跑、失败样本变更审批和完整审计；公开开发集与受控测试集分离。

### 优秀信号

轮换隐藏/新鲜集，最小权限访问与盲评，检测异常刷分和重复暴露，报告所有门禁、未决失败及数据局限。

### 风险信号

最新分数覆盖历史；团队可删失败；只保存聚合值；平台 owner 同时可改数据和批准发布。

### 追问链

先追问隐藏集也会被间接过拟合；再追问需共享失败样本帮助调试；最后追问合规要求删除某条测试数据。

### 关联知识与项目

关联 [[K13-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0040/0043 支持评测体系相关性，但治理题直接来源不足两个，故标 C；0056/0057/0058 核验持续评测、基准和治理边界。

## 本页复核说明

本批 K13 共 12 题：B 级 5 题、C 级 7 题、A/D 级 0 题。

## 相关页面

[[K13-领域地图]] · [[面试题来源台账-B-应用评测安全]] · [[题库说明与分类标准]]
