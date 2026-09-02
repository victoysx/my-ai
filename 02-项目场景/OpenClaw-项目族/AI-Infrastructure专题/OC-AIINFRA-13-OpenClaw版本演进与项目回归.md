---
id: OC-AIINFRA-13
title: OpenClaw 版本演进与项目回归
type: topic
status: reviewed
aliases:
  - OpenClaw 版本迭代与回归
  - OpenClaw 升级影响分析
tags:
  - project/openclaw
  - architecture/ai-infrastructure
  - release/regression
  - sre/reliability
created: 2026-08-31
updated: 2026-08-31
reviewed_at: 2026-08-31
---

# OpenClaw 版本演进与项目回归

## 一句话结论

OpenClaw 升级不是替换一个 npm 包，而是迁移一组相互依赖的运行契约：Gateway、配置 Schema、Agent/Session/Task 状态、模型路由、Tool/Skill/Plugin、Automation、执行位置、凭据策略、客户端和外部副作用必须作为一个版本向量评估；只有影响分析、最小回归、故障注入、业务对账和回滚演练闭环后，版本号变化才能升级为“目标环境可用”的结论。

> [!warning] 当前证据边界
> 2026-08-31 实时核验的 npm 三条线为：稳定版 `2026.8.1`、预览版 `2026.9.1-beta.1`、extended-stable `2026.6.34`；本机 CLI 为 `OpenClaw 2026.7.1-2 (0790d9f)`。本页只解释版本影响和回归设计，没有升级本机、修改配置、重启 Gateway 或验证业务流量。完整来源与变化原文见 [[OC-00-版本来源与事实边界]]。

## 本章解决的问题与职责边界

本章回答四个架构问题：

1. 如何把发行说明转换为可执行的系统影响分析，而不是逐条抄写功能列表？
2. 如何从变化类型定位到 P0～P4 的最小回归，而不是每次重跑全部案例？
3. 如何区分“官方发布”“本机安装”“运行健康”“业务兼容”和“生产可用”？
4. 如何处理状态迁移、在途任务、外部副作用和不可逆数据，使回滚不止是降回旧包？

职责分工如下：

| 页面 | 唯一职责 | 不应承载 |
|---|---|---|
| [[OC-00-版本来源与事实边界]] | 记录稳定、预览、本机三条版本线，保存来源、日期、冲突和事实边界 | 展开通用发布工程原理 |
| 本页 | 把版本变化映射为 AI Infra 影响、项目回归、升级和回滚合同 | 声称本机已升级或生产门槛已通过 |
| P0～P4 项目页 | 在具体案例内运行夹具、故障注入并保存证据 | 用设计文本替代真实运行结果 |
| [[K15-C12-章节导读|灰度、版本和回滚]] | 提供供应商无关的版本向量、灰度和业务回滚原理 | 代替 OpenClaw 特定迁移说明 |

## 三条版本线与五层事实

### 三条版本线

| 版本线 | 当前快照 | 用途 | 禁止推断 |
|---|---|---|---|
| 稳定事实基线 | npm `latest=2026.8.1` | Wiki 正文的默认官方能力与迁移基线 | 不证明本机已安装、Gateway 已健康 |
| 预览观察线 | npm `beta=2026.9.1-beta.1` | 提前设计兼容测试和故障注入 | 不写成稳定能力、默认行为或升级建议 |
| 本机运行线 | CLI `2026.7.1-2 (0790d9f)` | 确定本机与目标稳定版的迁移跨度 | CLI 版本不证明服务、配置、插件和业务兼容 |

### 五层事实不能合并

```text
发布存在
  → 包已安装
    → 配置与状态可读取
      → Gateway/RPC 与依赖健康
        → 固定业务任务端到端通过
```

每一层都需要独立证据。npm dist-tag 只能支持第一层；`openclaw --version` 主要支持第二层；配置解析、Doctor 和 Plugin runtime inspect 支持第三层的一部分；Gateway RPC 与依赖探针支持第四层；隔离 Agent smoke、渠道投递、工具副作用回执和业务后置条件才支持第五层。

## 发布单元：从单版本号升级为版本向量

建议把一次候选发布冻结为：

