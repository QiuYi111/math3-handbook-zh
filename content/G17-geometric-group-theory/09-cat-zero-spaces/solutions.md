---
title: 答案与解法
---

## 自我检测

::: answer chk:catz-opening
1. 设$p$是腿$4$的末端。另外两个端点之间的距离是$2$，它们之间的中点是内顶点。所以中线长是$4$。比较三角形的边长是$5, 5, 2$，它的中线长是$\sqrt{25 - 1} = 4.899$。
2. 如果$b, c$是另外两条边，那么@eq:catz-stewart得出$\frac{b^2 + c^2}{2} - \frac{a^2}{4} = \frac{a^2}{4}$，即$b^2 + c^2 = a^2$。这些是直角位于$p$的三角形。
:::

::: answer chk:catz-definition
1. 两边之差是$2ac$，其中$a = d(p, o)$，$c = d(y, o) \leq d(x, o)$，如同@prop:catz-examples的证明。它等于$0$当且仅当$p = o$或$y = o$，也就是当$p \in [x, y]$或$y \in [p, x]$时。交换$x$和$y$，就再加上$x \in [p, y]$这一情形。所以，等式恰好当三点在同一条测地线上时成立。
2. 由@eq:catz-cn得$d(p, m)^2 \leq 1.21 - 1 = 0.21$，所以$d(p, m) \leq 0.458$。在平面中，这个值可以取到。
:::

::: answer chk:catz-centres
1. 四个角的中心是正方形的中心，半径等于对角线的一半。对于三脚架，最大距离是$5$，位于腿$2$和$3$的两端之间。该距离的中点位于腿$3$上，距离内顶点为$0.5$。腿$1$的末端到该点的距离为$1.5$。因此，这一点就是中心，半径为$2.5$。
2. 从$x$到$C$中任一点的路径，第一次遇到$C$时都在同一个点，这个点就是$\pi(x)$。对$y \in C$，有$d(x, y) = d(x, \pi(x)) + d(\pi(x), y)$。当且仅当$y = \pi(x)$时，这个和的平方才等于平方之和，因为$x \neq \pi(x)$。
:::

::: answer chk:catz-link
1. 三个三角形在同一个顶点相接，因此该边链的长度为$3 \cdot \frac\pi3 = \pi$。对于其他三角形，四个角的和为$4\pi$，且共有四个顶点。所以至少有一个顶点的边链长度不超过$\pi$，而该值小于$2\pi$。
2. 单词$taTAA$的角依次是$t^+a^-$、$a^+t^+$、$t^-a^+$、$a^-a^+$和$a^-t^-$。回路$a^-, a^+, t^+, a^-$有三条边。正五边形的每个角是$\frac{3\pi}{5}$，所以长度是$\frac{9\pi}{5} < 2\pi$。
:::

::: answer chk:catz-isometries
1. 旋转有$\ell(g) = 0$，并且$\operatorname{Min}(g) = \{ 0 \}$。螺旋运动把距$z$轴$\rho$的点移动$\sqrt{2\rho^2 + 1}$。所以$\ell(g) = 1$，而$\operatorname{Min}(g)$是$z$轴。
2. 不。我们有 $d((z, t), g(z, t))^2 = d(z, z + 1)^2 + 1$。下确界是 $1$，由 @ex:catz-isometries的第3部分可知。没有点取到这个值，因为 $z \mapsto z + 1$没有不动点。
:::

::: answer chk:catz-strips
1. 设$c'$平行于$c$。$T \times \mathbb{R}$中的测地线是唯一的，所以直线的两个坐标都有恒定速度（@prop:catz-examples，@prop:catz-geodesics）。因此，$c'(t)$的第二个坐标是$t$的仿射函数。它有界，所以是常数。于是第一个坐标是$T$中的一条直线，并且始终靠近$c$。树中的两条平行线有相同的像。所以平行线是集合$c \times \{ s \}$，其中$s \in \mathbb{R}$，而$X_c$是平面$c \times \mathbb{R}$。
2. 当$g = h$时，集合$\operatorname{Min}(h)$是一条直线。所以$Y$是一个点，$h' = \mathrm{id}$且$\tau(h) = 1$。正方形$h^2$是平移$2$，所以$\operatorname{Min}(h^2)$是整个平面，且$Y = \mathbb{R}$。这里$h'(y) = -y$，$\tau(h) = 1$。
:::

