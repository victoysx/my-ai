---
id: K04-C01-N01
title: 单Agent循环与模块化单体
type: knowledge
domain: K04-Agent系统架构
topic: 架构模式
level: advanced
status: reviewed
aliases:
  - 单Agent架构
  - 模块化Agent单体
tags:
  - architecture/modular-monolith
  - agent/loop
  - reliability/control
created: 2026-08-24
updated: 2026-08-24
---

# 单Agent循环与模块化单体

## 一句话结论

多数 Agent 应从“单一控制循环 + 显式模块边界 + 外置权威状态 + 受控副作用”起步；只有当独立扩缩容、故障隔离、长时等待或组织所有权已有证据时，才值得拆成分布式或多 Agent 系统。

## 前置知识

- [[K03-C03-N02-Agent工作流Copilot与人工选择]]：先识别动态决策是否真实存在。
- [[K03-C08-N01-人工决策点与权限边界]]：模型能建议什么与系统能执行什么需要分开。
- [[K03-C09-N02-禁止用途动作与结果边界]]：高风险动作需要硬门禁。
- [[K04-C01-章节导读|架构模式]]：用控制权、状态、副作用、故障域和演进成本比较模式。

## 解决的问题

团队常把“多个能力”误解为“多个 Agent”：为检索、规划、写作分别创建对话角色，结果却共享一个聊天历史、一个进程、同一权限和同一失败命运。这样的拆分增加提示词与观测面，却没有增加可靠边界。

单 Agent 循环也容易走向另一极端：循环体里混合提示拼装、模型调用、工具执行、数据库更新、重试和最终答复，任何改动都会牵动全局。模块化单体保留单一控制面，同时把纯决策、状态转换和外部副作用分离，使其可测试、可替换、可迁移。

## 准确定义与术语

| 术语 | 准确定义 | 非例子 |
|---|---|---|
| 单 Agent 循环 | 一个明确控制器反复执行“观察—候选决策—校验—动作/回答—状态更新” | 任意 while 循环 |
| 模块化单体 | 同一部署/进程边界内，模块按契约和信息隐藏组织，可独立测试和替换 | 一个巨型 `agent.py` |
| 控制器 | 唯一决定本次运行下一状态的组件 | LLM 返回的自由文本 |
| 候选决策 | 模型提出、尚未授权执行的结构化意图 | 已发生的业务事实 |
| 权威状态 | 可恢复地记录任务阶段、版本、预算、动作结果和终态的系统记录 | 聊天消息拼接 |
| 工具适配器 | 将类型化动作映射到外部能力，并处理超时、错误和结果规范化 | 任意函数直接访问生产系统 |
| 动作账本 | 记录动作意图、授权、幂等键、提交尝试和外部结果 | 普通应用日志 |
| 故障域 | 一次失败可能同时影响的任务、资源和副作用范围 | 代码文件边界 |

## 核心机制

### 1. 保留一个明确控制面

```mermaid
sequenceDiagram
    participant U as 用户/触发器
    participant C as 控制器
    participant M as 模型适配器
    participant P as 策略门禁
    participant T as 工具适配器
    participant S as 状态与动作账本
    U->>C: start(task_id, input_ref)
    C->>S: load authoritative state
    C->>M: decide(observation, allowed_actions)
    M-->>C: candidate_decision
    C->>P: validate(candidate, policy, budget)
    alt 允许只读动作
        P-->>C: authorized_action
        C->>T: execute(action, idempotency_key)
        T-->>C: typed_result
        C->>S: append event + update state
    else 需要人工或禁止
        P-->>C: review_required / denied
        C->>S: persist wait/terminal reason
    end
```

模型只生成候选；控制器应用状态机、预算、授权和终止规则。这样模型更换不会改变“谁有权提交退款”这一系统事实。

### 2. 按变化原因拆模块

推荐的逻辑边界是：

- `context_builder`：从授权来源装配本步上下文；
- `model_gateway`：屏蔽模型协议、限流和输出解析；
- `decision_policy`：校验候选动作、风险和预算；
- `tool_registry`：声明工具 schema、权限和副作用类别；
- `tool_adapter`：执行外部调用并规范化结果；
- `state_repository`：条件更新权威状态；
- `action_ledger`：对账副作用；
- `termination_policy`：判断成功、失败、等待、取消与耗尽。

模块按“隐藏什么决定”划分，而不是按目录数量划分。Parnas 的信息隐藏思想可支持这一点，但其 1972 年论文不是 Agent 架构标准。

### 3. 把循环写成状态转换

> [!example] 教学伪代码，不是任何框架 API

```text
state = repository.load(run_id)
while state.phase not in TERMINAL:
    observation = build_observation(state)
    candidate = model.decide(observation, policy.allowed_actions(state))
    decision = policy.authorize(candidate, state)

    if decision.kind == "wait_human":
        state = transition(state, HUMAN_REVIEW_PENDING)
    elif decision.kind == "execute":
        intent = ledger.reserve(decision.action, state.action_key)
        result = tools.execute(intent)
        state = reconcile_and_transition(state, intent, result)
    else:
        state = transition(state, decision.terminal_reason)

    repository.compare_and_set(state.expected_version, state)
```

