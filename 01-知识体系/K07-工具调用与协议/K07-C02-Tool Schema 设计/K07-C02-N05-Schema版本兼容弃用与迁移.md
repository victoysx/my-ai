---
id: K07-C02-N05
title: Schema 版本兼容、弃用与迁移
type: knowledge
domain: K07-工具调用与协议
topic: Tool Schema 设计
level: advanced
status: reviewed
aliases:
  - Tool Schema Versioning
  - 工具契约兼容矩阵
tags:
  - agent/tools/schema
  - api/versioning
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Schema 版本兼容、弃用与迁移

## 一句话结论

Tool Schema 版本必须与实现、目录快照和兼容政策绑定；新增必填、收紧枚举/范围、改名删除或改变字段语义都可能破坏旧模型与消费者，不能用同名 latest 静默替换。

## 前置知识

- 已读 [[K07-C01-N02-工具目录与版本快照]]。
- 理解输入生产者包括模型/工作流，输出消费者包括模型、UI、评测和下游服务。
- 知道 JSON Schema dialect、工具契约版本和业务记录版本不是同一个版本。

## 本页要解决的问题

1. 哪些 Schema 变更是兼容、条件兼容或破坏性？
2. 旧会话、缓存目录和异步任务怎样绑定旧版本？
3. 如何完成发布、弃用、迁移和紧急撤销，而不是永久维护所有版本？

## 四类版本

| 版本 | 标识什么 | 例子 |
|---|---|---|
| schema dialect | 关键字和验证语义 | JSON Schema 2020-12 |
| tool schema version | 工具输入/输出和语义合同 | `order.create_draft@2` |
| implementation version | 适配器/服务代码发布物 | image digest / build SHA |
| policy version | 权限、风险、审批和限额 | `tool-policy-87` |

一次调用至少记录四者或其不可变引用。Tool v2 可以暂时映射同一实现，也可以同一 Schema 对应多个灰度实现；不能把这些关系藏在 `latest`。

## 变更分类矩阵

| 变更 | 输入生产者风险 | 输出消费者风险 | 默认分类 |
|---|---|---|---|
| 增加真正可选输入字段 | 旧模型仍可调用 | 无 | 通常兼容，但 strict profile 需实测 |
| 增加输入必填字段 | 旧调用缺失 | 无 | 破坏性 |
| 扩大输入 enum | 模型可能生成新值而旧实现不懂 | 无 | 条件兼容 |
| 收紧范围/enum | 旧有效请求被拒 | 无 | 破坏性 |
| 增加输出字段 | 无 | 严格旧消费者可能拒绝 | 条件兼容 |
| 删除/改名输出字段 | 无 | 旧消费者缺字段 | 破坏性 |
| 改 description/默认/单位语义 | 选择和生成行为变化 | 解释变化 | 语义变更，必须回归 |
| 改副作用或后置条件 | 权限/意图失配 | 事实解释失配 | 必须新能力/主版本 |

兼容性是相对具体生产者/消费者和 provider profile 的关系，不是只看 JSON diff 的绝对属性。

## 生命周期

`draft → validated → approved → active → deprecated → retired`

- **validated：** dialect、provider 与运行时编译通过，契约 fixture 全绿。
- **active：** 可进入新目录快照。
- **deprecated：** 不给新决策，旧绑定在兼容窗口内可调用；返回替代版本与截止信息。
- **retired：** 新执行拒绝；仍保留历史 Schema 供审计解析。
- **suspended：** 安全/严重缺陷紧急停用，优先于兼容承诺。

目录 `listChanged`/缓存失效只是通知机制；执行前仍检查版本状态和授权。

## 兼容矩阵

```text
                 server v1   server v2
model/profile A      pass        pass?
model/profile B      n/a         pass?
client UI v1         pass        output?
workflow v1          pass        required-field?
```

每个 `?` 由固定 fixture 和真实 provider/consumer test 决定。兼容声明包含方向（backward/forward）、输入/输出、版本范围、截止日期和例外，不写“兼容旧版”泛话。

## 最小可验证示例

v1：`amount` 为 decimal string，币种隐式 CNY；v2 计划改为 `amount_minor` integer + required `currency`。

直接原地替换会让旧模型继续生成 amount，也可能把元/分混淆。安全迁移：

1. 发布 `purchase.create_draft_v2` 或明确版本化能力；
2. v1 适配器继续按旧单位解释，并返回 deprecated metadata；
3. 目录对新会话只暴露 v2，旧快照仍绑定 v1；
4. 用双读/影子转换比较语义，不双写真实副作用；
5. 统计旧版调用者归零并过最大会话/任务窗口后 retire；
6. 保留 v1 Schema 和历史解析，不继续执行。

## 工程契约

- **不可变：** 已发布 `tool_name@version + schema_digest` 不变；任何内容变化生成新发布物。
- **绑定：** 候选按模型看到的版本解析，禁止 v1 参数静默送 v2。
- **兼容声明：** 由消费者契约测试证明，记录矩阵版本和时间窗。
- **弃用：** 有替代能力、owner、遥测、截止、通知和紧急回退；不只在 description 加“deprecated”。
- **迁移：** 单位、默认、枚举和副作用语义变化必须显式转换和对账。
- **撤销：** 安全停用可立即拒绝旧版本；拒绝结果保留目录/策略版本和迁移建议。

