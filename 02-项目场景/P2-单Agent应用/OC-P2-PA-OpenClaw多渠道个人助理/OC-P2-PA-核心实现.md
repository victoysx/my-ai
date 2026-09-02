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
updated: 2026-09-02
tags: [project/p2, implementation, openclaw-config, side-effects]
---

# OpenClaw 多渠道个人助理核心实现

> [!warning] 教学配置
> 以下为脱敏 JSON5 骨架，`<...>` 均是运行时值，不能直接部署。`agents.entries`、`bindings`、`channels.*.accounts`、`mcp.servers`、`tools.sandbox.tools.alsoAllow`、`session.dmScope`、`sandbox`、`memory.search`、`diagnostics` 是官方配置概念；MCP 服务内部的 adapter、Confirmation Broker 和 Action Ledger 是本项目组件，不冒充 OpenClaw 原生字段。

## 实现顺序

1. 创建专用 Agent workspace 和 agentDir，用不同 OS 主体/目录权限限制凭据与状态。
2. 创建两个测试 Channel account，用 pairing/allowlist 做准入，凭据只在 secret store/受限配置中。
3. 创建 account/peer binding，用 `openclaw agents list --bindings` 与 `openclaw channels status --probe` 核验；不把 Binding 当授权。
4. 将 Telegram/Slack 直聊 session 固定为 `per-account-channel-peer`，两渠道的 group/channel 准入在首版关闭；冻结 identity-link 审核流。
5. 注册唯一的 OpenClaw-managed `pa-business` MCP 服务，冻结它生成的五个精确 Tool 名；先验证 catalog 可见性，再将同一精确清单同时加入 Agent `tools.allow` 与 `tools.sandbox.tools.alsoAllow`。首版禁用 host exec 和通用 browser/computer-use 写操作。
6. 配置 Markdown memory 和每 Agent 索引，将日历/待办/联系人保持在外部权威 adapter。
7. 用 one-shot Automation 实现精确提醒；Heartbeat 只做环境监控，Background Task 只作脱离活动账本。
8. 接入结构化 run/action/audit ledger、health/log/trace 和发布 gate。

### 最小复跑协议

