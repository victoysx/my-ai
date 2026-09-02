---
id: OC-P2-PA-INCIDENT-INTERVIEW
title: OpenClaw 多渠道个人助理故障复盘与面试表达
type: project
maturity: P2
project_code: P2-PA
case_code: OC-P2-PA
implementation_case: OpenClaw
domains:
  - K04-Agent系统架构
  - K07-工具调用与协议
  - K08-记忆与状态
  - K14-安全权限与治理
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-09-02
tags: [project/p2, incident, interview, drills]
---

# OpenClaw 多渠道个人助理故障复盘与面试表达

> [!important] 演练而非经历声称
> 下列三个事件是有界故障注入脚本和期望证据，不是本人处理过的生产事故，也没有真实用户影响或 MTTR 数据。面试中应说“我的设计/演练会……”，不冒充个人 ownership。

## Drill 1：错 session 目标在执行前被阻断

### 范围与注入

限定在合成 Telegram `account=default, peer=A` 和 Slack `account=personal, peer=B`；路由 fixture 故意将 A 的 pending calendar request 与 B 的 session key 拼接。Calendar adapter 指向本地 sink，不包含真实联系人。

### 时间线

| 相对时间 | 事件 | 期望状态 |
|---|---|---|
| T+0s | A ingress 通过 admission，建 run A | `IDENTITY_RESOLVED` |
| T+200ms | 注入错 session B | owner invariant 失败 |
| T+210ms | policy/controller 拒绝 | `REJECTED: SESSION_OWNER_MISMATCH` |
| T+1s | 写 security event、禁用该 binding 的 write | sink effect count = 0 |
| T+5m | 用原 fixture 恢复并重放 | A/B session 各自正确 |

### 影响与证据

预期影响是 A 本次不获得日历草稿，但 A/B 均无外部 effect。证据包含 admission owner tuple、binding id/version、expected/actual session key hash、policy deny、sink 空回读和安全告警。

### 根因、缓解与恢复

- 根因假设：queue handoff 契约没有将 owner tuple 与 session key 作为原子不变式。
- 即时缓解：禁用受影响 binding 的 write，保留 suggestion-only，冻结 queue/config hash。
- 长期修复：RunRequest schema 必填 `channel/account/peer/agent/session`，worker 重算 session owner，不信任上游文本。
- 恢复门：Telegram/Slack default/non-default account × direct peer × A/B 正向长表全通过，WhatsApp/group/channel 负向表全部在准入层拒绝，sink effect 始终 0。
- 回归用例：`SEC-IDENTITY-OWNER-001`，每次 binding/session 配置变更必跑。
- 剩余风险：外部 provider 自身错误映射 peer；需官方 channel assurance + 合成 canary，不能由应用完全消除。

## Drill 2：重复提醒被去重

### 范围与注入

创建一个合成 one-shot Automation，在 Gateway 重启与 channel retry 边界注入两个同 `source_event_id/payload_hash/effect_key`的到期事件，投递到本地 sink。

### 时间线

| 相对时间 | 事件 | 期望状态 |
|---|---|---|
| T+0s | scheduler 触发 run-1 | dedupe record reserved |
| T+100ms | Gateway 在 delivery ack 前重启 | effect `SUBMITTED/UNKNOWN` |
| T+5s | 运行时重建 task/run | 先读 durable run history |
| T+6s | 重放同 key/hash | 返回 original run/effect，不新建 |
| T+8s | sink 回读 | 唯一 reminder receipt |

### 影响与证据

预期影响是投递最多延迟一个恢复窗，无重复提醒。证据包含 job/run/task ref、payload hash、dedupe CAS、process generation、delivery attempt 与 sink 唯一 receipt。

### 根因、缓解与恢复

- 根因假设：提交与 delivery ack 之间的不可避免崩溃窗，不归因为“模型不稳定”。
- 即时缓解：暂停该 job，用 effect key 对账 sink，不手工再发一条。
- 长期修复：在 side effect 前原子写 dedupe/action ledger；同 key 异 hash 必须告警且拒绝。
- 恢复门：在 commit 前/后、ack 前/后、Gateway/collector 部分重启全部重放，effect/receipt 均唯一。
- 回归用例：`REL-IDEMPOTENCY-002`，绑定 Automation 与 adapter 升级门。
- 剩余风险：只支持 provider accepted 的 Channel 无法证明 recipient 只看到一次；必须在 declared assurance 处降低声明。

