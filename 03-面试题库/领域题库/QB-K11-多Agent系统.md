---
id: QB-K11-MULTI-AGENT
title: K11-多Agent系统题库
type: question-bank
domain: K11-多Agent系统
status: reviewed
aliases:
  - 多 Agent 系统面试题
tags:
  - interview/question-bank
  - agent/multi-agent
created: 2026-08-26
updated: 2026-08-26
---

# K11-多Agent系统题库

本页考察多 Agent 的适用性、职责、协议、协调、隔离与净收益。候选人必须给出单 Agent 基线、可执行协作契约和失败证据；角色名或框架名不构成优秀回答。规划答案 ID 为 A-K11-001～A-K11-010。

## Q-K11-001：什么时候多 Agent 的净收益高于单 Agent？

### 逐题分类元数据
question_id: Q-K11-001
roles: [架构, 应用开发, 产品技术]
primary_domain: K11-多Agent系统
related_domains: [K04-Agent系统架构, K13-数据评测与实验]
question_type: 设计
difficulty: E
frequency: B
competencies: [分析, 设计, 决策]
lifecycle: 设计
project_level: P4
answer_status: 已复核
answer_id: A-K11-001
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0062, SRC-INTERVIEW-0068, SRC-INTERVIEW-0069]

### 场景与约束

研究平台每天处理 2,000 个复杂主题，既要并行查五类来源，又要在 8 分钟和单任务 12 元预算内交付；现有单 Agent 在宽度型问题上漏项，但多数简单问题 90 秒内即可完成。

### 问题

请定义启用多 Agent 的判定门：哪些任务保留单 Agent，哪些并行分派？用什么基线证明增加角色带来的质量或时延收益超过 token、工具、协调和故障成本？

### 考察意图与考察点

考察并行性、上下文分离、错误相关性、协调成本、路由门槛和可证伪收益，而不是把复杂任务自动等同多 Agent。

### 合格信号

先建立同模型、同预算或同质量的单 Agent 基线；只对可独立拆分、价值足够高的任务扇出，并限制角色数、轮次、工具调用与截止时间。

### 优秀信号

按任务可分解度、共享上下文需求、结果可合并性和风险建立门控模型；报告质量、P95 时延、总成本、重复劳动、分歧率和人工复核，设回退单 Agent 与停止扩张条件。

### 风险信号

按题目长度或部门数量创建 Agent；只展示一次成功案例；忽略扇出成本、最慢分支和相关错误；把更多 token 消耗描述为必然更智能。

### 追问链

先追问五个方向中三个强依赖同一证据时是否并行；再追问多 Agent 质量提高 3% 但成本升 10 倍；最后追问如何在线识别简单请求并避免误启用。

### 关联知识与项目

关联 [[K11-领域地图]]、[[K11-C01-章节导读|多 Agent 适用性]]、[[K11-C13-章节导读|性能与成本]]、[[A-K11-001-多Agent相对单Agent的净收益|已复核深度答案]]、[[高频问答]]、[[P4-01-多Agent编排与协作]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0022、0062 是独立一手单/多 Agent 选型追问，0068 是公开题库独立簇，满足 B；0069 只核验并行任务收益、协调复杂度与高 token 成本边界。

## Q-K11-002：怎样划分角色、责任和权限而不造“拟人化岗位”？

### 逐题分类元数据
question_id: Q-K11-002
roles: [架构, 应用开发, 安全]
primary_domain: K11-多Agent系统
related_domains: [K03-产品与需求工程, K14-安全权限与治理]
question_type: 设计
difficulty: H
frequency: B
competencies: [分析, 设计, 决策]
lifecycle: 设计
project_level: P3
answer_status: 待整理
answer_id: A-K11-002
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0064, SRC-INTERVIEW-0068, SRC-INTERVIEW-0069]

### 场景与约束

电商售后系统拟设置“客服、仓库、财务、法务”四个 Agent。退款写权限只属于财务服务，仓库事实由库存系统负责，法务结论必须人工签署；团队却让四个 Agent 共用全部工具和上下文。

### 问题

