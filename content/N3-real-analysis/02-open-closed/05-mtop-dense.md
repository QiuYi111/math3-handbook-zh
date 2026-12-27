---
title: 稠密集合与可分空间
---

N1 称实数的集合$D$是稠密的，如果每个区间$(x, y)$都包含$D$中的一点（@def:reals-dense），并证明了$\mathbb{Q}$是稠密的（@thm:reals-rationals-dense）。在度量空间中，球取代了区间。

::: definition def:mtop-dense (稠密子集)
当$\overline{D} = X$时，集合$D \subseteq X$是$X$的**稠密子集**，或称在$X$中**稠密**。换句话说，以$X$为圆心、半径为r的每个球$B(x, r)$都包含$D$中的一个点，且$X$中的每个点都是$D$中某个点列的极限。
:::

::: lean def:mtop-dense
:::

由@def:mtop-closure和@thm:mtop-closure-limits，这三种说法是等价的。稠密集让我们能把$X$的每个点表示为一个更小、更简单的集合中的极限。计算机就使用这样的集合：它存储具有有限二进制形式的有理数，这些有理数在$\mathbb{R}$中稠密。

::: definition def:mtop-separable (可分空间)
一个度量空间称为**可分的**，当它有一个可数的稠密子集。
:::

::: lean def:mtop-separable
:::

::: example ex:mtop-separable-spaces (可分空间)
1. 具有有理坐标的点的集合$\mathbb{Q}^n$在$\mathbb{R}^n$中以$d_2$为度量是稠密的，并且由@prop:card-product-countable可知它是可数的。每个盒子$(x_1 - \tfrac{r}{n}, x_1 + \tfrac{r}{n}) \times \dots \times (x_n - \tfrac{r}{n}, x_n + \tfrac{r}{n})$都包含$\mathbb{Q}^n$中的一个点，且该点位于$B(x, r)$。因此$\mathbb{R}^n$是可分的（@fig:mtop-dense-rationals）。
2. 离散空间可分当且仅当它可数。每个球$B(x, \tfrac12) = \{x\}$都必须包含稠密集中的一个点，所以唯一的稠密子集是整个空间。
3. 空间$\ell^1$是可分的。设$D$为只有有限多个非零项的有理数序列的集合。那么$D$是对每个$N$取一份$\mathbb{Q}^N$的并，由@prop:card-countable-union可知它是可数的。给定$x \in \ell^1$和$\varepsilon > 0$，选取$N$使$\sum_{k > N} |x_k| < \varepsilon/2$成立，再取有理数$q_k$，使对每个$k \le N$都有$|x_k - q_k| < \varepsilon/(2N)$。序列$q = (q_1, \dots, q_N, 0, 0, \dots)$属于$D$，且$d_1(x, q) < \varepsilon$。
4. 带有$d_\infty$的空间$C[a, b]$是可分的。由魏尔斯特拉斯逼近定理（@thm:weierstrass-approximation），多项式是稠密的。若$\sum_k |c_k - q_k| M^k < \varepsilon$且$M = \max(|a|, |b|, 1)$，则多项式$c_0 + c_1 x + \dots + c_m x^m$与具有有理系数的多项式$q_k$相差不超过$\varepsilon$。具有有理系数的多项式构成可数集。
:::

::: figure fig:mtop-dense-rationals {fig=n3-mtop-dense-rationals width=0.75}
左：区间$[0, 1]$内分母不超过8的所有有理数，以刻度线形式标出。然而，无论区间多么短，都包含某些有理数。右：单位正方形内坐标为有理数且分母不超过6的点，以及一个包含其中若干点的小圆盘。
:::

并非每一个度量空间都是可分的，而有界序列空间$\ell^\infty$是这类空间的第一个例子。

::: theorem thm:mtop-linf-not-separable (有界序列空间不可分)
空间 $\ell^\infty$ 不是可分的。
:::

::: proof
设$S$为所有项都是0或1的序列组成的集合。每个这样的序列都属于$\ell^\infty$，由康托尔对角线论证可知$S$是不可数的（@thm:cantor-diagonal）。$S$中两个不同的序列$s$和$t$在某一项上不同，所以$d_\infty(s, t) = 1$。因此对$s \in S$中的每个s，球$B(s, \tfrac12)$两两不相交：若有点$x$属于$B(s, \tfrac12) \cap B(t, \tfrac12)$，就会得到$d_\infty(s, t) < 1$。$\ell^\infty$的任一稠密子集$D$在这些球中每个球内都至少有一个点。不同的球给出不同的点，所以$D$是不可数的。
:::

证明还表明：若一个空间中有一个不可数集，其中任意两点的距离至少为$\delta > 0$，则该空间不可分（@fig:mtop-linf-binary）。在这个意义上，$\ell^\infty$远大于$\ell^1$和$C[a, b]$。第四章证明每个紧度量空间都是可分的。具有完备度量的可分空间是现代分析和概率论中大部分内容的研究对象，它们被称为波兰空间[@kechris1995]。

::: figure fig:mtop-linf-binary {fig=n3-mtop-linf-binary width=0.8}
两个由0和1组成的序列$s$和$t$，其前十二项以圆点画出。球$B(s, \tfrac12)$以$\ell^\infty$的度量定义，其中包含这样的序列：它们的每一项都落在以$s$对应项为中心的阴影条带内；对$t$也一样。在$s$和$t$不同的位置，这里是第3、6、10项，条带不重叠，所以这两个球不相交。
:::

::: check chk:mtop-dense
1. 无理数集合在$\mathbb{R}$中是否稠密？集合$\{ m/2^k : m \in \mathbb{Z}, k \ge 0 \}$是否稠密？
2. 证明具有有限个非零项的序列集合$c_{00}$在$\ell^1$中是稠密的，但在$\ell^\infty$中不是稠密的。
3. 在$\mathbb{Q}$中以2进制距离定义，$\mathbb{Z}$是否稠密？计算整数$n$的$|\tfrac12 - n|_2$。
:::
