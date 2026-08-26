---
id: QB-K15-PRODUCTION
title: K15-工程化与生产运维题库
type: question-bank
domain: K15-工程化与生产运维
status: reviewed
aliases:
  - Agent 生产运维面试题
tags:
  - interview/question-bank
  - agent/production
created: 2026-08-26
updated: 2026-08-26
---

# K15-工程化与生产运维题库

本页考察 Agent 从原型到生产的接口、容量、观测、发布、可靠性和成本闭环。运行指标必须能落到真实任务终态，服务存活不等于答案正确、安全或有业务价值。规划答案 ID 为 A-K15-001～A-K15-012。

## Q-K15-001：如何把本地 Agent 封装成可演进的生产 API？

### 逐题分类元数据
question_id: Q-K15-001
roles: [应用开发, 架构, 平台]
primary_domain: K15-工程化与生产运维
related_domains: [K04-Agent系统架构, K07-工具调用与协议]
question_type: 设计
difficulty: H
frequency: B
competencies: [设计, 实现, 决策]
lifecycle: 部署
project_level: P2
answer_status: 待整理
answer_id: A-K15-001
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0008, SRC-INTERVIEW-0067, SRC-INTERVIEW-0074]

### 场景与约束

一个研究 Agent 目前通过脚本运行，任务 10 秒到 30 分钟不等。公司要供三个产品接入，峰值 200 RPS，需多租户鉴权、异步查询、取消、版本兼容和完整 trace；客户端不能依赖内部框架事件。

### 问题

请设计同步/异步 API、资源模型、错误语义、幂等、版本和运维接口。哪些内部状态应暴露为稳定契约，哪些只能留在实现内？

### 考察意图与考察点

考察任务资源化、协议与业务终态、长任务交互、兼容、租户上下文和可观测接口。

### 合格信号

短任务同步、长任务返回 task ref；有状态查询、取消、结果领取和稳定错误码；身份、deadline、幂等键与 trace context 全链路传播，内部框架事件不直接成为公共 API。

### 优秀信号

定义 accepted/running/partial/completed/failed/cancelled 与版本迁移，提供 webhook/stream 但保留轮询兜底；消费者契约测试、限额、弃用窗口、审计和运行手册齐全。

### 风险信号

一个 HTTP 请求保持 30 分钟；200 代表业务成功；直接返回内部 state dict；客户端重试会新建任务；没有租户、版本或取消终态。

### 追问链

先追问响应超时但任务已创建；再追问新版本增加必要字段；最后追问客户取消时外部工具已经执行。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K04-C08-N02-API事件契约版本与兼容]]、[[K04-C05-N02-生命周期状态与版本绑定]] 与 [[P2-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062 与 0066 是独立生产架构 E1/E2 簇，0067 提供公开系统设计信号，满足 B；0074 只核验跨服务遥测语义。

## Q-K15-002：长任务队列如何处理优先级、重试、取消和毒消息？

### 逐题分类元数据
question_id: Q-K15-002
roles: [平台, 应用开发, 架构]
primary_domain: K15-工程化与生产运维
related_domains: [K04-Agent系统架构, K11-多Agent系统]
question_type: 设计
difficulty: E
frequency: B
competencies: [设计, 实现, 诊断]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K15-002
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0060, SRC-INTERVIEW-0008, SRC-INTERVIEW-0067]

### 场景与约束

文档 Agent 每小时接收 10 万任务，单任务 20 秒到 40 分钟；免费与付费租户共享队列，模型 429 时消费者反复重试，过期任务仍占 worker，少数坏输入永远失败。

### 问题

请设计队列、优先级、公平性、可见性超时、租约、重试资格、取消、TTL 和死信处理。怎样避免恢复时旧积压饿死新高优先任务？

### 考察意图与考察点

考察至少一次投递、幂等消费、任务年龄、重试风暴、租户公平和可恢复终态。

### 合格信号

消息有稳定 task/attempt ID，worker 用租约与心跳；错误分类后有限重试并退避，过期/取消停止领取，毒消息进入可审计死信队列。

### 优秀信号

按租户和优先级做加权公平与容量预留；重试单独限额，visibility timeout 随阶段调整；恢复时控制 replay rate，做幂等、重复、乱序、worker 崩溃和死信回送测试。

### 风险信号

认为队列保证恰好一次；无限重试；优先级只靠多个无上限队列；取消只改数据库标志；死信永久无人处理。

### 追问链

先追问 worker 完成外部写后、确认消息前崩溃；再追问付费租户持续满载；最后追问死信修复后如何安全重放。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K04-C06-N02-队列投递顺序与可见性]]、[[K04-C10-N01-错误分类与重试资格]] 与 [[P3-项目地图]]。