```text
ReleaseVector = (
  openclaw_core,
  config_schema,
  state_schema,
  gateway_protocol,
  agent_runtime,
  model_provider_and_route,
  tool_skill_plugin_set,
  automation_and_task_contract,
  sandbox_worker_runtime,
  client_channel_version,
  policy_and_credential_contract,
  workspace_and_state_snapshot
)
```

最小 Release Manifest 应保存：

| 字段组 | 必需字段 | 原因 |
|---|---|---|
| 身份 | `release_id/target_version/channel/build_or_integrity/created_at/owner` | 让包、渠道和发布决定可关联 |
| 配置 | `config_hash/schema_version/doctor_findings/expected_diff` | 区分合法迁移、默认值漂移和误改 |
| 状态 | `state_schema/session_task_counts/checkpoint_version/backup_ref` | 保护会话、任务、自动化和恢复点 |
| 能力 | `model_routes/plugin_manifest/tool_policy/skill_hash/sandbox_policy` | 防止升级时能力缺失或权限扩大 |
| 运行 | `gateway_protocol/worker_runtime/client_versions/external_dependencies` | 识别跨进程、跨设备和客户端兼容性 |
| 评测 | `fixture_set/gate_results/fault_injection/evidence_refs` | 让 promote、hold、rollback 有可复核依据 |
| 副作用 | `inflight_policy/idempotency_ledger/unknown_actions/reconciliation_owner` | 避免代码回滚后遗留重复或未知业务动作 |

## 变化分类与影响定位

发行说明中的每一项先归入变化类型，再决定回归范围：

| 变化类型 | 典型信号 | 主要风险 | 首选知识与项目入口 |
|---|---|---|---|
| API/协议契约 | RPC、事件、Tool Schema、SDK import 改变 | 调用失败、错误语义漂移、兼容窗口关闭 | [[K04-C08-章节导读]]；OC-P1-01；OC-P1-03 |
| 状态与生命周期 | Session、Task、Checkpoint、reset、恢复语义改变 | 状态丢失、重复恢复、在途任务悬挂 | [[K04-C05-章节导读]]；[[K04-C09-章节导读]]；OC-P0-03；OC-P1-02；OC-P1-04 |
| 路由与执行位置 | 模型 route、remote/cloud worker、workspace placement 改变 | 请求误路由、状态迁移失败、数据越界 | OC-P0-01；OC-P0-04；OC-P1-02；OC-P4-05 |
| 权限与能力 | allowlist、recurring permission、Plugin/Tool 能力改变 | 静默放权、审批复用错误、供应链扩大 | OC-P0-02；OC-P1-03；OC-P4-05 |
| 默认行为 | 并发、reset、Memory、Heartbeat 目标改变 | 未改配置也发生运行漂移 | OC-P0-03；OC-P1-04；OC-P2-PA；OC-P3-OPS |
| 包与供应链 | bundled 能力变为独立插件、运行时依赖升级 | 包缺失、来源漂移、完整性和平台差异 | OC-P1-03；OC-P1-05；OC-P4-05 |
| 交付与界面 | progress、structured question、widget、媒体改变 | UI 成功掩盖任务失败或未交付 | OC-P1-01；OC-P2-PA；OC-P3-OPS |
| 运维和恢复 | restart、watcher、worker recovery、Doctor 改变 | 假恢复、配置分叉、unknown 未对账 | OC-P1-04；OC-P1-05；OC-P3-OPS |

## 2026.8.1 稳定版：从变化到工程影响

以下内容是对官方稳定发行说明的架构映射，不是本机验证结论。

