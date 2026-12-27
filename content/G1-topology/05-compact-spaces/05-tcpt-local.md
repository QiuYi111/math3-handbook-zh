---
title: 局部紧致性
---

直线$\mathbb{R}$不是紧致的，但其中每个点都有紧邻域$[x - 1, x + 1]$。数学分析中的许多空间在这个意义上是局部紧致的。

::: definition def:tcpt-locally-compact (局部紧致空间)
拓扑空间$X$称为**局部紧空间**，是指$X$的每个点$x$都有开集$U$和紧集$K$，满足$x \in U \subseteq K$。
:::

::: lean def:tcpt-locally-compact
:::

每个紧致空间都是局部紧致的，取$K = X$即可。$\mathbb{R}^n$也是局部紧致的；每个离散空间，以及$\mathbb{R}^n$的每个开子集或闭子集，也都是局部紧致的。空间$\mathbb{Q}$不是局部紧致的。假设存在$0 \in U \subseteq K$，其中$U$是开集，$K$是紧集。那么$U$包含一个集合$(-\varepsilon, \varepsilon) \cap \mathbb{Q}$。取一个无理数$\delta < \varepsilon$。集合$[-\delta, \delta] \cap \mathbb{Q}$在$\mathbb{Q}$中是闭集，并且包含在$K$中，所以由@thm:tcpt-closed-subset可知，它应当是紧致的。但它不是：在$\mathbb{R}$中趋于$\delta$的、由它自己的点组成的序列，在它里面没有收敛的子序列，这与@thm:cpt-sequential-equivalence矛盾。

一个局部紧致的豪斯多夫空间若不紧致，则仅缺少一点。我们添加一个点，称为$\infty$，并将$\infty$的邻域定义为紧集的补集。

::: definition def:tcpt-one-point (一点紧致化)
设$X$是拓扑空间，$\infty$是不在$X$中的一个点。在$X^* = X \cup \{ \infty \}$上，如果一个集合是$X$的开集，或者形如$X^* \setminus K$，其中$K$是$X$中的闭紧子集，就称它为开集。空间$X^*$称为$X$的**一点紧致化**。
:::

::: lean def:tcpt-one-point
:::

::: theorem thm:tcpt-one-point (一点紧化)
设$X$是一个拓扑空间。

1. @def:tcpt-one-point的开集构成$X^*$上的一个拓扑。空间$X^*$是紧致的，而$X$是它的开子空间。
2. 如果$X$是局部紧致的豪斯多夫空间，那么$X^*$是豪斯多夫空间。
3. 设$X$是局部紧致的豪斯多夫空间，$Y$是紧致的豪斯多夫空间，并设$p \in Y$。如果$h \colon X \to Y \setminus \{ p \}$是同胚，那么$h$和$\infty \mapsto p$给出同胚$X^* \to Y$。
:::

::: proof
1. 空集与$X^* = X^* \setminus \varnothing$都是开集。第二类集合$(X^* \setminus K_1) \cap (X^* \setminus K_2) = X^* \setminus (K_1 \cup K_2)$的两个这样的集合，以及有限个闭紧集的并集，是闭且紧的。若$U$在$X$中是开集，则$U \cap (X^* \setminus K) = U \setminus K$在$X$中是开集。对于并集，$X$中开集的并集在$X$中是开集。集合$X^* \setminus K_i$的并集是$X^* \setminus \bigcap_i K_i$，而$\bigcap_i K_i$在每个$K_i$中是闭集，因此由@thm:tcpt-closed-subset可知它是紧集。最后$(X^* \setminus K) \cup U = X^* \setminus (K \setminus U)$，且$K \setminus U$是闭且紧的。两类开集的并集归结为这些情形。$X$内的$X^*$中开集，就是$X$中的开集，因此$X$是开子空间。给定$X^*$的一个开覆盖，其中有集合$X^* \setminus K$包含$\infty$，再加有限多个集合就能覆盖$K$。
2. $X$的两个点分别位于$X$中两个不相交的开集里。对于$x \in X$和$\infty$，取开集$U$和紧集$K$，满足$x \in U \subseteq K$。由@thm:tcpt-compact-closed可知，集合$K$是闭集，因此$U$和$X^* \setminus K$是分别包含$x$和$\infty$的不相交开集。
3. 设$g \colon X^* \to Y$为所述的双射。集合$V \subseteq Y$（其中$p \notin V$）在$Y$中是开集，当且仅当它在$Y \setminus \{ p \}$中是开集，即当且仅当$g^{-1}(V)$在$X$中是开集。设$p \in V$，并设$C = Y \setminus V$。若$V$是开集，则$C$在$Y$中是闭集，所以它是紧集，于是$g^{-1}(C) = h^{-1}(C)$是$X$的紧子集；因为$X$是豪斯多夫空间，所以它是闭集。若$g^{-1}(C)$是紧集，则$C = h(g^{-1}(C))$也是紧集，并且它在豪斯多夫空间$Y$中是闭集。因此，$V$是开集当且仅当$g^{-1}(V) = X^* \setminus g^{-1}(C)$是开集，所以$g$是同胚。
:::

