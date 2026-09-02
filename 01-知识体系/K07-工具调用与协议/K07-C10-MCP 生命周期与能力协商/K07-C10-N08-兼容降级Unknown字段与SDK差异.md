---
id: K07-C10-N08
title: 兼容降级、Unknown 字段与 SDK 差异
type: knowledge
domain: K07-工具调用与协议
topic: MCP 生命周期与能力协商
level: advanced
status: reviewed
aliases:
  - MCP Compatibility Degradation
  - MCP SDK Difference
tags:
  - agent/mcp/compatibility
  - sdk/evolution
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 兼容降级、Unknown 字段与 SDK 差异

## 一句话结论

兼容降级必须由协议 revision、capability 和预注册等价语义驱动；Unknown 字段按 2025-11-25 具体 schema 的开放点保留/忽略，未知方法按 JSON-RPC 处理；SDK 类型、默认值和 helper 行为不是协议，尤其 Tasks 的 wire vocabulary 与运行时支持可能分离。

## 前置知识

- [[K07-C10-N02-协议版本选择与HTTP版本头|协议版本]]
- [[K07-C10-N03-双向Capabilities与条件能力矩阵|能力矩阵]]
- [[K07-C10-N05-原语发现分页缓存与变更刷新|发现与刷新]]

## 降级决策顺序

```text
pin negotiated revision
  → compile supported capabilities/sub-capabilities
  → identify requested semantic outcome
  → choose pre-registered equivalent path, if any
  → re-run policy / evidence requirements
  → otherwise expose unsupported, do not emulate silently
```

示例：无 `resources.subscribe` 时可退化为风险校准的 read/poll；无 listChanged 时可按本地策略刷新；无 sampling 则不能让 Server 借用模型，除非产品另有明确、同权限和同审计的非 MCP 路径。没有等价安全终态时拒绝比“尽量跑”正确。

## Unknown 的分类处理

| Unknown 类型 | 推荐行为 | 理由 |
|---|---|---|
| schema 明确开放对象中的额外字段（如若干 result、`_meta`） | 验证已知字段，保留或透传允许的 unknown，不让其驱动权限/路由 | 支持前向扩展且控制风险 |
| 未识别 capability/experimental namespace | 记录并不启用；只有显式适配器理解后使用 | 能力必须双方理解 |
| 未知 Request method | 返回 JSON-RPC `-32601 Method not found` | 请求需要明确响应 |
| 未知 Notification | 无响应，安全忽略并观测 | Notification 按定义无 Response |
| 已知字段类型/约束错误 | 拒绝，不用“unknown 宽容”掩盖 | 这是畸形消息而非扩展 |

不能宣称“所有 unknown 字段都必须忽略”：开放性取决于该 revision 的具体 schema。实现应使用 revision-pinned schema，并为 `_meta` 等开放扩展点设命名空间、大小和敏感信息策略。

## SDK 差异

- SDK 可能在默认 timeout、schema 校验、error 类型、transport helper、能力 helper 和实验功能上不同。
- 当前官方 TypeScript SDK 文档把 2025-11-25 家族称为 legacy era，并可同时服务后续 revision；这是 SDK 分类，不是 2025-11-25 规范术语。
- 官方 TypeScript SDK 路线图说明 2025-11-25 在相应版本实现，但当前 v2 对实验 Tasks 的运行时支持与 wire types 分离。不能因为类型存在就声明 tasks capability。
- 不同语言 SDK 的功能到达时间和 helper 抽象不同；互操作判定看 wire capture 和 capability，而不是 API 名是否相同。

## 兼容适配器合同

```yaml
source_revision: 2025-11-25
peer_capability_profile: frozen_hash
missing_feature: resources.subscribe
fallback: periodic_resources_read
semantic_equivalence: bounded_staleness_only
security_and_cost_delta: explicit
evidence: polling_trace_and_resource_revision
approval: policy_ref
thresholds: calibration_required
```

适配器必须公开不等价部分，例如 polling 只能给有界陈旧性，不能假装事件订阅；UI/Agent 决策需要看到能力缺口。

## 最小可验证场景