| 稳定版变化 | AI Infra 影响层 | 工程收益 | 迁移或治理风险 | 最小回归 |
|---|---|---|---|---|
| Conversation Search 与条件式 Active Memory | 状态、上下文、隐私 | 可恢复历史上下文、降低重复询问 | DM 隔离条件、陈旧召回、越权可见、opt-out 失效 | OC-P0-03；OC-P1-02；OC-P2-PA |
| remote/cloud session 与 workspace placement | 控制面、运行时、执行面 | 复用远程算力与已预热环境 | workspace 移交不完整、设备离线、执行位置与数据域不一致 | OC-P0-01；OC-P1-02；OC-P4-05 |
| durable progress 与 subagent 跟踪 | 状态、可观测、交付 | 区分运行、等待、失败和完成 | progress 存在不等于副作用完成；父子任务结算可能断链 | OC-P1-04；OC-P3-OPS；OC-P4-05 |
| structured question、widget 和 dashboard | 接入、交互、授权 | 人机协同更结构化 | Skip/自由文本改变状态机；widget 授权范围与后端动作不一致 | OC-P2-PA；OC-P3-OPS |
| masked credential request 与受控 substitution | 安全、能力执行 | 凭据不进入聊天或模型上下文 | 目标白名单错误、日志泄漏、SecretRef 与明文字节混淆 | OC-P0-02；OC-P1-03；OC-P4-05 |
| exact-operation recurring permission | 治理、自动化 | 可复用精确操作授权并支持撤销 | job 或 payload 改变后仍复用旧批准、撤销未传播 | OC-P0-02；OC-P1-04；OC-P3-OPS |
| OpenAI route 迁移 | 模型网关、状态迁移 | 统一 `openai/*` 路由 | provider、session、automation route 冲突或静默删除选择 | OC-P0-04；OC-P1-05；OC-P4-05 |
| Plugin SDK 迁移与 provider 外部包 | 能力网关、供应链 | focused imports、按需安装 | 旧 import 过期、包缺失、能力审查和重启遗漏 | OC-P1-03；OC-P1-05；OC-P4-05 |
| OpenProse 移除 | Skill/Plugin 生命周期 | 从 bundled plugin 迁到上游 Skill | 配置残留、`.prose` 资产遗漏、命令和 automation 断链 | OC-P1-03；OC-P1-04 |
| reset、并发、Heartbeat、Memory 等默认值变化 | 运行时、调度、容量、隐私 | 更长会话与更高吞吐 | 上下文陈旧、成本/限流上升、投递目标改变、后台行为扩张 | OC-P0-03；OC-P1-04；OC-P2-PA；OC-P3-OPS |

### 稳定版迁移的关键判断

- **功能新增不等于必须启用**：先确认主体、数据、网络和工具权限边界，再决定是否开放。
- **默认值改变等价于代码改变**：即使配置文件未变，也应生成 effective config diff。
- **包外置不等于能力删除**：区分未安装、未启用、被策略拒绝和版本不兼容。
- **Doctor 修复不是自动授权**：先保存 finding、预期 diff、备份和回滚点，再执行精确修复。
- **会话可迁移不等于状态无损迁移**：workspace、Session、Task、credential、cache 和外部副作用逐类确认 owner。

## 2026.9.1-beta.1 预览版：提前设计回归，不提前写结论

> [!warning] 预览线规则
> beta 包内 changelog 可以支持“该预发布包声明了什么”，不能支持“稳定版已经具备什么”或“本机已经修复什么”。预览项只进入候选回归队列；稳定 release 或目标环境实测出现前，不改变生产基线。

| beta 预览变化 | 关注的系统不变量 | 候选故障注入 | 通过证据 |
|---|---|---|---|
| 多次 Gateway 重启后继续 restart-safe turn | 已接纳任务不丢失、不重复副作用、最终结果只交付一次 | checkpoint 前后连续重启 Gateway | checkpoint/attempt/action/delivery 关联完整，无重复 effect |
| 配置写入跨 watcher handoff 收敛 | committed generation 最终被观测，磁盘态与内存态一致 | 并发 `config.patch` 与 reload | 返回状态、generation、磁盘回读、effective config 一致 |
| dead worker 与 admission deadline 恢复 | 失联 worker 的 turn 必须进入明确终态 | deadline 前后终止 worker | terminal reason、重试/取消、debris cleanup 可追踪 |
| bundled Codex runtime `0.150.1` | 协作、状态、活动协议与压缩兼容 | 跨平台恢复旧任务并触发压缩 | 协议事件、状态恢复和 compaction smoke 通过 |
| Linux 安装使用稳定 Node 24 LTS | 安装源可追溯，不误装 prerelease | 配置多个 RPM 源并执行 dry-run | 解析出的 Node 版本、仓库来源、完整性和回滚记录 |
| 工具动作决策审计与模型 scope | 所有执行经过规范策略路径 | 允许、拒绝、审批、跨 Agent/租户模型选择 | principal/object/policy/decision/effect 审计齐全，无 scope 绕过 |

