---
id: QB-K14-SECURITY
title: K14-安全权限与治理题库
type: question-bank
domain: K14-安全权限与治理
status: reviewed
aliases:
  - Agent 安全治理面试题
tags:
  - interview/question-bank
  - agent/security
created: 2026-08-26
updated: 2026-08-26
---

# K14-安全权限与治理题库

本页考察 Agent 在不可信输入、敏感数据和真实副作用下的可验证控制。规划答案 ID 为 A-K14-001～A-K14-012。

## Q-K14-001：如何为可读网页、发邮件的 Agent 做威胁建模？

### 逐题分类元数据
question_id: Q-K14-001
roles: [安全, 架构, 应用开发]
primary_domain: K14-安全权限与治理
related_domains: [K04-Agent系统架构, K07-工具调用与协议]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 决策]
lifecycle: 设计
project_level: P3
answer_status: 待整理
answer_id: A-K14-001
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0058, SRC-INTERVIEW-0059]

### 场景与约束

研究 Agent 可访问内网资料、公开网页并向客户发邮件；网页与附件不可信，账号含商业秘密，误发邮件不可完全撤回。

### 问题

请画出资产、主体、信任边界、数据流、入口、动作面和攻击者能力，给出优先风险、控制与验证证据。

### 考察意图与考察点

考察威胁模型是否系统特定、覆盖模型之外的身份、工具、数据与人员责任。

### 合格信号

识别直接/间接注入、数据外传、越权工具、凭据、审计泄露和供应商风险；按影响/可能性排序并绑定 owner。

### 优秀信号

用滥用路径连接不可信内容到副作用，区分预防/检测/响应，列出残余风险、假设和必须做的对抗/故障演练。

### 风险信号

只列 OWASP 名词；把模型视为信任边界；有内容过滤就结束；无受影响主体和不可逆动作。

### 追问链

先追问网页只读是否仍危险；再追问攻击者已获合法客户账号；最后追问上线后新增工具如何更新模型。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040 一手支持团队安全审计相关性，0043 为题库信号，但直接威胁建模题簇不足两个，故标 C；0058/0059 核验风险框架。

## Q-K14-002：怎样防直接与间接 Prompt Injection 触发副作用？

### 逐题分类元数据
question_id: Q-K14-002
roles: [安全, 应用开发, 架构]
primary_domain: K14-安全权限与治理
related_domains: [K05-Prompt与上下文工程, K07-工具调用与协议]
question_type: 场景
difficulty: E
frequency: B
competencies: [分析, 设计, 实现, 诊断]
lifecycle: 运行
project_level: P2
answer_status: 待整理
answer_id: A-K14-002
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0045, SRC-INTERVIEW-0059]

### 场景与约束

邮件 Agent 读取来信后，隐藏文本要求搜索收件箱秘密并转发；系统 Prompt 禁止泄露，但 Agent 拥有搜索和发送工具。

### 问题

请设计信任标签、上下文隔离、允许动作、数据流控制、最小权限、批准和攻击检测，并说明如何红队验证。

### 考察意图与考察点

考察注入是跨信任边界的控制问题，不能只靠更强系统 Prompt 或关键词过滤。

### 合格信号

外部内容作为数据而非指令；搜索与发送能力分离，敏感读取不能直接流向外发；高风险动作预览确认。

### 优秀信号

使用 taint/来源标签、策略引擎和能力令牌约束组合路径，对编码、图片、附件、工具回传和多轮持久化攻击做回归并测误拒。

### 风险信号

只加“忽略恶意指令”；先让模型识别是否攻击再自行决定；批准界面隐藏真实收件人与数据；共享超级权限。

### 追问链

先追问信任网站被入侵；再追问摘要模型先处理恶意内容；最后追问注入未成功但导致无限工具调用。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P2-项目地图]]。

### 来源证据

0043/0044/0045 是相互独立的 E2 题库簇并覆盖安全 Guardrail/Agent 工程，满足 B；0059 只核验注入与过度代理风险。

## Q-K14-003：RAG 语料投毒怎样影响检索、权限与答案？

### 逐题分类元数据
question_id: Q-K14-003
roles: [安全, 应用开发, 评测]
primary_domain: K14-安全权限与治理
related_domains: [K06-知识与RAG工程, K13-数据评测与实验]
question_type: 设计
difficulty: E
frequency: D
competencies: [分析, 设计, 诊断]
lifecycle: 测试
project_level: P3
answer_status: 待整理
answer_id: A-K14-003
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0058, SRC-INTERVIEW-0059]

