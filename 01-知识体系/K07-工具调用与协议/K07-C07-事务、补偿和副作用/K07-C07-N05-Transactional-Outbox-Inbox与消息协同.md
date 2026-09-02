---
id: K07-C07-N05
title: Transactional Outbox、Inbox 与消息协同
type: knowledge
domain: K07-工具调用与协议
topic: 事务、补偿和副作用
level: advanced
status: reviewed
aliases:
  - Transactional Outbox and Inbox
  - 事务消息协同
tags:
  - agent/tools/outbox
  - distributed-systems/messaging
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Transactional Outbox、Inbox 与消息协同

## 一句话结论

Transactional Outbox 只把“本地业务变更与待发布事件”纳入同一本地事务，relay 仍可能重复发布；消费者必须用 Inbox/处理记录把“去重认领与本地副作用”原子化，并以消息身份、顺序和对账共同收敛，不能据此宣称端到端 exactly-once。

## 前置知识

- [[K07-C07-N01-事务边界提交点与持久状态|本地事务边界]]
- [[K07-C06-N04-幂等键意图指纹去重范围与并发原子性|幂等与并发原子性]]
- [[K07-C03-N05-同能力多供应商路由与降级|实例路由与降级]]

## Dual Write 问题

服务需要同时更新数据库并发布消息时：

```text
DB commit -> process crash -> message missing
message publish -> DB rollback -> phantom event
```

若数据库和 broker 不共享事务管理器，简单调整先后顺序无法消除窗口。

## Outbox 写入与发布

```text
Local TX:
  update business_state
  insert outbox(event_id, aggregate_id, aggregate_version,
                event_type, payload_ref, created_at)
COMMIT

Relay:
  read committed outbox
  publish(event_id, payload)
  mark published/observe broker ack
```

本地事务防止业务状态与待发事件分裂；relay 在“broker 接收后、mark published 前”崩溃时仍会再次发布，所以 outbox 提供可靠发布基础，不消除重复。

## Inbox 消费边界

```text
Consumer Local TX:
  claim inbox(consumer, message_id)
  check aggregate_version / preconditions
  apply local business effect
  save receipt / next outbox event
COMMIT
```

仅在内存 set 中去重不能跨重启；仅先写 Inbox 再另事务执行业务，会产生“已标处理但效果未发生”的反向 dual write。两者应处于消费者可证明的同一本地原子边界。

## 消息身份与顺序

| 字段 | 用途 |
|---|---|
| event_id/message_id | 单个逻辑事件身份与 Inbox 去重 |
| aggregate_id | 分区/业务实体关联 |
| aggregate_version/sequence | 检测乱序、缺口与重复 |
| causation_id | 指向触发事件/命令 |
| correlation/workflow_id | 关联 Saga 与外部收据 |
| schema/event_version | 决定解析与迁移语义 |

全局严格顺序通常代价高；优先定义业务实体/分区内需要的最小顺序。发现版本缺口时暂停并补齐/对账，不把乱序事件当最新状态覆盖。

## 与 C06 幂等协同

- HTTP/RPC 写调用复用 C06 idempotency key。
- Outbox 事件使用稳定 event ID，不在每次 relay 时重新生成。
- Inbox 以 consumer scope + message ID 原子认领。
- 业务资源仍使用唯一约束、版本条件或领域不变量兜底。
- 不同层的 key 可以关联但语义不同，不能共用一个随机 ID 代替所有合同。

## 最小可验证场景

订单提交与 `OrderCreated` outbox 同事务。relay 在 broker ack 后崩溃，重启再次投递；库存消费者两次收到相同 event ID，Inbox 只允许一次库存占用，但两次消费 attempt 都保留观测事件。

## 工程契约

