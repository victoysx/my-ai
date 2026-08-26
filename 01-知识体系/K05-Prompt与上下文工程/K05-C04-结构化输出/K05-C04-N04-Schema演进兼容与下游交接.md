---
id: K05-C04-N04
title: Schema演进兼容与下游交接
type: knowledge
domain: K05-Prompt与上下文工程
topic: 结构化输出
level: advanced
status: reviewed
aliases: [Schema Evolution, 生产者消费者兼容]
tags: [schema/evolution, contracts/compatibility, integration/handoff]
created: 2026-08-25
updated: 2026-08-25
---
# Schema演进兼容与下游交接
## 一句话结论
Schema 变更要同时验证新旧生产者、消费者、存量数据和回放；新增字段/枚举也可能破坏严格消费者，默认值不得伪造未知事实。
## 前置知识
[[K05-C04-N01-Schema语法契约与业务语义]]、[[K04-C08-章节导读|接口演进]]、[[K04-C12-章节导读|双跑迁移]]。
## 解决的问题
团队认为“只新增可选字段”必然兼容，却遇到旧消费者拒绝额外字段、穷举枚举崩溃、默认值改变业务含义、旧事件无法按新 Schema 回放、并行版本互相覆盖。
## 准确定义与术语
生产者写实例，消费者解析/执行业务；backward compatibility 指新消费者读旧数据，forward 指旧消费者读新数据，full 两者兼具；transitive 覆盖所有历史版本。未知字段策略可拒绝/忽略/保留；枚举扩展是潜在破坏；upcaster 将旧实例显式迁移；默认值是缺失解释，不等于真实观测。
## 核心机制
Schema 带稳定 ID/dialect/版本；契约仓库记录兼容策略。变更前跑矩阵：Pold→Cold、Pnew→Cnew、Pold→Cnew、Pnew→Cold，并回放历史/拒绝/unknown fixture。采用 expand-migrate-contract：先让消费者容忍新版本，再双读/影子生产，回填和对账，最后停止旧写。未知枚举进入 `unknown_enum` 或拒绝，不默认为安全动作。下游交接包含实例、Schema 指纹、验证结果、业务证据、授权引用、action_id，而非裸 JSON。
## 最小可验证示例
**模拟教学**：v1 `reason enum[duplicate,damaged]`，v2 新增 `fraud_suspected` 和可选 `evidence_refs`。旧消费者若 exhaustive switch 应在契约测试失败；不得把新枚举映射为 `damaged`。只有双向矩阵、历史回放和回滚演练通过且 owner 批准才离开 `blocked_not_ready`。
## 方案权衡与适用边界
严格拒绝暴露不兼容但降低可用性；忽略字段提高 forward 兼容却可能丢重要语义；并行版本最清晰但运维成本高；upcaster 集中迁移逻辑却必须保持原始记录。Confluent 兼容术语可借鉴，但不同序列化格式/注册表规则不同。
## 常见失败与排查
新增枚举崩溃：查 exhaustive switch；默认值伪造事实：保留 unknown；旧数据回放失败：维护 upcaster 和原始版本；消费者静默忽略关键字段：契约断言业务效果；双写不一致：指定权威 writer 并对账；只测最新对最新：补全四象限与 transitive 历史。
## 验证清单
- [ ] Schema ID/dialect/version 与兼容策略明确。
- [ ] 新旧生产者/消费者四象限和历史回放通过。
- [ ] 未知字段、未知枚举、null/缺失、默认值行为显式。
- [ ] 迁移有权威 writer、对账、回退和停止旧写门禁。
- [ ] 交接带验证/授权/action 证据；未批准 `blocked_not_ready`。
## 项目映射
[[P0-项目地图]] 做兼容矩阵；[[P1-项目地图]] 建 Schema Registry/Upcaster；[[P2-项目地图]] 版本协商；[[P3-项目地图]] 回放退款事件；[[P4-项目地图]] 双跑、对账与退役。
## 高频面试追问
### 新增可选字段一定兼容吗？
**考察点**：消费者行为。**回答主线**：不一定，旧消费者可能拒绝额外字段或签名变化；以契约测试证明。**常见失分**：只看 Schema 理论。**项目追问**：怎样查真实消费者？
### 新增枚举如何安全上线？
**考察点**：开放世界。**回答主线**：先升级消费者处理 unknown，再生产新值；禁止映射为危险默认。**常见失分**：认为枚举只增不破坏。**项目追问**：旧移动端怎么办？
### 下游交接为何不能只给 JSON？
**考察点**：证据链。**回答主线**：还需 Schema/验证/业务证据/授权/action 标识，才能安全执行和审计。**常见失分**：把结构当终态。**项目追问**：指纹在哪里校验？
## 参考资料
- [JSON Schema—Dialect and vocabulary declaration](https://json-schema.org/understanding-json-schema/reference/schema)；访问日期：2026-08-25；事实摘要：官方建议用 `$schema` 声明所用 dialect，以便读者和工具识别语义。**外推边界**：声明 dialect 不自动提供跨服务兼容、迁移或业务默认值。
- [Confluent Schema Evolution and Compatibility](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html)；访问日期：2026-08-25；事实摘要：官方文档定义 backward/forward/full/transitive，并指出 JSON Schema/Protobuf 规则更细致。**外推边界**：是 Confluent Schema Registry 语境，不能直接代替本系统 JSON 消费者契约测试。
## 相关导航

面试题库：[[QB-K05-Prompt与上下文工程]]
[[K05-领域地图]] · [[K05-C04-章节导读]] · [[K05-C04-N03-失败分类修复重试与拒绝]] · [[K05-C05-章节导读]] · [[K04-C08-章节导读]] · [[面试导航]]
