---
id: K05-C04-N01
title: Schema语法契约与业务语义
type: knowledge
domain: K05-Prompt与上下文工程
topic: 结构化输出
level: advanced
status: reviewed
aliases: [JSON Schema业务边界, 五层输出契约]
tags: [schema/json, contracts/semantics, validation/layers]
created: 2026-08-25
updated: 2026-08-25
---
# Schema语法契约与业务语义
## 一句话结论
输出必须依次区分可解析、Schema 合法、业务有效、已授权和外部提交成功；JSON Schema 只覆盖其中的结构/局部断言，不能证明事实、权限、幂等或终态。
## 前置知识
[[K04-C08-章节导读|服务契约]]、[[K04-C10-章节导读|幂等与补偿]]、[[K05-C02-章节导读|Prompt契约]]、[[K05-C03-章节导读|Few-shot]]。
## 解决的问题
在**模拟教学**故障中，模型返回合法 `{"amount":999}` 后，系统可能直接退款，忽略订单余额、币种、操作者权限和审批状态；或者模型返回 `submitted:true` 被当成支付网关成功。把五层压成一个 `valid` 布尔值使故障无法定位。
## 准确定义与术语
L1 可解析：字节符合 JSON 语法；L2 Schema 合法：实例满足声明 dialect/Schema；L3 业务有效：跨字段、事实、时效和证据满足领域规则；L4 已授权：主体对资源/动作在当前策略与批准范围内；L5 提交成功：幂等派发后由权威外部系统确认终态。JSON 类型与宿主语言类型需显式映射；缺失与 `null` 不等价。
## 核心机制
Schema 根声明 `$schema` 与 `schema_version`，对象明确 `required`、`additionalProperties`、枚举和边界；先解析再用匹配 dialect 的验证器。业务验证读取权威订单和汇率快照，返回理由码而非改值；策略引擎读取真实 actor/resource/action，批准绑定候选指纹和有效期；执行器创建 action_id/idempotency_key，超时进入 `unknown` 并查询网关。五层状态分别持久化，不用模型字段覆盖。
## 最小可验证示例
**模拟教学 Schema**：退款候选要求 `order_id:string`、`amount:number`、`currency:enum[CNY,USD]` 且不允许额外字段。实例可同时 `parse=pass,schema=pass,business=fail(amount_exceeds_refundable),auth=not_evaluated,submit=not_started`。金额和枚举均为模拟教学；生产门槛未批准为 `blocked_not_ready`。
## 方案权衡与适用边界
严格 Schema 早发现集成错误但演进成本高；宽松额外字段便于兼容却易静默吞错。JSON Schema 适合结构与局部验证，复杂跨资源规则放领域服务。类型生成减少手写偏差，但生成器版本和 dialect 仍需契约测试。结构化输出不适合作为事实来源或授权令牌。
## 常见失败与排查
合法 JSON 但错类型：核对 dialect/验证器；缺失与 null 混淆：明确语义；金额合法但不可退：查业务快照；模型自报授权：比对策略决策日志；提交超时后重复退款：查幂等键和权威终态；一个 `valid=false`：拆层和理由码。
## 验证清单
- [ ] 五层状态和 owner 独立。
- [ ] dialect、版本、required、null、enum、额外字段明确。
- [ ] 业务规则读取权威数据并保存版本。
- [ ] 授权基于真实主体且绑定候选指纹。
- [ ] 外部提交有幂等与 unknown 对账；门槛 `blocked_not_ready` 直至批准。
## 项目映射
[[P0-项目地图]] 测五层反例；[[P1-项目地图]] 实现 Parser/Validator；[[P2-项目地图]] 编排状态；[[P3-项目地图]] 接退款规则；[[P4-项目地图]] 策略与动作账本平台化。
## 高频面试追问
### 五层为什么不能合并？
**考察点**：责任边界。**回答主线**：语法、结构、业务、授权、外部终态依赖不同权威源和恢复动作。**常见失分**：把 Schema 通过等同成功。**项目追问**：每层日志字段是什么？
### `null` 与缺失如何设计？
**考察点**：类型语义。**回答主线**：缺失表示未提供，null 需业务定义；Schema 与消费者一致。**常见失分**：用默认值掩盖未知。**项目追问**：旧消费者如何处理？
### 模型能输出批准字段吗？
**考察点**：授权。**回答主线**：只能输出候选解释，批准来自认证主体/策略并绑定指纹。**常见失分**：相信 `approved:true`。**项目追问**：审批后候选变更怎么办？
## 参考资料
- [JSON Schema Specification](https://json-schema.org/specification)；访问日期：2026-08-25；事实摘要：当前已发布版本为 2020-12，规范分 Core 与 Validation，并提供 meta-schema。**外推边界**：实现可能只支持子集；Schema 验证不定义业务事实、权限或提交协议。
- [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)；访问日期：2026-08-25；事实摘要：定义 JSON 文本语法与互操作性要求。**外推边界**：JSON 语法正确不提供 Schema、领域或授权语义。
## 相关导航

高频考点：[[A-K05-004-结构化输出语法正确但语义错误]] · [[QB-K05-Prompt与上下文工程#Q-K05-004：结构化输出“能解析”为什么仍可能错误？|题卡 Q-K05-004]] · [[高频问答]]

面试题库：[[QB-K05-Prompt与上下文工程]]
[[K05-领域地图]] · [[K05-C04-章节导读]] · [[K05-C04-N02-约束解码解析校验与能力边界]] · [[K04-C08-章节导读]] · [[K05-C05-章节导读]] · [[面试导航]]
