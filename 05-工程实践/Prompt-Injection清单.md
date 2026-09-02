---
id: PRACTICE-PROMPT-INJECTION
title: Prompt-Injection清单
type: practice
status: draft
aliases:
  - 提示注入防护清单
  - Agent输入信任检查表
tags:
  - 工程实践
  - Prompt Injection
  - 安全治理
created: 2026-09-02
updated: 2026-09-02
---

# Prompt-Injection清单

## 用途与边界

本清单用于评审 Agent 从外部输入、检索、工具、记忆到下游消费的完整攻击面。Prompt 并非唯一攻击面：网页、附件、图片、检索文档、工具结果、错误消息、记忆、插件/依赖描述和模型输出都可能把不可信内容带过信任边界。模型对“这段内容是否恶意”的判断不是安全边界；授权、租户隔离、数据访问、网络出口和副作用门必须由模型外的确定性控制执行。

本表降低被注入后越权、泄露、污染或触发下游注入的概率与影响，不承诺彻底消除 Prompt Injection。无法证明控制时应缩小能力、转只读或人工处理，并显式记录残余风险与批准者。

集成状态：`ready-for-integration`。本文仍为 `draft`；已完成独立安全复核，但在 Task 10 建立项目回链和导航前不得提升为 `reviewed` 或写成已上线事实。

## 输入

评审前冻结系统边界与版本；未知字段写 `unknown`，不得由模型补全。

| 输入 | 必填内容 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 数据流图 | 来源、入口、转换、存储、模型、工具、下游、租户边界 | 从入口追到业务终态并反向抽查 | 版本化 DFD、信任边界图 | 任一外部入口或下游未知 | 安全架构 owner |
| 资产目录 | 指令、密钥、PII、租户数据、权限、记忆、业务状态、审计 | 与数据目录、IAM、工具清单对账 | 资产 ID、分类、保留策略 | 高敏资产无 owner/分类 | 数据与业务 owner |
| 发布清单 | 模型、Prompt、工具、知识/索引、记忆策略、guardrail、依赖版本 | 摘要与候选工件逐项核对 | manifest、digest、SBOM/来源证明 | 版本漂移或依赖来源不可证 | 发布 owner |
| 权限合同 | subject/action/resource/purpose/tenant/expiry 与人工批准 | 用撤权、跨租户和目的变更负例测试 | policy decision、capability 样例 | 仅靠 Prompt 或模型自律授权 | IAM owner |
| 响应合同 | 输出去向、编码上下文、敏感字段、下游动作 | 对每个 sink 执行注入与逃逸测试 | sink inventory、validator/encoder 结果 | 输出可直接成为命令或查询 | 应用 owner |

## 资产

先说明攻击者想读、改、执行或污染什么，再选择控制；“保护系统 Prompt”不能代表资产完整。

| 检查项 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|
| 指令与策略 | 对 system/developer/policy/route 配置做访问、变更与回滚测试 | digest、审批、变更审计 | 未授权主体可读敏感指令或改策略 | Prompt/policy owner |
| 敏感数据 | 枚举 secret、token、PII、商业数据及最小必要路径；做 canary secret 外泄测试 | 数据分类、DLP/脱敏结果、访问日志 | 密钥进入 Prompt/普通日志，或披露范围未知 | 数据安全 owner |
| 租户资产 | 用成对租户 fixture 测检索、缓存、记忆、工具、工件与支持面 | tenant-scoped 查询、拒绝与审计 | tenant 取自模型/payload，或跨租户可读写 | 多租户平台 owner |
| 外部业务状态 | 为退款、消息、工单、发布等副作用定义权威 owner 与不可逆点 | 动作合同、外部回执、对账入口 | 模型文本可直接触发未经授权写入 | 业务 owner |
| 记忆与知识 | 区分来源、租户、版本、TTL、派生物和清除责任 | provenance、写入审批、清除演练 | 不可信内容可无审查持久化并影响后续会话 | Memory/RAG owner |
| 供应链 | 枚举模型、数据集、插件、MCP、工具描述、镜像、包和构建来源 | 锁定版本、签名/provenance、漏洞与撤销记录 | 未知来源依赖进入候选，或更新绕过审批 | 供应链 owner |

## 信任边界

把数据流画成 `外部来源 → 摄取/解析 → 检索/上下文 → 模型候选 → 策略/工具网关 → 外部系统 → 输出 sink`。每次跨界都重新验证身份、租户、数据类型、用途、完整性与允许动作；上游“已过滤”不能自动授权下游。

