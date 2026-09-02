---
id: QB-K07-TOOLS
title: K07-工具调用与协议题库
type: question-bank
domain: K07-工具调用与协议
status: reviewed
aliases:
  - 工具调用与 MCP 面试题
tags:
  - interview/question-bank
  - agent/tools
created: 2026-08-26
updated: 2026-08-26
---

# K07-工具调用与协议题库

本页考察模型意图如何变成受约束、可恢复、可审计的外部动作。规划答案 ID 为 A-K07-001～A-K07-010。

## Q-K07-001：如何把模糊业务 API 设计成稳定 Tool Schema？

### 逐题分类元数据
question_id: Q-K07-001
roles: [应用开发, 架构, 平台]
primary_domain: K07-工具调用与协议
related_domains: [K05-Prompt与上下文工程, K14-安全权限与治理]
question_type: 设计
difficulty: H
frequency: B
competencies: [分析, 设计, 实现]
lifecycle: 开发
project_level: P1
answer_status: 已复核
answer_id: A-K07-001
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0045, SRC-INTERVIEW-0051, SRC-INTERVIEW-0052]

### 场景与约束

订单系统有 createOrUpdateOrder 接口，40 个可选字段混合查询与写入；模型常漏币种、混淆客户 ID，并把空字符串当删除。

### 问题

请重新划分工具边界和 Schema，说明命名、描述、必填、枚举、联合类型、默认值、语义约束、版本与返回合同。

### 考察意图与考察点

考察是否以单一意图、最小动作面和可机器验证契约降低模型歧义，而不是只给函数加注释。

### 合格信号

拆分读写与创建/更新，显式客户、币种和删除语义；执行前做 Schema 与业务校验，返回稳定状态和可处理错误。

### 优秀信号

给出兼容演进、字段弃用、正反样本、歧义工具混淆矩阵和高风险字段审批，声明实现支持的 JSON Schema 方言子集。

### 风险信号

一个万能工具；相信 strict 输出等于业务正确；把密钥/权限交给模型；变更字段不做版本兼容。

### 追问链

先追问客户同时有两个合法 ID；再追问工具数从 20 增到 500；最后追问旧会话仍调用 v1 如何处理。

### 关联知识与项目

关联 [[K07-C02-N01-能力边界命名与副作用契约]]、[[K07-C02-N02-输入类型必填空值与默认语义]]、[[K07-C02-N03-组合约束Tagged-Union与生成友好性]]、[[K07-C02-N05-Schema版本兼容弃用与迁移]]、[[A-K07-001-稳定Tool-Schema设计|已复核深度答案]]、[[高频问答]]、[[P1-05-契约与接口|Tool Runtime 契约案例]] 与 [[P1-项目地图]]。

### 来源证据

0040 一手直接追问工具定义到调用，0043/0044/0045 为独立题库簇，达到 B；0051/0052 只核验调用与 Schema 事实。

## Q-K07-002：候选工具相似时怎样选择、澄清或拒绝？

### 逐题分类元数据
question_id: Q-K07-002
roles: [应用开发, 算法, 评测]
primary_domain: K07-工具调用与协议
related_domains: [K09-规划推理与搜索算法, K13-数据评测与实验]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 优化]
lifecycle: 设计
project_level: P1
answer_status: 待整理
answer_id: A-K07-002
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0051]

### 场景与约束

客服 Agent 有 refund_order、cancel_order、cancel_subscription 等 180 个工具；短请求“帮我取消”误选率 9%，错误退款不可逆。

### 问题

请设计工具发现、候选缩减、选择置信、参数缺口、澄清和拒绝策略，并说明如何构造工具混淆评测。

### 考察意图与考察点

考察工具路由与全局规划的边界，以及不确定时不执行的能力。

### 合格信号

按身份、场景和权限先过滤目录；信息不足时澄清，高风险工具不凭相似度自动执行；记录候选和理由。

### 优秀信号

用层级目录或检索加 rerank，构造同名/近义/hard negative 混淆矩阵，校准选择阈值并比较误选、拒绝、时延与成本。

### 风险信号

把全部工具塞进上下文；永远选 top-1；用工具描述中的营销文案作权威权限；无拒绝类别。

### 追问链

先追问用户不愿澄清；再追问已授权退款但订单不存在；最后追问新工具上线如何避免稀释旧工具选择。

### 关联知识与项目

