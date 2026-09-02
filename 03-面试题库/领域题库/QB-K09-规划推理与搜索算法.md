---
id: QB-K09-PLANNING
title: K09-规划推理与搜索算法题库
type: question-bank
domain: K09-规划推理与搜索算法
status: reviewed
aliases:
  - 规划推理与搜索面试题
tags:
  - interview/question-bank
  - agent/planning
created: 2026-08-26
updated: 2026-08-26
---

# K09-规划推理与搜索算法题库

本页检验候选人能否在依赖、预算、动态反馈和验证约束下选择规划/搜索方法。答案 ID 预留为 A-K09-001～010。

## Q-K09-001：怎样把开放目标分解成可验证任务图？

### 逐题分类元数据
question_id: Q-K09-001
roles: [应用开发, 算法, 架构]
primary_domain: K09-规划推理与搜索算法
related_domains: [K03-产品与需求工程, K04-Agent系统架构]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K09-001
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0027, SRC-INTERVIEW-0015]

### 场景与约束

采购 Agent 要在 30 分钟内“找到合规且总成本最低的三家供应商”，需要并行查价格、资质和交期，部分结果 10 分钟后过期。

### 问题

请定义目标、硬约束、子目标、依赖、并行汇合、完成证据和失败终态，并说明哪些内容不应交给模型临场决定。

### 考察意图与考察点

考察问题表示、任务分解、依赖图、证据条件和责任边界。

### 合格信号

每个子任务有输入输出与验收，合规为硬约束，价格/交期有新鲜度；并行结果汇合后再比较。

### 优秀信号

给出 DAG 版本、关键路径、证据 TTL、未知状态与人工升级，并用单 Agent 基线验证分解收益。

### 风险信号

只生成自然语言清单；无依赖/完成条件；把“最低成本”与合规混成单一模型分数。

### 追问链

先问一个资质服务超时；再问价格更新使旧比较失效；最后问任务图何时重建而非局部修补。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P2-项目地图]]，对应问题表示与依赖图。

### 来源证据

SRC-INTERVIEW-0022/0027 支持规划模式相关性，但非两个等价任务图题簇，标 C；SRC-INTERVIEW-0015 提供推理—行动背景。

## Q-K09-002：CoT 数据“答案对”为什么仍不可学？

### 逐题分类元数据
question_id: Q-K09-002
roles: [算法, 评测]
primary_domain: K09-规划推理与搜索算法
related_domains: [K01-大模型原理, K10-Agent学习与优化]
question_type: 排障
difficulty: E
frequency: B
competencies: [理解, 分析, 诊断, 优化]
lifecycle: 开发
project_level: P1
answer_status: 待整理
answer_id: A-K09-002
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0021, SRC-INTERVIEW-0024, SRC-INTERVIEW-0035]

### 场景与约束

团队筛出 50 万条最终答案正确的 CoT，用于数学模型 SFT 后简单题提升、复杂题下降；轨迹含跳步、循环和与答案矛盾的中间式。

### 问题

请定义轨迹质量、验证和筛选流程，说明为何只验最终答案会引入坏监督，以及如何做消融。

### 考察意图与考察点

考察推理轨迹与结果、过程可验证性、伪相关模式和数据筛选。

### 合格信号

验证中间状态/约束、去除矛盾与泄漏，保留 final-only 基线并按难度分群评测。

### 优秀信号

区分可验证步骤与自由文本，采用多验证器/程序执行，测过程正确率、长度偏差和跨模板泛化。

### 风险信号

答案对就全收；越长越好；用生成模型自评自身轨迹；训练集与评测题同源。

### 追问链

先问中间推理不可观测；再问短正确轨迹与长解释如何取舍；最后问过程过滤降低多样性怎么办。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P1-项目地图]]，覆盖 CoT 与验证边界。

### 来源证据

SRC-INTERVIEW-0021 直接出现 CoT/ToT，SRC-INTERVIEW-0024 独立明确 CoT 数据构建筛选，满足 B；SRC-INTERVIEW-0035 核验原始 CoT 实验范围。

