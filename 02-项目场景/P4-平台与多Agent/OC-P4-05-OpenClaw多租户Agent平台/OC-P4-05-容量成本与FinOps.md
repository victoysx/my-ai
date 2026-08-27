---
id: OC-P4-05-CAPACITY-FINOPS
title: OpenClaw 多租户平台容量成本与 FinOps
type: project
maturity: P4
project_code: P4-05
implementation_case: OpenClaw
case_code: OC-P4-05
domains:
  - K04-Agent系统架构
  - K11-多Agent系统
  - K13-数据评测与实验
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-08-27
---

# OpenClaw 多租户平台容量成本与 FinOps

> [!note] 证据状态
> OpenClaw 可报告部分模型 usage/估算成本，并为 Sub-agent、Task、Sandbox 和 Fleet cell 暴露运行对象；统一容量模型、预算预留、成本分摊与不可绕过配额是平台补充控制。所有数值需压测与账单对账后才能成为事实。

## 容量模型

```text
offered_work = channel_arrivals + webhook_arrivals + automation_peaks
effective_attempts = offered_work × retry_amplification × delegation_fanout
model_load = Σ attempts × context_tokens × completion_tokens
tool_load = Σ tool_calls × service_time
human_load = approvals + UNKNOWN reconciliation + exception review
storage_growth = session + memory + plugin + artifact + telemetry + backup
```

| 资源轴 | 主要变量 | 饱和信号 | 先行控制 |
|---|---|---|---|
| Channel/Gateway cell | arrival、active sessions、connection/account | queue age、event gap、delivery lag | tenant cell 准入、per-channel rate |
| Model provider | requests/tokens、fallback、retry | 429、deadline burn、fallback rate | reservation、tenant concurrency、retry budget |
| Tool/provider | calls、side effect、timeout | UNKNOWN、queue、downstream quota | idempotency、bulkhead、circuit breaker |
| Multi-agent | fan-out、depth、merge wait | active child、duplicate work、orphan task | depth/fan-out/tool/token hard cap |
| Sandbox/cell host | CPU、memory、PID、disk、network | OOM、throttle、disk pressure | cell limits、tenant node pool、admission |
| Human review | approval rate、service time | review queue age、expiry | risk tier、batch 禁止高风险、handoff |
| Storage | sessions/memory/plugin/log/backup | write latency、retention backlog | quota、compaction、retention、archive |

`OpenClaw 原生能力` 的 Fleet cell 可设置 PID、memory、CPU 和可选 writable-layer disk limits；`平台补充控制` 把 cell host、provider、Tool、人工和存储统一纳入 tenant/app/task 预算。

## 分层预算与递归不可绕过

```text
org_budget
  └─ tenant_budget
      └─ application_budget
          └─ task_reservation
              └─ attempt / child_reservation
```

所有 child、A2A、retry、fallback、Automation 与 compensation 都引用同一个 `tenant_budget_account_id`。创建 child 时数据库事务执行：验证 depth/fan-out → 从父 outstanding 上界划拨 child reservation → 记录 parent/child → 才允许 dispatch。child 不能 top-up、换 tenant、创建新 root account 或把费用记到 system/default。

```text
root_limit >= settled + outstanding + available
parent_reservation >= Σ(child settled + child outstanding) + parent local spend
```

重复 idempotency key 同 payload 返回原 reservation；同 key 不同金额/关联键拒绝并开事故。Model/Tool 回执未知时保持 outstanding，不用 timeout 假定免费。

## 成本账本与归属

| 成本类 | 归属键 | 计量 | 证据 |
|---|---|---|---|
| Model | tenant/app/task/run/attempt/model | tokens、price snapshot/cap、FX | provider usage + ActualModel |
| Tool/API | tenant/app/task/tool_call | invocation、data/compute、side-effect review | tool receipt/bill |
| Compute/Sandbox/Cell | tenant/cell/time window | CPU/memory/PID/disk/network seconds | runtime meter |
| Storage/Backup | tenant/store/class/region | byte-days、requests、restore | object/db manifest |
| Telemetry | tenant/signal/retention | events/spans/GB-days/query | collector/backend bill |
| Human review | tenant/task/risk | minutes、queue wait | approval/reconcile workflow |
| Shared control plane | shared cost pool | measured allocation driver | explicit `UNALLOCATED_SHARED` until rule approved |

