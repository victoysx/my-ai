---
id: K01-C01-N02
title: BPE、WordPiece 与 Unigram
type: knowledge
domain: K01-大模型原理
topic: Tokenization
level: advanced
status: reviewed
aliases:
  - 三类子词算法
  - Subword 模型目标
tags:
  - llm/tokenization/subword
  - algorithms/nlp/segmentation
  - engineering/modeling/vocabulary
created: 2026-08-28
updated: 2026-08-28
---

# BPE、WordPiece 与 Unigram

> [!abstract] 一句话结论
> BPE 按相邻符号合并规则构造词表，常见 WordPiece 编码用最长匹配但训练评分并无跨实现统一规范，Unigram 则对候选分词建立概率模型并以似然和剪枝选词表；三者的目标不能只用“都切子词”概括。

## 前置知识

- 已掌握 [[K01-C01-N01-Unicode字节字符与规范化|Unicode、规范化与文本坐标]]。
- 理解词表、token ID 和训练语料频次。
- 能阅读对数似然、动态规划和渐进复杂度。

## 本页解决什么问题

面对同一语料和词表预算，BPE、WordPiece、Unigram 到底优化什么？生产编码为何通常确定，而 subword regularization 却允许随机分词？

## 三类模型的准确定义

| 模型 | 词表学习核心 | 常见确定性编码 | 不应混淆 |
|---|---|---|---|
| BPE | 从基础符号出发，反复加入高优先级相邻 pair merge；NLP 版本常以语料 pair frequency 驱动。 | 按冻结 merge rank 应用可用合并。 | 它不是通过最大化 Unigram corpus likelihood 训练。 |
| WordPiece | 原始公开工作提出 word pieces；现代库通常保存词表并用 greedy longest-match-first 编码。 | 在词首/续接标记约束下取最长词表片段。 | “训练 pair score”在资料与实现间有差异，不能声称存在唯一标准公式。 |
| Unigram LM | 从较大候选 piece 集合出发，以分词边缘似然为目标估计 piece 概率，并按损失影响迭代剪枝。 | Viterbi 找最大概率分词。 | 随机采样是显式开启的 regularization，不是普通推理必然行为。 |

## 核心原理、目标与算法

### BPE：确定性的 merge rank

教学化训练过程：

```text
vocab = atomic_symbols(corpus)
repeat until target_size:
  counts = count_adjacent_pairs(corpus_segmentation)
  pair = argmax(counts, deterministic_tie_break)
  merge every non-overlapping occurrence of pair
  append pair to merge_ranks
```

如果当前片段为 `l o w </w>`，依次存在规则 `(l,o)`、`(lo,w)`，编码可得到 `low </w>`。真正产物必须同时冻结基础符号规则、预切分、merge 顺序和 tie-break。

- 朴素训练每轮重新扫描含 $M$ 个符号的语料、执行 $V$ 次扩词，最坏可写为 $O(VM)$；增量计数和优先队列可显著降低实际开销。
- 编码时若以 pair heap 维护候选 merge，长度为 $n$ 的预切分片段常见上界为 $O(n\log n)$；具体库可能用缓存或专门结构优化。
- 数据结构：`merge_pair -> rank` 哈希表、相邻链表或数组、候选 pair heap、词编码缓存。

### WordPiece：词表约束下的最长匹配

WordPiece 的早期动机是选择能改进训练数据语言模型似然的 piece；公开教程常用 `freq(ab)/(freq(a)freq(b))` 一类关联分数近似说明其与“只取最高 pair frequency”的 BPE 不同，但 trainer 的候选生成、评分和剪枝没有一个跨库统一的规范公式。因此，评审时应引用具体实现，不能把某个教程分数写成全部 WordPiece 的定义。

以常见 BERT 风格编码为例，词首与续接位置使用不同表面形式：

```text
encode_word(word):
  start = 0
  while start < len(word):
    choose longest vocab piece matching word[start:end]
    if start > 0, require continuation prefix such as "##"
    if none exists: return [UNK]
    emit piece; start = end
```

- 用朴素 substring 回退，长度 $n$ 的词最坏可达 $O(n^2)$ 次匹配工作。
- 用 trie 按 code point/byte 前进，可把扫描接近 $O(n)$，但 continuation 规则和规范化仍影响常数与结果。
- WordPiece 的原始训练细节和各开源复现并非一个完全统一的公共标准；应记录具体 trainer/库版本，而不是只记录“WordPiece”。

### Unigram：分词概率与动态规划