::: answer chk:catz-torus
1. $\tau$的核是有限的。由于$A$没有挠元素，因此它是平凡的。
2. 该群在$\mathbb{H}^2$上实现几何作用。由@cor:catz-flat-planes可知，子群$\mathbb{Z}^2$会给出$\mathbb{H}^2$的一个子集，该子集与$E^2$等距。但$\mathbb{H}^2$中不含正宽度的平坦带。另一个原因是@cor:hypg-no-plane。
3. 由定理，$E^m$包含一个与$E^n$等距的子集，所以$n \leq m$。
:::

::: answer chk:catz-groups
1. 第一种是可能的。在作用于$\mathbb{R}$的无限二面体群中，平移$t \mapsto t + 1$被$t \mapsto -t$共轭到它的逆。第二种是不可能的。由$\ell(g) = \ell(g^3) = 3\ell(g)$可得$\ell(g) = 0$，但由@prop:catz-geometric有$\ell(g) > 0$。
2. 它包含$\langle a, t \rangle \cong \mathbb{Z}^2$，而双曲群没有这样的子群（@cor:hypg-no-plane）。
:::

::: answer chk:catz-computing
1. 每个角都将$a$的末端连接到其起点。因此，该图有两个顶点，它们之间有三条长度为$\frac\pi3$的边。最短的环包含两条边，其长度为$\frac{2\pi}{3}$。
2. 离$0$最远的点是$1$，所以$x_2 = \frac12$。现在两个点距离相等。如果取$0$，则$x_3 = \frac12 - \frac13 \cdot \frac12 = \frac13$。离它最远的点是$1$，且$x_4 = \frac13 + \frac14 \cdot \frac23 = \frac12$。如果取$1$，则$x_3 = \frac23$，再次得到$x_4 = \frac12$。
:::

## 练习题

::: solution exr:catz-tripod
两端点彼此间的距离分别为$3$、$4$和$5$。设$o$为内顶点。

- 从腿$1$的端点出发：边$5$的中点在腿$3$上，到$o$的距离为$0.5$。中线为$1.5$。在平面中为$\sqrt{\frac{9 + 16}{2} - \frac{25}{4}} = 2.5$。
- 从腿$2$的端点出发：边$4$的中点在腿$3$上，到$o$的距离为$1$。中线为$3$。在平面中为$\sqrt{\frac{9 + 25}{2} - \frac{16}{4}} = \sqrt{13} = 3.606$。
- 从腿$3$的端点出发：边$3$的中点在腿$2$上，到$o$的距离为$0.5$。中线为$3.5$。在平面里，它是$\sqrt{\frac{16 + 25}{2} - \frac94} = \sqrt{18.25} = 4.272$。

三角形中的每条中线都更短。
:::

::: solution exr:catz-circle
设$x$和$y$为对径点，设$m$和$p$为它们之间两段弧的中点。这两段弧均为测地线，长度为$\frac L2$，且$m$是其中一段的中点。我们有$d(p, x) = d(p, y) = \frac L4$。因此@eq:catz-cn的右边是$\frac{L^2}{16} - \frac14 \cdot \frac{L^2}{4} = 0$，但$d(p, m) = \frac L2$。
:::

::: solution exr:catz-max-norm
$(0, 0)$和$(2, 0)$的中点$(u, s)$满足$\max(|u|, |s|) \leq 1$和$\max(|2 - u|, |s|) \leq 1$。因此$u = 1$且$|s| \leq 1$，并且所有这些点都是中点。对于每个满足$|s| \leq 1$的$s$，从$(0, 0)$到$(1, s)$的线段与从那里到$(2, 0)$的线段构成一条测地线。因此两点之间的测地线不唯一，由@prop:catz-geodesics可知该空间不是CAT(0)。
:::

::: solution exr:catz-tree-lengths
元素$a$使顶点$a^n$沿一条直线移动，每个顶点都移到下一个。因此由@prop:catz-axis可得$\ell(a) = 1$，这条直线就是轴。

元素$ab$的轴经过顶点$\dots, b^{-1}, 1, a, ab, aba, abab, \dots$。它将$1$移到$ab$，所以$\ell(ab) = 2$。

元素$aba^{-1}$与$b$共轭。由@eq:catz-conjugate可得$\ell(aba^{-1}) = \ell(b) = 1$，且该轴是$b$的轴在$a$作用下的像。它经过顶点$ab^n$，其中$n \in \mathbb{Z}$。
:::