## 影响分析：从版本差异定位最小回归

对每个变化生成一条 `ChangeImpact`：

```yaml
change_id: oc_2026_8_1_route_migration
source_version: 2026.7.1-2
target_version: 2026.8.1
change_type: route_and_state_migration
affected_objects:
  - provider_config
  - stored_session
  - automation_route
invariants:
  - selected_model_intent_preserved
  - missing_plugin_not_silently_deleted
minimum_cases:
  - OC-P0-04
  - OC-P1-05
  - OC-P4-05
rollback_boundary: state_migration_may_require_forward_fix
evidence_status: design_only
```

最小回归不是“选最少测试”，而是覆盖每个受影响不变量的最小测试集合。若一项变化同时影响状态、权限和执行位置，就必须组合对应案例，不能只测最明显的 UI 或 happy path。

## P0～P4 统一回归矩阵

| 层级 | 回归对象 | 最小测试 | 通过证据 | 失败后的动作 |
|---|---|---|---|---|
| P0 | [[OC-P0-01-项目总览|路由与会话隔离]] | Binding 优先级、Session key、placement、离线恢复 | 输入、配置、route decision、session/worker 定位一致 | hold；恢复旧路由与隔离配置 |
| P0 | [[OC-P0-02-项目总览|工具策略与沙箱]] | allow/deny、审批、SecretRef、出站目标、审计 | 拒绝发生在副作用前，批准绑定 payload/policy/version | 撤权、隔离插件、轮换暴露凭据 |
| P0 | [[OC-P0-03-项目总览|记忆与自动化恢复]] | reset、Memory、Heartbeat、checkpoint、重复恢复 | 上下文来源可见、恢复不重复 effect、投递目标正确 | 禁用新默认、恢复旧策略并对账 |
| P0 | [[OC-P0-04-项目总览|模型故障转移与预算]] | route migration、fallback、budget、actual model | 每次 attempt、模型、费用和停止理由可关联 | 恢复旧 provider route 或 fail closed |
| P1 | [[OC-P1-01-项目总览|Gateway 与消息交付]] | RPC、重连、重复通知、客户端兼容 | request/turn/delivery 状态分离且最终可对账 | 回退协议/客户端，冻结写流量 |
| P1 | [[OC-P1-02-项目总览|Runtime 会话上下文与记忆]] | Session/Task/Checkpoint/workspace 迁移 | state schema、owner、版本和恢复轨迹完整 | 恢复快照或 forward repair，不盲降级 |
| P1 | [[OC-P1-03-项目总览|能力扩展与执行安全]] | Plugin SDK、包外置、Tool policy、Sandbox | runtime inspect、capability diff、负例和供应链证据 | 禁用不兼容插件，恢复旧 capability set |
| P1 | [[OC-P1-04-项目总览|自动化与任务运行时]] | job、Task/Flow、权限、inflight、worker recovery | 无 orphan/duplicate effect，所有 run 有 owner/终态 | 暂停触发、对账在途、按批恢复 |
| P1 | [[OC-P1-05-项目总览|诊断观测与故障转移]] | Doctor、日志/Trace、provider/worker failover | 事实门、观测门、恢复门均有独立 verdict | 保留证据并 rollback/repair，不以绿灯代替业务恢复 |
| P2 | [[OC-P2-PA-项目总览|个人助理]] | 历史召回、结构化问答、媒体、owner DM | 用户范围、同意、投递、删除和长期会话行为正确 | 回退交互能力、关闭召回或后台动作 |
| P3 | [[OC-P3-OPS-项目总览|运维事件处置]] | 告警→诊断→审批→执行→恢复→复盘 | Gateway、模型、遥测、工具、业务、交付六状态面闭合 | 写冻结、人工接管、IMS/动作账本对账 |
| P4 | [[OC-P4-05-项目总览|多租户 Agent 平台]] | tenant/cell、scope、插件、worker、发布与 DR | 隔离负例、Release Manifest、租户批准和恢复证据 | 全租户停止候选 release，按 cell 隔离回滚 |

