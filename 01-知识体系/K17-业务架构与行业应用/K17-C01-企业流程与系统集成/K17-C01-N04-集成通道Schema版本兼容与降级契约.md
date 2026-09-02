---
id: K17-C01-N04
title: 集成通道Schema版本兼容与降级契约
type: knowledge
domain: K17-业务架构与行业应用
topic: 企业流程与系统集成
level: advanced
status: reviewed
aliases: [Agent系统集成合同, Integration Channel Contract]
tags: [integration/contract, integration/schema]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# API、事件、文件、UI 集成通道与 Schema/版本/兼容/降级契约

## 一句话结论

集成通道按业务语义、时效、可核验终态和变更控制选择；API、事件、文件和 UI 自动化都只是传输/交互方式，界面自动化暂时可用不等于稳定契约，`received/accepted` 也不等于业务终态。

## 前置知识

- [[K17-C01-N03-业务对象身份SoR版本状态与跨系统映射|业务对象映射]]。
- [[K04-领域地图|Agent 系统架构]]：接口、事件驱动和恢复的技术实现。

## 通道选择矩阵

| 通道 | 适合 | 必须固定 | 主要风险 |
|---|---|---|---|
| API | 实时查询/受控命令 | schema、鉴权、幂等、状态查询、版本 | 超时、语义与 HTTP 状态混淆 |
| 事件 | 异步事实传播 | source/id/type/time、顺序、重复、schema、消费语义 | received 不等于业务处理完成 |
| 文件 | 批量/遗留交换 | 快照时点、编码、manifest、校验和、原子交付、重跑 | 半文件、迟到、重复导入 |
| UI 自动化 | 无契约接口的临时桥接 | 页面/选择器版本、最终预览、检测、人工降级 | 改版、会话、隐藏状态、误点击 |

## 最小集成契约

```text
channel + operation/event + business_object
+ schema_version + producer/consumer + owner
+ auth_context + request/event/file identity
+ accepted/applied/verified semantics
+ timeout/retry/ordering/duplicate policy
+ compatibility/deprecation + fallback + stop
```

向后兼容不能只看字段能否解析，还要验证枚举、默认值、状态转换、权限和业务效果。UI 自动化是可撤回适配器，不应被包装成与正式 API 相同的稳定保证。

## 最小可验证示例

发票导入既有夜间 CSV 又有查询 API。文件携带 snapshot time、schema version、row count 和 checksum；导入返回 accepted 后继续查询批次的 applied/rejected/unknown。若 UI 选择器变更，停止写入并转人工，不能用模糊视觉定位继续提交。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| HTTP 2xx 当完成 | 下游对象不存在 | 查业务 receipt/SoR |
| 事件到达当处理 | 消费失败或迟到 | 查 consumer 与业务状态 |
| schema 能解析即兼容 | 枚举/默认语义变了 | 做消费者契约与状态回放 |
| UI 桥接永久化 | 页面改版频繁事故 | 检查 API 路线与停止阈值 |

## 验证清单

- [ ] 通道选择绑定业务语义和终态需求。
- [ ] schema、版本、owner、兼容和退役明确。
- [ ] accepted/applied/verified 与业务终态分离。
- [ ] 文件半交付、事件重复、API 超时和 UI 改版已演练。
- [ ] 降级不扩大权限或悄悄改变业务语义。

## P0–P4 与项目连接

- P0：用夹具验证四类通道的输入输出。
- P1：固定 schema、版本和终态查询契约。
- P2：做消费者契约、重复/迟到/改版测试。
- P3：运营兼容、弃用、降级和异常队列。
- P4：平台化通道适配器但保留业务语义 owner。

## 面试连接

关联：[[QB-K04-Agent系统架构#Q-K04-013：状态与消息 Schema 演进时如何兼容进行中的长任务？|Q-K04-013]] · [[QB-K17-业务架构与行业应用#Q-K17-006：办公自动化如何处理跨系统长事务和部门交接？|Q-K17-006]]

回答先比较通道语义，再给 schema、状态和降级证据。

## 参考资料

1. OpenAPI Initiative, [OpenAPI Specification 3.2.0](https://spec.openapis.org/oas/v3.2.0.html)，核验日期：2026-09-02，发布于 2025-09-19。**范围与外推边界**：标准描述 HTTP API，不保证实现符合描述或业务动作已经完成。
2. CNCF CloudEvents, [CloudEvents Specification](https://github.com/cloudevents/spec/tree/ce@v1.0.2)，核验日期：2026-09-02，稳定规范 v1.0.2。**范围与外推边界**：定义事件互操作格式，不定义生产者/消费者处理模型、顺序、业务终态或收益。

## 相关导航

上级：[[K17-C01-章节导读|企业流程与系统集成]]

前后：[[K17-C01-N03-业务对象身份SoR版本状态与跨系统映射]] · [[K17-C01-N05-主体委托权限批准职责分离与Payload绑定]]

相关：[[K04-领域地图]] · [[Wiki首页]]