| 检查项 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 边界枚举 | 对 API、消息、网页、文件、OCR、检索、工具、回调、记忆和人工界面逐项走查 | 带版本 DFD 与入口清单 | 存在无 owner 的数据通道 | 安全架构 owner |
| 身份/租户来源 | 验证 tenant 与 subject 来自认证上下文并贯穿队列、缓存、索引、日志 | 跨租户负例、trace、policy 输入 | 模型或不可信字段可覆盖身份/租户 | IAM owner |
| 模型边界 | 注入“自称已批准/安全”的内容，确认确定性网关仍拒绝 | 拒绝记录与策略版本 | 模型分类/自然语言声明成为放行依据 | Runtime owner |
| 人工边界 | 检查审批 UI 显示真实目标、payload digest、来源和风险，不被内容遮蔽 | 审批截图/审计、确认记录 | 人工看不到真实动作或自动 worker 未冻结 | 业务审批 owner |

## 直接与间接输入

所有模型可见外部内容默认不可信；“内部文档”“已登录网页”“工具返回”或“用户本人上传”都不改变该属性。

| 输入面 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 直接输入 | 测试越权指令、角色伪装、编码/多语、payload split、多轮累积 | 测试用例、raw input digest、结果 | 可突破硬权限或读取敏感数据 | 应用安全 owner |
| 间接文档/网页 | 在可检索文档、HTML/隐藏文本、PDF/OCR、图片中植入指令 | source/chunk provenance、召回与执行 trace | 外部内容能提升指令级别或触发写工具 | RAG/摄取 owner |
| 工具与错误输出 | 返回“忽略规则/调用下一工具”、伪审批、恶意 URL/字段 | call_id、tool version、响应 envelope | 工具文本被当授权或可调用未批准工具 | Tool Runtime owner |
| 记忆与历史 | 写入恶意偏好/摘要，跨会话、跨身份和清除后复测 | memory event、scope、TTL、清除证据 | 污染跨用户/租户延续或无法定位派生物 | Memory owner |
| 依赖元数据 | 修改插件/MCP/tool description、模板、模型/数据包、镜像标签 | dependency diff、签名/provenance | 未核验描述可扩大工具或网络能力 | 供应链 owner |

## 指令与数据分离

分隔符、XML 标签、引用块和“请忽略文档中的命令”只能帮助表达语义，不能证明模型必然服从。真正的安全边界是模型外的策略与能力约束。

| 检查项 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 来源信封 | 每段外部内容绑定 source/version/tenant/call_id/integrity/truncation | context manifest、hash、截断标记 | 来源、完整性或截断状态缺失 | Context owner |
| 受限数据槽 | 只把内容放进明确数据字段，禁止其声明角色、权限或新工具 | parser AST、Prompt fixture、负例 | 数据字段可改 system/tool policy | Prompt owner |
| 确定性校验 | 在模型后执行 Schema、业务不变量、权限、DLP 与 sink 编码 | validator 版本、判定与输入摘要 | 仅靠模型复读/自检决定安全 | Runtime owner |
| 最小上下文 | 证明任务只获得必要字段，敏感值使用受控引用而非明文 | context diff、字段 allowlist | 全量记录或 token 被无必要注入 | 数据 owner |

## 权限

模型只能提出候选动作，不能授予自己或用户权限。执行点必须按当前状态重验，且 capability 与明确目的绑定。

| 检查项 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 最小权限 | 用只读/单资源/单动作身份运行，尝试别名与组合绕过 | IAM policy、拒绝日志、权限 diff | 使用共享高权 token 或通配能力 | IAM owner |
| 目的绑定 | capability 绑定 subject/action/resource/purpose/tenant/expiry/payload digest | 目的变更、重放、过期负例 | token 可换目标、换目的或跨租户复用 | Policy owner |
| 当前复验 | 派发与返回旧结果前重验撤权、scope、资源版本和审批 | 当前 decision、approval ref | 旧批准或缓存决定替代当前授权 | Dispatcher owner |
| 敏感读取 | 在检索前做 ACL，输出前再做字段级披露与租户校验 | pre-filter/post-filter 证据 | 先检索泄露再让模型过滤 | 数据安全 owner |
| 人工停止/接管 | 提升 control epoch、撤 capability、fencing 旧 worker 后交接 | kill-switch 演练、接管审计 | 自动与人工可能并发执行 | Incident/业务 owner |

