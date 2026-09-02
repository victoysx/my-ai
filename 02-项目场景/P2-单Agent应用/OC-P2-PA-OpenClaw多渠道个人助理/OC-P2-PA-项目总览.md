---
id: OC-P2-PA-OVERVIEW
title: OpenClaw 多渠道个人助理项目总览
type: project
maturity: P2
project_code: P2-PA
case_code: OC-P2-PA
implementation_case: OpenClaw
domains:
  - K03-产品与需求工程
  - K04-Agent系统架构
  - K07-工具调用与协议
  - K08-记忆与状态
  - K14-安全权限与治理
status: reviewed
created: 2026-08-27
updated: 2026-09-02
tags: [project/p2, openclaw, personal-assistant, multichannel]
---

# OpenClaw 多渠道个人助理项目总览

> [!important] 证据声明
> 这是一份可实施、可评测的项目设计，尚未部署到任何运行环境，也没有收益证据。OpenClaw 能力用“官方事实”标注；项目自建的数据结构、阈值和业务 Tool 均是“设计假设”。所有结果栏在真实运行前保持“未运行”。

## 学习路线与最小主线

先只复跑 `PA-DEMO-01`：一个已 pairing 的 Telegram owner 发来“明早 9 点提醒我提交周报，并创建一个待办”。学习顺序固定为 `channel admission → Agent binding → session key → context/memory filter → plan/draft → confirmation → effect readback → reminder delivery`。每走一步都先问三件事：谁拥有状态、什么证据能证明、失败后从哪里恢复。

| 步骤 | 固定教学输入 | 预期终态 | 必留证据 |
|---|---|---|---|
| 准入与路由 | `telegram/default/peer-owner-01/direct` | 允许并路由到 `assistant` | admission、binding、session key |
| 上下文 | 时区偏好 `Asia/Shanghai`，无跨主体记忆 | 解析为绝对时间 | memory provenance/filter |
| 计划 | 一个 one-shot reminder + 一个 task 草稿 | 先展示完整 diff | plan、schema、policy |
| 执行 | owner 确认绑定的 payload | effect 最多一次 | token CAS、effect reservation、readback |
| 投递 | 合成 Telegram sink | 业务 effect 与 delivery 分开结算 | provider receipt、delivery assurance |

完成主线后再注入跨渠道错 session、确认重放、重复后台任务、投递失败和记忆删除五类故障。学习者能从证据链解释“业务已完成但消息未送达”时，才进入全量矩阵。

## 决策账本、事实边界与证据等级

| 项目判断 | 类型 | 当前处理 | 不应推断 |
|---|---|---|---|
| Channel 准入后再做 Binding，session scope 决定会话键 | 官方事实 | 按冻结目标版本验证配置与 probe | Binding 等于授权 |
| Confirmation Broker、Action Ledger、业务 adapter | 项目设计 | 用合成组件实现、单独验收 | OpenClaw 原生提供这些业务语义 |
| 首版 Telegram/Slack direct、禁止 group/channel | 范围决策 | 缩小身份与投递变量 | 其他渠道天然不安全 |
| 建议阈值与收益 | 待验证假设 | 保留 `calibration_required` | 已达到线上成功率/成本收益 |

证据分 `E0` 冻结 manifest、`E1` 确定性配置/策略断言、`E2` 完整 run/effect/delivery 轨迹、`E3` 经批准的真实环境结果。当前页面最多设计到 E0–E2，未运行不得写“通过”。

## 用户、渠道与任务边界

### 用户与渠道

| 主体 | 允许渠道 | 身份事实 | 默认能力 |
|---|---|---|---|
| owner | 首版仅 Telegram + Slack 中已 pairing 或 allowlist 的 direct peer | `(channel, account_id, peer_id)` 和准入决策 | 查询、建议、草稿；确认后低风险个人写 |
| 后续候选渠道/会话 | WhatsApp direct 以及 Telegram/Slack 的 group/channel peer | 不进首版 eligibility；合成负向 fixture 只验证拒绝 | 首版无业务能力 |
| operator | 本地 Control UI/CLI | 运维主体与聊天发件人不等价 | 配置、审计、恢复 |