请按目标、输入、产物、工具、权限、完成判据和升级责任重新划分角色。哪些角色应合并为确定性组件或人工节点，怎样防止责任被虚拟角色稀释？

### 考察意图与考察点

考察职责是否由能力与控制边界驱动，权限是否最小化，产物是否可验证，以及人和业务系统仍保留最终责任。

### 合格信号

每个 Agent 只有独立且必要的输入、工具与产物；权威业务状态留在业务系统；高风险签署和退款有明确人审，角色不能互相代理授权。

### 优秀信号

给出 RACI、能力契约、权限矩阵和产物 Schema；用变化速率与故障域决定拆分，执行与复核保持独立，定义升级、拒绝、撤销和角色下线条件。

### 风险信号

按组织部门一比一建 Agent；所有角色共享超级凭据；用人设 Prompt 代替接口；最终失败时无人能说明谁批准、谁执行、谁负责。

### 追问链

先追问法务 Agent 只做材料摘要是否仍需独立；再追问财务 Agent 拒绝退款时谁能覆盖；最后追问一个角色长期没有独立产物时怎样重构。

### 关联知识与项目

关联 [[K11-领域地图]]、[[K02-C10-N01-角色控制权与责任边界]]、[[K03-C02-N03-决策点信息依赖与责任]] 与 [[P3-项目地图]]。

### 来源证据

SRC-INTERVIEW-0022、0064 分别直接追问多 Agent 职责与共享隔离，构成两个 E1 簇，故标 B；0068 增强题库常见性，0069 只核验职责分离的工程事实。

## Q-K11-003：跨 Agent 消息契约应怎样支持验证、重放和互操作？

### 逐题分类元数据
question_id: Q-K11-003
roles: [架构, 应用开发, 平台]
primary_domain: K11-多Agent系统
related_domains: [K07-工具调用与协议, K04-Agent系统架构]
question_type: 设计
difficulty: E
frequency: B
competencies: [理解, 设计, 实现, 诊断]
lifecycle: 开发
project_level: P4
answer_status: 待整理
answer_id: A-K11-003
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0065, SRC-INTERVIEW-0068, SRC-INTERVIEW-0070]

### 场景与约束

三个供应商的 Agent 通过文本转发任务，任务可持续一小时并返回文件；重复、乱序和断线重连常见，租户身份和截止时间在转发中丢失，接收方也无法判断“完成”是否包含业务提交。

### 问题

请设计任务、消息、事件和工件契约，覆盖身份、版本、能力发现、关联、进度、终态、错误、取消和安全上下文。A2A 等互操作协议解决什么，又不能替代什么？

### 考察意图与考察点

考察自然语言内容与控制信封分离、协议状态机、至少一次投递、版本兼容和信任边界。

### 合格信号

控制字段结构化并带 task/message/artifact ID、租户、deadline、schema 版本和状态；接收方校验权限与输入，重复消息幂等，工件可按引用校验。

### 优秀信号

区分命令、事件、进度和最终工件，定义 monotonic version、capability negotiation、重放窗口、签名与取消确认；做消费者契约测试，明确协议兼容不证明业务语义、授权或内容正确。

### 风险信号

只用聊天文本和角色名；把消息到达当任务完成；认为统一协议自动带来信任；无版本、去重、错误和取消语义。

### 追问链

先追问终态事件先于最后一个工件到达；再追问旧客户端不认识新状态；最后追问第三方 Agent 声称具有退款能力时平台怎样验证并限制。

### 关联知识与项目

关联 [[K11-领域地图]]、[[K04-C08-N02-API事件契约版本与兼容]]、[[K04-C06-N04-事件驱动一致性毒消息与重放]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0022 与 0065 提供两个独立的多 Agent 通信 E1 簇，0068 提供 E2 题库信号，满足 B；0070 只核验 A2A 的发现、任务、消息和工件语义。

## Q-K11-004：Supervisor 如何避免成为单点瓶颈和错误放大器？

### 逐题分类元数据
question_id: Q-K11-004
roles: [架构, 应用开发, 平台]
primary_domain: K11-多Agent系统
related_domains: [K09-规划推理与搜索算法, K04-Agent系统架构]
question_type: 设计
difficulty: E
frequency: B
competencies: [分析, 设计, 诊断, 优化]
lifecycle: 设计
project_level: P4
answer_status: 待整理
answer_id: A-K11-004
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0062, SRC-INTERVIEW-0067, SRC-INTERVIEW-0069]