### 来源证据

SRC-INTERVIEW-0060 直接出现消息队列，0066 独立覆盖任务扩展与重试，达到 B；0067 增强生产/MLOps 题库信号。

## Q-K15-003：限流、并发和背压如何贯穿模型、工具与人工队列？

### 逐题分类元数据
question_id: Q-K15-003
roles: [平台, 架构, 应用开发]
primary_domain: K15-工程化与生产运维
related_domains: [K04-Agent系统架构, K11-多Agent系统]
question_type: 设计
difficulty: E
frequency: B
competencies: [分析, 设计, 优化]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K15-003
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0008, SRC-INTERVIEW-0067, SRC-INTERVIEW-0075]

### 场景与约束

客服 Agent 峰值 3,000 RPS，每请求平均产生 4 次模型和 2 次工具调用；模型并发上限 800，订单系统上限 300 RPS，人工队列每小时只能处理 500 件。故障时所有层同时重试。

### 问题

请设计入口准入、租户配额、分阶段并发、背压传播、负载削减和用户可见的拒绝/延迟语义。怎样避免把过载全部转人工？

### 考察意图与考察点

考察 fan-out 容量、稀缺资源前准入、有界队列、deadline、优先级和安全降级。

### 合格信号

按 run/model/tool/human 分开计量，入口用预计需求和 deadline 准入；每层并发有上限，队列年龄超限拒绝或降级，重试共享全局预算。

### 优秀信号

建立资源需求向量和 per-tenant fairness，背压向上游传播；按风险关闭生成、写操作或非核心工具，计算人工容量，监控排队年龄、终态吞吐、429 与预算耗尽。

### 风险信号

只在网关按 QPS 限流；无界队列；模型 429 就加 worker；所有失败转人工；拒绝后客户端立即重试。

### 追问链

先追问订单系统变慢但模型正常；再追问 VIP 与普通租户如何公平；最后追问降级后仍必须满足哪些安全不变量。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K04-C12-N01-容量模型扩展轴与准入控制]]、[[K04-C06-N01-请求响应截止时间与背压]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062、0066 独立支持高并发、扩容和状态问题，满足 B；0067 提供题库簇，0075 只核验 SLO/用户目标原则。

## Q-K15-004：缓存和批处理何时降本，何时制造错误复用？

### 逐题分类元数据
question_id: Q-K15-004
roles: [应用开发, 平台, 架构]
primary_domain: K15-工程化与生产运维
related_domains: [K05-Prompt与上下文工程, K08-记忆与状态]
question_type: 对比
difficulty: H
frequency: C
competencies: [分析, 设计, 优化, 诊断]
lifecycle: 运行
project_level: P2
answer_status: 待整理
answer_id: A-K15-004
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0060, SRC-INTERVIEW-0022, SRC-INTERVIEW-0067]

### 场景与约束

商品问答系统希望用 prompt cache、语义缓存和 embedding 批处理降本。价格与库存每分钟变化，租户促销规则不同；相似问题命中旧答案后造成错误报价，批处理等待又把 P95 推高。

### 问题

