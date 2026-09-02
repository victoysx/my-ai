---
id: P3-CS-ARCHITECTURE
title: 智能客服 Agent 架构状态与控制流
type: project
maturity: P3
project_code: P3-CS
domains:
  - K04-Agent系统架构
  - K07-工具调用与协议
  - K08-记忆与状态
  - K15-工程化与生产运维
status: reviewed
aliases:
  - P3-CS 架构状态与控制流
tags:
  - project/p3
  - customer-service/architecture
created: 2026-08-26
updated: 2026-09-02
---

# 智能客服 Agent 架构状态与控制流

## 服务边界

渠道网关负责消息接入与流式呈现；会话服务拥有对话/同意状态；身份服务签发核验上下文；编排器拥有单次任务状态但不拥有订单或退款事实；知识服务提供版本化证据；工具网关执行 Schema、语义、授权和幂等门禁；审批服务拥有 L3 审批；工单/OMS/退款系统仍是各自业务状态的权威源；接管路由器与坐席工作台拥有人工作队列；Trace/审计服务关联全过程。知识检索与证据候选以上游 [[P1-04-项目总览]] 为组件依赖，工具执行、超时与幂等语义以上游 [[P1-05-项目总览]] 为组件依赖；本页只定义客服场景如何组合它们。

## 关键标识与状态

```text
conversation_id -> task_id -> run_id -> attempt_id -> call_id
business refs: customer_ref, order_id, ticket_id, approval_id, refund_id
```

模型不得生成这些 ID 作为事实；它只能引用上游提供或工具返回的标识。每个写动作使用独立 `idempotency_key`，审计把请求、授权、工具结果、人工决定和业务回读绑定到同一 `task_id`。

会话任务状态机：

```text
RECEIVED -> RISK_CHECK -> IDENTITY_CHECK -> UNDERSTANDING
UNDERSTANDING -> GATHERING_EVIDENCE -> DRAFTING
DRAFTING -> RESPONDED                       (L0)
DRAFTING -> EXECUTING_READ -> RESPONDED     (L1)
DRAFTING -> CUSTOMER_CONFIRM -> EXECUTING_WRITE -> VERIFYING -> RESPONDED (L2)
DRAFTING -> AWAITING_APPROVAL                                      (L3)
AWAITING_APPROVAL -> EXECUTING_APPROVED -> VERIFYING -> RESPONDED  (批准且回读成功)
AWAITING_APPROVAL -> APPROVAL_REJECTED -> RESPONDED                (拒绝且未执行)
AWAITING_APPROVAL -> APPROVAL_EXPIRED -> RESPONDED                 (过期且未执行)
AWAITING_APPROVAL -> CUSTOMER_WITHDRAWN -> RESPONDED               (客户撤销且未执行)
EXECUTING_APPROVED -> VERIFYING -> HANDOFF_PENDING -> HUMAN_ACTIVE -> RESOLVED
any nonterminal -> HANDOFF_PENDING -> HUMAN_ACTIVE -> RESOLVED
any nonterminal -> FAILED_SAFE
```

`RESPONDED` 表示系统已向客户明确告知“完成、拒绝、过期或已撤销”之一，`RESOLVED` 表示坐席接管后的人工终态；二者都必须保存终态原因。`AWAITING_APPROVAL` 不占用模型循环；审批回调携带 `approval_id`、决策版本、有效期和签名后创建新 attempt。拒绝、过期、客户撤销三条分支都不得进入执行器；相应的迟到批准回调以当前审批版本不匹配拒绝。客户取消时，只取消未提交动作；如果已经提交或工具结果未知，进入 `VERIFYING` 查询权威源，不能重试或宣称已取消。`VERIFYING` 在截止时间内确认业务结果后进入 `RESPONDED`，超过截止时间则携带未知结果与对账责任转人工直至 `RESOLVED`，从而使 L3 不悬空。

## 一条退款 Saga 的控制流

`CS-REFUND-01` 使用 `conversation_id → case_id → approval_id → effect_key/idempotency_key → refund_id → ticket_id → response_id` 关联。正常轨迹为 `ELIGIBLE → CUSTOMER_CONFIRMED → APPROVAL_PENDING → APPROVED → EXECUTING → VERIFIED → RESPONDED → RESOLVED`；`CANCELLED/REJECTED/HANDOFF/UNKNOWN_RECONCILING` 都是显式分支。

审批回调必须携 `approval_id、decision、state_version、decided_by、decided_at`；迟到或重复事件通过 CAS/版本守卫拒绝。退款执行超时后只读取同一 effect，不能重新创建申请；客户回复失败只重投递 response，不回滚已验证 refund。

## 控制流与事实流分离

编排器决定“下一步允许做什么”，政策/身份引擎决定“是否允许”，业务系统返回“实际发生了什么”。模型输出的 `proposed_action` 永远不是已执行事实。最终回复仅能从 `verified_tool_result`、政策引用或人工决定生成；流式文本在写动作完成前必须标为“正在处理/等待审批”，不能提前说退款成功。

## 接管包

交接对象包含已核验身份等级、客户目标、会话摘要、情绪/风险标签及依据、已查订单/政策引用、尝试过的动作、未完成事项、工具错误、建议下一步和禁止重复动作。坐席接管后获得控制权，Agent 只可按坐席请求辅助；客户消息与后台审批仍可追加为事件。

## 验收与证据

用状态模型测试覆盖 L0–L4、审批批准/拒绝/过期、客户撤销、迟到回调、工具未知结果和人工接管，断言不存在越过身份/授权/验证的路径，且每条 L3 轨迹最终落到 `RESPONDED` 或人工 `RESOLVED`；对一条退款与一条工单轨迹核对所有关联 ID。状态转移覆盖报告、不可达/无终态检测、Trace、业务回读和接管包完整性检查是本页验收证据。

每条 L3 轨迹最终必须落到 `RESPONDED` 或 `RESOLVED`；若退款已知而回复未送达，保留 `VERIFIED + DELIVERY_FAILED_RETRYABLE` 组合并进入坐席队列。回放器重算决策但不重做退款副作用。

## 关联知识与题卡

[[P3-CS-项目总览]] · [[P3-项目地图]] · [[K04-领域地图]] · [[K07-领域地图]] · [[K08-领域地图]] · [[K15-领域地图]]

- [[QB-K04-Agent系统架构#Q-K04-002：为什么控制流、数据流和权威状态必须分离？]]
- [[QB-K04-Agent系统架构#Q-K04-005：session、task、run、attempt 与 tool call ID 各解决什么问题？]]
