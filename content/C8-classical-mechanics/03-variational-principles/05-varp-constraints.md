---
title: 约束与乘子
---

一根给定长度的绳子位于墙的上方。哪种形状能用这堵墙围出最大的面积？这里一个函数要取最大值，而另一个函数的值必须保持不变。对于在$\mathbb{R}^n$上的函数，使用拉格朗日乘数法（N2，@thm:lagrange-one-constraint）。该方法也适用于泛函[@gelfandfomin1963，第2章]。

## 乘子法则

设$S$和$G$是两个$C^2$拉格朗日函数$L$和$K$在同一个集合$W$上的泛函。对于一条$C^2$可容许的曲线$q$，考虑具有固定端点且对所有$s$满足$G(q_s) = G(q)$的变分$q_s$。若$q$在约束下对$S$是驻值，则$S(q_s)$在$s = 0$处对这些变分具有导数$0$。

::: proposition prop:varp-isoperimetric (乘子法则)
设$q$是一条$C^2$可容许的曲线，且它对$G$不是驻定的。则在$S$的约束下，$q$是驻定的，当且仅当存在一个数$\lambda$，使得$q$满足$L - \lambda K$的欧拉-拉格朗日方程。数$\lambda$是唯一的。
:::

::: proof
若 $q$ 满足方程，则对所有在端点处为零的 $h$，有 $\delta S(q)[h] = \lambda \, \delta G(q)[h]$。对于 $G(q_s)$ 为常数的变分，有 $\delta G(q)[h] = 0$。因此，$\delta S(q)[h] = 0$。

反过来，$q$对于$G$不是驻值。因此存在一个$C^1$场$h_1$，在端点处为零，且具有$\delta G(q)[h_1] = 1$。设$h$是另一个$C^1$场，在端点处为零，且
$$ \Phi(s, u) = G(q + sh + uh_1) - G(q) $$ {#eq:varp-two-parameters}
在$(0, 0)$附近。由@lem:li-differentiate-under可知，$\Phi$是$C^1$。它有$\Phi(0, 0) = 0$和$\partial_u\Phi(0, 0) = \delta G(q)[h_1] = 1$。由@thm:implicit-function-two-variables可知，存在一个$C^1$函数$u(s)$，满足$u(0) = 0$、$\Phi(s, u(s)) = 0$和$u'(0) = -\delta G(q)[h]$。族$q_s = q + sh + u(s)h_1$是一个端点固定的变分，且满足$G(q_s) = G(q)$。它的变分场是$h - \delta G(q)[h]\,h_1$。由假设
$$ 0 = \delta S(q)[h] - \delta G(q)[h] \, \delta S(q)[h_1] . $$
以$\lambda = \delta S(q)[h_1]$可知，$q$是$S - \lambda G$的驻点，即函数$L - \lambda K$的泛函。现在使用@thm:varp-euler-lagrange。若$\lambda'$也成立，则$(\lambda' - \lambda) \, \delta G(q)[h_1] = 0$，因此$\lambda' = \lambda$。
:::

::: lean prop:varp-isoperimetric
:::

::: pitfall pit:varp-abnormal (自身即为驻定的约束)
设$G$为长度，其值等于两端点间的距离。满足该约束的曲线只有直线段，差别仅在参数化。因此，对每个不依赖于参数的$S$，该线段在约束下都是驻定的。但它未必满足$L - \lambda K$的方程。该线段对$G$是驻定的，所以该命题不适用。
:::

## 直线上方的最大面积

一条曲线从$(0, 0)$延伸到$x$轴上的某一点，其长度为$\ell$。曲线与轴之间的面积为$\int y \, dx$，带有符号。这条曲线应在何处结束，应具有何种形状？

::: proposition prop:varp-semicircle (半圆) {lean="none: the proof needs the arc length of a regular curve as a new parameter, which Mathlib does not have"}
设$(x, y) \colon [0, \pi] \to \mathbb{R}^2$是一条长度为$\ell$的正则$C^1$曲线，具有$y(0) = y(\pi) = 0$。则
$$ \int_0^\pi y\,x' \, dt \le \frac{\ell^2}{2\pi} . $$ {#eq:varp-semicircle}
等号成立当且仅当曲线是端点位于轴上的半圆，按顺时针方向走过。
:::

::: proof
两边都不依赖于参数。由@thm:arc-length-parametrization可知，可取常速$c = \ell/\pi$。则$x'^2 = c^2 - y'^2$，且$2yx' \le y^2 + x'^2$。所以
$$ 2\int_0^\pi y\,x' \, dt \le \int_0^\pi (y^2 - y'^2) \, dt + \pi c^2 \le \pi c^2 = \frac{\ell^2}{\pi} , $$ {#eq:varp-semicircle-steps}
其中第二步是@prop:varp-short-minimum的第2部分，结合了$h = y$。等式需要$y = R\sin t$和$x' = y$。然后得到$x = x(0) + R - R\cos t$，以及$\lvert R \rvert = c$。若$R > 0$，则为从左到右位于轴上方的半圆。若$R < 0$，则为从右到左位于轴下方的半圆。两者均沿顺时针方向运行。对于两者，@eq:varp-semicircle-steps都成立等号。
:::

::: example ex:varp-semicircle-multiplier (半圆的乘子)
设端点$(0, 0)$和$(d, 0)$固定，且$0 < d < \ell$。对于$L = y\,v_x$和$K = \lvert v \rvert$，拉格朗日量$L - \lambda K$给出方程
$$ \frac{d}{dt}\Big( y - \lambda\frac{x'}{\lvert v \rvert} \Big) = 0 , \qquad -\lambda\frac{d}{dt}\frac{y'}{\lvert v \rvert} = x' . $$ {#eq:varp-dido}
所以$y - \lambda x'/\lvert v \rvert = y_0$和$x + \lambda y'/\lvert v \rvert = x_0$是常数，且$(x - x_0)^2 + (y - y_0)^2 = \lambda^2$。每条驻定曲线都是圆弧，$\lvert\lambda\rvert$是它的半径。若端点也可沿轴移动，则$d = 2\ell/\pi$给出半圆，这是由@prop:varp-semicircle确定的最佳弧。
:::

对于$\ell = \pi$，半圆的面积是$\pi/2 = 1.570796$。一个高为$\pi/4$、底为$\pi/2$的矩形，所用绳子长度相同，其面积为$\pi^2/8 = 1.233701$。@exr:varp-isoperimetric-circle从墙移动到闭合曲线，圆形获胜。

::: check chk:varp-constraints
1. 求曲线 $\int_0^1 y'^2 \, dx$ 在 $y(0) = y(1) = 0$ 和 $\int_0^1 y \, dx = 1$ 条件下的驻点曲线。
2. 在@ex:varp-semicircle-multiplier中，设$\lambda$为面积$A(\ell)$取最大时的乘子，端点可在轴上自由移动。比较$\lambda$与$A'(\ell)$。
3. 为什么@prop:varp-isoperimetric需要$\delta G(q) \ne 0$？指出证明中的相应步骤。
:::
