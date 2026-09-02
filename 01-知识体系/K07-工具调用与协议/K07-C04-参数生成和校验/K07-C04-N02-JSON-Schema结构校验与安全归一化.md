---
id: K07-C04-N02
title: JSON Schema 结构校验与安全归一化
type: knowledge
domain: K07-工具调用与协议
topic: 参数生成和校验
level: advanced
status: reviewed
aliases:
  - Structural Validation and Safe Normalization
  - 参数结构校验
tags:
  - agent/tools/validation
  - json-schema/validation
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# JSON Schema 结构校验与安全归一化

## 一句话结论

结构校验只判断实例是否满足冻结的 Schema 与校验器 profile；安全归一化只能做确定、可逆或已声明的表示变换，必须保留 `raw_args`、`normalized_args` 与差异，不能借“修格式”改变业务意图。

## 前置知识

- [[K07-C02-N02-输入类型必填空值与默认语义|缺失、null 与默认语义]]
- [[K07-C02-N03-组合约束Tagged-Union与生成友好性|组合约束与 Tagged Union]]
- [[K07-C04-N01-候选参数来源与可信值注入|候选参数来源]]

## 校验对象必须冻结

```text
StructuralDecision = validate(
  raw_args,
  schema_id + schema_hash,
  dialect,
  validator_name + validator_version + enabled_vocabularies
)
```

只记录“通过 JSON Schema”不可复现，因为不同方言、provider 子集、`format` 配置和自定义关键字可能产生不同结论。至少保存 Schema 内容哈希、方言、校验器版本和 profile。

## 分层处理顺序

1. **传输解析：** 限制字节数、嵌套深度、数组长度和解析时间；拒绝重复键策略不明、非法编码或非 JSON 值。
2. **结构验证：** 检查 type、required、enum/const、长度/范围、对象键和组合约束。
3. **安全归一化：** 仅执行白名单转换，如 Unicode 规范化、已声明 trim、枚举大小写映射。
4. **归一化后复验：** 用同一 Schema 再校验，证明转换没有产生非法对象。
5. **进入语义层：** 实体、时间、单位和业务状态不应塞进结构校验器猜测。

“先宽松转换、再看能否通过”会让错误输入被静默吞掉。默认顺序应是先识别错误，再只对政策明确允许的表示差异做转换。

## 安全归一化白名单

| 变换 | 可自动执行条件 | 必须拒绝或确认的情况 |
|---|---|---|
| 去除外围空白 | 字段合同声明空白无语义 | 密码、签名、自由文本证据 |
| Unicode 规范化 | 稳定 ID 前的显示文本匹配 | 原始证据、法律名称被改变 |
| 枚举别名映射 | 版本化映射唯一且无歧义 | 一个别名对应多个业务值 |
| 数字字符串转整数 | 合同显式允许且无前导零语义 | ID、账号、金额小数 |
| 小写化邮箱域名 | 使用成熟解析器并保留原值 | 整个地址无条件 lower-case |
| 默认值填充 | 应用合同明确、记录来源 | 地址、主体、币种等关键字段 |

JSON Schema 的 `default` 是注解值，不应被解释为标准要求校验器自动补值。若应用选择填充，输出必须带 `default_applied`、规则版本和来源。

## 最小可验证示例

工具参数：

```json
{
  "type": "object",
  "properties": {
    "order_id": {"type": "string", "pattern": "^ord_[0-9]+$"},
    "reason_code": {"enum": ["duplicate", "damaged"]},
    "note": {"type": "string", "maxLength": 200}
  },
  "required": ["order_id", "reason_code", "note"],
  "additionalProperties": false
}
```

测试 `order_id=8842` 不应被静默加上 `ord_`，因为这可能把展示编号误当稳定 ID；`reason_code="DUPLICATE"` 只有在版本化别名表唯一映射时才可转为 `duplicate`；未知字段一律拒绝。每个 fixture 同时断言结果、reason code 和 transform log。

## provider strict 与服务端校验

OpenAI 当前 strict 模式可提高函数调用对所支持 Schema 子集的遵循度，并对对象要求 `additionalProperties:false`、所有 properties 列入 required，可选语义用 nullable 表达。但它是 provider 行为，不等于：

- 标准 JSON Schema 的全部关键字都受支持；
- 字段的实体、权限和业务状态正确；
- 服务端可以跳过输入校验；
- 归一化器可以自动修复任何未通过字段。

执行端仍应把模型输出当不可信输入，用自己冻结的 Schema/profile 重新验证。

## 机器可读结构错误

```json
{
  "stage": "structural_validation",
  "code": "unknown_property",
  "field_path": "/deliveryAdress",
  "expected": "additionalProperties=false",
  "actual_class": "string",
  "retryable": true,
  "safe_hint": "Use /delivery_address or remove the field",
  "schema_id": "shipment.create@3"
}
```

