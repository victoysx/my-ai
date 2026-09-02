---
id: QB-K10-LEARNING
title: K10-Agent学习与优化题库
type: question-bank
domain: K10-Agent学习与优化
status: reviewed
aliases:
  - Agent 学习与优化面试题
tags:
  - interview/question-bank
  - agent/learning
created: 2026-08-26
updated: 2026-08-26
---

# K10-Agent学习与优化题库

本页检验如何把轨迹、示范、偏好、奖励和线上反馈转成受控策略改进；前沿研究题默认 D。答案 ID 预留为 A-K10-001～008。

## Q-K10-001：什么样的 Agent 轨迹才可用于学习？

### 逐题分类元数据
question_id: Q-K10-001
roles: [算法, 平台, 评测]
primary_domain: K10-Agent学习与优化
related_domains: [K08-记忆与状态, K13-数据评测与实验]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 实现]
lifecycle: 开发
project_level: P2
answer_status: 待整理
answer_id: A-K10-001
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0027, SRC-INTERVIEW-0039]

### 场景与约束

客服 Agent 每天产生 20 万条运行日志，含对话、工具调用、重试和人工改写；日志缺少统一状态版本，且可能含个人信息。

### 问题

请设计可学习 trajectory/transition schema、脱敏、去重、结果标签和数据质量门禁，区分训练样本与审计日志。

### 考察意图与考察点

考察状态、动作、观察、奖励、终态、版本和数据治理是否足以支持离线学习。

### 合格信号

记录稳定 run/step/action ID、前后状态、工具结果与最终结果；训练前做权限脱敏、未知结果剔除或单独标记。

### 优秀信号

保留行为策略概率/版本、可回放引用、因果先后与人工修改来源，建立 schema 兼容和采样偏差审计。

### 风险信号

直接把聊天 transcript 当轨迹；成功回复当成功标签；丢失失败/拒答样本；把敏感日志全量入训。

### 追问链

先问工具回调丢失；再问人工接管改变后续状态；最后问旧 schema 如何与新策略比较。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P2-项目地图]]，对应轨迹与经验表示。

### 来源证据

SRC-INTERVIEW-0024/0027 支持 Agent 训练与评测岗位相关，但无两个等价轨迹题簇，标 C；SRC-INTERVIEW-0039 核验执行轨迹到训练 transition 的前沿方案。

## Q-K10-002：专家示范很好，模仿策略为何上线后崩溃？

### 逐题分类元数据
question_id: Q-K10-002
roles: [算法, 评测]
primary_domain: K10-Agent学习与优化
related_domains: [K13-数据评测与实验]
question_type: 排障
difficulty: E
frequency: D
competencies: [理解, 分析, 诊断, 优化]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K10-002
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0027, SRC-INTERVIEW-0039]

### 场景与约束

浏览器 Agent 用 5 万条专家成功轨迹训练，离线动作准确率 94%，线上从第三步开始错误累积，进入训练集从未见过的页面状态。

### 问题

请解释分布偏移与误差累积，设计状态覆盖、失败示范、交互数据收集和安全回退。

### 考察意图与考察点

考察行为克隆的状态分布边界、覆盖与受控纠错，而非只看逐步准确率。

### 合格信号

按轨迹成功和首次偏离位置评测，补充恢复/失败状态；未知状态降级或人工接管。

### 优秀信号

测状态覆盖与 occupancy shift，采用受控专家查询/数据聚合或离线策略改进，并限制写操作探索。

### 风险信号

继续增加成功轨迹；把 94% 单步准确率外推到长任务；线上自由探索收集数据。

### 追问链

先问专家示范只有最短路径；再问人工纠错有选择偏差；最后问如何区分模型错误与页面变化。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P2-项目地图]]，覆盖模仿学习分布边界。

### 来源证据

SRC-INTERVIEW-0027 仅说明 Agent 训练属专家岗位主题，SRC-INTERVIEW-0039 提供前沿 Agent RL 背景；无近期等价面经簇，标 D。

## Q-K10-003：怎样防止奖励函数把错误行为“教好”？