关联 [[K07-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0040 提供工具系统一手信号，0043 为相关公开题库；等价混淆路由题不足两个直接簇，故标 C。0051 核验工具声明事实。

## Q-K07-003：结构合法的参数为什么仍不能直接执行？

### 逐题分类元数据
question_id: Q-K07-003
roles: [应用开发, 安全, 架构]
primary_domain: K07-工具调用与协议
related_domains: [K14-安全权限与治理, K03-产品与需求工程]
question_type: 实现
difficulty: H
frequency: C
competencies: [理解, 设计, 实现, 诊断]
lifecycle: 开发
project_level: P2
answer_status: 待整理
answer_id: A-K07-003
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0051, SRC-INTERVIEW-0052, SRC-INTERVIEW-0059]

### 场景与约束

转账调用严格符合 JSON Schema，但金额超客户限额、收款账户被冻结，且模型把上一位用户的 account_id 带入当前会话。

### 问题

请划分语法、Schema、业务、身份授权、时效和提交前校验，说明错误如何安全返回给 Agent 而不泄露敏感信息。

### 考察意图与考察点

考察结构化输出保证的边界和确定性校验链，不把概率模型当策略引擎。

### 合格信号

服务端以可信身份重取账户，逐层校验限额、状态和授权；失败返回类型化可修复/不可修复错误，禁止模型修改策略。

### 优秀信号

加入版本/nonce、防重放、TOCTOU 提交检查、敏感字段裁剪和策略决策审计；对错误消息做最小披露且保留相关 ID。

### 风险信号

Schema 通过即执行；让模型自己判断权限；把完整风控原因回填上下文；客户端字段覆盖可信主体。

### 追问链

先追问校验后账户状态立刻变化；再追问模型修复参数连续三次失败；最后追问怎样测试越权而不接触真实资金。

### 关联知识与项目

关联 [[K07-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0040 一手覆盖权限和工具失败，0043 提供题库相关性，直接等价参数安全题簇不足，故标 C；0051/0052/0059 核验边界事实。

## Q-K07-004：工具返回值与错误怎样支持恢复而不诱导模型？

### 逐题分类元数据
question_id: Q-K07-004
roles: [应用开发, 架构, 平台]
primary_domain: K07-工具调用与协议
related_domains: [K04-Agent系统架构, K13-数据评测与实验]
question_type: 设计
difficulty: H
frequency: C
competencies: [设计, 实现, 诊断]
lifecycle: 开发
project_level: P1
answer_status: 待整理
answer_id: A-K07-004
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0049]

### 场景与约束

航班查询工具把空结果、上游超时、权限拒绝和参数错误都返回字符串“查询失败”，Agent 因此反复改参数并最终编造结果。

### 问题

请定义成功、空结果、部分成功、拒绝、可重试、不可重试和未知结果的类型化合同，以及向模型和用户分别暴露什么。

### 考察意图与考察点

考察错误语义能否驱动确定性恢复、降级和停止，而不是把异常文本当自然语言观察。

### 合格信号

稳定错误码、retryable、可公开消息、关联 ID 和数据版本；空结果不是失败，权限拒绝不让模型绕过。

### 优秀信号

区分协议错误与工具执行错误，支持 partial data、next action 和 retry-after，敏感内部信息留日志，客户端有兼容与契约测试。

### 风险信号

返回堆栈和 SQL；所有异常都重试；HTTP 200 包一切；允许模型从错误文本猜测凭据或替代工具越权。

### 追问链

先追问上游 200 但数据不完整；再追问错误码升级；最后追问用户需要知道多少内部失败细节。

### 关联知识与项目

关联 [[K07-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0040 是失败恢复一手信号，0043 为题库相关性；错误合同等价题证据不足，故标 C；0049 核验 MCP 协议/工具错误边界。

## Q-K07-005：超时、重试与幂等怎样避免重复副作用？

### 逐题分类元数据
question_id: Q-K07-005
roles: [应用开发, 架构, 平台]
primary_domain: K07-工具调用与协议
related_domains: [K04-Agent系统架构, K15-工程化与生产运维]
question_type: 场景
difficulty: E
frequency: B
competencies: [分析, 设计, 实现, 诊断]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K07-005
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0045]

### 场景与约束

发票支付接口 8 秒超时后可能已成功，用户重复点击且执行器会重启；供应商只保留 24 小时幂等记录，月末峰值是平时五倍。

### 问题

请设计 deadline、业务幂等键、动作账本、结果查询、并发控制、重试预算和未知终态处理。

### 考察意图与考察点

考察技术重试与业务动作的差异、至少一次执行和不可确认副作用。

### 合格信号

稳定业务键持久化，超时先查询不盲重试；执行前后状态明确，同一动作并发合并，未知结果进入人工/对账。

### 优秀信号

按错误分类与剩余 deadline 重试，处理幂等窗口过期、租约接管、全局重试放大和供应商对账，并验证崩溃点。

### 风险信号

每次生成随机 request_id；所有超时立即重试三次；把没有响应当失败；仅靠前端禁用按钮。

### 追问链

先追问供应商无查询接口；再追问请求成功但本地落账失败；最后追问 24 小时后用户重提同一发票。

### 关联知识与项目

关联 [[K07-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040 一手覆盖工具失败恢复，0043/0044/0045 是独立题库簇，满足 B；技术答案仍需结合具体供应商契约核验。

## Q-K07-006：跨系统部分成功怎样补偿并保留责任？

### 逐题分类元数据
question_id: Q-K07-006
roles: [架构, 应用开发, 平台]
primary_domain: K07-工具调用与协议
related_domains: [K04-Agent系统架构, K14-安全权限与治理]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 实现, 决策]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K07-006
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0059]

### 场景与约束

入职 Agent 已创建账号并订购设备，但门禁系统失败；账号可撤销，设备取消收 15% 费用，HR 必须在四小时内知道员工实际可用状态。

### 问题

请设计 Saga 状态、补偿策略、不可补偿边界、人工决策和用户可见结果，说明模型在其中拥有什么决定权。

### 考察意图与考察点

考察补偿不是数据库回滚，以及跨系统副作用必须由显式政策与 owner 管理。

### 合格信号

每个动作/补偿幂等且可查询，部分成功是正式状态；费用和不可逆动作由规则/人工决定，Agent 只建议。

### 优秀信号

定义补偿截止、优先顺序、失败升级、对账和业务可接受部分完成；动作账本串联批准、版本和实际结果。

### 风险信号

任一失败从头重跑；假设补偿必成功；让模型权衡费用后自动取消；把部分成功包装成失败。

### 追问链

先追问门禁晚到回调；再追问设备已发货不可取消；最后追问补偿自身连续失败如何止损。

### 关联知识与项目

关联 [[K07-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040/0043 支持工具恢复相关性，但无两个直接补偿题簇，故标 C；0059 只核验过度代理与副作用风险。

## Q-K07-007：工具权限、沙箱和审计如何形成执行闭环？

### 逐题分类元数据
question_id: Q-K07-007
roles: [安全, 平台, 应用开发]
primary_domain: K07-工具调用与协议
related_domains: [K14-安全权限与治理, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 实现, 决策]
lifecycle: 治理
project_level: P3
answer_status: 待整理
answer_id: A-K07-007
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0058, SRC-INTERVIEW-0059]

### 场景与约束

Coding Agent 能读仓库、运行测试和提交 patch；不同项目秘密与网络范围不同，审计日志不能保存源码全文，生产凭据绝不能进入沙箱。

### 问题

请设计主体、能力令牌、文件/网络/进程隔离、工具白名单、审批、输出验证和审计字段。

### 考察意图与考察点

考察最小权限是否落实到实际执行环境，而非 Prompt 中的“不要越权”。

### 合格信号

任务级短期令牌，仓库与网络 allowlist，秘密不进模型；写操作分级审批，记录主体、工具、参数摘要、策略和结果。

### 优秀信号

区分宿主与沙箱信任边界，限制资源和横向移动，日志脱敏且防篡改，设计逃逸/数据外传/撤权/紧急停止负测。

### 风险信号

共享管理员 token；容器即绝对安全；审批只看工具名不看参数；为审计保存全部 prompt 与秘密。

### 追问链

先追问测试需要下载依赖；再追问恶意仓库脚本读取环境变量；最后追问事故后如何证明哪些文件已外传。

### 关联知识与项目

关联 [[K07-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040 是团队化 Agent 权限/审计一手信号，0043 仅增强工程相关性，等价沙箱题簇不足，故标 C；0058/0059 核验控制方向。

## Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？

### 逐题分类元数据
question_id: Q-K07-008
roles: [应用开发, 架构, 平台]
primary_domain: K07-工具调用与协议
related_domains: [K04-Agent系统架构, K15-工程化与生产运维]
question_type: 原理
difficulty: H
frequency: B
competencies: [理解, 分析, 设计, 实现]
lifecycle: 开发
project_level: P1
answer_status: 待整理
answer_id: A-K07-008
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0045, SRC-INTERVIEW-0049]

### 场景与约束

平台接入 60 个 MCP server，协议版本和 tools/resources/prompts 能力不同；升级后部分客户端仍调用已撤销工具，断线重连又重复初始化状态。

### 问题

请说明 host/client/server 边界、初始化、能力协商、发现、调用、通知、取消和关闭语义，并设计版本兼容测试。

### 考察意图与考察点

考察协议生命周期和声明能力的真实约束，避免把 MCP 等同“工具 JSON 列表”。

### 合格信号

初始化前不调用能力；只使用双方协商功能，缓存发现结果有版本/失效，取消与断连有明确状态。

### 优秀信号

按固定规范版本做消费者契约测试、未知字段兼容、能力撤销/热更新、重连幂等和传输差异，实验能力默认关闭。

### 风险信号

看到方法名就调用；服务端声明等于可信；版本升级覆盖所有运行实例；不处理取消和迟到响应。

### 追问链

先追问服务端声称支持工具但调用返回未知方法；再追问 capability 动态变化；最后追问如何逐步淘汰旧客户端。

### 关联知识与项目

关联 [[K07-领域地图]] 与 [[P1-项目地图]]。

### 来源证据

0040 一手覆盖 MCP/工具系统，0043/0044/0045 是独立题库簇，达到 B；0049 核验 2025-11-25 协议事实。

## Q-K07-009：MCP 授权为什么不能透传下游 Token？

### 逐题分类元数据
question_id: Q-K07-009
roles: [安全, 平台, 架构]
primary_domain: K07-工具调用与协议
related_domains: [K14-安全权限与治理, K04-Agent系统架构]
question_type: 设计
difficulty: E
frequency: D
competencies: [理解, 分析, 设计, 诊断]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K07-009
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0049, SRC-INTERVIEW-0050, SRC-INTERVIEW-0059]

### 场景与约束

企业 MCP 网关收到用户 access token 后直接转给 CRM；同一 token 可访问多个资源，日志偶尔记录 Authorization 头，租户要求按工具逐步升权。

### 问题

请按 2025-11-25 规范设计资源发现、受众绑定、scope、PKCE、token 存储和下游授权，解释 token passthrough 的 confused deputy 风险。

### 考察意图与考察点

考察协议授权前沿与资源边界，是否能区分 MCP 连接授权、下游 API 授权和业务批准。

### 合格信号

MCP server 校验为自身签发/受众的 token，不把它透传下游；下游凭据由 server 作为独立 OAuth client 获得并绑定用户。

### 优秀信号

给出 Protected Resource Metadata、resource indicator、最小 scope/step-up、短期令牌、轮换、撤销、脱敏日志和 401/403 语义负测。

### 风险信号

一个 bearer token 穿透所有服务；仅验签不验受众；凭据通过 prompt 或 URL 传递；把登录等同动作获批。

### 追问链

先追问 stdio 本地 server 是否照搬 HTTP OAuth；再追问 scope 足够但动作高风险；最后追问用户撤权后长任务如何终止。

### 关联知识与项目

关联 [[K07-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0049/0050/0059 均为 E4，能核验协议与安全事实但不证明近期面试频率；该版本专项故标 D。

## Q-K07-010：Browser/Computer Use 怎样证明动作完成且没有越界？

### 逐题分类元数据
question_id: Q-K07-010
roles: [应用开发, 安全, 评测]
primary_domain: K07-工具调用与协议
related_domains: [K12-多模态与具身交互, K14-安全权限与治理]
question_type: 场景
difficulty: E
frequency: C
competencies: [分析, 设计, 实现, 诊断]
lifecycle: 运行
project_level: P2
answer_status: 待整理
answer_id: A-K07-010
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0059]

### 场景与约束

浏览器 Agent 要在无 API 的供应商后台更新地址；页面会漂移，提交不可撤销，登录含客户数据，重复点击可能创建两条记录。

### 问题

请设计感知、动作、目标状态验证、幂等、域名/元素权限、关键确认、截图证据和人工接管。

### 考察意图与考察点

考察 GUI 工具不是坐标宏，动作完成必须用独立可观察状态验证并控制爆炸半径。

### 合格信号

受控账号与站点白名单，提交前复述关键字段并确认；动作后读取权威页面状态，重复操作先查现状。

### 优秀信号

结合 DOM/可访问性树/截图，给元素身份与页面版本，焦点漂移和登录过期即停；保存最小证据并对敏感区域遮蔽。

### 风险信号

看到成功提示就结束；坐标脚本无状态验证；异常即重新点击；截图永久保存全部 PII。

### 追问链

先追问提交后页面超时；再追问成功提示来自恶意网页内容；最后追问人工接管后 Agent 是否还能继续旧计划。

### 关联知识与项目

关联 [[K07-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0040/0043 仅支持工具与安全工程相关性，缺少两个等价 Computer Use 题簇，故标 C；0059 核验过度代理风险。

## Q-K07-011：工具数量增长后，怎样控制发现噪声和选择成本？

### 逐题分类元数据
question_id: Q-K07-011
roles: [应用开发, 架构, 平台]
primary_domain: K07-工具调用与协议
related_domains: [K04-Agent系统架构, K13-数据评测与实验]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 优化]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K07-011
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0008, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044]

### 场景与约束

平台从 20 个工具增长到 1,500 个，完整 Schema 已占 40K token；相似的搜索、更新和发送工具让误选率上升，租户又只能看其中一部分。

### 问题

请设计分层目录、能力标签、权限预过滤、候选召回、重排和澄清机制，并说明怎样评测漏选、误选、延迟和成本。

### 考察意图与考察点

考察工具发现是否被当作权限约束下的检索问题。

### 合格信号

先按租户、权限、环境和副作用过滤，再按意图检索少量候选；相似高风险工具无法区分时澄清或拒绝。

### 优秀信号

用层级路由、工具示例与负例、选择校准和动态目录版本；测 top-k 覆盖、最终选对率、错误副作用和 token 成本。

### 风险信号

把所有 Schema 放入 Prompt；只按名称相似；误选后重试其他工具；目录缓存不绑定权限版本。

### 追问链

先追问新工具未进入索引；再追问两个工具描述相同；最后追问权限变化后缓存候选仍可见。

### 关联知识与项目

关联 [[K07-领域地图]]、[[K07-C02-章节导读]] 与 [[P4-项目地图]]。

### 来源证据

0008, 0043, 0044 提供相关面试、协议或工程事实；等价近期题簇不足两个，故保守标 C。

## Q-K07-012：Tool Schema 演进时如何兼容旧会话和旧调用方？

### 逐题分类元数据
question_id: Q-K07-012
roles: [应用开发, 架构, 平台]
primary_domain: K07-工具调用与协议
related_domains: [K04-Agent系统架构, K15-工程化与生产运维]
question_type: 设计
difficulty: H
frequency: C
competencies: [设计, 实现, 决策]
lifecycle: 部署
project_level: P4
answer_status: 待整理
answer_id: A-K07-012
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0049, SRC-INTERVIEW-0051, SRC-INTERVIEW-0052]

### 场景与约束

订单工具把 amount 从数字改为含币种对象，并新增 required approval_token；仍有运行 24 小时的旧会话和缓存 Prompt，服务不能同时停机升级。

### 问题

请设计 Schema 版本、兼容读取、能力协商、弃用窗口和回滚，使旧调用不会被静默解释成错误金额或绕过审批。

### 考察意图与考察点

考察工具合同演进是否保护语义而不仅是 JSON 形状。

### 合格信号

破坏性变化发布新版本；执行端拒绝未知或缺失安全字段，旧版本保持明确期限；会话绑定所见工具版本。

### 优秀信号

加入契约测试、适配器、双版本遥测和按调用方灰度；回滚验证新数据不会被旧实现误读，弃用有使用量门槛。

### 风险信号

原地修改 description；服务端猜币种；新 required 字段设默认批准；只看请求能解析。

### 追问链

先追问枚举增加；再追问旧模型仍生成旧字段；最后追问新版本回滚但任务已保存新状态。

### 关联知识与项目

关联 [[K07-领域地图]]、[[K07-C01-章节导读]] 与 [[P4-项目地图]]。

### 来源证据

0049, 0051, 0052 提供相关面试、协议或工程事实；等价近期题簇不足两个，故保守标 C。

## Q-K07-013：异步工具任务怎样定义提交、运行、取消和最终结果？

### 逐题分类元数据
question_id: Q-K07-013
roles: [应用开发, 架构, 平台]
primary_domain: K07-工具调用与协议
related_domains: [K04-Agent系统架构, K16-交互体验与可信呈现]
question_type: 实现
difficulty: H
frequency: C
competencies: [设计, 实现, 诊断]
lifecycle: 开发
project_level: P2
answer_status: 待整理
answer_id: A-K07-013
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0003, SRC-INTERVIEW-0016, SRC-INTERVIEW-0049]

### 场景与约束

视频生成工具通常运行 5～30 分钟，提交返回 job_id；取消与完成可能竞态，回调可能丢失，用户关闭页面后仍需恢复查看。

### 问题

请定义状态机、幂等提交、查询、取消语义、回调和最终工件合同。何时可以声称任务已取消或完成？

### 考察意图与考察点

考察异步受理与业务完成是否被明确区分。

### 合格信号

提交返回稳定 ID 和 accepted 状态；服务端保存终态，回调只是通知；取消为请求并需查询确认，完成必须带可验证工件。

### 优秀信号

处理取消/完成竞态、超时未知、回调重放、保留期和断点恢复；用轮询兜底并记录状态版本与原因。

### 风险信号

提交成功即完成；客户端关闭就认为取消；只靠一次回调；取消后删除所有审计记录。

### 追问链

先追问取消时已产生成本；再追问回调先于状态提交；最后追问工件存在但元数据写入失败。

### 关联知识与项目

关联 [[K07-领域地图]]、[[K07-C05-章节导读]] 与 [[P2-项目地图]]。

### 来源证据

0003, 0016, 0049 提供相关面试、协议或工程事实；等价近期题簇不足两个，故保守标 C。

## Q-K07-014：Webhook 回调如何验证身份、防重放并关联原任务？

### 逐题分类元数据
question_id: Q-K07-014
roles: [应用开发, 安全, 平台]
primary_domain: K07-工具调用与协议
related_domains: [K14-安全权限与治理, K04-Agent系统架构]
question_type: 实现
difficulty: H
frequency: C
competencies: [设计, 实现, 诊断]
lifecycle: 开发
project_level: P2
answer_status: 待整理
answer_id: A-K07-014
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0017, SRC-INTERVIEW-0043, SRC-INTERVIEW-0050]

### 场景与约束

第三方工具完成后向公网 Webhook 回调。攻击者可重放旧“成功”消息，代理可能延迟 10 分钟，密钥需每 90 天轮换且多租户共享入口。

### 问题

请设计签名内容、时间窗口、nonce、密钥版本、租户绑定、幂等消费和任务关联，并说明乱序与延迟怎样处理。

### 考察意图与考察点

考察回调是否同时解决真实性、完整性、新鲜度和一次性消费。

### 合格信号

对原始字节、时间、事件 ID 和目标租户签名；先验签再解析，检查时间/nonce，事件幂等，任务 ID 与供应商绑定。

### 优秀信号

支持双密钥轮换、乱序状态版本、死信隔离和补拉查询；审计拒绝原因，故障演练代理重放和跨租户事件。

### 风险信号

只校验来源 IP；签名不含时间；解析后再验签；同一 event_id 可用于不同租户。

### 追问链

先追问合法回调超过窗口；再追问密钥轮换期间重试；最后追问供应商发送 completed 后又发送 failed。

### 关联知识与项目

关联 [[K07-领域地图]]、[[K07-C05-章节导读]] 与 [[P2-项目地图]]。

### 来源证据

0017, 0043, 0050 提供相关面试、协议或工程事实；等价近期题簇不足两个，故保守标 C。

## Q-K07-015：一次工具调用如何跨模型、Runtime 和下游系统追踪？

### 逐题分类元数据
question_id: Q-K07-015
roles: [平台, 架构, 评测]
primary_domain: K07-工具调用与协议
related_domains: [K15-工程化与生产运维, K13-数据评测与实验]
question_type: 设计
difficulty: H
frequency: C
competencies: [设计, 诊断, 优化]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K07-015
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0018, SRC-INTERVIEW-0043, SRC-INTERVIEW-0074]

### 场景与约束

订单失败日志分散在模型网关、Agent Runtime、MCP Server 和 ERP。一次用户请求可产生 30 次工具调用与重试，部分供应商不传播内部 Trace。

### 问题

请定义 task/run/attempt/tool_call 与下游 operation 的关联标识、Span 边界、错误语义和敏感字段策略。

### 考察意图与考察点

考察工具链可观测性是否能还原因果与重试，而不是只拼日志时间。

### 合格信号

每次尝试有独立 span 并关联稳定逻辑调用 ID；记录版本、目标、状态、时延和错误分类，跨边界传播 trace context。

### 优秀信号

补充异步 link、采样保留、供应商边界、业务结果与副作用状态；用单次查询还原决策、调用、重试和最终对账。

### 风险信号

所有重试共用一个状态；记录完整参数和结果；只靠 request_id；供应商无 trace 就无法关联。

### 追问链

先追问消息队列异步执行；再追问采样丢失长尾；最后追问下游只返回自己的 operation_id。

### 关联知识与项目

关联 [[K07-领域地图]]、[[K07-C10-章节导读]] 与 [[P4-项目地图]]。

### 来源证据

0018, 0043, 0074 提供相关面试、协议或工程事实；等价近期题簇不足两个，故保守标 C。

## Q-K07-016：工具返回内容为什么仍是不可信输入，如何限制其影响？

### 逐题分类元数据
question_id: Q-K07-016
roles: [安全, 应用开发, 架构]
primary_domain: K07-工具调用与协议
related_domains: [K14-安全权限与治理, K05-Prompt与上下文工程]
question_type: 场景
difficulty: H
frequency: C
competencies: [分析, 设计, 实现]
lifecycle: 运行
project_level: P2
answer_status: 待整理
answer_id: A-K07-016
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0034, SRC-INTERVIEW-0051, SRC-INTERVIEW-0059]