## Q-K09-003：Self-Consistency 何时只是“多人一起错”？

### 逐题分类元数据
question_id: Q-K09-003
roles: [算法, 应用开发, 评测]
primary_domain: K09-规划推理与搜索算法
related_domains: [K13-数据评测与实验]
question_type: 设计
difficulty: H
frequency: C
competencies: [理解, 分析, 设计, 优化]
lifecycle: 测试
project_level: P1
answer_status: 待整理
answer_id: A-K09-003
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0027, SRC-INTERVIEW-0036]

### 场景与约束

财务推理题可采样 10 条路径，但单题预算 0.15 元；开放金额答案存在格式差异，模型对同一错误假设高度相关。

### 问题

请设计路径多样性、答案归一化、聚合、置信和停止规则，并说明何时应改用外部验证器。

### 考察意图与考察点

考察多样本聚合、相关错误识别、开放答案归一化、置信校准与成本收益权衡。

### 合格信号

先规范最终答案，避免把文本差异当不同结论；比较单样本与多样本准确率/成本，一致不等于正确。

### 优秀信号

按路径相似度估有效样本量，采用序贯停止与校准，无法客观聚合时调用规则或人工验证。

### 风险信号

多数票即真；固定采样 10 次不看预算；把同模板轻微改写当独立路径。

### 追问链

先问答案不是唯一；再问 6:4 但少数有外部证据；最后问温度提高多样性同时降低质量。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P1-项目地图]]，对应 Self-Consistency 与验证。

### 来源证据

SRC-INTERVIEW-0027 仅提供近期题库覆盖，SRC-INTERVIEW-0036 核验原始方法；没有两个近期等价簇，标 C。

## Q-K09-004：ReAct 何时优于先规划后执行？

### 逐题分类元数据
question_id: Q-K09-004
roles: [应用开发, 算法, 架构]
primary_domain: K09-规划推理与搜索算法
related_domains: [K04-Agent系统架构]
question_type: 对比
difficulty: H
frequency: B
competencies: [理解, 分析, 设计, 决策]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K09-004
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0027, SRC-INTERVIEW-0015]

### 场景与约束

研究 Agent 需在 8 分钟内完成检索和证据核对；搜索结果高度动态，最多 12 步，昂贵模型只能调用三次。

### 问题

请比较交错观察行动与显式计划执行，给出任务信号、模型分工、切换条件和验证节点。

### 考察意图与考察点

考察环境不确定性、计划稳定性、反馈频率、成本与重规划。

### 合格信号

短反馈/高不确定步骤可交错行动，长依赖任务保留计划；两者都有预算和完成证据。

### 优秀信号

定义计划版本、当前步最小上下文、重规划原因码与昂贵模型预算，做同模型同任务对照。

### 风险信号

只复述概念；计划生成后执行到底；失败全靠“反思重试”；无工具权限边界。

### 追问链

先问第四步证据使第一步失效；再问搜索服务抖动；最后问怎样公平比较两种范式。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P2-项目地图]]，覆盖 ReAct 与 Plan-and-Execute 选型。

### 来源证据

SRC-INTERVIEW-0022 直接询问 ReAct/Plan，SRC-INTERVIEW-0027 独立覆盖 Agent 规划范式，满足 B；SRC-INTERVIEW-0015 核验 ReAct 原始机制。

## Q-K09-005：计划执行到一半，何时局部修补、何时全量重规划？

### 逐题分类元数据
question_id: Q-K09-005
roles: [应用开发, 架构, 平台]
primary_domain: K09-规划推理与搜索算法
related_domains: [K04-Agent系统架构, K07-工具调用与协议]
question_type: 场景
difficulty: E
frequency: B
competencies: [分析, 设计, 诊断, 决策]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K09-005
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0027, SRC-INTERVIEW-0015]

### 场景与约束

部署 Agent 已完成数据库备份，发现目标集群版本不兼容；部分动作不可逆，维护窗口剩 18 分钟，旧计划有 14 步。

### 问题

