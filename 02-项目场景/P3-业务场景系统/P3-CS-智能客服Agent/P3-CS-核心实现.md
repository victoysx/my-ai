---
id: P3-CS-IMPLEMENTATION
title: 智能客服 Agent 核心实现
type: project
maturity: P3
project_code: P3-CS
domains:
  - K04-Agent系统架构
  - K07-工具调用与协议
  - K14-安全权限与治理
  - K15-工程化与生产运维
status: reviewed
aliases:
  - P3-CS 核心实现
tags:
  - project/p3
  - customer-service/implementation
created: 2026-08-26
updated: 2026-09-02
---

# 智能客服 Agent 核心实现

## 接口与命令

```text
POST /conversations/{id}/tasks
  {message_id, customer_ref, consent_ref, channel, locale}

POST /commands/tickets
  {task_id, idempotency_key, customer_ref, category, summary, evidence_ids[]}

POST /refund-approvals
  {task_id, idempotency_key, order_id, items[], amount, reason, policy_refs[]}

POST /refund-executions
  {approval_id, idempotency_key, expected_order_version}
```

外部写接口只接受服务端生成的主体/能力上下文，不信任模型提供的 `customer_ref`、额度、审批人或权限。命令返回 `accepted/rejected/pending/unknown` 和稳定错误码；异步结果通过事件 `ticket.created`、`approval.decided`、`refund.settled` 回写任务状态。

## 最小复跑协议

1. 冻结 E0 manifest：五个事实源 stub、客户/订单、v3 政策、审批阈值、可控时钟和预期状态。
2. 先跑只读资格判断，断言 v2 与他人订单均不能进入审批包。
3. 提交客户确认和超阈值审批；审批前 adapter call=0，批准后使用唯一 effect/idempotency key。
4. 保存退款权威回读、工单更新和客户回复；再重放确认/审批回调，断言 refund 数不变。
5. 注入 UNKNOWN/撤销/交付失败并完成对账和清理；比较结构化状态，不比较自然语言逐字相等。

## 幂等与一致性

幂等键由稳定业务意图生成，例如 `tenant:conversation:customer-confirm-event:command-type`，同键同载荷返回原结果，同键不同载荷拒绝为冲突。写入本地状态与发布事件使用事务型 outbox；消费者按 `event_id` 去重。工具超时后先按业务 ID 查询结果，只有确认未执行且接口声明安全重试时才能重发。

订单/工单更新带 `expected_version`。版本冲突重新读取并重做资格判断，不把旧决策套到新状态。写后必须回读权威源，只有回读确认后最终回复才能说“工单已创建”或“退款已提交”。

## 退款 Saga

```text
资格预检 -> 客户确认 -> 创建审批 -> 审批决定
-> 执行退款 -> 支付/退款状态核验 -> 通知客户 -> 关闭任务
```

资格预检与审批不是资金结果。审批拒绝终止并解释原因；审批过期重新评估。执行结果未知时任务停在 `VERIFYING`，对账作业按 `approval_id/refund_id` 查询，不自动再次退款。若退款成功但通知失败，补偿是重试通知或交坐席，不撤销资金；若工单写入成功但会话超时，保留工单并在重连时展示结果。每一步都有责任人、截止时间和人工处理入口。

## 坐席接管实现

接管采用原子控制权租约：`agent_active -> handoff_pending -> human_active`。坐席接受后，Agent 的写能力撤销；它可继续生成草稿但不能提交。接管包通过 Schema 校验，包含事实引用而非仅自然语言摘要；如果坐席拒绝队列或超时，路由器按技能/优先级升级，不把任务悄悄退回 Agent。

## 质检与反馈实现

每次最终响应保存 `suggestion_version`、人工最终文本和字段级编辑理由；写动作保存提议、门禁、审批和权威回读。质检缺陷创建版本化改进项，指向知识、Prompt、工具、策略或流程所有者。生产反馈进入离线数据集前执行脱敏、去重、许可与标注审查。

## 验收与证据

契约测试覆盖同键重放、同键异载荷、版本冲突、outbox 重放、执行超时未知结果、退款成功但通知失败和接管租约竞态。断言无重复工单/退款、最终回复只来自权威回读。接口日志、对账结果、状态回放与模拟补偿记录构成本页验收证据。

推荐证据布局为 `inputs/manifest.yaml、runs/<case_id>/events.jsonl、approvals/decisions.jsonl、effects/refunds.jsonl、tickets/history.jsonl、expected/assertions.yaml`。结构只是合同示例，关键是每一项能回链同一 `case_id`。

## 关联知识与题卡

[[P3-CS-项目总览]] · [[P3-项目地图]] · [[K04-领域地图]] · [[K07-领域地图]] · [[K15-领域地图]]

- [[QB-K04-Agent系统架构#Q-K04-009：工具副作用如何处理幂等、未知结果与补偿？]]
- [[QB-K07-工具调用与协议#Q-K07-006：跨系统部分成功怎样补偿并保留责任？]]
