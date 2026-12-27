---
title: 纤维丛
---

子浸没在源空间的每个点附近看起来都像投影。它在目标空间的每个点附近也是投影吗？这要求在整条纤维附近有乘积结构，而纤维可能很大。纤维紧致也不够，因为附近可能缺少源空间的一部分。真正恰当的条件是映射的恰当性。

## 恰当子浸没

回忆：若每个紧集的原像都是紧集，则称映射$p \colon E \to B$为恰当映射。到流形上的恰当映射是闭映射：若$p(x_j) \to b$，则$x_j$位于某个紧集的原像中，因此存在子列收敛到位于$b$上方的点。

::: theorem thm:tubn-ehresmann (埃雷斯曼纤维化定理) {lean="none: Mathlib has fibre bundles, and no theorem on proper submersions"}
设$B$为无边的连通流形，设$E \neq \emptyset$为带边或不带边的流形。设$p \colon E \to B$为光滑的恰当子浸没，且其到$\partial E$上的限制也是子浸没。

1. 每个$b \in B$都有邻域$U$和微分同胚$\Psi \colon p^{-1}(b) \times U \to p^{-1}(U)$，且满足$p(\Psi(x, u)) = u$。
2. 映射$p$是满射。它的纤维是紧致流形，边界为$p^{-1}(b) \cap \partial E$，且所有纤维彼此微分同胚。
:::

这就是**埃雷斯曼纤维化定理**。第1部分说明$p$是一个光滑纤维丛。

::: proof
*纤维。* 设$F = p^{-1}(b)$。它是紧致的；又因为$p$和$p|_{\partial E}$是子浸没，由关于点$\{b\}$的@thm:trnv-preimage-boundary，它是边界为$F \cap \partial E$的流形。

