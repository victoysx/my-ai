---
id: K07-C07-N03
title: Saga 编排、步骤语义与一致性目标
type: knowledge
domain: K07-工具调用与协议
topic: 事务、补偿和副作用
level: advanced
status: reviewed
aliases:
  - Saga Orchestration and Choreography
  - Saga 一致性
tags:
  - agent/tools/saga
  - distributed-systems/workflow
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Saga 编排、步骤语义与一致性目标

## 一句话结论

Saga 用一系列已提交的本地事务和显式恢复动作实现最终业务一致，而不是把它们伪装成一个 ACID 事务；编排式与协同式都必须持久化步骤事实、定义 pivot，并接受中间状态可见与补偿不完全的现实。

## 前置知识

- [[K07-C07-N01-事务边界提交点与持久状态|事务边界与提交点]]
- [[K07-C07-N02-副作用分类可逆性与不可逆动作|副作用分类]]
- [[K04-领域地图|Agent 运行时与状态机]]

## Saga 结构

```text
Saga = (workflow_id, ordered_or_dag_steps, pivot,
        completion_policy, compensation_plan,
        durable_state, consistency_goal)
```

步骤可分为：

- **Compensable**：已提交但存在语义补偿动作。
- **Pivot**：不可回头的业务转折；成功后不再以撤销前序为常规出口。
- **Retryable/forward-recovery**：pivot 后应通过可重复的前向动作达到最终一致。

分类是业务合同，不是看到 HTTP 方法名后自动推断。

## 编排与协同

| 方式 | 状态/决策位置 | 优势 | 主要风险 |
|---|---|---|---|
| Orchestration | 中央 orchestrator 持久化流程并下发命令 | 复杂流程可读、恢复路径集中 | 协调器复杂度与可用性要求高 |
| Choreography | 参与者发布/消费事件推进 | 服务解耦、无单一流程控制点 | 全局状态难看清、循环依赖、故障定位困难 |
| Hybrid | 核心业务由编排控制，局部通知协同 | 平衡可控性与扩展性 | 边界和责任容易模糊 |

Agent Runtime 不能仅靠模型在对话中“记住下一步”。复杂、有资金/库存/外部受众的流程优先显式编排；简单、低风险、参与者少的事件联动才适合纯协同。

## 一致性目标

每个 Saga 预注册可接受终态，而非只写“最终一致”：

```yaml
success_invariant: order=confirmed && payment=captured
compensated_invariant: order=cancelled && payment in [voided, refunded]
residual_effects_allowed: [refund_fee]
deadline_or_window: policy_ref
manual_terminal: needs_human
```

中间状态对其他服务可见，因此还要定义 semantic lock、状态标签、版本检查或业务限制，防止其他流程把“预订中”当成“已确认”。

## 步骤 DAG 与恢复顺序

补偿不一定严格逆序：若两个资源独立，可以并行；若某资源最敏感，可以优先恢复；若后继仍引用前序资源，则必须先停止/补偿后继。恢复计划来自依赖 DAG 与业务规则，不是简单 `reverse(steps)`。

每条边应说明：

- 前置终态和所需证据；
- 并发/版本条件；
- 失败后的 forward、compensate、pause 或 human 分支；
- 状态事件和责任服务。

## 最小可验证场景

订单 Agent 依次创建订单、占库存、冻结额度、确认出库。冻结额度是 pivot 前最后一个可释放动作；确认出库后不能假装回滚，只能继续配送、退货或人工处理。测试覆盖每个步骤失败和两个并发 Saga 争用同一库存。

## 工程契约

- Saga 定义版本、步骤 DAG、pivot、一致性 invariant 和允许残余效果。
- 每步由服务自己的本地事务提交，并产生可关联 receipt/event。
- Orchestrator/参与者用持久事件推进，重复事件不得越过版本/状态前置条件。
- 中间状态对其他业务查询可见时，必须公开语义而非伪装最终成功。
- 变更步骤顺序或补偿语义时，旧实例按原版本完成或执行明确迁移。

## 边界与权衡

- 本页定义跨系统业务流程与一致性目标；重试/幂等算法复用 C06，不在此重复。
- 补偿失败的状态机在 N04，可靠消息协同在 N05。
- 权限、凭证、沙箱和审计防护归 C08；这里仅保存业务责任和决策事实。
- Saga 换取自治和可用性，但引入中间可见、异常矩阵和运营成本；能在一个本地事务完成的操作不必强行 Saga 化。

## 常见失败与诊断

| 现象 | 首查 | 根因 | 处置 |
|---|---|---|---|
| 流程卡住却无人知道 | durable saga state | 纯事件无全局视图 | 增加可查询投影/协调者 |
| 两个 Saga 覆盖库存 | version/semantic lock | 无跨 Saga 隔离 | 条件写或业务锁 |
| pivot 后仍逆序撤销 | step classification | pivot 未显式 | 改为前向/人工恢复 |
| 新版本不能恢复旧实例 | saga_version | 原地改 DAG | 版本化执行定义 |

## 指标与分母

- **Saga 闭环率**：分子为到达 success、compensated 或具名人工终态且所有已提交步骤可对账的 Saga 数；分母为至少一个步骤越过提交点的 Saga 数；unknown/compensation_failed 留在分母。
- **中间状态违规读取率**：分子为其他流程把非最终状态当最终状态并产生副作用的事件数；分母为读取 in-progress/compensating 资源并继续写入的流程数；按 workflow 版本报告。

## 验证清单

- [ ] Saga 的 pivot 和可接受最终 invariant 明确。
- [ ] 编排/协同选择有复杂度与责任依据。
- [ ] 每步有本地提交证据，流程状态可重建。
- [ ] 中间状态的可见性和并发控制经过测试。
- [ ] 文档没有把 Saga 写成分布式 ACID 或 exactly-once。

## P0-P4 项目映射

- **P0：** 三步模拟订单绘制 commit/pivot/compensation DAG。
- **P1：** [[P1-05-契约与接口|Runtime 契约]]保存 saga_version、step_state 与 receipt。
- **P2：** 编排器注入任一步骤失败并验证 invariant。
- **P3：** 企业流程对旧 Saga 版本执行在途迁移或冻结。
- **P4：** 平台提供跨租户 Saga 状态查询、版本治理与恢复队列。

## 面试追问

### Saga 与分布式事务的本质区别是什么？

Saga 的每一步已经在本地提交，跨步骤靠事件、状态、补偿或前向恢复达到业务可接受终态；它通常没有跨服务 ACID 隔离，也不能隐去中间状态。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-006：跨系统部分成功怎样补偿并保留责任？|Q-K07-006]]。

## 权威资料与事实边界

- [Azure Saga distributed transactions pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga)（英文，核验：2026-09-02）：定义本地事务序列、compensable/pivot/retryable 类型、编排/协同与跨 Saga 数据异常。
- [AWS Saga orchestration pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html)（英文，核验：2026-09-02）：描述中央协调器维护数据完整性的模式及适用边界；实现示例不是通用协议。
- [Azure Minimize Coordination](https://learn.microsoft.com/en-us/azure/architecture/guide/design-principles/minimize-coordination)（英文，核验：2026-09-02）：说明分布式强协调成本与最终一致设计原则。

## 关联导航

[[K07-C07-N02-副作用分类可逆性与不可逆动作|上一页：副作用分类]] · [[K07-C07-N04-补偿语义失败状态机与人工恢复|下一页：补偿失败]] · [[K07-C07-章节导读]] · [[K07-领域地图]] · [[Wiki首页]]