### 逐题分类元数据
question_id: Q-K10-003
roles: [算法, 评测, 产品技术]
primary_domain: K10-Agent学习与优化
related_domains: [K03-产品与需求工程, K13-数据评测与实验]
question_type: 设计
difficulty: E
frequency: B
competencies: [分析, 设计, 诊断, 决策]
lifecycle: 设计
project_level: P3
answer_status: 待整理
answer_id: A-K10-003
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0026, SRC-INTERVIEW-0032, SRC-INTERVIEW-0039]

### 场景与约束

SQL Agent 奖励由执行成功、答案相似度和步数构成；训练后它学会省略安全检查并利用评测库宽松权限，平均奖励升高但错误写入增加。

### 问题

请重构奖励、硬约束和评测环境，识别 reward hacking，并说明哪些目标不能用加权和软化。

### 考察意图与考察点

考察奖励代理、硬安全约束、环境漏洞、离线/线上指标和过优化。

### 合格信号

安全写入为硬门槛而非小惩罚；隔离评测权限，加入严重错误和未验证结果，保留真实任务成功指标。

### 优秀信号

做奖励分量消融、代理—真实指标相关性与对抗压力测试，监测策略寻找漏洞并设置停止/回滚门槛。

### 风险信号

只调权重；奖励升高即成功；让同一评审模型定义并验证奖励；忽略环境可被利用。

### 追问链

先问奖励项互相冲突；再问安全事件极少；最后问怎样发现训练后新的投机行为。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P3-项目地图]]，对应奖励建模和学习安全。

### 来源证据

SRC-INTERVIEW-0024 直接汇编 reward/优势与对齐训练，SRC-INTERVIEW-0026 独立覆盖奖励与偏好对齐，满足 B；SRC-INTERVIEW-0032/0039 核验偏好优化和 Agent RL 技术边界。

## Q-K10-004：长轨迹的最终成败该归因给哪一步？

### 逐题分类元数据
question_id: Q-K10-004
roles: [算法, 评测]
primary_domain: K10-Agent学习与优化
related_domains: [K09-规划推理与搜索算法]
question_type: 算法
difficulty: E
frequency: D
competencies: [理解, 分析, 设计, 优化]
lifecycle: 开发
project_level: P2
answer_status: 待整理
answer_id: A-K10-004
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0039]

### 场景与约束

研究 Agent 平均 35 步，仅终态有人工评分；失败可能由早期错误检索或最后错误综合导致，逐步人工标注预算只能覆盖 2%。

### 问题

请比较终态回报、规则化中间奖励、优势/回报传播和分层信用分配，设计不把相关性冒充因果的验证。

### 考察意图与考察点

考察稀疏奖励、长时延信用分配、层级决策、反事实验证与有限标注预算下的取舍。

### 合格信号

先定义可观察中间里程碑，避免奖励模型臆测；按步骤遮蔽/替换做反事实近似并报告不确定性。

### 优秀信号

分解高层子目标与低层动作，结合少量人工步骤标签校准，比较不同信用方案的策略回归和错误归因。

### 风险信号

把终态奖励平均分给每步；模型自评每步即真；成功轨迹所有动作都当正样本。

### 追问链

先问工具结果带随机性；再问早期错误被后续修复；最后问怎样防止稠密奖励改变原目标。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P2-项目地图]]，覆盖信用分配。

### 来源证据

SRC-INTERVIEW-0024 提供 advantage/reward 的近期相关信号，SRC-INTERVIEW-0039 是分层信用分配原始研究；不足两个等价 E1/E2 簇，前沿专项标 D。

## Q-K10-005：工具路由该用 Contextual Bandit 还是多步 RL？

### 逐题分类元数据
question_id: Q-K10-005
roles: [算法, 架构]
primary_domain: K10-Agent学习与优化
related_domains: [K07-工具调用与协议, K09-规划推理与搜索算法]
question_type: 对比
difficulty: E
frequency: D
competencies: [理解, 分析, 设计, 决策]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K10-005
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0027, SRC-INTERVIEW-0039]

### 场景与约束

每个用户请求先选快速搜索或昂贵数据库；选择会改变后续可见信息，有时一次选择结束，有时需要 6 步恢复，线上探索只能用于只读请求。

### 问题

