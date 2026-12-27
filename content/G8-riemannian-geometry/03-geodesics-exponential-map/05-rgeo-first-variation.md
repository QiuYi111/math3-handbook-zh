---
title: 第一变分
---

一条最短曲线，若稍作移动，其长度不会变短。这个条件是一个方程：长度的导数为零。它再次给出测地线方程，并适用于两端可以移动的曲线。

对于分段光滑曲线$c \colon [a, b] \to M$，我们使用其长度和能量
$$ L(c) = \int_a^b |c'| \, dt , \qquad E(c) = \frac12 \int_a^b |c'|^2 \, dt . $$ {#eq:rgeo-energy}
柯西-施瓦茨不等式给出$L(c)^2 \le 2(b - a) E(c)$，当且仅当速度为常数时取等号。能量无零点，因此求导更简便。

$c$的一个变分是连续映射$f \colon (-\delta, \delta) \times [a, b] \to M$，满足$f(0, t) = c(t)$，并在有限个时刻之间的各条带$a = t_0 < t_1 < \dots < t_k = b$上光滑。记$c_s = f(s, \cdot)$。变分场为$V(t) = \partial_s f(0, t)$。它沿$c$连续。对$0 < i < k$，设$\Delta_i = c'(t_i^+) - c'(t_i^-)$为$t_i$处速度的跃变。

::: theorem thm:rgeo-first-variation (能量与长度的一阶变分)
**能量的第一变分**是
$$ \frac{d}{ds} E(c_s) \Big|_{s = 0} = \langle V, c' \rangle \Big|_a^b - \sum_{i=1}^{k-1} \langle V(t_i), \Delta_i \rangle - \int_a^b \langle V, D_t c' \rangle \, dt . $$ {#eq:rgeo-first-variation}
如果$c$具有常速$\ell > 0$，则$\frac{d}{ds} L(c_s)|_{s=0}$等于右端除以$\ell$。
:::

::: proof
在每条条带上，我们使用@eq:lcc-symmetry：
$$ \partial_s \, \tfrac12 |\partial_t f|^2 = \langle D_s \partial_t f, \partial_t f \rangle = \langle D_t \partial_s f, \partial_t f \rangle = \partial_t \langle \partial_s f, \partial_t f \rangle - \langle \partial_s f, D_t \partial_t f \rangle . $$
把$s = 0$代入，并对$[t_{i-1}, t_i]$积分。第一项在条带两端给出$\langle V, c' \rangle$。在关于$i$的求和中，时刻$t_i$贡献$\langle V(t_i), c'(t_i^-) - c'(t_i^+) \rangle$。这就证明了@eq:rgeo-first-variation。对于长度，当$s = 0$附近有$\partial_s |\partial_t f| = \langle D_s \partial_t f, \partial_t f \rangle / |\partial_t f|$，而在$s = 0$处分母为$\ell$。
:::

::: corollary cor:rgeo-critical (临界曲线是测地线。)
一条分段光滑曲线$c \colon [a, b] \to M$是测地线，当且仅当对每个端点固定的变分，都有$\frac{d}{ds} E(c_s)|_{s=0} = 0$，其中$c_s(a) = c(a)$、$c_s(b) = c(b)$。
:::

::: proof
若$c$是一条测地线且端点固定，则@eq:rgeo-first-variation中的所有项均为$0$。对于逆命题，每一条沿$c$的分段光滑场$V$，满足$V(a) = 0$和$V(b) = 0$，都是变分场$f(s, t) = \exp(sV(t))$。它对小的$|s|$有定义，因为$[a, b]$是紧集而$\mathcal{E}$是开集。

取$V = \chi D_t c'$，其中$\chi \ge 0$光滑，在所有$t_i$处$\chi = 0$，在其余处$\chi > 0$。于是$\int \chi |D_t c'|^2 dt = 0$，所以$c$在每条带上是测地线。现在取场$V$，满足$V(t_i) = \Delta_i$。于是$\sum_i |\Delta_i|^2 = 0$。因此速度没有跳跃，由@thm:rgeo-geodesic-flow中的唯一性，各段是同一条测地线的各部分。
:::

一条临界曲线不必是最短的。在$S^2$上，长度为$\frac{3\pi}{2}$的大圆弧是临界的。它是否是附近的一个最小值，将在第七章的二阶变分中讨论。

::: corollary cor:rgeo-perpendicular (两子流形之间的最短曲线)
设$A, B \subseteq M$为嵌入子流形，设$c \colon [a, b] \to M$为速度恒定为$\ell > 0$的曲线，且满足$c(a) \in A$与$c(b) \in B$。假设从$A$到$B$之间不存在更短的分段光滑曲线。则$c$是一条测地线，且在$c(a)$处垂直于$A$，在$c(b)$处垂直于$B$。
:::

::: proof
这条曲线是它自身两端之间的最短曲线，因此由@cor:rgeo-shortest-is-geodesic可知它是测地线。设$u \in T_{c(a)}A$，并设$\alpha$为$A$中的一条曲线，满足$\alpha(0) = c(a)$、$\alpha'(0) = u$。在$c(a)$附近的一个坐标图中，取
$$ f(s, t) = c(t) + \chi(t) (\alpha(s) - \alpha(0)) , $$
其中$\chi$光滑，$\chi(a) = 1$，且在一段短区间外$\chi = 0$，在这段区间内$c$位于该坐标图中。对于另一个变量$t$，令$f(s, t) = c(t)$。这个变分从$A$出发，在$c(b)$结束，且$V(a) = u$。因此$L(c_s)$在$s = 0$处取得极小值，一阶变分给出$0 = -\langle u, c'(a) \rangle/\ell$。另一端同理。
:::

::: example ex:rgeo-nearest-line (一条直线上的最近点)
半平面中直线$x = 0$上的哪一点离$p = (1, 1)$最近？与直线正交相交的测地线是以$0$为圆心的半圆。经过$p$的那个半圆与直线交于$q = (0, \sqrt2)$。由@eq:rmet-half-space-distance可知，$p$到$(0, y)$的距离为
$$ \operatorname{arcosh}\Big(1 + \frac{1 + (1 - y)^2}{2y}\Big) = \operatorname{arcosh} \frac{2 + y^2}{2y} . $$
这个分数在$\sqrt2$处取得最小值$y = \sqrt2$。因此$q$是最近的点，距离为$\operatorname{arcosh} \sqrt2 = 0.8814$。
:::

::: check chk:rgeo-first-variation
1. 为什么@thm:rgeo-first-variation需要$\ell > 0$才能用于长度？
2. 设$c$是闭曲线，且所有$c_s$都是闭的。哪些闭曲线是关于$E$的临界曲线？
3. 计算$c(t) = (t^2, 0)$（$0 \le t \le 1$）在$\mathbb{R}^2$中的$L$和$E$，并比较$L^2$与$2E$。
:::