任何迭代都必须推进业务状态、产生明确等待原因或进入终态。检测不到进展时应退出/升级，不能无限“再思考一次”。

### 4. 区分内部推理与可持久事实

ReAct 原始论文研究交替生成推理轨迹与任务动作；它说明一种交互式提示/决策方法，不证明应保存完整思维链，也不提供生产授权、事务或恢复语义。系统应持久化结构化观察、候选动作、批准、工具结果和状态转换，而不是依赖不可验证的自然语言推理历史。

### 5. 用端口隔离副作用

只读搜索、缓存更新、发消息、提交退款的风险不同。工具注册项至少声明：

```yaml
# 模拟教学 Schema，不是框架 API
tool_name: refund.submit
effect_class: external_write
input_schema_version: refund-command/v1
required_authority: refund_approver
action_identity: stable_action_id
idempotency_key_source: business_action_key_plus_canonical_request_digest
result_states: [confirmed, rejected, result_unknown]
compensation: case_specific
decision_status: blocked_not_ready
```

同一 `task_id` 可合法包含退款、通知和补偿等多个动作，不能直接作为幂等键。delivery retry 复用稳定 `action_id/business_action_key` 与 canonical request digest；新的业务动作或补偿必须新建 action 并与原 action 建立关系。`blocked_not_ready` 表示权限、幂等、对账或批准未完成时不得发布写能力，不是运行时错误码标准。

### 6. 预留拆分缝而不提前分布式化

模块契约应避免共享可变全局对象，状态通过明确接口读写，工具输入输出可序列化并带版本。未来如果检索执行需要独立扩容，可把 `retrieval_executor` 拆出，而控制权和业务状态仍留在单体；这比一次性把所有模块变成服务更可控。

## 最小可验证示例

> [!example] 客服退款建议 Agent（模拟教学）
> 示例 ID、状态和任务均为模拟教学，不是生产记录；任何发布门槛与权限仍为 `blocked_not_ready`，直到有权角色批准。

```yaml
run_id: SIM-RUN-001
task_id: SIM-REFUND-001
phase: evidence_collection
state_version: 3
budget:
  model_steps_remaining: 2   # 模拟教学，不是建议生产阈值
allowed_actions:
  - policy.search
  - order.read
forbidden_actions:
  - refund.submit
last_progress:
  fact_added: order_delivery_status
terminal_reasons:
  - answer_ready
  - human_review_required
  - budget_exhausted
  - cancelled
```

验证流程：

1. 用固定模型桩返回 `order.read`，确认策略门禁允许并记录只读结果。
2. 模型桩返回 `refund.submit`，确认在工具适配器调用前被阻断。
3. 重放相同状态和模型桩，确认状态转换及动作键稳定。
4. 在工具返回后、状态提交前杀进程，确认重启后通过动作账本对账，不盲目重做。
5. 让模型连续返回无新增事实的搜索，确认以“无进展/预算耗尽”终止。

### 失败注入

- 让模型输出未知工具或畸形参数，验证解析失败不会落入默认执行。
- 让状态版本在并发更新后变化，验证比较并交换拒绝旧写入。
- 让工具超时但外部系统实际完成，验证进入 `result_unknown` 而非自动重试写操作。
- 让上下文构建器混入另一租户记录，验证来源/租户门禁在模型调用前拒绝。
- 让模型适配器持续失败，验证重试有上限并进入可解释终态。
- 删除一条模块依赖或更换模型桩，验证其他模块单元测试仍可独立运行。

## 方案权衡与适用边界

| 维度 | 模块化单体优势 | 边界/代价 |
|---|---|---|
| 一致性 | 单一事务和状态所有者更易理解 | 仍须处理外部副作用的不确定结果 |
| 调试 | 一条运行轨迹可本地重现 | 若只写进程日志，重启后仍不可恢复 |
| 部署 | 版本组合少，回滚简单 | 某模块高负载会共享资源 |
| 安全 | 工具门禁和权限集中 | 单进程被攻破可能暴露较大权限面 |
| 演进 | 先稳定契约再拆分 | 边界不清会退化为大泥球 |
| 团队 | 少量团队协作成本低 | 独立发布节奏和所有权难隔离 |

适合任务时长短到中等、控制逻辑仍由一个团队拥有、容量可共同扩缩、故障可接受共同恢复的场景。不适合必须跨长时间等待、监管隔离、独立部署/扩容、跨区域持续执行或多团队独立演进且已有证据的场景。

## 常见失败与排查

| 失败 | 可观测信号 | 排查与纠正 |
|---|---|---|
| 聊天记录兼任状态 | 无法回答动作是否已提交 | 建立状态表、事件与动作账本 |
| 模型直接调用工具 | 找不到批准/拒绝记录 | 在模型和适配器间加入策略门禁 |
| 循环无终止协议 | 步数增长但无新事实 | 记录进展度量、预算和退出原因 |
| 模块只按文件命名 | 修改模型导致工具逻辑破坏 | 按变化原因、端口和契约重划边界 |
| 所有错误自动重试 | 重复动作或重试风暴 | 分类永久/瞬时/结果未知，统一重试层 |
| 日志等同动作账本 | 日志有调用但外部结果不明 | 记录意图、幂等键、尝试、确认与对账 |
| 为“可扩展”提前拆服务 | 调试跨服务且无独立负载 | 回到模块化边界，用证据决定拆分 |
| 单体等同单线程 | 不必要地串行只读任务 | 在单一控制面内做受控并发与汇合 |