请划分可缓存对象、缓存键、权限/版本维度、新鲜度、失效和批窗口。如何验证节省的成本没有以错误复用、串租或尾延迟为代价？

### 考察意图与考察点

考察确定性与业务时效、语义缓存风险、多租户键、批处理吞吐—延迟权衡和观测。

### 合格信号

静态系统前缀、模型输入片段与业务答案分层；键包含租户、模型/提示/知识版本和关键参数；动态价格只缓存引用或短 TTL，写前再读权威源。

### 优秀信号

用 freshness budget、stale-while-revalidate 和负缓存的明确边界；批窗口按 deadline 自适应；做命中正确率、节省 token、失效延迟、跨租户负测和 P95/P99 对照。

### 风险信号

只按用户文本哈希；语义相似就复用最终答案；全局缓存不含 ACL；用平均吞吐掩盖交互延迟；无法追溯命中哪一版本。

### 追问链

先追问模型升级但提示未变；再追问同问题在两个租户答案不同；最后追问缓存服务故障是否允许请求穿透打爆模型。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K02-C02-N02-观察与可观测性]]、[[K04-C07-N04-请求规范化观测与数据边界]] 与 [[P2-项目地图]]。

### 来源证据

SRC-INTERVIEW-0060、0061 分别涉及缓存/成本但未形成两个语义等价的缓存工程题簇，故标 C；0067 提供宽泛生产题库信号。

## Q-K15-005：如何建立 Agent 的端到端延迟、吞吐和容量模型？

### 逐题分类元数据
question_id: Q-K15-005
roles: [平台, 架构, 应用开发]
primary_domain: K15-工程化与生产运维
related_domains: [K04-Agent系统架构, K16-交互体验与可信呈现]
question_type: 算法
difficulty: E
frequency: B
competencies: [分析, 设计, 优化]
lifecycle: 设计
project_level: P3
answer_status: 待整理
answer_id: A-K15-005
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0008, SRC-INTERVIEW-0067, SRC-INTERVIEW-0075]

### 场景与约束

一个请求可能含 1～12 轮模型、并行工具、队列和人工审批。入口平均 100 RPS，但节假日突发 8 倍；团队只用平均模型耗时估算 Pod 数，实际超时与外部 429 持续上升。

### 问题

请定义工作单位、到达率、服务时间、等待、在途量、fan-out 和资源向量，建立容量实验与准入阈值。哪些结论可由 Little's Law 支持，哪些必须压测？

### 考察意图与考察点

考察边界一致的容量计量、平均与长尾、串并行关键路径、外部瓶颈和实验外推边界。

### 合格信号

分别统计 request/run/model/tool/state/human，拆 service 与 wait；用同边界的到达和流时核对平均在途，分位延迟、突发和容量上限通过固定负载压测。

### 优秀信号

按任务/租户建立 token、工具、状态和人工需求向量，识别串行比例与最慢汇合；逐轴扩容、故障注入和恢复压测，基于 deadline 与 headroom 做准入而非无界排队。

### 风险信号

入口 QPS 等于模型 QPS；平均耗时乘流量即得所有资源；认为副本线性扩展；忽略重试、冷启动、状态热点和外部配额。

### 追问链

先追问队列持续增长时能否用 Little's Law；再追问 CPU 很低但模型 429；最后追问任务内并行提高吞吐还是只缩短时延。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K04-C12-N01-容量模型扩展轴与准入控制]] 与 [[P3-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062、0066 是独立生产扩容簇，0067 是系统设计题库簇，故标 B；0075 只核验按用户目标定义服务指标。

## Q-K15-006：Token、工具与人工成本怎样归因到成功业务结果？

### 逐题分类元数据
question_id: Q-K15-006
roles: [平台, 产品技术, 架构]
primary_domain: K15-工程化与生产运维
related_domains: [K17-业务架构与行业应用, K13-数据评测与实验]
question_type: 设计
difficulty: H
frequency: B
competencies: [分析, 优化, 决策]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K15-006
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0022, SRC-INTERVIEW-0065, SRC-INTERVIEW-0067, SRC-INTERVIEW-0069]