## 安全升级流程

```text
发现版本
  → 固定官方证据与包完整性
  → 生成 ReleaseVector 和 effective config diff
  → 影响分析与最小回归选择
  → state/workspace 分别备份并验证恢复点
  → dry-run 与兼容检查
  → 隔离环境迁移和回滚演练
  → 只读/无副作用 canary
  → 低风险写 canary
  → 分批 promote | hold | rollback
  → 在途任务与外部副作用对账
  → 证据归档和结论升级
```

### 1. 发现与证据冻结

记录核验时间、npm dist-tag 解析值、官方 release、目标包 integrity、当前 CLI、配置位置、Git/包来源。网页索引可能滞后，因此可移动 dist-tag 必须解析为具体版本；稳定正文以官方稳定 release 与实际包为准。

### 2. 变更和兼容分析

逐项判断：是否 breaking、是否改变默认值、是否迁移持久状态、是否扩展权限、是否外置包、是否改变执行位置、是否改变客户端/渠道语义。为每项列 source/target compatibility、read/write compatibility、rollback boundary 和 owner。

### 3. 备份与恢复点

OpenClaw state 与 workspace 分开备份；配置、Agent/Session/Task store、Plugin state、凭据引用、Automation、审计/动作账本分别登记。备份成功不等于可恢复，必须在隔离位置回读并运行关键 schema/probe。

### 4. Dry-run 与隔离迁移

先运行 update dry-run、配置校验、Doctor 只读检查、Plugin runtime inspect 和 capability diff。任何修复命令都要绑定 finding、expected diff、备份、审批和回滚点；禁止用 `--yes` 或广泛接受 capability 来绕过审查。

### 5. Canary 与在途任务

Canary 绑定 tenant、Agent、Session、release 和 capability versions，避免同一运行中途漂移。无副作用 fixture 先于真实写动作；真实写必须有 idempotency key、外部 operation ref、postcondition、unknown 对账与 kill switch。在途任务选择 finish-old、checkpoint-and-resume 或 cancel-and-recreate，不能隐式混版。

### 6. Promote、Hold 与 Rollback

- `promote`：所有硬门通过，unknown 为零或有批准的明确处置，回滚路径仍有效。
- `hold`：证据缺失、兼容性未知、在途状态未清或 beta 变化尚无稳定确认。
- `rollback`：安全不变量、隔离、不可控副作用、状态可读性或关键业务门失败。

## 回滚不是降版本：四类恢复边界

| 边界 | 典型问题 | 正确处理 |
|---|---|---|
| 代码/包 | 新进程无法启动或协议不兼容 | 恢复旧包与兼容客户端，验证实际版本 |
| 配置/Schema | 新配置字段旧版本不可读 | 使用预先验证的旧配置快照或 forward-compatible 修复 |
| 状态/数据 | Session/Task/数据库已迁移 | 依据读写兼容矩阵恢复或 forward fix；避免用旧二进制直接打开新状态 |
| 外部副作用 | 消息、工单、部署、支付已经发生 | 查询权威业务状态，幂等补偿或人工对账；切回路由不会撤销动作 |

> [!danger] 必须阻断的回滚
> 如果旧版本无法读取已经迁移的状态、恢复点未经验证、存在未知外部动作或两个版本可能同时持有写权，应停止自动降级，进入隔离、对账和 forward repair。为了“尽快恢复”而覆盖当前状态，可能把可诊断故障变成不可恢复的数据损坏。

## 三个真实场景推演

### 场景一：模型路由迁移后 Assistant 仍能回复，但选错模型

表面信号是 Chat 成功，真实故障可能是旧 `codex/*` route 冲突后落到默认模型。排查顺序：冻结 session 与 automation route → 对比 Doctor finding 和 expected diff → 查看 actual provider/model 与 selection source → 重放 default、agent primary、strict override、timeout 和 removed model 夹具 → 对成本和质量差异做回归。不能用“有回复”宣布迁移完成。

### 场景二：Gateway 重启后任务继续，但外部动作重复