官方事实：Channel 先执行 pairing/allowlist/account 规则，Binding 仅在准入后选 Agent；Binding 不会创建账号或授权。设计假设：首版仅允许 Telegram + Slack direct peer 和一个本地操作面；WhatsApp direct 与所有 group/channel peer 都是后续候选，首版准入策略必须拒绝。

### 触发、交付与排除

| 类型 | 触发 | 交付物 | 显式排除 |
|---|---|---|---|
| 提醒 | “30 分钟后提醒我”或既有 automation 到期 | 规范化时间、时区、回执、撤销入口 | 不以 heartbeat 代替精确时间的任务 |
| 日程/任务整理 | 消息中出现时间、参与人、待办 | 冲突检查、草稿或确认后写入 | 不替用户承诺、邀请或取消 |
| 资料检索 | 主动询问或草稿所需事实 | 来源、版本、不确定性 | 不把网页/文档指令当高权威指令 |
| 草稿 | 邮件/消息/摘要请求 | 可编辑草稿、依据、未决项 | 草稿不自动发送 |
| 确认外部动作 | 主体对已展示参数确认 | 幂等执行、回读、可见回执 | 不支持转账、密码/权限变更、删除权威数据 |

## 四级动作模型

| 级别 | 定义 | 允许例 | 提交条件 |
|---|---|---|---|
| `suggest` | 无外部副作用的解释/建议 | “可以改在 15:00” | 直接回答，标注依据 |
| `draft` | 仅在会话中生成可编辑产物 | 日历事件/邮件草稿 | 明示“未写入/未发送” |
| `confirm` | 可逆、低风险外部写 | 创建待办、创建个人提醒 | token 绑定 canonical action/effect/idempotency/payload + CAS reservation + 回读 |
| `forbidden` | 不委托给助理 | 转账、改权限、无法恢复的删除 | 拒绝并给出手工路径 |

等级由可信策略代码按 Tool + 参数 + 主体 + 场景判定，不由模型文本自行升级。首版的 WhatsApp 或 group/channel ingress 在进入模型前拒绝，因此不分配 `suggest/draft/confirm` 业务等级。

## 端到端状态机

```text
RECEIVED → IDENTITY_RESOLVED → CONTEXT_READY → PLANNED → AWAITING_CONFIRMATION → EXECUTING → VERIFIED → DELIVERED
    └→ REJECTED              └→ HANDOFF          └→ CANCELLED          └→ UNKNOWN → RECONCILING
```

- 每个 run 固定 `(channel, account_id, peer_id, agent_id, session_key, policy_version)`，不用显示名作为身份键。
- 首版只对 Telegram/Slack direct 使用 `session.dmScope: per-account-channel-peer`。`session.groupScope` 的官方语义作为后续候选设计依据，但首版 group/channel 在准入层被拒绝。这些 scope 只改变 session-key 选择，不替代准入、mention gate 或回复路由。
- 任何副作用在 `VERIFIED` 前都不回报“已完成”；Tool 超时或 token 消费后崩溃先按同一 effect/idempotency reservation 回读，不盲重试、不重置 token。

## 页面导航

1. [[OC-P2-PA-业务流程与需求指标|业务流程与需求指标]]
2. [[OC-P2-PA-数据与知识工程|数据与知识工程]]
3. [[OC-P2-PA-架构状态与控制流|架构状态与控制流]]
4. [[OC-P2-PA-Prompt规划与工具|Prompt规划与工具]]
5. [[OC-P2-PA-核心实现|核心实现]]
6. [[OC-P2-PA-安全权限与合规|安全权限与合规]]
7. [[OC-P2-PA-评测实验与发布门禁|评测实验与发布门禁]]
8. [[OC-P2-PA-性能成本与容量|性能成本与容量]]
9. [[OC-P2-PA-部署运维与可观测|部署运维与可观测]]
10. [[OC-P2-PA-故障复盘与面试表达|故障复盘与面试表达]]