- Outbox 与业务变更同库、同事务提交；payload/schema/version 可恢复。
- Relay 支持重复发布、积压观测、顺序策略和 poison event 隔离。
- Inbox claim 与消费者业务效果同本地事务，冲突行为稳定。
- 消息身份、业务实体版本、causation 与 workflow 关联贯穿生产/消费。
- 保留期必须覆盖最大迟到、重放与审计/对账窗口；无基线标 `calibration_required`。

## 边界与权衡

- 本页定义本地事务与消息之间的可靠协同；具体 retry/backoff 与幂等 key 生命周期仍归 C06。
- Broker 的特定 FIFO/exactly-once 产品能力不能外推到数据库、外部 API 或整个 Agent 工作流。
- Outbox/Inbox 增加表、relay、清理、积压和 schema 演进成本；只有真实 dual write 边界才需要。
- C08 负责消息身份凭证、访问控制与审计安全。

## 常见失败与诊断

| 现象 | 首查 | 根因 | 处置 |
|---|---|---|---|
| DB 已更新但无事件 | same-tx outbox row | 先 DB 后 publish | 同事务写 outbox |
| 重启后重复库存扣减 | inbox/business tx | 去重只在内存 | 原子 inbox + effect |
| 已标消费但业务没改 | transaction boundary | inbox/effect 分事务 | 合并本地事务 |
| 新事件被旧事件覆盖 | aggregate sequence | 无乱序检测 | version precondition |

## 指标与分母

- **Outbox 未发布年龄**：样本为已提交且未取得发布确认的 outbox 记录；报告 P50/P95/最大值和积压数，按 relay/version/partition 分层。
- **重复消费副作用率**：分子为同 consumer scope + message ID 产生多个持久业务效果的事件数；分母为发生重复投递且至少一次到达业务处理点的事件数；unknown 留在分母。

## 验证清单

- [ ] 业务变更与 outbox 确实处于同一本地事务。
- [ ] Relay ack 后崩溃会重复发布，但不会丢失事件。
- [ ] Inbox claim 与业务副作用同事务。
- [ ] 重复、乱序、缺口、毒消息和迟到消息都有固定处置。
- [ ] 没有把消息产品能力写成端到端 exactly-once。

## P0-P4 项目映射

- **P0：** 内存/测试数据库模拟 dual write 崩溃窗口。
- **P1：** [[P1-05-契约与接口|Runtime]]统一 event/message/workflow 关联字段。
- **P2：** relay 与 consumer 在每个 ack/commit 边界故障注入。
- **P3：** 企业事件总线建立积压、乱序、DLQ 与对账面板。
- **P4：** 多租户平台治理 schema、分区、保留期和重放权限。

## 面试追问

### 有了 Outbox 为什么还需要 Inbox？

Outbox 保证业务变更与“待发送事件”一起落库，但 relay 可能重复发送；Inbox 让每个消费者把去重认领与自己的本地副作用放在同一事务，解决消费侧重复窗口。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-006：跨系统部分成功怎样补偿并保留责任？|Q-K07-006]]。

## 权威资料与事实边界

- [AWS Transactional Outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)（英文，核验：2026-09-02）：说明 dual write、同事务 outbox、重复消息和幂等消费者；特定 SQS 能力不外推为全链路保证。
- [Azure Transactional Outbox with Cosmos DB](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)（英文，核验：2026-09-02）：展示业务数据与事件原子写入后经 change feed/消息系统发布的实现；属于 Azure/Cosmos DB 方案。
- [PostgreSQL 18 Transactions](https://www.postgresql.org/docs/18/tutorial-transactions.html)（英文，核验：2026-09-02）：支撑本地事务边界的 all-or-nothing 语义，不支撑跨 broker 原子性。

## 关联导航

[[K07-C07-N04-补偿语义失败状态机与人工恢复|上一页：补偿失败]] · [[K07-C07-N06-未知提交多账本对账与恢复决策|下一页：未知提交]] · [[K07-C07-章节导读]] · [[K07-领域地图]] · [[Wiki首页]]