给定 piece 概率 $p(x)$，字符串 $X$ 的所有合法分词集合为 $S(X)$：

$$
P(X)=\sum_{s\in S(X)}\prod_{x\in s}p(x)
$$

训练以语料对数似然为中心，通过 EM 风格估计和候选剪枝逼近目标词表大小。确定性编码选择：

$$
s^*=\arg\max_{s\in S(X)}\sum_{x\in s}\log p(x)
$$

若最大 piece 长度为 $L$，使用前缀 trie 和动态规划，长度 $n$ 的单句 Viterbi 通常可表为 $O(nL)$，空间 $O(n)$；候选数约束可给出更细实现界。

### 确定编码与 subword regularization

- **确定编码事实**：同一规范化文本、同一模型文件、同一 deterministic 参数应输出同一 token 序列。
- **采样模式事实**：Unigram 可从 segmentation lattice 按概率采样；SentencePiece 还支持 BPE dropout。随机性必须由 `enable_sampling/nbest_size/alpha/seed` 等显式契约控制。
- **工程建议**：训练时可评估采样作为正则化，生产推理默认关闭，除非上层缓存、审计和回归都按随机协议设计。
- **证据边界**：Kudo 论文在其 NMT 设定报告收益，不等于任意 LLM 或 Agent 必然提升。

## 可复现输入输出例

这是一个不依赖第三方库的教学 BPE 例，规则顺序就是版本契约：

```python
pieces = ["l", "o", "w", "e", "r"]
merges = [("l", "o"), ("lo", "w"), ("e", "r")]

for left, right in merges:
    out, i = [], 0
    while i < len(pieces):
        if i + 1 < len(pieces) and (pieces[i], pieces[i + 1]) == (left, right):
            out.append(left + right); i += 2
        else:
            out.append(pieces[i]); i += 1
    pieces = out
print(pieces)
```

确定输出：

```text
['low', 'er']
```

若交换 merge rank，结果可能不同；这不是“模型随机”，而是 tokenizer 版本不同。只有显式采样才属于 subword regularization。

## 真实 Agent 场景

代码 Agent 的训练流水线为增强鲁棒性开启 Unigram sampling，在线服务却误复用了相同参数。相同工具 JSON 被切成不同 IDs，导致 prompt cache 命中率波动，审计回放也无法稳定复现。

处置链：

1. 分离 `train_encode` 与 `serve_encode` 接口。
2. 服务端断言 `sampling=false`；训练端记录 seed、alpha、nbest_size。
3. tokenizer 指纹包含 model file、normalizer、trainer 与 sampling 配置。
4. 对工具名、JSON 标点、路径和多语文本建立确定性重复编码测试。
5. subword sampling 的价值只用冻结下游任务对照实验判断。

## 工程接口与版本契约

```yaml
tokenizer_algorithm: unigram
model_sha256: "..."
normalizer_sha256: "..."
vocab_size: 32000
encode_mode: deterministic_viterbi
sampling:
  enabled: false
  nbest_size: 1
  alpha: null
trainer_version: sentencepiece-x.y.z
```

必须额外固定：预切分规则、未知字符策略、byte fallback、词首/词尾标记、最大 piece 长度、tie-break 和特殊 token 后处理。

## 边界与权衡

- 更大词表通常缩短序列，却扩大 embedding/softmax 参数并增加稀有 piece；净收益需绑定模型与流量。
- BPE frequency merge 倾向压缩高频片段，但“压缩更好”不能直接推出语义质量更高。
- greedy WordPiece 解码容易实现，不等于其训练目标就是 greedy。
- Unigram 有概率解释与 lattice，训练和编码实现更复杂。
- byte fallback 改善覆盖，不保证人类词边界、代码结构或跨语言公平。

## 失败诊断

| 症状 | 专属证据字段 | 定位步骤 | 修复门槛 |
|---|---|---|---|
| 同文多次编码不同 | sampling、seed、alpha、nbest_size | 重放同进程/跨进程 100 次 | 服务 deterministic 模式序列唯一 |
| 升级后 rare word 爆碎 | merge rank、piece score、UNK 路径 | 对比最长 piece 与回退链 | 冻结金样本 token 序列或批准迁移 |
| WordPiece 全词变 `[UNK]` | continuation prefix、max chars | 逐位置打印 longest match | 预期字符覆盖且超长策略显式 |
| Unigram 结果概率异常 | lattice、piece logprob、Viterbi path | 校验 DP 前驱与 log-space | 与参考实现路径/分数一致 |
| BPE 训练不可复现 | pair counts、tie-break、语料顺序 | 固定语料哈希重训对比 | merge 文件 hash 完全一致 |

