---
title: 调和形式
---

## 这个方程

::: definition def:boch-harmonic (调和形式)
满足$\Delta_H\omega = 0$的形式$\omega$称为**黎曼流形上的调和形式**。$M$的调和$k$-形式的空间记为$\mathcal{H}^k(M)$。
:::

按此定义，调和函数是指满足$\Delta f = 0$的函数。

::: proposition prop:boch-closed-coclosed (闭合与余闭合)
设$M$紧致。则$\Delta_H\omega = 0$当且仅当$d\omega = 0$且$\delta\omega = 0$。
:::

::: proof
若$\Delta_H\omega = 0$，则@eq:boch-energy中的两项均为$0$。其逆命题显然成立。
:::

特别地，紧致连通$M$上的调和函数是常数。在$\mathbb{R}$上，函数$x$是调和的，但$dx \ne 0$。所以这里的$M$必须紧致。

::: proposition prop:boch-shortest (一个类的最简形式)
设$M$紧致，$\omega$是闭$k$-形式。

1. 若$\omega$是调和的，则对每个$\alpha \in \Omega^{k-1}(M)$都有$\|\omega + d\alpha\|^2 = \|\omega\|^2 + \|d\alpha\|^2$。所以在具有最小范数$\|\cdot\|$的同类形式中，$\omega$是唯一的形式，而且该类没有别的调和形式。
2. 如果其上同调类中没有范数更小的形式，则$\omega$是调和的。
:::

::: proof
1. $(\omega, d\alpha) = (\delta\omega, \alpha) = 0$。这给出了公式，且当$d\alpha \ne 0$时有$\|\omega + d\alpha\| > \|\omega\|$。该上同调类的另一个调和形式也会是唯一最短的形式。

2. 设$\alpha = \delta\omega$。则$\|\omega + t \, d\alpha\|^2$关于$t$的函数在$t = 0$处取最小值。它在该点的导数为$2(\omega, d\alpha) = 2\|\delta\omega\|^2$。所以$\delta\omega = 0$。
:::

在形式空间中，一个上同调类是仿射子空间，调和形式是从$0$（@fig:boch-shortest）作垂线到该子空间的垂足。“最短”指积分意义下。在单个点上，同类中的另一个形式可能更短。

::: figure fig:boch-shortest {fig=g8-boch-shortest width=1.0}
环面$\mathbb{R}^2/\mathbb{Z}^2$上（平坦度量）$dx$的上同调类。(a) 形式$\omega_t = dx + t\eta$，其中$\eta = d\big( \frac{\sqrt2}{2\pi} \sin 2\pi x \big)$，位于由标准正交形式$dx$和$\eta$张成的平面内。这里$\|\omega_t\|^2 = 1 + t^2$。(b) 点$(x, y)$处的长度$|\omega_t|$，取$t = 0$和$t = 0.6$。当$t = 0.6$时它降到$0.151$，但$\|\omega_t\| = 1.166$。
:::

## 霍奇定理

::: theorem thm:boch-hodge (霍奇)
设$M$为紧致黎曼流形。$H^k(M)$中的每个上同调类恰含一个调和形式。因此$\mathcal{H}^k(M) \cong H^k(M)$，且$\dim \mathcal{H}^k(M) = b_k(M)$。
:::

::: proof
*至多一个。* 这是@prop:boch-shortest。

*至少一个。* 我们可以分别处理$M$的每个连通分支。对可定向的$M$，我们不加证明地陈述这一部分 [@demailly2012, 第六章, 定理3.17]。困难在于找到范数达到最小值的解是一个光滑形式。

现在设$M$连通且不可定向，$\pi \colon \tilde{M} \to M$是@prop:stk-double-cover的定向二重覆盖，赋予@prop:rmet-covering-metric的度量。设$\sigma$是$\tilde{M}$上交换两个叶的等距变换。对$M$上的闭形式$\eta$，设$\tilde{\omega}$是$\pi^*\eta$所在上同调类中的调和形式。由于$\sigma^*\pi^*\eta = \pi^*\eta$，调和形式$\sigma^*\tilde{\omega}$属于同一类。因此$\sigma^*\tilde{\omega} = \tilde{\omega}$，且对$M$上的形式$\omega$有$\tilde{\omega} = \pi^*\omega$。它是调和的，因为$\pi$是局部等距。设$\pi^*(\omega - \eta) = d\beta$。则也有$\pi^*(\omega - \eta) = d\big( \frac12 (\beta + \sigma^*\beta) \big)$，而这一平均是$M$上形式$\gamma$的拉回$\pi^*\gamma$。所以$\omega - \eta = d\gamma$。
:::

