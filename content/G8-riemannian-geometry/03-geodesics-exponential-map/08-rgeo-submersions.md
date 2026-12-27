---
title: 浸没的测地线
---

设$\pi \colon M \to B$为黎曼浸没（@def:rmet-submersion）。若$M$中的向量与纤维正交，则称为水平向量。对水平向量$v$，有$|d\pi v| = |v|$；对所有$v$，有$|d\pi v| \le |v|$，所以$d(\pi(p), \pi(q)) \le d(p, q)$。

::: proposition prop:rgeo-horizontal (水平测地线)
设$\gamma \colon I \to M$为一条测地线，且$\gamma'(t_0)$对某个$t_0 \in I$是水平的。则$\gamma'(t)$对所有$t \in I$都是水平的，且$\pi \circ \gamma$是$B$中一条同速的测地线。
:::

::: proof
我们先在$t_0 = 0$附近证明。设$p = \gamma(0)$，$v = \gamma'(0)$。若$v = 0$，则无须证明。设$\alpha$是$B$中满足$\alpha'(0) = d\pi_p v \ne 0$的测地线。当$|t|$很小时，曲线$\alpha$是嵌入的，且$\alpha'$可延拓为$B$的某个开集上的光滑向量场$Y$。水平提升$\bar{Y}$是$M$上的光滑向量场。设$\bar{\alpha}$是其满足$\bar{\alpha}(0) = p$的积分曲线。则$\bar{\alpha}'$是水平的，$\bar{\alpha}'(0) = v$，且$\pi \circ \bar{\alpha}$是从$\pi(p)$出发的$Y$的积分曲线，即$\alpha$。

由@cor:rgeo-shortest-is-geodesic可知，$\alpha$在$\alpha(t_1)$与$\alpha(t_2)$之间，当$t_1 < t_2$接近$0$时最短。所以
$$ L\big(\bar{\alpha}|_{[t_1, t_2]}\big) = L\big(\alpha|_{[t_1, t_2]}\big) = d\big(\alpha(t_1), \alpha(t_2)\big) \le d\big(\bar{\alpha}(t_1), \bar{\alpha}(t_2)\big) . $$ {#eq:rgeo-lift}
因此$\bar{\alpha}$在那里是一条最短路径。它具有恒定速度，所以根据同一推论，它是一条测地线。它与$\gamma$有相同的起点。因此$\gamma = \bar{\alpha}$在$0$附近成立，且在$0$附近结论成立。

使$\gamma'(t)$为水平的全体$t \in I$构成的集合在$I$中是闭集。由第一部分知它也是开集，并包含$t_0$。所以它就是$I$。再由第一部分知，$\pi \circ \gamma$在每个$t \in I$附近是测地线。
:::

所以$B$的测地线来自$M$的水平测地线：取速度的水平提升，再投影。$M$的非水平测地线，其像可能不是测地线。在霍普夫映射下，$S^3$的大圆映为点、大圆以及小圆。@fig:rgeo-horizontal展示了一个水平的情形。

::: example ex:rgeo-cpn ($\mathbb{CP}^n$的测地线)
设$\pi \colon S^{2n+1} \to \mathbb{CP}^n$为单位复数商映射，$\pi(z) = [z]$，配以 Fubini-Study 度量（@def:rmet-fubini-study）。过$z$的纤维有切向量$iz$。因此$z$处的向量$w$是水平的，当且仅当埃尔米特积$\langle z, w \rangle_{\mathbb{C}}$为$0$。由@prop:rgeo-horizontal知，单位速度测地线为
$$ \gamma(t) = [\cos t \, z + \sin t \, w] , \qquad |z| = |w| = 1 , \quad \langle z, w \rangle_{\mathbb{C}} = 0 . $$ {#eq:rgeo-cpn}
我们有$\gamma(t + \pi) = \gamma(t)$，因为球面上的点只改变符号。对$0 < t < \pi$，有$\sin t \ne 0$，所以$\gamma(t) \ne [z]$。因此$\mathbb{CP}^n$的所有测地线都闭合，长度为$\pi$。

对于$n = 1$，$\mathbb{CP}^1$是半径为$\frac12$的球，其大圆的长度为$2\pi \cdot \frac12 = \pi$。

*射影半径是 $\frac{\pi}{2}$。* 假设 $w$ 和 $w'$ 在 $z$ 处水平且具有 $|w|, |w'| < \frac{\pi}{2}$，并且 $\exp_{[z]}$ 将两者映射到同一个点 $[\zeta]$。数 $\langle z, \zeta \rangle_{\mathbb{C}}$ 不是 $0$。因此，恰好有一个单位向量 $\zeta$ 在该直线上具有 $\langle z, \zeta \rangle_{\mathbb{C}} > 0$。它将返回 $|w| = \arccos \langle z, \zeta \rangle_{\mathbb{C}}$ 并给出 $w$ 的方向，也就是 $\zeta - \cos|w| \, z$ 的方向。所以 $w = w'$。逆映射是光滑的，因为 $\zeta$ 随点的变化而光滑变化，且 $\zeta \mapsto w$ 是 $\exp_z$ 在球面上的逆。对于 $|w| = \frac{\pi}{2}$，向量 $w$ 和 $-w$ 映射到同一个点 $[w]$。
:::

::: figure fig:rgeo-horizontal {fig=g8-rgeo-horizontal width=1.0}
一条水平测地线的$S^3$。（a）在$\mathbb{R}^3$中通过立体投影：水平大圆$\cos t \, z + \sin t \, w$（粗虚线表示被环面遮挡的部分），以及八个纤维的可见部分。它与每条纤维都成直角，并且每条纤维都相交两次。点是它在$t = \frac{k\pi}{8}$处的可见位置。（b）它在半径为$\frac12$的球面上的像是一条大圆，覆盖两次。
:::

::: check chk:rgeo-submersions
1. 设$M = B \times F$是一个乘积，且带有到$B$的投影。哪些测地线是水平的？
2. 测地线 @eq:rgeo-cpn 有一个长度为 $2\pi$ 的提升，它在 $S^{2n+1}$ 中闭合。为什么不与长度 $\pi$ 矛盾？
3. 求$\mathbb{CP}^n$中两点之间的最大距离，已知任意两点间由一条最短测地线连接。
:::
