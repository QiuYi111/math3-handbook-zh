---
title: 斯托克斯定理
---

微积分基本定理说的是$\int_a^b f'(t) \, dt = f(b) - f(a)$。用形式来读：$f' \, dt = df$是定向区间$M = [a, b]$上的一个$1$形式，它的边界是带符号$+1$的点$b$，以及带符号$-1$的点$a$（@sec:stk-volume-forms）。所以右边是$0$形式$f$在$\partial M$上的积分，而且
$$ \int_M df = \int_{\partial M} f . $$
斯托克斯定理适用于每一个维度。

::: theorem thm:stk-stokes (斯托克斯定理) {lean="none: Mathlib has no Stokes theorem on manifolds"}
设$M$为一个带边界的定向流形，维度为$n \ge 1$，并给$\partial M$赋予边界定向。对每个在$M$上具有紧支集的$(n - 1)$形式$\omega$，
$$ \int_M d\omega = \int_{\partial M} \omega . $$ {#eq:stk-stokes}
如果$\partial M$为空，右边是$0$。
:::

右边是包含区域$\iota \colon \partial M \to M$的$\iota^*\omega$的积分。这即是**流形上的斯托克斯定理**。证明首先处理半空间情形，此时它是各变量的微积分基本定理（@fig:stk-half-space），然后通过坐标图和单位分解推广到$M$。

::: figure fig:stk-half-space {fig=g4-stk-half-space width=1.0}
半空间$\mathbb{H}^2 = \{y \ge 0\}$中的证明。(a) 一个紧支集形式，其支集在盒子$[-R, R] \times [0, R]$相对于$\mathbb{H}^2$的内部$(-R, R) \times [0, R)$中。沿水平线的$\partial_x \omega_1$的积分为$0$，因为系数在两端都为零。(b) 沿每条竖直线，$\partial_y \omega_2$的积分为$-\omega_2(x, 0)$，即在底部的值。(c) 剩下的部分是沿边界线的$\omega$的积分，从左向右积分，这恰好是@eq:stk-half-space-boundary在$n = 2$下的边界定向。
:::

::: proof
1. 设 $M = \mathbb{H}^n$，并写出 $\omega = \sum_{i=1}^n \omega_i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$，其中帽子表示省略了 $dx^i$。然后
$$ d\omega = \sum_{i=1}^n (-1)^{i-1} \frac{\partial \omega_i}{\partial x^i} \, dx^1 \wedge \dots \wedge dx^n . $$
设$\omega$的支集位于盒子$Q = [-R, R]^{n-1} \times [0, R]$相对于$\mathbb{H}^n$的内部$(-R, R)^{n-1} \times [0, R)$中。由富比尼定理，把项$i$在$Q$上积分，先对$x^i$积分。当$i < n$时，内层积分为$\omega_i(\dots, R, \dots) - \omega_i(\dots, -R, \dots) = 0$。当$i = n$时，内层积分为$\omega_n(x', R) - \omega_n(x', 0) = -\omega_n(x', 0)$，其中$x' = (x^1, \dots, x^{n-1})$。所以
$$ \int_{\mathbb{H}^n} d\omega = (-1)^{n-1} \cdot \Big( -\int_{\mathbb{R}^{n-1}} \omega_n(x', 0) \, dx' \Big) = (-1)^n \int_{\mathbb{R}^{n-1}} \omega_n(x', 0) \, dx' . $$
在$\partial \mathbb{H}^n$上，我们$x^n = 0$，所以$\iota^* dx^n = 0$，且$\iota^*\omega = \omega_n(x', 0) \, dx^1 \wedge \dots \wedge dx^{n-1}$。由@eq:stk-half-space-boundary，边界定向是标准定向的$(-1)^n$倍，所以$\int_{\partial \mathbb{H}^n} \omega$是同一个数。在$\mathbb{R}^n$上，同样的计算没有边界项，而且$\int_{\mathbb{R}^n} d\omega = 0$。
2. 设$\omega$的支撑域位于一个坐标图$x$的定义域$U$内，符号为$\epsilon$，取值于$\mathbb{R}^n$或$\mathbb{H}^n$。将$(x^{-1})^*\omega$由$0$延拓。拉回运算与$d$（@thm:dfm-pullback-d）可交换，因此$\int_M d\omega = \epsilon \int d\big((x^{-1})^*\omega\big)$成立。该坐标图将外向向量映射为外向向量。若$\epsilon = 1$，则它保持定向，因此其在$U \cap \partial M$上的限制保持边界定向。若$\epsilon = -1$，则它同时反转两种定向。第一部分给出$\epsilon \int d\big((x^{-1})^*\omega\big) = \epsilon \int_{\partial \mathbb{H}^n} (x^{-1})^*\omega = \int_{\partial M} \omega$，对于内部坐标图（其定义域避开$\partial M$），有$0$。
3. 一般地，对一个由正或负坐标图构成的图册，取单位分解$\{\rho_\alpha\}$。只有有限多个$\rho_\alpha \omega$不是$0$，并且每个的支集都在一个坐标图内。因为$\omega = \sum_\alpha \rho_\alpha \omega$且$d$是线性的，由第2部分得到$\int_M d\omega = \sum_\alpha \int_M d(\rho_\alpha \omega) = \sum_\alpha \int_{\partial M} \rho_\alpha \omega = \int_{\partial M} \omega$。
:::

证明只需要微积分基本定理和定向的记录。工作量花在$d$的定义、边界定向的定义和积分的定义上。

## 角

立方体$[0, 1]^3$和实心圆柱体都不是$\mathbb{R}^3$的光滑带边子流形：在棱附近，它们不是$\mathbb{H}^3$的一个开集在$\mathbb{R}^3$的微分同胚下的像。它们是带角流形，其坐标图映射到象限$\{x^{n-1} \ge 0, \ x^n \ge 0\}$及其类似物的开集上。斯托克斯定理对它们成立，此时$\partial M$是各个光滑面的并，每个面都带上边界定向。棱在$\partial M$中构成零测集，不产生贡献。这里不给出证明；证明就是上面的证明，只是在第1部分用象限代替半空间[@lee2013，定理16.25]。N2中的例子@exr:stk-square-corners处理正方形的情形。N2中的定理@thm:stokes-cube处理立方体的情形。

## 最初的推论

::: proposition prop:stk-exact-zero (恰当微分的积分等于零。) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
设$M$为一个无边界的紧致定向流形，维数为$n$。若$\omega = d\eta$是精确的$n$-形式，则$\int_M \omega = 0$。若$M$有边界，且$\eta$是定义在$M$上的闭的$(n - 1)$-形式，则$\int_{\partial M} \eta = 0$。
:::

::: proof
两者都成立@eq:stk-stokes：第一种情形中$\partial M$是空集，第二种情形中$d\eta = 0$。
:::

$S^2$的面积形式$\omega$是闭的（@prop:dfm-area-form-closed），并且$\int_{S^2} \omega = 4\pi$（@prop:stk-sphere-area）。所以按第8章的预告，$\omega$不是恰当的。同样，@eq:stk-angle-integral给出了第二个证明：在$S^1$上$d\theta$不是恰当的；而$T^2$上的$d\theta \wedge d\varphi$也不是恰当的，因为它的积分是$4\pi^2$。紧致无边定向流形上的$n$形式的积分，只依赖于该形式模去一个恰当形式。第10章把它变成了关于德拉姆上同调的命题。

::: proposition prop:stk-no-retraction (边界上不存在收缩) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
设$M$为一个带非空边界的紧致定向流形。不存在光滑映射$r \colon M \to \partial M$，使得对每个$p \in \partial M$都有$r(p) = p$。
:::

::: proof
给$M$定向，并给$\partial M$赋予边界定向。在$\partial M$上取一个正的体积形式$\mu$（@thm:stk-volume-form-orientable）。于是由$\int_{\partial M} \mu > 0$（@thm:stk-integral-well-defined）可知$\partial M$非空。当$n = 1$时，$\partial M$是有限个带符号的点。在那里，我们取在每一点等于该点符号的函数作为$\mu$，而$\int_{\partial M} \mu$是点的个数。假设$r$存在。形式$r^*\mu$定义在$M$上，且满足$d(r^*\mu) = r^* d\mu = 0$，因为$d\mu$是定义在$(n - 1)$维流形$\partial M$上的$n$形式。由斯托克斯定理和$r \circ \iota = \mathrm{id}$，
$$ 0 = \int_M d(r^*\mu) = \int_{\partial M} \iota^* r^*\mu = \int_{\partial M} \mu > 0 , $$
产生矛盾。
:::

第4章在闭球上对模$2$的度数证明了这一点（@prop:pou-no-retraction），并由它推出布劳威尔不动点定理。这里用积分代替计数。

::: check chk:stk-stokes
1. 对$M = [0, 2\pi]$和$\omega = \sin t$验证@eq:stk-stokes。
2. 在闭单位圆盘上取$\omega = -y \, dx$。计算@eq:stk-stokes两边的值。
3. @prop:stk-exact-zero是否表明$x \, dy - y \, dx$在$S^1$上的限制不是精确的？
:::