错误应指出可修字段而不回显秘密或内部策略；是否允许模型修复由 [[K07-C04-N05-资源版本前置条件与有限修复循环|有限修复预算]]决定。

## 工程契约

- **资源限制：** 解析前限制 payload 大小，解析器限制深度、属性/数组数量和耗时。
- **未知字段：** 面向模型的写工具默认拒绝，避免旧字段或注入参数被下游忽略。
- **无隐式强转：** bool、0、null、空串、数字字符串和 ID 不使用通用 truthy/coercion。
- **双份保存：** 受权限控制地保存原值摘要、归一化值、逐步 transform 和版本。
- **确定性：** 相同输入与 profile 必须得到相同输出；依赖当前时间或目录的逻辑移到语义阶段。
- **隔离：** 客户端预检用于体验，服务端验证才是受信执行门槛。

## 常见失败与诊断

| 现象 | 首查 | 根因 | 修复 |
|---|---|---|---|
| 前端通过、服务端拒绝 | dialect/profile/hash | 两端校验配置漂移 | 统一契约资产并做 consumer test |
| `false` 被当缺失 | parser/coercion 日志 | truthy 判断 | 检查字段存在性与类型 |
| 拼错字段仍执行 | additionalProperties | 宽松解析忽略未知键 | 写工具拒绝未知字段 |
| 地址被“修复”成旧默认值 | raw/normalized diff | 归一化越权填值 | 移出归一化并重新确认 |
| `format` 未拒绝坏日期 | validator vocabulary | 仅做 annotation | 固定启用策略并补语义解析 |

## 指标与分母

- **首次结构合法率（比例）：** 分子为首个模型候选在目标 schema/profile 下一次通过的对象数；eligible denominator 为已产生可解析首候选且目标 Schema 可用的调用计划数；修复后成功不回填首次指标。
- **非法输入正确拒绝率（比例）：** 分子为单违例 fixture 被预期 reason code 拒绝的样本数；eligible denominator 为实际到达校验器且违例成立的样本数。
- **语义改变型归一化率（严重风险比例）：** 分子为归一化后关键字段业务含义或目标对象发生变化的调用数；eligible denominator 为对关键字段执行至少一次归一化的调用数；目标应由严重 gate 管控，不被平均合法率抵消。

## 验证清单

- [ ] Schema hash、dialect、validator 和 profile 可恢复。
- [ ] payload 大小、深度、集合长度和解析耗时有限制。
- [ ] 每个结构断言有正例、单违例反例和边界例。
- [ ] 归一化器白名单、版本与差异记录齐全。
- [ ] 归一化后再次执行结构校验。
- [ ] provider strict 通过后仍走服务端验证。

## P0-P4 项目映射

| 阶段 | 本页交付 | 验收证据 |
|---|---|---|
| P0 | 结构反例与归一化差异 fixture | [[P0-02-指标与结果判读]] |
| P1 | 版本化 validator/normalizer pipeline | [[P1-05-契约与接口]] |
| P2 | provider 与服务端 profile 差异测试 | 模型首轮/修复后分层报告 |
| P3 | 多消费者契约测试和灰度门禁 | Schema hash 与兼容矩阵 |
| P4 | 多租户资源限制与规则治理 | 严重项 gate 和审计事件 |

## 面试追问

### strict 模式打开后为什么还要服务端校验？

strict 约束 provider 支持的结构生成；服务端还要处理完整 Schema/profile、资源限制、业务语义、权限和当前状态。二者信任边界不同。

### 自动修复参数什么时候危险？

当转换会改变对象、金额、币种、地址、时间或主体时，它已不是格式归一化而是意图决策，应拒绝或重新确认。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-001：如何把模糊业务 API 设计成稳定 Tool Schema？|Q-K07-001]]、[[QB-K07-工具调用与协议#Q-K07-003：结构合法的参数为什么仍不能直接执行？|Q-K07-003]]。

## 权威资料与事实边界

- [JSON Schema Validation 2020-12](https://json-schema.org/draft/2020-12/json-schema-validation)（英文，核验：2026-09-02）：定义结构验证和 annotation 关键字；`default` 不构成自动填充值命令。
- [OpenAI Function Calling](https://developers.openai.com/api/docs/guides/function-calling)（英文，核验：2026-09-02）：支持当前 strict 模式要求；provider 支持范围会演进，本文服务端 pipeline 不属于接口保证。
- [MCP Tools 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)（英文，核验：2026-09-02）：要求服务器校验全部工具输入，并区分协议错误与工具执行错误。

## 关联导航

[[K07-C04-N01-候选参数来源与可信值注入|上一页：候选来源]] · [[K07-C04-章节导读|上级：参数生成和校验]] · [[K07-C04-N03-实体时间单位与货币语义归一化|下一页：语义归一化]] · [[K07-C02-N06-示例资产契约测试与生成评测|前置：契约测试]] · [[K07-领域地图]]
