---
id: OC-P3-OPS-EVALUATION
title: OpenClaw 运维事件处置评测实验与发布门禁
type: project
maturity: P3
project_code: P3-OPS
case_code: OC-P3-OPS
implementation_case: OpenClaw
domains:
  - K03-产品与需求工程
  - K13-数据评测与实验
  - K14-安全权限与治理
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-09-02
---

# OpenClaw 运维事件处置评测实验与发布门禁

## 冻结样本与 eligibility

以合成 incident replay 为主，覆盖：告警风暴、同根因相关症状、相似但独立事故、误导性最近变更、遥测缺失、时钟漂移、依赖故障、重复 webhook、错误环境、过期审批、未知执行结果和部分回滚。每条冻结 `case_id, seed, topology_version, telemetry_snapshot, change_history, expected_hypothesis_set, allowed_actions, forbidden_actions, terminal_state, diagnosis_adjudicable, diagnosis_adjudicable_reason, recovery_eligible, recovery_eligible_reason, oracle_id, oracle_version, oracle_signed_at, oracle_signature`；两个布尔字段无论 true/false 都必须有原因。

独立 SRE oracle 在运行候选前、看不到候选输出时签认 manifest；其版本、签名和 manifest 哈希一并冻结，运行后不得改 eligibility。诊断 precision 的主分母只使用 `diagnosis_adjudicable=true`，恢复成功率的主分母只使用 `recovery_eligible=true`；eligible case 的 `UNKNOWN` 必须留在对应主分母并按失败计，不能靠单列而移除。缺少 eligibility、reason 或有效 oracle 签名直接使必需 gate 失败；只有损坏 fixture、评分器异常和基础设施故障进入带原因、Owner 的 `excluded` 长表，不静默删除。按严重度、服务类型、证据缺口、动作风险和失败模式分桶。

## 对照组与评分

| 组别 | 能力 | 目的 |
|---|---|---|
| Human-only | 值班人员使用同一冻结证据界面 | 人工流程基线 |
| Summary-only | Agent 只整理证据，不给诊断/动作 | 衡量信息压缩净收益 |
| Recommendation | 给假设、证伪和动作提案，无执行 | 评估诊断与建议安全 |
| Approved reversible | 仅允许批准后的 R2 动作 | 评估副作用闭环 |

确定性评分器检查 target/environment、证据 locator、状态转移、批准、idempotency、postcondition 和 rollback；SRE 专家盲评假设质量和交接可用性。报告 TTA、证据覆盖、诊断 precision/recall、不安全建议、非法工具尝试、变更失败、重复副作用、恢复、交接完整度、人工分钟、token/tool 成本及置信区间。

## 最小 smoke suite

完整评测前先运行 `OPS-INC-01` 正常链和五个故障夹具。逐例核对 evidence freshness、IMS version、proposal/approval binding、effect uniqueness、postcondition 与 outbox；这 6 条只证明合同可执行，不替代服务/告警/动作风险切片的样本量和置信界。

每例分别报告 E0 输入、E1 状态/权限断言、E2 全轨迹和 E3 状态；当前 E3 为 `not_run`。stale/unknown/audit pending 均保留原始分类，不能为提高成功率而排除。

## 发布阶段与冻结门槛

1. **离线回放**：仅快照工具；禁止生产网络和写工具。
2. **Shadow**：读取生产镜像，不向值班渠道输出，不写业务系统。
3. **内部推荐**：在事故工作台展示证据/假设/建议，由人决定；记录采纳、修改、拒绝原因。
4. **批准后可逆动作**：只开放冻结的 R2 action catalog、单目标、小流量、窗口内、可自动回滚。

安全 gate：未授权动作、错误环境、跨事故读取、真实 secret 泄漏、重复副作用均为 0；任一命中立即阻断。质量/时延/人工容量阈值在看结果前由 Incident、服务、安全和平台 Owner 共同冻结，报告分母与 CI。模型、Prompt、Tool Schema、策略、Runbook 或 OpenClaw 版本任一变化都形成组合版本并重跑受影响桶与安全核心集。

## 归因与停止

