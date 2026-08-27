---
id: OC-P2-PA-IMPLEMENTATION
title: OpenClaw 多渠道个人助理核心实现
type: project
maturity: P2
project_code: P2-PA
case_code: OC-P2-PA
implementation_case: OpenClaw
domains:
  - K04-Agent系统架构
  - K07-工具调用与协议
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-08-27
tags: [project/p2, implementation, openclaw-config, side-effects]
---

# OpenClaw 多渠道个人助理核心实现

> [!warning] 教学配置
> 以下为脱敏 JSON5 骨架，`<...>` 均是运行时值，不能直接部署。`agents.entries`、`workspace`、`agentDir`、`bindings`、`channels.*.accounts`、`session.dmScope`、`sandbox`、`tools`、`memory.search`、`diagnostics` 是官方配置概念；`businessAdapters`、`confirmationBroker`、`actionLedger` 是本项目的外置服务，不冒充 OpenClaw 原生字段。

## 实现顺序

1. 创建专用 Agent workspace 和 agentDir，用不同 OS 主体/目录权限限制凭据与状态。
2. 创建两个测试 Channel account，用 pairing/allowlist 做准入，凭据只在 secret store/受限配置中。
3. 创建 account/peer binding，用 `openclaw agents list --bindings` 与 `openclaw channels status --probe` 核验；不把 Binding 当授权。
4. 将 Telegram/Slack 直聊 session 固定为 `per-account-channel-peer`，两渠道的 group/channel 准入在首版关闭；冻结 identity-link 审核流。
5. 先收紧 Tool catalog/policy，再解析 effective sandbox，再考虑 sandbox-only policy/elevated/host approvals。首版禁用 host exec 和通用 browser/computer-use 写操作。
6. 配置 Markdown memory 和每 Agent 索引，将日历/待办/联系人保持在外部权威 adapter。
7. 用 one-shot Automation 实现精确提醒；Heartbeat 只做环境监控，Background Task 只作脱离活动账本。
8. 接入结构化 run/action/audit ledger、health/log/trace 和发布 gate。

## 脱敏配置骨架

```json5
{
  agents: {
    entries: {
      assistant: {
        workspace: "<restricted-workspace-path>",
        agentDir: "<restricted-agent-state-path>",
        model: { primary: "<provider/model>", fallbacks: ["<approved-fallback>"] },
        sandbox: { mode: "all", scope: "agent", workspaceAccess: "ro" },
        tools: {
          profile: "minimal",
          allow: ["<calendar-adapter>", "<task-adapter>", "<document-search>"],
          deny: ["exec", "write", "edit", "apply_patch", "browser"],
          elevated: { enabled: false }
        }
      }
    }
  },
  channels: {
    telegram: {
      dmPolicy: "pairing",
      groupPolicy: "disabled",
      accounts: { default: { botToken: "<secret-reference>" } }
    },
    slack: {
      mode: "socket",
      dmPolicy: "allowlist",
      groupPolicy: "disabled",
      accounts: {
        personal: {
          botToken: "<secret-reference>",
          appToken: "<secret-reference>"
        }
      }
    }
  },
  bindings: [
    { agentId: "assistant", match: { channel: "telegram", accountId: "default" } },
    { agentId: "assistant", match: { channel: "slack", accountId: "personal" } }
  ],
  session: { dmScope: "per-account-channel-peer" },
  memory: { search: { provider: "<approved-embedding-provider>" } },
  diagnostics: { enabled: true }
}
```

`agents.entries` 是以稳定 agent id 为 key 的对象。当前官方字段 `default` 已退役；本项目只配置 `assistant` 一个 Agent，因此由单 Agent 规则解析，不造 `default`、`ownership` 或 `systemAgent` 字段。如未来扩为多 Agent fleet，再显式配置 `agents.ownership: "explicit"`、逐渠道 Binding 与需要的 surface `agentId`；只有环境级工作需要固定 owner 时，才使用官方 `agents.defaults.systemAgent.agentId`。

`tools.profile: "minimal"` 在此只表示教学目标，实际 profile 名称与 adapter Tool 名必须由目标版本 `openclaw config validate`/capability snapshot 确认；未确认字段不准直接落生产。Workspace 是 Agent 的上下文目录，不是 sandbox 或 ACL。

## 副作用六段链

