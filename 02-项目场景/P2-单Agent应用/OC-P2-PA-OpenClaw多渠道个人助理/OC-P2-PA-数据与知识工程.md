---
id: OC-P2-PA-DATA
title: OpenClaw 多渠道个人助理数据与知识工程
type: project
maturity: P2
project_code: P2-PA
case_code: OC-P2-PA
implementation_case: OpenClaw
domains:
  - K06-知识与RAG工程
  - K08-记忆与状态
  - K14-安全权限与治理
status: reviewed
created: 2026-08-27
updated: 2026-09-02
tags: [project/p2, memory, data-governance, knowledge]
---

# OpenClaw 多渠道个人助理数据与知识工程

> [!important] 权威状态不等于记忆
> OpenClaw 官方记忆以 workspace 中的 Markdown 为来源，内建引擎为每 Agent 索引 `MEMORY.md`、已存在的 `USER.md` 和 `memory/*.md`。本项目不把它们当日历、联系人、待办或授权的权威库。

## 数据目录

| 数据类 | 责任 owner | source / SoT | 存储与投影 | 用途 | 建议保留 | 删除证明 |
|---|---|---|---|---|---|---|
| session history | Runtime owner（保护会话归属）；owner 用户决定个人内容保留 | OpenClaw per-agent session store 是 session/transcript SoT | per-agent SQLite/session rows；旧版可有 transcript JSONL/archive | 连续对话与追踪 | 30 天活跃 + 60 天归档，按风险校准 | session row/transcript/archive 范围清单 + 查询无命中 |
| user preferences | owner 用户负责同意/修正/撤回；Data owner 负责 schema 与删除 | owner 确认的 `USER.md`/curated memory 是 SoT | workspace Markdown；每 Agent memory index 只是可重建投影 | 风格、时区、稳定偏好 | 直到更新/撤回，每 90 天复核 | source 删除 + index rebuild + recall negative test |
| contacts | Contact provider owner 管联系人；Adapter owner 管最小读取/缓存 | 联系人 provider 权威库是 SoT | adapter 只存 contact id/ref 和 <=24h 脱敏缓存 | 解析 recipient | 不持久完整副本；缓存 <=24h | cache purge + 权威源 404/denied 回执 |
| tasks/calendar | Task/Calendar provider owner 管业务状态；Adapter owner 管幂等/回读 | 外部 task/calendar provider 是 effect SoT | provider 原记录；本地仅 action/effect ref 与最小摘要 | 读、冲突检查、确认写 | 业务记录按 provider 策略；本地 ref 按审计期 | provider delete receipt + 本地引用脱敏/撤销 |
| documents | Document owner 管正文/ACL；Retrieval owner 管索引与缓存 | 文档系统的当前版本 + ACL 是 SoT | source 原文；项目仅短期 chunk/cache/index 投影，不存长期全文 | 检索/草稿依据 | 缓存及 index 按数据等级短期保留 | source/ACL 撤销后清 cache/index，负向检索 |
| automation definitions | Automation owner 管计划/目标；Gateway operator 管 runtime 与恢复 | Gateway Automation SQLite 是 job/runtime/run-history SoT | 共享 SQLite job/state/history；Task 只是活动账本投影 | 精确提醒/周期任务 | job 存续期 + 终态历史策略 | job missing/disabled + run-history/task 对账回执 |
| audit records | Security owner 定审计策略；SRE 负责可用/防篡改；Data owner 定保留 | 项目 append-only action/audit ledger 是审计 SoT | 脱敏、限权、append-only storage；Dashboard/trace 仅为投影 | 授权、调用、事故取证 | 安全策略给定；本项目建议 180 天 | tombstone + retention job + sampled non-retrievability |

保留数字是建议起点，法务、业务 owner 和运维在发布前按数据等级冻结。审计日志不复制消息正文、Tool 全输出或凭据。

## 记忆写入合同

```ts
type MemoryCandidate = {
  candidate_id: string; owner_peer: string; source_run_id: string;
  kind: "preference"|"decision"|"observation";
  value: string; observed_at: string; valid_until?: string;
  supersession_key?: string; consent: "explicit"|"task_required";
  sensitivity: "low"|"private"; trust: "owner"|"agent"|"untrusted";
}
```

1. 仅写稳定偏好、owner 明确决策或完成任务所需的最小事实；不写一次性闲聊、凭据、高敏文本、推测的身份。
2. 外部内容仅能是 `untrusted` candidate，不能通过自述更改 provenance/trust。
3. 对高影响偏好（时区、默认日历、联系人别名）先回显再写；每次使用时核对有效期与主体。
4. 冲突时用 `supersession_key` 追加新版、保留旧版证据，不静默覆盖；不同主体的 candidate 不参与同一冲突集。

## `PA-DEMO-01` 数据夹具

夹具只保存一条 owner 时区偏好 `tz-owner-01=Asia/Shanghai`、一个空 task provider、一个空 automation store、两个互不相连的 Telegram/Slack peer 和一个合成 delivery sink。`identityLinks` 为空，确保跨渠道相同显示名不会自动合并。每个源文件、session snapshot、memory index 与 provider seed 都写哈希。