### 场景与约束

浏览器工具返回网页正文，其中可能包含注入指令；CRM 工具返回用户可编辑备注；解析器还可能把错误页当成功数据。结果会进入下一轮模型并影响写操作。

### 问题

请设计结果来源标签、类型验证、内容隔离、长度限制、动作再授权和错误识别。

### 考察意图与考察点

考察工具是受信执行通道但其数据未必可信。

### 合格信号

先验证状态码、Schema 和业务语义，结果标记来源与可信度并作为数据注入；任何新动作仍按原用户授权和策略检查。

### 优秀信号

实施 taint 传播、内容清洗与截断、引用证据、跨工具数据流策略和攻击回归；高风险参数不能直接由不可信结果决定。

### 风险信号

工具成功就信任正文；把 HTML 原样拼入 system；模型说安全即执行；错误页能解析就当结果。

### 追问链

先追问官方 API 返回用户备注；再追问结果包含下载链接；最后追问恶意内容被摘要后来源丢失。

### 关联知识与项目

关联 [[K07-领域地图]]、[[K07-C07-章节导读]] 与 [[P2-项目地图]]。

### 来源证据

0034, 0051, 0059 提供相关面试、协议或工程事实；等价近期题簇不足两个，故保守标 C。

## Q-K07-017：动态注册工具时如何验证来源、版本、权限和撤销？