1. 用合成 Telegram/Slack account、空 provider 与可控时钟创建隔离命名空间，不接真实用户或真实日历。
2. 冻结 OpenClaw 目标版本、脱敏配置 hash、实际 MCP catalog/schema、策略、夹具与预言机 manifest。
3. 运行 `PA-DEMO-01` 正常链，保存 admission 到 delivery 的全链事件；重复确认与 scheduler tick，断言 effect/job/receipt 数不增长。
4. 分别注入错 session、结果未知、delivery 失败和 memory delete；每次先恢复并做无残留探针，再进入下一故障。
5. 输出结构化差异和 E0–E2 索引；没有环境证据时所有结果仍标记“未运行”。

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
          allow: [
            "pa-business__calendar_read", "pa-business__calendar_create",
            "pa-business__task_read", "pa-business__task_create",
            "pa-business__document_search"
          ],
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
          appToken: "<secret-reference>",
          // Synthetic redacted shape; replace with the frozen real team/user IDs.
          allowFrom: ["team:T0123456789:user:U0123456789"]
        }
      }
    }
  },
  mcp: {
    servers: {
      "pa-business": {
        command: "node",
        args: ["<restricted-adapter-path>/dist/pa-business-mcp.js"]
      }
    }
  },
  tools: {
    sandbox: {
      tools: {
        alsoAllow: [
          "pa-business__calendar_read", "pa-business__calendar_create",
          "pa-business__task_read", "pa-business__task_create",
          "pa-business__document_search"
        ]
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

`pa-business` 以合法字母开头且只含 provider-safe 字符，因此本设计冻结的生成名是 `pa-business__<tool-name>`。落环境时必须以实际 runtime catalog 为准，发现截断、重名后缀或缺项就阻断发布，不能继续沿用文档名字。`tools.profile: "minimal"` 在此只表示教学目标，目标版本不支持时以验证通过的最小 profile 替换；Workspace 是 Agent 的上下文目录，不是 sandbox 或 ACL。

### MCP 可见性与授权顺序

1. **注册**：Gateway 从 `mcp.servers.pa-business` 启动受限 MCP 进程；服务只声明上述五个 schema，不暴露通用 HTTP、shell 或任意 recipient Tool。
2. **可见性**：保存 runtime catalog snapshot，逐项证明实际生成名、schema hash 和 server owner；缺失、重名或额外 Tool 都 fail closed。
3. **Agent policy**：只把这五个精确名字加入 `agents.entries.assistant.tools.allow`；profile、provider、global、agent deny 中任一拒绝仍然生效。
4. **sandbox grant**：`sandbox.mode: "all"` 时再把同一五项加入 `tools.sandbox.tools.alsoAllow`。不使用 `bundle-mcp`、`pa-business__*` 或 `group:plugins` 宽授权；用 `openclaw sandbox explain` 保存 effective 结果。

MCP 进程和外部 provider 仍是 sandbox 外的独立信任边界；第二道 allowlist 只是允许 sandboxed turn 调用这些 Tool，不替代 MCP 服务自身的 principal/auth scope、confirmation、幂等和出站网络控制。

## 副作用六段链

```pseudo
handle_write(req):
  preflight = resolve_identity_scopes_policy(req)
  dry_run = adapter.validate_and_diff(req.args)
  action = canonicalize(tool, schema_version, operation, target, dry_run.canonical_args)
  payload_hash = hash(action.normalized_payload)
  effect_key = derive_effect_key(preflight.principal, action)
  idempotency_key = controller.issue_idempotency_key(effect_key, req.run_id)
  token = confirmationBroker.mint(preflight, action.id, effect_key,
                                  idempotency_key, payload_hash)
  wait for exact principal confirmation
  tx1:
    CAS token UNUSED -> RESERVED after recomputing every bound claim
    reserve effect(effect_key, idempotency_key, payload_hash, state=RESERVED)
  tx2:
    CAS token RESERVED -> CONSUMED
    persist effect(state=SUBMITTING, attempt_id, budget_reservation)
  result = adapter.execute(effect, idempotency_key)
  observed = adapter.read_postcondition(effect)
  receipt = commit_or_unknown(result, observed)
  deliver(redact(receipt), declared_channel_assurance)
```

### Preflight

核对 admission fact、Agent/Session owner、完整 auth scopes、Tool availability/policy、effective sandbox、业务前置、deadline 和最坏预算。任一未知都 fail closed。

### Dry-run

业务 adapter 只读解析联系人、检查冲突/重复，返回 canonical before/after。Dry-run 不调不可逆 API，不预留可见资源。

### Confirmation

显示主体、目标容器、recipient ids、时间/时区、关键正文摘要和可撤销性。token 绑定 canonical action id、effect key、idempotency key、canonical payload hash、principal/session、schema/policy version 与有效期；任一项改变都必须重新确认。

### Execution and postcondition

`tx1` 用一个数据库事务完成 token `UNUSED → RESERVED` CAS 与唯一 effect reservation，两个并发提交只能有一个成功。`tx2` 在 provider 边界前原子完成 `RESERVED → CONSUMED` 与 durable `SUBMITTING` attempt；这不伪装成本地数据库与外部 provider 的分布式事务。若消费后崩溃，恢复器用相同 effect/idempotency key 先查 adapter ledger/provider：已存在则回读，明确不存在且预算/期限仍有效才继续同一 reservation，否则 `UNKNOWN/HANDOFF`。只有权威 readback 与预期谓词一致才是 `VERIFIED`。

### User-visible receipt

回执包含执行了什么、没执行什么、effect reference、当前 assurance、撤销/调整入口。不把 provider accepted 写成“对方已看到”。

## 自动化实现

一次提醒用 `openclaw automations create <ISO-instant> --name <redacted> --session main --system-event <minimal-payload> --delete-after-run`的目标语义，但真实 CLI 必须以目标版本 `--help` 固定。Automation 变更是 operator/admin 面，不因 agent Tool 可见就自动授予。Job 中不保存邮件正文、凭据或任意 session key。

## 失败与恢复

配置验证失败则不启 Gateway；MCP 未注册、catalog 与冻结精确名/schema 不一致、任一双层 Tool grant 缺失时不开写能力；channel probe 失败时关闭该渠道写能力；memory index stale 时停止用记忆驱动 write；Automation 丢失/隔离时从 job/run 历史对账，不从对话猜测。恢复扫描 `RESERVED/SUBMITTING/UNKNOWN`，先按 effect/idempotency key 对账，再重新校验 principal、policy、deadline 和 budget。

## 安全边界

- effective sandbox 要先解析，再应用 sandbox-only Tool policy；不把 workspace 读写设置当 sandbox 本身。
- elevated 需 global enablement + sender allowlist；只有配置了 per-agent restriction 时才额外检查该 gate。`on/ask/full` 与 requested exec policy 及 host-local approval 叠加，`full` 不能放宽更严格 host policy。
- 首版精确业务 adapter 不使用 elevated；通用 host exec/browser 不应作为日历/待办 API 的捷径。

## 验收与证据

保存 redacted config hash、`config validate`、agent/binding/channel probe、MCP runtime catalog/schema hash、`sandbox explain`、双层 Tool policy snapshot、memory status、automation list/run、health/log/trace、action ledger 与 postcondition。首版正向 admission probe 必须让已 pairing 的 Telegram owner 与 Slack `allowFrom` 中同一条稳定 `team/user` ID 各产生一个 `ALLOW → assistant binding → per-account-channel-peer session` 证据；未知 peer/user 和所有 group/channel 必须在模型前拒绝。副作用演练覆盖并发双提交、消费后崩溃、同 token 异 idempotency/effect/payload，且 adapter effect 数不超过 1。本页没有实测环境和运行记录，因此不声称链路已跑通。

推荐证据布局为 `inputs/manifest.yaml`、`runtime/catalog.json`、`runs/<run_id>/events.jsonl`、`ledgers/effects.jsonl`、`ledgers/deliveries.jsonl`、`expected/assertions.yaml`、`cleanup/result.json`。这是项目证据合同，不是 OpenClaw 官方目录。

## 面试映射

“你会怎么把 Agent 的日程写做到可靠？”回答用六段链，强调 dry-run 不是完成、confirmation 绑参、effect 幂等、unknown 回读、receipt assurance。参见 [[QB-K07-工具调用与协议#Q-K07-005：超时、重试与幂等怎样避免重复副作用？|Q-K07-005]]。

## 官方依据

核验日期：2026-08-27。[Configuration — agents](https://docs.openclaw.ai/gateway/config-agents) 核验 `agents.entries`/workspace/agentDir/sandbox/tools/binding；[Configuration — tools and custom providers](https://docs.openclaw.ai/gateway/config-tools) 核验 `mcp.servers` 工具的生成名与 sandbox 额外门；[Slack](https://docs.openclaw.ai/channels/slack) 核验 `allowFrom` 的稳定 user/team ID；[Session management](https://docs.openclaw.ai/session) 核验 scope；[Automations](https://docs.openclaw.ai/automation/cron-jobs) 核验 Gateway scheduler/job 持久化。Confirmation Broker/CAS/effect ledger 为项目设计。

## 相关导航

[[OC-P2-PA-项目总览]] · [[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-03-核心实现路径]] · [[OC-P1-04-核心实现路径]] · [[K04-C10-N02-幂等键去重窗口与并发]] · [[K07-领域地图]] · [[QB-K07-工具调用与协议#Q-K07-005：超时、重试与幂等怎样避免重复副作用？|Q-K07-005]]
