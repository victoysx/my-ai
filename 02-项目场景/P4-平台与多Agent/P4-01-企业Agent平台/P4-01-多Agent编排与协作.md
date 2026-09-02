---
id: P4-01-ORCHESTRATION
title: 企业 Agent 平台多 Agent 编排与协作
type: project
maturity: P4
project_code: P4-01
domains: [K11-多Agent系统, K04-Agent系统架构, K13-数据评测与实验]
status: reviewed
aliases:
  - 多 Agent 编排协议
tags:
  - project/p4
  - platform/multi-agent
date: 2026-08-26
created: 2026-08-26
updated: 2026-09-02
---

# 企业 Agent 平台多 Agent 编排与协作

## 采用门槛与角色边界

多 Agent 只用于可独立并行、需要不同权限/工具/上下文或可由独立验证者降低风险的任务。进入编排前必须与单 Agent/工作流基线比较净收益；若协调、重复 Token、等待和错误相关性超过质量/时效收益，应降为单 Agent 或确定性流程。

角色用能力与责任定义，不用拟人化名称：Planner 产出任务图但无业务写权限；Worker 只执行受限节点；Verifier 读取证据并不能修改被评对象；Supervisor 管理路由、预算和终止但不能自行豁免安全门禁。最终业务责任仍由指定 owner/人工节点承担。

## 任务与消息契约

```json
{
  "task_id": "task_01J...",
  "plan_version": 3,
  "node_id": "verify-policy",
  "from_agent": "planner@2",
  "to_capability": "policy-verifier@1",
  "objective": "核验结论是否由现行制度支持",
  "input_refs": ["artifact://evidence-set/sha256:..."],
  "constraints": {"tenant_id": "t-a", "deadline_ms": 20000, "max_cost": 0.2},
  "expected_output_schema": "schema://verification/1",
  "idempotency_key": "task_01J:verify-policy:v3",
  "traceparent": "00-..."
}
```

消息只传不可变 artifact 引用和最小上下文，携带租户、任务、计划、Schema、截止时间与预算。共享黑板按版本/CAS 写入，事实、假设、建议和决策分类型并保留来源；Agent 不能覆盖权威业务状态。

## 双消费者复跑轨迹

两条 run 固定传播 `tenant_id/application_id/environment/subject/task/run/attempt/policy_version/capability_version`。tenant-a 的检索 child 与 tenant-b 的退款/审批 child 永不共享上下文、artifact、队列 lease 或 effect reservation；聚合器只能合并同一 tenant/application/run 的结果。

注入 late child、重复消息、租户配额耗尽和取消：迟到结果只归档，噪声租户只背压自身，已提交副作用继续权威对账。编排器不因“共享平台”获得任何业务写权限。

## 状态、并发与终止

任务状态 `CREATED -> PLANNED -> RUNNING -> VERIFYING -> SUCCEEDED/FAILED/REVIEW_REQUIRED/CANCELLED`；节点状态独立，并通过 attempt 记录重试谱系。并行分支固定输入快照，汇合器声明 `all/quorum/first-valid` 语义和冲突策略。取消传播到未提交节点，已产生副作用的节点进入确认/补偿流程。

终止同时受最大轮次、时间、Token、工具次数、费用、重复状态哈希和“无新证据”约束。Supervisor 超时不能无限重启子 Agent；路由综合能力、租户许可、健康、负载、风险和成本，并记录选择理由。消息至少一次投递，节点以幂等键去重。

## 冲突与评测

多角色意见不因投票自动成为事实。确定性检查优先；有证据冲突时保留双方来源、时效和适用范围，由裁决规则或人工决定。评测同时比较任务成功、证据质量、错误相关性、等待、Token/成本、人工负担和安全事件，并做“移除某角色”的消融归因。

## 验收与证据

构造并行研究、写动作审批和证据冲突三条任务，注入慢 Worker、重复消息、Supervisor 故障、黑板并发覆盖、循环和部分副作用。保存任务图版本、消息摘要、CAS 冲突、路由理由、预算消耗、终止原因和单 Agent 对照。只有协作净收益可量化且故障安全收束，才能开放多 Agent 模式。

复跑比较任务图、租户键、child 输入/输出 ref、join 决策和终态，不比较自然语言逐字一致。任何跨租户 join 或 effect 即一票否决。

## 关联页面

[[P4-01-项目总览]] · [[P4-项目地图]] · [[K04-C03-N03-并行分支汇合取消与竞态]] · [[K04-C03-N02-循环终止预算与静默判定]] · [[K03-C04-N03-依赖并行状态与交接契约]] · [[A-K11-001-多Agent相对单Agent的净收益|深度答案]] · [[QB-K11-多Agent系统#Q-K11-001：什么时候多 Agent 的净收益高于单 Agent？|题卡 Q-K11-001]]