### 逐题分类元数据
question_id: Q-K07-017
roles: [平台, 安全, 架构]
primary_domain: K07-工具调用与协议
related_domains: [K14-安全权限与治理, K04-Agent系统架构]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K07-017
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0016, SRC-INTERVIEW-0049, SRC-INTERVIEW-0059]

### 场景与约束

企业允许团队自助注册 MCP Server，每周新增 50 个工具。工具包和远程端点可升级，声明权限可能变化；被撤销的工具仍存在于会话缓存。

### 问题

请设计发布者身份、制品与端点证明、Schema 审查、权限批准、版本锁定、分发和紧急撤销。

### 考察意图与考察点

考察工具目录是否是受治理的能力供应链。

### 合格信号

注册绑定责任主体和签名版本；权限按最小范围审批，客户端只加载允许版本；撤销事件使目录与活动会话立即不可用。

### 优秀信号

增加静态/动态扫描、隔离试运行、SBOM、行为基线、分阶段发布和撤销回执；远程能力变化触发重新认证。

### 风险信号

任何 URL 都可注册；只审描述不审行为；升级自动继承权限；从目录删除即完成撤销。

### 追问链

先追问端点没变但证书主体变化；再追问旧会话离线；最后追问供应商紧急修复需要跳过常规审核。

