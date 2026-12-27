---
title: 本章小结
---

- 两个集合等势，即$A \approx B$，是指它们之间存在双射（@def:equinumerous）。关系$\approx$是自反的、对称的和传递的（@prop:card-equinumerous-equivalence）。无限集可以与它的真子集等势，例如$\mathbb{N}$与偶数组成的集合，又如开篇的酒店在移动一步之后与它的房间。
- 当集合与某个$\{1, \dots, n\}$等势时，称它为有限集（@def:finite-set）。不存在从$\{1, \dots, n + 1\}$到$\{1, \dots, n\}$的单射（@thm:no-injection-succ），因此元素个数$\lvert A \rvert$有明确定义，抽屉原理也成立（@cor:card-pigeonhole）。有限集不与它的任何真子集等势；若$\mathbb{N}$能单射到一个集合中，则该集合是无限集。
- 一个集合是可数的，是指它是有限集或与$\mathbb{N}$等势（@def:countable）。对于非空集合，这当且仅当存在从该集合到$\mathbb{N}$的单射，也当且仅当存在从$\mathbb{N}$到该集合的满射（@prop:countable-iff-injection）。可数集的子集和像都是可数的。
- 坎托配对$\pi(m, n) = T(m + n) + n$是一个双射$\mathbb{N} \times \mathbb{N} \to \mathbb{N}$（@prop:card-pairing），@alg:pairing给出了它及其反函数的计算。集合$\mathbb{Z}$和$\mathbb{Q}$是可数的（@thm:rationals-countable），坎托-威尔夫树不重复地列出所有正有理数（@prop:card-calkin-wilf）。
- 有限积、可数并以及可数集的有限列表都是可数的（@prop:card-product-countable，@prop:card-countable-union，@prop:card-finite-sequences）。可数并的证明使用了可数选择。
- 一个集合是不可数的，是指它不是可数的（@def:uncountable）。对角线论证证明了由0和1组成的序列集合$\{0, 1\}^{\mathbb{N}}$是不可数的（@thm:cantor-diagonal）。借助指示函数$\chi_S$，可得$\mathcal{P}(\mathbb{N})$也是不可数的，$\mathbb{R}$也是如此。
- 没有函数$A \to \mathcal{P}(A)$是满射（@thm:cantor-power-set），因此对每个集合$A$都有$A \prec \mathcal{P}(A)$（@cor:card-power-larger），且不存在最大的大小。这个证明是把罗素悖论转化为一个定理。
- 若$A \preceq B$且$B \preceq A$，则$A \approx B$（@thm:schroeder-bernstein）。要证明集合等势，往往两个方向的单射比一个双射更容易找到。例如$[0, 1] \approx (0, 1)$和$\mathbb{R} \approx \mathcal{P}(\mathbb{N})$。
- $\mathbb{N}$的大小是$\aleph_0$。连续统假设是说，不存在大小严格介于$\mathbb{N}$与$\mathbb{R}$之间的集合。这条假设既不能从通常的集合公理证明，也不能从中反驳。选择公理使任意两个集合的大小都可比较。
- 在Lean中，双射是一种等价`α ≃ β`，即带有反函数的函数。Mathlib中有`Countable`、`Nat.pair`、`Function.cantor_surjective`和`Function.Embedding.schroeder_bernstein`，而对角线论证和康托尔定理各自只需几行代码。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A \approx B$ | $A$与$B$等势：存在从$A$到$B$的双射 | @sec:same-size |
| $\lvert A \rvert$ | 有限集合的元素个数 $A$ | @sec:finite-sets |
| $\chi_S$ | 子集$S$的示性函数：在$S$上取值为1，在$S$外取值为0 | @sec:diagonal-argument |
| $A \preceq B$ | $A$的大小不超过$B$：存在从$A$到$B$的单射 | @sec:cantor-theorem |
| $A \prec B$ | $A$的大小小于$B$：$A \preceq B$，且$A$与$B$不等势 | @sec:cantor-theorem |
| $\aleph_0$ | 阿列夫零，即$\mathbb{N}$的大小，也是每个可数无限集的大小 | @sec:continuum-choice |