同一 Server 由两种 SDK Client 连接：一个会保留 unknown `_meta`，另一个严格类型化。注入开放扩展字段、错误类型字段、未知 Request/Notification、缺 listChanged/subscribe 和实验 Tasks 声明。预期均按 wire 规则收束，降级只发生在预注册路径；两 SDK 的内部异常类型可不同，但外部协议行为和业务证据一致。

## 工程契约

- parser/schema 固定到 session revision，不用 SDK 当前最新版 schema 解析所有连接。
- unknown 字段策略按字段/对象登记：reject、preserve、ignore、namespaced extension，不设全局万能开关。
- 兼容 fallback 记录缺失能力、语义差异、风险/成本和可观测证据。
- SDK adapter 把库异常归一为内部错误合同，但保留原 SDK/版本/原始安全摘要。
- capability 声明来自运行时真实 handler 和测试，不从 TypeScript/Python 类型推断。
- SDK 升级需跑冻结 wire corpus，禁止未审查的默认行为漂移。

## 边界与权衡

- C09 定义静态互操作架构；本页处理 revision/capability/SDK 演进适配。
- 2026 后续 revision 只用于说明 SDK 差异，不能倒灌为 2025-11-25 规范事实。
- 保留 unknown 提高前向兼容，却会增加资源/敏感数据风险；只在 schema 开放点有界处理。

## 常见失败与诊断

| 失败 | 根因 | 处置 |
|---|---|---|
| 类型存在就宣称 Tasks | wire/runtime 混淆 | runtime capability + handler test |
| 所有 unknown 一律拒绝 | 忽视开放 schema | field-level policy |
| 所有 unknown 一律接受 | 畸形/扩展混淆 | pinned validation |
| 无 subscribe 静默轮询却宣称实时 | 降级语义未披露 | bounded staleness |
| SDK 升级改变 wire 默认 | 未冻结 corpus | differential test |

## 指标与分母

- **安全降级成功率**：分子为主能力缺失时经预注册路径达到声明的降级语义且证据完整的 session 数；分母为能力缺失、策略允许且存在该 fallback 的 session 数。
- **SDK wire 偏差率**：分子为同 revision/capability case 下 SDK 发出或接受不符合冻结规范预期的 case 数；分母为跨 SDK differential case 数。
- **Unknown 误处理率**：分子为开放扩展被错误拒绝或畸形已知字段被错误接受的 case 数；分母为相应 unknown/畸形 corpus 数，分项报告。

## 验证清单

- [ ] 降级声明语义差异，不伪装完全等价。
- [ ] unknown 按具体 schema/字段处理。
- [ ] 未知 Request/Notification 行为分开。
- [ ] SDK API/类型/默认值不当协议事实。
- [ ] 2025-11-25 与后续 revision corpus 隔离。

## P0-P4 项目映射

- **P0：** unknown/畸形字段 parser corpus。
- **P1：** [[P1-05-测试与评测|Runtime 测试]]记录 capability fallback。
- **P2：** 两语言 SDK differential wire 回归。
- **P3：** 企业网关按 revision/SDK/能力设准入策略。
- **P4：** 协议升级灰度以冻结 corpus 和残余差异签字。

## 面试追问

### SDK 里有 Tasks 类型，是否代表支持 MCP Tasks？

不代表。类型可能只为 wire 兼容保留，运行时 handler/dispatcher 已移除或未实现；必须看该 session 是否声明具体 tasks capability、具体 request path/Tool 是否支持，并通过互操作测试验证。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Schema Reference 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/schema)（英文，核验：2026-09-02）：支撑具体对象开放字段、`_meta` 和方法 schema；不存在全局“全部 unknown 接受”规则。
- [MCP Lifecycle 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)（英文，核验：2026-09-02）：支撑 revision/capability 约束。
- [MCP TypeScript SDK Protocol Versions](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/docs/protocol-versions.md) 与 [Roadmap](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/ROADMAP.md)（英文，核验：2026-09-02）：支撑当前 SDK era/Tasks 实现差异；这些是 SDK 行为，不是 2025-11-25 core 规范。

## 关联导航

[[K07-C10-N07-Session丢失重连恢复与业务终态|上一页：重连与恢复]] · [[K07-C10-N09-生命周期故障注入互操作与发布门禁|下一页：发布门禁]] · [[K07-C10-章节导读|章节导读]] · [[K07-领域地图]]
