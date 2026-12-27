---
title: 练习
---

::: exercise exr:tcpt-which {level=1}
哪些空间是紧致的？为每个空间给出理由。

1. 集合$\{ 0, 1, 2 \}$带上任意拓扑。
2. 平面中的集合$\{ (x, y) : x^2 + y^2 < 1 \}$。
3. 单位球面 $S^2$。
4. 带有可数余拓扑的无穷集。
5. Sorgenfrey 线上的集合 $[0, 1]$。
6. Sorgenfrey 线上的集合 $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$。
7. 具有余有限拓扑的集合$\mathbb{Z}$。
:::

::: exercise exr:tcpt-no-subcover {level=1}
给出以下各空间的一个没有有限子覆盖的开覆盖：$\mathbb{R}$；平面中的开圆盘；$\mathbb{Q} \cap [0, 1]$；空间$[0, \omega_1)$。
:::

::: exercise exr:tcpt-interval-circle {level=1}
证明$(0, 1)$的单点紧化与$S^1$同胚，且$[0, 1)$的单点紧化与$[0, 1]$同胚。
:::

::: exercise exr:tcpt-tube-proof {level=2}
证明 @thm:tcpt-tube。对每个 $y \in Y$，选取一个基本开集 $U_y \times V_y$，使得 $(x, y) \in U_y \times V_y \subseteq N$，并利用 $Y$的紧致性。
:::

::: exercise exr:tcpt-two-compact {level=2}
设$K$和$L$是豪斯多夫空间$X$中两个不相交的紧致子集。证明存在不相交的开集$U \supseteq K$和$V \supseteq L$。
:::

::: exercise exr:tcpt-intersection {level=2}
1. 证明豪斯多夫空间中两个紧致子集的交集是紧致的。
2. 在有两个原点的直线上，找出两个紧集，它们的交集不是紧集。
:::

::: exercise exr:tcpt-order-max {level=2}
设$Y$是带有序拓扑的全序集，$X$是紧致的，$f \colon X \to Y$是连续映射。证明$f$取得最大值。（否则，满足$y \in f(X)$的集合$f^{-1}((-\infty, y))$覆盖$X$。）
:::

::: exercise exr:tcpt-product-factors {level=2}
设$X \times Y$是紧致的，且$Y$非空。证明$X$是紧致的。然后用管状引理证明：当$Y$紧致时，投影$X \times Y \to X$是闭映射；并找出$\mathbb{R} \times \mathbb{R}$中的一个闭集，它到第一个因子的投影不是闭集。
:::

::: exercise exr:tcpt-lean {level=2 lean=true}
在 Lean 中用 Mathlib 证明：紧空间的闭子集是紧致的，豪斯多夫空间的紧子集是闭的。前一命题由`IsClosed s → IsCompact s`在`[CompactSpace X]`下给出，后一命题由`IsCompact s → IsClosed s`在`[T2Space X]`下给出。
:::

::: lean exr:tcpt-lean
:::

::: exercise exr:tcpt-omega-one-closed {level=3}
1. 证明$[0, \omega_1]$带有序拓扑是紧致的。（设$\mathcal{U}$是开覆盖，令$\beta$是使得$[\beta, \omega_1]$能被$\mathcal{U}$中有限多个集合覆盖的最小序数。证明$\beta = 0$。）
2. 由此推出$[0, \omega_1]$是$[0, \omega_1)$的单点紧化。
3. 证明$[0, \omega_1]$是序列紧致的。
:::

::: exercise exr:tcpt-q-star {level=3}
证明$\mathbb{Q}^*$是$\mathbb{Q}$的一点紧化，且该紧化空间是紧致的但不是豪斯多夫空间。证明@thm:tcpt-one-point中的哪一部分失效？
:::

::: exercise exr:tcpt-closed-fibres {level=3}
设$f \colon X \to Y$是一个闭的连续映射，且每个纤维$f^{-1}(y)$都是紧致的。证明$f$是良态的。（设$K \subseteq Y$是紧致的，且$\mathcal{U}$覆盖$f^{-1}(K)$。对每个$y \in K$，令$U_y$为$\mathcal{U}$中有限个集合的并集，且包含$f^{-1}(y)$。集合$V_y = Y \setminus f(X \setminus U_y)$是开集，并包含$y$。）
:::

::: exercise exr:tcpt-compact-nbhds {level=3}
设$X$为局部紧致豪斯多夫空间，设$x \in X$，且设$W$是关于$x$的一个开集。证明存在一个关于$x$的开集$V$，其闭包$\overline{V} \subseteq W$为紧致集。（在包含$x$邻域的紧致集$K$上应用@thm:tcpt-compact-closed。）
:::

::: exercise exr:tcpt-not-sequential {level=3}
设 $X = \{ 0, 1 \}^{\mathcal{P}(\mathbb{N})}$，它是离散空间 $\{ 0, 1 \}$在 $\mathbb{N}$的子集上的所有副本的乘积。第九章证明了 $X$是紧致的。设 $x_n \in X$为当 $n \in S$时取值为 $x_n(S) = 1$，当 $n \notin S$时取值为 $x_n(S) = 0$的点。证明序列 $(x_n)$没有收敛的子列。（对于一个子列 $(x_{n_k})$，考察其第 $S = \{ n_2, n_4, n_6, \dots \}$个坐标。）
:::

::: exercise exr:tcpt-bicompact {level=4 source=alexandroffurysohn1924}
F烈歇（Fréchet）把一个空间称为紧的，是指它的每个无限子集都有极限点，这就是@def:tcpt-limit-point-compact中的极限点紧性。亚历山德罗夫和乌雷松把一个空间称为双紧的，是指它的每个开覆盖都有有限子覆盖。读懂他们论文中的定义。然后证明：对具有可数基的豪斯多夫空间，这两种概念一致。（有了可数基，每个开覆盖都有可数子覆盖；然后使用@thm:tcpt-variants。）
:::

::: exercise exr:tcpt-alexandroff {level=4 source=alexandroff1924}
兰兰在一篇关于局部紧空间可度量化的论文中引入了添加点的概念。设$X$为一个局部紧的豪斯多夫空间，其一指点紧化$X^*$是可度量化的，带有度量$d$。证明$X$是可度量化的，并且$X$是紧集$K_n = \{ x \in X : d(x, \infty) \ge 1/n \}$的并集。找出一个局部紧的度量空间，其一指点紧化不可度量化。
:::