::: solution exr:catz-convex-subset
设$C \subseteq X$为凸的。对$x, y \in C$，$X$的测地线$[x, y]$位于$C$中。因此$C$是测地空间，其三角形都是$X$中的三角形，距离相同，比较三角形也相同。所以它们都是细的。

去掉半径为$r$的开圆盘后的平面不是CAT(0)空间。设$x$和$y$为边界圆上的对径点。从$x$到$y$经过圆盘外部的每条路径长度至少为$\pi r$，因为到闭圆盘的最近点映射不会使路径变长。两个半圆都具有这个长度。因此，存在两条从$x$到$y$的测地线。
:::

::: solution exr:catz-limit
设 $a_n = d(x, g^nx)$。则 $a_{n+k} \leq a_n + a_k$，因为 $d(g^nx, g^{n+k}x) = a_k$。固定 $k \geq 1$，并将 $n = qk + r$ 写成 $0 \leq r < k$ 的形式。则 $a_n \leq qa_k + a_r$。除以 $n$，并令 $n \to \infty$。我们看到，数列 $\frac{a_n}{n}$ 的任何极限点都不大于 $\frac{a_k}{k}$。这对每个 $k$ 都成立，因此极限 $L = \inf_k \frac{a_k}{k}$ 存在。

*$L \leq \ell(g)$.* 对$y \in X$，数$d(y, g^ny)$和$a_n$相差至多$2d(x, y)$。因此对$y$得到相同的极限$L$，且$L \leq d(y, gy)$。对$y$取下确界。

*$\ell(g) \leq L$.* 设$m$为$[x, gx]$的中点。则$gm$是$[gx, g^2x]$的中点。两条测地线有共同端点$gx$，所以@eq:catz-convex给出$d(m, gm) \leq \frac12 d(x, g^2x)$。因此对每个$x$都有$\ell(g) \leq \frac12 d(x, g^2x)$，从而$\ell(g) \leq \frac12 \ell(g^2)$。由归纳法
$$ \ell(g) \leq 2^{-k}\ell(g^{2^k}) \leq 2^{-k}d(x, g^{2^k}x) . $$
当$k \to \infty$时，右边趋近于$L$。
:::

::: solution exr:catz-convex-distance
设$w$为对角线$[x, y']$上取分数$t$处的点。测地线$[x, y]$和$[x, y']$有相同的起点，所以由@prop:catz-geodesics的证明的第一部分得$d(z, w) \leq t\,d(y, y')$。测地线$[x, y']$和$[x', y']$有相同的终点。倒着走一遍，它们给出$d(w, z') \leq (1 - t)\,d(x, x')$。两个不等式相加即得@eq:catz-convex。

