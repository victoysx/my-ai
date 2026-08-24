---
id: K04-C06-N03
title: 回调Webhook计时器与关联
type: knowledge
domain: K04-Agent系统架构
topic: 同步异步与事件驱动
level: advanced
status: reviewed
aliases:
  - Agent异步回调协议
  - Webhook计时器竞态与关联
tags:
  - integration/webhook
  - runtime/timer
  - observability/correlation
created: 2026-08-24
updated: 2026-08-24
---

# 回调Webhook计时器与关联

## 一句话结论

异步回调必须绑定稳定任务/动作身份并验证来源、完整性、时效、去重和状态前置条件；回调、轮询与计时器是可能并发到达的信号，只能通过持久化条件状态转换和权威读取决定业务终态。

## 前置知识

- [[K04-C06-N02-队列投递顺序与可见性]]：回调也会重复、乱序、延迟和丢失，`2xx` 只是交付边界。
- [[K04-C05-N01-身份层级关联与追踪键]]：task、action、event、correlation、causation 和 trace ID 职责不同。
- [[K04-C03-N01-节点边守卫与终态语义]]：等待、超时、恢复和人工介入要成为显式转换。
- [[K04-C02-N02-类型化数据包与上下文传播]]：跨系统信号需要版本化 envelope 与完整性信息。

## 解决的问题

Agent 提交外部深度调研、支付退款或生产变更后，第三方稍后发送 Webhook。回调可能早于“已提交”状态落库，也可能在计时器已触发超时后才到；服务端因未及时返回 `2xx` 接收重复回调；攻击者重放旧 payload；代理修改 body 导致验签失败；供应商回调说成功，但业务权威查询仍显示处理中。

如果系统以“第一个到达的信号”为真，计时器和回调会抢写终态；若以 trace ID 或 callback URL 当业务身份，跨天恢复和重试将无法关联；若验签成功就直接执行下游动作，合法旧消息也能被重放。需要把交付、认证、关联、采纳与业务确认拆开。

## 准确定义与术语

| 术语 | 含义 | 边界 |
|---|---|---|
| callback | 先前请求定义的异步响应入口 | 不必是通用事件订阅 |
| Webhook | 通过 HTTP 向订阅方推送通知的集成模式 | URL 本身不提供身份认证 |
| subscription | 生产者与接收端、事件类型、策略的注册关系 | 需要生命周期与撤销 |
| timer | 到期后产生检查/转换资格的持久化时间条件 | 到期不等于业务失败 |
| correlation ID | 将异步消息关联到业务会话/任务的标识 | 不证明因果或授权 |
| causation ID | 指向触发该信号的直接事件/命令 | 不等于 trace parent |
| signature | 对选定消息组件的密码学完整性/来源验证 | 不自动防止有效消息重放 |
| replay protection | 对时间窗、nonce/event ID、订阅和去重状态的验证 | 不等于业务幂等 |
| reconciliation | 主动读取权威系统以确认结果 | 可能仍返回未知 |

OpenAPI callback 用运行时表达式描述提供方对调用方 URL 发出的带外请求；AsyncAPI correlation ID 描述消息 payload/header 中用于匹配请求与响应的位置。二者提供契约表达，不自动实现鉴权、重试、状态机或权威终态。

## 核心机制

### 1. 创建持久等待记录后再暴露回调

提交外部动作前先持久化 task/action、订阅/关联 token、期望事件类型、Schema 版本、状态版本、deadline/timer、来源约束和结果查询方式。外部调用成功返回受理引用后，保存 provider reference。若本地写入与外部提交之间出现未知结果，进入对账而非重新生成动作。

> [!note] 模拟教学 Schema
> 下列字段、ID 和状态均为模拟教学，不是 OpenAPI、AsyncAPI 或厂商 Webhook API；任何到期/重试数字均须实测与 owner 批准，未批准为 `blocked_not_ready`。

```yaml
wait_record:
  task_id: task_demo_research
  run_id: run_demo_research
  action_id: action_demo_external_job
  provider_reference: provider_demo_reference
  expected_message_type: research.job.completed
  expected_schema_version: demo_v
  correlation_token_digest: demo_digest
  state: waiting_callback
  state_version: demo_version
  deadline_at: demo_absolute_timestamp
  timer_id: timer_demo_reconcile
  authority_query: provider_status_api
```