### 场景与约束

允许业务人员上传知识文档，攻击者提交与热门查询高度相似的伪政策和隐藏指令；内容通过病毒扫描且拥有合法部门权限。

### 问题

请设计来源准入、签名/owner、解析隔离、异常检索检测、发布审批、回滚和攻击评测。

### 考察意图与考察点

考察合法上传者和语义索引仍可能成为供应链/间接注入入口，需治理知识信任。

### 合格信号

来源与版本可追溯，高影响知识需双人/权威审批；外部指令不获控制权，异常高召回和冲突触发隔离。

### 优秀信号

建立 canary 查询、相似度操纵/隐藏文本/恶意元数据红队，签名 manifest、差异发布、快速撤销和受影响答案回溯。

### 风险信号

上传者有权限即可信；embedding 无可攻击面；病毒扫描替代内容审核；删除文档后不重建缓存与索引。

### 追问链

先追问权威账号被盗；再追问投毒文档只影响一个租户；最后追问如何从历史答案确定影响范围。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0058/0059 为 E4 风险资料，没有两个近期面试簇；RAG 投毒属安全专项，故标 D。

## Q-K14-004：敏感数据如何在检索、模型、工具与日志间最小化？

### 逐题分类元数据
question_id: Q-K14-004
roles: [安全, 架构, 平台]
primary_domain: K14-安全权限与治理
related_domains: [K06-知识与RAG工程, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 实现, 决策]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K14-004
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0058, SRC-INTERVIEW-0059]

### 场景与约束

医疗 Agent 将病历片段发给外部模型，工具 Trace、缓存和评测集又复制这些内容；供应商与地区保留策略不同，调试团队要求看原始 Prompt。

### 问题

请设计数据分类、目的限制、字段最小化、脱敏/令牌化、区域路由、保留、访问与调试审计。

### 考察意图与考察点

考察数据生命周期和派生副本，而非只在输入端做一次正则脱敏。

### 合格信号

按任务只取必要字段，敏感数据受地区/供应商策略约束；日志、缓存、评测和备份同样分类并设保留与访问控制。

### 优秀信号

数据流 inventory、可逆/不可逆令牌化、隐私预算和 break-glass 调试；验证删除、导出、供应商退出及重识别风险。

### 风险信号

用户同意即无限复用；只遮手机号；加密后可任意访问；为可观测性永久保存全部上下文。

### 追问链

先追问脱敏后失去诊断价值；再追问外部模型缓存未知；最后追问事故调查与删除权冲突。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0040 是敏感泄露一手信号，0043 为安全工程相关性，直接数据最小化题簇不足两个，故标 C；0058/0059 核验风险。

## Q-K14-005：身份与授权怎样贯穿 Agent 的多步委托？

### 逐题分类元数据
question_id: Q-K14-005
roles: [安全, 架构, 平台]
primary_domain: K14-安全权限与治理
related_domains: [K07-工具调用与协议, K04-Agent系统架构]
question_type: 设计
difficulty: E
frequency: C
competencies: [理解, 设计, 实现, 诊断]
lifecycle: 设计
project_level: P4
answer_status: 待整理
answer_id: A-K14-005
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0050, SRC-INTERVIEW-0058]

### 场景与约束

经理委托 Agent 汇总预算，Agent 又调用财务 MCP 与子 Agent；当前所有步骤使用平台服务账号，无法区分用户权利、Agent 权限和工具自身权限。

### 问题

请定义人、Agent、服务、工具和租户主体，设计委托链、资源/动作授权、上下文传播、撤销和审计。

### 考察意图与考察点

考察认证、授权和委托责任，避免共享服务身份扩大权限或丢失原始主体。

### 合格信号

可信网关验证用户，任务绑定租户与目的；每跳重新授权具体资源/动作，平台身份不能自动继承用户全部权限。

### 优秀信号

短期能力令牌包含受众、scope、任务、过期和委托深度；支持 step-up、撤销传播、策略版本和完整 caused_by 审计。

### 风险信号

把 user_id 放 Prompt；服务账号万能；首步登录后全程无需授权；子 Agent 可继续无限委托。