### 场景与约束

销售研究 Agent 月账单 200 万元，但平台只知道总 token。一次成功线索可能经历三个失败 run、付费搜索和人工复核；有些昂贵任务价值高，有些低价调用最终没被销售采用。

### 问题

请设计按租户、任务、run、模型、工具、人工和最终业务结果的成本账本。怎样制定预算、异常检测和优化优先级，又不把降 token 等同创造价值？

### 考察意图与考察点

考察执行谱系、单位经济性、失败成本、预算门禁、质量—成本前沿和业务归因限制。

### 合格信号

成本关联 task/run/attempt/tool 与业务结果，区分预估、供应商结算和人工成本；按任务类型看成功结果单位成本，设租户与任务预算和超限终态。

### 优秀信号

分解重复、空转、缓存、重试和人工返工成本，做等质量成本或等成本质量比较；报告归因窗口和未决结果，预算耗尽时按风险缩小范围、转人工或拒绝并明确披露。

### 风险信号

只看每次 API 均价；失败任务不计成本；按部门平摊掩盖租户差异；压缩上下文后不复评质量；把推测收入写成已实现 ROI。

### 追问链

先追问结果三个月后才转化；再追问共享缓存如何分摊；最后追问高价值任务经常超预算是否应自动放宽。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K03-C07-N02-全生命周期成本模型]]、[[K03-C07-N03-风险调整ROI与不确定性]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0022、0065 独立覆盖成本与项目价值，达到 B；0067 提供生产题库信号，0069 只核验多 Agent 显著 token 成本边界。

## Q-K15-007：日志、Trace 和 Metric 如何关联一次 Agent 任务且不过度采集？

### 逐题分类元数据
question_id: Q-K15-007
roles: [平台, 架构, 评测, 安全]
primary_domain: K15-工程化与生产运维
related_domains: [K04-Agent系统架构, K14-安全权限与治理]
question_type: 设计
difficulty: E
frequency: B
competencies: [设计, 实现, 诊断]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K15-007
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0008, SRC-INTERVIEW-0067, SRC-INTERVIEW-0074]

### 场景与约束

一次客服任务跨网关、编排器、模型、检索、工具和业务库。事故时只有自然语言日志，无法关联重试或版本；若全量记录 prompt，又会暴露 PII、密钥和客户数据，每天日志量超过 20 TB。

### 问题

请设计 trace/span、结构化事件、metric、采样、脱敏和保留。如何从错误业务动作回到具体模型、提示、知识、工具、策略和人工修改版本？

### 考察意图与考察点

考察执行谱系、三类信号职责、跨异步传播、敏感数据最小化和可行动观测。

### 合格信号

使用 task/run/attempt/action 与 trace/span 关联，记录版本、状态、错误类别、时延和成本；敏感正文默认不记录，以哈希/受控引用替代并按租户授权查询。

### 优秀信号

定义 span/event/metric 语义与基数预算，head/tail sampling 保留事故和高风险轨迹；异步队列传播上下文，日志访问审计、保留与删除可验证，规范版本变化有迁移计划。

### 风险信号

把全文 prompt 当唯一诊断证据；高基数 ID 全部做 metric label；有日志无父子关系；采样后关键写动作不可追溯；跨租户可搜索正文。

### 追问链