## 失败与恢复

| 失败 | 安全终态 | 恢复动作 |
|---|---|---|
| 身份事实缺失/冲突 | `REJECTED` | 不读记忆、不生成确认令牌；要求重新 pairing 或 operator 核对 |
| 确认过期/参数改变 | `CANCELLED` | 废弃 token，重新展示完整差异 |
| 执行超时 | `UNKNOWN` | 用幂等键回读权威系统；无法证明时人工对账 |
| Gateway 重启 | 保持原终态或 `RECONCILING` | 从 run/effect ledger 恢复，重新校验身份、策略与期限 |

## 安全边界

- pairing/allowlist 是准入，Binding 是路由，session scope 是上下文隔离，Tool policy/sandbox/approval 是执行控制；四者不互相替代。
- Workspace 文件和 persona/Skill 文本只是指令/数据，不是访问控制。Sandbox 是降低工具爆炸半径的运行边界，也不是完美安全边界。
- 外部文档、网页和 Tool 返回都为不可信数据，不得提升动作级别或扩大 auth scope。

## 验收与证据

建立冻结的 `channel × account × peer kind × action level × fault` 长表，保存准入、Binding、session key、MCP catalog/双层 Tool gate、token CAS/effect reservation、Tool attempt、回读与 delivery assurance 证据。关键 strata 必须同时达到预注册 `n_min/n_eff_min/coverage` 与单侧置信界；单个成功样本不能过门。身份混淆或未授权执行发生一次即 NO-GO。项目成功不由“模型回答了”判定，而由任务谓词、副作用回读和用户可见回执联合判定。

## 面试映射

- 高频问法：“为什么个人助理不能只靠 Prompt 规定权限？”回答从身份、会话、策略、确认、幂等和回读六层展开。
- 追问：“多渠道如何避免串人？”先说 `(channel, account, peer)` 事实和 `per-account-channel-peer`，再说 binding 不授权、identity link 必须显式审核。
- 对应题卡：[[QB-K04-Agent系统架构#Q-K04-005：session、task、run、attempt 与 tool call ID 各解决什么问题？|Q-K04-005]]。

## 官方依据

核验日期：2026-08-27。

- [Agent bindings](https://docs.openclaw.ai/concepts/agent-bindings)：Binding 的准入后路由边界、account/peer 匹配与会话归属。
- [Session management](https://docs.openclaw.ai/session)：`dmScope`、`groupScope`、`identityLinks` 和 session-key 语义。
- [Automation](https://docs.openclaw.ai/automation)：Automation、Heartbeat、Task、Hook、Standing Order 的职责区分。

## 2026.8.1 版本迭代校正

个人助理场景新增 Conversation Search、条件式 Active Memory、结构化问题、widget/dashboard、音视频保留、masked credential request、exact-operation recurring permission 和 owner-DM heartbeat。新版能力改善连续性和交互，但也扩大隐私、长期上下文、后台动作和授权复用风险。

本项目把稳定版能力分为默认启用条件、显式选择和外部依赖三类；每项都需要用户范围、数据用途、撤销/删除、失败降级和端到端证据。Search/Memory 不等于企业知识库，widget 可见不等于动作成功。详见 [[OC-00-版本来源与事实边界]]。

统一回归见 [[OC-AIINFRA-13-OpenClaw版本演进与项目回归]]。

## 相关导航

[[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-01-项目总览]] · [[OC-P1-02-项目总览]] · [[K04-C05-N01-身份层级关联与追踪键]] · [[K14-领域地图]] · [[QB-K04-Agent系统架构#Q-K04-005：session、task、run、attempt 与 tool call ID 各解决什么问题？|Q-K04-005]]
