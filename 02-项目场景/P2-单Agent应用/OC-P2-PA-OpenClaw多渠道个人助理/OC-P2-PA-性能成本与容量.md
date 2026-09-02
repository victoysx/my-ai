---
id: OC-P2-PA-CAPACITY
title: OpenClaw 多渠道个人助理性能成本与容量
type: project
maturity: P2
project_code: P2-PA
case_code: OC-P2-PA
implementation_case: OpenClaw
domains:
  - K04-Agent系统架构
  - K01-大模型原理
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-09-02
tags: [project/p2, performance, cost, capacity]
---

# OpenClaw 多渠道个人助理性能成本与容量

> [!note] 边界
> 下文是可填入实测数据的容量模型和建议策略，不包含线上流量、时延、Token 或费用结果。OpenClaw 运行时的真实 retry/fallback cap 必须在目标版本冻结，不从文档示例猜测。

## 负载模型

| 变量 | 定义 | 分组要求 |
|---|---|---|
| `lambda_c,a,p(t)` | channel/account/peer 类型的到达率 | 互动消息与 automation 分开 |
| `C_session` | active + queued session 数 | 首版仅 Telegram/Slack direct；WhatsApp/group/channel 准入数应为 0 |
| `S_model` | 每任务模型服务时间 | input/output tokens、cache 命中分层 |
| `S_tool,j` | adapter j 读/写/回读时间 | provider/status 与 timeout 分层 |
| `A_auto(t)` | 同一时间窗到期 automation 数 | exact/stagger、主/隔离 session 分层 |
| `R_amp` | provider/profile/model/Tool/delivery 重试放大 | 按真实 attempt 记账 |
| `T_in/T_out` | 每 attempt token | memory/retrieval/tool schema 贡献分解 |

平均在系统任务 `L ≈ lambda × W`，但容量不只看平均值：需以 automation 整点峰值、模型/Tool 尾延迟、同 session 串行和 provider 限流建立离散事件压测。

## 端到端时延分解

```text
W_total = W_admission + W_binding + W_queue + W_context
        + Σ(W_model_attempt) + Σ(W_tool_attempt)
        + W_postcondition + W_delivery
```

同时报告：

- `first_useful_response_ms` p50/p95/p99，不把空 typing event 当首响；
- `verified_completion_ms` p50/p95/p99，副作用以权威回读为终点；
- `queue_wait_ms` 按 channel/session priority，区分同 session 阻塞和全局容量不足；
- model/tool/postcondition/delivery 分段时间，`UNKNOWN` 保留原始截止时间；
- automation lateness = `actual_start - scheduled_at`，不与对话首响混合。

### 最小性能基线

先以 `PA-DEMO-01` 单请求记录 admission、context、plan、confirmation wait（单独报告）、effect、readback、delivery 七段时间与调用数；再用同一夹具做 `1 → 5 → 10` 并发阶梯及一次 scheduler 突发。冷/热 session、正常/投递失败分别报告，不把用户确认等待混入系统处理时延。

固定可控时钟、样本数、缓存状态、provider stub 延迟和 retry cap。成本按“成功 task effect”“成功 reminder run”“成功 delivery”分账；delivery 失败但业务已完成时，业务成本与重投成本不能互相覆盖。没有真实价格时保留 token/调用/CPU 时间并标记 `calibration_required`。

## 最坏重试上界

发布 manifest 在运行前冻结：

```text
N_model_max = N_chain_pass_max × N_profiles_per_pass × N_candidates_per_profile × N_sdk_attempts
N_tool_max  = Σ_j (1 initial + retry_j) + postcondition_reads
N_delivery_max = 1 initial + channel_retry_cap
N_total_external_max = N_model_max + N_tool_max + N_delivery_max
```

- 若能在每个真实 attempt 前 hook，每次原子预留预算；若不能，在首次调用前一次预留完整上界。
- 项目 adapter 建议只对确定性可重试的读操作做最多 2 次退避重试；写操作超时先 postcondition read，不盲重试。
- OpenClaw 模型候选/profile/chain 的最大尝试数来自目标版本源码/故障注入证据和 [[OC-P1-05-测试与评测]]，不在本页硬编一个永久常量。

## 成本账本

```ts
type CostEntry = {
  run_id:string; attempt_id:string; component:'model'|'tool'|'delivery';
  price_snapshot_id?:string; conservative_cap_id?:string;
  currency:string; reserved_minor:number; settled_lower_minor:number;
  settled_upper_minor:number; outstanding_minor:number;
}
```