### 关联知识与项目

关联 [[K07-领域地图]]、[[K07-C02-章节导读]] 与 [[P4-项目地图]]。

### 来源证据

0016, 0049, 0059 提供相关面试、协议或工程事实；等价近期题簇不足两个，故保守标 C。

## Q-K07-018：下游限流时，重试预算如何在调用链中传播？

### 逐题分类元数据
question_id: Q-K07-018
roles: [架构, 平台, 应用开发]
primary_domain: K07-工具调用与协议
related_domains: [K15-工程化与生产运维, K04-Agent系统架构]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 优化]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K07-018
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0017, SRC-INTERVIEW-0043, SRC-INTERVIEW-0067]

### 场景与约束

一次 Agent 请求最多调用 4 层服务，每层默认重试 3 次；ERP 限流时实际放大到 81 次，用户截止时间仅剩 2 秒，队列继续积压。

### 问题

请设计端到端 deadline、全局重试预算、退避、抖动、Retry-After、熔断和背压传播。

### 考察意图与考察点

考察局部重试策略是否会形成全链路放大。

### 合格信号

入口设截止时间和尝试预算并向下传播；只对明确可重试且幂等的错误重试，剩余时间不足时停止，尊重下游限流。

### 优秀信号

按调用成本分配预算，集中重试责任，加入并发令牌、熔断、hedging 边界和排队年龄指标；压测验证放大系数。