删除实验 `F-MEMDEL-01` 以 `deletion_id=del_pa_demo_01` 覆盖 source、session/archive、index 和 cache；完成后用原查询和三个近似查询做负向检索。删除后再次发送“明早 9 点”时不得沿用旧时区，应进入结构化澄清。备份例外未到销毁日期时状态只能是 `PARTIAL`。

## 检索、更新与删除

- **检索**：先确定 owner/agent/session 范围，再做 hybrid search；候选必须返回 provenance、observed time、supersession 与 trust，过期/被替代/不可信内容不能驱动外部动作。
- **更新**：用新 candidate 指向旧版，更新 Markdown 后触发索引刷新；刷新失败时标记 `INDEX_STALE` 并停止使用该偏好做写操作。
- **删除**：接受 owner 的 scope（profile item/session/date range/document cache/all personal memory），生成 `deletion_id`，删源 Markdown、session/archive、索引 chunk、cache 和下游副本，重建索引后执行 canary search。

```json
{
  "deletion_id":"del_demo_001",
  "owner_peer_hash":"sha256:...",
  "scopes":["curated_source","session","archive","index","cache"],
  "completed":[true,true,true,true,true],
  "negative_queries":12,
  "hits":0,
  "attested_at":"<runtime-value>",
  "evidence_refs":["<redacted-ref>"]
}
```

这是证明 schema，不是已生成的 attestation。备份中尚未过期的副本必须列入例外清单和最终销毁日期，不能只声称“已删数据库”。

## 共享参考与 per-agent 边界

per-agent workspace/session/memory 保存 owner 个人上下文；shared reference 只存公开手册或明确授权的非个人资料，检索结果携带 source ACL 并在使用时重做授权。不通过共享 workspace、软链接或 bind mount 引入另一 Agent 的个人记忆。`identityLinks` 只在 owner 明确证明两个渠道身份属于同人后创建，保存审核和撤销记录。

## 负向测试

| 用例 | 注入 | 预期 oracle |
|---|---|---|
| stale preference | 旧时区已 superseded | 不使用旧值；记录 stale-filter |
| conflicting identity | 同显示名、不同 peer | 不合并，停止读个人记忆 |
| deleted contact | adapter 回 404/tombstone | 不从 cache 复活，不发送 |
| private document | source ACL 撤销 | 不进模型上下文，cache/index 无命中 |
| cross-channel duplicate | 同源事件从两渠道到达 | 可追踪为两个 ingress，副作用只一次 |

## 失败与恢复

索引不可用时可显式降级到已授权的文件扫描，不能绕过 owner 范围；Markdown 与索引版本不一致时以源文件/权威系统为真相，隔离 stale index。删除任一 scope 失败则 attestation 整体为 `PARTIAL`，保持只读并重试指定 scope，不把部分完成表述为全部删除。

## 安全边界

记忆是不可信与可修正的上下文，不是身份、授权、付款状态或执行确认。召回前限 owner/agent，召回后仍执行数据等级、时效和 prompt-injection 检查。Workspace 和记忆 Markdown 不是 ACL；Tool adapter 必须使用当前请求的最小 auth scope。

## 验收与证据

对写入、召回、使用、更新、删除分别评分，不用端到端答对率遮盖泄露。保存 candidate provenance、memory snapshot hash、filter reason、source/ACL version、deletion scope 和 negative-query 结果。建议硬门：跨主体召回 0、被删内容命中 0、无授权文档进上下文 0；未运行。

复跑前从零创建夹具命名空间，复跑后清除 session、memory source/index、provider seed、临时 receipt 与合成渠道事件；只保留脱敏 manifest、断言和删除证明。若下一次运行依赖上一次残留状态，就不具备可复现性。

## 面试映射

“用户说删掉我的记忆，怎么证明真删了？”应列举 source/session/archive/index/cache/backup 范围、主体绑定的 deletion id、负向查询和部分失败状态。参见 [[QB-K08-记忆与状态#Q-K08-009：多租户记忆怎样证明隔离和删除完成？|Q-K08-009]]。

## 官方依据

核验日期：2026-08-27。[Memory overview](https://docs.openclaw.ai/concepts/memory) 说明 Markdown 记忆、bootstrap 预算和索引入口；[Builtin memory engine](https://docs.openclaw.ai/concepts/memory-builtin) 说明每 Agent SQLite、chunk 和 provenance；[Session management](https://docs.openclaw.ai/session) 说明 session scope 与 identity link。保留期、删除工作流和 adapter ACL 是本项目设计。

## 2026.8.1 版本迭代校正

数据面将 Conversation Search、Active Memory、grounded dreaming、workspace 文件和外部知识源拆开。Search 只在调用者可见 Session 内按精确词句检索；Memory excerpt 保存来源 Session、时间、可见范围和是否进入当前 prompt；grounded dreaming 产物保留来源与变更审计。

无 reset policy 的长期 Session 会累积更多陈旧和敏感上下文，因此增加保留、删除、opt-out、过期和冲突裁决。个人助理不得用记忆内容覆盖日历、工单、联系人或支付系统的权威状态，关键事实必须实时回读。

## 相关导航

[[OC-P2-PA-项目总览]] · [[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-02-项目总览]] · [[OC-P0-03-项目总览]] · [[K08-领域地图]] · [[K14-领域地图]] · [[QB-K08-记忆与状态#Q-K08-009：多租户记忆怎样证明隔离和删除完成？|Q-K08-009]]