`price_snapshot_id` 与 `conservative_cap_id` 只能二选一；价格/FX 缺失、过期、币种不一致或 cap hash 不匹配时在 provider 调用前 fail closed。每个任务报 `cost_per_verified_task`，分母是后置条件已证明的 task；`UNKNOWN` 成本保留 lower/upper/outstanding，不填单一“平均值”。跨币种不直接相加。

## 容量信号与准入

| 信号 | 警告 | 硬保护 |
|---|---|---|
| queue age/depth | 超过冻结 p95 基线 | 拒绝新非必要 automation，保留交互查询 |
| active/waiting/queued session | 持续增长 | 按 account/provider 限流，不合并身份 |
| model 429/timeout/fallback depth | 达预算 60%/80% | 预留不足则不启新 attempt |
| Tool timeout/unknown | unknown 比例突增 | 禁止该 Tool write，启动对账 |
| automation lateness | 连续超窗 | 延后非紧急 job，不重放已过期副作用 |
| memory/context tokens | 超预注册预算 | 按信任/任务贡献裁剪，不删安全约束 |

## 降级顺序

1. 延后或合并无副作用、非紧急 automation，保留明确 lateness。
2. 减少低信任/低贡献上下文，保留主体、策略、确认和当前任务事实。
3. 切到 suggestion-only，不调写 Tool，不对外发送。
4. 禁用所有外部 write，展示手工操作步骤和恢复状态。
5. 超时、无法证明结果或不可逆动作交人工。

永不静默改变 identity/session scope、auth policy、action level、confirmation 或安全拒绝门槛来换取容量。

## 失败与恢复

容量失控时停止新 write admission，保留运行中 effect reconciliation 和安全/成本账本；provider 恢复后用 canary 验证价格、auth、路由与尾延迟再分阶段恢复。automation backlog 按 deadline/可过期性处理，不一次性追赶制造暴风。成本证据不完整时保留 outstanding，不重算为 0。

## 安全边界

限流键至少含 agent/account/session/provider/tool-risk，不用全局共享队列混淆 owner。成本数据不记录 Prompt/消息正文或凭据。预算不足是调用前 deny，不通过降低 sandbox/approval/业务确认来“降成本”。

## 验收与证据

使用到达率阶梯、automation 峰值、尾延迟、provider 429/超时、Tool unknown、delivery retry 做组合压测。证明每个真实 attempt 在上界内、预留不超账户、账本恒等式成立、降级次序不改安全。保存冻结 manifest、原始时序、分位数、attempt/cost ledger、unknown 和饱和点。

教学基线结束后清空负载覆写、临时 job/task、session cache 和 delivery sink，并用 provider/job 查询证明 effect 数回到预期。任一容量降级绕过身份、确认或去重门，本轮数据全部作废。

## 面试映射

“如何证明模型 fallback 不会把一次任务成本无限放大？”回答要给出候选/profile/SDK/chain pass 的乘法上界、attempt 前预留、价格缺失 fail closed、lower/upper/outstanding 账本。参见 [[QB-K15-工程化与生产运维#Q-K15-006：Token、工具与人工成本怎样归因到成功业务结果？|Q-K15-006]]。

## 官方依据

核验日期：2026-08-27。[Retry policy](https://docs.openclaw.ai/concepts/retry) 核验 Channel 短重试的边界；[Model providers](https://docs.openclaw.ai/concepts/model-providers) 与 [Configuration — agents](https://docs.openclaw.ai/gateway/config-agents) 核验 primary/fallback 配置面；[Health checks](https://docs.openclaw.ai/health) 核验 active/waiting/queued session 和内存/事件循环压力信号。上界公式、成本账本与降级顺序为项目设计。

## 2026.8.1 版本迭代校正

顶层前台并发默认可按 CPU 扩到 8～16，必须重新测 provider 限流、工具并发、Channel delivery、取消传播和单位成功任务成本。Conversation Search、长期 Session、Active Memory、progress 与媒体分别增加索引/上下文 token、状态存储、传输和保留成本。

remote/cloud worker 成本按 placement、预热、workspace transfer 和空闲保留归属；不能只统计模型 token。容量门同时观察 queue age、P95/P99、429/fallback、媒体存储、Session 增长和最终交付，必要时显式降低并发。

## 相关导航

[[OC-P2-PA-项目总览]] · [[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-05-项目总览]] · [[OC-P0-04-项目总览]] · [[K04-C07-N03-限流配额并发与成本预算]] · [[K15-领域地图]] · [[QB-K15-工程化与生产运维#Q-K15-006：Token、工具与人工成本怎样归因到成功业务结果？|Q-K15-006]]