共享成本不能强塞给大租户或平均分后冒充精确。每个分摊规则版本化，记录 numerator/denominator、适用时间和 unallocated remainder；FinOps 报表同时给成本下界/上界、已知/部分/未知 usage 和对账差异。

## 降级与 Noisy Neighbor 防护

顺序按租户风险固定：暂停低优先 Automation → 减少可选 Sub-agent/fan-out → 缩短非关键 shared reference → 延迟低风险任务 → PA 进入 suggestion-only → OPS 冻结写、只产 evidence packet → 人工接管。不能静默改变身份、权限、region、模型最低能力或把高风险 tenant 的 quota 借给大流量 tenant。

公平调度至少按 tenant tier + risk + queue age 做 weighted fair queue；provider quota 预留给关键业务，shared host 使用 cell CPU/memory/PID/disk limit 和 tenant bulkhead。`待实测假设`：这组控制能在 OPS burst 时保持 PA 基础提醒且不让 PA 挤压 OPS incident；必须用双向 noisy-neighbor 压测证明。

## 失败与恢复

Cost ledger 不可写时不发起新计费调用；meter 缺失时用预批准 conservative cap 并保持区间，非批准场景 fail closed；quota service 故障只允许未过期 reservation；orphan child 由 task ledger 回收并对账；账单晚到只追加 RECONCILE，不覆写历史。恢复后验证预算恒等式、无负余额、无 system/default 泄漏。

## 安全边界

配额既是成本控制也是隔离控制；不能只在 Agent prompt 提醒。Cost label 中的 tenant/task 是授权上下文生成，不能由模型自由写；usage、价格、FX、cap 和人工工时各有 owner；FinOps 查询按 tenant 分权，防止通过用量推断他租户业务活动。

## 验收与证据

生成 PA 平峰、提醒峰和 OPS incident burst，组合 provider 429、Tool 慢、递归 depth、A2A 循环、Automation 同时触发、Sandbox memory pressure、storage retention backlog。验证 child 无法绕过 root budget、高风险 tenant 有保留容量、降级顺序固定、账本恒等式成立；输出 arrival/fan-out/attempt tree、quota verdict、cost interval、shared allocation 与 bill reconciliation。

## 面试映射

回答按“offered work → retry/fan-out 放大 → 资源瓶颈 → 分层 reservation → 全成本归属 → 降级/公平”展开。高频追问是递归为什么不能按 child 单独限额、成本为什么要绑定成功业务结果而不是 token 总数。

- [[QB-K15-工程化与生产运维#Q-K15-003：限流、并发和背压如何贯穿模型、工具与人工队列？]]
- [[QB-K15-工程化与生产运维#Q-K15-006：Token、工具与人工成本怎样归因到成功业务结果？]]

## 官方依据

核验日期：2026-08-27。

- [Token use and costs（OpenClaw 官方文档）](https://docs.openclaw.ai/reference/token-use)：核验 usage/active model/成本估算的条件与边界。
- [Sub-agents（OpenClaw 官方文档）](https://docs.openclaw.ai/tools/subagents)：核验 child 独立上下文、token 成本和嵌套工作。
- [Background tasks（OpenClaw 官方文档）](https://docs.openclaw.ai/automation/tasks)：核验后台 Task 生命周期与资源消耗入口。
- [Multi-tenant hosting（OpenClaw 官方文档）](https://docs.openclaw.ai/gateway/multi-tenant-hosting)：核验 Fleet cell 资源限制、独立 state/network 与实验状态。

易变性说明：价格、usage 字段、Fleet resource flags 和 Task 行为均可能变化；预算账本以冻结的 release、price snapshot/cap 和实测 meter 为准。

## 相关导航

[[OC-P4-05-项目总览]] · [[P4-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K04-C07-N03-限流配额并发与成本预算]] · [[K04-C10-N03-退避抖动重试预算与风暴]] · [[K04-C12-N01-容量模型扩展轴与准入控制]] · [[QB-K15-工程化与生产运维#Q-K15-006：Token、工具与人工成本怎样归因到成功业务结果？|成本归因题]]
