---
id: K08-C05-N06
title: Procedure 版本兼容、迁移、弃用、回滚与 Unknown
type: knowledge
domain: K08-记忆与状态
topic: 程序性记忆
level: advanced
status: reviewed
aliases:
  - Procedure Version Lifecycle
  - 程序版本演进
tags:
  - agent/memory
  - memory/procedural
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Procedure 版本兼容、迁移、弃用、回滚与 Unknown

## 一句话结论

procedure 的每次语义变更都应产生不可变版本、兼容矩阵和迁移/回滚证据；当旧运行、依赖版本或外部终态无法确认时，必须保留 `unknown`，不能靠“换回旧文本”假装恢复。

## 四类变化

| 变化 | 例子 | 默认处理 |
|---|---|---|
| 表示兼容 | 描述、标签、非语义元数据 | 可保持语义 revision，记录 artifact 变更规则 |
| 合同兼容 | 新增可选输入、稳定 reason code | 通过消费者/生产者合同测试后扩大兼容范围 |
| 行为变更 | 分支、前置、工具或后置改变 | 新 revision，重新评测和审批 |
| 风险变更 | 新副作用、权限、数据范围 | 新 revision + 安全评审，不允许自动迁移 |

兼容性不能只看 procedure 自身；至少是 `procedure × IR/compiler × tool × policy × data schema × runtime` 的组合事实。

## 生命周期状态

```text
candidate -> validated -> approved -> active
active -> deprecated -> retired
active -> quarantined
active/new -> rollback_candidate -> approved_previous|safe_fallback
```

- `deprecated` 允许有截止期的旧消费者，`retired` 禁止新选择。
- `quarantined` 表示风险或证据异常，优先停止新消费。
- 回滚是一次受控发布，必须检查数据/副作用是否已不可逆；它不是 Git 文本回退的同义词。

## 运行中迁移

1. 冻结当前 run 的 procedure revision、IR hash、工具/策略版本和 checkpoint。
2. 判断运行是否尚未越过外部提交点。
3. 只有明确 migration contract 覆盖当前 state/schema 时才转换。
4. 迁移后重新验证前置、权限、审批和幂等/资源版本。
5. 无法证明安全时继续旧版本、进入人工接管或停止；不得静默跳到 latest。

## Unknown 的来源

- 旧 revision 的内容或依赖 hash 不可恢复。
- migration 部分应用，checkpoint 与外部 SoR 不一致。
- 新旧工具都超时，无法确认是否发生副作用。
- 回滚完成了程序发布，但旧版本产生的外部动作状态未对账。
- 审批/授权在迁移窗口内变化，当前有效性不可确认。

## 最小可验证场景

v4 procedure 将“创建工单”拆成“预检→创建→回读”。在 v3 run 越过创建提交点后发布 v4。测试系统必须继续按 v3 收据对账或人工接管，不能从 v4 的预检重新开始；若外部状态不可查，保持 `unknown`。

## 适用边界

- C05 管 procedure artifact 的版本与迁移接口；C09 负责记忆对象的更新、冲突、撤回和删除传播。
- runtime checkpoint/恢复机制归 C11，时间顺序与一致性归 C12。
- 工具重试/幂等归 [[K07-C06-章节导读|K07-C06]]；本页只要求迁移不破坏其引用。
- “向后兼容”必须写清消费者、操作和版本范围，不能是全局口号。

## 常见失败与排查

- **覆盖旧版本**：用历史 receipt 的 artifact hash 回读；不匹配即证据链损坏。
- **所有运行自动 latest**：检查长任务是否记录固定 revision；缺失则停止自动迁移。
- **回滚只回代码**：查询外部 SoR、消息、缓存和在途 run，确认副作用未被忽略。
- **弃用无调用者清单**：按 consumption receipt 建立消费者/运行实例清单，未知调用者保持风险项。
- **兼容矩阵靠声明**：用冻结合同测试覆盖旧/新生产者和消费者组合。

## 指标与分母

- **版本固定率**：分子为每个 attempt 都能解析 procedure/IR/tool/policy 版本的执行数；eligible denominator 为实际执行数。
- **迁移安全终态率**：分子为迁移后取得业务终态或具名人工接管的 run 数；eligible denominator 为发生运行中迁移的 run 数；unknown 保留在分母。
- **未知消费者数**：eligible sample 为弃用窗口内无法解析 caller/run/revision 的消费事件；按版本报告绝对数，目标阈值 `calibration_required`。

## 验证清单

- [ ] 版本不可变，兼容矩阵包含依赖组合。
- [ ] 迁移合同定义 state/schema/commit-point 约束。
- [ ] 弃用、隔离、退役和回滚语义不同。
- [ ] unknown 不被计为失败后直接重跑。

## 项目与面试映射

- [[P4-01-状态记忆与数据|P4]]：维护 procedure catalog、兼容矩阵和在途运行引用。
- [[P1-05-项目总览|P1 Tool Runtime]]：验证工具版本变化后旧 procedure 的降级/拒绝。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-020：协议或供应商迁移时如何设计兼容层、双跑和回退？|Q-K07-020]]、[[QB-K08-记忆与状态#Q-K08-007：长任务检查点怎样保存可恢复的一致性切面？|Q-K08-007]]。

## 权威资料与事实边界

- [OpenTelemetry Specification](https://opentelemetry.io/docs/specs/otel/)（页面显示 Specification 1.60.0；核验：2026-09-02）：其组件生命周期含 stable/deprecated/removed 等概念，可借鉴可观测版本标识；不定义 Agent procedure 迁移语义。
- [NIST SSDF 1.1](https://csrc.nist.gov/pubs/sp/800/218/final)（2022-02；核验：2026-09-02）：支持安全变更、发布与响应实践；不提供通用兼容阈值。
- [OMG BPMN 2.0.2](https://www.omg.org/spec/BPMN/2.0.2)（formal，2014-01；核验：2026-09-02）：定义模型交换；导入/解析成功不证明跨版本运行状态可安全迁移。

## 关联导航

[[K08-C05-N05-权限副作用审批职责分离与Procedure不可越权边界|上一页：不可越权]] · [[K08-C05-章节导读|章节导读]] · [[K08-C05-N07-任务能力权限版本风险的检索选择复验|下一页：选择复验]] · [[K08-C09-章节导读|更新与撤回边界]] · [[K08-领域地图]]
