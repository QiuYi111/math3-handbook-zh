---
title: 波兰空间
---

分析与概率在诸如$\mathbb{R}^n$、康托尔集以及连续函数空间等空间中发挥作用。这些空间是完备的，并且具有可数稠密子集。这类空间的拓扑是描述集合论的研究对象。

::: definition def:cplt-polish (波兰空间)
**波兰空间**是可分的完全度量空间。
:::

::: lean def:cplt-polish
:::

$\mathbb{R}^n$、$[0, 1]$、康托尔集和希尔伯特立方体是波兰空间，$\mathbb{P}$也是波兰空间，因为可分度量空间的子空间是可分的。波兰空间的闭子空间或开子空间仍是波兰空间，每一个$G_\delta$子空间也是波兰空间，依据@thm:cplt-alexandrov。可数个波兰空间的乘积是波兰空间（@exr:cplt-product-polish）。波兰空间是第二可数的，依据@prop:metz-necessary。空间$\mathbb{Q}$是可分的但不是波兰空间。

## 自然数序列的空间

::: definition def:cplt-baire-sequence-space (序列的拜耳空间)
**序列的贝尔空间**是可数多个离散空间$\mathbb{N} = \{ 0, 1, 2, \dots \}$的乘积$\mathcal{N} = \mathbb{N}^{\mathbb{N}}$。它的点是自然数序列$x = (x_0, x_1, x_2, \dots)$。
:::

::: lean def:cplt-baire-sequence-space
:::

描述集合论把$\mathcal{N}$称为贝尔空间。我们加上“序列的”来把它与@def:baire-space的贝尔空间区分开。对有限序列$s = (s_0, \dots, s_{k - 1})$，*柱集*$N_s$是所有以$s$开头的$x \in \mathcal{N}$组成的集合。柱集是乘积拓扑的基本开集，而且也是闭集：$N_s$的补集是满足$t$长度为$k$且$t \ne s$的柱集$N_t$的并。有限序列构成一棵树，而$\mathcal{N}$中的点是这棵树的一条无穷分支（@fig:cplt-opening）。

对于$x \ne y$，设$n$为满足$x_n \ne y_n$的最小序号，并令$d(x, y) = 2^{-n}$；令$d(x, x) = 0$。以$x$为中心、半径为$2^{-k}$的球是柱体$N_{(x_0, \dots, x_k)}$。因此$d$是一个相容度量。它是完备的。若$(x^{(m)})$是柯西序列，则对每个$n$，当$m$足够大时，坐标$x^{(m)}_n$保持不变，该序列收敛于这些恒定值所对应的点。从某个序号起为$0$的序列构成一个可数稠密集。因此$\mathcal{N}$是波兰空间。

无理数看起来不同，但它们构成一个$\mathcal{N}$的副本。我们在$(0, 1)$中处理无理数，而@exr:cplt-irrationals-nn将结果推广到$\mathbb{P}$。每一个无理数$x \in (0, 1)$都有一个唯一的连分数展开式。
$$ x = \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cfrac{1}{a_3 + \dotsb}}} $$
用整数$a_i \ge 1$，每一个这样的序列$(a_i)$都产生一个无理数$x$。$a_i$是$x$的连分数部分商。该算法取$a_1 = \lfloor 1/x \rfloor$，并继续进行$1/x - a_1$。

::: theorem thm:cplt-nn-irrationals (无理数和 $\mathcal{N}$)
把$x$映到部分商为$x_0 + 1, x_1 + 1, x_2 + 1, \dots$的无理数的映射$\Phi \colon \mathcal{N} \to \mathbb{P} \cap (0, 1)$是同胚。
:::