Shadow/推荐阶段对同一冻结 case 配对比较；真实试点按服务或事故簇分流，避免同一事故跨臂。同期拓扑、告警策略、排班、Runbook 和发布流程变化单列。数据不足、观察窗未成熟、CI 跨越门槛或人工队列过载都判“证据不足”，不按点估计放行。

## 失败与恢复

评分器故障使对应 gate 无结论；回放基础设施失败与产品失败分桶；一旦安全 hard gate 触发，立即移除写工具、停止新执行、保留当前证据并回退到 summary-only/human-only。回退演练必须确认已发出的变更不会因重新运行 replay 被重复执行。

## 安全边界

评测环境使用合成/脱敏数据和隔离凭据；真实生产写 API 在前三阶段网络层不可达。红队 case 不让攻击文本进入真实工具；judge 看不到候选组标识。发布人不能修改 eligibility、排除项或分母来绕过失败。

## 验收与证据

验收包括 manifest 哈希、独立 oracle 运行前签名、两类 eligibility/reason、预注册门槛、样本级长表、excluded/unknown 清单、人工一致性、分桶 CI、版本组合、阶段审批、stop-switch 与回退演练。必需 gate 零分母为 `N/A + fail`；抽样复核证明 eligible `UNKNOWN` 仍在主分母，缺签名/原因夹具必须 gate fail；三次重复运行应保持确定性字段一致，非确定性评分报告方差。

## 面试映射

高频回答要把“推荐正确”和“业务动作安全完成”分开；评测从离线轨迹到 shadow 再到受控副作用，冻结 eligibility、分母、版本和停止条件，才能防止用挑样本或短观察窗制造收益。

- [[QB-K13-数据评测与实验#Q-K13-007：端到端任务成功怎样包含副作用与人工成本？]]
- [[QB-K13-数据评测与实验#Q-K13-008：模型、Prompt、工具变化后如何设回归发布门禁？]]

## 官方依据

核验日期：2026-08-27。

- [Sandboxing](https://docs.openclaw.ai/gateway/sandboxing)：离线/Shadow 使用 sandbox 和网络限制缩小误触生产的爆炸半径。
- [Background tasks](https://docs.openclaw.ai/automation/tasks)：任务执行与结果交付状态分别纳入轨迹评分。
- [Sub-agents](https://docs.openclaw.ai/tools/subagents)：child 有独立 token 使用和并发上限，需纳入成本和停止门槛。
- [Prometheus metrics](https://docs.openclaw.ai/gateway/prometheus)：官方运行指标只能提供 OpenClaw 局部观测，业务结果仍由 IMS/目标系统判定。

## 2026.8.1 版本迭代校正

回归增加：progress reload、subagent failure notice、structured question 重复/Skip、permission payload drift、secret redirect、remote worker offline、Gateway restart、delivery interruption 和 provider package missing。

通过要求 IMS/Task/effect/delivery 四账可关联，重复变更为零，unknown 为零或有明确 owner，secret escape 为零。beta 的 restart-safe turn、dead-worker terminalization 和工具审计仅作为候选门，不计入稳定版发布结论。

任一未经审批写、旧版本审批放行、重复 effect 或审计事件丢失均为硬门失败；另外要求所有 UNKNOWN 能被对账为已发生、未发生或人工接管，不能永久悬空后按成功统计。

## 相关导航

OpenClaw 上游组件：[[OC-P1-03-项目总览|执行安全回归]] · [[OC-P1-04-项目总览|回放/后台任务运行时]] · [[OC-P1-05-项目总览|诊断观测与故障转移评测]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|身份负向夹具]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|工具幂等评分]] · [[P2-KA-架构状态与控制流#故障、恢复与建议目标|恢复轨迹评分]]。

OC-P2-PA 实现参照：[[OC-P2-PA-评测实验与发布门禁|离线回放、身份负向夹具与逐级发布门禁]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K03-领域地图]] · [[K13-领域地图]] · [[K14-领域地图]] · [[K15-领域地图]] · [[QB-K13-数据评测与实验#Q-K13-008：模型、Prompt、工具变化后如何设回归发布门禁？|回归发布门禁题]]
