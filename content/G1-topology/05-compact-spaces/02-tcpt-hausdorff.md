---
title: 豪斯多夫空间与紧集
---

在度量空间中，两个不同的点$x$和$y$位于半径为$d(x, y)/2$的不相交的球内。许多关于紧度量空间的证明都使用这一事实，但拓扑空间未必具备这一性质。

::: definition def:tcpt-hausdorff (豪斯多夫空间)
拓扑空间$X$称为**豪斯多夫空间**，是指对$X$中任意两个不同的点$x$和$y$，都存在不相交的开集$U$和$V$，使得$x \in U$且$y \in V$。
:::

::: lean def:tcpt-hausdorff
:::

每个度量空间都是豪斯多夫空间，豪斯多夫空间的每个子空间也是豪斯多夫空间。Sorgenfrey 直线是豪斯多夫空间，因为它的拓扑比$\mathbb{R}$的通常拓扑更细。下列空间不是豪斯多夫空间：

- 两个点或更多点上的平凡拓扑空间，以及西尔皮恩斯基空间；
- 一个具有余有限拓扑的无穷集，因为任意两个非空开集必相交；
- @prop:spq-two-origins中的具有两个原点的直线。

::: proposition prop:tcpt-unique-limits (极限是唯一的)
在豪斯多夫空间中，一个序列至多有一个极限。
:::

::: proof
设$x_n \to x$和$x_n \to y$带有$x \ne y$。取不相交的开集$U \ni x$和$V \ni y$。当$n$足够大时，点$x_n$位于$U$和$V$中，这是不可能的。
:::

::: lean prop:tcpt-unique-limits
:::

逆命题不成立。在余可数拓扑下，一个不可数集不是豪斯多夫空间，因为任意两个非空开集必相交。但一个序列只有在从某个下标开始恒定时才会收敛（@prop:tsp-cocountable-sequences），因此它至多有一个极限。

我们现在证明使紧集有用的性质。第一个性质无需分离。

::: theorem thm:tcpt-closed-subset (闭集)
一个闭集$F$是紧空间$X$中的紧集。
:::

::: proof
设$\mathcal{U}$是$X$的一个开集族，其并集包含$F$。将其加入开集$X \setminus F$。得到$X$的一个开覆盖，该覆盖有有限子覆盖。子覆盖中的$\mathcal{U}$的集合覆盖了$F$。
:::

::: lean thm:tcpt-closed-subset
:::

::: theorem thm:tcpt-compact-closed (紧集是闭集。)
设$X$为豪斯多夫空间，设$K \subseteq X$为紧致集，且设$x \in X \setminus K$。则存在不相交的开集$U \supseteq K$和$V \ni x$。特别地，$K$是闭集。
:::

::: proof
对每个$y \in K$取不相交的开集$U_y \ni y$和$V_y \ni x$。集合$U_y$覆盖$K$，因此其中有限多个，即$U_{y_1}, \dots, U_{y_n}$，覆盖$K$。令$U$为其并集，$V = V_{y_1} \cap \dots \cap V_{y_n}$。则$U$和$V$是开集，$K \subseteq U$，$x \in V$，且$U \cap V = \varnothing$。因此每个在$K$外的点都有一个关于它的开集避开$K$，且$X \setminus K$是开集。
:::

::: lean thm:tcpt-compact-closed
:::

@fig:tcpt-separate展示了证明过程。没有豪斯多夫性质时，该定理不成立：在无限余有限空间中，每个子集都是紧致的，且仅有有限子集和整个空间是闭集。

::: figure fig:tcpt-separate {fig=g1-tcpt-separate width=0.8}
一个紧集 $K$ 和一个位于其外的点 $x$。$K$上的每一个点 $y_i$ 都有一个开集 $U_i$，它避开以 $x$ 为中心的某个开集 $V_i$。三个集合 $U_i$ 覆盖 $K$，这三个集合 $V_i$ 的交集是关于 $x$ 的阴影区域。
:::

::: theorem thm:tcpt-image (连续像)
设$f \colon X \to Y$连续，且$K \subseteq X$紧致，则$f(K)$紧致。
:::

::: proof
设$\mathcal{V}$是$Y$中一组开集，其并集包含$f(K)$。预像$f^{-1}(V)$满足$V \in \mathcal{V}$是开集，且它们的并集包含$K$。其中有限多个，即$f^{-1}(V_1), \dots, f^{-1}(V_n)$，包含$K$。则$V_1, \dots, V_n$包含$f(K)$。
:::

::: lean thm:tcpt-image
:::

所以从紧致空间到$\mathbb{R}$的连续映射是有界的，并且具有最大值和最小值，如同@thm:mcont-extreme-value所示。其像集是$\mathbb{R}$中的一个紧致子集，因此是闭且有界的。这三个定理得出以下结果，N3 对度量空间证明了@thm:mcont-compact-bijection。

::: theorem thm:tcpt-homeomorphism (从紧致空间到另一空间的双射)
设$X$是紧致的，设$Y$是豪斯多夫空间，设$f \colon X \to Y$是连续的。则$f$是闭映射。若$f$是双射，则它是同胚。
:::

::: proof
设$F \subseteq X$是闭集。则$F$由@thm:tcpt-closed-subset知是紧集，因此$f(F)$由@thm:tcpt-image知是紧集，且由@thm:tcpt-compact-closed知是闭集。若$f$是双射，则其逆映射$g$满足$g^{-1}(F) = f(F)$对每个闭集$F$。所以$g$是连续的，且$f$是同胚。
:::

::: lean thm:tcpt-homeomorphism
:::

这个定理是证明两个空间同胚的常用方法。例如，映射$[0, 1] \to S^1$结合$t \mapsto (\cos 2\pi t, \sin 2\pi t)$将$0$与$1$连接起来，并给出从商空间$[0, 1]/\{0, 1\}$到$S^1$的连续双射。商空间是紧致的，因为它是$[0, 1]$的连续像，而$S^1$是豪斯多夫空间，因此二者同胚。两个条件都必不可少。从$[0, 1]$（带离散拓扑）到$[0, 1]$（带通常拓扑）的恒等映射是一个连续双射，其像为豪斯多夫空间。但它不是同胚，因为离散空间不是紧致的。

::: check chk:tcpt-hausdorff
1. 下列哪些空间是豪斯多夫空间：$\mathbb{Q}$，西尔皮恩斯基空间，具有余可数拓扑的$\mathbb{R}$？
2. 在具有两个原点的直线$L$中，证明集合$K = q([-1, 1] \times \{ 1 \})$是紧致的，并且$0_2$位于它的闭包中。因此$K$不是闭集。
3. 找出从$[0, 1)$到$S^1$的一个连续双射。为何@thm:tcpt-homeomorphism不适用？
:::
