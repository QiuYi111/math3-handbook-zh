---
title: 练习
---

::: exercise exr:sax-finite-five {level=1}
在$X = \{ a, b, c \}$中考虑这五种拓扑，由它们的开集给出：

1. 所有子集；
2. $\varnothing$ 和 $X$；
3. $\varnothing$，$\{ a \}$和$X$；
4. $\varnothing$，$\{ a \}$，$\{ a, b \}$和$X$；
5. $\varnothing$，$\{ a \}$，$\{ b, c \}$和$X$。

对每一种拓扑，说明它是否是$T_0$空间、$T_1$空间，点与闭集是否分别位于不相交的开集中，以及不相交的闭集是否如此。
:::

::: exercise exr:sax-cofinite-meet {level=1}
设$X$为一个无限集，配备余有限拓扑。证明$X$中任意两个非空开集必有交集。推得$X$是$T_1$空间，但不是豪斯多夫空间。
:::

::: exercise exr:sax-sorgenfrey-sequences {level=1}
证明：在Sorgenfrey线中，$x_n \to x$当且仅当 $x_n \to x$在$\mathbb{R}$中，且对所有充分大的$n$都有$x_n \ge x$。序列$1/n$、$-1/n$和$(-1)^n/n$中哪些在Sorgenfrey线中收敛于$0$？
:::

::: exercise exr:sax-t1-closed-proof {level=2}
证明 @prop:sax-t1-closed。
:::

::: exercise exr:sax-subspace-regular {level=2}
设$A$是正则空间$X$的一个子空间。证明$A$是正则的。（$A$的闭集是形如$F \cap A$的集合，其中$F$在$X$中闭。）
:::

::: exercise exr:sax-second-countable-proof {level=2}
证明@thm:sax-second-countable的第一部分。对于Lindelöf性质，设$\mathcal{U}$是一个开覆盖，对每个位于$\mathcal{U}$中某个集合内的基本集，选取其中一个集合。
:::

::: exercise exr:sax-rr-not-first {level=2}
设$\mathbb{R}^{\mathbb{R}}$是$\mathbb{R}$的若干个副本的乘积，每个实数对应一个副本，配备乘积拓扑。证明它在零函数处不是第一可数的。由此推得它不是可度量的。
:::

::: exercise exr:sax-closed-subspace-normal {level=2}
证明正规空间的闭子空间是正规的。然后证明摩尔平面中满足$y > 0$的点组成的开子空间是正规的，尽管摩尔平面本身不是正规的。
:::

::: exercise exr:sax-k-line-row {level=2}
找出@fig:sax-table的表中对应@ex:sax-k-line的该空间的那一行。
:::

::: exercise exr:sax-classify-compute {level=2 compute=true}
使用程序@alg:sax-classify。

1. 在四个点上运行，并检查$355$、$219$、$1$、$15$和$255$的@fig:sax-finite的计数。
2. 证明：有限空间把点与闭集分离，当且仅当集合$U_x$是空间的一个划分的块。（若$y \in U_x$且$x \notin U_y$，则把$y$与$\{ x \}$的闭包分离。）由此推出这些计数是贝尔数$1, 2, 5, 15, 52$。
:::

::: exercise exr:sax-lean {level=2 lean=true}
在Lean中使用Mathlib，证明：$T_1$空间中每个有限集都是闭集，且若一个空间可嵌入到一个正规空间中，则该空间是正规的。这些命题在`s.Finite → IsClosed s`下成立，在`[T1Space X]`下成立；以及`Topology.IsClosedEmbedding f → NormalSpace X`在`f : X → Y`和`[NormalSpace Y]`下成立。Mathlib的`NormalSpace`不包含条件$T_1$。
:::

::: lean exr:sax-lean
:::

::: exercise exr:sax-well-ordered-1c {level=3}
证明$[0, \omega_1)$是第一可数的，且$[0, \omega_1]$在点$\omega_1$处不是第一可数的。
:::

::: exercise exr:sax-moore-regular {level=3}
证明摩尔平面是正则的。（在轴上的点处，证明半径为$r/2$的基本集的闭包包含于半径为$r$的基本集。）
:::

::: exercise exr:sax-lindelof-compact-product {level=3}
设$X$是一个 Lindelöf 空间，$K$是一个紧空间。证明$X \times K$是一个 Lindelöf 空间。（使用管状引理，@thm:tcpt-tube。）为什么这不与@prop:sax-sorgenfrey-plane矛盾？
:::

::: exercise exr:sax-jones {level=4 source=jones1937}
Jones陈述他的引理时针对的是可分且正规的空间。阅读他论文中的陈述。假设$2^{\aleph_1} > 2^{\aleph_0}$成立，这一命题是集合论公理无法判定的。证明：此时可分正规空间的每个闭离散子集都是可数的。@thm:sax-jones的证明中哪一步用到了$D$是闭的？
:::

::: exercise exr:sax-sorgenfrey {level=4 source=sorgenfrey1947}
Sorgenfrey在一篇关于乘积的短文中定义了他的直线。阅读该文。然后不使用Jones引理证明：Sorgenfrey平面不是正规的。设$A$为点$(x, -x)$的集合，其中$x$为有理数；$B$为其中$x$为无理数的点的集合。假设$U \supseteq A$与$V \supseteq B$不相交且都是开集。对每个无理数$x$，选取$n$使得$[x, x + 1/n) \times [-x, -x + 1/n) \subseteq V$成立，并令$K_n$为所有具有此$n$的$x$的集合。利用@thm:baire-category找出$n$，以及一个区间，使$K_n$在其中稠密，从而得出矛盾。
:::
