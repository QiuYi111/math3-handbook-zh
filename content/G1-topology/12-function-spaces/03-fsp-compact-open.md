---
title: 紧开拓扑
---

紧收敛拓扑使用$Y$的度量。在连续映射的集合$C(X, Y)$上，有一种开集相同的拓扑，它只用到$X$和$Y$的拓扑。

::: definition def:fsp-compact-open (紧开拓扑)
设$X$和$Y$是拓扑空间。对紧的$K \subseteq X$和开的$U \subseteq Y$，令
$$ V(K, U) = \{ f \in C(X, Y) : f(K) \subseteq U \} . $$
$C(X, Y)$上的**紧开拓扑**是以这些集合为子基的拓扑。
:::

::: lean def:fsp-compact-open
:::

从现在起，除非另有说明，$C(X, Y)$都带紧开拓扑。单点集是紧的，所以集合$V(\{ x \}, U)$都是开集，紧开拓扑比$C(X, Y)$上的点态拓扑更细。@fig:fsp-opening展示了一个集合$V(K, U)$。

::: theorem thm:fsp-compact-open-metric (度量空间的紧开拓扑)
设$X$是拓扑空间，$(Y, d)$是度量空间。在$C(X, Y)$上，紧开拓扑就是紧收敛拓扑。
:::

::: proof
首先，每个$V(K, U)$对紧收敛都是开的。设$f \in V(K, U)$。集合$f(K)$是紧的，且包含在$U$中，所以它到闭集$Y \setminus U$的距离$\varepsilon$是正的，或者$U = Y$。于是$B_K(f, \varepsilon) \subseteq V(K, U)$。

其次，若$f$是连续的，则每个$B_K(f, \varepsilon)$都包含$f$的一个紧开邻域。对$x \in K$，由连续性存在开的$W_x \ni x$使$f(W_x) \subseteq B(f(x), \varepsilon/4)$。于是$f(\overline{W_x}) \subseteq \overline{B}(f(x), \varepsilon/4) \subseteq U_x$，其中$U_x = B(f(x), \varepsilon/3)$。集合$K_x = \overline{W_x} \cap K$是紧的。有限个集合$W_{x_1}, \dots, W_{x_m}$覆盖$K$，$f$属于其中
$$ W = V(K_{x_1}, U_{x_1}) \cap \dots \cap V(K_{x_m}, U_{x_m}) . $$
设$g \in W$及$y \in K$。则对某个$i$有$y \in K_{x_i}$，且$f(y)$与$g(y)$都在半径为$\varepsilon/3$的球$U_{x_i}$内。所以$d(f(y), g(y)) < 2 \varepsilon/3$，且$\sup_K d(f, g) \le 2 \varepsilon/3 < \varepsilon$。因此$W \subseteq B_K(f, \varepsilon)$。

所以一种拓扑的每个开集在另一种拓扑中也是开集。第一步对紧开拓扑的子基证明了这一点，第二步对每个点处的基本集证明了这一点。
:::

所以紧开拓扑不依赖于$Y$的度量；具有相同拓扑的两个度量给出相同的紧收敛拓扑。由@prop:fsp-comparison可知，对紧的$X$，它就是一致度量的拓扑。对离散的$X$，它就是点态拓扑，因为紧集是有限的（@exr:fsp-discrete）。

::: proposition prop:fsp-hausdorff (豪斯多夫目标空间)
如果$Y$是豪斯多夫空间，则$C(X, Y)$是豪斯多夫空间。
:::

::: proof
设 $f \ne g$，记为 $f(x) \ne g(x)$。取不相交的开集 $U \ni f(x)$ 和 $U' \ni g(x)$。则 $V(\{ x \}, U)$ 和 $V(\{ x \}, U')$ 是不相交的开集，分别包含 $f$ 和 $g$。
:::

::: lean prop:fsp-hausdorff
:::

$C(X, Y)$上的点态拓扑也是豪斯多夫的，证明相同。紧开拓扑保留了$Y$更多的结构：若$Y$是正则的，则$C(X, Y)$也是正则的（@exr:fsp-regular）。

::: check chk:fsp-compact-open
1. 在$C([0, 1], \mathbb{R})$中描述集合$V([0, 1], (0, \infty))$。它在一致度量下是开集吗？为什么？
2. 证明 $V(K, U) \cap V(K', U) = V(K \cup K', U)$。
3. 在$C(\mathbb{R}, \mathbb{R})$中，满足$f(0) = 0$的映射构成的集合是闭集吗？
:::
