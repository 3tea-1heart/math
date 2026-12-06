# OpenAI 数学研究手稿 · 阅读分叉

这是 [OpenAI 数学手稿库](https://github.com/openai/math) 的个人分叉。这里可按主题阅读开放问题的研究手稿，下载论文源文件，或用 Lean 核查已形式化的具体定理。手稿和证明材料来自上游；本分叉不另行发布原创论文，也不是 OpenAI 的最新版本。

[研究概览 PDF](overview.pdf) · [手稿目录](CONTENTS.md) · [形式化清单](lean/formalization.yaml) · [更新与撤回记录](history.md)

## 怎么找到一份手稿？

1. 在[研究概览](overview.pdf)挑一个学科或成果组，再到[手稿目录](CONTENTS.md)看标题、摘要和 PDF。一个成果组可能同时包含主结果、引理、推论或另一种证明，不应把同组的每篇手稿都当成独立主结果。
2. 在 [`preprints/`](preprints/) 找到该手稿的目录。阅读可直接打开 PDF；想重建时，使用该目录给出的源文件和独立构建说明，不必准备整个 Lean 项目。
3. 引用时使用该目录提供的 BibTeX 条目，并注明所读版本。若目录标有更正、替换或撤回，请同时读版本说明，不要把旧 PDF 当成当前论文。

## 仓库结构

| 位置 | 存放什么 |
| --- | --- |
| [`overview.pdf`](overview.pdf) 与 [`CONTENTS.md`](CONTENTS.md) | 概览按学科组织成果组，目录把成果组映射到具体手稿及摘要。 |
| [`preprints/`](preprints/) | 各手稿的 PDF、源文件及自己的构建、引用与修订说明。 |
| [`reasoning_traces/`](reasoning_traces/) | 部分题目的推理摘要，例如 [π 的无理性指数](reasoning_traces/irrationality-exponent-of-pi.pdf)、[Mahler 猜想](reasoning_traces/symmetric-and-general-mahler-conjectures.pdf)和[自由群因子同构问题](reasoning_traces/free-group-factor-isomorphism.pdf)。摘要不是完整证明。 |
| [`lean/formalization.yaml`](lean/formalization.yaml) 与 [`lean/OAI/`](lean/OAI/) | 清单把手稿和定理或核验配置关联起来；Lean 代码按学科组织。 |
| [`lean/ComparatorChallenges/`](lean/ComparatorChallenges/) | 独立核验配置，把待检验陈述与对应的解答模块连接起来。依赖和工具链由 [Lake 配置](lean/lakefile.lean)、[锁定文件](lean/lake-manifest.json)与 [Lean 版本文件](lean/lean-toolchain)记录。 |

## 如何核验 Lean 证明？

先在[形式化清单](lean/formalization.yaml)找到对应的手稿、定理与核验配置，再按 [Lean 指南](lean/README.md)只编译相关部分；整库很大，Linux 上还可能碰到内存映射数量限制。以仓库自带的准黎曼假设相关配置为例，安装 `comparator`、`landrun`、`lean4export` 并加入 PATH 后，可按 [Comparator 指南](lean/ComparatorChallenges/README.md)运行：

```sh
cd lean
lake update
lake exe cache get
lake env comparator ComparatorChallenges/QuasiRiemannHypothesis.json
```

复现时先固定本仓库的提交；检查的是该配置指定的 Lean 定理。它不代替对手稿中其余论断、文献优先权或陈述对应性的审读。

## 来源、覆盖与版本

上游把这批材料视为模型探索开放问题产生的**原始研究材料**，并非全都已审阅的学术论文。本分叉所据的[上游快照](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae)记载了 **373 组、721 篇手稿**；同版上游说明约 42% 的主结果已形式化，这不是论文比例，也不是今天的统计。原研究流程、例外和更多推理摘要见[当时的上游 README](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/README.md)。

查更正、撤回与旧版见[本快照更新记录](history.md)和[上游最新记录](https://github.com/openai/math/blob/main/history.md)。署名与优先权以对应原文和学界核对为准；仓库许可见 [LICENSE](LICENSE)。
