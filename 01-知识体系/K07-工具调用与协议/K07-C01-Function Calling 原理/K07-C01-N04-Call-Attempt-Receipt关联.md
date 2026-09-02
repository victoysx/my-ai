---
id: K07-C01-N04
title: Call Attempt Receipt 关联
type: knowledge
domain: K07-工具调用与协议
topic: Function Calling 原理
level: advanced
status: reviewed
aliases:
  - Call Attempt Receipt
  - 调用尝试回执关联
tags:
  - agent/tools/correlation
  - agent/observability/trace
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Call Attempt Receipt 关联

## 一句话结论

`call_id` 标识一个逻辑动作，`attempt_id` 标识一次物理尝试，`receipt_id` 标识外部系统证据；Trace 负责跨服务定位，幂等键负责合并业务重复，它们用途不同、不能互相代替。

## 前置知识

- 已读 [[K07-C01-N03-调用生命周期与状态机]]。
- 理解一次逻辑调用可因网络、租约接管或重试产生多个 attempts。
- 知道可观测链路和业务账本承担不同责任。

## 本页要解决的问题

1. `trace_id`、`turn_id`、`call_id`、`attempt_id`、幂等键和回执 ID 如何分工？
2. 响应丢失后重试时，怎样确认是同一个业务动作而不是新动作？
3. 为什么一条完整 Trace 仍不足以证明付款、发信或创建订单成功？

## 标识符语义

| 标识符 | 标识对象 | 典型基数 | 生成/权威方 |
|---|---|---|---|
| `trace_id` | 一条跨组件诊断链 | 一个 Trace 多个 spans/calls | 可观测入口或上游 |
| `turn_id` | 一次会话决策轮 | 一轮可有多个 calls | Agent 运行时 |
| `call_id` | 一个稳定逻辑调用意图 | 一个 call 可有多个 attempts | 工具运行时 |
| `attempt_id` | 一次物理执行尝试 | 每次派发唯一 | 执行器/调度器 |
| `idempotency_key` | 业务上应合并的重复请求 | 多个 calls 也可能共享 | 可信业务边界 |
| `operation_id` | 下游异步任务 | 一个 attempt 可返回一个 | 下游服务 |
| `receipt_id` | 一项权威业务结果证据 | 可一对一或一对多 | 权威业务系统 |

推荐不变量：

```text
call_id != attempt_id != receipt_id
trace_id is correlation, not authorization or proof
idempotency_key is semantic deduplication, not tracing
```

## 核心关联模型

```mermaid
flowchart LR
    T[trace_id] --> U[turn_id]
    U --> C1[call_id c1]
    U --> C2[call_id c2]
    C1 --> A1[attempt_id a1]
    C1 --> A2[attempt_id a2]
    A1 --> O1[operation_id op1]
    A2 --> O1
    O1 --> R1[receipt_id r1]
    C1 -. business dedupe .-> K[idempotency_key k1]
```

同一 `call_id` 下的 a1 和 a2 是技术尝试；如果响应丢失，a2 应携带同一幂等键或先查询 op1。反之，用户明确修改金额、收件人或目的时，应创建新逻辑调用和新业务键，即使仍在同一 Trace。

## W3C Trace Context 的边界

W3C Trace Context 标准化 `traceparent` 和 `tracestate` 的传播，使跨供应商组件能关联 Trace。`traceparent` 包含 trace-id、parent-id 和 flags；它解决“这段工作属于哪条链路”，不解决：

- 当前用户是否获权；
- 两个请求是否是同一业务动作；
- 下游是否完成副作用；
- Trace 字段是否可作为审计不可抵赖证据。

不要把客户 ID、邮箱、完整参数或秘密放入 Trace ID/headers。Trace 可被外部调用者伪造或关联，进入审计前必须标记来源并按信任边界处理。

## 最小数据结构