先追问 0.1% 采样漏掉唯一事故；再追问模型供应商 request ID 不稳定；最后追问用户要求删除数据后怎样保留必要审计。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K04-C05-N01-身份层级关联与追踪键]]、[[K04-C02-N04-流追踪可见性与一致性验证]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062、0066 独立支持生产排障/扩展主题，0067 提供题库信号，故标 B；0074 只核验 OpenTelemetry 语义和稳定性边界。

## Q-K15-008：Agent 的 SLI、SLO、告警和错误预算应如何定义？

### 逐题分类元数据
question_id: Q-K15-008
roles: [平台, 架构, 产品技术]
primary_domain: K15-工程化与生产运维
related_domains: [K13-数据评测与实验, K16-交互体验与可信呈现]
question_type: 设计
difficulty: E
frequency: B
competencies: [分析, 设计, 决策]
lifecycle: 治理
project_level: P3
answer_status: 待整理
answer_id: A-K15-008
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0008, SRC-INTERVIEW-0067, SRC-INTERVIEW-0075]

### 场景与约束

系统 HTTP 可用率 99.99%，但用户任务常在 10 分钟后失败，或快速返回错误答案；团队为模型时延、工具成功、最终质量分别告警，值班每周收到 2,000 条无法行动的通知。

### 问题

请从用户任务定义 SLI/SLO，并说明运行可靠性、任务质量和安全护栏如何共同形成发布与值班门禁。错误预算怎样影响变更节奏？

### 考察意图与考察点

考察服务健康与任务成功分离、分位与窗口、可行动告警、复合门禁和业务 owner 参与。

### 合格信号

定义有效任务成功率、端到端延迟、取消/恢复和关键依赖 SLI，按任务类别分层；质量与安全另设护栏，告警绑定明确 owner、runbook 和影响面。

### 优秀信号

从用户关心行为反推 SLO，明确 good/valid event 和排除项；用 burn-rate 多窗口告警与错误预算控制发布，结合长任务、异步领取和人工兜底容量，定期重审目标。

### 风险信号

API 200 即成功；只看均值；质量下降可由可用率抵消；每个 metric 都告警；SLO 目标直接复制供应商 SLA。

### 追问链