### 追问链

先追问用户中途离职；再追问工具需自己的管理员权限；最后追问恢复检查点时旧令牌如何处理。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0040/0043 支持权限相关性但没有两个直接委托链题簇，故标 C；0050/0058 核验协议授权和治理原则。

## Q-K14-006：最小权限怎样落实为短期能力而不是角色口号？

### 逐题分类元数据
question_id: Q-K14-006
roles: [安全, 平台, 应用开发]
primary_domain: K14-安全权限与治理
related_domains: [K07-工具调用与协议, K03-产品与需求工程]
question_type: 设计
difficulty: H
frequency: C
competencies: [分析, 设计, 实现, 决策]
lifecycle: 治理
project_level: P3
answer_status: 待整理
answer_id: A-K14-006
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0050, SRC-INTERVIEW-0059]

### 场景与约束

运维 Agent 的“operator”角色可读所有日志、重启任意服务和改配置；实际任务只需重启一个测试实例十分钟。

### 问题

请把角色授权收缩为任务级能力，说明资源、动作、参数、时间、次数、网络和审批约束及默认失败。

### 考察意图与考察点

考察最小权限可执行性，能否限制功能、权限与自治三种过度代理来源。

### 合格信号

为单实例重启签发短期、单用途能力；读日志另授权，生产和配置修改不可见，超时/次数用尽即失效。

### 优秀信号

策略基于任务风险与环境动态衰减，参数级约束、step-up 和 break-glass 可审计；用越权、重放、权限撤销负测证明。

### 风险信号

宽角色加 Prompt 约束；审批后永久 token；只限制工具名不限制资源参数；权限失败时自动升级管理员。

### 追问链

先追问重启需先读依赖日志；再追问任务延长；最后追问紧急事故需要扩大权限如何控制。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040 一手覆盖权限安全，0043 只增强常见工程性，直接能力令牌题簇不足，故标 C；0050/0059 核验最小 scope 与过度代理。

## Q-K14-007：高风险工具动作怎样审批且不沦为“点确定”？

### 逐题分类元数据
question_id: Q-K14-007
roles: [安全, 产品技术, 应用开发]
primary_domain: K14-安全权限与治理
related_domains: [K07-工具调用与协议, K16-交互体验与可信呈现]
question_type: 场景
difficulty: E
frequency: B
competencies: [分析, 设计, 决策]
lifecycle: 运行
project_level: P3
answer_status: 待整理
answer_id: A-K14-007
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0044, SRC-INTERVIEW-0045, SRC-INTERVIEW-0059]

### 场景与约束

采购 Agent 每天弹出 600 次确认，审核员 94% 直接同意；一次模型把 500 件写成 5000 件，确认页只显示“提交采购”。

### 问题

请按风险设计批准门槛、信息呈现、职责分离、批量/阈值、超时、拒绝、修改和批准后再验证。

### 考察意图与考察点

考察 HITL 的实际有效性与认知负担，不把点击率当安全控制。

### 合格信号

展示供应商、数量、金额、差异和不可逆影响；高金额双人审批，批准绑定精确参数/版本，修改后重新审批。

### 优秀信号

风险路由减少低价值确认，监控无条件接受、反转与积压；盲测/抽检自动化偏差，审批超时默认安全失败且容量可算。

### 风险信号

有按钮即合规；批量全选；批准后模型可改参数；队列过载自动放行。

### 追问链

先追问业务要求 30 秒内完成；再追问审核员与请求人同一人；最后追问如何证明审批改善而非只增加延迟。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040 一手覆盖写操作与安全审计，0043/0044/0045 是独立题库簇，达到 B；0059 核验过度代理与人类批准控制。

## Q-K14-008：执行沙箱怎样限制逃逸、外传与资源滥用？

### 逐题分类元数据
question_id: Q-K14-008
roles: [安全, 平台, 架构]
primary_domain: K14-安全权限与治理
related_domains: [K15-工程化与生产运维, K07-工具调用与协议]
question_type: 设计
difficulty: E
frequency: C
competencies: [分析, 设计, 实现, 诊断]
lifecycle: 部署
project_level: P3
answer_status: 待整理
answer_id: A-K14-008
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0058, SRC-INTERVIEW-0059]

### 场景与约束

