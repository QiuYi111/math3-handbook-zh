---
title: 练习
---

::: exercise exr:crd-compute {level=1}
计算每个基数的大小。

1. $5 + 7$，$5 \cdot 7$，$2^5$和$5^2$
2. $\aleph_0 + 5$，$\aleph_0 \cdot 5$，$5^{\aleph_0}$和$\aleph_0^5$
3. $\aleph_1 + \aleph_3$，$\aleph_1 \cdot \aleph_3$和$\aleph_\omega + \aleph_2$
4. $0^0$，$0^{\aleph_0}$和$1^{\aleph_1}$。
:::

::: exercise exr:crd-familiar-sizes {level=1}
求每个集合的基数：$\mathbb{Z}$；$\mathbb{Q} \times \mathbb{Q}$；$\omega$的有限子集构成的集合；$\mathbb{R} \setminus \mathbb{Q}$；区间$[0, 1]$；自然数序列构成的集合${}^{\omega}\omega$；$\mathcal{P}(\mathbb{Q})$。
:::

::: exercise exr:crd-which-cardinals {level=1}
下列这些序数中哪些是基数？对于每一个不是基数的，给出它的基数。

$0$, $1$, $100$, $\omega$, $\omega + 1$, $\omega \cdot \omega$, $\omega^\omega$, $\varepsilon_0$, $\omega_1$, $\omega_1 + \omega$, $\omega_1 \cdot 2$, $\omega_2$, $\omega_\omega$.
:::

::: exercise exr:crd-ordinal-or-cardinal {level=1}
对每一对，求出第五章中的序数，以及本章的基数。

1. $\omega + \omega$ 和 $\aleph_0 + \aleph_0$
2. $1 + \omega$，$\omega + 1$和$1 + \aleph_0$，$\aleph_0 + 1$
3. $\omega \cdot 2$，$2 \cdot \omega$和$\aleph_0 \cdot 2$，$2 \cdot \aleph_0$
4. $2^\omega$ 和 $2^{\aleph_0}$
:::

::: exercise exr:crd-double {level=2}
设$\kappa$为一个无限基数。使用$\kappa \cdot \kappa = \kappa$，而非@prop:crd-max，证明$\kappa + \kappa = \kappa$。然后证明每个大小为$\kappa$的集合都是两个不相交的、大小均为$\kappa$的集合的并。
:::

::: exercise exr:crd-aleph-zero-n {level=2}
证明$\aleph_0^n = \aleph_0$对每个自然数$n \ge 1$成立。对$n$用归纳法，用康托配对函数，不使用@thm:crd-hessenberg。给出从$\omega \times \omega \times \omega$到$\omega$的一个显式双射。
:::

::: exercise exr:crd-plane {level=2}
用两种方法证明$|\mathbb{R} \times \mathbb{R}| = |\mathbb{R}|$。

1. 方法一：利用@prop:crd-continuum和@prop:crd-power-laws。
2. 方法二：给出从$\mathcal{P}(\omega) \times \mathcal{P}(\omega)$到$\mathcal{P}(\omega)$的一个显式双射。
:::

::: exercise exr:crd-power-laws {level=2}
1. 写出@prop:crd-power-laws中第3部分的双射，并证明它是双射。
2. 证明第4部分对$\kappa = \lambda = \kappa' = 0$和$\lambda' = 1$不成立。
3. 证明$(\kappa^\lambda)^\mu$和$\kappa^{(\lambda^\mu)}$在有限基数下可以不同。
:::

::: exercise exr:crd-pairings {level=2 compute=true}
使用包`examples/F3/pairing`，或手工计算。

1. 找出$(7, 3)$和$(3, 7)$在康托尔列表及标准序中的位置。
2. 在两种顺序中，找出位置$100$和$1000$处的数对。
3. 哪些数对$(x, y)$满足$x, y \le 4$，且在两种顺序中的位置相同？
:::

::: exercise exr:crd-hartogs-bound {level=3}
设$A$为一个集合。在不使用选择公理的情况下，给出从$h(A)$到$\mathcal{P}(\mathcal{P}(A \times A))$的一个单射。提示：将$\alpha$映射到类型为$\alpha$的良序集$R \subseteq A \times A$的集合上。
:::

::: exercise exr:crd-omega-one-square {level=3}
1. 直接证明$\omega_1 \times \omega_1$上的标准序的序型为$\omega_1$：每一对都只有可数多个前驱。
2. 证明第五章中的序数乘积$\omega_1 \cdot \omega_1$大于$\omega_1$，且其基数为$\aleph_1$。
:::

::: exercise exr:crd-monotone {level=3}
证明从$\mathbb{R}$到$\mathbb{R}$的非递减函数集合的大小为$\mathfrak{c}$。利用：这样的函数至多在可数多个点处不连续，且由它在$\mathbb{Q}$上及这些点处的取值唯一确定。
:::

::: exercise exr:crd-countable-subsets {level=3}
1. 证明$\mathbb{R}$恰好有$\mathfrak{c}$个可数子集。
2. 证明$\omega_1$恰好有$2^{\aleph_0}$个可数子集。
:::

::: exercise exr:crd-aleph-omega-power {level=3}
用对角线法证明$\aleph_\omega^{\aleph_0} > \aleph_\omega$。假设$(g_\xi)_{\xi < \omega_\omega}$列出了从$\omega$到$\omega_\omega$的函数。构造一个从$\omega$到$\omega_\omega$的函数$h$，使得对每个$\xi < \omega_n$，$h(n)$都与$g_\xi(n)$不同。
:::

::: exercise exr:crd-aleph-fixed-point {level=3}
设$\kappa_0 = \omega$，设$\kappa_{n + 1} = \omega_{\kappa_n}$，设$\kappa = \sup_n \kappa_n$。

1. 证明 $\aleph_\kappa = \kappa$。
2. 证明$\kappa$是具有$\aleph_\kappa = \kappa$的最小基数。
3. 证明：大小为$\kappa$的集合可以表示成可数多个大小更小的集合的并。
:::

::: exercise exr:crd-hessenberg-paper {level=4 source=hessenberg1906}
阅读海森伯格《集合论基本概念》[@hessenberg1906]中讨论阿列夫与自身乘积的部分。海森伯格如何证明$\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$？他对数对使用了什么顺序？这个顺序与@def:crd-canonical-order中的标准序相比如何？又与@thm:crd-hessenberg的证明有什么关系？
:::

::: exercise exr:crd-hartogs-paper {level=4 source=hartogs1915}
阅读哈托格斯1915年的论文[@hartogs1915]。哈托格斯既没有冯·诺伊曼序数，也没有替换公理。他如何构造一个不能单射到给定集合中的良序集？然后证明他的第二个结果：若任意两个集合在$\preceq$下可比较，则每个集合都有良序。使用@thm:crd-hartogs。
:::

::: exercise exr:crd-cantor-1878 {level=4 source=cantor1878}
阅读康托尔1878年的论文[@cantor1878]。它如何证明正方形与线段具有相同的势？如果证明交错两个实数的各位数字，就必须处理有两种小数展开的实数。这篇论文是如何处理这一问题的？将其结果与@prop:crd-continuum和@exr:crd-plane进行比较。
:::