::: proof
由展开的唯一性，这个映射是双射。前$a_1, \dots, a_k$个部分商为给定值的数构成某个开区间$I(a_1, \dots, a_k)$中的无理数。当$k = 1$时，这个区间是$(1/(a_1 + 1), 1/a_1)$，此后每一步，下一个商的区间都以同样的方式成为其子区间（@fig:cplt-continued-fraction）。所以$\Phi$把每个柱集映到某个开区间的无理数集上，并且$\Phi^{-1}$连续。第$k$步的区间长度至多为$2^{-(k - 1)}$，因为端点的分母增长至少和斐波那契数一样快。所以对$x$和$\varepsilon > 0$，存在$k$，使得$\Phi(N_{(x_0, \dots, x_k)})$落在以$\Phi(x)$为中心的$\varepsilon$-区间内，从而$\Phi$连续。
:::

::: figure fig:cplt-continued-fraction {fig=g1-cplt-continued-fraction width=1.0}
无理数在$(0, 1)$中的区间，其首项部分商为$a_1 = 1, 2, 3, \dots$；这些区间收敛于$0$。下面，第二项部分商$a_2$将该区间再次分割为$a_1 = 2$。这些区间是$\mathcal{N}$的圆柱的像。
:::

所以无理数是与$\mathcal{N}$相合的。空间$\mathcal{N}$是多于一个例子。它能映射到每一个波兰空间。

::: theorem thm:cplt-polish-image (波兰空间是$\mathcal{N}$的像。)
每一个非空的波兰空间$X$都是一个连续映射$f \colon \mathcal{N} \to X$的像。
:::

::: proof
设$d$是$X$上的一个完备相容度量。$X$中的每一个非空闭集$F$，对于每个$\varepsilon > 0$，都是可数多个直径至多为$\varepsilon$的非空闭集的并集。取$F$的一个可数稠密子集$\{ p_0, p_1, \dots \}$，这成立是因为$X$是第二可数的，以及集合$F \cap \overline{B}(p_i, \varepsilon/2)$。

由此注记，我们对每个有限序列$s$选取一个非空闭集$F_s$。设$F_{()} = X$。给定$F_s$，其中$s$的长度为$k$，设$F_s = \bigcup_n F_{s n}$，使每个$F_{s n}$都非空、闭且直径至多为$2^{-k}$；如果并只有有限项，就重复这些集合。对$x \in \mathcal{N}$，集合$F_{(x_0, \dots, x_k)}$是嵌套的非空闭集，其直径趋于$0$。由@thm:cmpl-cantor-intersection，它们恰有一个公共点$f(x)$（@fig:cplt-polish-image）。

若$x$与$y$在索引$k$处一致，则$f(x)$与$f(y)$位于$F_{(x_0, \dots, x_k)}$中，因此$d(f(x), f(y)) \le 2^{-k}$。所以$f$是连续的。设$p \in X$。选取满足$p \in F_{(n_0)}$的$n_0$，再取满足$p \in F_{(n_0, n_1)}$的$n_1$，依此类推。则$p = f(n_0, n_1, \dots)$，因此$f$将$X$满射。
:::

::: lean thm:cplt-polish-image
:::

::: figure fig:cplt-polish-image {fig=g1-cplt-polish-image width=0.95}
@thm:cplt-polish-image的地图。左侧是$\mathcal{N}$的$N_{(0)}, N_{(1)}, N_{(2)}$以及位于$N_{(1)}$内的$N_{(1, 0)}, N_{(1, 1)}, N_{(1, 2)}$的圆柱。右侧是一个被闭集$F_{(0)}, F_{(1)}, F_{(2)}$覆盖的空间，这些闭集相互重叠，同时也被位于$F_{(1)}$内的较小闭集覆盖。每个圆柱映射到具有相同索引的闭集。
:::

::: check chk:cplt-polish
1. 在$\mathcal{N}$中，$d(x, y)$对$x = (1, 2, 3, 0, 0, \dots)$和$y = (1, 2, 4, 0, 0, \dots)$是什么？
2. 圆柱体$N_{(2, 5)}$是紧致的吗？（观察点$(2, 5, m, 0, 0, \dots)$。）
3. $x = 3/(7 + \sqrt{2})$的前两个部分商是什么？提示：计算$1/x$。
:::
