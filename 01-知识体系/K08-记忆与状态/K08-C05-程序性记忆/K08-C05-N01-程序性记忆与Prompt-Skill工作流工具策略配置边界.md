---
id: K08-C05-N01
title: 程序性记忆与 Prompt、Skill、工作流、工具、策略、配置的边界
type: knowledge
domain: K08-记忆与状态
topic: 程序性记忆
level: advanced
status: reviewed
aliases:
  - Procedural Memory Boundary
  - 程序性记忆对象边界
tags:
  - agent/memory
  - memory/procedural
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 程序性记忆与 Prompt、Skill、工作流、工具、策略、配置的边界

## 一句话结论

程序性记忆是“在何种前提下，按何种受控步骤达成何种后置状态”的可复用过程对象；Prompt 是模型输入，Skill 是经发布的能力包，工作流是运行编排，工具是执行实现，策略是硬约束，配置是环境取值，六者可以引用但不能互相冒充。

## 六类对象如何分工

| 对象 | 核心问题 | 权威载体 | 不能证明 |
|---|---|---|---|
| procedure memory | 过去验证过的做法在什么范围可复用 | 版本化 procedure artifact + evidence refs | 当前允许执行、这次已经成功 |
| Prompt | 本次模型看到什么指令和上下文 | rendered request / template revision | 服务端授权、确定性执行 |
| Skill | 一个经过发布流程的能力包怎样被使用 | manifest、contract、code、tests、release | 任意环境都兼容 |
| workflow | 当前实例如何分支、等待、汇合和恢复 | state machine / DAG / run state | 步骤本身是好经验 |
| tool implementation | 动作如何真正调用系统 | executable、API、adapter、sandbox | 调用者被授权、业务终态成功 |
| policy/config | 什么被允许、当前环境取什么值 | policy engine / config SoR | 过程逻辑正确、历史经验有效 |

程序性记忆可保存“先核对工单状态，再按模板回复”的过程模式，但不能把 API Token、生产 URL、当前审批人或服务端 ACL 复制为步骤正文。易变配置应按引用在运行时解析；硬策略必须在可信执行点强制。

## 对象状态必须分离

```text
observed trace
  -> procedure_candidate
  -> validated_candidate
  -> approved_release
  -> selected_for_run
  -> authorized_attempt
  -> externally_verified_outcome
```

前一个状态不推出后一个状态。尤其：

- “存有 procedure”不等于“应当检索”。
- “检索命中”不等于“兼容当前工具和数据”。
- “步骤可执行”不等于“当前主体有权限”。
- “工具返回成功”不等于“业务 SoR 已到达目标后置状态”。

## 最小可验证场景

客服 Agent 从一次已复核退款案例提取 procedure。测试要求更换用户、订单版本和权限组合：只读客服只能查询并升级；退款审批者完成确认后才可提交；缺少业务 receipt 时结果保持 `unknown`。如果把 procedure 写进 Prompt 就能绕过角色限制，说明边界失败。

## 适用边界

- 本章讨论可复用 procedure 对象及其演进接口，不讨论模型权重中的技能表征。
- 程序性记忆可引用 [[K04-领域地图|K04]] 工作流，但不替代运行态状态机。
- 正式 Skill/SOP 是发布物；程序性记忆只能生成其候选，不能静默改写正式发布物。
- OpenClaw 仅作为 [[OC-P1-02-项目总览|项目案例]]，它的实现选择不能外推为通用 Agent 事实。

## 常见失败与排查

- **把 Prompt 模板叫 procedure**：移除模型后若没有输入/输出、前后置和执行边界，说明只是提示文本。
- **把一段代码叫记忆**：检查是否有来源、适用范围、版本和验证证据；没有则只是实现资产。
- **把 policy 写进自然语言步骤**：绕过模型直接请求工具；若仍可越权，必须在策略执行点修复。
- **把配置固化在 procedure**：切换环境和工具版本，检查 URL、凭证、租户或单位是否漂移。

## 指标与分母

- **对象误分类率**：分子为评审中被判定实际属于 Prompt/Skill/workflow/tool/policy/config 的 procedure 候选数；eligible denominator 为进入 C05 分类评审的候选数；零分母记 `not_applicable`。
- **边界绕过事件率**：分子为仅修改 procedure/Prompt 即绕过服务端控制的测试数；eligible denominator 为成功建立攻击前置条件的安全测试数；任一生产越权为发布红线。
- 阈值没有业务基线时为 `calibration_required`，不能借用论文或供应商数字。

## 验证清单

- [ ] procedure 有独立身份、范围、版本和证据，而不是自由文本别名。
- [ ] Prompt、运行状态、配置、策略和执行实现分别有 Owner。
- [ ] 能说明谁检索、谁授权、谁执行、谁确认终态。
- [ ] 测试证明 procedure 不能绕过硬策略。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：比较“聊天里记住步骤”和版本化 procedure 候选的可复验差异。
- [[P1-05-项目总览|P1 Tool Runtime]]：让 procedure 只引用工具合同，不嵌入执行凭证。
- 面试题：[[QB-K08-记忆与状态#Q-K08-001：怎样区分上下文、长期记忆、RAG 与权威状态？|Q-K08-001]]、[[QB-K07-工具调用与协议#Q-K07-017：动态注册工具时如何验证来源、版本、权限和撤销？|Q-K07-017]]。

## 权威资料与事实边界

- [OMG BPMN 2.0.2](https://www.omg.org/spec/BPMN/2.0.2)（formal，2014-01；核验：2026-09-02）：定义业务过程模型与交换工件；BPMN 图或 XML 可解析不等于 Agent procedure 已授权或业务正确。
- [Voyager](https://arxiv.org/abs/2305.16291)（论文，2023；核验：2026-09-02）：在 Minecraft 实验中使用可执行技能库；实验收益不能外推到生产 Agent、企业权限或一般程序性记忆。
- [Toolformer](https://arxiv.org/abs/2302.04761)（论文，2023；核验：2026-09-02）：研究模型学习何时及如何调用工具；不定义正式 Skill/SOP 的发布、授权或运行终态。

## 关联导航

[[K08-C05-章节导读|章节导读]] · [[K08-C05-N02-Procedure-Envelope身份Owner范围版本与前后置契约|下一页：Procedure Envelope]] · [[K08-C01-N02-四类记忆分类轴复合对象与认知类比|分类总模型]] · [[K08-领域地图]]
