---
id: P2-KA-ARCHITECTURE
title: 企业知识助手架构状态与控制流
type: project
maturity: P2
project_code: P2-KA
domains: [K04-Agent系统架构, K06-知识与RAG工程, K08-记忆与状态]
status: reviewed
aliases: [知识助手架构, P2-KA 控制流]
tags: [project/p2, architecture, state-machine]
created: 2026-08-26
updated: 2026-09-02
---

# 企业知识助手架构状态与控制流

## 角色、触发与交付物

API 接收用户与身份令牌；控制器编排澄清、检索、验证和回答；策略引擎独立作授权；检索器返回证据；引用验证器决定提交。交付物是终态答案/拒答和一条版本齐全的运行轨迹。

## 架构状态与数据所有权

应用控制器拥有 `run_state`，身份服务拥有主体与组，知识目录拥有文档/ACL 版本，模型无任何权威状态。状态机为 `INIT → POLICY_OK → QUERY_READY → RETRIEVED → GROUNDED → CITED → COMMITTED`；`POLICY_DENY、NO_EVIDENCE、CONFLICT、TIMEOUT、CANCELLED` 为显式终态，恢复只能从最近无副作用检查点继续。

```ts
interface RunState {
  runId:string; revision:number; state:string; deadlineAt:string;
  subjectClaimsHash:string; knowledgeSnapshot:string;
  attempts:{step:string; idempotencyKey:string; resultRef?:string}[];
  stop:{reason:string; actor:"policy"|"verifier"|"user"|"budget"};
}
```

```pseudo
advance(run, expected_revision, event):
  verify_transition(run.state, event)
  compare_and_swap(run.revision, expected_revision)
  append_event_before_external_side_effect()
```

## 一次可回放的控制流

`KA-DEMO-01` 使用同一 `run_id=ka_demo_01` 串起三个分支：问答分支到 `COMMITTED`；建议分支到 `COMMITTED` 且带 `INFERENCE_NOT_POLICY` 警告；写入分支先停在 `AWAITING_CONFIRMATION`，收到确认事件后才调用反馈工具并进入 `ACTION_RECORDED`。确认事件必须绑定 `run_id、draft_hash、subject_id、expires_at`。

每次转移记录 `event_id、from、to、actor、input_ref、output_ref、version_set`。回放器只重算纯计算步骤；外部写入读取既有 receipt，不再次执行。这样学习者可以区分“重放决策”与“重做副作用”。

## 故障、恢复与建议目标

检索超时只重试一次并使用抖动；模型超时可切换兼容模型，但必须记录实际版本；并发取消通过租约避免迟到结果覆盖终态；状态存储不可用时停止生成，不在内存中“成功”。建议目标：非法状态转移 0、重复提交 0、取消响应 P95 ≤2 秒、恢复后知识/策略版本一致率 100%、单步骤重试上限 1；均为发布候选目标。

## 安全与成本权衡

事件溯源增加存储费，却提供审计和精确恢复；可对正文脱敏后保存结构化事件。同步链路简单但长尾延迟高，复杂查询可异步；不可为降低延迟跳过 ACL 或引用验证。跨租户状态与缓存必须物理或逻辑强隔离。

## 验收与证据

对状态图做转移表测试，并注入并发取消、迟到结果、状态库中断、模型切换和检查点恢复；验证未知状态不能提交、恢复不改变知识/策略版本、幂等键不产生双提交。保留事件序列、CAS 冲突、恢复前后快照与终态断言。

最小轨迹断言：未确认时不存在 `tool.execute`；同一确认事件重放两次只对应一个 receipt；状态未知时查询权威工具结果后进入 `ACTION_RECORDED` 或 `FAILED_RETRYABLE`，不得猜测成功。轨迹缺失任一版本字段则不具备 E2 证据资格。

## 关联

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C03-N01-节点边守卫与终态语义]] · [[K04-C05-N02-生命周期状态与版本绑定]] · [[K04-C09-N03-恢复重放迁移与兼容]] · [[P0-01-项目总览]] · [[P1-项目地图]] · [[QB-K15-工程化与生产运维#Q-K15-002：长任务队列如何处理优先级、重试、取消和毒消息？|Q-K15-002]]