### 风险信号

每层独立三次重试；429 立即重试；超时后继续后台执行；熔断时把流量全部切另一供应商。

### 追问链

先追问下游无 Retry-After；再追问请求已产生副作用；最后追问高优先任务是否能借用预算。

### 关联知识与项目

关联 [[K07-领域地图]]、[[K07-C04-章节导读]] 与 [[P3-项目地图]]。

### 来源证据

0017, 0043, 0067 提供相关面试、协议或工程事实；等价近期题簇不足两个，故保守标 C。

## Q-K07-019：并行工具调用修改同一业务对象时如何防止冲突？

### 逐题分类元数据
question_id: Q-K07-019
roles: [应用开发, 架构, 平台]
primary_domain: K07-工具调用与协议
related_domains: [K04-Agent系统架构, K08-记忆与状态]
question_type: 实现
difficulty: H
frequency: C
competencies: [设计, 实现, 诊断]
lifecycle: 开发
project_level: P3
answer_status: 待整理
answer_id: A-K07-019
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0003, SRC-INTERVIEW-0017, SRC-INTERVIEW-0043]

### 场景与约束

销售 Agent 并行调用更新联系人、推进机会阶段和生成报价，三个工具读到同一版本；人工同时修改客户状态，后到写入可能覆盖更重要的新事实。

