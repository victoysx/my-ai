---
id: K08-C02-N05
title: Canonical 工作状态与逐调用 Context 投影
type: knowledge
domain: K08-记忆与状态
topic: 工作记忆
level: advanced
status: reviewed
aliases:
  - Canonical Working State
  - Context Projection
tags:
  - agent/memory
  - context/projection
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Canonical 工作状态与逐调用 Context 投影

## 一句话结论

Canonical working state 是当前 task 的机器可读权威工作视图；每次模型调用只从某个 state revision 生成最小、只读、可追溯的 context projection，再由模板渲染成 token，不能把模型看到的 prompt 反向当成唯一状态源。

## 三层分离

| 层 | 目的 | 典型标识 | 可否直接修改上一层 |
|---|---|---|---|
| Canonical state | 保存当前 task 的完整受控状态 | `task_id + revision` | 只能走版本化 update |
| Context projection | 为一次 call 选择最小可见集 | `projection_id + state_revision + purpose` | 否，只读快照 |
| Rendered context | 序列化 system/messages/tools/state | `render_id + template/tokenizer + digest` | 否，是调用输入证据 |

`working state != rendered prompt`。同一 revision 可因调用目的不同生成多个 projection；同一 projection 可因模板/模型不同产生不同 render。任何模型输出都必须重新走 observation gate，不能原地回写 canonical state。

## 投影函数

```text
P = project(
  state_revision,
  call_purpose,
  subject_scope,
  stage,
  capability_set,
  token_budget,
  projection_policy_version
)
R = render(P, template_version, tokenizer_version, model_contract)
```

必要条件：

1. `state_revision` 在生成期间固定；
2. subject/tenant/purpose 硬过滤先于相关性/预算；
3. must_keep 全部进入，或返回不可安全投影；
4. 每个事实保留 evidence ref 或 reload handle；
5. projection 中不携带本调用不需要的秘密、PII、历史全文或工具能力。

## Projection Manifest

```yaml
projection_id: prj_71
task_id: task_8f
state_revision: 12
call_purpose: choose_next_source
subject_scope_digest: sha256:...
included:
  - {item_id: goal_1, revision: 3, reason: must_keep}
  - {item_id: fact_9, revision: 1, reason: evidence_for_step}
excluded:
  - {item_id: obs_17, reason: stage_irrelevant}
policy_version: context.v5
token_budget: {limit: calibration_required, estimated: calibration_required}
```

Render evidence 另记 `template_version/model/tool_catalog_version/tokenizer_version/render_digest/actual_tokens`，这样才能区分选择错误与模板错误。

## 最小可见集

最小不等于最短，而是满足当前决策所需且不越权的闭包：

```text
minimum_visible_set(step) =
  scope_and_policy_gates
  + active objective/hard constraints
  + step preconditions
  + unresolved conflicts/blockers
  + evidence required by those items
  + termination/budget state
```

工具目录、外部知识或长期记忆只在当前调用需要时按引用加载。加载成功不改变它们的来源等级或 Owner。

## 为什么不能以 Prompt 为状态源

- 模板可能省略字段或改变顺序；
- token 截断可能只发生在 render 后；
- 不同模型/工具调用需要不同投影；
- prompt 自然语言难以做版本前置和并发冲突检测；
- 模型返回的“当前状态”可能遗失、幻觉或受注入影响。

因此调试必须同时保留 `state snapshot/manifest/render digest/usage`，而不是只保存一段聊天文本。

## 最小故障实验

固定 state revision，生成三个 projection：规划调用、订单工具调用、最终答复调用。断言：

- 三者都有同一租户和硬约束；
- 订单工具只见参数和授权引用，不见无关聊天；
- 最终答复只见已接受证据，不见隔离 hypothesis；
- 改模板但不改 projection 时，能单独检测 render 差异；
- state revision 改变后旧 projection 不可用于高风险动作。

## 常见失败与排查

- **canonical 正确、模型漏约束**：比对 manifest 与 render；前者缺失是投影错，后者缺失是渲染/截断错。
- **prompt 注入污染状态**：检查模型输出是否绕过 N03 准入直接回写。
- **跨工具过度共享**：检查 call_purpose/capability_set 和字段级排除理由。
- **投影用旧 revision**：检查动作前是否重验 expected revision；局部更新见 N07。
- **只记录估算 token**：对比实际 tokenizer/model usage，缺失不补零。

## 指标与分母

- **投影必保完整率**：分子为 manifest 中所有适用 must_keep 均版本正确的 projection 数；分母为成功生成的 projection 数。
- **无关可见率**：分子为独立裁决为不必要/越 scope 却出现在 render 的项数；分母为完成裁决的 render 项数；按来源类型分层。
- **投影—渲染一致率**：分子为 manifest 项可在 render 中按 digest/结构对应的调用数；分母为同时具 manifest 和 render evidence 的调用数。

## 验证清单

- [ ] state、projection、render 有不同 ID、版本和 digest。
- [ ] projection 是只读快照，模型输出重新走 observation gate。
- [ ] 授权/主体过滤早于相关性和 token 裁剪。
- [ ] 实际 token 用目标 tokenizer 计量。
- [ ] 旧 projection 不能驱动已经变更前置条件的动作。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：冻结 state，比较不同 purpose 的 projection 与同 projection 的不同 render。
- [[OC-P1-02-项目总览|OpenClaw Runtime 案例]]：用于观察会话上下文构造，项目实现不承担通用定义。
- 面试题：[[QB-K08-记忆与状态#Q-K08-001：怎样区分上下文、长期记忆、RAG 与权威状态？|Q-K08-001]]、[[QB-K08-记忆与状态#Q-K08-002：长对话摘要怎样不丢失关键事实与约束？|Q-K08-002]]。

## 权威资料与事实边界

- [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)（2025-09-29；核验：2026-09-02）：支撑 context 是采样时 token 集、需逐次策展以及最小高信号集的厂商工程观点；三层合同和 manifest 是本文设计。
- [LangGraph Memory](https://docs.langchain.com/oss/python/concepts/memory)（官方文档；核验：2026-09-02）：支撑该框架把 thread-scoped state 与消息/其他字段组合并在步骤间读取更新；不证明 prompt 可作为 canonical store，也不规定本页 Schema。

## 关联导航

[[K08-C02-N04-必保不变量Pin优先级Eviction与过载降级|上一页：保留与挤出]] · [[K08-C02-章节导读|章节导读]] · [[K08-C02-N06-Token调用工具预算计量与停止条件|下一页：预算与停止]] · [[K05-领域地图|Prompt 与上下文工程]] · [[K08-领域地图]]