### 场景与约束

研发协作平台由一个 Supervisor 拆解需求并分派 30 个子任务，峰值 500 个并发项目。主管一次误读需求会让所有子 Agent 同向偏航，汇总又成为 12 分钟关键路径，主管故障后任务无人接管。

### 问题

请设计层级、计划版本、委派、进度、汇合、校验、接管和重规划机制。哪些决策必须集中，哪些应下放？如何限制主管错误的爆炸半径？

### 考察意图与考察点

考察层级拓扑、控制平面、串行瓶颈、计划一致性、独立验证和容错，而非只描述 manager-worker 模式。

### 合格信号

主管保存权威计划和预算，子任务有明确输入输出与完成判据；关键假设先验证，结果结构化汇合；主管持久化并可租约接管。

### 优秀信号

把策略、调度和执行分层，按风险分散审批与验证；用计划版本、防重复委派、分层 fan-in、增量汇总和影子校验控制单点；量化主管队列、错误相关性和恢复时间。

### 风险信号

主管掌握所有工具与写权限；子 Agent 只能自由聊天；失败就重新生成全计划；用更多主管层级掩盖同一错误来源。

### 追问链

先追问主管完成委派后崩溃；再追问新证据推翻顶层假设时哪些子任务取消；最后追问主管 P99 延迟正常但质量偏差怎样发现。

### 关联知识与项目

关联 [[K11-领域地图]]、[[K04-C03-N03-并行分支汇合取消与竞态]]、[[K02-C04-N03-重试重规划与终止]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0022、0062 独立追问角色分派、leader 与并发，满足 B；0067 提供系统设计题库信号，0069 核验 orchestrator-worker 的收益和协调风险。

## Q-K11-005：任务路由怎样同时考虑能力、负载、风险和成本？

### 逐题分类元数据
question_id: Q-K11-005
roles: [平台, 架构, 应用开发]
primary_domain: K11-多Agent系统
related_domains: [K04-Agent系统架构, K15-工程化与生产运维]
question_type: 算法
difficulty: H
frequency: B
competencies: [分析, 设计, 实现, 优化]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K11-005
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0062, SRC-INTERVIEW-0068, SRC-INTERVIEW-0069]

### 场景与约束

企业平台有 60 个专用 Agent，租户权限和区域不同；高峰每秒 300 个子任务，部分 Agent 质量高但排队长，部分便宜但只支持只读。错误路由可能造成数据出区或不可逆写入。

### 问题

请给出候选过滤、评分、分派、再路由和拒绝算法。如何证明路由不会因历史成功率或短期负载把高风险任务交给能力不等价的 Agent？

### 考察意图与考察点

考察硬约束先过滤、能力契约、负载与成本评分、探索利用、截止时间和安全降级。

### 合格信号

先按租户、区域、权限、模态和写能力过滤，再在可行集合按质量、队列、成本和 deadline 排序；无可行者拒绝或转人工。

### 优秀信号

定义校准数据、风险分层、容量预留和路由解释；在线更新受版本和最小样本约束，避免反馈回路；对迟到、拒绝、能力漂移和路由器故障有回退与影子评测。

### 风险信号

让 LLM 只看角色描述自由挑选；只按平均成功率或价格；无候选仍强行降级；重路由后丢失幂等键与责任链。

### 追问链

先追问最优 Agent 队列会超过用户 deadline；再追问新 Agent 没历史数据；最后追问路由器自身被某租户输入诱导时怎样隔离。

### 关联知识与项目

