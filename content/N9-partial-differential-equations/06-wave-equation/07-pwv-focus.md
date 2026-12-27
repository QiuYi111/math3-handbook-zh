---
title: 聚焦与衰减
---

## 径向数据

设$n = 3$，$c = 1$，且让$g$和$h$仅依赖于$|x|$。我们用偶函数$\gamma$和$\eta$在$\mathbb{R}$上表示$g(x) = \gamma(|x|)$和$h(x) = \eta(|x|)$。它们是$\gamma(s) = g(se_1)$和$\eta(s) = h(se_1)$，因此与$g$和$h$一样光滑。若$R$是旋转，则$u(Rx, t)$具有相同的数据作为解。所以$u$也是径向的，且对$r = |x|$，$u(\cdot, t)$在$\partial B(0, r)$上的平均值为$u(x, t)$。@cor:pwv-string与达朗贝尔公式给出$r = |x| > 0$的解。
$$ u(x, t) = \frac{(r + t) \gamma(r + t) + (r - t) \gamma(r - t)}{2r} + \frac{1}{2r} \int_{r - t}^{r + t} s \, \eta(s) \, ds . $$ {#eq:pwv-radial}

远离原点时，这是两个波的叠加，带有因子$\frac1r$。向中心传播的波按$\frac1r$增长。

::: proposition prop:pwv-focus (聚焦处丢失一个导数) {lean="none: needs Kirchhoff's formula with radial data, which Mathlib does not have"}
考虑$\mathbb{R}^3$中具有径向数据的$u_{tt} = \Delta u$。

1. 如果$g(x) = \gamma(|x|)$属于$C^3$类，且$h(x) = \eta(|x|)$属于$C^2$类，那么对$t \ge 0$有$u(0, t) = \gamma(t) + t \gamma'(t) + t \eta(t)$。
2. 对每个$\varepsilon > 0$，存在一个径向函数$g \in C^\infty(\mathbb{R}^3)$，满足当$|x| \ge 2$和$\sup |g| \le \varepsilon$时$g = 0$，且以$h = 0$为初值时其解满足$u(0, 1) = \frac1\varepsilon$。
3. 设当$|x| \le 1$时$g(x) = (1 - |x|^2)^{5/2}$，当$|x| > 1$时$g(x) = 0$，且$h = 0$。则$g$在$\mathbb{R}^3$上属于$C^2$类，但不存在$\mathbb{R}^3 \times [0, 1]$上属于$C^2$类的函数满足以这些数据为初值的方程。
:::

::: proof
*第一部分.* 在$\partial B(0, t)$上的平均值分别为$M_g(0, t) = \gamma(t)$和$M_h(0, t) = \eta(t)$。将其代入@eq:pwv-kirchhoff。

*第二部分.* 设$\chi \ge 0$是$\mathbb{R}$上的$C^\infty$类偶函数，满足$\chi \le 1$、$\chi(1) = 1$，且当$\frac12 < |s| < \frac32$时$\chi(s) = 0$。设当$s \ge 0$时$\gamma(s) = \varepsilon \chi(s) \sin \frac{s - 1}{\varepsilon^2}$。则$g(x) = \gamma(|x|)$是光滑的，因为它在原点附近为$0$。有$\gamma(1) = 0$和$\gamma'(1) = \varepsilon \cdot \frac{1}{\varepsilon^2} = \frac1\varepsilon$。由第一部分，$u(0, 1) = \frac1\varepsilon$。

*第三部分.* 函数$\max(0, s)^{5/2}$在$\mathbb{R}$上属于$C^2$类，且$g$是它与$1 - |x|^2$的复合。所以$g \in C^2$。假设$u$是$\mathbb{R}^3 \times [0, 1]$上属于$C^2$类的解。由@cor:pwv-string，函数$v = rM_u(0, r, t)$属于$C^2$类，满足$v(r, 0) = r\gamma(r)$和$v_t(r, 0) = 0$。所以达朗贝尔公式对$v$成立，且对$t < 1$
$$ u(0, t) = v_r(0, t) = \frac{d}{dt} \big( t \gamma(t) \big) = \frac{d}{dt} \Big( t (1 - t^2)^{5/2} \Big) = (1 - t^2)^{3/2} (1 - 6t^2) . $$
当$t \to 1$时，右端的二阶导数形如$-15 (1 - t^2)^{-1/2}$，且无界。这与$u \in C^2(\mathbb{R}^3 \times [0, 1])$矛盾。
:::

由第2部分可知，在$\mathbb{R}^3$中不可能有界$\sup_x |u(x, t)| \le C(t) \sup |g|$。@eq:pwv-kirchhoff-bound中的项$t \sup|\nabla g|$是必需的。在直线上，由@eq:pwv-stability可知，$\sup |g|$已足够。第3部分表明，@thm:pwv-kirchhoff中的$C^3$类不能换成$C^2$。远离中心处，@eq:pwv-radial不要求数据有导数：导数丢失发生在波与自身相遇之处。

::: example ex:pwv-focus (奔向中心的波壳)
设$h = 0$，并设当$2 \le s \le 4$时$\gamma(s) = \big( 1 - (s - 3)^2 \big)^4$，在其他$s \ge 0$处$\gamma = 0$。数据是一个半径为$3$的波壳，最大值为$1$。它属于$C^3$类，因为$\gamma$，且前三阶导数在$s = 2$和$s = 4$处为$0$。波壳分成两半：一半向外传播，一半向内传播。

在$t = 1.5$时，内层波壳的半径为$1.5$。该处的强度为$\frac12 \cdot \frac{3}{1.5} = 1$。在中心处，解为$u(0, t) = \gamma(t) + t\gamma'(t)$。从$0$到$t = 2$它为零，然后在$t = 2.667$时增长到$5.62$，在$t = 3.414$时降至$-5.96$，并从$t = 4$起为$0$。导数$\gamma'$使数值变大。

当$t > 4$时，波向外传播。当$r < t$时，@eq:pwv-radial中的第二项为$-\frac{(t - r)\gamma(t - r)}{2r}$，因为$\gamma$是偶函数。所以内层波壳从焦点射出时符号相反。在$t = 5$时，它在$r = 2$处的值为$-\frac{3}{2 \cdot 2} = -0.75$，而外层波壳在$r = 8$处的值为$\frac{3}{2 \cdot 8} = 0.1875$（@fig:pwv-focus）。
:::

::: figure fig:pwv-focus {fig=n9-pwv-focus width=0.95}
@ex:pwv-focus的径向波随离中心距离$r$的变化：(a) 聚焦前$t = 1.5$，(b) 聚焦附近$t = 2.667$，(c) 聚焦后$t = 5$。(a) 中的虚线是初始曲线$\gamma$。
:::

## 衰减

聚焦后，波扩散到越来越大的球面上。其能量是$\frac12 (u_t^2 + |\nabla u|^2)$的积分，第八章表明它保持不变。能量集中在宽度固定的壳层中，该壳层的面积接近$4\pi t^2$。因此可以预期$u$按$\frac1t$衰减。基尔霍夫公式证明了这一点，并给出一个常数。

::: proposition prop:pwv-decay (三维中的衰减) {lean="none: needs Kirchhoff's formula and surface integrals on spheres, which Mathlib does not have"}
设$g \in C^3(\mathbb{R}^3)$和$h \in C^2(\mathbb{R}^3)$在球$B(0, a)$外为$0$。设$|g| \le A$、$|\nabla g| \le A_1$和$|h| \le B$在$\mathbb{R}^3$上成立。则对所有$x \in \mathbb{R}^3$和$t > 0$
$$ |u(x, t)| \le \frac at \big( A + aA_1 + aB \big) . $$ {#eq:pwv-decay}
$t$的幂是最优的：如果$g = 0$且$h(x) = \eta(|x|) \ge 0$不处处为$0$，那么对$|x| = t \ge \frac a2$有$u(x, t) = \frac{1}{2t} \int_0^a s \, \eta(s) \, ds > 0$。
:::

其思想是，半径任意的球面位于球$B(0, a)$内的部分，面积至多为$4\pi a^2$。在@eq:pwv-kirchhoff-surface中，这个面积除以$4\pi t^2$，其中一个因子$t$会与$\nabla g$和$h$一起再现。@exr:pwv-decay要求给出证明。

该界是对所有$x$取最大值得到的。由惠更斯原理，在固定点$x$，$|x| + a$之后解为$0$。

::: check chk:pwv-focus
1. 设 $g = 0$ 和 $h(x) = |x|^2$。由 @eq:pwv-radial 求 $u(x, t)$。
2. 在@ex:pwv-focus中，为什么当$t \ge 4$时$u(0, t) = 0$？
3. 对满足$a = 1$、$A = 0$和$B = 1$的数据使用@prop:pwv-decay。将$t = 5$处的界与@ex:pwv-sound中的值比较。
:::