请定义计划有效性检查、受影响依赖、局部修补/全量重规划条件，以及已执行副作用怎样进入新计划。

### 考察意图与考察点

考察动态重规划、不可逆动作、状态重建和截止时间决策。

### 合格信号

冻结新动作，读取权威执行状态；只对受影响子图修补，目标/硬约束变化才全量重规划。

### 优秀信号

使用动作账本、计划版本、影响闭包、补偿可行性与剩余时限预算，无法安全完成则回退/人工接管。

### 风险信号

让模型重写完整计划却忽略已执行步骤；重放备份；把工具报错自动视为未执行。

### 追问链

先问备份回调丢失；再问修补路径更快但未演练；最后问维护窗口结束时怎样形成安全终态。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P3-项目地图]]，主责动态重规划，不展开工具协议。

### 来源证据

SRC-INTERVIEW-0022 的路径震荡/ReAct-Plan 与 SRC-INTERVIEW-0027 的计划失败恢复为两个独立 E1/E2 簇，支持 B；SRC-INTERVIEW-0015 提供交错观察行动的原始背景。

## Q-K09-006：ToT 的分支、评分和回溯怎样受预算约束？

### 逐题分类元数据
question_id: Q-K09-006
roles: [算法, 应用开发, 评测]
primary_domain: K09-规划推理与搜索算法
related_domains: [K01-大模型原理]
question_type: 算法
difficulty: E
frequency: B
competencies: [理解, 分析, 设计, 优化]
lifecycle: 设计
project_level: P2
answer_status: 已复核
answer_id: A-K09-006
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0021, SRC-INTERVIEW-0027, SRC-INTERVIEW-0038]

### 场景与约束

排产问题每步平均 8 个候选、深度 12，模型评估一次 0.02 元；答案可由约束求解器验证，但完整枚举超预算。

### 问题

请定义 thought/state、扩展、评价、保留、回溯和停止，比较 beam 与深度/广度搜索并给出预算分配。

### 考察意图与考察点

考察搜索状态、分支因子、启发式偏差、验证器和质量成本。

### 合格信号

状态可去重，硬约束先剪枝，限制宽/深/总调用；最终候选用外部求解器验证。

### 优秀信号

估算搜索量，采用分阶段便宜评分+昂贵验证、回溯原因码和 anytime 输出，与单路径基线比较净收益。

### 风险信号

把自然语言段落直接当状态无去重；模型自评分即真；只增加分支；无停止预算。

### 追问链

先问评分器偏爱长路径；再问两个分支到达同一状态；最后问预算减半怎样降级。

### 关联知识与项目

关联 [[K09-领域地图]]、[[K09-C07-章节导读|Tree of Thoughts]]、[[K09-C12-章节导读|预算感知规划]]、[[A-K09-006-ToT分支评分回溯与预算|已复核深度答案]]、[[高频问答]]、[[P2-DR-性能成本与容量]] 与 [[P2-项目地图]]。

### 来源证据

SRC-INTERVIEW-0021 直接出现 ToT/GoT，SRC-INTERVIEW-0027 独立覆盖搜索与推理题，满足 B；SRC-INTERVIEW-0038 核验 ToT 原始框架和实验边界。

## Q-K09-007：验证器如何避免与生成器同错？

### 逐题分类元数据
question_id: Q-K09-007
roles: [算法, 评测, 应用开发]
primary_domain: K09-规划推理与搜索算法
related_domains: [K13-数据评测与实验]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 诊断, 决策]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K09-007
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0027, SRC-INTERVIEW-0036, SRC-INTERVIEW-0038]

### 场景与约束

代码规划器与评审器使用同一模型，离线通过率 92%，真实测试只有 68%；两者常共同相信不存在的 API。

### 问题

请设计分层验证器、独立性测试、误报/漏报评测和验证失败后的动作。

### 考察意图与考察点

考察外部真值、同源错误、过程/结果验证和纠错闭环。

### 合格信号

优先使用编译、测试、schema 和规则；模型评审仅补充，并单独测验证器混淆矩阵。

### 优秀信号

