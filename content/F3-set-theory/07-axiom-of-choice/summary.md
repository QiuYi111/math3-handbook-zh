---
title: 本章小结
---

- 一个选择函数为非空集合族$\mathcal{F}$中的每个$X \in \mathcal{F}$选取$f(X) \in X$（@def:cho-choice-function）。在ZF上，选择公理等价于：非空集合的乘积非空、每个满射都有右逆，以及每个不相交族都有横截集（@prop:cho-forms）。
- 有了选择公理，每个集合都有良序（@thm:cho-well-ordering）。证明用超限递归列出集合，每次对剩下的部分应用选择函数，再由哈托格斯定理使它终止。因此，每个集合都有基数（@cor:cho-cardinal）。
- 链是在其上的序为全序的子集（@def:cho-chain）。Zorn引理：若偏序集中的每条链都有上界，则存在极大元（@thm:cho-zorn）。证明沿着严格上界上升，并由哈托格斯定理终止。对于有限偏序集，@alg:cho-maximal-chain不用选择公理就能找到极大链。
- 任意两个集合的可比性给出良序（@prop:cho-comparability）。在ZF上，选择公理、良序定理、Zorn引理和可比性彼此等价（@thm:cho-equivalence）。
- 每个偏序都有一个线性扩展（@thm:cho-szpilrajn）；@alg:cho-linear-extension为有限偏序构造了一个线性扩展。一个集族具有有限特征，当且仅当一个集合属于该集族这一点，与它的所有有限子集都属于该集族这一点同时成立（@def:cho-finite-character）。Tukey引理和Hausdorff最大原理可由Zorn引理推出（@prop:cho-tukey，@prop:cho-hausdorff），它们给出了极大无关组和向量空间的基。
- 可数选择与依赖选择是较弱的公理（@def:cho-countable-choice，@def:cho-dependent-choice）。可数选择证明了可数个可数集的并是可数的（@prop:cho-countable-union）。依赖选择证明了没有无穷递减序列的关系是良基的（@prop:cho-descending）。
- 若 ZF 一致，则 ZF 既不能证明也不能否定选择公理（哥德尔、科恩）。在选择公理成立的情况下，一个球可以被切成有限多块，重新组合成两个球（巴拿赫与塔斯基）。
- 在Mathlib中，选择是逻辑的`Classical.choice`公理，而`zorn_le`、`zorn_subset`、`WellOrderingRel`、`Function.Embedding.total`和`extend_partialOrder`陈述了本章的结果。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $\mathsf{CC}$ | 可数选择公理 | @sec:cho-weak-forms |
| $\mathsf{DC}$ | 依赖选择公理 | @sec:cho-weak-forms |