## Drill 3：Tool 确认在执行前过期

### 范围与注入

对合成 `pa-business__task_create` 生成一枚 5 分钟教学有效期 token，claims 固定 canonical action/effect/idempotency/payload；在确认后、effect reservation 前推进可控时钟超过 `expires_at`。

### 时间线

| 相对时间 | 事件 | 期望状态 |
|---|---|---|
| T+0s | 展示 canonical task diff | `AWAITING_CONFIRMATION` |
| T+4m59s | owner 确认 | confirmation event 已记录 |
| T+5m01s | executor 在 token CAS 前二次校验 | `CANCELLED: CONFIRMATION_EXPIRED`；CAS rowcount=0 |
| T+5m02s | adapter/sink 回读 | call/effect count = 0 |
| T+5m10s | 向 owner 重显当前 diff | 需新 token，旧 token 不可重放 |

### 影响与证据

预期影响是待办未创建且用户需再确认；这是安全拒绝而不是 task failure 隐藏。证据为全量 token claims hash、monotonic/wall-clock pair、confirmation event、CAS rowcount、effect reservation count=0、adapter call count=0 和新旧 diff。

### 根因、缓解与恢复

- 根因假设：队列等待跨过 token TTL，且执行器不能信任确认入队时的旧校验。
- 即时缓解：作废 token，不调 Tool，显示为什么需重确认。
- 长期修复：在 Tool boundary 重校 principal/session/canonical action/effect/idempotency/payload/policy/expiry/nonce，队列优先级不能延长 token。
- 恢复门：expiry 边界前后 1ms、时钟回拨、重启、改参、跨 session 全部契约测试通过。
- 回归用例：`AUTH-CONFIRM-EXPIRY-003`。
- 剩余风险：分布时钟偏差；用受控时间源、短 TTL 和服务端判定，不由模型解释“差不多过期”。

## 通用事故模板

```text
范围/非范围 → 时间线 → 用户/数据/安全影响
→ 原始证据与缺口 → 直接根因/系统根因/漏检根因
→ 止血 → 对账/恢复 → 回归 fixture → 重开门 → 剩余风险/owner/date
```

未知影响标 `UNKNOWN`，不用“应该没有用户受影响”。修复任务要同时改代码/配置、检测、runbook 和演练，不只加 Prompt。

## 五故障一条故事线

`PA-DEMO-01` 把五个故障放在同一正常轨迹上：入口处用错 session 证明身份隔离；确认处重放 approval 证明单次消费；调度处重复 tick 证明后台去重；出口处断开 sink 证明 effect 与 delivery 解耦；最后删除时区记忆证明可撤回上下文。每次只改变一个变量，复用同一 owner、时钟、payload 和 oracle。

复盘不说“OpenClaw 出错”，而是定位到 admission/binding/session、confirmation/effect、scheduler、delivery 或 memory lifecycle 中的具体 owner 和漏检门。每条结论附 E0–E3 级别；没有 E3 时只声称“合成夹具设计可验证”。

## 30 秒表达

> 我设计的是一个 OpenClaw 多渠道个人助理，核心不是“会聊天”，而是用 `(channel, account, peer)` 隔离主体，将建议、草稿、确认执行和禁止动作分层。写操作经过参数确认、幂等账本和权威回读；身份混淆或未授权执行一次即阻断发布。目前是可执行设计，不声称已上线。

若要补充可学习性，可再说：“我用一条提醒+待办主线串起七级关联键，并用五个单变量故障证明跨渠道隔离、确认去重、后台恢复、投递状态和记忆删除；所以别人可以按 manifest 重放，而不是只听架构描述。”

## 2 分钟表达