现在设$x, y \in X$，设$z$为$[x, y]$上取分数$t$处的点，并设$\epsilon > 0$。用$d(\cdot, C)$表示到$C$的距离。选取$x', y' \in C$，满足$d(x, x') \leq d(x, C) + \epsilon$和$d(y, y') \leq d(y, C) + \epsilon$。点$z'$位于$[x', y']$上取分数$t$处，它落在$C$中。所以
$$ d(z, C) \leq d(z, z') \leq (1 - t)\,d(x, C) + t\,d(y, C) + \epsilon . $$
这对每个 $\epsilon > 0$都成立。
:::

::: solution exr:catz-genus-two
第一个字给出$p = aba^{-1}$，第三个字给出$q = cdc^{-1}$。把三个正方形沿$p$和$q$粘合。结果是一个八边形，它的字是
$$ aba^{-1}b^{-1}cdc^{-1}d^{-1} . $$
由@prop:svk-surfaces，这是亏格为$2$的曲面，八边形的所有角都成为同一个点。$p$和$q$的四个端点也是八边形的角，因此该曲面只有一个顶点。三个正方形在那里共有$12$个角。所以链环是一条长度为$12 \cdot \frac\pi2 = 6\pi$的环路。

设一个亏格为$g$的闭曲面有$F$个正方形，$V$个顶点和$E = 2F$条边。则$V - E + F = V - F = 2 - 2g$。若每个顶点至少有五个正方形相接，则$4F \geq 5V$。因此$4(V + 2g - 2) \geq 5V$，即$V \leq 8(g - 1)$。对于亏格为$2$的曲面，顶点数最多为$8$。

这个数是可以达到的。对亏格$2$，沿字$abcd$、$AeCf$、$ghij$、$kHIl$、$mnop$、$FLqr$、$RMNs$、$OtGD$、$PEJT$和$KBSQ$粘合十个正方形，其中大写字母表示对应小写字母的逆。有$8$个顶点，每个顶点处有五个正方形。一个$g - 1$层的连通覆盖是亏格为$g$、有$8(g - 1)$个顶点的曲面。
:::

::: solution exr:catz-two-trees
$F$在$T$上的作用具有几何意义。对紧致的$K$，若$FK = T$，则集合$K \times K$是紧致的，且它的像覆盖$T \times T$。一个$T \times T$的球位于一个球的乘积$B \times B'$中。若$(u, v)$把$B \times B'$移到与它相交的集合，则$uB \cap B \neq \emptyset$且$vB' \cap B' \neq \emptyset$。这仅对有限多对$(u, v)$成立。

这样的子群存在当且仅当$c$和$c'$是元素$w, w' \in F$的轴。

- 如果它们是的，那么$\langle w \rangle \times \langle w' \rangle \cong \mathbb{Z}^2$以两个方向的平移作用在$c \times c'$上。商空间是一个环面。
- 设$A$作用在$c \times c'$上，商是紧致的，并设$U$为$A$到第一个因子的投影。每个$u \in U$都把$c$映到自身，且$U$在$c$上有紧致的商。所以$U$包含某个$u \neq 1$。由于$F$自由作用在$T$上，$u$在$c$上没有不动点。所以它不是$c$的反射而是平移，且$c$是$u$的轴。对$c'$也同样成立。

群 $F$是可数的，因此仅存在可数个直线作为轴。但经过顶点 $1$的直线有不可数多个。所以大多数平面 $c \times c'$不属于任何子群 $\mathbb{Z}^2$。
:::

::: solution exr:catz-central
设$G$几何地作用在CAT(0)空间$X$上。由@prop:catz-geometric，$z$是双曲的。所有$g \in G$都与$z$可交换。由@cor:catz-min，对一切$g \in G$都有$\operatorname{Min}(z) = Y \times \mathbb{R}$和$g(y, t) = (g'(y), t + \tau(g))$。因此$\tau \colon G \to \mathbb{R}$是同态，且$\tau(z) = \ell(z) > 0$。

群$G$是有限生成的，所以$\tau(G)$是$\mathbb{R}$的有限生成子群。它没有挠元，所以同构于$\mathbb{Z}^m$（@thm:fab-structure）。$\tau(z)$的$m$个坐标中有一个不是$0$。这个坐标是一个同态$\varphi \colon G \to \mathbb{Z}$，且$k = \varphi(z) \neq 0$。

设$N$为$\varphi$和$H = \varphi^{-1}(k\mathbb{Z})$的核。$H$在$G$中的指数至多为$|k|$。若$h \in H$且$\varphi(h) = jk$，则$hz^{-j} \in N$。又有$N \cap \langle z \rangle = 1$，且$z$与$N$可交换。所以$H = N \times \langle z \rangle$。

在海森堡群中，$z = [x, y]$是无穷阶的中心元素。每个到$\mathbb{Z}$的同态都把交换子映到$0$。所以这个群不是CAT(0)群。
:::

::: solution exr:catz-braids
*表示。* 在$B_3$中令$x = \sigma_1\sigma_2\sigma_1$，$y = \sigma_1\sigma_2$。则
$$ y^3 = \sigma_1\sigma_2\sigma_1(\sigma_2\sigma_1\sigma_2) = \sigma_1\sigma_2\sigma_1(\sigma_1\sigma_2\sigma_1) = x^2 . $$
反过来，在群$\langle x, y \mid x^2 = y^3 \rangle$中置$\sigma_1 = y^{-1}x$和$\sigma_2 = x^{-1}y^2$。则$\sigma_1\sigma_2 = y$和$\sigma_1\sigma_2\sigma_1 = x$，并且也有$\sigma_2\sigma_1\sigma_2 = x^{-1}y^2 \cdot y = x^{-1}x^2 = x$。所以这两个映射是同态，且互为逆映射。

*复形。* 取六个单位正方形排成一行，把第一个和最后一个粘起来，得到长为$6$、宽为$1$的带。把它的下边沿一个$3$边的圆周绕两圈粘合，上边沿一个$2$边的圆周绕三圈粘合。把结果记作$K$。由@thm:svk-van-kampen应用于这两个圆周的邻域，得$\pi_1(K) = \langle x, y \mid x^2 = y^3 \rangle = B_3$。

在下圆的一个顶点处，两条水平边和两条垂直边相交，每条水平边都与每条垂直边相连。在上圆的一个顶点处，有两条水平边和三条垂直边，连接方式相同。所有链的边的长度都是$\frac\pi2$，并且每条单射闭路至少包含四条边。因此$K$满足链条件。由@cor:catz-complexes，$B_3$在CAT(0)空间$\widetilde K$上几何作用。

*乘积。* 元素$z = x^2 = y^3$与$x$和$y$交换，所以它是中心元素。$K$上的每一点都在一条长度为$6$的闭合水平路径上。这条路径穿过带一次，或绕下圆两圈，或绕上圆三圈。所有这些路径都彼此同伦。因此$z$沿长度为$6$的水平路径移动$\widetilde K$的每一点，并且对所有$p$，有$d(p, zp) \leq 6$。带中间的水平线是局部测地线，所以由@prop:catz-geodesics知它是测地线。由@prop:catz-axis得$\ell(z) = 6$。所以$\operatorname{Min}(z) = \widetilde K$，再由@cor:catz-min得$\widetilde K = Y \times \mathbb{R}$，其中直线$\{ y \} \times \mathbb{R}$是水平线。

$\widetilde K$的每条带对应$Y$中一条长度为$1$的边，圆上的每条水平线对应一个顶点。因此$Y$是一个图。它是CAT(0)空间，所以是可缩的。可缩的图是一棵树。
:::

::: solution exr:catz-solvable
设$G$在CAT(0)空间$X$上几何作用，设$K$是紧致的且满足$GK = X$。若一个群有有限指数的阿贝尔子群，就称它为虚阿贝尔群。由@thm:wmet-finite-index和@thm:fab-structure，这样的有限生成群有一个有限指数的子群$\mathbb{Z}^n$。数$n$称为它的秩。我们参照[@bridsonhaefliger1999，第II.7节]。

*1. 秩有上界。* 设$\mathbb{Z}^n \subseteq G$。由@cor:catz-flat-planes，$X$包含一个与$E^n$等距的集合，我们可以平移它，使原点落在$K$中。$2n$个点$\pm e_i$两两的距离至少为$\sqrt2$，并且都落在一个与$n$无关的球中。这个球是紧致的，所以$n$有界。

*2. 递增序列。*设$H_1 \subseteq H_2 \subseteq \dots$是$G$的有限生成、实际阿贝尔子群。它们的秩递增且有界，所以可设都等于$n$。设$A \cong \mathbb{Z}^n$在$H_1$中具有有限指数。如果$A_i \cong \mathbb{Z}^n$在$H_i$中具有有限指数，那么$A \cap A_i$在$A$中也具有有限指数。所以它的秩为$n$，且在$A_i$中具有有限指数。因此$A$在每个$H_i$中都具有有限指数。我们证明这些指数有界。于是该序列停止。

固定$i$。子群$A$在$H_i$中只有有限多个共轭。$N$是它们的交集，它在$H_i$中正规，且有有限指数。由@thm:catz-flat-torus，当$a \in N$取遍时，集合$\operatorname{Min}(a)$的交$M$等于$Y \times E^n$；并且$N$作为格作用在$E^n$上。（当$n = 0$时，取$M = Y = X$。）由@eq:catz-conjugate，每个$h \in H_i$都把$M$映到自身。集合$\{ y \} \times E^n$是包含$N$的一个轨道的最小凸集，并且$h$把$N$的轨道映成$N$的轨道。因此$h$把这些集合$\{ y \} \times E^n$互相映到彼此，而$H_i$在这些集合构成的空间$Y$上等距作用。子群$N$固定$Y$的每个点，所以有限群$H_i/N$在作用。由@thm:catz-fixed-point，它固定某个$y$。所以$H_i$保持平坦空间$\Phi = \{ y \} \times E^n$不变。

每个$a \in A$都与$\Phi$的平移格$N$交换。所以$a$在$\Phi$上的线性部分固定一个基，并且由@prop:catz-axis，$a$是平移，平移向量的长度为$\ell(a)$。设$a_1, \dots, a_n$是$A$的一组基，并令$D = \ell(a_1) + \dots + \ell(a_n)$。令$p \in \Phi$。$\Phi$的每一点到轨道$Ap$的距离至多为$D$。所以对每个$h \in H_i$，存在$a \in A$，使得$d(p, a^{-1}hp) \leq D$。因此每个陪集$Ah$都包含一个元素，它移动$p$的距离至多为$D$。数$D$不依赖于$i$。对$p \in K$，满足$d(p, gp) \leq D$的$g \in G$的个数至多是常数$C$，因为作用是几何的。每个$p \in X$都有形式$gq$，其中$q \in K$，所以同一个$C$对它也成立。因此$A$在$H_i$中的指数至多为$C$。

*3. 一个推论。* 设$S \subseteq G$是这样的子群：它的所有有限生成子群都是虚阿贝尔群。群$G$是可数的，所以$S$是有限生成子群的递增序列的并。该序列终止，所以$S$本身是有限生成的虚阿贝尔群。特别地，$G$的所有虚阿贝尔子群都是有限生成的，并且第2步对它们成立。

*4. 可解群。* 我们对$S$的导来长度作归纳。平凡群的情形是明显的。由第3步，可以假设$S$是有限生成的。由归纳假设，交换子群$S'$是有限生成的虚阿贝尔群。设$\mathbb{Z}^n$在$S'$中的指数为$k$，并设$A$是$S'$的所有指数为$k$的子群的交。这样的子群只有有限多个（@lem:wmet-finitely-many）。所以$A \cong \mathbb{Z}^n$在$S'$中有有限指数，并且$S'$的每个自同构都把$A$映到自身。因此$A$在$S$中正规。

对$s \in S$和$a \in A$，有$\ell(sas^{-1}) = \ell(a) = |\tau(a)|$，其中$\tau(A)$是@thm:catz-flat-torus的格。给定平移长度时，$A$中只有有限多个元素具有这个长度。所以共轭把$A$的一个基映成有限多个基之一，从而$A$在$S$中的中心化子$S_0$有有限指数。如第2步，$S_0$把$Y \times E^n$映到自身，并置换集合$\{ y \} \times E^n$。$(y, w)$在$\{ y' \} \times E^n$中的最近点是$(y', w)$。所以每个$s \in S_0$对所有$y$以相同方式作用在$E^n$上。由于它与格交换，这个映射是平移。我们得到一个同态$S_0 \to \mathbb{R}^n$，它在$A$上是单射。交换子群$S_0'$位于它的核中，所以$S_0' \cap A = 1$。但$S_0' \subseteq S'$，且$A$在$S'$中有有限指数。因此$S_0'$是有限的。

对$x, s \in S_0$，有$sxs^{-1} \in S_0'x$。所以$x$在$S_0$中只有有限多个共轭，并且它的中心化子有有限指数。群$S_0$是有限生成的（@thm:wmet-finite-index），它的中心是有限多个生成元的中心化子的交。所以中心是$S_0$中，同时也是$S$中的阿贝尔子群，且指数有限。
:::

::: solution exr:catz-random-centre
文件`centre.go`在`examples/G17/catzero`中有这两个空格，测试`TestCentre`计算这些数。

| 空间 | 外接圆半径 | 最大距离的一半 |
|---|---|---|
| 随机树 | $15$ | $15$ |
| $\mathbb{H}^2$ | $2.998$ | $2.996$ |

在树中，这两个数相等，如第9.9节所示。在$\mathbb{H}^2$中，点$x$来自@alg:catz-centre：对靠近边界（rim）的点，用$10{,}000$步，得到$R(x) = 2.9981$。半径至少是最大距离$2.9963$的一半。所以外接圆半径介于这两个数之间。用$10^6$步，得到$R(x) = 2.9979$。
:::

::: solution exr:catz-lean-cn
向量$p - x$和$p - y$的平行四边形法则说的是：它们的和是$2(p - m)$，它们的差是$-(x - y)$。

```lean
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] (p x y : E) :
    ‖p - midpoint ℝ x y‖ ^ 2 = ‖p - x‖ ^ 2 / 2 + ‖p - y‖ ^ 2 / 2 - ‖x - y‖ ^ 2 / 4 := by
  have h := parallelogram_law_with_norm ℝ (p - x) (p - y)
  have h1 : (p - x) + (p - y) = (2 : ℝ) • (p - midpoint ℝ x y) := by
    rw [midpoint_eq_smul_add, smul_sub, smul_smul]
    norm_num [two_smul]
    abel
  have h2 : (p - x) - (p - y) = -(x - y) := by abel
  rw [h1, h2, norm_smul, norm_neg, Real.norm_ofNat] at h
  linarith
```
:::