## 指标与计算口径

- **生产编码确定率（比例）**：分子为同一输入重复 $R$ 次及跨两个进程均得到完全相同 ID 序列的样本数；eligible denominator 为严格解码成功且走生产 deterministic 配置的冻结样本数；排除仅训练采样接口但单列，分母为 0 记 `not_applicable`，固定 tokenizer 与运行库版本。
- **词表覆盖失败率（比例）**：分子为出现 `[UNK]` 或契约禁止 fallback 的样本数；eligible denominator 为到达子词模型且语言/字符集在声明支持范围内的样本数；损坏输入在 normalizer 层单列，不从分子静默移除，零分母记 `not_applicable`。
- **分词长度（非比例）**：eligible sample 为非空、严格解码并完成编码的文本；按语言/内容桶聚合 token 数 P50/P95 和 `tokens/UTF-8 KB`，单位 token/样本与 token/KB；固定语料、normalizer、模型与采样配置版本和时间窗口。

## 验证清单

- [ ] BPE merge rank 与 tie-break 被纳入指纹。
- [ ] WordPiece trainer 和 greedy continuation 规则具名，不用算法名替代版本。
- [ ] Unigram Viterbi 与 sampling 两条路径分开测试。
- [ ] 生产接口拒绝未知 sampling 参数。
- [ ] 性能比较同时报告序列长度、模型质量、成本与语言切片。

## P0—P4 项目映射

| 阶段 | 本页交付 |
|---|---|
| P0 概念验证 | 用 toy merges 重放确定性 BPE。 |
| P1 离线基线 | 同语料训练三种 tokenizer，记录完整配置与 gold 切分。 |
| P2 Agent 接入 | 对工具名、JSON、代码路径做确定编码契约。 |
| P3 安全上线 | 服务端禁用隐式 sampling，未知模型指纹 fail closed。 |
| P4 持续治理 | 监控 `[UNK]`、长度分布、语言切片与版本漂移。 |

## 面试追问

### 1. BPE、WordPiece、Unigram 的目标分别是什么？

- 回答主线：BPE pair merge；WordPiece 需区分 trainer 实现与 greedy encoding；Unigram 最大化分词边缘似然并剪枝。
- 失分点：声称三者只是同一算法的不同名字。

### 2. 为什么 Unigram 同一词可以有多个切法？

- 回答主线：合法 piece 构成 lattice；Viterbi 给确定最优路径，显式采样从多路径分布取样。
- 失分点：把普通推理描述为默认随机。

### 3. 如何选择词表大小？

- 回答主线：联合评估 token 长度、embedding 参数、稀有 piece、覆盖、多语切片和下游任务；没有脱离数据的最优值。
- 失分点：只看压缩率或照搬其他模型词表大小。

## 权威资料与证据边界

- [Sennrich et al. 2016：Neural Machine Translation of Rare Words with Subword Units](https://aclanthology.org/P16-1162/)（ACL Anthology，核验于 2026-08-28）：BPE 用于 NMT 子词的原始代表论文；其实验不能直接外推到当前 Agent。
- [Schuster & Nakajima 2012：Japanese and Korean Voice Search](https://research.google/pubs/japanese-and-korean-voice-search/)（Google Research/ICASSP，核验于 2026-08-28）：WordPiece 早期公开来源；不等于所有现代 trainer 具有同一实现细节。
- [Kudo 2018：Subword Regularization](https://aclanthology.org/P18-1007/)（ACL Anthology，核验于 2026-08-28）：给出 Unigram LM 与概率采样依据；论文中的 NMT 增益只属于其试验条件。
- [SentencePiece 官方仓库](https://github.com/google/sentencepiece)（核验于 2026-08-28）：核对 deterministic、Unigram sampling 与 BPE-dropout 接口；版本行为仍以部署产物为准。

## 关联导航

- 上级：[[K01-C01-章节导读|Tokenization 章节导读]]
- 上一页：[[K01-C01-N01-Unicode字节字符与规范化|Unicode、字节、字符与规范化]]
- 下一页：[[K01-C01-N03-词表Token-ID与特殊Token契约|词表、Token ID 与特殊 Token 契约]]
- 跨域：[[K13-领域地图|数据评测与实验]] · [[K15-领域地图|性能成本与可观测性]]