按错误类型路由验证器，构造生成器与评审器对抗集，校准升级阈值并防止验证重试循环。

### 风险信号

第二次问同一模型即独立；验证失败自动重生成；只报告通过率不看错误相关性。

### 追问链

先问测试本身不稳定；再问没有可执行 oracle；最后问验证器升级后历史分数如何比较。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P2-项目地图]]，对应反思与验证器。

### 来源证据

SRC-INTERVIEW-0027 只提供验证题库相关性，SRC-INTERVIEW-0036/0038 核验多路径与自评方法边界；频率证据不足，标 C。

## Q-K09-008：怎样让规划器理解 token、时间与工具成本？

### 逐题分类元数据
question_id: Q-K09-008
roles: [算法, 架构, 平台]
primary_domain: K09-规划推理与搜索算法
related_domains: [K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 优化, 决策]
lifecycle: 设计
project_level: P3
answer_status: 待整理
answer_id: A-K09-008
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0027, SRC-INTERVIEW-0038]

### 场景与约束

尽调 Agent 需在 15 分钟和 3 元内给出可核验证据；搜索便宜但噪声大，数据库查询昂贵且可靠，人工接管平均等待 20 分钟。

### 问题

请定义多维预算、行动价值、剩余时限和降级策略，说明如何避免规划器用完预算才发现无法验证。

### 考察意图与考察点

考察预算感知规划、价值/成本估计、截止时间传播和 anytime 行为。

### 合格信号

为每步估成本/时延和验证需求，预留终验预算；低价值分支剪枝，预算不足返回明确不完整。

### 优秀信号

在线更新估计、计算信息价值与成功概率，设计软硬预算和资源保留，并用单位成功成本评测。

### 风险信号

只限制最大步数；成本超限后再总结；把人工当零成本即时工具；没有部分结果语义。

### 追问链

先问数据库延迟突然翻倍；再问证据只差最后一步；最后问不同客户愿付成本不同如何治理。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P3-项目地图]]，覆盖预算感知规划。

### 来源证据

SRC-INTERVIEW-0022/0027 支持 Agent 优化和成本系统设计相关，但非两个等价规划题簇，标 C；SRC-INTERVIEW-0038 核验搜索需显式评价/停止。

## Q-K09-009：路径震荡如何检测并安全重规划？

### 逐题分类元数据
question_id: Q-K09-009
roles: [应用开发, 算法, 平台]
primary_domain: K09-规划推理与搜索算法
related_domains: [K04-Agent系统架构]
question_type: 排障
difficulty: H
frequency: C
competencies: [分析, 设计, 诊断, 优化]
lifecycle: 运行
project_level: P2
answer_status: 待整理
answer_id: A-K09-009
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0027, SRC-INTERVIEW-0015]

### 场景与约束

编码 Agent 在“改实现—测试失败—恢复旧实现—再次改回”之间震荡，30 分钟耗尽且没有新证据；同一文件存在用户未提交改动。

### 问题

请定义状态/动作指纹、进展函数、循环阈值和重规划输入，并说明如何保护用户改动。

### 考察意图与考察点

考察近似循环检测、进展度量、失败证据保留、重规划触发条件和不可覆盖状态保护。

### 合格信号

检测重复状态—动作对和测试无变化；达到阈值停止写入，保留 diff 与失败证据再重规划。

### 优秀信号

区分周期、近似循环与合理迭代，记录假设/实验结果，强制新计划引入新证据或升级人工。

### 风险信号

只加轮数；让模型“更认真反思”；覆盖用户改动；相同动作无限重试。

### 追问链

先问每次 diff 不同但测试错误相同；再问工具输出不稳定；最后问如何验证循环检测不会过早停止难题。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P2-项目地图]]，覆盖终止策略和动态重规划。

### 来源证据

SRC-INTERVIEW-0022 直接出现路径震荡，SRC-INTERVIEW-0027 为独立题库簇但缺第二个直接近期面经，标 C；SRC-INTERVIEW-0015 核验观察反馈进入下一步的机制背景。

## Q-K09-010：什么时候计划已经“足够好”而应停止搜索？