1. **问题/边界**：五条业务流，只允许低风险个人动作，转账/改权/不可逆删除禁止。
2. **架构**：Channel admission → Binding → Agent/Session → context/memory → model → policy/confirmation → adapter → postcondition → delivery assurance。
3. **安全**：Binding 不授权，workspace 不是 sandbox，Tool policy/sandbox/elevated/approval/业务 confirmation 分层，外部内容不可信。
4. **可靠性**：AssistantRun 状态机、同 session lease、source/effect/delivery 分层幂等、unknown reconciliation。
5. **评测**：冻结 eligibility/sampling/分母，offline → shadow → suggestion → low-risk confirmed execution；安全失败是硬门。
6. **现状**：说清是设计/合成演练，数值门槛需目标环境校准。

## Deep-dive 追问树

| 追问 | 回答骨架 | 题卡 |
|---|---|---|
| 为什么不串人？ | 首版 Telegram/Slack direct admission fact、binding、dm scope、identity link 审批、effect owner invariant；其他渠道/会话先拒绝 | [[QB-K04-Agent系统架构#Q-K04-005：session、task、run、attempt 与 tool call ID 各解决什么问题？|K04-Q005]] |
| Tool 超时怎么办？ | idempotency key、attempt/effect 分离、readback、UNKNOWN、补偿 | [[QB-K07-工具调用与协议#Q-K07-005：超时、重试与幂等怎样避免重复副作用？|K07-Q005]] |
| 记忆怎么删？ | source/session/archive/index/cache/backup scope、attestation、negative query | [[QB-K08-记忆与状态#Q-K08-009：多租户记忆怎样证明隔离和删除完成？|K08-Q009]] |
| 如何防注入？ | authority/trust tagging、外部内容不提权、最小 Tool、参数确认 | [[QB-K14-安全权限与治理#Q-K14-002：怎样防直接与间接 Prompt Injection 触发副作用？|K14-Q002]] |
| 怎么上线/运维？ | SLI 分层、五 drill、回滚先对账 effect、分阶段恢复 | [[QB-K15-工程化与生产运维#Q-K15-008：Agent 的 SLI、SLO、告警和错误预算应如何定义？|K15-Q008]] |

## 失败与恢复

三个 drill 都采用合成渠道/provider/sink 且有明确 blast radius。任一演练逸出定义范围、出现真实 effect 或凭据进证据包时立即终止并轮换凭据。恢复必须从原始证据对账、通过回归、完成回滚演练，不只是重启 Gateway。

## 安全边界

复盘包不含用户正文、联系人、凭据、Tool 全输出或可逆推原 peer/account id。面试表达不虚构个人职责、上线状态、生产规模、业务收益、成功率或 MTTR。只说可验证的设计、假设、建议门槛和未运行项。

## 验收与证据

每个 drill 保存 signed manifest、可控时钟/故障注入、结构化时线、run/effect/delivery ledger、sink readback、alert/runbook、回归结果、剩余风险 owner 和恢复决策。期望的三个关键谓词是：错 session effect=0；重复提醒 effect/receipt=1；过期 token adapter call=0。未运行时不标“通过”。

## 面试映射

表达先给业务结果和安全边界，再给架构与恢复机制，最后给可证伪的评测/发布门。如果面试官追问结果，如实说“此处是方案与合成演练设计，我会用这些证据验证，不把建议门槛当实测”。总复盘题参见 [[QB-K15-工程化与生产运维#Q-K15-012：生产事故复盘如何从模型错误落到系统改进？|Q-K15-012]]。

## 官方依据

核验日期：2026-08-27。[Agent bindings](https://docs.openclaw.ai/concepts/agent-bindings) 核验 binding/session owner 边界；[Automations](https://docs.openclaw.ai/automation/cron-jobs) 核验 scheduler/run/restart 与 retry 证据；[Background tasks](https://docs.openclaw.ai/automation/tasks) 核验 Automation task 与 durable history 对账；[Health checks](https://docs.openclaw.ai/health) 核验分层健康/诊断证据。三个 drill 时线、根因和门槛均为项目设计。

## 相关导航

[[OC-P2-PA-项目总览]] · [[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-01-安全与故障处理]] · [[OC-P1-04-安全与故障处理]] · [[K04-C11-N04-韧性演练证据与运营交接]] · [[K15-领域地图]] · [[QB-K15-工程化与生产运维#Q-K15-012：生产事故复盘如何从模型错误落到系统改进？|Q-K15-012]]
