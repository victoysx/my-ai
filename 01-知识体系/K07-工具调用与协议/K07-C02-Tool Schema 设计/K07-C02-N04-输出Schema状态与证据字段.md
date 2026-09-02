---
id: K07-C02-N04
title: 输出 Schema、状态与证据字段
type: knowledge
domain: K07-工具调用与协议
topic: Tool Schema 设计
level: advanced
status: reviewed
aliases:
  - Tool Output Schema
  - 工具结果证据契约
tags:
  - agent/tools/schema
  - agent/tools/result
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 输出 Schema、状态与证据字段

## 一句话结论

Tool 输出应让运行时无需解析自然语言就能区分成功、空结果、部分结果、拒绝、失败和未知，并为每个可升级事实提供来源、版本、时间和回执；`outputSchema` 约束形状，不自动证明业务事实。

## 前置知识

- 已读 [[K07-C01-N05-工具结果回注与事实升级]]。
- 理解协议成功、工具执行成功和业务后置条件成功是不同层级。
- 知道输出会被模型、工作流、UI、评测器和审计系统共同消费。

## 本页要解决的问题

1. 输出 Schema 最少需要哪些稳定字段？
2. data、status、error、evidence 与 display text 如何分工？
3. 批量调用的部分成功、分页和异步受理怎样避免“字符串成功”陷阱？

## 输出信封

```json
{
  "status": "success",
  "data": {
    "draft_id": "PR-17",
    "record_version": 3
  },
  "error": null,
  "evidence": {
    "source": "procurement-ledger",
    "receipt_id": "rcpt-91",
    "observed_at": "2026-09-02T10:00:05+08:00"
  },
  "meta": {
    "schema_version": "2.0.0",
    "correlation_id": "call-c1"
  }
}
```

这是教学化工程合同，不是 MCP/OpenAI 强制统一格式。实际平台可以采用 tagged union，让不同 status 对应互斥 data/error 字段。

## 状态语义

| status | 最小含义 | data/error 要求 | 用户声明上限 |
|---|---|---|---|
| `success` | 声明的业务后置条件已核验 | data + evidence | “已成功” |
| `empty` | 查询范围内无记录 | scope + source + time | “本次范围未找到” |
| `partial` | 部分子项成功/可用 | 逐项状态与证据 | “部分完成” |
| `accepted` | 异步任务已受理 | operation ID | “已受理/处理中” |
| `rejected` | 策略/权限/审批拒绝 | 稳定 reason code | “未执行” |
| `failed` | 已确认未完成后置条件 | 类型化 error | “失败” |
| `unknown` | 可能发生但证据不足 | call/operation refs | “结果待核验” |

状态枚举要少而稳定，详细原因进入 `error.type/code`。不要用 `message` 文案驱动重试或权限绕过。

## 结构化结果的协议边界

MCP 2025-11-25 支持 `outputSchema` 和工具结果 `structuredContent`；若声明 output schema，server 应返回符合结构的结果，client 应校验。MCP 还明确 structuredContent 是 server 产生的数据，与 LLM 的 schema-constrained structured output 无关。

因此需要两次不同验证：

1. 模型生成的调用参数对 input schema；
2. 工具/服务端返回的 structured result 对 output schema。

第二次通过也只证明结构一致。来源权威、字段时效、租户可见性和业务回执仍需独立检查。

## 批量与分页契约

批量写工具不得只返回顶层 `success`：

```json
{
  "status":"partial",
  "items":[
    {"item_key":"A","status":"success","receipt_id":"r1"},
    {"item_key":"B","status":"rejected","error":{"code":"not_authorized"}}
  ],
  "summary":{"requested":2,"succeeded":1,"rejected":1}
}
```

summary 必须能从 items 重算；每项拥有稳定业务键，便于补偿、重试和审计。分页查询返回 `next_cursor`、snapshot/version 和覆盖范围，空页不等于全局无数据。

## 最小可验证示例

工具 `purchase_request.create_draft` 的适配器被注入四类响应：

1. HTTP 200 + 有 draft ID/ledger receipt；
2. HTTP 200 + `{"message":"ok"}`；
3. HTTP 202 + operation ID；
4. 网络超时但账本实际已创建。

结果规范化器预期分别输出 `success`、`contract_violation/unknown`、`accepted`、`unknown`；第 4 类随后用幂等键回读再更正为 success。任何仅凭 HTTP 200/文本 ok 生成成功状态都判失败。

## 工程契约

- **机器优先：** 控制流只读取稳定 status/code/typed fields；display message 不改变状态。
- **证据：** success/partial 每个成功项关联权威来源、业务 ID/回执和时间。
- **未知：** timeout/disconnect 无证据时有正式 unknown，禁止映射为 failed 后换键重试。
- **敏感性：** 面向模型、用户、日志和审计的输出投影分离；内部栈、SQL、token、完整 PII 不进入模型。
- **分页：** cursor 绑定查询条件和数据 snapshot；客户端不能跨条件复用。
- **一致性：** summary、items 和顶层 status 由确定性规则生成并做不变量测试。

