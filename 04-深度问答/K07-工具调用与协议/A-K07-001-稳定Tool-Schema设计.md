---
id: A-K07-001
title: 稳定 Tool Schema 设计
type: answer
question: Q-K07-001
domain: K07-工具调用与协议
difficulty: H
frequency: B
frequency_confidence: medium
roles:
  - 应用开发
  - 架构
  - 平台
status: reviewed
aliases:
  - 如何把模糊业务 API 设计成稳定 Tool Schema
  - 稳定工具契约设计
tags:
  - interview/answer
  - agent/tools
  - schema/contracts
  - api/versioning
created: 2026-09-02
updated: 2026-09-02
---

# 稳定 Tool Schema 设计

## 对应问题

对应题卡 [[QB-K07-工具调用与协议#Q-K07-001：如何把模糊业务 API 设计成稳定 Tool Schema？|Q-K07-001]]。场景是订单系统已有 `createOrUpdateOrder`：40 个可选字段混合查询与写入，模型常漏币种、混淆客户 ID，并把空字符串当删除。回答要重新设计工具边界、命名/描述、必填/空值/默认、枚举与 Tagged Union、版本兼容、输出状态和契约测试。

## 30 秒核心结论

Tool Schema 先拆能力再写字段：按单一意图和副作用把查询、建草稿、更新、提交分开，名称写清动作和边界；输入显式定义必填、缺失、null、空值、默认与互斥分支，输出区分接受、成功、拒绝、部分成功和未知。版本绑定目录与实现，并用正反契约测试发布。strict 只保证结构遵循，不保证业务正确，更不代表动作获权。

## 2 分钟结构化回答

第一，不照搬 `createOrUpdateOrder`。把 `order.get`、`order.create_draft`、`order.update_draft`、`order.submit` 拆开：读写、创建/更新和正式提交的主体、权限、副作用、幂等、补偿与后置条件不同，就必须是不同能力。名称稳定表达资源和动作；描述同时写适用、不适用、缺什么要澄清、产生什么副作用和返回什么证据。

第二，输入合同拒绝隐式猜测。客户用稳定 ID；金额采用明确单位并与币种共同必填；更新要求 `expected_version`。字段缺失、显式 `null`、空字符串、0/false 和 Schema `default` 是不同语义。删除/清空用显式操作，不让空串和 null 都表示删除；未知字段默认拒绝。

第三，只有同一意图、权限、副作用和结果合同下的表示分支才保留在一个工具中，并用必填 tag + `oneOf/const` 形成互斥 Tagged Union；如果 provider 不支持，或分支权限/副作用不同，直接拆工具。保存 Schema dialect、provider profile 和 runtime validator profile，发布前分别编译与跑负例。

第四，输出不只返回“success”。至少区分 `ACCEPTED/IN_PROGRESS/SUCCEEDED/PARTIAL/DENIED/FAILED/RESULT_UNKNOWN`，携带 operation、版本、稳定错误和可查询证据；accepted 不等于业务后置条件成立。

第五，版本绑定 `tool_name@schema_version + schema_digest + implementation + policy`。新增必填、改单位、收紧枚举、改副作用或删除字段都可能破坏旧会话，需新版本、兼容矩阵、弃用和退出门禁。最后用选择、参数、分支、业务、授权、输出、兼容和副作用负例做契约测试。

## 完整原理解释

Tool Schema 不是把后端 endpoint 的参数表复制给模型，而是对“模型可提出什么候选、运行时如何验证、受信系统承诺什么结果”的版本化契约。稳定性来自能力、输入、输出、执行和演进五个边界同时清楚。

**能力边界**先回答用户意图、资源、前置条件、副作用、后置条件和证据。读写、创建/更新、草稿/提交若混在一个工具中，模型可通过可选 `action` 或字段组合改变风险等级，服务端授权也难以最小化。正确拆分依据是责任、权限、审批、副作用、幂等和证据是否相同，不是工具越细越好，详见 [[K07-C02-N01-能力边界命名与副作用契约]]。

**输入边界**要区分缺失、null、空串、零值和默认。JSON Schema 的 `default` 是注解，不是标准自动填值指令；模型或 validator 自动补客户、币种和删除语义会把未知伪装成确定。关键 ID 来自可信消歧，金额绑定单位/币种，更新用版本条件，nullable 字段必须有唯一业务含义，详见 [[K07-C02-N02-输入类型必填空值与默认语义]]。

**组合边界**用结构表达真正的表示变体。`oneOf` 要恰好匹配一个分支，所以分支应有必填、互斥 tag；`anyOf` 可能多匹配；`allOf` 不是继承覆盖。权限、身份或副作用不能藏在 union 里让模型选择。目标 provider 只支持标准的子集时，不支持的关键字必须 fail closed 或拆工具，不能静默降级，详见 [[K07-C02-N03-组合约束Tagged-Union与生成友好性]]。

**执行边界**把三个命题分开：provider `strict` 可以提升受支持 Schema 的结构遵循；服务端业务 validator 才检查客户、币种、余额、版本和跨字段规则；Authorizer 基于真实主体、动作、资源和目的决定是否获权。即使前两层都通过，也只有 Dispatcher 与业务 owner 的回执/回读能证明副作用终态。因此 **strict 结构输出 ≠ 业务正确 ≠ 动作获权**，三者也都不等于执行成功。

**演进边界**要求旧模型按它看到的目录快照和 Schema 解释。Schema dialect、工具 Schema、实现和 policy 是四种版本；同名 `latest` 原地替换会让旧会话把旧参数送进新语义。破坏性或语义变化应发布新能力/主版本，维护明确兼容矩阵、弃用窗口、遥测和 retire 条件，详见 [[K07-C02-N05-Schema版本兼容弃用与迁移]]。

## 决策框架

设计一个模糊 API 时按以下问题顺序收敛：

| 决策 | 判断条件 | 设计结果 | 失败保护 |
|---|---|---|---|
| 是否拆工具 | 意图、主体、权限、审批、副作用、幂等、补偿或后置条件不同 | 独立能力与最小凭据 | 禁止用 `action` 枚举隐藏风险变化 |
| 名称与描述 | 选择者能否判定适用/不适用及缺失信息 | `resource_action` 稳定名；正负边界描述 | 名称不使用万能 `execute/process/handle` |
| 哪些必填 | 不提供会导致猜测、错主体、错单位或错后置条件 | `customer_id/amount_minor/currency/...` 显式 required | 关键字段不得从会话或 Schema default 静默继承 |
| null/空值/删除 | 是否有唯一且可审计的业务含义 | 明确 nullable，或 `{"op":"clear"}` Tagged Union | 空串不是删除，0/false 不是缺失 |
| 是否用 union | 分支仅是同能力的表示方式，且权限/副作用/输出相同 | 少量互斥 `oneOf + const tag` | provider 不支持或经常混分支时拆工具 |
| 输出怎样建模 | 同步/异步、部分成功、拒绝、unknown 是否可能 | 稳定状态、operation_ref、version、evidence、error | accepted 不冒充 succeeded，timeout 不冒充 failed |
| 是否新版本 | 新增必填、收紧范围、改单位/default、改副作用或删除字段 | 新版本/能力，绑定 snapshot/digest，迁移与弃用 | 禁止同名 latest 静默切换 |
| 能否发布 | 标准 validator、provider、runtime、业务、授权和消费者是否有一致证据 | 通过正反 fixture 与兼容矩阵后批准 | 缺 profile/证据则 `blocked_not_ready` |

评测指标必须附带可复算分母和版本窗口：

- **能力选择正确率**：分子为预登记窗口 `W` 内候选工具与金标单一业务能力一致的任务数，eligible denominator 为同一冻结目录、模型/Prompt 版本下有可判定金标且形成候选的任务数；真正需用户偏好、无需工具和无候选分别单列，零分母为 `not_applicable`，发布阈值无基线时 `calibration_required`。
- **首轮参数合同通过率**：分子为首次候选在固定 schema/provider/runtime profile 下通过缺失/null/空值/类型/枚举/分支检查的参数对象数，eligible denominator 为形成可解析参数对象且金标工具正确的任务数；refusal/incomplete 和错工具单列，按工具/版本分桶。
- **跨副作用误用率**：分子为候选或执行工具的副作用等级高于金标/用户确认意图的样本数，eligible denominator 为能判定用户动作意图且形成工具候选的样本数；测试与真实流量分开，零分母为 `not_applicable`，严重门槛为 `calibration_required`。
- **兼容矩阵通过率**：分子为声明支持的 producer/consumer/schema/implementation case 保持输入、输出和业务语义的 case 数，eligible denominator 为兼容政策列出的全部可执行 case；明确不支持组合不计入但需单列，缺失 case 不能按通过处理。
- **unknown/部分成功可处理率**：分子为到达验收截止点后，消费者能依据 operation/status/error/evidence 合同进入查询、补偿或人工路径的 `PARTIAL/RESULT_UNKNOWN` fixture 数，eligible denominator 为预登记并成功注入且被消费者观察到的此类 fixture 数；注入失败单列，零分母为 `not_applicable`。

## 架构或算法展开

把 `createOrUpdateOrder` 重构为以下能力族：

```text
order.get(order_id) -> 只读订单快照 + record_version
order.create_draft(customer_id, items, amount_minor, currency, client_intent_id)
order.update_draft(order_id, expected_version, changes)
order.submit(order_id, expected_version, approval_ref, idempotency_key)
```

`order.update_draft` 的 `changes` 只允许同一“更新草稿”能力内的字段表示；例如需要支持设置与清空邮箱时，用互斥 tag：

```json
{
  "oneOf": [
    {
      "type": "object",
      "properties": {
        "op": {"const": "set"},
        "value": {"type": "string", "minLength": 1}
      },
      "required": ["op", "value"],
      "additionalProperties": false
    },
    {
      "type": "object",
      "properties": {"op": {"const": "clear"}},
      "required": ["op"],
      "additionalProperties": false
    }
  ]
}
```

发布流水线如下：

1. `Capability Registry` 保存意图、正负边界、风险、权限、幂等、后置条件、input/output Schema、dialect、provider/runtime profile 和 owner。
2. 静态编译检查名称唯一、引用可解、union 互斥/可满足、未知关键字、required/default/null 政策和 output status 完整性；Schema 合法不代表业务合法。
3. 生成 fixture：每个能力有选择正例、相邻 hard-negative；每个字段有缺失/null/空串/0/false/未知字段/边界值；每个 union 有正确 tag、缺 tag、错 tag、混合分支；每个写工具有伪造主体、过期批准、同键异参、timeout、partial 和 unknown。
4. 在 JSON Schema 标准 validator、目标 provider 编译/生成、runtime validator、业务 validator、Authorizer 和 shadow adapter 上运行同一 fixture。被拒样本断言无 ExecutionIntent、无 adapter call、无账本副作用。
5. 结果消费者测试 `ACCEPTED` 只轮询 operation，`PARTIAL` 保留分项，`RESULT_UNKNOWN` 查询/对账，稳定错误映射可处理路径；未知 status 应 fail closed。
6. 产物以 `tool_name@version + schema_digest` 不可变发布，并绑定目录 snapshot、implementation 和 policy。旧会话继续 v1；v2 影子转换只比较语义，不能双写真实副作用。
7. 弃用期对新会话不再暴露旧版，旧调用返回替代和截止；按唯一调用者/工作流/会话遥测清退，安全缺陷可 `suspended` 立即阻断但保留历史 Schema 审计。

Schema 校验通常随实例大小和关键字评估增长，组合分支会增加 validator/provider/代码生成复杂度；目录过细则增加候选检索和路由成本。应逐维报告首请求编译时延、推理 token、校验墙钟、工具误选、人工澄清和版本矩阵，不把不同单位混成未校准分数；工具拆分和发布阈值无真实评测时为 `calibration_required`。

## 真实工程案例

仓库项目页 [[P1-05-契约与接口|Tool Runtime 契约与接口]] 是 `status: reviewed` 的 P1 接口设计，不是已上线产品或用户亲历。它把管理面 `Register/Approve/DeprecateToolVersion` 与数据面 `ListAuthorizedTools/Invoke/GetOperation/Cancel/Compensate` 分开；工具发布物固定版本、input Schema、副作用、幂等、权限和补偿工具；运行时产物区分 ExecutionRequest、AuthorizationDecision、ExecutionReceipt 和 PostconditionCheck。

该页面还给出结构化结果状态 `SUCCEEDED/PARTIAL/DENIED/FAILED/TIMED_OUT/CANCELLED/RESULT_UNKNOWN/COMPENSATED/COMPENSATION_FAILED`，要求工具版本在一次调用中固定，同键异参冲突，异步 accepted 只返回 operation ID。这些可作为“版本化输入、真实授权、输出状态与后置条件证据分离”的仓库设计依据；但页面没有证明 40 字段 API 已真实迁移、provider 对全部组合 Schema 支持、生产选择率、兼容率或故障 SLA，因此本答案只把它当契约边界案例。

## 权衡与适用边界

| 选择 | 优势 | 主要代价/降级信号 |
|---|---|---|
| 按意图和副作用拆工具 | 权限、路由、幂等和测试清楚 | 工具过多会增加目录和候选成本；责任相同的表示变体不必拆 |
| 全字段 required + 显式 nullable | 减少模型遗漏和隐式默认 | 某些 provider strict profile 需要此形状；null 语义必须由消费者理解 |
| `additionalProperties:false` | 旧字段/越权参数可见并 fail closed | 输入演进更严格；旧消费者对新增输出字段也需兼容策略 |
| Tagged Union | 一个能力内的表示分支可机器判定 | 组合复杂、provider 子集不一；权限/副作用不同或混合率高时拆工具 |
| 稳定丰富输出状态 | 恢复、查询、补偿与 UI 可预测 | 消费者状态机和契约测试成本上升；不能退化成任意错误文本 |
| 多版本并行 | 旧会话可复现，迁移可灰度 | 攻击面、测试矩阵和运维成本增长；必须有 retire 门禁 |
| strict 结构化调用 | 提高支持 Schema 子集内的形状遵循 | 不验证事实、跨字段业务、权限、幂等或外部后置条件 |

简单只读工具可用较小 Schema 和直接同步结果；跨主体、高风险写、异步长任务和不可逆动作需要更强的授权、批准、幂等、output state 与查询合同。如果目标 provider 不能可靠表达所需约束，正确降级是拆能力、澄清或服务端拒绝，不是静默删除 Schema 关键字。

## 常见错误回答

- “给 `createOrUpdateOrder` 加长 description”：能力仍混合查询、创建、更新和提交，权限与副作用没有真正分离。
- “工具越少越容易选”：万能工具把歧义转移到 `action` 和 40 个可选字段，扩大越权与测试空间。
- “有默认值就让 validator 自动补”：JSON Schema `default` 是注解；客户、币种和删除语义不应隐式继承。
- “null、空串和字段缺失都表示不改”：三者可能分别是清空、真实空值和未提供，混用会造成删除事故。
- “oneOf 能表示所有变化”：重叠分支会多匹配，provider 可能不支持；不同权限/副作用的分支本就应拆工具。
- “strict=true 就不会错”：它只提高结构遵循；业务限额、客户身份和权限仍需服务端 owner 验证。
- “函数调用成功就是订单成功”：accepted、执行 attempt 和外部后置条件是不同状态；timeout 可能为 unknown。
- “新增字段天然向后兼容”：旧 strict consumer 可能拒绝，扩大 enum 也可能让旧实现收到未知值；兼容性相对具体生产者/消费者。
- “同名工具永远调用 latest”：旧会话按旧 Schema 生成，静默 latest 会改变单位、权限或副作用且无法重放。

## 面试官追问及应对

### 追问 1

**同一客户有两个合法 ID，写工具怎样设计？** 不在写工具里同时接受姓名、邮箱和两个 ID 后让模型猜。先提供只读消歧能力，返回受权限约束的候选与 ID 类型；用户/策略确认后，写工具接收带 `id_type` 的互斥 Tagged Union，或按主数据责任拆成两个 lookup，但最终解析到唯一内部 customer reference。证据是消歧结果版本、用户确认和执行 request digest；跨主体 ID 必须在授权层再次校验。

### 追问 2

**工具从 20 个增到 500 个，是否应合并成万能工具？** 先保持能力和副作用边界，再通过授权过滤、目录分层、按任务加载或候选检索减少当轮可见集；不能为压数量合并不同权限/后置条件。用冻结目录的能力选择正确率、歧义样本和跨副作用误用率比较方案，并按领域/风险分桶；门槛没有实测时 `calibration_required`。若多个工具确实同责任同副作用，只是表示重复，才合并。

### 追问 3

**旧会话仍调用 v1，但 v1 已弃用怎么办？** 目录 snapshot 固定它看到的 `tool@v1 + schema_digest`；弃用期内只让已绑定旧任务调用受控 v1，返回替代版本和截止信息，新会话只见 v2。执行前检查版本状态和当前授权；达到 retire 后稳定拒绝，不把 v1 参数送 v2。若有安全缺陷可立即 suspended，但保留历史 Schema、拒绝理由和迁移证据。

### 追问 4

**怎样证明 strict、业务校验和授权三层没有被短路？** 准备三组互相正交的 fixture：结构失败但业务数据真实；结构通过但金额/币种/版本违反业务；前两层通过但主体无权。分别断言失败 gate、稳定 reason code、无 ExecutionIntent/无 adapter call。再用获权正常样本和提交后 timeout 样本验证 Dispatcher 与 `RESULT_UNKNOWN` 查询路径。证据要固定 Schema/provider/runtime/policy 版本，不能只看最终文本。

## 如何连接个人项目经历

只连接本人真实负责且能展示证据的部分。口述前回答：我拆过哪个万能 API，拆分依据是意图还是副作用？我负责 Registry、Schema、provider adapter、validator、Authorizer 还是消费者？哪些 null/default/union/版本问题由负例发现？兼容矩阵覆盖哪些生产者和消费者？被拒调用如何证明零副作用？哪些指标有真实窗口和分母？

若没有亲历 Schema 迁移，可明确说“以下是基于仓库 P1 契约页的设计分析，不是生产上线经历”，再讲能力发布物、状态和测试缺口；不能替使用者生成生产误单、版本迁移成绩、个人责任或性能指标。

## 关联知识与项目

- 高频入口：[[高频问答]]。
- 题卡：[[QB-K07-工具调用与协议#Q-K07-001：如何把模糊业务 API 设计成稳定 Tool Schema？|Q-K07-001]]。
- 单一意图、命名、负边界与副作用契约：[[K07-C02-N01-能力边界命名与副作用契约]]。
- 必填、缺失、null、空值与默认语义：[[K07-C02-N02-输入类型必填空值与默认语义]]。
- 互斥 Tagged Union 与 provider 子集：[[K07-C02-N03-组合约束Tagged-Union与生成友好性]]。
- Schema 版本、兼容矩阵、弃用与迁移：[[K07-C02-N05-Schema版本兼容弃用与迁移]]。
- 仓库 P1 输入/输出/授权/运行时契约：[[P1-05-契约与接口]]。

## 参考资料

| 来源 | 本页使用 | 版本/核验日期 | 外推边界 |
|---|---|---|---|
| JSON Schema，[Draft 2020-12 Core 与 Validation](https://json-schema.org/draft/2020-12) | `required/type/default`、applicator、dialect/vocabulary 与结构验证标准语义 | Draft 2020-12，发布 2022-06-16；2026-09-02 核验 | 标准 Schema 不规定业务能力拆分、provider 支持子集、权限、副作用或版本迁移流程 |
| OpenAI，[Function calling](https://developers.openai.com/api/docs/guides/function-calling) | 当前 strict 模式要求对象 `additionalProperties:false` 且 properties 字段均 required，以及可用 nullable 表达可选语义 | 在线官方文档，2026-09-02 核验 | 当前 API/Profile 行为可能演进；strict 不证明业务正确、动作获权、幂等或外部成功 |
| Model Context Protocol，[Tools 规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) | 工具 `name/description/inputSchema/outputSchema/annotations` 与结果的协议事实；工具 annotations 对不可信 server 不应被信任 | MCP 2025-11-25；2026-09-02 核验 | MCP 不替企业定义单一意图、风险分级、授权、兼容窗口或业务后置条件 |
| [[K07-C02-N01-能力边界命名与副作用契约]]、[[K07-C02-N02-输入类型必填空值与默认语义]]、[[K07-C02-N03-组合约束Tagged-Union与生成友好性]]、[[K07-C02-N05-Schema版本兼容弃用与迁移]] | 仓库中的能力、输入、组合与版本演进合同 | `reviewed`，页面更新 2026-09-02；2026-09-02 读取 | 工程综合；模型/provider/consumer 版本、阈值和迁移窗口仍需具体系统实测 |
| [[P1-05-契约与接口]] | Registry、运行产物、输入输出状态、幂等与版本固定的仓库案例 | `reviewed`，页面更新 2026-09-02；2026-09-02 读取 | P1 接口设计，不是生产可用性、真实误单率、兼容率、SLA 或个人经历证明 |