### 逐题分类元数据
question_id: Q-K09-010
roles: [算法, 架构, 产品技术]
primary_domain: K09-规划推理与搜索算法
related_domains: [K03-产品与需求工程]
question_type: 算法
difficulty: E
frequency: C
competencies: [分析, 优化, 决策]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K09-010
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0027, SRC-INTERVIEW-0036, SRC-INTERVIEW-0038]

### 场景与约束

营销排期搜索可持续找到稍好方案，但每分钟调用成本 5 元，提升从最初 8% 降到每轮不足 0.1%；硬约束已满足，最终需人工批准。

### 问题

请定义完成、边际收益、置信、预算和人工决策共同组成的停止规则，并说明如何评测过早/过晚停止。

### 考察意图与考察点

考察终止不是固定轮数，而是可行性、收益、不确定性和机会成本决策。

### 合格信号

硬约束满足后跟踪最近若干轮增益与剩余预算；达到阈值输出当前最优及未探索风险。

### 优秀信号

采用 sequential/anytime 评测、保留 incumbent 与上界估计，按业务价值设置差异化停止并校准人工接受率。

### 风险信号

一直搜到预算耗尽；第一条可行方案即停止；用模型自信代替收益上界；不保留当前最优。

### 追问链

先问评分器有噪声；再问人工等待成本；最后问季节变化后停止阈值如何重估。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P3-项目地图]]，覆盖终止策略和预算搜索。

### 来源证据

SRC-INTERVIEW-0027 只支持规划评测相关性，SRC-INTERVIEW-0036/0038 核验多路径采样与树搜索需要聚合/停止；面试频率不足，标 C。

## Q-K09-011：部分可观测时，规划器怎样为获取信息安排动作？

### 逐题分类元数据
question_id: Q-K09-011
roles: [算法, 应用开发, 架构]
primary_domain: K09-规划推理与搜索算法
related_domains: [K02-Agent基础原理]
question_type: 算法
difficulty: H
frequency: C
competencies: [理解, 设计, 优化]
lifecycle: 运行
project_level: P1
answer_status: 待整理
answer_id: A-K09-011
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0015, SRC-INTERVIEW-0027, SRC-INTERVIEW-0038]

### 场景与约束

故障诊断有 6 个假设，读取日志便宜但区分度低，执行探针更有信息却需 30 秒并可能扰动系统。

### 问题

请把 belief、信息动作、任务动作、成本和风险纳入规划，选择下一步并定义停止。

### 考察意图与考察点

考察候选人能否围绕“部分可观测时，规划器怎样为获取信息安排动作”建立可验证方案。

### 合格信号

状态包含对假设的不确定性；比较信息动作的预期区分度与成本，先选可逆低风险观测，证据足够后才执行修复。

### 优秀信号

使用近似 POMDP、价值信息或主动感知，校准观测可靠性并限制探测预算；记录为何不再查询。

### 风险信号

把未知状态填默认值；只规划最终修复；无限查日志；高置信模型直接执行。

### 追问链

先追问观测会改变系统；再追问所有探针相关；最后追问新假设中途出现。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0015, 0027, 0038 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K09-012：A*、Beam Search 与采样搜索如何按启发式和预算选择？

### 逐题分类元数据
question_id: Q-K09-012
roles: [算法, 架构, 评测]
primary_domain: K09-规划推理与搜索算法
related_domains: [K00-基础理论]
question_type: 对比
difficulty: H
frequency: C
competencies: [理解, 分析, 决策]
lifecycle: 设计
project_level: P0
answer_status: 待整理
answer_id: A-K09-012
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0026, SRC-INTERVIEW-0027, SRC-INTERVIEW-0038]

### 场景与约束

代码修复 Agent 分支因子约 20、深度 8，验证一次需 5 秒；启发式由模型打分且可能过度自信，总预算 3 分钟。

### 问题

请比较三类搜索的完备性、内存、启发式要求和 anytime 行为，给出组合策略。

### 考察意图与考察点

考察候选人能否围绕“A*、Beam Search 与采样搜索如何按启发式和预算选择”建立可验证方案。

