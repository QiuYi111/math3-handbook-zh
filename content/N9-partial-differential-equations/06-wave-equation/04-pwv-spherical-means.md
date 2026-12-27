---
title: 球面平均值
---

## 从空间到直线

对于$n \ge 2$，算子$\partial_t^2 - \Delta$不像@eq:pwv-factors那样是两个传输算子的乘积。泊松的想法是从一点$x$出发观察解，并忽略方向。我们取$u(\cdot, t)$在以$x$为中心、半径为$r$的球面上的平均值，
$$ M_u(x, r, t) = \frac{1}{n\omega_n} \int_{S^{n-1}} u(x + rz, t) \, d\sigma(z) . $$ {#eq:pwv-mean}
对于$r > 0$，这是函数$u(\cdot, t)$的@def:plp-spherical-mean。该积分对所有实数$r$都有意义。它是$r$的偶函数，因为$\sigma$在$z \mapsto -z$下不变。对于$r = 0$，它是$u(x, t)$。因此，只要知道小$r$时的平均值，就知道$x$处的解（@fig:pwv-spherical-means）。

::: figure fig:pwv-spherical-means {fig=n9-pwv-spherical-means width=0.85}
(a) 以定点$x$为球心的球面$\partial B(x, r)$，这里取$r = \frac12, 1, \frac32$。(b) $w(y) = \cos y_1$在$\mathbb{R}^3$中沿以$x = 0$为中心、半径为$r$的球面的平均值。它是$\frac{\sin r}{r}$，即$r$的偶函数，在$r = 0$处取值为$w(0) = 1$。
:::

::: proposition prop:pwv-epd (欧拉、泊松与达布方程) {lean="none: Mathlib has no spherical means in R^n with their derivative in the radius"}
设 $n \ge 2$ 和 $x \in \mathbb{R}^n$。

1. 设$w \in C^k(\mathbb{R}^n)$，其中$k \ge 2$。则$M(x, r) = \frac{1}{n\omega_n} \int_{S^{n-1}} w(x + rz) \, d\sigma(z)$在$\mathbb{R}^n \times \mathbb{R}$上属于类$C^k$。我们有$M(x, 0) = w(x)$、$M_r(x, 0) = 0$和$M_{rr}(x, 0) = \frac1n \Delta w(x)$。当$r \ne 0$时，
$$ \Delta_x M = M_{rr} + \frac{n - 1}{r} M_r . $$ {#eq:pwv-darboux}
当$r \to 0$时，右边趋于$\Delta w(x)$。
2. 设$u$在$\mathbb{R}^n \times [0, T]$上属于类$C^2$，满足$u_{tt} = \Delta u$、$u(\cdot, 0) = g$和$u_t(\cdot, 0) = h$。则$M(r, t) = M_u(x, r, t)$在$\mathbb{R} \times [0, T]$上属于类$C^2$，且$M(0, t) = u(x, t)$、$M_r(0, t) = 0$。当$r \ne 0$时，
$$ M_{tt} = M_{rr} + \frac{n - 1}{r} M_r , \qquad M(r, 0) = M_g(x, r) , \quad M_t(r, 0) = M_h(x, r) . $$ {#eq:pwv-epd}
在$r = 0$处，方程成立，只需把$\frac{n-1}{r} M_r$替换为其极限$(n - 1) M_{rr}(0, t)$。
:::

::: proof
*正则性。* 函数$w(x + rz)$关于$x$和$r$直到$k$阶的导数在$(x, r, z)$上连续。当$(x, r)$在某个有界集内时，这些导数一致有界，因为$z$遍历一个紧球面。测度$\sigma$是有限的。因此由@thm:mct-parameter-derivative和@thm:mct-parameter-continuity，可以在积分号下求$k$次导数，且$M$的导数是连续的。这也包括$r = 0$。在第二部分中，同样的论证适用于把$u(x + rz, t)$看作$(r, t)$的函数。

*点$r = 0$处。* 这里$M(x, 0) = w(x)$。导数$M_r(x, 0)$是$\nabla w(x) \cdot z$的平均值，等于$0$，因为$z \mapsto -z$会改变符号。导数$M_{rr}(x, 0)$是$\sum_{i,j} w_{x_i x_j}(x) z_i z_j$的平均值。当$i \ne j$时，由反射$z_i \mapsto -z_i$可知，$z_i z_j$的平均值为$0$。由对称性，$z_1^2, \dots, z_n^2$的平均值彼此相等，它们的和为$1$。因此每个平均值都是$\frac1n$，且$M_{rr}(x, 0) = \frac1n \Delta w(x)$。由于$M_r(x, 0) = 0$，商$\frac1r M_r$当$r \to 0$时趋于$M_{rr}(x, 0)$。因此@eq:pwv-darboux的右边趋于$\frac1n \Delta w + \frac{n-1}{n} \Delta w = \Delta w(x)$。

*方程。* @eq:pwv-darboux的两边关于$r$都是偶函数，因此只需考虑$r > 0$。由@lem:plp-mean-derivative和极坐标（@thm:cvar-polar），
$$ r^{n-1} M_r(x, r) = \frac{1}{n\omega_n} \int_{B(x, r)} \Delta w \, dy = \int_0^r s^{n-1} M_{\Delta w}(x, s) \, ds . $$ {#eq:pwv-flux}
被积函数关于$s$连续。关于$r$求导得$(r^{n-1} M_r)_r = r^{n-1} M_{\Delta w}$，即$M_{rr} + \frac{n-1}{r} M_r = M_{\Delta w}$。在积分号下关于$x$求导得$\Delta_x M = M_{\Delta w}$。这就证明了第一部分。对于第二部分，在固定时间对$w = u(\cdot, t)$应用@eq:pwv-flux，则得$M_{\Delta u} = M_{u_{tt}} = M_{tt}$，其中最后一步是在积分号下关于$t$求导。
:::

## 三维空间

对于$n = 3$，方程@eq:pwv-epd变为弦的方程。

::: corollary cor:pwv-string (三维空间中的函数$rM$) {lean="none: needs the Euler-Poisson-Darboux equation for spherical means, which Mathlib does not have"}
设$n = 3$，并设$u$和$M$如@prop:pwv-epd的第二部分。则$v(r, t) = rM(r, t)$在$\mathbb{R} \times [0, T]$上属于类$C^2$，且关于$r$为奇函数。它满足
$$ v_{tt} = v_{rr} , \qquad v(r, 0) = rM_g(x, r) , \quad v_t(r, 0) = rM_h(x, r) , \qquad v_r(0, t) = u(x, t) . $$ {#eq:pwv-radial-string}
:::

::: proof
当$r \ne 0$时，有$v_r = M + rM_r$和$v_{rr} = 2M_r + rM_{rr} = r\big( M_{rr} + \frac2r M_r \big) = rM_{tt} = v_{tt}$。在$r = 0$处，$v_{rr} = 2M_r$和$v_{tt}$都是$0$。$v_r(0, t)$的值为$M(0, t) = u(x, t)$。
:::

::: example ex:pwv-plane-mean (空间中的驻波)
函数$u(y, t) = \cos y_1 \cos t$在$\mathbb{R}^3$中满足$u_{tt} = \Delta u$。它在$\partial B(0, r)$上的平均值是$\frac{\sin r}{r} \cos t$，因为函数$z_1$在$\mathbb{R}^3$的单位球面上的平均值为$\frac12 \int_{-1}^1 \dots \, dz_1$。所以$v = \sin r \cos t$。这就是@ex:pwv-standing中的驻波，且$v_r(0, t) = \cos t = u(0, t)$。
:::

这个技巧之所以有效，是因为对$n = 3$而言$\frac{n-1}{r}$等于$\frac2r$。对于$n = 2$，$r$的任何次幂都不能把@eq:pwv-epd变成弦的方程。对于$n = 5$，$rM$和$r^2 M_r$的组合可以做到这点（@exr:pwv-five）。

::: check chk:pwv-spherical-means
1. 设$w(y) = |y|^2$定义在$\mathbb{R}^n$上。求$M(x, r)$，并验证@eq:pwv-darboux。
2. 为什么$M_r(x, 0) = 0$成立，尽管$\nabla w(x)$不一定等于$0$？
3. 函数$M = \frac{F(r - t)}{r}$当$n = 3$且$r > 0$时满足@eq:pwv-epd中的方程。设它是$\mathbb{R}^3 \times [0, T]$上属于类$C^2$的解$u$的平均值。证明在$[-T, 0]$上$F = 0$。
:::