::: lean thm:tcpt-one-point
:::

当$X$是紧集时，集合$X^* \setminus X = \{ \infty \}$是开集，且$\infty$是孤立点。因此，这种构造只对非紧空间有意义。于是$X$在$X^*$中稠密，因为包含$\infty$的每个开集都与$X$相交。

::: proposition prop:tcpt-sphere (球面)
对于$n \ge 1$，$\mathbb{R}^n$的一点紧化与球面$S^n = \{ (u, v) \in \mathbb{R}^n \times \mathbb{R} : |u|^2 + v^2 = 1 \}$是同胚的。
:::

::: proof
设$N = (0, 1)$为北极点。从$S^n \setminus \{ N \}$到$\mathbb{R}^n$的映射$\sigma(u, v) = u / (1 - v)$是连续的。如同@prop:tmap-stereographic中处理$n = 1$的情形，直接计算可知它是双射，其逆映射也连续
$$ \tau(t) = \Big( \frac{2 t}{|t|^2 + 1}, \frac{|t|^2 - 1}{|t|^2 + 1} \Big) . $$
球在$\mathbb{R}^{n + 1}$中是闭且有界的，因此它是紧的豪斯多夫空间。@thm:tcpt-one-point的第3部分适用于$\tau$。
:::

::: lean prop:tcpt-sphere
:::

@fig:tcpt-sphere展示了$n = 2$的映射。平面中远离$0$的点映到球面上靠近$N$的点，因此无穷远点映到$N$。当$n = 2$时，这就是复分析中的黎曼球面。

::: figure fig:tcpt-sphere {fig=g1-tcpt-sphere width=0.8}
从北极点$N$作球极投影。从$N$出发、经过平面上一点$t$的直线，与球面相交于另一点$\tau(t)$。以$0$为圆心、半径为$1/2$、$1$、$2$的圆，映为球面上的圆，这些圆越来越靠近$N$。
:::

另一个例子是赋予离散拓扑的$\mathbb{N}$。它的紧集就是有限集，因此包含$\infty$的开集是那些包含$\infty$和除有限多个数以外所有数的集合。$L = \{ 1/n : n \ge 1 \} \cup \{ 0 \}$是$\mathbb{R}$的紧子空间，并且是豪斯多夫空间；$n \mapsto 1/(n + 1)$是从$\mathbb{N}$到$L \setminus \{ 0 \}$的同胚。由定理第3部分可知，$\mathbb{N}^*$与$L$同胚，如@fig:tcpt-onepoint-n所示。

::: figure fig:tcpt-onepoint-n {fig=g1-tcpt-onepoint-n width=0.9}
上图：离散空间$\mathbb{N}$，在其右侧加上点$\infty$。下图：子空间$\{ 1/n \} \cup \{ 0 \}$⊂$\mathbb{R}$。映射$n \mapsto 1/(n + 1)$与$\infty \mapsto 0$合起来是同胚；包含$\infty$的开集包含除有限多个点以外的所有点。
:::

::: check chk:tcpt-local
1. $[0, 1) \cup \{ 2 \}$作为$\mathbb{R}$的子空间，是局部紧致的吗？
2. 描述$[0, 1)$的一点紧化。
3. 直接由@def:tcpt-one-point证明$\mathbb{N}^*$是豪斯多夫空间。
:::
