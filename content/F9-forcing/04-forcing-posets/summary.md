---
title: 本章小结
---

- 在一个强迫偏序集中，$p \le q$表示$p$更强。若两个条件有公共扩展，则称它们相容，而反链由两两不相容的条件组成（@def:fpos-poset）。
- 一个集合是稠密的，如果每个条件在其中都有一个扩张；是预稠密的，如果每个条件都与它的一个成员相容（@def:fpos-dense）。每个稠密集合都包含一个极大反链（@lem:fpos-maximal-antichain）。
- 某些滤子与可数多个稠密集中的每一个都相交（@lem:fpos-rasiowa-sikorski）。因此，可数传递模型$M$有泛型滤子；若偏序集是无原子的，这些滤子不在$M$中（@prop:fpos-not-in-model）。
- $\operatorname{Fn}(I, J)$上的泛型滤子可以由从$I$到$J$的函数计算出来，并且会给出这个函数（@prop:fpos-generic-function）。它可以是一个新实数、一个从$\omega$到$\lambda$的满射，或一串互不相同的实数。
- 要成为泛型的，只要与$M$（@prop:fpos-equivalent）中的开稠密集或极大反链相交就够了。泛型滤子与$M$中每个在某成员之下稠密的集合都相交（@prop:fpos-dense-below）。
- $\operatorname{Fn}(\omega, 2)$的稠密集对应于$2^\omega$（@thm:fpos-baire）的稠密开集，两个可数稠密序的同构来源于一个滤子（@thm:fpos-back-and-forth）。
- 每一个偏序集都可以嵌入到一个完备布尔代数的非零元素中，且该代数是唯一的（@thm:fpos-completion）。
- 稠密嵌入在两个方向上都携带通用滤子（@lem:fpos-dense-embedding）。所有可数无原子偏序集都具有同样的作用（@thm:fpos-countable-atomless）。
- $\operatorname{Fn}(I, J, \kappa)$是弱同质的（@prop:fpos-cohen-homogeneous）。因此，对于不提及任何特定条件的命题，特殊条件并不重要。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{P}$ | 一个带有顺序 $\le$ 和最大元 $\mathbb{1}$ 的强迫偏序集 | @sec:fpos-posets |
| $p \perp q$ | $p$ 和 $q$ 不相容 | @sec:fpos-posets |
| $\operatorname{Fn}(I, J, \kappa)$ | 从$I$的一部分到$J$的、元素个数少于$\kappa$的函数；$\operatorname{Fn}(I, J)$包含有限个函数 | @sec:fpos-posets |
| $\mathord{\downarrow} D$ | 下列条件适用于$D$中的某个元素 | @sec:fpos-posets |
| $N_p$ | $x \in 2^\omega$的集合，具有$p \subseteq x$ | @sec:fpos-baire |
| $B^+$ | 布尔代数中的非零元素 $B$ | @sec:fpos-completion |
| $\neg U$ | 不与$U$有公共点的最大开集 | @sec:fpos-completion |
| $\operatorname{RO}(X)$ | 正则开集的代数 $X$ | @sec:fpos-completion |