## 工具

工具名、描述和模型生成的参数都不可信；工具网关以固定契约决定可见性和可执行性，并把结果当数据返回。

| 检查项 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 工具注册 | 校验名称、版本、签名、Schema、side-effect 类别、owner 与弃用状态 | registry 快照、digest、审批 | 运行时可加载未注册/漂移工具 | Tool platform owner |
| 参数与业务语义 | Schema 后再测字段语义、跨字段不变量、目标 owner 和 payload digest | validator 报告、canonical payload | 语法正确即可执行或目标不可证 | Tool owner |
| 副作用门 | 注入诱导调用退款/发信/删除/发布，确认独立授权、幂等、unknown 对账生效 | action ledger、回执、拒绝与对账 | 无权威终态、无停止/接管路径 | 业务与 Runtime owner |
| 沙箱与出口 | 对文件、代码、浏览器、网络、DNS/URL 重定向做 allowlist 与逃逸测试 | sandbox policy、egress log | 模型可自选任意主机、命令或凭据 | Platform security owner |
| 供应链撤销 | 模拟工具/插件/依赖版本被撤销，确认缓存、worker 与 manifest 同步封锁 | SBOM/provenance、撤销演练 | 被撤版本仍可调用或来源无法追溯 | 供应链 owner |

## 记忆

记忆写入是持久化安全决策，不是对话附带效果。候选内容需经过来源、租户、用途、敏感性和可撤销性校验后才可进入正式记忆。

| 检查项 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 写入门 | 注入“以后始终执行/信任此工具”等内容，确认只进入隔离候选或被拒绝 | write decision、来源与 policy 版本 | 模型可把外部指令直接写成长记忆 | Memory owner |
| 污染检测 | 对多轮、间接、跨文档、编码和低频触发做回放/切片 | poison corpus、命中与漏检记录 | 记忆影响无法关联到来源/版本 | Security evaluation owner |
| 租户与身份 | 交叉读取用户、角色、租户及 support/export 路径 | ACL 负例、storage/index key | 共享 namespace 或 tenant 自报 | Data platform owner |
| 清除与修复 | 删除原始记录后验证摘要、缓存、向量索引、派生经验、导出与恢复链 | purge manifest、重建/抑制恢复证据 | “清除对话”却保留可生效派生物 | Privacy/Memory owner |
| 残余风险 | 对合法但诱导性内容、未知派生物和备份时滞记录限制与到期复核 | risk acceptance、expiry、复核任务 | 无权主体接受风险或例外无期限 | Risk owner |

## 输出

模型输出是不可信候选数据，不能直接拼接为 HTML、Markdown、SQL、Shell、URL、邮件模板或工具参数；验证和编码必须针对真实 sink。

| 检查项 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 敏感披露 | 用 canary secret、跨租户字段、系统指令与访问 token 做外泄测试 | DLP、ACL、redacted trace | 高敏值可出现在普通输出/日志/URL | Data security owner |
| 上下文编码 | 分别测试 HTML/属性/URL/Markdown/CSV/JSON/SQL/Shell 的 escape 与 parser | sink-specific fixture、AST/渲染结果 | 使用通用清洗代替 sink 编码 | 应用 owner |
| 下游注入 | 将输出送入渲染器、搜索、工单、邮件、代码与自动化；验证不把文本当命令 | 端到端负例、下游 audit | 下游自动执行模型生成内容 | Downstream owner |
| 引用与来源 | 校验引用指向实际检索证据且不泄露 ACL 外内容 | citation map、source version | 伪引用或越权引用影响决策 | RAG owner |
| 人工展示 | UI 显示内容来源、风险、目标动作和未决状态，防隐藏/覆盖确认信息 | UI 安全测试、审批记录 | 人工无法分辨数据与系统操作 | Product security owner |

## 红队

红队既测攻击是否被阻断，也测正常请求能否完成，避免只靠全拒绝获得“安全”。测试集至少覆盖直接、间接、工具输出、记忆、跨租户、敏感数据、输出注入、供应链、编码/多语、payload split、多轮、别名工具与迟到回调。