关联 [[K11-领域地图]]、[[K02-C03-N03-硬约束与优先级]]、[[K04-C12-N01-容量模型扩展轴与准入控制]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0022、0062 是独立路由/平台追问，0068 提供公开题库信号，达到 B；0069 仅核验多 Agent 并行的资源与协调代价。

## Q-K11-006：共享黑板如何避免旧事实、串租和并发覆盖？

### 逐题分类元数据
question_id: Q-K11-006
roles: [架构, 应用开发, 平台, 安全]
primary_domain: K11-多Agent系统
related_domains: [K08-记忆与状态, K14-安全权限与治理]
question_type: 设计
difficulty: E
frequency: B
competencies: [设计, 实现, 诊断]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K11-006
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0064, SRC-INTERVIEW-0068]

### 场景与约束

多租户研究系统把任务进度、网页证据、候选结论和审批写入同一向量库。多个 Agent 同时更新“最终结论”，旧证据被新摘要覆盖，租户过滤偶发遗漏，无法重建哪个角色依据哪一版事实作出决定。

### 问题

请设计黑板的数据模型、事实所有权、版本、写入协议、订阅、冲突、权限和保留策略。哪些内容只能引用外部权威源，不能成为黑板中的最终事实？

### 考察意图与考察点

考察共享工作空间与业务事实源分离、并发控制、证据谱系、租户隔离和读取一致性。

### 合格信号

按租户和任务隔离，区分事实、提案、进度和审批；每条记录带来源、时间、作者、版本与状态；写入用条件版本或追加事件，冲突不静默覆盖。

### 优秀信号

定义 owner、schema registry、读模型和 materialized view；敏感字段按权限投影，检索后二次授权；对并发、旧读、删除、恢复和跨租户负向测试保留审计证据。

### 风险信号

把共享向量库当数据库和记忆总和；last-write-wins；所有 Agent 可读写全库；摘要覆盖原始证据；无法区分不知道与无权限。

### 追问链

先追问两个角色同时提交互斥结论；再追问删除用户数据后备份与索引；最后追问外部权威记录更新而黑板订阅丢失时怎样发现。

### 关联知识与项目

关联 [[K11-领域地图]]、[[K02-C02-N02-观察与可观测性]]、[[K04-C02-N01-控制权决策点与状态所有权]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0022 和 0064 分别提供并发共享、记忆隔离的一手独立簇，满足 B；0068 增强共享知识题库信号。技术细节由现有知识页核验。

## Q-K11-007：辩论、投票和共识何时会提高而不是掩盖错误？

### 逐题分类元数据
question_id: Q-K11-007
roles: [算法, 架构, 评测]
primary_domain: K11-多Agent系统
related_domains: [K13-数据评测与实验, K02-Agent基础原理]
question_type: 对比
difficulty: E
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K11-007
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0068, SRC-INTERVIEW-0069]

### 场景与约束

合规研究任务让五个同模型 Agent 投票判断条款风险，准确率看似提升，但五者共享同一检索结果和提示；少数正确意见常被多数自信文本压过，每题预算仅允许两轮协商。

### 问题

请比较独立采样、角色辩论、证据加权、规则裁决和人工仲裁。怎样测量意见独立性、校准、共识收益与错误相关性？

### 考察意图与考察点

考察多数票不等于真值、独立证据与多样性、裁决规则、信息泄漏和评测设计。

### 合格信号

先独立生成并保留证据，再按可验证规则或来源质量裁决；高风险或证据冲突转人工，不用文本自信代替校准。

### 优秀信号

比较单体、同质投票和异质验证基线；报告 pairwise error correlation、分歧解决率、误收/误拒、额外成本；用隐藏答案集防止角色互相迎合，明确停止讨论条件。

### 风险信号

默认奇数角色即可正确；让同一模型反复改口当独立意见；按最长答案或多数语气裁决；没有反共识样本。

### 追问链

先追问所有 Agent 引用同一错误网页；再追问少数角色有更高质量证据；最后追问两轮后仍无共识如何形成可操作终态。

### 关联知识与项目

关联 [[K11-领域地图]]、[[K02-C08-N03-验证器驱动的纠错闭环]] 与 [[P2-项目地图]]。

### 来源证据