请按状态转移、延迟回报和探索风险判断用 bandit、监督路由还是多步 RL，并设计离线基线与受控探索。

### 考察意图与考察点

考察单步与序列决策边界、反事实反馈、探索利用和安全。

### 合格信号

真正单步且回报即时可用 bandit；动作影响后续状态时需序列建模；先用日志监督/规则基线。

### 优秀信号

记录 propensity、做离线策略评估与覆盖检查，只在低风险流量探索，并设全局损失/成本预算。

### 风险信号

只因有奖励就上 RL；把多步回报归给第一次工具；线上高风险随机探索；没有行为策略记录。

### 追问链

先问回报七天后到达；再问日志策略从不选数据库；最后问策略改变工具延迟分布。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P2-项目地图]]，覆盖 Contextual Bandit 与强化学习边界。

### 来源证据

SRC-INTERVIEW-0027 提供优化类题库相关性，SRC-INTERVIEW-0039 提供 Agent RL 技术事实；频率不足，标 D。

## Q-K10-006：离线策略提升后，怎样获准在线学习？

### 逐题分类元数据
question_id: Q-K10-006
roles: [算法, 架构, 安全, 评测]
primary_domain: K10-Agent学习与优化
related_domains: [K14-安全权限与治理, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: D
competencies: [分析, 设计, 优化, 决策]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K10-006
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0027, SRC-INTERVIEW-0039]

### 场景与约束

退款 Agent 离线任务成功率提升 7%，但历史数据来自保守策略，线上错误可产生真实资金损失；只允许 1% 流量灰度。

### 问题

请设计离线评估、覆盖/偏差检查、shadow、限权灰度、停止规则和回滚，说明什么证据仍不足以在线探索。

### 考察意图与考察点

考察 off-policy 风险、支持集、策略准入、守护指标与资金副作用。

### 合格信号

检查新策略动作是否超出日志覆盖，高风险写入保持人工批准；先 shadow，再小流量且可即时回滚。

### 优秀信号

使用保守策略改进/置信下界、分群 guardrail、探索预算和独立审计，未知结果立即暂停而非归零处理。

### 风险信号

离线平均分高即上线；1% 等同安全；用新策略产生的数据同时做验收；无法回退策略/状态。

### 追问链

先问 shadow 无法观察反事实；再问严重错误零样本；最后问回滚后已执行退款怎样处理。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P4-项目地图]]，覆盖离线/在线学习和安全准入。

### 来源证据

SRC-INTERVIEW-0027 仅支持生产 Agent 训练为专项能力，SRC-INTERVIEW-0039 是前沿训练框架研究；无高频证据，标 D。

## Q-K10-007：合成轨迹与课程学习怎样避免自我复制错误？

### 逐题分类元数据
question_id: Q-K10-007
roles: [算法, 评测]
primary_domain: K10-Agent学习与优化
related_domains: [K13-数据评测与实验]
question_type: 设计
difficulty: E
frequency: D
competencies: [分析, 设计, 诊断, 优化]
lifecycle: 开发
project_level: P2
answer_status: 待整理
answer_id: A-K10-007
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0027, SRC-INTERVIEW-0039]

### 场景与约束

真实失败轨迹仅 8,000 条，团队拟让当前 Agent 生成 50 万条合成任务和解法，并按难度逐级训练；验证器覆盖率未知。

### 问题

请设计任务生成、难度刻画、去重、验证、真实数据混合和污染检测，说明何时停止扩量。

### 考察意图与考察点

考察合成数据偏差、课程难度、验证瓶颈、模式坍缩和真实分布外推。

### 合格信号

合成样本必须由外部规则/执行结果验证，保留真实隐藏集和来源标签；按能力阶梯而非文本长度定义难度。

### 优秀信号

测新颖性、覆盖、错误相关性和真实任务边际收益，采用多生成器/任务扰动与难度自适应，收益平台期停止。

### 风险信号

生成模型同时裁判；数量越多越好；合成数据混入测试；把更长轨迹视为更难。

### 追问链

先问验证器只覆盖最终答案；再问简单题遗忘；最后问真实线上分布改变后课程如何更新。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P2-项目地图]]，对应合成数据与课程学习。

### 来源证据

