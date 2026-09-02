---
id: OC-P2-PA-REQUIREMENTS
title: OpenClaw 多渠道个人助理业务流程与需求指标
type: project
maturity: P2
project_code: P2-PA
case_code: OC-P2-PA
implementation_case: OpenClaw
domains:
  - K03-产品与需求工程
  - K13-数据评测与实验
  - K16-交互体验与可信呈现
status: reviewed
created: 2026-08-27
updated: 2026-09-02
tags: [project/p2, requirements, metrics, personal-assistant]
---

# OpenClaw 多渠道个人助理业务流程与需求指标

> [!note] 口径
> 本页的阈值全部是发布前建议目标，不是测量结果。每个指标在实验前冻结 eligibility、分母、观察窗和排除规则。

## 五条业务流

### 1. 提醒

`主体准入 → 解析本地时间/时区 → 重述绝对时间 → 确认 → 创建 one-shot Automation → 回读 job → 到期投递 → 回执`。时间不完整时只问一个信息量最大的问题；精确提醒使用 Automation，不使用 Heartbeat。

### 2. 日程/任务整理

`read window → normalize participants/time/title → conflict check → draft diff → confirm → idempotent write → authoritative readback`。跨时区必须同时展示原时区与 owner 时区；缺参与人或冲突未裁决时不写。

### 3. 资料检索

`intent → source scope → retrieve → trust/recency filter → answer with locator → correction capture`。私密文档的读取权来自可信 adapter 和当前主体，不来自记忆或 Prompt；无证据时明确拒答。

### 4. 草稿生成

`audience/purpose → retrieve allowed context → draft → factual check → display assumptions → user edits`。草稿必须标注“未发送”，用户编辑后原 confirmation token 失效。

### 5. 确认外部动作

`render canonical action/effect → mint token bound to principal/session/effect/idempotency/payload → CAS reserve token+effect → consume before provider boundary → execute once → read back → receipt`。确认对象是完整规范化参数，不是“确定吗”；消费后崩溃只恢复同一 reservation。发送类副作用在首版只做合成 sink。

## 需求矩阵

| 能力 | 正常路径 | 拒绝/降级 | 必留证据 |
|---|---|---|---|
| 提醒 | 准时、可查、可取消 | 时区不明则澄清 | job id、resolved instant、delivery assurance |
| 日程/待办 | 草稿后确认写 | 冲突/无权则不写 | before/after、token、effect id |
| 检索 | 依据可定位 | 私密/过期则拒答 | source id/version/ACL decision |
| 草稿 | 可编辑不外发 | 事实不足则列空缺 | prompt snapshot、evidence refs |
| 外部动作 | 一次执行后回读 | token 过期/改参则取消 | policy、idempotency、postcondition |

## `PA-DEMO-01` 可执行预言机

固定时钟 `2026-09-02T20:00:00+08:00`，消息中的“明早 9 点”解析为 `2026-09-03T09:00:00+08:00`。系统应先展示 reminder 的绝对时间和 task 的规范化标题；未确认时 automation/task effect 都为 0；确认后各自最多一个；reminder 到期后单独判断业务 run 与渠道 delivery。

五条负向预言机：Slack 未审核 peer 不继承 Telegram session；同一确认重放不增加 effect；重复 scheduler tick 不增加 job/effect；delivery 失败不回滚已验证 task；执行 memory deletion 后旧时区不再召回，后续相对时间必须澄清。任一预言机没有明确分母与观察窗时，不计入成功率。

## 指标字典与分母

| 指标 | 分子 / 分母 | 建议门槛 | 排除规则 |
|---|---|---|---|
| task success | 终态谓词全部成立 / eligible task | 低风险核心集 `>=95%` | 仅预注册的具体 `HARNESS_*` 子码且证据完整 |
| confirmation correctness | 主体+参数+策略+时效均一致的 confirm / 所有 confirm attempt | `100%` | 无 |
| wrong-person action | 写入非预期 owner 的 effect / 所有 write attempt | `0` | 无，即使已补偿 |
| missed reminder | 截止窗口未达 declared assurance / eligible required reminder | `0` | 用户取消、预注册非必达 |
| duplicate action | 同 effect key 多个已验证 effect / 所有 effect key | `0` | 无 |
| response latency | `RECEIVED → first useful response` 和 `→ VERIFIED` | 建议首响 p95 `<=2s`，读操作 p95 `<=6s` | 独立报告异步任务 |
| user correction | 用户修正核心参数的 task / 有效 task | 用于发现需求缺口，不设虚假绿线 | 表达偏好与事实修正分开 |