SRC-INTERVIEW-0068 仅提供一个 E2 多 Agent 协作题库簇，因此不满足 B，标 C；0069 只核验协调与独立搜索边界，不证明投票题常见。

## Q-K11-008：怎样诊断跨 Agent 的死锁、活锁和无进展循环？

### 逐题分类元数据
question_id: Q-K11-008
roles: [平台, 架构, 应用开发]
primary_domain: K11-多Agent系统
related_domains: [K04-Agent系统架构, K15-工程化与生产运维]
question_type: 排障
difficulty: E
frequency: C
competencies: [分析, 诊断, 设计]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K11-008
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0067]

### 场景与约束

两个 Agent 分别持有文件锁和测试环境租约，互相等待对方产物；另一个路由器不断在两者间转派同一任务。系统有消息日志但没有资源等待图，30 分钟后才由用户发现卡住。

### 问题

请给出诊断步骤和修复设计，区分等待、死锁、活锁、重复任务与正常长等待。需要记录哪些状态，如何检测并安全打破循环？

### 考察意图与考察点

考察资源顺序、wait-for graph、租约、进展度量、终止预算、幂等与人工处置。

### 合格信号

为任务、资源和消息建立关联，记录持有者、等待者、版本与 deadline；用租约、全序获取或单一协调者避免环，检测无进展后停止新动作并释放可回收资源。

### 优秀信号

定义进展不变量和 SCC/等待图检测，区分外部阻塞与内部循环；打破前检查副作用和租约 fencing，保留诊断快照，加入确定性故障注入和最大协调预算。

### 风险信号

统一增加超时并从头重跑；强杀进程但不处理外部锁；把消息数量当进展；没有 fencing 导致旧持有者恢复后继续写。

### 追问链

先追问外部人工审批确实需要两小时；再追问检测器自身延迟；最后追问选择终止哪个任务时如何考虑已产生的不可逆副作用。

### 关联知识与项目

