---
title: 紧致性
---

在 N1 中，定义在闭有界区间上的连续函数$[a, b]$必有最大值，且是一致连续的。这两个证明都取区间$[a, b]$中的一个序列，并通过波尔zano-魏尔斯特拉斯定理（@thm:bolzano-weierstrass）将其转化为收敛的子列。在开区间或在整个$\mathbb{R}$上，这两个结论都不成立。因此，区间$[a, b]$具有$(a, b)$和$\mathbb{R}$所不具备的性质，本章为此命名并研究该性质在每个度量空间中的表现。

::: figure fig:cpt-opening {fig=n3-cpt-opening width=1}
一个开覆盖$[0, 1]$及其有限子覆盖。$[0, 1]$中的每一个点$x$都有一个以它为中心的开区间，向右端变宽，这些区间的部分样本以灰色绘制。十二个以彩色绘制的区间相互重叠，并已覆盖$[0, 1]$。
:::

这个性质有三种形式。一个集合是紧致的，当且仅当每一个覆盖它的开集族都包含一个有限子族，仍能覆盖它，如@fig:cpt-opening所示。它在序列意义下是紧致的，当且仅当其中的每一个序列都有一个收敛于该集合内的子序列。它在整体上是有界的，当且仅当对于每一个$\varepsilon > 0$，都能用有限个半径为$\varepsilon$的球覆盖它。本章的主要定理指出，在度量空间中，紧致、序列紧致以及完备且整体有界这三个概念是等价的。

在$\mathbb{R}^m$中，紧集是闭且有界的集合。这是海涅—博雷尔定理，本章证明了两次。在序列空间和函数空间中，闭且有界的集合未必是紧集：$\ell^2$中的单位向量构成一个无收敛子列的有界序列。某些项在远处趋于零的序列集合（例如希尔伯特立方体）仍可能是紧集。紧性在有限积和可数积中保持不变。本章以康托尔集结束，它是$[0, 1]$中的一个紧子集，是不可数的，且不包含任何区间。

## 目标

学完本章后，你可以：

- 判断一个集合是否紧致，可从开覆盖、序列或有限$\varepsilon$-网入手；
- 证明一个紧集是闭且有界的，并给出一些闭且有界但不紧的集合。
- 找出紧集的一个勒贝格数，利用它将序列转化为覆盖。
- 证明海涅-博雷尔定理，并说明$\ell^2$中的闭单位球不是紧致的。
- 利用有限交性质，并证明紧度量空间的可数乘积是紧的；
- 用三进制数字描述康托尔集的点，并证明这个集合是紧的、完备的、不可数的。

## 先决条件

第一章你需要度量空间、球、有界集、直径、序列空间和乘积度量（@def:ms-metric-space，@def:ms-ball，@def:ms-bounded，@def:ms-diameter，@def:ms-sequence-spaces，@def:ms-product-metric）。第二章你需要开集和闭集、极限、孤立点、内点以及可分空间（@def:mtop-open-set，@def:mtop-closed-set，@def:mtop-limit，@thm:mtop-closed-sequential，@def:mtop-isolated-point，@def:mtop-interior，@def:mtop-separable）。第三章你需要柯西序列、完备空间和嵌套闭集（@def:cmpl-cauchy，@prop:cmpl-cauchy-bounded，@def:cmpl-complete，@thm:cmpl-closed-subspace，@thm:cmpl-cantor-intersection）。N1部分你需要子列以及波尔zano-魏尔斯特拉斯定理（@def:subsequence，@thm:bolzano-weierstrass）。F1部分你需要可数集与不可数集以及对角线论证（@def:countable，@def:uncountable，@thm:cantor-diagonal）。