关联 token 使用不可猜、最小暴露的引用；callback URL 不携带主体 PII、长期密钥或可直接授权任意 task 的明文。若支持客户自定义 URL，注册、解析、重定向、DNS/网络出口和域名所有权必须受控，避免把 Webhook sender 变成任意网络访问代理。

### 2. 接收时按顺序验证再快速确认

```text
transport limit -> canonical bytes -> signature/key -> timestamp/nonce
-> subscription/source -> schema/type -> event dedup
-> correlation/tenant -> state precondition -> durable inbox -> 2xx
```

先限制请求体、方法和媒体类型；按签名协议指定的原始组件验证，避免解析/重序列化破坏 canonical form；检查密钥/算法/覆盖组件、签名创建/过期时间；再验证订阅、事件类型、租户和 Schema。持久写入 inbox 后快速响应，耗时业务处理走内部队列。

HTTP Message Signatures（RFC 9421）定义对 HTTP 消息组件签名的机制，但安全性取决于应用选择覆盖哪些组件、如何分发密钥和验证时间；不能只签 body digest 却忽略目标、方法、时间和关键头，也不能把“签名有效”当“业务状态可采纳”。

### 3. 分开五类身份

| 身份 | 用途 | 重复时 |
|---|---|---|
| subscription ID | 哪条注册关系允许该来源/类型 | 生命周期内稳定 |
| event/delivery ID | 哪条通知及哪次交付 | event 稳定，delivery 可变 |
| task/run/action ID | 本系统等待哪个业务动作 | 同一动作重投不变 |
| provider reference | 供应商权威任务引用 | 按供应商契约 |
| trace/span context | 遥测因果可见性 | 可缺失、重建或用 link 关联 |

W3C Trace Context 可跨 HTTP 传播 `traceparent`/`tracestate`，但 trace 可能采样或跨长等待切断。业务关联必须独立持久化；接收回调时可为其创建新 trace，并用 span link 或业务属性关联提交 trace，不能把外部可写 trace 字段当授权或 task 主键。

### 4. 用 CAS 收敛计时器与回调竞态

计时器到期表示“有资格检查”，而不是直接把任务改成失败。回调、timer、poller 和人工动作都通过状态版本/compare-and-set 申请转换：

```mermaid
stateDiagram-v2
    [*] --> waiting_callback
    waiting_callback --> callback_received: valid inbox + CAS
    waiting_callback --> reconciliation_due: timer fires + CAS
    reconciliation_due --> callback_received: late valid callback
    reconciliation_due --> business_confirmed: authority query confirms
    reconciliation_due --> waiting_callback: authority still processing + approved policy
    callback_received --> business_confirmed: authority/result precondition verified
    callback_received --> reconciliation_due: payload conflicts with authority
    reconciliation_due --> manual_review: cannot determine safely
    business_confirmed --> [*]
```

失败的 CAS 不丢信号：处理方读取最新状态，判断为重复、迟到但可采纳、冲突需对账或已终结需归档。只有状态 owner 能写业务终态，通知 handler 不直接覆盖。

### 5. 把“接收”与“采纳”分离

接收记录保留原始 payload digest、验证结果、签名元数据、subscription/event/delivery、接收时间与失败原因；采纳记录保留 task/action、旧新状态版本、使用的权威证据和 actor。验签通过但状态版本过旧的回调可记为 `valid_but_stale`，不能覆盖新结果。

对资金和生产变更，Webhook 是唤醒/提示信号：handler 再用 provider reference 从权威 API 读取当前状态，或以业务系统状态为准。只有供应商契约明确 payload 本身就是可验证权威记录时，才能在声明范围内减少二次读取。

### 6. 设计丢失、重复和乱序恢复

- **丢失**：持久 timer/poller 到期查询权威源，不无限等待内存计时器。
- **重复**：event ID + subscription + payload digest 去重；同 ID 不同 digest 隔离为冲突。
- **乱序**：检查 provider/task version、前置状态与事件类型；迟到完成不能复活已取消的新动作。
- **回调失败**：发送方按其契约重试，接收方快速持久化；自身处理失败走内部重试/死信。
- **密钥轮换**：按 key ID 与受控重叠窗口验证，禁止无限接受旧密钥；轮换策略需演练。

### 7. 让 timer 可恢复且受控制纪元约束

timer 必须持久化，并在 worker 重启/迁移后可重建；记录 expected state/version、任务 release 和 control epoch。旧 run 的 timer 到期不能关闭新 run，已取消任务的旧回调也不能触发新副作用。墙钟回拨、暂停和调度延迟意味着“准点触发”不是安全不变量；业务逻辑以“不得早于”和状态前置条件判断。