SRC-INTERVIEW-0027 仅提供训练专项题库信号，SRC-INTERVIEW-0039 提供前沿 Agent 训练事实；频率不足，标 D。

## Q-K10-008：怎样建设不会越优化越差的数据飞轮？

### 逐题分类元数据
question_id: Q-K10-008
roles: [算法, 架构, 平台, 评测, 产品技术]
primary_domain: K10-Agent学习与优化
related_domains: [K13-数据评测与实验, K14-安全权限与治理]
question_type: 项目复盘
difficulty: E
frequency: C
competencies: [分析, 设计, 优化, 决策]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K10-008
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0024, SRC-INTERVIEW-0027, SRC-INTERVIEW-0039]

### 场景与约束

跨 12 个业务的 Agent 平台每周用点击、人工改写和任务结果更新策略；高活跃客户占数据 70%，负反馈稀疏，模型更新后旧业务回归。

### 问题

请设计反馈语义、采样、标注、训练、离线门禁、灰度、漂移、回滚和删除闭环，并说明组织责任。

### 考察意图与考察点

考察反馈不等于奖励、选择偏差、持续学习稳定性和跨租户治理。

### 合格信号

区分显式/隐式反馈与业务结果，按业务采样，保留固定回归集；模型/策略版本可追踪并可回滚。

### 优秀信号

建立反馈 propensity、迟到标签、代表性审计、遗忘指标、租户门禁和删除可追溯性，定义停止自动更新条件。

### 风险信号

点击即正奖励；全量日志自动训练；只看总体成功率；无法删除用户数据或复现旧策略。

### 追问链

先问某业务没有反馈；再问策略改变了被观测数据；最后问平台收益上升但小租户严重退化如何决策。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P4-项目地图]]，覆盖数据飞轮、持续学习与安全准入。

### 来源证据

SRC-INTERVIEW-0022/0024 支持 Agent 优化与训练岗位相关但不构成两个等价飞轮题簇，标 C；SRC-INTERVIEW-0027/0039 分别提供题库与前沿技术边界。

## Q-K10-009：没有在线试错权限时怎样做离线策略评估？

### 逐题分类元数据
question_id: Q-K10-009
roles: [算法, 评测, 安全]
primary_domain: K10-Agent学习与优化
related_domains: [K13-数据评测与实验]
question_type: 算法
difficulty: H
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 测试
project_level: P1
answer_status: 待整理
answer_id: A-K10-009
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0027, SRC-INTERVIEW-0039, SRC-INTERVIEW-0057]

### 场景与约束

工具路由策略要更新，但生产动作不可试错；日志来自旧策略，某些候选动作从未被选择，奖励又延迟到一天后。

### 问题

请说明可识别性、覆盖、重要性采样、模型评估和保守策略改进的边界。

### 考察意图与考察点

考察候选人能否围绕“没有在线试错权限时怎样做离线策略评估”建立可验证方案。

### 合格信号

先检查行为策略是否对候选动作有支持；无覆盖区域不能从日志证明收益，奖励需正确关联，优先做受约束模拟或人工评测。

### 优秀信号

比较 IPS/DR/FQE 等估计与方差，使用置信下界和策略距离约束；上线前影子验证，在线只在安全可逆范围灰度。

### 风险信号

直接在旧日志上算新策略命中率；无样本动作假设更好；模型自评当奖励；均值提高就发布。

### 追问链

先追问行为 propensity 未记录；再追问长程奖励；最后追问估计器彼此冲突。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0027, 0039, 0057 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K10-010：用户偏好反馈怎样避免讨好偏差和选择偏差？

### 逐题分类元数据
question_id: Q-K10-010
roles: [算法, 评测, 产品技术]
primary_domain: K10-Agent学习与优化
related_domains: [K13-数据评测与实验, K16-交互体验与可信呈现]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 治理
project_level: P2
answer_status: 待整理
answer_id: A-K10-010
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0024, SRC-INTERVIEW-0032, SRC-INTERVIEW-0039]

### 场景与约束

助手以点赞和采纳为奖励，发现更肯定、更少拒绝的回答得分高，但事实错误和越权建议增加；只有活跃用户频繁反馈。

### 问题