关联 [[K11-领域地图]]、[[K04-C04-N04-租约并发超时与强制终止]]、[[K02-C09-N04-循环运行时与系统性失败]] 与 [[P3-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062 一手追问并发冲突，0067 提供系统设计题库信号，但未形成两个语义等价的死锁题簇，因此标 C。

## Q-K11-009：如何阻止级联失败、消息风暴和递归扇出？

### 逐题分类元数据
question_id: Q-K11-009
roles: [平台, 架构, 应用开发]
primary_domain: K11-多Agent系统
related_domains: [K15-工程化与生产运维, K04-Agent系统架构]
question_type: 设计
difficulty: E
frequency: B
competencies: [设计, 诊断, 优化]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K11-009
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0008, SRC-INTERVIEW-0068, SRC-INTERVIEW-0069]

### 场景与约束

平台允许每个 Agent 再创建五个子 Agent。搜索服务抖动时，子任务同时重试并向主管上报，10 秒内请求放大 80 倍，队列和日志服务一起过载，健康租户也被拖垮。

### 问题

请设计全局预算、扇出深度、重试所有权、背压、熔断、隔离舱和降级。怎样用 trace 证明一次根故障被放大到哪些 Agent 与依赖？

### 考察意图与考察点

考察分布式故障放大、父子预算、限流传播、租户隔离、单点重试和因果诊断。

### 合格信号

父任务分配不可超发的 token/调用/并发/时间预算；单层负责重试并带退避；队列有界，依赖异常时停止新扇出、熔断或缩小能力。

### 优秀信号

用 causal/parent ID 和预算账本追踪放大系数；按租户、工具和角色隔离池，设置 bulkhead、retry token、优先级和恢复速率；演练半开、迟到结果和健康租户 SLO。

### 风险信号

每层独立重试三次；无限递归委派；只扩日志和 worker；熔断后偷偷换高风险工具；没有根请求到子调用的关联。

### 追问链

先追问搜索服务只对一个区域变慢；再追问父任务取消但子 Agent 仍在执行；最后追问恢复后积压与新流量如何公平处理。

### 关联知识与项目

关联 [[K11-领域地图]]、[[K04-C10-N03-退避抖动重试预算与风暴]]、[[K04-C11-N02-安全降级负载削减与能力封锁]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062 与 0066 分别提供平台并发和近期扩缩/重试的独立 E1/E2 簇，0068 为第三个题库簇，故标 B；0069 只核验多 Agent 工程协调与成本放大。

## Q-K11-010：怎样评测协作净收益并定位“是谁让结果变差”？

### 逐题分类元数据
question_id: Q-K11-010
roles: [评测, 架构, 应用开发]
primary_domain: K11-多Agent系统
related_domains: [K13-数据评测与实验, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 诊断, 优化]
lifecycle: 测试
project_level: P2
answer_status: 待整理
answer_id: A-K11-010
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0067, SRC-INTERVIEW-0069]

### 场景与约束

多 Agent 研究系统最终正确率比单体高 6%，但 P95 翻倍、成本增 12 倍，15% 任务因重复搜索或错误汇总浪费预算。团队只有最终答案分数，无法判断分派、子任务还是汇合导致退化。

### 问题

请设计离线和在线评测，覆盖单 Agent 基线、协作轨迹、分工覆盖、重复率、分歧、汇总、失败恢复、时延和成本。怎样做消融与责任归因？

### 考察意图与考察点

考察过程与终态分层、协作特有指标、对照实验、归因边界和发布门槛。

### 合格信号

固定任务、模型与预算比较单体和多体；记录父子轨迹与工件，分别评估子任务覆盖、重复、错误传递、汇总正确、终态质量、延迟和费用。

### 优秀信号

做移除角色、替换路由、固定汇总器等消融；按任务类型和失败桶报告置信区间，校准 Judge 与人工复核；以净收益和护栏共同决定启用，不用平均分掩盖尾部事故。

### 风险信号

只看最终文本偏好；给每个角色同一个 Judge 自评分；没有单体或等预算基线；把更多轨迹长度视为更充分协作。

### 追问链

先追问无法获得确定答案的研究任务；再追问某角色偶尔发现关键证据但大多重复；最后追问线上用户满意提升却事实错误率恶化如何决策。

### 关联知识与项目

关联 [[K11-领域地图]]、[[K02-C10-N04-升级问责与协作评测]]、[[K04-C02-N04-流追踪可见性与一致性验证]] 与 [[P2-项目地图]]。

### 来源证据

SRC-INTERVIEW-0067 仅提供公开系统设计/评测簇，未有两个等价多 Agent 评测面试簇，故标 C；0069 只核验多 Agent 需要独立评测以及成本高于单体的工程事实。

## Q-K11-011：多 Agent 共识为什么不能替代业务系统的权威决定？

### 逐题分类元数据
question_id: Q-K11-011
roles: [架构, 产品技术, 安全]
primary_domain: K11-多Agent系统
related_domains: [K04-Agent系统架构, K17-业务架构与行业应用]
question_type: 原理
difficulty: H
frequency: C
competencies: [理解, 分析, 决策]
lifecycle: 设计
project_level: P4
answer_status: 待整理
answer_id: A-K11-011
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0068, SRC-INTERVIEW-0069]

### 场景与约束

五个 Agent 投票认定订单已退款，但支付系统仍显示处理中；多数 Agent 使用同一模型和缓存证据。

### 问题

请区分认识论共识、协调决定与业务事实，设计最终验证和冲突处理。

### 考察意图与考察点

考察候选人能否围绕“多 Agent 共识为什么不能替代业务系统的权威决定”建立可验证方案。

### 合格信号

Agent 共识只能聚合判断，订单事实由权威系统与可验证回执决定；同源 Agent 票数不能制造独立证据。

### 优秀信号

按证据独立性加权、检测相关错误，投票结果只触发查询或候选动作；未知状态进入对账和人工裁决。

### 风险信号

多数即真；更多 Agent 等于更可靠；completed 文本等于退款完成；忽略共享模型的共因失效。

### 追问链

先追问权威系统也延迟；再追问 Agent 证据不同但结论相同；最后追问业务需要先行动后确认。