恢复机制可能正确恢复 turn，却因 checkpoint 位于工具调用与 receipt 之间而再次发送副作用。必须把 checkpoint、tool call ID、idempotency key、operation ref、external postcondition 和 delivery 关联起来；若外部状态未知，先查询 owner 再决定重试。测试重点是 exactly-once effect 的工程近似，而不是进程能否继续生成文本。

### 场景三：Provider 变成独立插件后模型目录消失

先区分包未安装、插件未启用、版本不兼容、凭据解析失败、策略拒绝和 catalog 缓存陈旧。保留原模型选择，不因包缺失静默删除配置；审查包来源和 capability，安装后重启 Gateway，再分别验证 catalog 可见和最小模型调用。目录重新出现仍不能证明实际调用成功。

## 常见失败与诊断方法

| 失败模式 | 错误做法 | 诊断与应对 |
|---|---|---|
| 只看版本号 | `--version` 正确就宣布升级完成 | 分层检查配置、RPC、插件、隔离 Agent 和业务后置条件 |
| 发行说明全量回归 | 所有案例无差别重跑，成本高且缺少重点 | 按变化类型和不变量生成最小覆盖集合，安全/状态跨域变化再扩展 |
| 只测 happy path | 成功请求通过就 promote | 注入重启、超时、断连、并发写、旧状态、权限拒绝和 unknown |
| 默认值静默漂移 | 配置文件未改便认为行为没变 | 比较 source/target effective config 和运行时解析值 |
| Doctor 当万能修复 | 直接 `--fix --yes` | 先保存 finding、预期 diff、备份与审批，修后回读和 smoke |
| 回滚只降包 | 忽略状态 Schema 和外部副作用 | 按代码、配置、状态、副作用四层恢复并逐层对账 |
| beta 混入稳定结论 | 用预发布 changelog 更新稳定正文 | beta 只维护候选回归；稳定 release/实测后再晋级 |
| UI 绿等于业务绿 | progress/widget/health 正常即关闭事故 | 验证任务终态、交付终态、业务后置条件和审计连续性 |

## 验收与证据清单

- [ ] 稳定、预览、本机三条版本线均记录具体版本、时间和来源。
- [ ] ReleaseVector 覆盖 core、配置、状态、协议、模型、能力、执行、客户端和策略。
- [ ] 每项变化有类型、影响对象、不变量、最小案例、owner 和回滚边界。
- [ ] state 与 workspace 备份分离，且恢复点已在隔离环境回读。
- [ ] effective config、Plugin capability 和模型 route 的前后差异可解释。
- [ ] 在途 Session/Task/Automation 有 finish、checkpoint、cancel 或 migrate 的明确策略。
- [ ] 重启、断连、dead worker、并发配置写、权限拒绝和 unknown 副作用已注入。
- [ ] Canary 绑定 tenant/Agent/Session/release，不在同一运行中静默混版。
- [ ] promote、hold、rollback 各有硬门、责任人和证据引用。
- [ ] 回滚覆盖代码、配置、状态和外部副作用，不把路由切回写成完全恢复。
- [ ] 本机结论包含 Gateway RPC 与隔离 Agent smoke；仅进程存在不能通过。
- [ ] 所有未运行门槛保持 `design_only` 或 `blocked_not_ready`，不写虚假百分比。

## 面试高频回答与应对方法

### 高频题一：Agent 平台升级为什么比普通无状态服务复杂？

**高分回答：** 因为它同时持有会话、任务、检查点、模型路由、插件能力、权限和外部工具副作用。升级单元必须是版本向量；先做兼容和影响分析，再按 P0 机制、P1 组件、P2/P3 业务、P4 平台逐层回归。回滚要处理代码、配置、状态和外部副作用，不能只降包。

**应对追问：** 如果面试官问“如何避免测试爆炸”，用“变化类型 → 受影响对象 → 系统不变量 → 最小案例集合”回答，并说明权限、持久状态和执行位置改变时必须跨层扩展测试。

### 高频题二：如何证明 Gateway 重启恢复是可靠的？