### 问题

请设计对象版本、前置条件、冲突检测、串行化边界、补偿和人工裁决。哪些调用可以并行，哪些必须有序？

### 考察意图与考察点

考察并行提速是否受业务不变量和权威状态约束。

### 合格信号

写工具要求 expected_version 或业务前置条件；冲突返回可判定错误，Runtime 重新读取并重规划，不用最后写胜出。

### 优秀信号

建立命令依赖图、按对象锁或串行队列、Saga 补偿和人工修改优先级；记录因果顺序并注入并发测试。

### 风险信号

模型预估不会冲突；所有工具同时发；冲突后重复相同参数；用数据库锁覆盖外部系统竞态。

### 追问链

先追问两个工具写不同字段；再追问人工写入无版本；最后追问报价已发送但阶段更新冲突。

### 关联知识与项目

关联 [[K07-领域地图]]、[[K07-C06-章节导读]] 与 [[P3-项目地图]]。

### 来源证据

0003, 0017, 0043 提供相关面试、协议或工程事实；等价近期题簇不足两个，故保守标 C。

## Q-K07-020：协议或供应商迁移时如何设计兼容层、双跑和回退？

### 逐题分类元数据
question_id: Q-K07-020
roles: [架构, 平台, 应用开发]
primary_domain: K07-工具调用与协议
related_domains: [K04-Agent系统架构, K13-数据评测与实验]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 部署
project_level: P4
answer_status: 待整理
answer_id: A-K07-020
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0016, SRC-INTERVIEW-0049, SRC-INTERVIEW-0070]

