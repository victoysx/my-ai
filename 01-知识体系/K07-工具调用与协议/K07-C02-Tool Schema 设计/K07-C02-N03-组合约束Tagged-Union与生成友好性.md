---
id: K07-C02-N03
title: 组合约束、Tagged Union 与生成友好性
type: knowledge
domain: K07-工具调用与协议
topic: Tool Schema 设计
level: advanced
status: reviewed
aliases:
  - oneOf anyOf 工具设计
  - Tagged Union Tool Schema
tags:
  - agent/tools/schema
  - json-schema/composition
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 组合约束、Tagged Union 与生成友好性

## 一句话结论

`oneOf`、`anyOf`、`allOf` 和条件 Schema 能精确表达结构分支，却会增加模型生成与消费者判定难度；优先用显式 tag 形成互斥分支，若分支具有不同权限或副作用则直接拆成不同工具。

## 前置知识

- 已读 [[K07-C02-N02-输入类型必填空值与默认语义]]。
- 理解 JSON Schema assertion、annotation 和 applicator 的区别。
- 知道模型 provider 通常只支持 JSON Schema 的一个子集。

## 本页要解决的问题

1. `oneOf`、`anyOf`、`allOf` 分别表达什么，为什么模型容易生成歧义对象？
2. 如何设计可判定的 tagged union？
3. 什么时候应放弃复杂组合 Schema，改为拆工具或服务端业务规则？

## 组合关键字语义

| 关键字 | 标准语义 | 工具设计风险 |
|---|---|---|
| `oneOf` | 恰好匹配一个子 Schema | 分支重叠会导致同时匹配而失败 |
| `anyOf` | 至少匹配一个子 Schema | 消费者可能无法确定唯一分支 |
| `allOf` | 同时满足全部子 Schema | 不是对象继承/覆盖，冲突会无解 |
| `not` | 不得匹配某 Schema | 对生成者不直观，错误难修复 |
| `if/then/else` | 条件适用其他约束 | provider 子集和解释成本较高 |
| `dependentRequired` | 出现字段 A 时必须有字段 B | 只表达存在依赖，不验证业务关系 |

OpenAPI 的 `discriminator` 是消费者提示，不能改变 JSON Schema 验证结果。真正互斥仍由 `const/enum + oneOf` 等标准约束保证。

## Tagged Union 模式

```json
{
  "oneOf": [
    {
      "type": "object",
      "properties": {
        "mode": {"const": "by_id"},
        "customer_id": {"type": "string", "minLength": 1}
      },
      "required": ["mode", "customer_id"],
      "additionalProperties": false
    },
    {
      "type": "object",
      "properties": {
        "mode": {"const": "by_email"},
        "email": {"type": "string", "format": "email"}
      },
      "required": ["mode", "email"],
      "additionalProperties": false
    }
  ]
}
```

互斥 tag 让模型、校验器、代码生成器和日志都能识别分支。仍要检查目标 provider 是否支持 `oneOf/const`；若不支持，可改成两个工具 `customer.get_by_id` 与 `customer.get_by_email`。

## 生成友好性原则

1. **分支少且互斥：** 避免 8 个结构近似的 oneOf。
2. **tag 必填：** 不从字段组合猜分支。
3. **字段名不复用异义：** `value` 在不同分支表示不同单位会诱发错误。
4. **不把权限藏在分支：** admin/user 分支应是授权策略或不同能力，不让模型选择身份。
5. **给正反例：** 每分支至少一个有效样本、一个跨分支混合样本。
6. **编译目标 profile：** 标准 Schema、provider Schema、服务端 validator 三者分别测试。

## 何时拆工具

若任一条件成立，优先拆工具而不是增加 union：

- 分支执行不同后端或不同副作用；
- 分支需要不同授权、审批、幂等或补偿；
- 分支描述的用户意图不同；
- 目标 provider 不支持组合关键字；
- 分支经常生成混合字段且有限修复无效；
- 目录路由能比参数内分支更清晰地澄清。

只有执行责任相同、权限相同、结果合同相同的“表示方式选择”更适合留在一个 tagged union 中。

## 最小可验证示例

场景：航班查询支持按航班号或起降城市查询。

构造 12 个 fixture：两个分支各 4 个有效/边界样本，加 4 个无效样本（缺 tag、tag 与字段不符、同时提供两组字段、未知 tag）。分别运行：

1. JSON Schema 2020-12 validator；
2. 目标 function calling provider；
3. 生成代码/运行时解析器。

三个组件必须对分支和拒绝原因一致。若 provider 不能稳定生成 tagged union，不应只在服务端无限修复；拆成两个查询工具并重新做路由评测。

## 工程契约

- **互斥性：** oneOf 分支使用必填 `const` tag 或等价断言，测试不存在多分支同时匹配。
- **子集：** 发布物声明 provider 支持关键字白名单；不支持关键字在发布前失败，不静默删除。
- **转换：** OpenAPI discriminator 等非验证提示不能替代实际 oneOf/anyOf 约束。
- **失败：** 返回分支级机器错误，指出期望 tag、缺失/多余字段；不把完整内部 Schema 或敏感枚举暴露给无权主体。
- **拆分门槛：** 权限、副作用或后置条件不同必拆工具。
- **无解：** allOf 冲突、空 enum 或相互否定条件在 CI 编译期阻断发布。

