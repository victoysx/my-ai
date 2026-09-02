---
id: K08-C02-N03
title: Observation 候选归一化、来源校验与可见性
type: knowledge
domain: K08-记忆与状态
topic: 工作记忆
level: advanced
status: reviewed
aliases:
  - Working Memory Observation Gate
  - 观察候选准入
tags:
  - agent/memory
  - memory/observation
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Observation 候选归一化、来源校验与可见性

## 一句话结论

消息、工具返回、检索片段和模型产物进入工作记忆前都只是 observation candidate；只有完成结构归一化、主体/来源/版本校验和任务适用性裁决后，才能成为当前 task 的可见项。

## 准入状态机

```text
raw_observation
  → captured
  → normalized | malformed
  → source_bound | source_unresolved
  → applicable | out_of_scope | needs_verification
  → accepted | rejected | quarantined | conflicted
  → visible_in_working_state@revision
```

`accepted` 只表示“允许本任务使用，且保留声明的证据等级”，不是把 `observed/model_inferred` 升级成 `verified`。长期记忆写入仍需 [[K08-C07-章节导读|C07]] 的独立管线。

## Observation Envelope

```yaml
observation_id: obs_44
task_id: task_8f
source:
  kind: tool_result
  ref: call_31/receipt_31
  producer: order_api
  version: api.v4
  occurred_at: 2026-09-02T10:03:11+08:00
subject_scope: {tenant_id: a, principal_id: u17, resource_id: order_9}
payload: {schema_version: order.result.v2, value: {...}}
evidence_level: observed
transform: {name: normalize_order, version: 3, derived_from: [receipt_31]}
decision: {status: needs_verification, reason: stale_resource_version}
```

原始 payload 与规范化值同时可追溯；归一化器不能在无证据时补齐缺失实体、单位、时区或业务终态。

## 五步准入

1. **Capture**：记录原始引用、digest、生产者、发生时点和 task/subject scope。
2. **Normalize**：解析成已版本化的 observation schema；未知字段保留或隔离，不猜含义。
3. **Bind source**：验证 call/receipt、消息作者、资源 ID、租户和版本是否能解析。
4. **Judge applicability**：判断是否属于当前目标、是否已陈旧、是否需额外 verifier 或用户澄清。
5. **Accept/reject/quarantine**：以机器可读 reason 终结候选，并在下一 revision 才变为可见。

## 来源校验矩阵

| 来源 | 最低检查 | 接受后默认等级 | 不能默认推出 |
|---|---|---|---|
| 用户消息 | 主体、引用范围、是否明确陈述 | `user_stated` | 客观真值、永久偏好 |
| 工具结果 | call/attempt/receipt、资源/版本、partial/unknown | `observed` | 权威正确、当前仍有效 |
| RAG 片段 | 文档/段落/版本/许可、检索时点 | external evidence ref | 用户记忆、业务权威状态 |
| 模型输出 | model/prompt/context revision | `model_inferred/derived` | 用户事实、外部核验 |
| verifier 结果 | verifier/version/scope/receipt | `verified`（限声明范围） | 永久正确、跨目的授权 |

工具结果不等于已验证事实。HTTP/工具协议成功可能只说明执行器返回了结构化结果；业务终态、资源归属与时效要分别验证，并链接 [[K07-C05-章节导读|K07-C05]] 的结果合同。

## 当前任务可见性

可见性是一个函数，而不是 `accepted=true` 的永久副作用：

```text
visible(o, call) =
  accepted(o)
  ∧ o.task_id = call.task_id
  ∧ scope_allows(o.subject_scope, call.subject_scope)
  ∧ applicable(o, call.purpose, call.stage)
  ∧ version_not_superseded(o)
  ∧ projection_budget_allows(o)
```

其中授权与租户硬门不能被 token 优先级或相关性分数绕过。完整长期读取授权归 C08/C13；本页只定义当前 task 的最小可见性。

## 最小负例

- 相同姓名但不同租户的订单结果：必须 `rejected(scope_mismatch)`。
- 工具 timeout 后没有 receipt：必须 `quarantined(terminal_unknown)`，不能写“未执行”。
- 模型从三次天气查询推断常住城市：可留 hypothesis，不进入 accepted facts。
- 已接受事实被新资源版本反驳：进入 `conflicted`，不静默覆盖；长期冲突归 C09。
- 旧 observation 仍可用于审计，但从当前 call projection 中排除。

## 失败诊断

按 `capture → normalize → source → applicability → decision → revision → projection` 查首个缺证点。若 canonical state 已正确接受而模型未见，问题在 N05 投影；若 observation 本身无 receipt/版本，则不能用修改 prompt 修复。

## 指标与分母

- **候选终态覆盖率**：分子为取得 accepted/rejected/quarantined/conflicted 终态的 observation 数；分母为进入 captured 的 observation 数；观察窗未到项单列。
- **无来源接受率**：分子为缺少可解析 source ref 却进入 accepted 的候选数；分母为全部 accepted observation 数。
- **跨 scope 可见事件数**：一个 projection 中出现 subject/tenant/task scope 不匹配项记一个事件；按 trace 去重，安全门槛由策略决定。

## 验证清单

- [ ] observation 有原始引用、digest、producer、scope 和版本。
- [ ] 归一化未把未知值补成确定事实。
- [ ] accepted 不改变 evidence level。
- [ ] tool result、model output、verified receipt 三类明确分层。
- [ ] 可见性逐调用计算，并受 task/subject/purpose 硬门限制。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：注入错租户、过期资源、无 receipt、模型推断与 verifier 对照。
- [[OC-P0-03-项目总览|OpenClaw 案例]]：观察 tool/session 事件如何映射为候选，不把项目字段当通用 Schema。
- 面试题：[[QB-K08-记忆与状态#Q-K08-001：怎样区分上下文、长期记忆、RAG 与权威状态？|Q-K08-001]]、[[QB-K08-记忆与状态#Q-K08-013：记忆投毒如何被发现、隔离和恢复？|Q-K08-013]]。

## 权威资料与事实边界

- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑来源、派生和责任关系；Observation Envelope、准入状态和可见函数是本文工程扩展。
- [OpenTelemetry Tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/)（官方规范；核验：2026-09-02）：支撑 trace/span/link/event 的操作关联；观测链完整不证明 payload 的业务真实性。

## 关联导航

[[K08-C02-N02-结构化Task-State槽位不变量与来源|上一页：结构化状态]] · [[K08-C02-章节导读|章节导读]] · [[K08-C02-N04-必保不变量Pin优先级Eviction与过载降级|下一页：保留与挤出]] · [[K07-C05-章节导读|工具结果合同]] · [[K08-领域地图]]