```json
{
  "call_id": "call_c1",
  "turn_id": "turn_42",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "idempotency_key_digest": "sha256:...",
  "attempts": [
    {"attempt_id":"a1","outcome":"timeout","operation_id":"op9"},
    {"attempt_id":"a2","outcome":"reconciled","operation_id":"op9"}
  ],
  "receipt": {
    "receipt_id":"pay_778",
    "source":"payments-ledger",
    "postcondition":"invoice_paid",
    "observed_at":"2026-09-02T10:00:08+08:00"
  }
}
```

敏感参数与幂等键原文应存于受控账本；通用日志只保留不可逆摘要、分级字段或安全引用。

## 最小可验证示例

场景：支付发票 `INV-7`，第一次请求在 8 秒超时。

1. 创建 `call_id=c1`，从可信租户、发票、金额和动作语义生成业务幂等键 k1。
2. `attempt_id=a1` 请求供应商，供应商已扣款但响应丢失。
3. Worker 重启后恢复 c1，发现 a1 未知；先用 k1/operation 查询。
4. 查询返回 `receipt_id=pay-9`，不得再发起新扣款；c1 终态成功。
5. 若必须重发，`attempt_id=a2` 仍携带 k1；供应商应返回同一业务结果或冲突。

验收负例：每次 attempt 生成随机幂等键会产生重复付款；复用同一 `attempt_id` 会掩盖物理重试；只有 Trace spans 而没有 receipt 时仍应为 unknown。

## 工程契约

- **Call：** 在首次外部执行前持久化，绑定主体、意图摘要、工具版本、参数摘要和 deadline。
- **Attempt：** 每次派发唯一，记录 owner、开始/结束、目标、响应分类和下游 operation 引用。
- **Receipt：** 记录权威来源、业务实体、后置条件、观察时间、签名/摘要或回读引用；不得由模型生成。
- **关联：** OpenAI Function Calling 的 `call_id` 可关联模型 function call 与 function output，但企业运行时仍需独立 attempt/receipt 语义。
- **传播：** Trace headers 只经过允许的信任边界，跨租户或外部供应商时应用采样、重建或清洗策略。
- **查询：** 支持用 call、幂等键或 operation 查询当前已知状态，但按最小权限限制结果字段。

## 边界与权衡

- 本页不展开幂等键构造、存储窗口和重试预算，见 [[K07-C06-章节导读]]。
- 全链路 ID 提高诊断能力，也增加关联隐私风险；字段最小化、租户隔离、保留期限和访问审计必须同时设计。
- UUID 等随机唯一值适合关联，不自动具备业务去重语义；业务键应由受信服务按动作身份构造并保护原文。
- 外部 receipt 可能只证明“供应商接受”，未必证明最终业务后置条件；receipt 类型必须声明证据等级。

## 失败诊断

| 现象 | 对照字段 | 根因 | 修复 |
|---|---|---|---|
| 重试后重复扣款 | call、attempt、幂等键 | 每次尝试生成新业务键 | 以逻辑动作固定键并先查询 |
| 两个不同动作被合并 | 参数/主体/目的摘要 | 键粒度过粗 | 版本化 canonicalization 和业务语义 |
| Trace 有成功 span 但无订单 | span status、receipt、后置条件 | 可观测成功越层解释 | 以业务回读定终态 |
| 无法把工具输出回到请求 | 模型 call ID 与运行时 call ID 映射 | 关联丢失/复用 | 建立不可变映射和唯一约束 |
| 日志串租户 | trace baggage、查询 ACL | 传播敏感上下文或索引隔离失败 | 清洗传播字段、按租户授权查询 |

## 指标与分母

- **关联完整率（比例）：** 分子为可从逻辑调用解析到全部 attempts，并在存在外部回执时解析到 receipt 的调用数；eligible denominator 为观察窗内被运行时受理的唯一调用数；尚未产生 receipt 的拒绝/取消不以缺 receipt 计错，但应符合其状态契约；零分母记 `not_applicable`。
- **重复副作用率（严重比例）：** 分子为同一业务动作在幂等窗口内产生超过一次不可期望副作用的动作组数；eligible denominator 为观察窗内至少产生一次副作用的唯一业务动作组数；补偿动作不与原动作混计，测试流量单列。
- **孤儿 attempt 积压（存量）：** 超过工具确认窗口且不能关联有效 call 的 attempts 数量及年龄分位数；任何孤儿写 attempt 触发告警。
- **Trace 敏感字段违规率（严重比例）：** 分子为抽检/扫描发现受禁止 PII、秘密或完整参数的 Trace 数；eligible denominator 为完成策略扫描的 Trace 数；按字段类别和传播边界报告。