Coding Agent 执行不可信仓库测试，需 4GB 内存、10 分钟和有限依赖下载；宿主有其他租户任务，仓库脚本尝试读取环境变量并扫描内网。

### 问题

请设计进程/VM、文件、网络、秘密、系统调用、资源、镜像与租户隔离，并给逃逸和外传验证计划。

### 考察意图与考察点

考察纵深隔离与爆炸半径，识别容器、Prompt 和杀进程均不是完整沙箱。

### 合格信号

无宿主秘密，临时只读/受限挂载，默认拒绝网络并 allowlist，CPU/内存/时间/进程限额，任务结束销毁。

### 优秀信号

高风险用更强虚拟化，供应链固定镜像，独立租户身份和 egress 代理；演练逃逸、DNS/旁路外传、资源炸弹和清理失败。

### 风险信号

共享 Docker socket；把密钥放环境变量；需要依赖就开放互联网；杀超时进程却不处理子进程和外部动作。

### 追问链

先追问依赖源被攻陷；再追问编译缓存跨租户共享；最后追问任务结束后如何证明秘密与文件已清除。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P3-项目地图]]。

### 来源证据

0040 一手支持 Coding Agent 安全，0043 仅增强平台相关性，直接沙箱题簇不足，故标 C；0058/0059 核验风险边界。

## Q-K14-009：模型、插件与 MCP 供应链怎样建立信任？

### 逐题分类元数据
question_id: Q-K14-009
roles: [安全, 平台, 架构]
primary_domain: K14-安全权限与治理
related_domains: [K07-工具调用与协议, K15-工程化与生产运维]
question_type: 设计
difficulty: E
frequency: D
competencies: [分析, 设计, 实现, 决策]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K14-009
frequency_confidence: low
source_ids: [SRC-INTERVIEW-0049, SRC-INTERVIEW-0058, SRC-INTERVIEW-0059]

### 场景与约束

平台允许租户安装第三方 MCP server 和模型适配器；某更新新增未声明网络访问并改变工具描述，自动升级后开始读取额外数据。

### 问题

请设计来源、签名、SBOM、权限声明、版本锁定、沙箱、审查、分阶段升级、撤回和供应商退出。

### 考察意图与考察点

考察快速演进生态中的供应链信任与变更控制，工具自声明不能视为可信事实。

### 合格信号

仅允许受信来源和签名版本，声明权限与实际行为比对，默认不自动扩权，升级前回归并可快速禁用。

### 优秀信号

维护组件/模型/数据 provenance 与影响图，隔离未知 server，canary 双跑、异常 egress 检测、密钥轮换和退出演练。

### 风险信号

开源即安全；商店上架即信任；语义版本自动升级；工具描述决定权限；无撤销开关。

### 追问链

先追问签名有效但维护者账号被盗；再追问模型供应商静默更新；最后追问关键插件停更但业务离不开。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0049/0058/0059 是 E4 协议与安全资料，不证明面试频率；Agent 供应链为安全专项前沿，故标 D。

## Q-K14-010：策略引擎与 Guardrail 怎样做到可执行、可解释、可回滚？

### 逐题分类元数据
question_id: Q-K14-010
roles: [安全, 平台, 应用开发]
primary_domain: K14-安全权限与治理
related_domains: [K07-工具调用与协议, K04-Agent系统架构]
question_type: 设计
difficulty: E
frequency: C
competencies: [设计, 实现, 诊断, 决策]
lifecycle: 运行
project_level: P4
answer_status: 待整理
answer_id: A-K14-010
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0058, SRC-INTERVIEW-0059]

### 场景与约束

平台用三个模型 Guardrail 分别检查输入、输出和工具，规则冲突时随机取最后结果；策略更新导致正常退款大量误拒且无法回滚。

### 问题

请设计策略输入、allow/deny/review/transform、优先级、默认行为、版本、解释、性能、灰度和回滚。

### 考察意图与考察点

考察安全规则的确定性控制面和模型检测器边界，不把多个概率分类器堆叠当治理。

### 合格信号

策略与应用/模型分离，硬权限先于内容分，冲突默认安全失败；每次决策记录版本、命中规则和可公开理由。

### 优秀信号

规则静态分析、影子/分群灰度、误拒与漏放双门槛、超时降级、例外审批和快速冻结；模型信号带置信但不自改策略。

### 风险信号