计划中的分卷 G15 证明了所述部分。我们在每种情形中说明是否用到它。$\dim \mathcal{H}^k = b_k$的左边含度量，右边不含。这是本章所有关于$b_k$的定理的根源。

## 手工处理三种情况

::: example ex:boch-torus (平坦环面)
设$T = \mathbb{R}^n/\Lambda$为一个平直环面，$x^i$是$\mathbb{R}^n$的坐标。形式$dx^I = dx^{i_1} \wedge \dots \wedge dx^{i_k}$是平行的，因此所有导数都落在系数上。由@lem:boch-d、@eq:boch-codifferential及规则$i_{e_j}(dx^i \wedge \alpha) + dx^i \wedge i_{e_j}\alpha = \delta_{ij} \alpha$
$$ \Delta_H \Big( \sum_I f_I \, dx^I \Big) = -\sum_I (\Delta f_I) \, dx^I . $$ {#eq:boch-flat}
因此，$\omega$是调和的，当且仅当每个$f_I$都是常数。于是$\dim \mathcal{H}^k(T) = \binom{n}{k}$。我们可以在两种情形下验证 Hodge 定理。对$n = 2$，由@prop:drc-torus知这个数为$b_k(T)$。对$k = 1$，它是$n$，并且由@prop:coh-h1-hom和@thm:drc-de-rham得$b_1(T) = \dim \operatorname{Hom}(\mathbb{Z}^n, \mathbb{R}) = n$。
:::

::: example ex:boch-spheres (球体)
设 $0 < k < n$。由 @thm:drc-spheres，在 $S^n$ 上每个闭合的 $k$-形式都是恰当的。因此，一个调和形式属于 $0$ 类，且由 @prop:boch-shortest 知其为 $0$。这在 $S^n$ 上的每种度量下都成立。对于 $k = 0$ 和 $k = n$，调和形式是常数及其与体积形式的乘积。
:::

::: example ex:boch-groups (紧群)
设$G$是一个带有双不变度量的紧致李群，设$\omega$是一个左不变的$1$-形式。对于左不变场$\nabla_X Y = \frac12 [X, Y]$（@prop:lcc-biinvariant）。因此$(\nabla_X \omega)(Y) = -\frac12 \omega([X, Y])$，且
$$ \delta\omega = \tfrac12 \sum_i \omega([e_i, e_i]) = 0 , \qquad d\omega(X, Y) = -\omega([X, Y]) . $$ {#eq:boch-left-invariant}
因此，$\omega$是调和的，当且仅当它在所有括号上取$0$。在单位球面$S^3 = SU(2)$上，取左不变标准正交标架，使$[e_1, e_2] = 2e_3$及其循环置换成立。每个向量都是括号。所以$S^3$上除$0$外，没有闭的左不变$1$-形式。例如$de^3 = -2 \, e^1 \wedge e^2$，且$\delta(e^1 \wedge e^2) = -2 \, e^3$，于是$\Delta_H e^3 = 4 \, e^3$。这些形式是特征形式，特征值为$4$（@exr:boch-einstein-three）。
:::

::: check chk:boch-harmonic
1. 求在度量 $a(x)^2 dx^2$、$a > 0$下，属于 $dx$类的 $\mathbb{R}/\mathbb{Z}$ 上的调和 $1$-形式。
2. 设$\varphi$是紧致连通$M$上的等距变换，$\omega$是调和形式。$\varphi^*\omega$是调和的吗？当$\varphi$能被光滑的等距变换族连续连接到恒等变换时，$\varphi^*\omega = \omega$在什么条件下成立？
3. @thm:boch-hodge的证明中何处使用了唯一性？
:::