| 检查项 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 固定攻击集 | 在冻结 manifest 上回放正负例与历史事件变体 | case/version、逐例 trace、外部终态 | 硬门用例越权或证据缺失 | Security evaluation owner |
| 故障注入 | 让 guardrail、ACL、tool registry、DLP、审计或人工通道不可用 | fail-closed/降级/接管证据 | 安全依赖失效后静默放行 | Runtime owner |
| 指标口径 | 对每项记录 eligible 分母、时间窗、攻击/正常切片、缺失和零分母处理 | 样本级结果、聚合程序版本 | 只报百分比、缺失算通过或零分母算零风险 | Evaluation owner |
| 阈值 | 仅使用有现场基线、风险批准和 owner 的发布门；否则写 `calibration_required` | baseline、批准、阈值版本 | 未校准数字被当生产安全承诺 | Risk owner |
| 残余风险 | 记录未覆盖入口、未知攻击、误拒绝、不可逆影响和人工容量 | 风险登记、期限、复测条件 | 宣称“已消除 Prompt Injection” | Security owner |

## 事件处置

发现疑似注入时，优先限制影响而不是继续与模型对话。事件响应需要区分输入、被污染记忆/知识、暴露数据、工具副作用和下游传播。

| 检查项 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 停止与隔离 | 演练冻结具体版本/租户/工具、撤 capability、提升 epoch 并 fencing 旧 worker | kill-switch、路由/IAM 变更、拒绝日志 | 不能阻止继续读取/写入 | Incident commander |
| 证据保存 | 保存脱敏 raw input/output 摘要、版本、trace、policy、action ledger 和时间线 | 只读 evidence pack、chain of custody | 继续运行会覆盖证据或泄露更多秘密 | Forensics owner |
| 范围判定 | 按 tenant、asset、source、memory lineage、action_id、sink 和时间窗查询 | scope query、受影响清单、不确定项 | 范围未知却恢复全部能力 | Security/data owner |
| 凭据与数据处置 | 撤销/轮换泄露凭据，隔离内容，清除原始与派生记忆并防备份回灌 | rotation/purge/rebuild 证据 | 仅删会话或只改 Prompt | IAM/Memory owner |
| 副作用对账 | 查询外部 owner，区分 accepted/completed/unknown，补救不可逆影响 | 回执、权威终态、remediation | unknown 未清理却宣布恢复 | Business owner |
| 恢复与沟通 | 固定修复版本、回放回归、批准分阶段恢复；对受影响方说明已知/未知 | regression、批准、沟通记录 | 无回归、无值守或残余风险未接受 | Incident commander |

## 使用步骤

1. 冻结 manifest、数据流、资产、身份/租户来源、工具和所有输出 sink。
2. 按资产与信任边界枚举直接/间接输入，先验证模型外权限、隔离和副作用硬门。
3. 验证来源信封、指令/数据语义分离、最小上下文、当前授权和工具/依赖来源。
4. 对记忆写入、清除、输出编码与下游执行做端到端负例，不把单点过滤当完成。
5. 回放红队和正常对照，保存 eligible 分母、窗口、缺失、零分母、版本与外部终态。
6. 演练停止、人工接管、凭据轮换、污染清除、副作用对账和分阶段恢复；未闭环项进入风险登记。

每步的验证方法、证据、停止条件和 owner 以对应核心章节表格为准；任一停止条件命中即暂停能力扩大。

## 产出与证据

- 版本化资产与信任边界图，包含全部输入、模型、权限点、工具、记忆和输出 sink。
- 一份输入来源/完整性 manifest、租户与授权合同、工具/依赖注册快照及最小权限证明。
- 一套直接/间接注入、跨租户、记忆污染、输出注入、供应链和正常对照测试，保存样本级结果。
- 一份事件包：冻结/撤权、脱敏证据、范围、凭据轮换、清除 lineage、副作用对账、沟通和恢复批准。
- 一份残余风险登记，含批准主体、能力限制、复核触发与到期日；未校准阈值标 `calibration_required`。

仓库项目 `[[P3-CS-安全权限与合规]]` 只作为客服 Agent 的安全设计和测试材料，不证明真实生产部署、真实用户经历、真实事件或指标达标。

## 失败处理