*提升坐标场。* 设$O$是$b$的邻域，且存在坐标卡把它与$\mathbb{R}^m$等同，并满足$b = \mathbf{0}$。设$\partial_1, \dots, \partial_m$为坐标场。我们寻找$p^{-1}(O)$上的光滑场$V_1, \dots, V_m$，使其满足
$$ dp(V_i) = \partial_i , \qquad V_i \text{ tangent to } \partial E \text{ at the points of } \partial E . $$ {#eq:tubn-lift}
在$E$的内点$x$附近，可以选坐标使$p$成为一个投影，并取这些坐标对应的坐标向量场。在$x \in \partial E$附近，用坐标卡映到半空间，最后一个坐标$s \geq 0$。限制映射$p|_{\partial E}$是淹没；因此存在$\partial E$上$x$附近的向量场$W_i$，满足$dp(W_i) = \partial_i$。把它们沿$s$方向取常值并延拓。于是有$dp(W_i) = \sum_j A_{ij} \partial_j$，其中光滑矩阵$A$在$s = 0$处是单位矩阵。因此$A$在$x$附近可逆，并且向量场$\sum_j (A^{-1})_{ij} W_j$满足@eq:tubn-lift。现在用单位分解把局部解加起来。@eq:tubn-lift的解的凸组合仍是解。

*流。* 设$Q = (-1, 1)^m$，设$\chi \colon \mathbb{R}^m \to [0, 1]$光滑且具有紧支集，并在$Q$上$\chi = 1$。场$(\chi \circ p) V_i$以零延拓到$E$，它在集合$p^{-1}(\operatorname{supp} \chi)$之外为零，且该集合紧致，因为$p$是恰当的。由@lem:tubn-time-flow，它对所有时间都有流$\theta^i$。对$x \in p^{-1}(Q)$，点$p(\theta^i_s(x))$只要位于$Q$内，就以速度$1$沿方向$\partial_i$运动。定义
$$ \Psi(x, u) = \theta^m_{u_m} \circ \dots \circ \theta^1_{u_1}(x) \qquad \text{for } x \in F, \ u \in Q . $$ {#eq:tubn-trivialization}
位于$\mathbf{0}$上方的点移到位于$(u_1, 0, \dots, 0)$上方的点，再移到位于$(u_1, u_2, 0, \dots, 0)$上方的点，依此类推。因此$p(\Psi(x, u)) = u$。映射$\Psi$是光滑的，且
$$ y \mapsto \bigl( \theta^1_{-u_1} \circ \dots \circ \theta^m_{-u_m}(y), \ u \bigr) , \qquad u = p(y) , $$ {#eq:tubn-trivialization-inverse}
是$p^{-1}(Q)$上的光滑逆映射。这证明了第1部分。

*第2部分。* 像$p(E)$是开集，因为$p$是子浸没；它是闭集，因为$p$是恰当映射；且它非空。因此$p(E) = B$。由第1部分，纤维与$F$微分同胚的$b'$的集合是开集，其补集也是开集。由于$B$连通，该集合就是$B$。
:::

对无边紧致映射的源流形$E$，只剩一个条件：到连通流形上的每个子浸没都是丛。若$\dim E = \dim B$，则纤维是有限集，且$p$是有限层覆叠。

::: example ex:tubn-hopf-bundle (再次讨论霍普夫映射)
霍普夫映射$S^3 \to S^2$是子浸没（@prop:sie-hopf-map），且$S^3$紧致。因此无需任何计算，它就是以$S^1$为纤维的丛。它不能是乘积，因为$S^3$单连通而$S^2 \times S^1$不单连通。
:::

## 会发生什么问题

::: example ex:tubn-not-proper (没有恰当性时)
设$E = \mathbb{R}^2 \setminus \{(0, 0)\}$且$p(x, y) = x$。这是到$\mathbb{R}$上的子浸没。$0$上的纤维是两条半直线的并，其他纤维都是直线。因此各纤维并不都微分同胚，且$p$在$0$附近不是丛。在证明中，$\partial_1$的提升是$\partial/\partial x$，它从$(-1, 0)$出发的流线经过时间$1$后在孔洞处终止。任何$x$的截断函数都不能阻止这一点，因为$p^{-1}([-1, 1])$不紧致。
:::

::: example ex:tubn-annulus-projection (边界上的条件)
设$E$为平面上的环带$1 \leq x^2 + y^2 \leq 4$，并设$p(x, y) = x$定义在区间$B = (-2, 2)$上。映射$p \colon p^{-1}(B) \to B$是恰当子浸没。对$|x| < 1$，纤维有两个连通分支；对$1 < |x| < 2$，纤维有一个连通分支。映射$p$在内圆上的限制在$(1, 0)$和$(-1, 0)$处不是子浸没，纤维恰好在那些点变化。在$(-1, 1)$和$(1, 2)$之上，定理适用。
:::

::: pitfall pit:tubn-critical (临界点)
该定理要求$E$的每个点处都是浸没。从$S^1$到$S^1$的映射$z \mapsto z^2$是覆叠映射。Riemann 球面上的映射$z \mapsto z^2$是固有映射，且是满射；但它在$0$和$\infty$处是临界的，该处纤维只有一个点而不是两个。去掉临界值及它们的原像后，它就成为一个丛。
:::

一个闭流形上的映射$f \colon M \to \mathbb{R}$总是有临界点，因此它永远不是纤维丛。但在两个相邻的临界值之间，该定理成立：在一组正则值的开区间上，$f$是纤维丛。事实上它是乘积结构，因为提升后的向量场的流覆盖了整个区间。第六章从这一事实出发，研究临界值处的情况。

::: check chk:tubn-ehresmann
1. 若我们不假设$p|_{\partial E}$是浸没，那么恰当浸没情形的证明中，哪一步会失败？
2. 是否存在从$S^2$到$S^1$的浸没？利用提升到$\mathbb{R}$。
3. 设$p \colon E \to B$是恰当浸没，其中$B$连通且$\dim E = \dim B$，并设某个纤维只有一个点。证明$p$是微分同胚。
:::