## 验证清单

- [ ] 一个 call 的每次实际派发都有不同 attempt ID。
- [ ] 同一业务动作重试复用业务幂等语义，不复用 attempt ID。
- [ ] Trace span 成功不会绕过 receipt/postcondition 检查。
- [ ] 模型 call ID 和内部 call ID 的映射唯一、可查询且不跨租户。
- [ ] Trace、日志和账本执行不同的敏感字段保留策略。
- [ ] 响应丢失、Worker 崩溃和迟到回执可用同一链路收束。

## P0-P4 项目映射

| 阶段 | 本页交付 | 验收证据 |
|---|---|---|
| P0 | 一 call 两 attempts 一 receipt 的 fixture | 关联图和重复键负例 |
| P1 | Tool Runtime 账本、索引和查询 API | [[P1-05-契约与接口]] 与状态事件 |
| P2 | Agent turn、model call、runtime call 映射 | 单次对话端到端 Trace |
| P3 | 企业系统 operation/receipt 对账 | 下游回执、后置条件和异常清单 |
| P4 | 多租户 Trace 与业务账本隔离 | 网关脱敏、租户 ACL、跨域传播测试 |

OpenClaw 可以作为多组件 Trace 与工具调用关联案例；若其当前版本未提供业务 receipt，知识页应明确该案例只能证明调用链观测，不能证明外部业务动作。

## 面试追问

### 1. trace_id、call_id 和幂等键有什么区别？

- **高频答法：** trace_id 用于跨组件诊断，call_id 表示一个逻辑调用，幂等键表达业务重复合并；一个 Trace 可有多个 calls，一个 call 可有多个 attempts。
- **加分点：** receipt 才承担外部结果证据，并说明隐私边界。

### 2. 请求超时后可以直接重试吗？

- **回答主线：** 先保持结果未知，用 call/幂等键/operation 查询；只有工具契约允许、剩余 deadline 和重试预算足够时才以同一业务键发新 attempt。
- **失分点：** “最多重试三次”但没有结果查询和重复副作用处理。

### 3. 相关题卡

[[QB-K07-工具调用与协议#Q-K07-005：超时、重试与幂等怎样避免重复副作用？|Q-K07-005]]、[[QB-K07-工具调用与协议#Q-K07-007：工具权限、沙箱和审计如何形成执行闭环？|Q-K07-007]]。

## 权威资料与事实边界

- [W3C Trace Context](https://www.w3.org/TR/trace-context/)（英文，核验：2026-09-02）：规范定义 `traceparent`、`tracestate` 及 trace-id/parent-id 的传播语义，并提示隐私与安全风险。本文的 call/attempt/receipt 模型是业务运行时外推。
- [OpenAI Function Calling 指南](https://developers.openai.com/api/docs/guides/function-calling)（英文，核验：2026-09-02）：用于 function call 与 function call output 通过 `call_id` 关联的实现事实；不能据此推导外部业务回执。
- [OpenTelemetry GenAI Semantic Conventions Registry](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/)（英文，核验：2026-09-02）：提供生成式 AI 与工具执行观测属性参考，并提示工具参数/结果可能敏感；相关语义约定存在稳定性标记，采用时必须锁定版本，不能当永久统一合同。

## 关联导航

[[K07-C01-N03-调用生命周期与状态机|上一页：调用生命周期与状态机]] · [[K07-C01-章节导读|上级：Function Calling 原理]] · [[K07-C01-N05-工具结果回注与事实升级|下一页：工具结果回注与事实升级]] · [[K04-C04-N03-工具派发回调与动作账本|跨域：动作账本]] · [[K07-领域地图]]