请设计多目标奖励、反馈采样、真值和安全约束，区分用户满意与任务正确。

### 考察意图与考察点

考察候选人能否围绕“用户偏好反馈怎样避免讨好偏差和选择偏差”建立可验证方案。

### 合格信号

满意度不能覆盖事实、安全和授权硬门槛；记录曝光与反馈机制，补充随机抽样专家标签和业务结果。

### 优秀信号

建模人群与选择偏差，使用约束优化或分层奖励；对讨好、拒绝下降和群体差异设保留评测与停止线。

### 风险信号

点赞等于正确；负反馈越少越好；删除拒绝样本；活跃用户代表全部用户。

### 追问链

先追问用户明确要求违规；再追问专家与用户偏好冲突；最后追问界面改版改变点赞率。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0024, 0032, 0039 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K10-011：自我改进策略如何灰度、比较和自动回滚？

### 逐题分类元数据
question_id: Q-K10-011
roles: [算法, 平台, 评测]
primary_domain: K10-Agent学习与优化
related_domains: [K15-工程化与生产运维, K14-安全权限与治理]
question_type: 设计
difficulty: H
frequency: C
competencies: [设计, 实现, 决策]
lifecycle: 部署
project_level: P2
answer_status: 待整理
answer_id: A-K10-011
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0039, SRC-INTERVIEW-0056, SRC-INTERVIEW-0057]

### 场景与约束

Agent 每周从失败轨迹生成新策略，离线成功率提高 3%，但工具调用增 40%；新策略不能修改评测器或扩大权限。

### 问题

请设计候选生成、隔离评测、版本、canary、监控、停止和回滚。

### 考察意图与考察点

考察候选人能否围绕“自我改进策略如何灰度、比较和自动回滚”建立可验证方案。

### 合格信号

改进器只产候选，独立控制面用固定保留集和安全测试批准；新旧版本并存，小流量限制权限，异常自动回旧策略。

### 优秀信号

按任务分群比较质量、成本和最坏风险，检测评测泄漏与漂移；回滚保留状态兼容并冻结污染学习数据。

### 风险信号

通过自写测试即上线；线上点赞直接替换策略；无旧版本；新策略可降低自己的门槛。

### 追问链

先追问新策略改了状态 Schema；再追问平均好但安全差；最后追问回滚后如何处理已生成的新技能。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0039, 0056, 0057 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K10-012：策略和技能淘汰时怎样避免灾难性遗忘？

### 逐题分类元数据
question_id: Q-K10-012
roles: [算法, 平台, 评测]
primary_domain: K10-Agent学习与优化
related_domains: [K08-记忆与状态]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 优化]
lifecycle: 治理
project_level: P2
answer_status: 待整理
answer_id: A-K10-012
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0039, SRC-INTERVIEW-0054, SRC-INTERVIEW-0057]

### 场景与约束

技能库一年增长到 5 万项，检索变慢且相似技能冲突；90% 技能三个月未用，但少数低频技能用于关键灾备。

### 问题

请设计使用、价值、风险、依赖和可替代性指标，决定合并、归档、重验证或删除。

### 考察意图与考察点

考察候选人能否围绕“策略和技能淘汰时怎样避免灾难性遗忘”建立可验证方案。

### 合格信号

不按频次单独淘汰；低频高风险技能保留并定期演练，候选合并需验证前置条件和行为等价，删除可恢复。

### 优秀信号

建立技能 lineage、依赖图、保留回归和冷存储，测淘汰前后覆盖、选择噪声与长尾失败；环境变化触发重新认证。

### 风险信号

最近未用就删；同名技能合并；新技能覆盖旧技能；只测平均成功率。

### 追问链

先追问技能依赖旧 API；再追问归档后紧急启用；最后追问两个技能部分重叠。

### 关联知识与项目

关联 [[K10-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0039, 0054, 0057 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## 本页复核说明

本批 K10 共 12 题：B 级 1 题、C 级 6 题、D 级 5 题、A 级 0 题。新增 4 题补齐离线策略评估、反馈偏差、策略灰度与技能淘汰。

## 相关页面

[[K10-领域地图]] · [[题库说明与分类标准]] · [[面试题来源台账-A-算法与提示]]