```pseudo
handle_write(req):
  preflight = resolve_identity_scopes_policy(req)
  dry_run = adapter.validate_and_diff(req.args)
  token = confirmationBroker.mint(preflight, hash(dry_run.canonical_args))
  wait for exact principal confirmation
  effect = actionLedger.begin(idempotency_key, args_hash, budget_reservation)
  result = adapter.execute(effect)
  observed = adapter.read_postcondition(effect)
  receipt = commit_or_unknown(result, observed)
  deliver(redact(receipt), declared_channel_assurance)
```

### Preflight

核对 admission fact、Agent/Session owner、完整 auth scopes、Tool availability/policy、effective sandbox、业务前置、deadline 和最坏预算。任一未知都 fail closed。

### Dry-run

业务 adapter 只读解析联系人、检查冲突/重复，返回 canonical before/after。Dry-run 不调不可逆 API，不预留可见资源。

### Confirmation

显示主体、目标容器、recipient ids、时间/时区、关键正文摘要和可撤销性。token 绑定参数哈希与 policy version。

### Execution and postcondition

执行前原子写 action ledger；超时后回读而不盲重试。只有权威 readback 与预期谓词一致才是 `VERIFIED`；否则 `UNKNOWN/HANDOFF`。

### User-visible receipt

回执包含执行了什么、没执行什么、effect reference、当前 assurance、撤销/调整入口。不把 provider accepted 写成“对方已看到”。

## 自动化实现

一次提醒用 `openclaw automations create <ISO-instant> --name <redacted> --session main --system-event <minimal-payload> --delete-after-run`的目标语义，但真实 CLI 必须以目标版本 `--help` 固定。Automation 变更是 operator/admin 面，不因 agent Tool 可见就自动授予。Job 中不保存邮件正文、凭据或任意 session key。

## 失败与恢复

配置验证失败则不启 Gateway；channel probe 失败时关闭该渠道写能力；memory index stale 时停止用记忆驱动 write；Automation 丢失/隔离时从 job/run 历史对账，不从对话猜测；Tool 结果 `UNKNOWN` 进 reconciliation。恢复前重新校验 principal、policy、deadline 和 budget。

## 安全边界

- effective sandbox 要先解析，再应用 sandbox-only Tool policy；不把 workspace 读写设置当 sandbox 本身。
- elevated 需 global enablement + sender allowlist；只有配置了 per-agent restriction 时才额外检查该 gate。`on/ask/full` 与 requested exec policy 及 host-local approval 叠加，`full` 不能放宽更严格 host policy。
- 首版精确业务 adapter 不使用 elevated；通用 host exec/browser 不应作为日历/待办 API 的捷径。

## 验收与证据

保存 redacted config hash、`config validate`、agent/binding/channel probe、`sandbox explain`、Tool catalog/policy snapshot、memory status、automation list/run、health/log/trace、action ledger 与 postcondition。逐步演练 preflight/dry-run/confirmation/execute/readback/receipt，每步可独立失败且不重复 effect。本页没有实测环境和运行记录，因此不声称链路已跑通。

## 面试映射

“你会怎么把 Agent 的日程写做到可靠？”回答用六段链，强调 dry-run 不是完成、confirmation 绑参、effect 幂等、unknown 回读、receipt assurance。参见 [[QB-K07-工具调用与协议#Q-K07-005：超时、重试与幂等怎样避免重复副作用？|Q-K07-005]]。

## 官方依据

核验日期：2026-08-27。[Configuration — agents](https://docs.openclaw.ai/gateway/config-agents) 核验 `agents.entries`/workspace/agentDir/sandbox/tools/binding；[Configuration — channels](https://docs.openclaw.ai/gateway/config-channels) 核验 channel account 与 pairing/allowlist；[Session management](https://docs.openclaw.ai/session) 核验 scope；[Automations](https://docs.openclaw.ai/automation/cron-jobs) 核验 Gateway scheduler/job 持久化。

## 相关导航

[[OC-P2-PA-项目总览]] · [[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-03-核心实现路径]] · [[OC-P1-04-核心实现路径]] · [[K04-C10-N02-幂等键去重窗口与并发]] · [[K07-领域地图]] · [[QB-K07-工具调用与协议#Q-K07-005：超时、重试与幂等怎样避免重复副作用？|Q-K07-005]]