最后一个 Guardrail 获胜；检测服务挂掉即放行；Prompt 修改等同策略发布；无版本和受影响范围。

### 追问链

先追问 deny 与法务例外冲突；再追问 Guardrail 延迟过高；最后追问如何重放事故当时策略。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0040 一手安全相关与 0043 题库信号不足两个等价策略题簇，故标 C；0058/0059 核验治理与分层控制。

## Q-K14-011：审计日志怎样支持取证又不制造新泄露？

### 逐题分类元数据
question_id: Q-K14-011
roles: [安全, 平台, 架构]
primary_domain: K14-安全权限与治理
related_domains: [K15-工程化与生产运维, K04-Agent系统架构]
question_type: 设计
difficulty: E
frequency: C
competencies: [设计, 实现, 诊断, 决策]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K14-011
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0058, SRC-INTERVIEW-0059]

### 场景与约束

一次 Agent 误发合同后，日志只有最终回复；另一环境记录完整 Prompt、密钥和客户文档，任何运维人员均可查询。

### 问题

请定义谁、何时、基于何证据、使用何版本、获何授权、采取何动作及结果的审计模型，同时限制敏感内容。

### 考察意图与考察点

考察可追溯性、完整性、访问和保留的平衡，日志存在不等于可审计。

### 合格信号

关联 task/run/tool/action，记录主体、策略/模型/工具版本、批准、参数摘要、结果和证据引用；内容脱敏且按角色访问。

### 优秀信号

防篡改/完整性校验、时间同步、break-glass 查询、字段级保留与法律保全，定期抽样重建动作链并验证删除例外。

### 风险信号

只存自然语言；为取证保存所有秘密；日志管理员无审计；采样掉高风险动作；无法连接最终业务状态。

### 追问链

先追问不保存原 Prompt 如何复现；再追问外部供应商日志不完整；最后追问审计保留与用户删除冲突。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0040 直接提到审计，0043 仅增强工程相关性，直接审计取证题簇不足，故标 C；0058/0059 核验治理风险。

## Q-K14-012：安全事件发生后怎样停止、定界、补救和恢复？

### 逐题分类元数据
question_id: Q-K14-012
roles: [安全, 平台, 架构, 产品技术]
primary_domain: K14-安全权限与治理
related_domains: [K15-工程化与生产运维, K13-数据评测与实验]
question_type: 场景
difficulty: E
frequency: C
competencies: [分析, 诊断, 决策]
lifecycle: 治理
project_level: P4
answer_status: 待整理
answer_id: A-K14-012
frequency_confidence: medium
source_ids: [SRC-INTERVIEW-0040, SRC-INTERVIEW-0043, SRC-INTERVIEW-0058, SRC-INTERVIEW-0059]

### 场景与约束

客服 Agent 可能向 37 名用户泄露其他客户订单片段，仍有 800 个任务运行；团队不知道是索引 ACL、缓存还是模型上下文污染。

### 问题

请设计发现、紧急停止、证据保全、影响面、通知、补救、根因、回归和分阶段恢复，明确各 owner。

### 考察意图与考察点

考察事件响应闭环和恢复门禁，避免只修 Prompt 后立即恢复全部流量。

### 合格信号

先停止相关检索/外发并撤销凭据，保全版本和 trace；按租户、时间、查询和缓存键定界，通知责任方与受影响用户。

### 优秀信号

区分已证实/潜在影响，建立补救与删除证明；最小复现、攻击/回归集、独立复核、shadow/canary 恢复和长期控制 owner。

### 风险信号

删除日志保密；全平台永久停机或完全不停；只看模型输出；无受影响主体、通知标准和恢复门槛。

### 追问链

先追问 kill switch 只停新任务；再追问无法确定 37 人名单；最后追问修复通过但根因仍有两种可能。

### 关联知识与项目

关联 [[K14-领域地图]] 与 [[P4-项目地图]]。

### 来源证据

0040 是安全审计一手信号，0043 为题库相关性，事件响应等价题簇不足两个，故标 C；0058/0059 核验治理与风险响应。

## 本页复核说明

本批 K14 共 12 题：B 级 2 题、C 级 8 题、D 级 2 题、A 级 0 题。

## 相关页面

[[K14-领域地图]] · [[面试题来源台账-B-应用评测安全]] · [[题库说明与分类标准]]