## 边界与权衡

- 组合 Schema 表达力强，但越复杂越难生成、解释、代码生成和跨 provider 迁移。
- 拆工具让路由更复杂，却能清晰分开权限和业务责任；需与 [[K07-C03-章节导读]] 联合评测。
- `anyOf` 适合确实允许多个表示的输入，但下游若要求唯一 variant，应用 oneOf 或显式规范化。
- 复杂跨字段业务关系如“退款金额不得超过未退余额”不应硬塞进 JSON Schema，归 [[K07-C04-章节导读]] 的业务校验。

## 失败诊断

| 现象 | 首查 | 根因 | 处置 |
|---|---|---|---|
| oneOf 合法输入仍失败 | 每分支 validation output | 同时匹配多个重叠分支 | 加 const tag、收紧互斥条件 |
| provider 接口拒绝 Schema | provider profile/关键字 | 不支持组合关键字 | 简化/拆工具，禁止静默降级 |
| discriminator 指向分支但校验通过另一支 | 实际 oneOf 结果 | 把 hint 当验证规则 | 修正标准约束和消费者 |
| 模型输出跨分支混合字段 | 原始 args 与分支错误 | tag 不明确或字段重名 | 明确 tag、负例或拆工具 |
| allOf 合并后永远无解 | 编译/可满足性测试 | type/enum/additionalProperties 冲突 | CI 阻断并重构组合 |

## 指标与分母

- **分支唯一命中率（比例）：** 分子为有效 tagged-union 样本恰好命中金标分支的对象数；eligible denominator 为实际到达校验器且带金标分支的有效对象数；provider 未生成对象的任务单列。
- **跨分支混合率（比例）：** 分子为同一候选包含两个以上互斥分支字段的对象数；eligible denominator 为产生可解析 union 候选的对象数；按模型、Prompt、schema/profile 版本分桶。
- **Schema 编译一致率（比例）：** 分子为标准 validator、provider 编译器和运行时 validator 均接受且对 fixture 结论一致的 schema 版本数；eligible denominator 为待发布的唯一 schema 版本数；零分母记 `not_applicable`。

## 验证清单

- [ ] oneOf 分支互斥且有显式 tag。
- [ ] anyOf 的多匹配是业务允许而非设计偷懒。
- [ ] allOf 已通过无解/冲突检查。
- [ ] OpenAPI discriminator 未被当作验证语义。
- [ ] provider 不支持的关键字会阻断发布。
- [ ] 不同权限或副作用分支已拆为独立工具。

## P0-P4 项目映射

| 阶段 | 本页交付 | 验收证据 |
|---|---|---|
| P0 | tagged union 与混合字段 fixture | 分支唯一命中报告 |
| P1 | 多 validator/provider 编译矩阵 | [[P1-05-测试与评测]] 契约结果 |
| P2 | 澄清后选择分支/工具 | 对话轨迹和拒绝样本 |
| P3 | 企业多形 API 的拆分与兼容 | 生产者/消费者合同 |
| P4 | 平台关键字白名单与发布门禁 | 多 provider 一致性报表 |

## 面试追问

### 1. oneOf 是否适合模型生成？

- **高频答法：** 可以但要少分支、显式互斥 tag、正反例和 provider 支持验证；权限/副作用不同应拆工具。
- **加分点：** 说明 oneOf 是恰好一个，重叠分支会让本来“看似合法”的对象失败。

### 2. OpenAPI discriminator 能保证分支校验吗？

- **回答主线：** 不能，它是消费者 hint，不改变验证结果；仍要靠 oneOf/anyOf/const 等 Schema 约束。

### 3. 相关题卡

[[QB-K07-工具调用与协议#Q-K07-001：如何把模糊业务 API 设计成稳定 Tool Schema？|Q-K07-001]]、[[QB-K07-工具调用与协议#Q-K07-003：结构合法的参数为什么仍不能直接执行？|Q-K07-003]]。

## 权威资料与事实边界

- [JSON Schema Core 2020-12](https://json-schema.org/draft/2020-12/json-schema-core)（英文，核验：2026-09-02）：支持 oneOf/anyOf/allOf 等 applicator 的标准语义；生成友好性原则是工程经验。
- [OpenAPI Specification 3.2.0](https://spec.openapis.org/oas/v3.2.0.html)（英文，核验：2026-09-02）：明确 discriminator 是 hint，不能改变验证结果；Agent provider 未必支持 OAS 全部方言。
- [OpenAI Function Calling 指南](https://developers.openai.com/api/docs/guides/function-calling)（英文，核验：2026-09-02）：明确 strict 模式仍有 JSON Schema 特性支持限制；具体支持集需按当前 provider 文档和真实请求验证。

## 关联导航

深度答案：[[A-K07-001-稳定Tool-Schema设计]] · [[QB-K07-工具调用与协议#Q-K07-001：如何把模糊业务 API 设计成稳定 Tool Schema？|题卡 Q-K07-001]]

[[K07-C02-N02-输入类型必填空值与默认语义|上一页：输入值语义]] · [[K07-C02-章节导读|上级：Tool Schema 设计]] · [[K07-C02-N04-输出Schema状态与证据字段|下一页：输出 Schema]] · [[K07-C03-章节导读|相关：工具选择与路由]] · [[K07-领域地图]]