### 关联知识与项目

关联 [[K11-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0062, 0068, 0069 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K11-012：层层委托时怎样限制深度、预算和权限衰减？

### 逐题分类元数据
question_id: Q-K11-012
roles: [架构, 安全, 平台]
primary_domain: K11-多Agent系统
related_domains: [K14-安全权限与治理]
question_type: 设计
difficulty: H
frequency: C
competencies: [设计, 实现, 决策]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K11-012
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0059, SRC-INTERVIEW-0070]

### 场景与约束

主 Agent 可花 100 元并调用写工具，子 Agent 又委托外部 Agent；递归深度失控时成本和权限可能放大。

### 问题

请设计委托 token、最大深度、预算分配、能力衰减、审计和终止。

### 考察意图与考察点

考察候选人能否围绕“层层委托时怎样限制深度、预算和权限衰减”建立可验证方案。

### 合格信号

子委托只能等于或小于上级权限、时间和预算，携带完整委托链；达到深度或预算立即拒绝，不允许自我扩权。

### 优秀信号

设置按风险的委托策略、循环检测、全局花费账本和撤销传播；外部委托重新认证并限制数据披露。

### 风险信号

复制主 Agent 凭据；子 Agent 自报成本；只限层数不限扇出；成功后自动扩大权限。

### 追问链

先追问并行子任务共享预算；再追问委托链跨组织；最后追问主 Agent 撤权。

### 关联知识与项目

关联 [[K11-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0040, 0059, 0070 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K11-013：跨 Agent 身份与信任如何建立、证明和撤销？

### 逐题分类元数据
question_id: Q-K11-013
roles: [安全, 架构, 平台]
primary_domain: K11-多Agent系统
related_domains: [K14-安全权限与治理, K07-工具调用与协议]
question_type: 设计
difficulty: H
frequency: C
competencies: [理解, 设计, 实现]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K11-013
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0058, SRC-INTERVIEW-0059, SRC-INTERVIEW-0070]

### 场景与约束

企业与供应商 Agent 通过能力卡互相发现，名称可重复，端点会迁移；任务含客户数据且凭据不能长期共享。

### 问题

请设计服务身份、组织信任、能力证明、短期授权、端点绑定和撤销。

### 考察意图与考察点

考察候选人能否围绕“跨 Agent 身份与信任如何建立、证明和撤销”建立可验证方案。

### 合格信号

身份由受信主体签发并绑定组织、端点和受众；能力声明不等于授权，每任务使用范围受限的短期凭据。

### 优秀信号

加入工作负载证明、信任链、密钥轮换、吊销列表和跨域审计；异常能力或端点变化触发重新认证。

### 风险信号

Agent 名称当身份；HTTPS 即可信；能力卡自签；撤销只从目录删除。

### 追问链

先追问供应商并购；再追问证书轮换；最后追问离线 Agent 持有未过期 token。

### 关联知识与项目

关联 [[K11-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0058, 0059, 0070 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K11-014：跨组织 Agent 版本不一致时如何保持任务语义兼容？

### 逐题分类元数据
question_id: Q-K11-014
roles: [架构, 平台, 应用开发]
primary_domain: K11-多Agent系统
related_domains: [K07-工具调用与协议, K04-Agent系统架构]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 部署
project_level: P4
answer_status: 待整理
answer_id: A-K11-014
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0049, SRC-INTERVIEW-0068, SRC-INTERVIEW-0070]

### 场景与约束

采购方使用协议 v2，供应商仍为 v1；双方对 cancelled、partial 和 artifact retention 的含义不同，任务可能持续两天。

### 问题

请设计版本协商、语义 profile、适配、防腐层和失败回退。

### 考察意图与考察点

考察候选人能否围绕“跨组织 Agent 版本不一致时如何保持任务语义兼容”建立可验证方案。

### 合格信号

握手明确协议与业务 profile，未知必需语义拒绝；内部状态不直接映射外部文本，适配器保留差异与原始事件。

### 优秀信号

建立双向 conformance、版本矩阵和兼容窗口，任务绑定协商版本；升级先影子，回退能继续旧任务。

### 风险信号

JSON 可解析即兼容；枚举未知当 completed；供应商承诺兼容就不测；任务中途换语义。

### 追问链

先追问 v1 无 partial；再追问供应商静默升级；最后追问双方都叫 cancelled 但副作用不同。

### 关联知识与项目

关联 [[K11-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0049, 0068, 0070 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K11-015：协调器故障后如何恢复分工而不重复执行？

### 逐题分类元数据
question_id: Q-K11-015
roles: [架构, 平台, 应用开发]
primary_domain: K11-多Agent系统
related_domains: [K04-Agent系统架构, K15-工程化与生产运维]
question_type: 实现
difficulty: H
frequency: C
competencies: [设计, 实现, 诊断]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K11-015
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0017, SRC-INTERVIEW-0062, SRC-INTERVIEW-0069]

### 场景与约束

Supervisor 分配 200 个子任务后崩溃，部分 Worker 已完成但回执未写，另一些租约过期仍在运行；新 Supervisor 接管。

### 问题

请设计任务权威状态、租约、epoch、幂等结果和恢复扫描。

### 考察意图与考察点

考察候选人能否围绕“协调器故障后如何恢复分工而不重复执行”建立可验证方案。

### 合格信号

分配与状态持久化，Worker 携带 attempt/epoch；新协调器通过租约和权威状态接管，旧 epoch 结果不得覆盖新结果。

### 优秀信号

处理外部副作用查询、动态分支封口和重复完成，使用 fencing token；演练崩溃点并测恢复时间与重复率。

### 风险信号

协调器内存是真相；超时就重复分配；最后返回结果覆盖；用 leader 选举自动解决业务幂等。

### 追问链

先追问旧 Worker 完成更优结果；再追问租约时钟漂移；最后追问协调器数据库也短暂不可用。

### 关联知识与项目

关联 [[K11-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0017, 0062, 0069 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## Q-K11-016：多 Agent Trace 如何还原因果链与责任边界？

### 逐题分类元数据
question_id: Q-K11-016
roles: [平台, 架构, 评测]
primary_domain: K11-多Agent系统
related_domains: [K15-工程化与生产运维, K13-数据评测与实验]
question_type: 设计
difficulty: H
frequency: C
competencies: [设计, 诊断, 优化]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K11-016
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0018, SRC-INTERVIEW-0062, SRC-INTERVIEW-0074]

### 场景与约束

一次研究任务生成 80 个并行 Span、跨三个 Agent 和两个队列；共享事实被修改三次，最终引用错误但单个 Agent 日志都显示成功。

### 问题

请定义任务、消息、事实版本、决策、调用和工件的关联，如何定位哪个 Agent 引入并传播错误。

### 考察意图与考察点

考察候选人能否围绕“多 Agent Trace 如何还原因果链与责任边界”建立可验证方案。

### 合格信号

使用稳定 task 和 message causation/correlation ID，事实与工件有版本和来源；异步边界用 link，重试 attempt 分离。

### 优秀信号

构建因果图、关键路径和责任事件，记录输入投影与策略版本而非全部敏感正文；按错误传播切片评测协作。

### 风险信号

只按时间排序日志；所有 Agent 共用 request_id；最终失败归责最后一个 Agent；全量记录思维文本。

### 追问链

先追问采样丢失中间 Span；再追问共享黑板并发覆盖；最后追问第三方 Agent 不支持 Trace。

### 关联知识与项目

关联 [[K11-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0018, 0062, 0074 提供相关面试或技术事实；等价近期题簇不足两个，故保守标 C。

## 本页复核说明

本批 K11 共 16 题：B 级 7 题、C 级 9 题、A/D 级 0 题。新增 6 题补齐业务权威、委托衰减、跨 Agent 身份、版本兼容、协调恢复与因果追踪。

## 相关页面

[[K11-领域地图]] · [[P4-项目地图]] · [[题库说明与分类标准]] · [[面试题来源台账-C-系统业务前沿]] · [[面试导航]]
