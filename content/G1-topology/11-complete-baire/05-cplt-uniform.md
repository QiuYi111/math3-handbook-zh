---
title: 紧致空间
---

拓扑说明点与某一点之间的接近关系。它并不说明两组点之间距离相等的情况，因此柯西序列、一致连续性和完备性需要这种概念。度量通过集合$\{ (x, y) : d(x, y) < \varepsilon \}$来表达这一点。统一空间保留这些集合，但省略了具体的数值。

对于关系$U, V \subseteq X \times X$，记$U^{-1} = \{ (y, x) : (x, y) \in U \}$，记$V \circ V = \{ (x, z) : (x, y), (y, z) \in V \text{ for some } y \}$，并用$\Delta_X = \{ (x, x) : x \in X \}$表示对角线。

::: definition def:cplt-uniform-space (紧致空间)
集合$X$上的一个**一致结构**是$X \times X$上的一个滤子$\mathcal{U}$，它具有下列性质。

1. 每个$U \in \mathcal{U}$包含$\Delta_X$。
2. 如果$U \in \mathcal{U}$，那么$U^{-1} \in \mathcal{U}$。
3. 对每个$U \in \mathcal{U}$，存在$V \in \mathcal{U}$，使得$V \circ V \subseteq U$。

具有统一结构的集合$X$称为**统一空间**。
:::

::: lean def:cplt-uniform-space
:::

::: definition def:cplt-entourage (伴生者)
一致结构$\mathcal{U}$的元素称为它的**邻近域**。对于邻近域$U$和$x \in X$，令$U[x] = \{ y : (x, y) \in U \}$。
:::

::: lean def:cplt-entourage
:::

读$(x, y) \in U$为“$x$和$y$是$U$-接近的”。条件3是三角不等式：两步长度为$V$最多相当于一步长度为$U$（@fig:cplt-entourage）。统一空间具有一个拓扑结构：当集合$N$是$x$的邻域时，意味着$U[x] \subseteq N$对某个邻域$U$成立。@exr:cplt-uniform-topology验证了公理。统一空间之间的映射$f \colon X \to Y$在每种邻域$V$下属于$Y$时，集合$\{ (x, x') : (f(x), f(x')) \in V \}$是$X$的邻域，则该映射是均匀连续的。

::: figure fig:cplt-entourage {fig=g1-cplt-entourage width=0.85}
$\mathbb{R}$在正方形$X \times X$中的邻域。 (a) 对角线$\Delta_X$周围距离小于$\varepsilon$的带状区域$U_\varepsilon$；通过$x$的竖直切片是$U_\varepsilon[x] = (x - \varepsilon, x + \varepsilon)$。 (b) 一个邻域$V$具有$V \circ V \subseteq U$：宽度为一半的带状区域。
:::

::: proposition prop:cplt-metric-uniform (度量的一致结构)
设$(X, d)$为一个度量空间，设$U_\varepsilon = \{ (x, y) : d(x, y) < \varepsilon \}$。包含某些$U_\varepsilon$且满足$\varepsilon > 0$的集合构成一个均匀结构。其拓扑是度量拓扑，两个度量空间之间的均匀连续映射正是N3中的映射。
:::

::: proof
集合$U_\varepsilon$构成一个滤子基，因为$U_\varepsilon \cap U_\delta = U_{\min(\varepsilon, \delta)}$。每个集合都包含$\Delta_X$，每个集合都是对称的，并且由三角不等式得$U_{\varepsilon/2} \circ U_{\varepsilon/2} \subseteq U_\varepsilon$。集合$U_\varepsilon[x]$就是球$B(x, \varepsilon)$，所以邻域就是度量拓扑中的邻域。$f$的条件是说：对每个$\varepsilon > 0$，存在$\delta > 0$，使得当$d(x, x') < \delta$时$d(f(x), f(x')) < \varepsilon$。这就是一致连续性。
:::

::: lean prop:cplt-metric-uniform
:::

等价的度量可能产生不同的均匀结构。在$(0, 1)$中，第1节的度量$\rho$使映射$h$是均匀连续的，而通常的度量则不是。因此，均匀结构包含了拓扑的信息，但比度量信息更少。

::: proposition prop:cplt-group-uniform (拓扑群的一致结构)
设$G$为一个拓扑群，其单位元为$e$。对于$e$的一个邻域$V$，定义$U_V = \{ (x, y) : x^{-1} y \in V \}$。包含某个$U_V$的集合构成$G$上的均匀结构，其拓扑是$G$的拓扑。
:::