## 边界与权衡

- 长期并行多版本提高兼容性，也扩大攻击面、测试矩阵和运维成本；应有可观测退出条件。
- 在名称中加 v2 直观但会增加路由候选；目录 alias/version 协商更整洁却要求平台支持。选择需固定并评测。
- 宽松 reader 容忍新增字段有助演进，但不能静默吞掉影响权限、副作用或单位的字段。
- 本页不展开 MCP 会话级能力协商，见 [[K07-C10-章节导读]]。

## 失败诊断

| 现象 | 首查 | 根因 | 处置 |
|---|---|---|---|
| 旧会话突然缺必填 | catalog snapshot/schema digest | 同名原地升级 | 恢复旧绑定，发布新版本 |
| 新 enum 值到旧服务报错 | producer/server compatibility | 只测新版实现 | 收窄暴露或升级旧消费者 |
| 输出新增字段让 UI 崩溃 | consumer parser policy | 严格未知字段 | 修复 reader/版本化输出 |
| 单位迁移后金额放大百倍 | normalized args/转换版本 | 语义变化无显式迁移 | 停用、对账、补偿与新主版本 |
| deprecated 永不下线 | 调用者和 owner 遥测 | 无退出门禁 | 按最大任务窗口和 owner 清退 |

## 指标与分母

- **兼容矩阵通过率（比例）：** 分子为声明支持的 producer/consumer/version case 在新旧实现均保持契约语义的 case 数；eligible denominator 为兼容政策列出的全部可执行 case；明确不支持的组合不计入，但需单列。
- **未绑定 latest 调用率（严重比例）：** 分子为缺 schema version/digest 而由运行时动态解析 latest 的受理调用数；eligible denominator 为所有受理调用数；零分母记 `not_applicable`。
- **弃用残留量（存量）：** 截止时仍调用 deprecated 工具的唯一调用者/工作流/会话数及最老绑定年龄；按 owner 报告，不用调用总量掩盖单个高风险消费者。

## 验证清单

- [ ] dialect、tool schema、implementation 和 policy 版本分开记录。
- [ ] 已发布 Schema 内容寻址且不可变。
- [ ] 输入与输出各有双向兼容矩阵。
- [ ] 单位、默认、enum 和副作用语义变更有专项回归。
- [ ] deprecated 有替代、截止、owner、遥测和 retire 条件。
- [ ] suspended 能立即阻止旧版本执行且保留审计解析。

## P0-P4 项目映射

| 阶段 | 本页交付 | 验收证据 |
|---|---|---|
| P0 | v1/v2 fixture 和破坏性 diff | 兼容矩阵 |
| P1 | Registry 生命周期与不可变发布物 | [[P1-05-运维与升级门槛]] |
| P2 | 旧会话版本绑定与迁移提示 | 会话重放和弃用遥测 |
| P3 | 企业 API 消费者契约与对账 | 影子转换、单位/枚举回归 |
| P4 | 多租户灰度、撤销和清退平台 | 租户兼容矩阵与 retire 审计 |

## 面试追问

### 1. 删除字段如何兼容？

- **高频答法：** 先确认输入/输出消费者；通常是破坏性变更，发布新版本，旧版弃用窗口内保留，提供转换/双读和消费者契约测试，再按遥测清退。
- **加分点：** 说明语义/单位变化即使 JSON 形状不变也可能破坏。

### 2. 为什么不能让运行时永远取 latest？

- **回答主线：** 模型按旧目录生成参数；静默执行新 Schema 会失去复现并可能改变权限、副作用和单位。应绑定 snapshot/version/digest。

### 3. 相关题卡

[[QB-K07-工具调用与协议#Q-K07-001：如何把模糊业务 API 设计成稳定 Tool Schema？|Q-K07-001]]、[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [JSON Schema Validation 2020-12](https://json-schema.org/draft/2020-12/json-schema-validation)（英文，核验：2026-09-02）：支持 `deprecated` 等 annotation 与验证关键字语义；版本生命周期和兼容矩阵是工程设计。
- [OpenAPI Specification 3.2.0](https://spec.openapis.org/oas/v3.2.0.html)（英文，核验：2026-09-02）：支持 Schema dialect、API 描述和兼容评审的标准基础；本文迁移政策不是 OAS 强制流程。
- [MCP Tools 规范 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)（英文，核验：2026-09-02）：支持 tools/list 与 listChanged 等工具目录事实；不规定企业弃用时间窗。

## 关联导航

深度答案：[[A-K07-001-稳定Tool-Schema设计]] · [[QB-K07-工具调用与协议#Q-K07-001：如何把模糊业务 API 设计成稳定 Tool Schema？|题卡 Q-K07-001]]

[[K07-C02-N04-输出Schema状态与证据字段|上一页：输出 Schema]] · [[K07-C02-章节导读|上级：Tool Schema 设计]] · [[K07-C02-N06-示例资产契约测试与生成评测|下一页：契约测试]] · [[K07-C10-章节导读|相关：MCP 生命周期与协商]] · [[K07-领域地图]]
