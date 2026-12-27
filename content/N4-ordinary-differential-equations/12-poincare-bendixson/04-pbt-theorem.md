---
title: 庞加莱-本迪克斯定理
---

我们现在可以证明主定理。庞加莱于1881年为具有有限个平衡点的解析场找到了该定理，本于1901年给出了普遍证明。

::: theorem thm:pbt-poincare-bendixson (Poincaré-Bendixson 定理)
设$\mathbf{f} \colon W \to \mathbb{R}^2$在开集$W \subseteq \mathbb{R}^2$上属于类$C^1$。若微分方程$\boldsymbol{\xi}$的解对所有$t \ge 0$均位于紧集$K \subseteq W$内，且$\omega(\boldsymbol{\xi})$中不含平衡点，则$\omega(\boldsymbol{\xi})$是一条周期轨道。
:::

::: proof
由@thm:pbt-limit-set可知，集合$\Omega = \omega(\boldsymbol{\xi})$是非空的、紧致的、连通且不变的。

$\Omega$包含一个周期轨道。取$\mathbf{y} \in \Omega$。其解对所有$t \in \mathbb{R}$均位于$\Omega$中，因此$\omega(\mathbf{y})$非空，且$\omega(\mathbf{y}) \subseteq \Omega$，因为$\Omega$是闭集。取$\mathbf{z} \in \omega(\mathbf{y})$。它不是平衡点，因此位于横截线$L$上。由@lem:pbt-flow-box可知，$\mathbf{y}$的解在任意晚的时间都会与$L$相交，交点趋近于$\mathbf{z}$。这些点位于$\mathbf{y}$的轨道上，故在$\Omega$中，而$\Omega \cap L$至多只有一个点（由@prop:pbt-one-crossing可知）。因此，$\mathbf{y}$的解在两个不同的时刻经过$\mathbf{z}$。它不是常数解，所以是周期解（@exr:exu-periodic）。令$\Gamma$为其轨道，这是一个位于$\Omega$中的周期轨道。

*$\Omega = \Gamma$.* 假设不成立。集合$\Gamma$是紧集，因此在$\Omega$中是闭集，而由于$\Omega$是连通的，它在$\Omega$中不是开集。所以存在点$\mathbf{w}_k \in \Omega \setminus \Gamma$满足$\mathbf{w}_k \to \mathbf{w} \in \Gamma$。取一条穿过$\mathbf{w}$的横截线$L$，以及在$\mathbf{w}$处的流盒$\Psi$。当$k$足够大时，点$\mathbf{w}_k$位于该盒内，因此$\varphi_{u}(\mathbf{w}_k) \in L$对某个很小的$u$成立。该点位于$\Omega$中，因为$\Omega$是不变的，但它不属于$\mathbf{w}$，因为$\mathbf{w}_k$的轨道不是$\Gamma$且不同轨道互不相交。所以$\Omega \cap L$包含两个点，与@prop:pbt-one-crossing矛盾。
:::

由@thm:pbt-limit-set可知，$\varphi_t(\boldsymbol{\xi})$到周期轨道$\Gamma = \omega(\boldsymbol{\xi})$的距离趋于$0$。要么$\boldsymbol{\xi} \in \Gamma$，要么解向$\Gamma$盘旋趋近：它与过$\Gamma$中某点的横截线相交时，交点组成单调序列，并趋于该点。在后一种情形中，相邻两个交点之间不会有其他周期轨道，因为它必须穿过这两点之间的线段，而解无法越过它。因此，$\Gamma$在$\boldsymbol{\xi}$所在一侧附近没有别的周期轨道。@sec:pbt-poincare-map度量解趋近它的快慢。@fig:pbt-proof展示了证明的两个步骤。

::: figure fig:pbt-proof {fig=n4-pbt-proof panels=2 width=1.0}
@thm:pbt-poincare-bendixson 对具有 $\mu = 0.3$ 的范德波尔系统的证明。（a）来自 $(0.1, 0)$ 的解在正 $x$ 轴上横穿 $L$ 的点逐渐趋近于周期轨道的交点（加粗）。（b）来自 $(4, 0)$ 的解在这些点上逐渐减小至同一交点。在每个子图中，极限集与 $L$ 相交一次。
:::

## 有平衡点的极限集

当$\omega(\boldsymbol{\xi})$存在平衡点时，它未必是周期轨道。@fig:pbt-omega展示了另外两种情形，即一个点和一组鞍点。当平衡点有限时，这些就是所有的情形。

::: corollary cor:pbt-general (平面上的极限集)
设$\boldsymbol{\xi}$的解对所有$t \ge 0$都位于紧集$K \subseteq W$中，且$K$包含有限多个平衡点。则下列情形之一成立。

1. $\omega(\boldsymbol{\xi})$是一个平衡点。
2. $\omega(\boldsymbol{\xi})$是一条周期轨道。
3. $\omega(\boldsymbol{\xi})$由有限多个平衡点以及轨道$\Gamma$组成，这些轨道的$\alpha$-极限集和$\omega$-极限集各自都是这些平衡点之一。
:::

::: proof
设$\Omega = \omega(\boldsymbol{\xi})$。若$\Omega$不含平衡点，则由@thm:pbt-poincare-bendixson知它是周期轨道。若其中只有平衡点，它是连通的有限集，故为一个点。否则，$\Omega$包含平衡点和一个不是平衡点的点$\mathbf{y}$。

我们证明$\omega(\mathbf{y})$是一个平衡点。它是$\Omega$中的一个非空、紧致且连通的子集。假设它包含一个不是平衡点的点$\mathbf{z}$。如同上一证明的第一步，$\mathbf{y}$位于一个周期轨道$\Gamma \subseteq \Omega$上。集合$K$中的平衡点是有限个，且均不在紧集$\Gamma$上，因此它们与$\Gamma$保持正距离。在上一证明的第二步中，靠近$\Gamma$的点$\mathbf{w}_k$都不是平衡点，其轨道会穿过通过$\mathbf{w}$的横截线，因此该步骤得出$\Omega = \Gamma$。这与$\Omega$中存在平衡点的事实矛盾。所以$\omega(\mathbf{y})$仅由平衡点构成，且因其连通且有限，故为一个平衡点。对场$-\mathbf{f}$作同样的论证可知，$\alpha(\mathbf{y})$也是一个平衡点。
:::

第三种情形是@eq:pbt-saddle-cycle的鞍点循环。它也出现在一个鞍点伴随同宿轨道的情形中，同宿轨道是指从鞍点出发又返回鞍点的轨道；在该环路内的解可以朝向该环路和鞍点螺旋趋近。

该定理仅适用于平面。其证明使用了乔丹曲线定理，而该定理在$\mathbb{R}^3$中的情形没有对应形式：闭合曲线不会将空间分割，轨道可以经过它之前已穿越过的线段。@sec:pbt-next展示了实际发生的情况。

::: check chk:pbt-theorem
1. @thm:pbt-poincare-bendixson的哪一个假设在@fig:pbt-omega(c)中的$(\pi/2, 1.2)$的解中不成立？
2. 一个没有平衡点的平面系统的一个有界解：它的$\omega$-极限集可能是什么？
3. 为何@thm:pbt-poincare-bendixson不适用于$x' = 1$$y' = 0$中$(1, 0)$的解？
:::
