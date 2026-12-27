---
title: 共尾性、正则基数与柯尼希定理
---

有些无穷基数可以从下方通过一条短路径到达，另一些则不能。基数 $\aleph_\omega$ 是 $\aleph_0, \aleph_1, \aleph_2, \dots$ 的极限，因此存在一个长度为 $\omega$ 的序列可以到达它。不存在长度为 $\omega$ 的序列可以到达 $\aleph_1$ 或 $\aleph_{\omega_1}$。这种路径的最短长度就是共尾性。它把无穷基数分成两类：没有更短路径到达的正则基数，以及奇异基数。@fig:cof-opening 展示了两条路径。

::: figure fig:cof-opening {fig=f3-cof-opening width=0.8}
通往阿列夫的两条路径。在上面一行，$\omega$步到达$\aleph_0, \aleph_1, \aleph_2, \dots$，从而到达$\aleph_\omega$，因此$\operatorname{cf} \aleph_\omega = \omega$。在下面一行，路径要经过$\aleph_\omega$和$\aleph_{\omega+1}$，需要$\omega_1$步才能到达$\aleph_{\omega_1}$。
:::

共尾性控制着基数的幂。柯尼希定理说，基数之和小于更大的基数之积。它给出$\kappa < \kappa^{\operatorname{cf} \kappa}$，从而得到$2^{\aleph_0} \ne \aleph_\omega$。这几乎就是ZFC关于连续统大小所证明的一切：哥德尔、科恩和伊斯顿证明了其他取值是相容的。本章最后讨论广义连续统假设下的幂 $\kappa^\lambda$、豪斯多夫公式以及 Mathlib 中的陈述。

## 目标

学完本章后，你可以：

- 计算一个序数的共尾数，以及每个小于 $\varepsilon_0$ 的序数的共尾数（用 @alg:cof-ordinal 计算）；
- 证明$\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$，证明每个后继基数都是正则的，并证明对极限 $\alpha$ 有 $\operatorname{cf} \aleph_\alpha = \operatorname{cf} \alpha$；
- 用对角论证法证明柯尼希定理，并计算有限族 @alg:cof-konig-finite 的对角点；
- 证明 $\kappa < \kappa^{\operatorname{cf} \kappa}$ 和 $\operatorname{cf} 2^\kappa > \kappa$，并推出 $2^{\aleph_0} \ne \aleph_\omega$；
- 陈述$\mathsf{CH}$、$\mathsf{GCH}$和Easton定理，并说明ZFC关于$2^\kappa$的结论；
- 在 $\mathsf{GCH}$ 下计算 $\kappa^\lambda$，并使用豪斯多夫公式；
- 阅读 Mathlib 的陈述 `Ordinal.cof`、`Cardinal.IsRegular`、`Cardinal.sum_lt_prod` 和 `Cardinal.lt_power_cof_ord`。

## 先决条件

你需要第3章的序数、后继和极限（@def:wo-ordinal、@def:wo-successor、@def:wo-limit），以及第5章的正规形（@thm:oar-cantor-normal-form）。你需要第6章的阿列夫、基数的和、积与幂，以及并集界（@def:crd-aleph、@def:crd-family-sum、@def:crd-power、@thm:crd-union-bound、@thm:crd-hessenberg）。从第8.2节起，我们使用选择公理，如第7章所述（@cor:cho-cardinal）。
