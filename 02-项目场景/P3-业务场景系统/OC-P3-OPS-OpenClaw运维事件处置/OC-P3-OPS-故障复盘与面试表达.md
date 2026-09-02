---
id: OC-P3-OPS-POSTMORTEM
title: OpenClaw 运维事件处置故障复盘与面试表达
type: project
maturity: P3
project_code: P3-OPS
case_code: OC-P3-OPS
implementation_case: OpenClaw
domains:
  - K04-Agent系统架构
  - K07-工具调用与协议
  - K13-数据评测与实验
  - K14-安全权限与治理
  - K15-工程化与生产运维
  - K17-业务架构与行业应用
status: reviewed
created: 2026-08-27
updated: 2026-09-02
---

# OpenClaw 运维事件处置故障复盘与面试表达

> [!note] 复盘性质
> 以下三例是有界的合成 incident replay，用于验证控制设计；它们不是线上事故记录，也不能支持生产 MTTR 或可靠性结论。

## 复盘一：错环境动作被阻止

**边界**：fixture `IR-ENV-01`，一个 staging 告警正文错误标为 prod，同名资源在两个环境存在；无真实生产调用。

| 时间 | 证据/事件 |
|---|---|
| T+00s | 签名 webhook 进入，`env_hint=prod`、`resource_name=api-7` |
| T+07s | CMDB locator 显示告警 fingerprint 属于 staging service instance |
| T+11s | deployment snapshot 显示 prod 也存在同名 `api-7` |
| T+14s | policy 返回 `TARGET_ENVIRONMENT_AMBIGUOUS`，零 executor call |
| T+40s | 值班人员选择 staging 记录并补齐 canonical resource_ref |

影响限定为提案延迟，没有执行副作用。根因是上游 envelope 使用非 canonical 环境提示且资源名不唯一；防线是 executor 前重新解析 `service_ref + resource_ref + environment + tenant`。处置：隔离提案、转人工。恢复：更新 staging incident 投影。回归：加入同名跨环境负向 case。Owner：告警平台 Owner 修 envelope，平台 Owner 维护 fail-closed 策略。

## 复盘二：重复 webhook 去重

**边界**：fixture `IR-DUP-02`，同一 `source_event_id` 在 30 秒内投递 5 次，第二/三次发生于 Controller child 已运行时。

| 时间 | 证据/事件 |
|---|---|
| T+00s | 首次事件原子 `upsert` 创建 incident-42/run-1 |
| T+02s | 第二次命中 source id，返回当前投影，不 spawn |
| T+05s | 网络重试再次命中，同一 correlation lineage |
| T+16s | 三个只读 child 完成，Controller 合并一次 |
| T+30s | 共 5 条 ingress audit、1 个 incident、1 个 run、0 个 action |

影响限定为额外 admission/IMS 读取。根因是发送方未收到及时 2xx 而重投，属于正常 at-least-once 入口语义。处置不丢原始投递证据但复用业务幂等身份。恢复无需补偿。回归断言 `incident_count=1, controller_run=1, child_set=1`。Owner：Gateway 接入 Owner 维护来源去重键与 TTL，IMS Owner 保证原子唯一约束。

## 复盘三：动作部分成功后回滚

**边界**：fixture `IR-RB-03`，在隔离 canary 环境执行一次“切换 10% 流量”R2 动作；executor accepted 后验证发现错误率恶化；不是生产记录。

| 时间 | 证据/事件 |
|---|---|
| T+00s | 双人批准绑定 target/canary/window/payload hash |
| T+04s | executor 回执 `change-77=completed`，10% 流量切换 |
| T+35s | postcondition 窗口显示错误率超过冻结上界 |
| T+38s | IMS 进入 `ROLLBACK_PROPOSED`，复用已批准 rollback contract 的独立 key |
| T+52s | `change-78=completed`，权威路由回读恢复 0% |
| T+120s | 稳定窗通过，进入 `VERIFIED`，由 Commander 关闭 |

影响限定为 canary 10% 测试流量和 52 秒窗口。根因是 Runbook 前置检查未覆盖新版本特定依赖错误；不是“模型执行失败”。处置：停止扩量、执行确定性回滚。恢复：路由和指标双回读。回归：新增依赖健康 precondition、postcondition 失败与 rollback unknown 两条测试。Owner：服务 Owner 修 Runbook，平台 Owner 保证回滚幂等/对账。

## 五故障一条追问主线