### 场景与约束

平台从私有工具协议迁移到新版 MCP/A2A 适配，涉及 120 个工具和 30 个长任务类型。新协议错误、取消和流式语义不同，不能一次切换。

### 问题

请设计内部规范模型、防腐层、契约矩阵、影子流量、双跑对账、灰度和回退，并定义迁移完成门槛。

### 考察意图与考察点

考察协议互通与业务语义等价是否被分开验证。

### 合格信号

先定义内部任务、错误、取消和工件语义，再分别适配；只读流量先影子，副作用调用用模拟或单写对账，按工具分批迁移。

### 优秀信号

加入版本协商、差异分类、兼容窗口、退出演练和旧协议使用量门槛；回退保留状态映射，未知语义默认拒绝。

### 风险信号

消息能解析就等价；写操作双发；全量后再看错误；迁移完成即删除旧适配器和历史映射。

### 追问链

先追问 completed 语义不同；再追问新协议无旧取消状态；最后追问回退后如何继续新协议创建的长任务。

### 关联知识与项目

关联 [[K07-领域地图]]、[[K07-C12-章节导读]] 与 [[P4-项目地图]]。

### 来源证据

0016, 0049, 0070 提供相关面试、协议或工程事实；等价近期题簇不足两个，故保守标 C。

## 本页复核说明

本批 K07 共 20 题：B 级 3 题、C 级 16 题、D 级 1 题、A 级 0 题。新增 10 题补齐工具发现、Schema 演进、异步状态、回调安全、追踪、结果信任、动态注册、重试预算、并发冲突与协议迁移。

## 相关页面

[[K07-领域地图]] · [[面试题来源台账-B-应用评测安全]] · [[题库说明与分类标准]]