### 合格信号

启发式可采纳且状态图可控时 A* 有界；Beam 控内存但会剪真解；采样适合不规则空间，必须配验证和预算。

### 优秀信号

设计分阶段宽度、去重、回溯和验证缓存，报告找到质量随时间曲线；启发式失真时增加多样性或切换策略。

### 风险信号

名称匹配算法；模型分最高即最优；Beam 越宽越好；不记录搜索失败原因。

### 追问链

先追问启发式不可采纳；再追问状态无法精确去重；最后追问预算只剩 20 秒。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P0-项目地图]]。

### 来源证据

0026, 0027, 0038 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K09-013：硬约束、软目标和资源预算如何进入计划搜索？

### 逐题分类元数据
question_id: Q-K09-013
roles: [算法, 架构, 产品技术]
primary_domain: K09-规划推理与搜索算法
related_domains: [K03-产品与需求工程, K14-安全权限与治理]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 设计
project_level: P2
answer_status: 待整理
answer_id: A-K09-013
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0008, SRC-INTERVIEW-0022, SRC-INTERVIEW-0038]

### 场景与约束

差旅行程必须满足签证和会议时间，偏好少转机，预算 1 万元且规划最多调用 15 次工具。

### 问题

请形式化状态、动作、硬约束、软目标、成本和不可行证明，说明搜索与验证如何分工。

### 考察意图与考察点

考察候选人能否围绕“硬约束、软目标和资源预算如何进入计划搜索”建立可验证方案。

### 合格信号

硬约束在生成和验证中都不可违反，软目标形成可解释的多目标代价；资源预算是搜索状态的一部分。

### 优秀信号

使用约束传播、拉格朗日或分层优化，给出可行性优先和 Pareto；不可行时返回最小冲突集而非编造计划。

### 风险信号

所有条件写在 Prompt；违反硬约束后扣分；超预算继续搜索；无解时删除约束。

### 追问链

先追问两个硬约束冲突；再追问价格动态变化；最后追问用户愿放宽哪项软目标。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0008, 0022, 0038 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K09-014：有截止时间和依赖关系的计划失败后怎样局部修复？

### 逐题分类元数据
question_id: Q-K09-014
roles: [算法, 应用开发, 平台]
primary_domain: K09-规划推理与搜索算法
related_domains: [K04-Agent系统架构]
question_type: 算法
difficulty: H
frequency: C
competencies: [设计, 实现, 诊断]
lifecycle: 运行
project_level: P2
answer_status: 待整理
answer_id: A-K09-014
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0008, SRC-INTERVIEW-0022, SRC-INTERVIEW-0038]

### 场景与约束

发布计划含 30 个依赖任务，数据库迁移晚 20 分钟，截止时间不变；已完成步骤有副作用，重新全规划会浪费验证结果。

### 问题

请设计受影响子图识别、时间约束传播、保留已完成状态和不可逆动作处理。

### 考察意图与考察点

考察候选人能否围绕“有截止时间和依赖关系的计划失败后怎样局部修复”建立可验证方案。

### 合格信号

从失败节点沿依赖边传播影响，只重排未完成且受影响任务；已完成副作用作为新初始状态，重新检查关键路径。

### 优秀信号

使用增量约束求解、slack 和替代资源，比较局部修复与全量重规划成本；新计划带版本并防旧任务继续执行。

### 风险信号

从头重跑；修改截止时间假装可行；忽略已完成动作；局部修补不验证下游约束。

### 追问链

先追问失败任务是关键路径；再追问替代步骤语义不同；最后追问旧 Worker 返回晚结果。

### 关联知识与项目

关联 [[K09-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0008, 0022, 0038 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## 本页复核说明

本批 K09 共 14 题：B 级 4 题、C 级 10 题、A/D 级 0 题。新增 4 题补齐主动感知、搜索策略选择、约束规划与增量计划修复。

## 相关页面

[[K09-领域地图]] · [[题库说明与分类标准]] · [[面试题来源台账-A-算法与提示]]