**高分回答：** 在 checkpoint 前后连续重启，保存 run/turn/attempt/tool call/idempotency/receipt/delivery 关联；验证状态不丢、同一副作用不重复、未知结果能对账、最终结果只交付一次。进程恢复或继续输出文本只证明局部恢复。

**应对追问：** 主动补充“如果工具调用已发送但 receipt 未落盘，必须先查询外部 owner，不能盲目重试”。

### 高频题三：什么时候不能自动回滚？

**高分回答：** 旧版本不能读取新状态、数据库迁移不可逆、存在 unknown 外部动作、恢复点未验证或双版本可能同时持有写权时不能自动降级。此时先隔离流量、冻结写入、对账并选择 forward repair 或受控数据恢复。

**应对追问：** 区分技术回滚和业务补救，举重复发消息、重复建工单或重复部署的例子。

### 高频题四：如何使用 beta 版本信息？

**高分回答：** beta 用于提前准备兼容矩阵、测试夹具和故障注入，不改变稳定基线；保留完整 prerelease 版本、包来源和核验日期，等稳定 release 或目标环境验证后再把结论晋级。

## 官方依据与资料

核验日期：2026-08-31。

- [OpenClaw v2026.8.1 / OpenClaw 2.0](https://docs.openclaw.ai/releases/2026.8.1)：稳定版功能、默认行为、破坏性变化和修复的主来源。
- [OpenClaw GitHub Releases](https://github.com/openclaw/openclaw/releases)：发布标签、时间和下载入口。
- [openclaw 2026.8.1 npm package](https://www.npmjs.com/package/openclaw/v/2026.8.1)：稳定 core package 证据；dist-tag 仍需实时解析。
- [openclaw 2026.9.1-beta.1 npm package](https://www.npmjs.com/package/openclaw/v/2026.9.1-beta.1)：预发布包证据；包内 changelog 仅支持预览声明。
- [Plugin SDK migration](https://docs.openclaw.ai/plugins/sdk-migration)：focused imports、兼容窗口和宿主版本边界。
- [`openclaw update`](https://docs.openclaw.ai/cli/update)：channel、dry-run、repair、capability 审查和重启语义。
- [Gateway protocol](https://docs.openclaw.ai/gateway/protocol)：控制面 RPC、角色、scope 和协议契约。
- [Session management](https://docs.openclaw.ai/concepts/session)：Session 路由、scope、reset、存储和维护语义。
- [Automation](https://docs.openclaw.ai/automation) 与 [Background tasks](https://docs.openclaw.ai/automation/tasks)：调度、Task 与运行记录；页面冲突按目标版本实测裁决。
- [Google SRE Workbook: Canarying Releases](https://sre.google/workbook/canarying-releases/)：通用金丝雀和发布评估方法，不提供本项目的生产阈值。

## 相关导航

上级与事实：[[OC-00-OpenClaw项目族总览]] · [[OC-00-版本来源与事实边界]]

通用知识：[[K04-C05-章节导读|会话任务和运行实例]] · [[K04-C08-章节导读|服务边界和接口]] · [[K04-C09-章节导读|检查点与恢复]] · [[K04-C10-章节导读|幂等重试和补偿]] · [[K04-C12-N04-双跑迁移回退与退出门禁]] · [[K13-C10-章节导读|离线评测与回归]] · [[K15-C12-章节导读|灰度、版本和回滚]]

面试题：[[QB-K13-数据评测与实验#Q-K13-008：模型、Prompt、工具变化后如何设回归发布门禁？|回归发布门禁]] · [[QB-K15-工程化与生产运维#Q-K15-010：模型、Prompt、知识与工具版本如何灰度并可回滚？|灰度、版本与回滚]]

项目案例：[[OC-P0-01-项目总览]] · [[OC-P0-02-项目总览]] · [[OC-P0-03-项目总览]] · [[OC-P0-04-项目总览]] · [[OC-P1-01-项目总览]] · [[OC-P1-02-项目总览]] · [[OC-P1-03-项目总览]] · [[OC-P1-04-项目总览]] · [[OC-P1-05-项目总览]] · [[OC-P2-PA-项目总览]] · [[OC-P3-OPS-项目总览]] · [[OC-P4-05-项目总览]]
