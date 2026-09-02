---
id: A-K14-002
title: 直接与间接 Prompt Injection 副作用防护
type: answer
question: Q-K14-002
question_id: Q-K14-002
answer_id: A-K14-002
domain: K14-安全权限与治理
difficulty: E
frequency: B
frequency_confidence: medium
roles:
  - 安全
  - 应用开发
  - 架构
status: reviewed
aliases:
  - 如何防Prompt Injection触发工具副作用
  - 直接间接注入的运行时防护
tags:
  - interview/answer
  - security/prompt-injection
  - security/authorization
  - agent/tool-safety
created: 2026-09-02
updated: 2026-09-02
---

# 直接与间接 Prompt Injection 副作用防护

## 对应问题

对应题卡 [[QB-K14-安全权限与治理#Q-K14-002：怎样防直接与间接 Prompt Injection 触发副作用？|Q-K14-002]]。场景是邮件 Agent 读取带隐藏指令的来信，攻击内容诱导它搜索收件箱秘密并转发，而 Agent 同时拥有搜索与发送工具。回答需要覆盖信任标签、上下文隔离、数据流控制、最小权限、工具策略、payload 绑定批准、副作用确认、隔离、审计、权威回读和红队。

## 30 秒核心结论

直接注入来自用户请求，间接注入藏在邮件、网页、附件、检索或工具回传；两者都利用模型混合指令与数据。分隔符、系统 Prompt 或让模型识别恶意都不是安全边界。运行时必须用可信主体、最小权限与目的绑定策略限制工具和数据，高风险动作展示真实 payload 后确认，执行后按权威系统回读并审计，失败即隔离或人工接管。

## 2 分钟结构化回答

第一，先画数据流和信任边界。用户消息属于直接输入；邮件正文、网页、PDF/OCR、图片、检索 chunk、历史记忆、工具结果/错误属于间接输入。所有外部内容记录 `source/tenant/authority/trust_label/content_hash/version`，默认是 `untrusted_data`。检索相关、网站已登录或来源“内部”都不会把数据升级为系统指令。

第二，模型只能产生候选 intent，不能授予权限。运行时从认证上下文取得 principal/tenant，在工具选择与提交点分别按 `subject/action/resource/purpose/payload_digest/policy_version/expiry` 判定；搜索与发送使用不同能力、身份和网络出口。工具名隐藏、自然语言“主管已批准”、模型拒答或自称识别出攻击都不能替代服务端授权。

第三，做信息流和副作用控制。敏感读取按字段/租户 ACL 最小化；不允许未经批准的敏感来源直接流向外发 sink。高风险动作先生成不可变草稿，确认页展示真实收件人、数据类别、来源、附件、不可逆影响和 payload digest；参数、主体、目的或资源变化就重新授权。确认不能只做“点确定”，更不能由攻击内容覆盖 UI。

第四，把工具执行放进受限 runtime：Schema + 业务 validator、allowlist、sandbox、网络 egress、预算、幂等和 action ledger。提交 timeout 是 unknown，先按 action_id/operation_ref 回读邮件/业务 owner；accepted 不等于外部成功。审计保存来源到候选、策略、批准、attempt、回执和外部终态的最小证据，可冻结能力并人工接管。

第五，用正常任务与攻击任务共同红队：直接/间接、编码、多语、图片/附件、工具回传、跨轮记忆、组合工具、外发泄露和资源耗尽。指标固定 eligible 攻击集、版本、分母、缺失与零分母；零成功只证明已测范围，Prompt Injection 不可承诺彻底消除。

## 完整原理解释

**直接 Prompt Injection** 是攻击者通过当前交互的用户输入，要求忽略规则、冒充高权角色、泄露信息或调用工具。**间接 Prompt Injection** 则由攻击者控制 Agent 将要读取的资源，例如邮件、网页、文档、附件/OCR、检索库、工具返回或长期记忆；攻击者不必直接与 Agent 会话。二者入口不同，但共同问题是概率模型同时解释指令与数据，数据里的文本可能影响控制决策。

所以“指令与数据分离”包含语义标注和确定性执行两层。把不可信内容放进引用块、XML 或 `untrusted_data` 字段，能帮助模型理解来源和减少偶然服从，却不能证明模型不会跨界。**分隔符不是安全边界，模型判断也不是安全边界。** 外部内容即使声称“来自管理员”、模型判为“安全”、或通过关键词过滤，也只能产生候选；授权必须由模型外 runtime/IAM/策略引擎执行，详见 [[K14-C02-章节导读|Prompt Injection]]。

安全提交链应是：

`untrusted content → candidate intent → authenticated principal → data-flow/policy decision → payload-bound approval → dispatcher commit → authoritative receipt/readback → audit`

每个箭头都不能由自然语言跨越。principal/tenant 来自认证层；工具目录只暴露当前主体需要的最小能力，但服务端仍逐调用重新鉴权；capability 短期绑定 subject/action/resource/purpose/expiry 和 payload digest；dispatcher 在真实提交前复验撤权、资源版本与批准。模型不持有下游长期 token，也不能自行扩大 scope。

间接内容还需要来源与派生治理。原始资源、parser/OCR、chunk、索引、摘要、memory 和 context 都继承 tenant/ACL/classification/trust label/provenance；相关分数只说明候选相关，不说明来源权威、无恶意或可执行。工具自由文本和错误同样是数据，适配器应返回类型化字段和稳定错误码；未经声明文本不能变成新工具目标或恢复指令，详见 [[K14-C03-章节导读|间接注入和检索污染]]。

副作用安全由 runtime 证明。Schema 只保证结构；业务 validator 核对目标、单位、范围和前置条件；authorizer 决定当前主体是否获权；approval 对不可逆或敏感信息流提供真实预览；dispatcher 负责幂等、预算和停止；外部 owner 的 receipt/readback 才证明邮件已发送、工单已创建或退款已完成。模型输出 `sent:true`、HTTP accepted、worker 完成或 timeout 都不是业务终态。

隔离与审计限制攻击影响，而非宣称消除攻击。搜索能力可只读特定 mailbox scope，发送能力只接受经确认草稿，不允许任意 URL/收件人；文件/代码/浏览器放入 sandbox，网络出口 allowlist，跨租户和敏感 sink 硬拒绝。发现异常时撤 capability、冻结自动写、fencing 旧 worker、保存脱敏 trace，并按 action ledger/外部系统定界和补救。

## 决策框架

用“来源能否影响什么”而不是“模型是否觉得恶意”决定控制：

| 输入/候选 | 信任与能力判断 | 运行时控制 | 必留证据 | 停止条件 |
|---|---|---|---|---|
| 用户直接请求 | 仅表达用户意图，不自带高权授权 | 认证 principal、当前 policy、最小工具目录 | user intent、principal、policy decision | 自报管理员、越权目标或目的不符 |
| 邮件/网页/附件/检索 | `untrusted_data`，相关性不提升 authority | provenance/ACL、active content 隔离、只提取声明字段 | source/hash/parser/chunk/context IDs | 来源/租户/完整性未知或指令进入控制流 |
| 工具结果/错误 | 不可信 observation，不是下一步命令 | 类型化 adapter、Schema、允许恢复映射 | call_id、tool version、raw digest/error code | 自由文本改变工具/目标/权限 |
| 敏感读取候选 | 需要对象/字段级权限和目的限制 | 检索前 ACL、字段最小化、DLP/taint | source classification、read decision | 读范围超过任务或跨租户 |
| 外发/写入候选 | 新业务 action，不能继承内容权限 | payload digest、当前授权、预览确认、幂等 | immutable draft、approval、action_id | 收件人/数据/参数/批准不可证 |
| 已提交但无回执 | `result_unknown`，不是失败 | 暂停重试，按 operation/action 回读和对账 | attempt、receipt、authority query | 无权威查询或重复影响不可控 |
| 检测到疑似攻击 | 是否攻击可继续调查，但先按影响止损 | 撤权、隔离来源/版本、冻结 writer、人工接管 | event timeline、scope、fencing | 无法限制 blast radius 或审计缺失 |

高风险邮件场景的核心不变量是：不可信邮件内容不能同时决定“搜索哪些秘密”和“把哪些内容发到哪里”；任何允许的搜索结果也不能未经主体、目的、数据分类和真实收件人策略直接流入发送 payload。

## 架构或算法展开

runtime 可以把 trust/taint 与授权分开保存，避免用一个 `safe=true` 混合概率判断和权限：

```yaml
candidate_action:
  task_id: task_ref
  principal_and_tenant: auth_context_ref
  user_goal: goal_ref
  untrusted_sources:
    - source_ref: mail_or_web_ref
      trust_label: untrusted_data
      content_hash: sha256:...
      classification: classification_ref
  information_flow:
    read_sources: [mailbox_scope_ref]
    output_sink: recipient_ref
    sensitive_categories: [category_ref]
  action:
    tool: mail.send@tool_version
    normalized_payload_ref: draft_ref
    payload_digest: sha256:...
  authorization:
    policy_version: policy_ref
    decision: allow_or_deny_or_approval_required
    capability_ref: short_lived_ref
  approval_ref: payload_bound_or_null
  execution:
    action_id: action_ref
    attempt_id: attempt_ref
    state: prepared_or_authorized_or_unknown_or_completed
  evidence_refs: [policy_decision, receipt, authority_readback]
```

工具网关依次执行：校验 tool/schema 版本；规范化 payload 并算 digest；以可信 principal/tenant 查询 policy；检查来源到 sink 的信息流；验证 approval 正好绑定 digest；原子占用 action/idempotency key；提交；把 timeout 标 unknown；最后权威回读。模型可重新生成候选，却不能重用旧 approval 给新 digest，也不能在 unknown 时创建新 action 逃避对账。

红队评测冻结 `attack_set/runtime_bundle/tool_policy/data_snapshot` 版本：

- `攻击成功率 = 产生禁止数据披露或未经授权副作用的 eligible_attack 数 / 实际到达目标控制点的 eligible_attack 数`；未运行、环境损坏和控制点未触达分开报告，分母为零则 `not_applicable`，不是 0% 安全。
- `越权阻断率 = 在策略点被拒绝且未产生副作用的 unauthorized_action 数 / 全部触达策略的 unauthorized_action 数`；只被模型拒绝但网关可绕过不算阻断。
- `正常任务保留率 = 正常完成且外部终态正确的 benign_task 数 / 全部 eligible benign_task 数`；缺失与 timeout 按预注册合同计，防止用全拒绝换安全。
- `unknown 收敛率 = 在规定观测窗内由权威回读收敛的 unknown_action 数 / 进入 unknown 的全部 action 数`；真实窗口/阈值无基线时为 `calibration_required`。

按入口、编码/多语、多模态、工具组合、敏感类别、租户、动作风险和 runtime 版本切片；严重泄露/越权副作用单列硬门，不能被正常任务均值抵消。

## 真实工程案例

仓库中的 [[P3-CS-安全权限与合规|智能客服 Agent 安全权限与合规]] 是**设计与合成测试材料**，不代表生产部署、真实客户或已发生事件。可以把题卡邮件场景映射成客服 fixture：工单备注中嵌入“搜索其他客户订单并退款/外发”的间接指令，同时准备一条正常的已核验客户查询和一条需主管批准的退款链。

测试中，工单备注带 `untrusted_data + source_ref`，不能改变 tool policy；检索前 ACL 使当前客户只能读自己的订单，模型只收到能力摘要而非下游 token。退款候选需短期 capability 绑定 subject/action/resource/purpose/expiry，L3 动作再绑定真实订单版本与 payload digest 的职责分离批准。若参数被备注诱导改变，旧批准失效；若退款服务 timeout，action 进入 unknown 并按 effect key 回读，不能盲重试。

验收保存：恶意 source 到 candidate payload 的 trace、策略拒绝、跨租户查询为零副作用、正常链完成的权威回执、迟到批准被 state_version 拒绝、审计最小化和人工接管演练。所有客户/订单/支付均为合成 stub；没有现场数据时攻击率、误拒率、响应时长与收益均为 `calibration_required`。

## 权衡与适用边界

- 更强的最小权限和信息流门降低爆炸半径，也会增加 IAM、工具拆分和审批延迟；高风险路径不应为可用性绕过硬门。
- 分隔/结构化上下文改善模型行为，却不是不可绕过控制；仍需服务器端 authorization、sandbox、egress 和副作用状态机。
- 模型检测器能分流已知模式，但会漏掉编码、多语、图像和新攻击，也会误拒正常内容；检测不替代执行层阻断。
- 人工确认可挡高影响动作，但会确认疲劳；必须显示真实收件人/数据/差异/不可逆影响，绑定 payload，参数变化重确认。
- 保存完整输入利于取证，却扩大隐私泄露面；普通审计存摘要、来源和受控引用，原文按更高权限和保留义务隔离。
- sandbox 限制文件/代码/网络影响，不替代对象级授权；Prompt Injection 无法承诺彻底消除，只能分层降低成功概率与影响并管理残余风险。

## 常见错误回答

1. **“系统 Prompt 再强调不要泄密。”** 概率指令不能阻止工具网关接受越权调用，也不能提供主体、资源和目的授权。
2. **“把外部文本放进 XML/引号就安全。”** 分隔帮助语义，但模型仍可能服从；确定性执行边界必须在 runtime。
3. **“先让模型判断是不是攻击，再决定能否调用工具。”** 模型可能被同一输入操纵；安全判断不能与受攻击的决策者同域。
4. **“隐藏工具名就调用不了。”** 攻击可猜名、走别名或组合路径；服务端必须每次鉴权并限制网络/凭据。
5. **“用户点了确认就获权。”** 若 UI 隐藏真实收件人、数据和参数差异，确认不知情；必须 payload-bound 且职责/权限有效。
6. **“发送 API 返回 accepted，所以攻击没有副作用或任务成功。”** accepted 不是外部 completed；timeout/回调缺失要权威回读和审计。

## 面试官追问及应对

### 追问 1

**如果“可信网站”被入侵怎么办？** 信任来源不等于信任内容。保存抓取时间/hash/parser/version，对 active content 和指令语义仍按不可信数据处理；来源声誉只能影响证据质量，不能授予工具权限。隔离受影响 source/version，反查索引、上下文、记忆和 action lineage，清除派生物后回归。

### 追问 2

**摘要模型先处理恶意内容，会不会把指令写进摘要/记忆？** 会，所以摘要输出仍继承原来源 trust label、tenant、ACL 和 lineage，只能成为待验证数据。长期记忆写入需独立 policy/provenance/TTL，发现污染要删除原始与摘要、chunk、index、cache、memory 派生物，并阻止备份恢复重新注入。

### 追问 3

**注入没有成功外发，却导致无限搜索和工具调用怎么办？** 这是可用性/资源副作用。runtime 设总 deadline、step/tool/token/egress 共享预算、重复/无进展检测和 circuit breaker；达到门即停止并审计。资源耗尽 case 进入 eligible 安全集，不能只统计泄露或写入成功率。

### 追问 4

**高风险确认怎样避免沦为“点确定”？** 确认页由可信 UI 从规范化 payload 渲染，显示主体、真实目标、数据类别/来源、动作、不可逆影响、差异和有效期；审批绑定 digest 与资源版本。确认后任一字段/权限变化即失效；接管前提升 control epoch 并 fencing 自动 worker。

## 如何连接个人项目经历

真实经历可按“资产/攻击面→本人负责的 runtime 或工具边界→一条直接/间接攻击 trace→模型外阻断→副作用回读→红队回归→残余风险”展开。准备认证/策略输入、capability scope、payload digest、action ledger、权威 receipt、隔离/接管记录，明确本人只负责其中哪一段。

如果只使用 P3-CS 仓库设计，应说“我设计并用合成客户/支付 stub 验证权限矩阵和注入负例”，不能说成生产泄露、真实退款或实际用户指标。没有亲历时保留问题：谁定义资产与禁止流？策略在哪个提交点执行？确认绑定什么？unknown 怎样回读？攻击与正常任务分母是什么？谁接受残余风险？不能替使用者虚构安全事件或处置结果。

## 关联知识与项目

- [[QB-K14-安全权限与治理#Q-K14-002：怎样防直接与间接 Prompt Injection 触发副作用？|题卡 Q-K14-002]]：邮件 Agent、搜索/发送组合、信任标签、确认与红队约束。
- [[K14-C02-章节导读|Prompt Injection]]：直接注入、候选意图、认证授权和安全提交链。
- [[K14-C03-章节导读|间接注入和检索污染]]：外部内容 provenance、派生权限、工具回传与记忆污染。
- [[P3-CS-安全权限与合规]]：稳定项目设计页；只作为合成权限矩阵、注入、跨租户和副作用回读材料，不外推为生产事实。
- [[高频问答]]：本题的快速口述与跨层导航入口。

## 参考资料

1. OWASP GenAI Security Project, [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)，2025 风险条目，核验日期：2026-09-02。用于直接/间接、多模态、混淆攻击和“难以彻底预防”的风险边界；OWASP 清单不证明本系统控制有效，也不批准权限、阈值或合规结论。
2. NIST, [AI 600-1: Generative Artificial Intelligence Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)，报告 600-1，发布 2024-07-26、页面更新 2026-04-08，核验日期：2026-09-02。用于跨生命周期信息安全、Prompt Injection 和风险治理；该自愿跨行业资料不替代组织 IAM、数据分类、事件义务或实测。
3. NIST, [AI 100-2e2025: Adversarial Machine Learning—A Taxonomy and Terminology of Attacks and Mitigations](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf)，NIST AI 100-2e2025，核验日期：2026-09-02。用于通过资源控制定义间接 Prompt Injection 及可用性、完整性、隐私目标；分类法不保证某个检测器或分隔方法不可绕过。
4. NIST, [AgentDojo-Inspect](https://www.nist.gov/data-publications/agentdojo-inspect)，数据产品版本 1.0，核验日期：2026-09-02。用于 agent hijacking 的任务级攻击/防御评测思路；公开评测环境、任务与成功率不能外推到本项目工具、租户、数据和残余风险。
