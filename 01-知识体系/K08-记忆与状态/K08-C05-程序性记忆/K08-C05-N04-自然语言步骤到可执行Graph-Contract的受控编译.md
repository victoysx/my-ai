---
id: K08-C05-N04
title: 自然语言步骤到可执行 Graph 与 Contract 的受控编译
type: knowledge
domain: K08-记忆与状态
topic: 程序性记忆
level: advanced
status: reviewed
aliases:
  - Procedure Controlled Compilation
  - 程序图契约编译
tags:
  - agent/memory
  - memory/procedural
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 自然语言步骤到可执行 Graph 与 Contract 的受控编译

## 一句话结论

自然语言 procedure 只有经过类型化节点、显式控制流、数据合同、前后置、异常边和人工节点的受控编译与验证，才可能成为可执行图；无法确定或不应自动化的判断必须保留为人工/停止节点。

## 编译产物

```text
Procedure IR = {
  nodes: observe | decide | call | wait | approve | verify | compensate_ref | stop,
  edges: condition + priority + fallback,
  data_contracts: typed inputs/outputs,
  invariants: predicates checked before and after selected nodes,
  bindings: tool/version/capability refs,
  source_map: IR node -> procedure clause -> evidence refs
}
```

IR 是候选执行表示；runtime instance、权限决定和外部业务状态仍由各自权威系统管理。

## 受控编译步骤

1. 把目标、前置、后置和不变量与步骤正文分离。
2. 将“如果、否则、直到、同时、确认后”等控制词变成显式节点/边。
3. 为每个工具节点绑定不可变工具引用和输入/输出 Schema。
4. 把自由文本判断转换成可验证 predicate；不能转换的标 `human_judgment`。
5. 为失败、拒绝、partial、unknown、取消添加终态或交接边。
6. 静态检查不可达节点、无限环、未定义数据、无终态路径和越权 capability。
7. 生成 source map、编译诊断和 artifact hash，供离线/shadow 验证。

## 不可自动化部分

- 法律、医学、雇佣等需具名专业责任的裁决。
- 高风险业务的最终授权、职责分离或独立审批。
- 证据不足且错误代价高的语义判断。
- 依赖外部组织承诺、线下事实或无法观测状态的节点。
- 不能用确定性条件表达、且无可接受 abstain/handoff 的开放问题。

“让模型判断一下”不是自动化合同。若使用模型分类器，必须声明输入、输出枚举、证据、拒答、版本和错误路由，且不能承接硬授权。

## 最小可验证场景

把“确认客户身份后查询订单；若可退款则申请审批，否则解释原因”编译为图。测试缺身份、订单不存在、资格 unknown、审批拒绝、工具超时和成功六条路径；每条路径都必须到显式终态，且未审批路径无法到退款提交节点。

## 适用边界

- BPMN 等表示法可帮助建模，但图正确不代表工具实现、授权或业务目标正确。
- 本页不展开 [[K04-领域地图|K04]] runtime 的调度、checkpoint 和并发执行机制。
- 错误/重试/补偿细节引用 K07，不在编译器中发明新语义。
- 生成代码或 DSL 通过解析，只证明语法/结构，不证明业务语义。

## 常见失败与排查

- **省略异常边**：故障注入每个 call/wait；出现无终态悬挂即补显式边。
- **条件藏在 Prompt**：检查 IR 是否能在不读取 Prompt 散文时枚举分支。
- **审批节点被模型布尔值满足**：验证审批 receipt 的签发者、scope、版本和过期。
- **循环无预算**：要求 loop invariant、最大资源预算和 stop reason；数字需 contract/policy 或 `calibration_required`。
- **source map 丢失**：任何节点无法回指 clause/evidence 时不得发布。

## 指标与分母

- **路径终态覆盖率**：分子为有显式终态及 expected reason 的可达路径数；eligible denominator 为模型检查与测试共同发现的可达路径数。
- **未编译歧义率**：分子为保留自由文本、无 verifier/人工节点的条件数；eligible denominator 为全部 decision/guard 数。
- **source-map 完整率**：分子为可回指 procedure clause 和 evidence 的 IR 节点数；eligible denominator 为所有非框架节点数；阈值 `calibration_required`。

## 验证清单

- [ ] 节点、边、合同、不变量和 source map 可机器读取。
- [ ] partial/unknown/cancel/deny 都有显式去向。
- [ ] 不可自动化判断进入人工或停止节点。
- [ ] 编译通过没有被写成生产正确性证明。

## 项目与面试映射

- [[P1-05-项目总览|P1 Tool Runtime]]：把 procedure IR 作为运行输入而非聊天文本。
- [[P4-01-状态记忆与数据|P4]]：冻结 artifact、source map 与运行实例的引用关系。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-013：异步工具任务怎样定义提交、运行、取消和最终结果？|Q-K07-013]]、[[QB-K08-记忆与状态#Q-K08-007：长任务检查点怎样保存可恢复的一致性切面？|Q-K08-007]]。

## 权威资料与事实边界

- [OMG BPMN 2.0.2](https://www.omg.org/spec/BPMN/2.0.2)（formal，2014-01；核验：2026-09-02）：提供 process、event、gateway、activity 等建模语义与机器可读工件；不保证某张图业务正确或可安全执行。
- [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12)（发布：2022-06-16；核验：2026-09-02）：可验证 JSON 数据结构；业务 predicate、授权和外部终态需应用验证。
- [NIST SSDF 1.1](https://csrc.nist.gov/pubs/sp/800/218/final)（SP 800-218，2022-02；核验：2026-09-02）：建议把安全实践纳入软件生命周期；不定义 Agent procedure IR 或编译器阈值。

## 关联导航

[[K08-C05-N03-示范轨迹人工规范到Procedure候选的证据提取|上一页：候选证据]] · [[K08-C05-章节导读|章节导读]] · [[K08-C05-N05-权限副作用审批职责分离与Procedure不可越权边界|下一页：不可越权]] · [[K04-C04-章节导读|Agent Runtime]] · [[K08-领域地图]]
