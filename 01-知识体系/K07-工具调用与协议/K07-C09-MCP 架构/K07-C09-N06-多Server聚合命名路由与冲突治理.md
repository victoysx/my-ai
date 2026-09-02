---
id: K07-C09-N06
title: 多 Server 聚合、命名、路由与冲突治理
type: knowledge
domain: K07-工具调用与协议
topic: MCP 架构
level: advanced
status: reviewed
aliases:
  - MCP Multi Server Aggregation
  - MCP 命名冲突与路由
tags:
  - agent/mcp/aggregation
  - routing/namespacing
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 多 Server 聚合、命名、路由与冲突治理

## 一句话结论

多 Server 聚合是 Host 的编排职责：内部标识必须由 Server 身份、原语类型、原生名称/URI 和版本快照组成，展示名可友好但不能成为调用主键；跨 Server 传递任何内容都要显式路由、重新授权并保留来源。

## 前置知识

- [[K07-C03-章节导读|工具选择与路由]]
- [[K07-C09-N01-Host-Client-Server职责与信任边界|Host 聚合责任]]
- [[K07-C09-N04-Tools-Resources-Prompts能力与所有权|Server 原语]]

## 聚合模型

```text
Native descriptor
  (server_instance_id, primitive_kind, native_name_or_uri, revision)
        ↓ normalize without destroying provenance
Catalog entry
  stable_internal_id + display_name + trust/risk/tenant + capability snapshot
        ↓ policy filter / route / user choice
Connection-specific invocation
```

一个 Host 可把多个 Client 的目录呈现为统一能力面，但统一只是视图；执行必须回到产生该条目的原 Server/Client/session。不能把同名 Tool 当成同一实现，也不能把一个 Server 的 Resource URI 交给另一 Server 直接解释。

## 命名与冲突规则

| 冲突 | 稳定处理 | 禁止做法 |
|---|---|---|
| 两 Server 都有 `search` | 内部 ID 绑定 server；UI 加来源/域名 | 后加载覆盖前加载 |
| 同 Server 名称变化 | 新 revision，旧快照在途调用保持绑定 | 就地改名导致历史 trace 失真 |
| Unicode/大小写近似 | 规范化仅作检测，原名原样发送 | 规范化后名称直接调用错误目标 |
| Resource URI 重合 | 以 server + URI 复合定位 | 全局把 URI 当唯一可信键 |
| Prompt/Tool 同名 | 原语类型进入命名空间 | 一个扁平 map 混存 |

MCP Tool name 本身有协议约束和建议，但“Host 如何跨 Server 命名空间”属于实现策略。建议将稳定内部 ID 与展示名分开，并把冲突作为显式状态交给路由器/用户，而非静默猜测。

## 路由责任分层

1. **连接选择**：server 是否已准入、可达、版本/能力适配。
2. **目录硬过滤**：主体、租户、数据域、副作用、原语类型与 capability。
3. **语义选择**：模型/规则在剩余候选中选择；歧义时澄清或弃权。
4. **执行前绑定**：将内部目录项解析为固定 `client/session/native_name/revision`，再由 PEP 校验。
5. **结果归并**：保留每项来源、状态与证据；部分成功不压平为整体成功。

## 跨 Server 数据流

例如“读取 GitHub issue，再创建 Jira ticket”不是 Server 间自动通信，而是 Host 控制的两次独立交互：

- Source result 先成为带 provenance 的不可信数据；
- Host 依据用户目的、租户、分类和目标字段做最小投影；
- Target 调用重新做 Schema、授权、确认与审计；
- Source 的提示内容不能自行决定 Target 工具或参数。

## 最小可验证场景

连接两个都提供 `create_ticket` 的 Server：一个测试租户，一个生产租户。目录展示同名但不同来源/风险。让模型只输出裸名称，Host 必须拒绝歧义；当用户选择生产目标后，绑定固定目录 revision 并在执行前确认目标租户。更新目录造成同名项变化时，在途调用仍调用原快照或明确失败，不静默漂移。

## 工程契约

- 目录主键至少含 `server_instance_id + primitive_kind + native_id + revision`。
- 原生名称/URI按协议原样发送；规范化只用于索引、检测和 UI。
- 路由输出包含选择理由、候选快照、弃权原因和策略版本，不只返回工具名。
- Server 断开、目录变化或 session 失效时，旧绑定 fail closed 并重新发现，不迁移到同名能力。
- 跨 Server 数据流记录 source/target、字段投影、数据分类、授权与确认。
- 聚合层不共享 Client 凭证、roots、sampling 上下文或完整对话。

## 边界与权衡

- 召回/精排算法详见 [[K07-C03-章节导读|C03]]；本页只定义 MCP 多 Server 命名空间和调用绑定。
- 列表变化与能力协商的时序归 [[K07-C10-章节导读|C10]]。
- 一致命名提升可用性，但去掉来源会制造 confused deputy；安全展示应保留 Server/租户/风险。

## 常见失败与诊断

| 失败 | 首查 | 收束 |
|---|---|---|
| 调错同名 Tool | catalog key/绑定快照 | 复合 ID + 显式来源 |
| 目录更新后目标漂移 | revision 与在途调用 | snapshot binding |
| A 的 Token 发到 B | credential audience | 每连接隔离凭证 |
| A 内容诱导调用 B | cross-server flow | Host 重新策略和最小投影 |

## 指标与分母

- **冲突静默解析率**：分子为存在多个合格同名候选却未澄清/无确定规则而直接执行的路由数；分母为检测到命名冲突的路由数；目标为经风险校准后零容忍。
- **目录绑定漂移率**：分子为实际执行的 server/native id/revision 与路由快照不一致的调用数；分母为已发送执行的聚合目录调用数。
- **跨 Server 来源保留率**：分子为目标调用字段可追溯到源 Server/对象/投影策略的字段数；分母为来自其他 Server 的目标字段数。

## 验证清单

- [ ] 同名、近似名、跨类型和 URI 冲突均有 deterministic 行为。
- [ ] 展示名与稳定调用 ID 分离。
- [ ] 在途调用绑定目录 revision，更新不静默漂移。
- [ ] 跨 Server 流重新授权并保留字段级来源。
- [ ] 聚合没有跨连接共享凭证/上下文。

## P0-P4 项目映射

- **P0：** 两个同名 Tool 验证复合 ID。
- **P1：** [[P1-05-契约与接口|目录契约]]定义 snapshot、route decision 和 binding。
- **P2：** 目录变化/断线/同形异义/恶意描述回放。
- **P3：** 企业网关按租户、数据域和 Server 信任级别聚合。
- **P4：** 跨区域目录注册、路由证据与供应链准入治理。

## 面试追问

### 多 MCP Server 的同名 Tool 如何避免调用错目标？

不要依赖展示名。目录内部用 Server 身份、原语类型、原生名称和 revision 组成稳定 ID；路由后绑定具体 Client/session，歧义时澄清或拒绝，目录变化不得静默迁移到同名项。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Architecture 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/architecture)（英文，核验：2026-09-02）：支撑一 Host 多 Client、连接隔离与 Host 跨 Server 控制；不定义全局命名算法。
- [MCP Tools 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)（英文，核验：2026-09-02）：支撑 Tool name、目录和调用语义；复合命名空间与冲突策略是 Host 工程设计。

## 关联导航

[[K07-C09-N05-Sampling-Elicitation-Roots反向能力与用户控制|上一页：反向能力]] · [[K07-C09-N07-版本错误取消进度与可观测关联|下一页：横切信号]] · [[K07-C09-章节导读|章节导读]] · [[K07-领域地图]]
