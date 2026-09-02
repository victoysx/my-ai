---
id: A-K15-010
title: 模型 Prompt 知识工具版本灰度与回滚
type: answer
question: Q-K15-010
question_id: Q-K15-010
answer_id: A-K15-010
domain: K15-工程化与生产运维
difficulty: E
frequency: B
frequency_confidence: medium
roles:
  - 平台
  - 评测
  - 应用开发
status: reviewed
aliases:
  - Agent多工件灰度与回滚
  - 模型Prompt知识工具发布单元
tags:
  - interview/answer
  - production/release
  - production/rollback
created: 2026-09-02
updated: 2026-09-02
---

# 模型 Prompt 知识工具版本灰度与回滚

## 对应问题

对应题卡 [[QB-K15-工程化与生产运维#Q-K15-010：模型、Prompt、知识与工具版本如何灰度并可回滚？|Q-K15-010]]。客服 Agent 同时变化模型、系统提示、知识索引和订单工具 Schema，离线均分提高但灰度退款误操作上升；要求覆盖多工件版本、兼容、在途任务、不可逆副作用与可核验恢复。

## 30 秒核心结论

发布单元是绑定 model、Prompt、knowledge/index、tool/schema、policy、runtime 与 eval manifest 的版本向量。兼容门通过后再影子或金丝雀；accepted、serving 与业务终态分开。回滚恢复可逆项，数据、记忆和副作用另行前滚、补偿或对账，unknown 不能算完成。

## 2 分钟结构化回答

第一，构造不可变 release manifest：`model/prompt/knowledge/index/tool/schema/policy/runtime/eval` 各自有版本、摘要、owner、依赖、兼容范围和回滚/前滚目标。每个 run 启动时绑定 manifest；禁止在同一在途任务中静默换版本。

第二，发布前跑供应者/消费者契约、Schema 前后兼容、索引与知识快照、策略和权限负例、确定性副作用测试及离线配对回归。兼容矩阵声明不等于迁移安全，必须让旧读新、新读旧、写入/回读、降级和恢复用真实 fixture 验证。

第三，按风险选择 shadow、双读、双写、金丝雀和租户/风险分群。shadow 默认禁写；双写需要唯一 owner、幂等、对账和退出条件；金丝雀逐级放量，每级绑定最短观察窗、样本资格、质量/安全/SLO/成本/unknown 硬门。没有现场基线的阈值为 `calibration_required`。

第四，回滚与前滚分开。代码、Prompt、路由可回滚；新 Schema、索引、记忆和已发生退款不一定可逆。先 stop 新流量，冻结在途任务，恢复兼容执行器，再按动作账本查询权威终态、补偿或人工接管。命令 accepted 只表示控制面受理，不能代表 serving healthy 或业务恢复。

## 完整原理解释

发布对象可写成 `R=(release_id,artifact_vector,compatibility_matrix,cohort,gate_policy,rollback_target,rollforward_plan,owners)`。仅记录 model 名称会失去 Prompt 摘要、知识/索引构建输入、tool/schema、策略和 runtime 的因果信息；仅回滚容器也无法恢复这些依赖。

状态至少分三层：控制面 `REQUESTED/ACCEPTED/REJECTED`；服务面 `DEPLOYING/SERVING/DEGRADED/NOT_SERVING`；业务面 `PENDING/SUCCEEDED/FAILED/UNKNOWN/COMPENSATED/REVIEW_REQUIRED`。`rollout accepted != serving healthy`，`rollback command accepted != rollback completed`，`serving healthy != refund correct`。关闭发布必须同时有探针、任务轨迹、外部终态和对账证据。

兼容矩阵以 producer/consumer/storage/action 四向验证：旧模型能否调用新 tool schema，新模型能否降级调用旧工具，旧 runtime 能否读取新状态，新旧索引/知识语义是否一致，策略版本是否允许相同主体和目的。expand-contract、双读/双写用于迁移窗口，但双写会放大副作用，必须通过幂等键、单一 authoritative owner、CAS/fencing 与回执约束。

回滚是把可逆技术组件恢复到已知版本；roll-forward 是用修复版本或迁移器使新状态收敛。数据删除、长期记忆、对外消息、支付/退款等不会随镜像回滚。超时只产生 unknown，先用 idempotency key、业务键和 receipt 查询/对账，确认失败后才能重试；补偿也可能 failed/unknown，需要独立状态和 owner。

## 决策框架

| 变更 | 首选验证/灰度 | 回退方式 | 特殊边界 |
|---|---|---|---|
| model/Prompt/policy | 离线配对、shadow、金丝雀 | 路由回旧 manifest | 输出变化仍要重验业务终态 |
| knowledge/index | 构建清单、双读、查询 diff | 切回旧快照或前滚重建 | 新写入与陈旧缓存需对账 |
| tool/schema | 消费者契约、兼容矩阵、沙箱负例 | 旧适配器或前滚迁移 | backward-compatible 声明不等于安全 |
| runtime/state | replay、在途任务兼容、故障注入 | 旧执行器或迁移新 run | 同一 run 不静默混版本 |
| 数据/记忆/副作用 | authoritative readback、动作账本 | 补偿/前滚/人工 | 不可简单技术回滚 |

任何跨租户、越权、严重副作用、迁移不可读、对账缺口都是 hard gate；平均质量提升不能抵消。

## 架构或算法展开

```yaml
release_manifest:
  release_id: immutable_ref
  artifacts:
    model: model_ref
    prompt: prompt_digest
    knowledge: corpus_snapshot
    index: index_build_ref
    tool: toolset_ref
    schema: schema_bundle_ref
    policy: policy_ref
    runtime: runtime_ref
    eval: eval_manifest_ref
  compatibility: matrix_ref
  owners: {release: owner_ref, data: owner_ref, effects: owner_ref}
  rollout: {cohorts: cohort_plan, gates: gate_policy_ref}
  recovery: {rollback: old_manifest, rollforward: migration_ref, reconcile: runbook_ref}
```

每级灰度流程为 `validate → assign_stably → observe_min_window → evaluate_hard_gates → promote|hold|halt`。质量回归率的分母是同一冻结 eligible task 中基线与候选均有可判结果的任务数；unknown、缺失和 zero denominator 单列。P95 使用同窗口、同 cohort、同版本的具名终态任务；单位成功成本以通过质量和安全门的业务成功任务为分母。所有门槛及最短观察窗无基线时为 `calibration_required`。

停止由 gate owner 触发并保存 `trigger/evidence/time/affected_cohort/command_receipt`；恢复只有在旧/新读取探针、权限负例、外部终态和副作用账本对齐后完成。指标延迟时先 hold，不因暂时无告警继续放量。

## 真实工程案例

[[P4-01-评测发布与门禁|企业 Agent 平台评测发布与门禁]] 是**仓库设计与测试材料**。可构造一个客服 release：新模型、Prompt、索引和退款 Schema 都在 manifest 中；先用故意缺字段/旧消费者 fixture 验证兼容，shadow 只读，金丝雀只覆盖具名低风险测试 cohort，高风险写动作仍需审批和权威回读。

故障注入让新工具已经 accepted 一笔退款、响应却超时。发布系统进入 `HALTED`，不把 timeout 当失败重试；按业务键查询外部终态，再决定保留、补偿或人工。E3 仍为 `NOT_RUN`，流量比例、窗口、错误门和恢复时长全部 `calibration_required`，不写成生产事实。

## 权衡与适用边界

- 更细版本向量利于归因和回退，却增加构建、存储和兼容矩阵成本。
- shadow 降低用户风险但无法验证真实写路径；双写更接近迁移，却扩大重复副作用和对账负担。
- 小 cohort 限制爆炸半径，但样本少、延迟指标慢；需要最短窗口与人工 hold。
- 回滚快于前滚，但只适合仍可读取旧格式且副作用可分离的组件；破坏性迁移常需 roll-forward。
- 本设计适合多工件 Agent 发布；法规批准、业务 owner 决策和不可逆动作责任不能交给自动发布器。

## 常见错误回答

1. **“把 Docker 镜像回滚即可。”** 模型、Prompt、索引、工具、策略和外部副作用未恢复。
2. **“Schema 标了 backward-compatible 就安全。”** 必须用旧/新消费者、真实状态和迁移回读验证。
3. **“kubectl 接受命令就回滚完成。”** 这只是控制面 receipt，仍需 serving 与业务终态证据。
4. **“离线均分上升即可放量。”** 平均分可掩盖退款误操作、权限和 cohort 退化。
5. **“超时后重试退款。”** timeout 是 unknown，先查询和对账。

## 面试官追问及应对

### 追问 1

**新工具字段旧模型不认识怎么办？** 采用 add-only 的 expand 阶段、显式默认/空值语义和版本化 adapter，跑旧模型→新 schema、新模型→旧 schema 的消费者契约；任何含义变化使用新 major version，不靠 Prompt 猜字段。

### 追问 2

**核心业务指标延迟一天才出现，怎样灰度？** 预注册代理硬门只用于及时止损，真实业务门未成熟前保持 hold/有限 cohort；延迟窗口完成后再决定放量。不能把“暂无坏消息”当通过。

### 追问 3

**部分退款后回滚怎么办？** 先停止新写、冻结在途 run；按 action ledger 和外部权威系统逐笔分类 succeeded/failed/unknown。已成功项不重复，unknown 查询，符合业务规则的才补偿；补偿失败/unknown 进入人工包和持续对账。

### 追问 4

**在途长任务何时迁移新版本？** 默认 pin 原 manifest；只有旧执行器不可维持且存在版本化迁移器、兼容验证、checkpoint 与可回退证据时，创建显式新 run。不得在同一 run 中途替换模型/工具制造不可解释轨迹。

## 如何连接个人项目经历

真实表达应指出本人负责 manifest、契约测试、灰度分群、门禁、动作账本或恢复演练中的哪一段，并展示版本哈希、失败 fixture、停止 receipt、外部 readback 和未解决风险。只有 P4-01 设计时应说“完成发布/回滚协议设计，未执行生产灰度”，不能虚构流量、事故或恢复时间。

## 关联知识与项目

- [[QB-K15-工程化与生产运维#Q-K15-010：模型、Prompt、知识与工具版本如何灰度并可回滚？|题卡 Q-K15-010]]：多工件发布和副作用约束。
- [[K15-C12-章节导读|灰度、版本和回滚]]：版本向量、兼容、在途任务与恢复。
- [[K04-C12-N04-双跑迁移回退与退出门禁|双跑迁移、回退与退出门禁]]：读写双轨、迁移和收敛边界。
- [[P4-01-评测发布与门禁]]：稳定项目设计页；仅作 manifest、gate 和故障注入材料。
- [[高频问答]]：本题的快速口述与跨层导航入口。

## 参考资料

1. Kubernetes，[Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)，滚动官方文档，核验日期：2026-09-02。用于 rollout、pause、status、revision 与 Deployment 回滚边界；官方文档明确回滚的是 Pod template 修订，不证明 Agent 数据、索引或业务副作用已恢复。
2. Google，[Site Reliability Engineering: Reliable Product Launches at Scale](https://sre.google/sre-book/reliable-product-launches/)，SRE Book（2016），核验日期：2026-09-02。用于发布检查、风险和跨团队责任；Google 实践不提供本项目 cohort、SLO 或自动门禁阈值。
3. Martin Fowler，[Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)，2017，核验日期：2026-09-02。用于 cohort、canary 和运行时分流模式；文章不是 Agent 副作用或数据迁移安全证明。