## 最小可验证示例

> [!example] 模拟教学：企业调研外部作业
> 下列 ID、Schema、状态和时序是模拟教学，不是厂商 API 或真实 SLA。具体签名窗口、body 上限、poll 间隔和 timer 时间未批准时均为 `blocked_not_ready`。

调研 Agent 提交外部文档解析作业并进入 `waiting_callback`。回调先落 inbox，再查询 provider authority；timeout timer 只发起 reconciliation。最终报告只有在 provider reference、工件 digest、run manifest 和状态版本一致时采纳。

```text
Agent -> wait store: create(action, expected callback, timer)
Agent -> provider: submit(action correlation)
provider --> Agent: accepted(provider reference)
provider -> webhook: completed(event, provider reference, signature)
webhook -> inbox: verify + persist
webhook --> provider: 2xx
inbox worker -> provider authority: GET current result
inbox worker -> task state: CAS(waiting -> business_confirmed)
timer -> task state: CAS(waiting -> reconciliation_due) [may race]
```

### 失败注入

- 让 provider 在 handler 返回前重复交付，验证只有一个 inbox 事实被采纳，但 delivery 尝试可观测。
- 修改签名覆盖组件或 body 字节，验证在解析成业务命令前拒绝。
- 重放一条签名仍有效但 event ID 已处理的消息，验证不再次触发状态或副作用。
- 同时释放 callback 与 timer，验证 CAS 只产生一条合法转换，失败方读取并归类。
- 让回调先于 provider reference 保存到达，验证 inbox 可暂存并在关联完成后重试，不绑定到相似 task。
- 发送旧 run/旧 state version 的迟到成功，验证记为 stale 并对账，不复活已取消动作。
- 使 Webhook payload 报成功而 authority 仍处理中，验证任务保持待核验，不把 `2xx`/验签结果当终态。
- 重启 timer worker，验证持久 timer 可恢复，且旧 control epoch 无权更新新任务。

### 权威验证

对齐 inbox、签名验证记录、wait record、provider authority、工件 digest、任务状态历史和 timer 日志。通过条件是每条信号都有归类、只有状态 owner 提交终态、无跨租户/跨 run 误关联、迟到/重复信号不产生第二个业务效果。

## 方案权衡与适用边界

- Webhook 延迟低且减少轮询流量，但要求公网/网络入口、签名、重放防护、去重和发送方重试协作。
- 轮询控制权在接收方，易于从丢回调恢复，却增加 API 配额和陈旧窗口；应有总预算、抖动和终止条件。
- callback URL 灵活但扩大 SSRF、凭据泄漏和生命周期管理面；稳定平台入口 + opaque correlation 通常更易治理。
- 二次权威读取增加延迟/成本，却能降低伪造、乱序和状态陈旧带来的错误采纳；高风险动作通常值得。
- HTTP Message Signatures 可保护选定消息组件，不提供机密性，也不证明签名前的数据真实或签名者有业务授权。
- AsyncAPI/OpenAPI 描述接口与关联位置，不自动生成持久 timer、幂等 handler 或状态机。
- timer 提供恢复触发条件，不保证实时调度；对硬实时或法定截止需要独立基础设施与责任评审。

## 常见失败与排查

| 失败 | 信号 | 排查与纠正 |
|---|---|---|
| 返回 `2xx` 前做长任务 | provider 重试、并发 handler 堆积 | 验证后持久 inbox，快速响应，内部处理 |
| callback URL 当身份/权限 | 猜测 URL 即可写 task | 独立鉴权、opaque token、tenant/task 状态校验 |
| 验签后直接执行 | 合法旧消息被重放 | timestamp/nonce/event 去重 + 业务幂等/状态前置 |
| 解析后再验原文签名 | 代理/JSON 规范化导致误验 | 按协议保存并验证 canonical 原始组件 |
| trace ID 当 correlation | 跨天/采样后回调孤立 | 稳定 task/action/provider reference，trace 用 link |
| timer 到期直接失败 | 迟到成功与 timeout 互相覆盖 | timer 触发 reconciliation，CAS 转换 |
| 内存 timer | 进程重启后永不检查 | 持久 timer、恢复扫描和 control epoch |
| 同 event ID 不同 payload | 静默覆盖或错误去重 | 比较 digest，隔离冲突并调查来源 |