## 验证清单

- [ ] 下一步决策只有一个控制器，模型输出是候选而非事实。
- [ ] 状态可在进程重启后恢复，且不依赖聊天历史推断。
- [ ] 模型、上下文、策略、工具、状态和终止模块有明确契约。
- [ ] 外部写动作经过授权、动作账本、幂等与结果对账。
- [ ] 循环有进展度量、预算、取消、等待和终态原因。
- [ ] 并发写通过版本或条件更新拒绝丢失更新。
- [ ] `result_unknown` 不被误判为失败并盲目重试。
- [ ] 模块可以用模型桩、工具桩和状态桩独立测试。
- [ ] 拆分服务的理由包含负载、隔离或所有权证据。
- [ ] 示例被标为教学契约，未批准阈值为 `blocked_not_ready`。

## 项目映射

- [[P0-项目地图|P0 最小可用 Agent]]：以单控制器、只读工具、权威状态和明确终态完成第一个可恢复闭环。
- [[P1-项目地图|P1 工具调用 Agent]]：把工具 schema、授权、适配器和动作账本设为模块缝。
- [[P2-项目地图|P2 知识与检索 Agent]]：检索、重排、引用验证可模块化，不必先拆成独立 Agent。
- [[P3-项目地图|P3 业务场景系统]]：高风险写操作从循环中隔离到确定性门禁与人工批准。
- [[P4-项目地图|P4 平台与多 Agent]]：先证明模块契约，再把有独立故障/容量需求的模块拆为运行单元。

## 高频面试追问

1. **为什么生产 Agent 不建议一开始就做多 Agent？**
   - 先给结论：角色数量不是架构收益；多运行单元会增加消息一致性、追踪、权限、重试和部署成本。
   - 展开证据：如果仍共享状态、权限和故障域，多 Agent 只是在一个故障域里多次调用模型。
   - 应对落地：先做模块化单体；当独立负载、长等待、隔离或团队所有权有测量证据，再沿稳定端口拆分。
2. **单 Agent 循环如何避免无限循环？**
   - 回答框架：业务状态推进 + 预算 + 无进展/振荡检测 + 明确终态。
   - 不能只答“设置最大步数”；最大步数只是一道保险，不能解释何时成功或为何失败。
3. **模型工具调用已经返回结构化 JSON，为什么还需要控制器？**
   - JSON 解决解析，不解决授权、当前状态是否允许、并发版本、幂等、预算和外部结果对账。
   - 控制器将候选动作映射为受系统契约约束的状态转换。
4. **模块化单体如何支持未来拆服务？**
   - 让状态所有权明确、接口可序列化、无共享可变全局对象、错误与超时语义稳定；然后用流量和故障证据选择单条缝拆分。
5. **进程在工具成功后崩溃，重启该怎么做？**
   - 不能直接重试。加载动作意图和幂等键，查询/对账外部结果；只有能证明未执行或外部接口保证同键去重时才重发，否则进入人工处置。
6. **单体是不是不能并行？**
   - 不是。并行性与部署边界正交；单体可以并发只读调用，但必须有汇合、取消、资源上限和一致状态提交。

## 参考资料

1. David L. Parnas, [On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623), *Communications of the ACM*, 1972，访问日期：2026-08-24。支持按设计决定/信息隐藏而非处理步骤分解模块。**外推边界**：经典软件模块化论文，不讨论 LLM、工具授权或 Agent Runtime。
2. Shunyu Yao et al., [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629), ICLR 2023，访问日期：2026-08-24。支持在研究任务中交替生成推理轨迹和动作。**外推边界**：实验方法不提供生产持久化、权限、事务、隐私或可靠性保证，论文指标不能外推到业务系统。
3. Anthropic, [Building Effective AI Agents](https://www.anthropic.com/engineering/building-effective-agents), 访问日期：2026-08-24。其工程文章区分预定义代码路径的 workflow 与模型动态控制的 agent，并建议从简单方案开始。**外推边界**：厂商工程经验与术语，不是行业标准，也不决定本项目架构或性能。
4. Google, [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/), 访问日期：2026-08-24。支持限制重试、区分可重试错误、使用退避及测试过载失败模式。**外推边界**：面向大规模服务的 SRE 经验，不给出 Agent 循环的业务终态或本项目阈值。

## 相关导航

上级：[[K04-C01-章节导读|架构模式]]

前后：[[K03-C10-N04-停止扩展与组合反馈闭环]] · [[K04-C01-N02-工作流路由与规划执行模式]]

相关：[[K04-C02-N01-控制权决策点与状态所有权]] · [[K04-C03-N02-循环终止预算与静默判定]] · [[K04-C04-N03-工具派发回调与动作账本]] · [[面试导航]]
