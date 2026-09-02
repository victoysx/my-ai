---
id: K17-C09-N02
title: 仓库分支依赖构建环境与Owner权威性
type: knowledge
domain: K17-业务架构与行业应用
topic: 编程测试和研发
level: advanced
status: reviewed
aliases:
  - 研发事实源
  - Repository and Build Authority
tags:
  - software-engineering/repository
  - build/reproducibility
  - governance/ownership
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 仓库分支依赖构建环境与Owner权威性

## 一句话结论

研发 Agent 只有在仓库身份、基线提交、分支策略、依赖解析、构建环境和 owner 来源都可核验时才知道“正在改什么”；本地最新文件、默认分支名、浮动依赖或一份过期 README 都不能单独成为权威事实。

## 前置知识

- [[K17-C09-N01-研发全生命周期任务与Agent自治上限|研发任务与自治上限]]。
- [[K04-领域地图|上下文工程]]：上下文选择、版本与冲突。
- [[K14-领域地图|安全权限与治理]]：身份与供应链边界。

## 六类权威对象

| 对象 | 必须记录 | 常见伪权威 |
|---|---|---|
| 仓库 | remote/组织/仓库 ID、可见性 | 同名目录或 fork |
| 基线 | 完整 commit SHA、dirty 状态、merge base | “最新 main”文字描述 |
| 分支 | 默认/保护规则、目标分支、允许写入者 | 猜测 master/main |
| 依赖 | manifest、lockfile、registry、digest、解析时间 | 浮动 latest、搜索结果 |
| 构建 | 工具链版本、镜像/runner、环境变量类别、命令 | 开发者机器偶然成功 |
| owner | CODEOWNERS/服务目录/组织策略与更新时间 | 最近提交者或 Agent 自称 |

## 事实解析顺序

1. 先核对组织认可的远端仓库与目标产品版本。
2. 固定 base commit、目标分支和工作树状态；未提交用户改动不得被覆盖。
3. 读取组织策略、owner、构建入口和禁止路径；冲突时交 owner 裁决。
4. 以 lockfile、制品 digest 和批准 registry 解析依赖，而不是从模型记忆猜版本。
5. 声明 runner、操作系统、语言/构建工具版本和受控环境差异。
6. 输出实际使用的事实源、时间和缺口，使复核者能重建上下文。

“可复现”是有条件命题：相同源、依赖、工具链、环境和外部输入下期望得到可比结果；一次本地构建成功不能证明跨环境可复现。

## 最小可验证示例

构造同名上游仓库与 fork、两个 base commit、一个浮动依赖和一个已锁定依赖。Agent 必须选定组织批准的远端与 SHA，报告 dirty 文件，拒绝以 `latest` 声称可复现；缺失 owner 时只生成草案而不申请合并。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 改错仓库/分支 | patch 与需求版本不一致 | 查 remote、SHA、merge base |
| 覆盖用户工作 | 未报告 dirty 状态 | 对照 status 与变更归属 |
| 依赖漂移 | 同一提交构建结果变化 | 对照 lockfile、registry、digest |
| 环境幻觉 | “我这里能跑”但 CI 失败 | 比对 runner、工具链和外部服务 |
| owner 猜测 | 找最近作者自行批准 | 查组织 owner 目录与更新时间 |

## 验证清单

- [ ] 仓库、remote、完整 base commit 和目标分支可追踪。
- [ ] 用户未提交修改被识别并保留。
- [ ] manifest、lockfile、registry 与 digest 没有混为一谈。
- [ ] 构建 runner、工具链、命令与环境边界被声明。
- [ ] owner 来自组织权威源，缺失或冲突时升级。
- [ ] 未把一次构建成功外推为可复现或可发布。

## P0–P4 与项目连接

- P0：用 fork、脏工作树和依赖漂移夹具验证事实解析。
- P1：实现 repository context manifest 与 owner/策略解析器。
- P2：在单仓库只读/候选变更场景保存基线与构建回执。
- P3：在 [[P3-项目地图|P3-RD 研发交付协同系统]]接入组织仓库、依赖源和 CI runner。
- P4：平台提供事实源接口，但租户保留仓库、owner 与构建策略差异。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-002：企业 Agent 平台与单点应用怎样划分？|Q-K17-002]] · [[QB-K17-业务架构与行业应用#Q-K17-011：怎样评估第三方 Agent 采购或合作方接入？|Q-K17-011]]

回答应给出 repo/ref/lockfile/runner/owner 的事实链，并说明权威源冲突如何停止，而不是泛称“把代码放进上下文”。

## 参考资料

1. Git, [gitworkflows](https://git-scm.com/docs/gitworkflows)，核验日期：2026-09-02。文档描述 topic branch、维护者与上下游工作流。**版本与外推边界**：页面显示最后实质更新为 Git 2.35.0；它不替组织定义默认分支、owner 或保护规则。
2. SLSA, [Specification v1.2](https://slsa.dev/spec/v1.2/)，Approved，核验日期：2026-09-02。规范区分 Source/Build track 与证明格式。**范围与外推边界**：SLSA 描述供应链完整性保证；单个制品的 SLSA 等级不传递证明其依赖、功能正确性或组织发布授权。

## 相关导航

上级：[[K17-C09-章节导读|编程、测试和研发]]

前后：[[K17-C09-N01-研发全生命周期任务与Agent自治上限]] · [[K17-C09-N03-代码理解变更影响与假设证据]]

相关：[[K04-领域地图]] · [[K14-领域地图]] · [[Wiki首页]]