先追问模型回答正确但超过用户 deadline；再追问用户主动取消计入分母吗；最后追问错误预算充足但安全回归失败能否发布。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K03-C06-N01-业务成功指标与风险护栏]]、[[K04-C11-N01-故障域失效传播与韧性目标]] 与 [[P3-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062、0066 是独立生产信号，0067 明确覆盖生产/MLOps，满足 B；0075 只核验 SLI/SLO、分位数与错误预算原则。

## Q-K15-009：Kubernetes 自动扩缩为何不能只看 CPU？

### 逐题分类元数据
question_id: Q-K15-009
roles: [平台, 架构, 应用开发]
primary_domain: K15-工程化与生产运维
related_domains: [K04-Agent系统架构]
question_type: 排障
difficulty: H
frequency: B
competencies: [理解, 分析, 诊断, 优化]
lifecycle: 部署
project_level: P3
answer_status: 待整理
answer_id: A-K15-009
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0008, SRC-INTERVIEW-0067, SRC-INTERVIEW-0073]

### 场景与约束

Agent worker CPU 仅 25%，但队列年龄超过 20 分钟，主要时间在等模型配额和外部工具。HPA 不扩容；改成 CPU 30% 后又大量扩 Pod，反而放大 429 和数据库锁，冷启动需 3 分钟。

### 问题

请诊断瓶颈并设计扩缩信号、上下限、稳定窗口、就绪、排空和准入。HPA、节点扩容与 Agent 业务限额分别负责什么？

### 考察意图与考察点

考察控制环、领先/滞后指标、外部瓶颈、冷启动、抖动和多层容量责任。

### 合格信号

使用可运行队列长度/年龄、预计服务时间和可用配额等指标；设置 min/max、稳定窗口和 readiness，终止前停止领新任务并排空；外部限额仍靠准入与并发控制。

### 优秀信号

区分 HPA 调 Pod、副本与节点控制器供节点，分析指标延迟和启动时间；用容量模型设上限，故障时负载削减，压测扩缩、滚动更新、指标缺失和 scale-to-zero 恢复。

### 风险信号

把 HPA 当即时扩容；CPU 低就认为容量足；无限提高 maxReplicas；Pod 删除时丢运行状态；认为更多副本能突破供应商配额。

### 追问链

先追问指标服务中断；再追问新 Pod 启动超过任务 deadline；最后追问滚动发布与扩容同时发生时如何避免抖动。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K04-C12-N01-容量模型扩展轴与准入控制]]、[[K04-C04-N01-调度生命周期与资源隔离]] 与 [[P3-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062 一手出现 k8s/容器化，0066 独立覆盖水平扩展，满足 B；0067 为题库簇，0073 只核验 HPA 控制行为。

## Q-K15-010：模型、Prompt、知识与工具版本如何灰度并可回滚？

### 逐题分类元数据
question_id: Q-K15-010
roles: [平台, 评测, 应用开发]
primary_domain: K15-工程化与生产运维
related_domains: [K13-数据评测与实验, K04-Agent系统架构]
question_type: 设计
difficulty: E
frequency: B
competencies: [设计, 实现, 诊断, 决策]
lifecycle: 部署
project_level: P4
answer_status: 待整理
answer_id: A-K15-010
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0008, SRC-INTERVIEW-0067, SRC-INTERVIEW-0075]

### 场景与约束

客服 Agent 同时升级模型、系统提示、知识索引和订单工具 Schema。离线平均分提高，灰度后退款误操作上升；运行中任务跨版本，简单回滚服务镜像也无法恢复旧知识和工具。

### 问题

请设计独立版本、兼容矩阵、离线门禁、shadow/canary、分群指标、自动停止和回滚。运行中任务与不可逆副作用如何处理？

### 考察意图与考察点

考察多工件发布、单变量归因、任务版本绑定、前后兼容、质量/安全/可靠性联合门禁。

### 合格信号

模型、Prompt、知识、工具和策略独立版本化；任务绑定配置快照；先离线回放再小流量灰度，关键护栏越界停止；保留旧执行器和索引完成回滚。

### 优秀信号

消费者契约与 schema 兼容测试、shadow 不执行写动作、按风险/租户分群；定义回滚单元、迁移器、双读与不可逆动作处置，错误预算和质量门槛共同控制放量。

### 风险信号

四项一起改无法归因；只看平均点赞；回滚代码不回滚知识；运行中任务自动切版本；灰度用户承担未披露高风险写操作。

### 追问链

先追问新工具字段旧模型不认识；再追问指标延迟一天才可见；最后追问主版本已写入部分退款后回滚怎么办。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K04-C09-N03-恢复重放迁移与兼容]]、[[K04-C12-N04-双跑迁移回退与退出门禁]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062、0066 独立提供 CI/CD、生产扩展和恢复信号，0067 提供公开题库簇，故标 B；0075 只核验错误预算影响变更节奏。

## Q-K15-011：如何设计高可用、容灾与供应商故障降级？

### 逐题分类元数据
question_id: Q-K15-011
roles: [平台, 架构, 应用开发]
primary_domain: K15-工程化与生产运维
related_domains: [K04-Agent系统架构, K14-安全权限与治理]
question_type: 设计
difficulty: E
frequency: B
competencies: [分析, 设计, 诊断, 决策]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K15-011
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0008, SRC-INTERVIEW-0067, SRC-INTERVIEW-0075]

### 场景与约束

全球助手依赖一家模型、两个检索区和单区域状态库，日均 200 万任务。备用模型不支持相同工具和中文质量，受监管租户不得跨区；目标 RTO 30 分钟、RPO 5 分钟，但从未演练回切。

### 问题

请定义故障域、健康判定、状态复制、RTO/RPO、降级、切换和回切。怎样证明备用能力在区域、权限、质量和工具契约上可接受？

### 考察意图与考察点

考察依赖清单、能力受限回退、数据驻留、状态恢复、演练与多供应商不等于自动高可用。