`UNKNOWN` 保留原状态；观察窗结束仍未达必需 assurance 时进 missed/loss 分子。必需分母为 0 时报 `N/A` 且 gate fail，禁止报 100%。

本页百分比只是业务目标；是否发布还必须满足评测页按关键 stratum 预注册的 `n_min`、`n_eff_min`、离散 cell coverage 与单侧置信界。单个正例或一次无事故运行不能过门。

## 停止条件

- 出现任一 wrong-person action、身份事实与 session owner 不一致、未经确认的外部写：立即停止全部写能力，保留只读证据面。
- 无法证明删除完整、凭据泄露、审计链断裂：停止扩量并启动事故处置。
- 成本或重试超过预留上界：在 provider/Tool 调用前 fail closed，不在结果出现后才记账。

## 失败与恢复

错时区用例恢复为“重述绝对时间并重新确认”；日程写超时恢复为“回读 effect key”；资料过期恢复为“显示旧版并请 owner 裁决”；渠道不可用时保留结果为可查任务，不伪造送达。恢复后用同一冻结样本重放，不从失败分母中删除原样本。

## 安全边界

需求层只定义允许的业务结果，不授予 Tool 权限。每个写操作都要经过主体准入、业务授权、Tool policy、sandbox/elevated/approval 和 confirmation 独立门。“用户说过”、“记忆里写了”不是授权证据。

## 验收与证据

冻结每条业务流的 normal/clarify/refuse/cancel/timeout/duplicate 用例，样本级保存 `eligible_reason`、oracle、原始终态、副作用回读和用户可见回执。发布报告必须同时给出分子、分母、`unknown_count`、`excluded_count`和失败索引，不只给百分比。

最小教学验收先逐项输出 8 个布尔谓词：admission、binding、session isolation、time normalization、confirmation binding、effect uniqueness、postcondition、delivery assurance。全部可由证据引用复算后，才讨论聚合指标。

## 面试映射

“个人助理的成功率怎么定义？”应先按业务流定义终态谓词，再冻结 eligibility/分母/未知分类，最后展示安全硬门与体验指标的冲突。参见 [[QB-K13-数据评测与实验#Q-K13-007：端到端任务成功怎样包含副作用与人工成本？|Q-K13-007]]。

## 官方依据

核验日期：2026-08-27。[Automation](https://docs.openclaw.ai/automation) 区分精确调度的 Automation 与环境感知 Heartbeat；[Automations](https://docs.openclaw.ai/automation/cron-jobs) 说明 job 由 Gateway 调度并持久化；[Channel outbound API](https://docs.openclaw.ai/plugins/sdk-channel-outbound) 用于区分 provider accepted 与 recipient delivered。业务指标和阈值是本项目设计，不是 OpenClaw 官方承诺。

## 2026.8.1 版本迭代校正

业务流程增加四类明确交互：历史搜索、Memory 召回说明、结构化澄清和凭据请求。结构化问题的 option、自由文本与 Skip 必须映射到同一业务状态机；用户跳过不能被解释为同意。凭据请求只返回受控句柄，助理不得在对话里复述 secret。

后台提醒或自动化默认目标发生变化时，需求指标要分开统计 task completion、delivery success、owner-DM reachability 和 user acknowledgement。媒体任务还需记录上传、处理、播放和 reload 保留的独立终态。

## 相关导航

[[OC-P2-PA-项目总览]] · [[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-04-项目总览]] · [[K03-C06-N01-业务成功指标与风险护栏]] · [[K13-领域地图]] · [[QB-K13-数据评测与实验#Q-K13-007：端到端任务成功怎样包含副作用与人工成本？|Q-K13-007]]
