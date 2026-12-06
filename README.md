# OpenAI 数学研究手稿 · 阅读分叉

这是 [OpenAI 数学手稿库](https://github.com/openai/math) 的个人分叉，适合浏览模型在开放数学问题上生成的手稿、证明材料和部分 Lean 形式化。手稿与核验材料来自上游；这里不是另一套原创论文，也不代表 OpenAI 的最新版本。

## 从哪里读起

1. 打开[研究概览](overview.pdf)，按学科找感兴趣的成果组。一组可能包含主结果、引理、推论或另一种证明。
2. 在[手稿目录](CONTENTS.md)查论文，再到 [`preprints/`](preprints/) 看 PDF、源文件、构建说明和 BibTeX。引用时请使用各论文自己的条目和版本。
3. 要核验证明，先查[形式化清单](lean/formalization.yaml)，再按 [Lean 指南](lean/README.md)和 [Comparator 核验说明](lean/ComparatorChallenges/README.md)检查对应结果。通常只需要编译相关条目，不必一次编译整库。

## 来源与版本

这些材料来自 OpenAI 用内部模型探索开放问题的研究评估。上游将它们视为原始研究材料：不是所有手稿都有 Lean 证明，已形式化的部分也不代表整篇手稿都通过校验。本分叉所据的[上游快照](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae)的目录记载了 373 组、721 篇手稿。更正、撤回与旧版见[本快照更新记录](history.md)；最新结果请查[上游 README](https://github.com/openai/math#readme)与[上游更新记录](https://github.com/openai/math/blob/main/history.md)。许可见 [LICENSE](LICENSE)。
