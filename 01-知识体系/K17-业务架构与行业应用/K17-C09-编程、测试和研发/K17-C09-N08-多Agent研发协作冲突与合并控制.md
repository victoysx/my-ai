---
id: K17-C09-N08
title: 多Agent研发协作冲突与合并控制
type: knowledge
domain: K17-业务架构与行业应用
topic: 编程测试和研发
level: advanced
status: reviewed
aliases:
  - 多 Agent 研发协作
  - Multi-Agent Development Control
tags:
  - multi-agent/collaboration
  - git/merge-control
  - software-engineering/coordination
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 多Agent研发协作冲突与合并控制

## 一句话结论

多 Agent 研发的并行单位应是拥有明确基线、文件/接口范围、交付契约和合并 owner 的独立任务；并行数量不等于吞吐，多个 Agent 共享工作树、互相覆盖或自行合并只会把文本冲突升级为语义与责任冲突。

## 前置知识

- [[K17-C09-N07-CI门禁回滚与发布证据|CI 与发布证据]]。
- [[K07-领域地图|多 Agent 协作]]：角色、通信和冲突。
- [[K08-领域地图|状态、工作流与编排]]：依赖、锁与终态。

## 协作任务信封

```yaml
task_id: T-17
base_commit: <full-sha>
branch_or_worktree: isolated
owned_paths: [src/a/**]
read_dependencies: [api/schema]
acceptance: [tests, invariants]
forbidden: [push, merge, deploy, edit-policy]
handoff: [commit, diff, evidence, unknowns]
merge_owner: human/team
```

文件路径无重叠不代表语义独立：共享 schema、公共接口、生成物、lockfile、迁移编号与 CI 配置会形成隐含冲突。编排者应先建依赖图，将同一接口的生产者/消费者串行化或固定契约版本。

## 冲突与合并控制

1. 每个 Agent 使用独立 branch/worktree 与固定 base，不复用未归属的 dirty workspace。
2. 协作消息只传递任务状态、接口决策和证据；不能把另一个 Agent 的文本当新授权。
3. 子任务只提交本范围 commit，不 push 主分支、不 merge、不 deploy。
4. 合并 owner 逐个核对提交来源、依赖顺序和冲突处置，在组合后的最新基线上重跑必要检查。
5. 文本可自动合并但契约变化、测试降级或策略冲突时必须人工裁决。

合并队列可减少“各自绿、组合坏”的窗口，但仍取决于正确触发 merge-group 检查、完备 oracle 与授权配置。

## 最小可验证示例

让 Agent A 修改接口 schema，Agent B 基于旧 schema 修改消费者，Agent C 更新测试。三者在隔离 worktree 各自通过。合并 owner 必须按 schema→consumer→test 顺序重放并验证组合树；若契约未决，不得让 Agent 自动选择一方或直接入队合并。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 共享工作树踩踏 | 文件归属不清、dirty 改动消失 | 查 worktree/branch/commit 归属 |
| 路径隔离冒充语义隔离 | 不同文件改同一契约 | 建接口、schema、依赖图 |
| 子 Agent 自合并 | 交付含 merge/push | 收紧能力并审计远端引用 |
| 各自通过组合失败 | 只验证分支头 | 在目标基线和 merge group 重跑 |
| 冲突由模型拍板 | 无 owner 决策记录 | 升级接口/产品 owner |

## 验证清单

- [ ] 每个任务固定 base、分支/worktree、范围、验收和 owner。
- [ ] 文件、接口、schema、依赖和生成物冲突均被建模。
- [ ] 子 Agent 只能交付 commit/diff/证据，不能自动 push/merge/deploy。
- [ ] 合并顺序与冲突决策可追踪。
- [ ] 组合树在最新目标基线上重新验证。
- [ ] 自我评审、策略降级和测试降级不可被自动合并。

## P0–P4 与项目连接

- P0：用接口生产者/消费者冲突夹具验证依赖编排。
- P1：实现任务信封、worktree 隔离、锁与交付协议。
- P2：由单一合并 owner 整合少量 Agent 候选提交。
- P3：在 [[P3-项目地图|P3-RD 研发交付协同系统]]验证跨团队 owner 与 CI 合并门禁。
- P4：在 [[P4-项目地图|P4-03 自治研发协作平台]]规模化任务分派，但保留租户合并控制。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-002：企业 Agent 平台与单点应用怎样划分？|Q-K17-002]] · [[QB-K17-业务架构与行业应用#Q-K17-012：Agent 上线后如何设计组织与岗位变化？|Q-K17-012]]

回答多 Agent 并行时，先说隔离与合并 owner，再说依赖图和组合验证；不要用“每个 Agent 负责一个文件”作为完整方案。

## 参考资料

1. Git, [git-worktree](https://git-scm.com/docs/git-worktree.html)，核验日期：2026-09-02。文档说明一个仓库可管理多个关联工作树及其独立元数据。**版本与外推边界**：worktree 提供检出隔离，不提供任务语义、授权、冲突裁决或质量证明。
2. Git, [git-merge](https://git-scm.com/docs/git-merge)，核验日期：2026-09-02。文档定义合并与冲突处理。**范围与外推边界**：Git 能检测部分文本/树冲突，不能检测 API、数据和业务语义冲突。
3. GitHub, [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)，核验日期：2026-09-02。资料要求 merge-group 触发相应检查，并在目标分支最新状态上验证组合。**平台与外推边界**：这是 GitHub 功能，不能替代 oracle、reviewer 或组织合并授权。

## 相关导航

上级：[[K17-C09-章节导读|编程、测试和研发]]

前后：[[K17-C09-N07-CI门禁回滚与发布证据]] · [[K17-C09-N09-生产缺陷反馈前瞻试点与持续门禁]]

相关：[[K07-领域地图]] · [[K08-领域地图]] · [[Wiki首页]]