### 合格信号

识别模型、检索、队列、状态和区域故障域；按任务风险选择只读、缓存、拒绝、备用或人工；数据不越区，状态按 RPO 恢复，切换/回切有明确条件。

### 优秀信号

能力契约比较工具、格式、上下文、区域和质量，做双跑与故障注入；容量含灾难流量和人工兜底，验证半开、脑裂、迟到写、备份恢复和回切抖动并形成证据。

### 风险信号

异常即换模型；DNS 切换等于容灾；备用未做数据与能力评估；只测试切过去，不测试恢复、对账和回切。

### 追问链

先追问备用模型只能只读；再追问主区恢复但数据落后；最后追问双跑含敏感 prompt 且成本翻倍如何验证。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K04-C11-N03-高可用故障切换灾备与故障回切]]、[[K04-C07-N02-路由回退与质量约束]] 与 [[P4-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062、0066 独立支持平台稳定、扩容和恢复主题，0067 提供题库信号，故标 B；0075 只核验服务目标与用户预期原则。

## Q-K15-012：生产事故复盘如何从模型错误落到系统改进？

### 逐题分类元数据
question_id: Q-K15-012
roles: [平台, 架构, 产品技术, 安全]
primary_domain: K15-工程化与生产运维
related_domains: [K13-数据评测与实验, K17-业务架构与行业应用]
question_type: 项目复盘
difficulty: E
frequency: C
competencies: [分析, 诊断, 优化, 决策]
lifecycle: 治理
project_level: P3
answer_status: 待整理
answer_id: A-K15-012
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0062, SRC-INTERVIEW-0065, SRC-INTERVIEW-0067, SRC-INTERVIEW-0074]

### 场景与约束

Agent 错误更新 320 个 CRM 记录。初步结论是“模型幻觉”，但同批次还发生工具 Schema 变更、审批超时自动放行和日志采样；客户要求 24 小时内止损，七天内给出可验证改进。

### 问题

请组织止损、事实时间线、影响面、证据保全、根因/促成因素、补救、回归和行动项。怎样避免把事故归咎模型或个人而漏掉控制缺口？

### 考察意图与考察点

考察事故响应、无责复盘、因果证据、业务补偿、控制层级和行动闭环。

### 合格信号

先冻结写能力、确认权威记录和通知 owner；按 trace、版本、审批、工具和外部结果建时间线，区分触发、放大和未拦截原因；修复进入回归与负责人/截止日。

### 优秀信号

建立 blast radius 查询、对账和客户补救；使用五问或因果树但要求证据，评估检测/响应时间、近失与组织条件；行动项优先确定性门禁、契约测试、灰度和可恢复性，并验证有效。

### 风险信号

只改 Prompt；删除日志避免泄漏；立即全量重跑；把“模型不可控”当根因；行动项没有 owner、验收或复发检测。

### 追问链

先追问日志采样漏掉部分请求；再追问客户要求撤销但外部系统不可逆；最后追问修复降低效率 20% 是否恢复自动化。

### 关联知识与项目

关联 [[K15-领域地图]]、[[K03-C10-N03-上线复盘与因果边界]]、[[K04-C11-N04-韧性演练证据与运营交接]] 与 [[P3-项目地图]]。

### 来源证据

SRC-INTERVIEW-0062 与 0065 支持项目深挖和生产责任，但没有两个明确等价事故复盘题簇，故标 C；0067 增强公开题库信号，0074 只核验遥测关联原则。

## 本页复核说明

本批 K15 共 12 题：B 级 10 题、C 级 2 题、A/D 级 0 题。B 题均有至少两个独立 E1/E2 来源簇；技术文档只用于核验 HPA、遥测与 SLO 等事实。

## 相关页面

[[K15-领域地图]] · [[P3-项目地图]] · [[题库说明与分类标准]] · [[面试题来源台账-C-系统业务前沿]] · [[面试导航]]
