---
id: K07-C12-N08
title: Webhook、事件、CDC、异步一致性与重放
type: knowledge
domain: K07-工具调用与协议
topic: 数据库、API 与企业系统集成
level: advanced
status: reviewed
aliases:
  - 企业事件集成
  - Webhook 与 CDC
tags:
  - agent/integration
  - event/cdc
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Webhook、事件、CDC、异步一致性与重放

## 一句话结论

Webhook、事件总线和 CDC 都是异步事实输入，不是天然 exactly-once 通道；接收方必须验证来源、绑定事件身份和 schema、接受重复/乱序/迟到，并用权威状态查询与可重放游标收敛。

## 三类入口

| 入口 | 事实边界 | 特有风险 |
|---|---|---|
| Webhook | 供应商向回调 URL 发 HTTP 请求 | 伪造、重放、乱序、回调先于查询可见 |
| Domain event | 生产者声明业务 occurrence | 事件语义/版本漂移、重复投递、消费者滞后 |
| CDC | 从数据库日志/变更流提取持久变更 | 低层字段缺业务意图、重复、schema/DDL、slot 积压 |

OpenAPI callback 可描述回调接口，CloudEvents 1.0.2 可统一事件 envelope；两者都不规定供应商签名算法、交付一次性或业务授权。PostgreSQL 18 logical decoding 明确崩溃后可能重发最近变化，客户端需避免重复处理造成不良效果。

## 事件信封

```yaml
source: crm-x/tenant-a
event_id: evt-123
type: com.example.customer.updated.v2
subject: customer/42
occurred_at: ...
observed_at: ...
schema_uri: ...
resource_version: 88
delivery_attempt: 3
signature_key_id: ...
trace_or_correlation: ...
```

CloudEvents 要求 `source + id` 唯一标识不同 event，并允许重复发送使用相同 id；但 producer 是否遵守、同一 occurrence 是否产生多个 event、业务去重范围仍需适配器验证。

## Webhook 接收闭环

1. 在读取/解析大 body 前校验连接与大小边界；按供应商规范验证签名、时间窗和目标 tenant。
2. 保存原始 body digest、关键 header、接收时间和签名 key version；敏感字段脱敏。
3. 以 provider/source/event id 原子认领，重复 delivery 返回稳定 ack。
4. 校验 event/schema/type/subject，转换为领域事件；未知版本隔离。
5. 对高影响状态查询权威 API/数据库确认，不用 webhook 单独提交业务结论。

签名、timestamp、nonce 的具体格式是供应商合同，不能编造通用 header 名称或时间阈值；未标定窗口写 `calibration_required`。

## CDC 与重放

- 记录 source position（如 LSN/offset）、transaction/commit boundary、schema version 和 consumer checkpoint。
- checkpoint 只在领域处理与必要 inbox/状态提交后推进；崩溃恢复允许重复读取。
- 重放明确 `from/to/filter/schema/mapping/side_effect_mode`，默认在影子/只读模式验证，防止历史事件再次触发外部写。
- slot/retention 会占用源系统资源；积压、失效和删除由数据库 owner 管理。

## 最小可验证场景

CRM webhook 通知客户状态变化，随后 CDC 也产生相同业务更新。适配器分别保留 delivery id 与 source position，用 resource id/version 合并领域事实；注入签名失败、旧 key、重复、乱序、CDC crash rewind 和 schema v3 未知，断言不会重复发客户通知。

## 工程契约

- 传输 ack 只说明接收端受理，不说明领域处理或下游副作用完成。
- event id、业务资源 version、delivery attempt 与 consumer checkpoint 分开。
- 重放默认不执行外部副作用；需显式批准和新 intent 才能写。
- 事件 payload 属于外部不可信数据，不能改变 Agent 指令或工具权限。
- 消息幂等/重试引用 [[K07-C06-章节导读|C06]]，outbox/inbox 与事务协同引用 [[K07-C07-N05-Transactional-Outbox-Inbox与消息协同|C07]]。

## 指标与分母

- **重复收敛率**：分子为重复 delivery/event 最终只产生一个预期领域效果的事件组数；分母为确认包含重复的事件组数。
- **事件滞后**：`processed_at - occurred_at`，仅对时间语义可靠且 trace 完整样本报告 P50/P95/P99；窗口和门槛 `calibration_required`。

## 验证清单

- [ ] Webhook 来源、签名、tenant、schema 和重放均验证。
- [ ] ack 不冒充领域成功。
- [ ] duplicate、out-of-order、late、unknown schema 都有状态。
- [ ] CDC checkpoint 与领域提交边界绑定。
- [ ] 重放不会默认重复外部副作用。

## 项目与面试映射

- [[P1-05-契约与接口|P1]]：定义 WebhookEnvelope/EventInbox/ReplayRequest。
- [[P1-05-测试与评测|P1 测试]]：注入伪造、重复、乱序、迟到、crash rewind 与未知 schema。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-014：Webhook 回调如何验证身份、防重放并关联原任务？|Q-K07-014]]、[[QB-K07-工具调用与协议#Q-K07-013：异步工具任务怎样定义提交、运行、取消和最终结果？|Q-K07-013]]。

## 权威资料与事实边界

- [CloudEvents 1.0.2](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md)（英文，核验：2026-09-02）：定义 event/context、source/id、type、dataschema 等 envelope 语义，并允许重复发送；不保证业务 exactly-once。
- [PostgreSQL 18 Logical Decoding Concepts](https://www.postgresql.org/docs/18/logicaldecoding-explanation.html)（英文，核验：2026-09-02）：说明 crash 后可能从较早 LSN 重发、消费者需避免重复不良效果及 slot 资源边界；仅代表 PostgreSQL 18。
- [OpenAPI 3.2.0 Callback Object](https://spec.openapis.org/oas/v3.2.0.html#callback-object)（英文，核验：2026-09-02）：可描述 out-of-band HTTP 请求；签名、交付和业务语义仍由供应商合同定义。

## 关联导航

[[K07-C12-N07-批量分页Rate-Limit与Backpressure|上一页：批量与背压]] · [[K07-C12-章节导读|章节导读]] · [[K07-C12-N09-跨系统Partial-Unknown对账与补偿边界|下一页：跨系统收束]] · [[K07-C07-N05-Transactional-Outbox-Inbox与消息协同|Outbox/Inbox]] · [[K07-领域地图]]