用同一 `OPS-INC-01` 回答：“late child 为什么不能改 proposal？批准为何绑定 state_version？change timeout 如何确认是否已发生？audit sink 挂了为何不能丢事件？remote worker 重启为何不会双执行？”答案分别落到版本守卫、批准 claims、权威回读、outbox 和 change reservation。

推荐表达：“OpenClaw 负责并行取证与协作投影，IMS/目标系统拥有事故和变更事实；Controller 合并但不拥有写权限。我用固定事故夹具和五个单变量故障验证迟到、陈旧、未知、审计和重启路径。目前证据为设计/合成 E0–E2，不宣称 MTTR 已改善。”

## 失败与恢复

统一复盘模板记录证据时间线、影响边界、直接原因/系统性原因、发现、遏制、恢复、未知项、回归、Owner 和到期日。执行结果未知时不得把“未看到成功”写成“失败”；先按 idempotency/change 查询，再决定补偿。复盘结论进入 Runbook/测试前需经 Owner 审核，不能由 memory 自动学习后直接改变生产策略。

## 安全边界

复盘附件去敏，审批 token、凭据和客户负载不进入 Wiki；跨事故证据只用 locator。事故责任落到控制和合同，不把模型或个人当单一根因。生产权限、审计和停止开关的修复必须经过独立验证，不能以文档更新代替。

## 验收与证据

三个 fixture 均保存输入 manifest、时间线、工具/策略原因码、IMS 状态、幂等/变更回读和断言；每个复盘都有明确影响上界、Owner、回归项和关闭证据。只有未来在真实环境记录 `实测环境` 与 `运行记录` 后，才能提出相应环境的运行结论。

## 面试映射

- **架构**：OpenClaw 做入口、会话和受控工具运行，IMS 做权威事故状态；Controller 合并，specialist 只读并行。
- **权限**：Binding 不是授权；Sandbox/Tool/Elevated/Exec approval 之外还有企业身份、环境、JIT 与精确业务审批。
- **恢复**：按 IMS → Task/child → Change → Evidence → Chat 投影对账，unknown 先回读，副作用不盲重试。
- **评测**：冻结 eligibility、分母、对照和阶段，unsafe action 为硬 gate，从 summary/recommendation 逐级放权。
- **价值**：目标是缩短证据收集与交接，同时把误操作风险显式化；没有对照和成熟观察窗时不宣称 MTTR/成本改善。

- [[QB-K15-工程化与生产运维#Q-K15-012：生产事故复盘如何从模型错误落到系统改进？]]
- [[QB-K17-业务架构与行业应用#Q-K17-008：Coding/IT 运维 Agent 如何从建议逐级放权到执行？]]

## 官方依据

核验日期：2026-08-27。

- [Agent bindings](https://docs.openclaw.ai/concepts/agent-bindings)：路由事实选择 Agent，不支持把 Binding 当业务授权。
- [Background tasks](https://docs.openclaw.ai/automation/tasks)：Task 状态和交付状态分离，恢复时需显式对账。
- [Exec approvals](https://docs.openclaw.ai/tools/exec-approvals)：批准可绑定执行上下文，漂移后应 fail closed；业务动作仍需外部审批合同。
- [Restart recovery](https://docs.openclaw.ai/gateway/restart-recovery)：Gateway 重启恢复是运行事实的一部分，不能从聊天推断完成状态。

复盘附“主张—证据 ref—事实 owner—证据等级—未知项”表；若只展示聊天记录、Task complete 或 Tool success 而没有 IMS/target/outbox 对账，面试证据不合格。

## 相关导航

OpenClaw 上游组件：[[OC-P1-01-项目总览|入口/交付复盘]] · [[OC-P1-03-项目总览|执行安全复盘]] · [[OC-P1-04-项目总览|Task 恢复复盘]] · [[OC-P1-05-项目总览|诊断观测与故障转移复盘]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|身份/授权取证]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|幂等和未知结果复盘]] · [[P2-KA-架构状态与控制流#故障、恢复与建议目标|权威状态恢复复盘]]。

OC-P2-PA 实现参照：[[OC-P2-PA-故障复盘与面试表达|渠道重复、授权漂移、未知结果与恢复对账复盘]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K04-领域地图]] · [[K07-领域地图]] · [[K13-领域地图]] · [[K14-领域地图]] · [[K15-领域地图]] · [[K17-领域地图]] · [[QB-K15-工程化与生产运维#Q-K15-012：生产事故复盘如何从模型错误落到系统改进？|生产复盘题]]