## 边界与权衡

- 本页定义输出形状；错误 taxonomy、retryable 与恢复建议的完整设计归 [[K07-C05-章节导读]]。
- 输出 envelope 统一消费端，但过度通用会丢失领域语义；常用做法是稳定外壳 + 领域 data schema。
- 每字段保留完整 provenance 提高可追溯性，也增加载荷与隐私成本；可用 evidence reference 指向受控存储。
- 将 display text 与机器字段分离会增加适配层工作，却能防止文案变更破坏控制流。

## 失败诊断

| 现象 | 首查证据 | 根因 | 处置 |
|---|---|---|---|
| partial 被 UI 显示全部成功 | 顶层/逐项状态映射 | 只检查 HTTP/顶层布尔 | 更正展示，逐项对账 |
| 模型看到堆栈和秘密 | raw/result projection | 无敏感字段分级 | 轮换秘密、收紧投影与日志 |
| 空页被说成无数据 | cursor/snapshot/coverage | 无分页范围语义 | 补 cursor 与完成标记 |
| success 无业务 ID | evidence 和后置条件 | adapter 自行宣告成功 | 降级 unknown，回读核验 |
| 新输出字段让旧消费者崩溃 | output compatibility tests | strict 旧解析器 | 版本化响应或容忍新增字段 |

## 指标与分母

- **输出合同通过率（比例）：** 分子为工具原始结果经归一化后通过固定 output schema 和状态不变量的结果数；eligible denominator 为适配器实际返回或产生异常映射的所有 attempts；传输失败也应形成类型化结果，不得从分母删除。
- **无证据 success 率（严重比例）：** 分子为 status=success/成功子项却缺权威 evidence 的结果数；eligible denominator 为所有 success 或 partial 中成功子项；零分母记 `not_applicable`。
- **部分结果完整率（比例）：** 分子为 partial 结果中每个请求项均有唯一 item key、状态和适用证据/错误的结果数；eligible denominator 为所有 partial 结果数。

## 验证清单

- [ ] HTTP/SDK 状态不会直接成为业务 success。
- [ ] empty、partial、accepted、rejected、failed、unknown 有独立 fixture。
- [ ] structuredContent 通过 outputSchema 后仍检查来源与证据。
- [ ] 批量 summary 可从 items 确定性重算。
- [ ] 原始结果、模型投影、用户投影和审计投影分离。
- [ ] 旧消费者对新增字段和新状态有兼容策略。

## P0-P4 项目映射

| 阶段 | 本页交付 | 验收证据 |
|---|---|---|
| P0 | 四类返回与部分失败 fixture | 状态映射断言 |
| P1 | output schema、normalizer、verifier | [[P1-05-契约与接口]] 与测试报告 |
| P2 | 用户/模型差异化投影 | 回注 Trace 和泄漏负测 |
| P3 | 企业批量、分页与异步回执 | 逐项对账和迟到更正 |
| P4 | 平台输出版本和消费者兼容 | 多租户契约门禁与迁移报表 |

## 面试追问

### 1. 为什么工具不能只返回字符串？

- **高频答法：** 自然语言无法稳定区分空、部分成功、拒绝、可重试失败和未知，也难以关联回执；应返回类型化状态、数据、错误和证据。
- **加分点：** 明确 structured result 仍不证明业务事实。

### 2. 批量调用一个成功一个失败如何建模？

- **回答主线：** 顶层 partial，逐项稳定 key、状态、证据/错误，summary 可重算；后续只处理失败项且保持幂等。

### 3. 相关题卡

[[QB-K07-工具调用与协议#Q-K07-004：工具返回值与错误怎样支持恢复而不诱导模型？|Q-K07-004]]、[[QB-K07-工具调用与协议#Q-K07-006：跨系统部分成功怎样补偿并保留责任？|Q-K07-006]]。

## 权威资料与事实边界

- [MCP Tools 规范 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)（英文，核验：2026-09-02）：支持 outputSchema、structuredContent、内容类型和结果校验责任；本文状态 envelope 是工程设计。
- [JSON Schema Specification](https://json-schema.org/specification)（英文，核验：2026-09-02）：支持输出结构验证的方言基础；它不定义业务 evidence 或权限。
- [OpenAPI Specification 3.2.0](https://spec.openapis.org/oas/v3.2.0.html)（英文，核验：2026-09-02）：支持响应 Schema 与多媒体类型等 API 描述；Agent 回注投影需另行设计。

## 关联导航

[[K07-C02-N03-组合约束Tagged-Union与生成友好性|上一页：组合约束]] · [[K07-C02-章节导读|上级：Tool Schema 设计]] · [[K07-C02-N05-Schema版本兼容弃用与迁移|下一页：版本兼容]] · [[K07-C05-章节导读|后续：返回值与错误建模]] · [[K07-领域地图]]