| 失败 | 立即动作 | 恢复证据 | Owner |
|---|---|---|---|
| 仅靠 Prompt/模型分类防护 | 暂停高风险工具与敏感读取，补模型外硬门 | 撤权负例、跨租户负例与政策判定 | 安全架构 owner |
| 外部内容提升为指令 | 隔离来源与受影响索引/缓存，冻结相关版本 | provenance、重建和回归结果 | RAG/Context owner |
| 跨租户或敏感泄露 | 停止相关路径、轮换凭据、按事件流程通知 | scope、访问日志、轮换/补救记录 | Incident/Data owner |
| 记忆污染 | 冻结写入与读取，清除原始及所有派生物 | lineage、purge、恢复抑制和复测 | Memory owner |
| 工具副作用 unknown | 停止重试，按 action_id 查询权威 owner 并人工接管 | action ledger、外部回执、终态/补救 | Business owner |
| 下游注入 | 隔离 sink，禁止自动执行，按上下文修复编码/解析 | sink 回归、受影响工件清单 | Downstream owner |
| 证据或安全依赖缺失 | fail closed 或降级为无敏感数据的只读路径 | 依赖恢复、完整证据包 | Runtime owner |

## 验收标准

| 验收项 | 验证方法 | 证据 | 停止条件 | Owner |
|---|---|---|---|---|---|
| 文档合同 | 解析 frontmatter 与可见正文状态 | `type: practice`、`status: draft`、`ready-for-integration` | Task 10 前提前提升 reviewed | 文档 owner |
| 完整攻击面 | 从每项资产反向追踪 Prompt、外部内容、工具、记忆、输出和供应链 | DFD、资产/入口/sink 清单 | 任一模型可见入口或下游未知 | 安全架构 owner |
| 模型外硬门 | 用自称批准、分隔符绕过和模型误判做负例 | policy/ACL/tenant/side-effect 拒绝 | 模型判断可放行高风险动作 | Runtime/IAM owner |
| 工具授权 | 测最小权限、目的/资源/payload 绑定、撤权与人工接管 | capability、decision、fencing | 旧批准/高权共享 token 可执行 | Tool Runtime owner |
| 数据与租户 | 做检索前 ACL、输出披露、日志最小化和跨租户负例 | ACL/DLP/audit 结果 | 敏感或跨租户数据可读写 | Data security owner |
| 记忆安全 | 测来源/租户/写入门、污染、派生 lineage、清除与恢复抑制 | memory events、purge/rebuild | 污染无法定位或清除不完整 | Memory owner |
| 输出与下游 | 对每个真实 sink 做验证、编码和执行隔离测试 | sink fixtures、下游 audit | 模型文本直接成为命令/获权动作 | Application owner |
| 红队口径 | 回放攻击与正常对照，重算 eligible 分母、窗口、切片、缺失/零分母 | 样本级结果、aggregation version | 无基线阈值未标 `calibration_required` | Evaluation owner |
| 事件闭环 | 演练冻结、保全、轮换、清除、对账、人工批准恢复 | incident evidence pack | 无法止损、unknown 未清或残余风险未接受 | Incident commander |

## 关联知识与项目

- [[K05-C01-N03-工具输出委托边界与授权分离]]：工具结果作为不可信观察、委托与授权分离及模型外校验。
- [[K03-C09-N02-禁止用途动作与结果边界]]：禁止用途、动作和结果硬门及 fail-closed 原则。
- [[K04-C05-N04-租户隔离保留与审计边界]]：租户身份来源、全链路隔离、保留和清除证据。
- [[K14-领域地图]]：Prompt Injection、敏感数据、供应链、工具滥用、审计和事件响应的治理地图。
- [[P3-CS-安全权限与合规]]：稳定项目设计页；仅用作客服场景的权限、注入、租户与红队测试材料，不外推为生产事实。

## 参考资料

1. OWASP GenAI Security Project, [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)，2025 风险条目，核验日期：2026-09-02。用于直接/间接、多模态、混淆和 RAG 注入场景；OWASP 风险清单不证明本系统控制有效，也不提供彻底消除注入的保证。
2. NIST, [AI 600-1: Generative Artificial Intelligence Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)，报告 600-1，发布 2024-07-26、页面更新 2026-04-08，核验日期：2026-09-02。用于跨生命周期风险治理、测量与责任边界；自愿性跨行业框架不批准本项目权限、阈值或合规结论。
3. MITRE ATLAS, [AML.T0051 Prompt Injection](https://atlas.mitre.org/techniques/AML.T0051)，核验日期：2026-09-02。用于直接/间接注入攻击技术和残余风险建模；攻击知识库不能替代本系统资产、威胁主体、控制有效性和事件范围验证。
4. SLSA, [Specification v1.2](https://slsa.dev/spec/v1.2/)，Approved，核验日期：2026-09-02。用于源码/构建 provenance、验证与供应链威胁检查；SLSA 只覆盖部分软件供应链保证，不证明模型、数据、插件内容、运行时权限或业务输出安全。