::: proof
集合$U_V$构成一个滤子基，因为$U_V \cap U_W = U_{V \cap W}$。每个集合都包含$\Delta_G$，因为$e \in V$。我们有$U_V^{-1} = U_{V^{-1}}$，因为$y^{-1} x = (x^{-1} y)^{-1}$；并且$V^{-1}$是$e$的邻域，因为取逆映射是连续的。乘法在$(e, e)$处连续，所以存在$e$的邻域$W$，使得$W W \subseteq V$。如果$x^{-1} y \in W$且$y^{-1} z \in W$，那么$x^{-1} z = (x^{-1} y)(y^{-1} z) \in V$，所以$U_W \circ U_W \subseteq U_V$。最后，$U_V[x] = x V$，且由$x$进行的左平移是同胚，因此集合$x V$就是$x$的邻域。
:::

## 柯西滤子与完备性

一个度量空间中的序列$(x_n)$是柯西序列，当且仅当对每一个$\varepsilon$，某个尾部$\{ x_n : n \ge N \}$中所有点对都在$U_\varepsilon$内。滤子替代了尾部。

::: definition def:cplt-cauchy-filter (柯西滤子)
一致空间$X$上的滤子$\mathcal{F}$叫做**柯西滤子**，如果对每个环绕$U$，存在$A \in \mathcal{F}$，使得$A \times A \subseteq U$。当每个柯西滤子都收敛时，空间$X$称为完备的。
:::

::: lean def:cplt-cauchy-filter
:::

收敛滤子是柯西滤子。设 $\mathcal{F} \to x$（@def:fil-filter-limit），且设 $U$为一个邻域。取一个对称邻域 $V$，满足 $V \circ V \subseteq U$，例如 $W \cap W^{-1}$，其中 $W$满足 $W \circ W \subseteq U$。则 $A = V[x]$是 $x$的一个邻域，因此 $A \in \mathcal{F}$，$A$中的任意两点是 $V \circ V$-接近的。

::: proposition prop:cplt-metric-complete (完整的两个含义)
一个度量空间作为一致空间是完备的，当且仅当它的每个柯西序列都收敛。
:::

::: proof
设该空间作为一致空间是完备的，并设$(x_n)$是柯西序列。该序列的尾部构成一个滤子基，它生成的滤子是柯西滤子。它收敛到某个$x$，所以以$x$为中心的每个球都包含一个尾部，且$x_n \to x$。反之，设每个柯西序列都收敛，并设$\mathcal{F}$是柯西滤子。选取$A_n \in \mathcal{F}$，使$A_n \times A_n \subseteq U_{1/n}$，并取$x_n \in A_1 \cap \dots \cap A_n$。对$m \ge n$，点$x_m$和$x_n$都在$A_n$中，所以$d(x_m, x_n) < 1/n$，并且对某个$x$有$x_n \to x$。集合$A_n$中的每个点与$x_n$的距离都在$1/n$以内，所以$A_n \subseteq B(x, 1/n + d(x_n, x))$，而这个球属于$\mathcal{F}$。它的半径趋于$0$，所以以$x$为中心的每个球都属于$\mathcal{F}$，从而$\mathcal{F} \to x$。
:::

::: lean prop:cplt-metric-complete
:::

所以，拓扑群有自己的柯西滤子和自己的完备性，不需要度量。加法群$\mathbb{Q}$不完备，它的完备化是$\mathbb{R}$。一致空间的拓扑具有@def:ury-completely-regular的分离性质，并且它恰好当邻近域的交为$\Delta_X$时才是$T_1$拓扑。反之，每个完全正则空间都具有一个给出其拓扑的一致结构@engelking1989。图@fig:cplt-classes展示了三种结构。

::: figure fig:cplt-classes {fig=g1-cplt-classes width=0.8}
从度量到拓扑。度量赋予均匀结构；均匀结构加上$T_1$拓扑，就得到完全正则拓扑。每条箭头都表示丢失了一些信息：在$(0, 1)$上，两个度量可以给出相同的拓扑，却给出不同的均匀结构。每个完全正则拓扑都来自一个均匀结构，但只有可度量化的拓扑才来自一个度量。群$\{ 0, 1 \}^{\mathbb{R}}$有均匀结构，却没有相容的度量。
:::

::: check chk:cplt-uniform
1. 证明$\{ (x, y) \in \mathbb{R}^2 : |x - y| < 1 + |x| \}$是$\mathbb{R}$的度量均匀结构中的一个周围。
2. 在群$(\mathbb{R}, +)$中，$V = (-1, 1)$对应的周围$U_V$是什么？
3. 在集合$X$上，所有包含$\Delta_X$的集合构成的族是均匀结构吗？这个族的拓扑是什么？
:::