## 验证清单

- [ ] 提交前持久化等待记录、稳定 action/关联、expected type/version 和 timer。
- [ ] 回调入口验证大小/类型、签名、密钥、时效、subscription、Schema、tenant 与状态。
- [ ] inbox 持久化成功后快速响应；业务处理不阻塞 Webhook 请求。
- [ ] event 与 delivery 去重分开，同 ID 不同 digest 会隔离。
- [ ] task/action/provider reference 负责业务关联，trace 仅用于遥测。
- [ ] callback、timer、poller 和人工动作通过 CAS/版本条件竞争。
- [ ] timer 到期触发权威查询，不直接断言失败。
- [ ] 高风险结果以权威系统确认，回调 payload 不被无条件采纳。
- [ ] 覆盖重复、丢失、乱序、篡改、迟到、重启和旧纪元失败注入。
- [ ] 示例数字/Schema 已标模拟教学；未批准门槛为 `blocked_not_ready`。

## 项目映射

- [[P0-项目地图|P0 最小可用 Agent]]：长工具调用使用 task/action 关联，至少提供持久等待状态和轮询恢复。
- [[P2-项目地图|P2 知识与检索 Agent]]：解析/抓取供应商回调与 run manifest、工件 digest 对齐后才能进入报告。
- [[P3-项目地图|P3 业务场景系统]]：退款、工单和生产回调先验签/去重，再从业务权威源核验。
- [[P4-项目地图|P4 平台与多 Agent]]：集中提供订阅注册、签名密钥、inbox、durable timer、CAS 状态与回调审计。

## 高频面试追问

1. **Webhook 返回 `2xx` 说明什么？**
   - 只说明接收端按 HTTP 约定接受了该请求；是否完成业务处理取决于 inbox、状态机和权威确认。
2. **验签成功为什么还要去重？**
   - 签名消息仍可被合法重试或重放；去重与状态前置条件阻止重复采纳/副作用。
3. **回调和超时同时发生怎么办？**
   - 两者作为信号竞争条件状态转换；timer 通常触发对账，失败的 CAS 读取最新状态并归类。
4. **能否用 trace ID 关联异步回调？**
   - 可用于遥测 link，但不能作为唯一业务关联；trace 可能采样、切断或由外部伪造。
5. **Webhook 说成功还要查询吗？**
   - 对高风险动作通常要。Webhook 可作为唤醒信号，权威 API/业务库决定终态。
6. **怎样处理迟到回调？**
   - 校验 action/run/state version；合法且仍适用则采纳，否则记录 stale/conflict 并对账，不覆盖新状态。

## 参考资料

1. OpenAPI Initiative, [OpenAPI Specification 3.1.1: Callback Object](https://spec.openapis.org/oas/v3.1.1.html#callback-object), 访问日期：2026-08-24。定义使用运行时表达式描述带外 callback 请求的契约。**外推边界**：OpenAPI 不实现 callback 持久化、鉴权、重试、幂等或业务终态。
2. AsyncAPI Initiative, [AsyncAPI Specification 3.0.0: Correlation ID Object](https://www.asyncapi.com/docs/reference/specification/v3.0.0#correlationIdObject), 访问日期：2026-08-24。定义消息中 correlation ID 的位置表达。**外推边界**：相关性不证明因果、租户授权或消息真实性。
3. IETF, [RFC 9421: HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421.html), 访问日期：2026-08-24。定义对选定 HTTP 消息组件创建和验证签名。**外推边界**：应用仍须选择安全覆盖组件、密钥信任、时间与重放策略；签名不提供业务幂等。
4. W3C, [Trace Context Recommendation](https://www.w3.org/TR/trace-context/), 访问日期：2026-08-24。规定 `traceparent` 与 `tracestate` 的跨系统传播。**外推边界**：Trace Context 是遥测关联协议，不是 task 身份、认证或审计完整性协议。

## 相关导航

上级：[[K04-C06-章节导读|同步异步与事件驱动]]

前后：[[K04-C06-N02-队列投递顺序与可见性]] · [[K04-C06-N04-事件驱动一致性毒消息与重放]]

相关：[[K04-C02-N02-类型化数据包与上下文传播]] · [[K04-C03-N01-节点边守卫与终态语义]] · [[K04-C05-N01-身份层级关联与追踪键]] · [[P3-项目地图|P3 业务场景系统]] · [[面试导航]]
