---
title: 双曲平面
---

由 Minding 定理，所有满足$K = -1$的曲面在每个点附近都彼此相似。本节给出它们的一个统一模型。它是@def:egr-abstract-metric意义下的抽象曲面：它是平面上的一个点集，带有一个第一基本形式，但没有映到空间中的映射。

## 半平面模型

::: definition def:ccs-hyperbolic-plane (双曲平面)
**双曲平面** $\mathbb{H}$是开放半平面 $\{ (u, v) : v > 0 \}$上的抽象表面，其
$$ E = G = \frac{1}{v^2} , \qquad F = 0 , \qquad ds^2 = \frac{du^2 + dv^2}{v^2} . $$ {#eq:ccs-hyperbolic-metric}
:::

::: lean def:ccs-hyperbolic-plane
:::

曲线$\boldsymbol{\alpha}(t) = (u(t), v(t))$（$a \le t \le b$）的长度为$\int_a^b \sqrt{u'^2 + v'^2}\,/\,v\;dt$。其长度是以$1/v$为权的欧氏长度，所以越靠近$u$轴，长度无界增大。区域$R$的面积为$\iint_R du\,dv/v^2$。该度量在每一点都是欧氏度量的倍数，所以$\mathbb{H}$中两条曲线的夹角就是它们的欧氏夹角。当复数能使公式更简短时，我们把点写成$z = u + iv$。

::: theorem thm:ccs-hyperbolic-curvature (双曲平面的曲率与等距变换)
双曲平面在每一点处的高斯曲率是$K = -1$。以下映射将$\mathbb{H}$映射到自身，是等距变换：平移$z \mapsto z + b$伴随着$b \in \mathbb{R}$，缩放$z \mapsto cz$伴随着$c > 0$，关于$u + iv \mapsto -u + iv$的反射，以及单位圆的反演$z \mapsto z/\lvert z \rvert^2$。
:::

::: proof
坐标是等温的，且满足$\lambda = 1/v^2$。由@thm:egr-isothermal，
$$ K = -\frac{\Delta \log\lambda}{2\lambda} = -\frac{v^2}{2}\,\frac{\partial^2}{\partial v^2}(-2\log v) = -\frac{v^2}{2} \cdot \frac{2}{v^2} = -1 . $$
每张映射都是$\mathbb{H}$到自身的微分同胚，因此由@thm:ffm-isometry-criterion可知，只需证明它保持$\lvert dz \rvert / v$。平移和反射保持$\lvert dz \rvert$和$v$。伸缩将两者都乘以$c$。反演是$w = z/\lvert z \rvert^2 = 1/\bar z$，所以$\lvert dw \rvert = \lvert dz \rvert/\lvert z \rvert^2$和$\operatorname{Im} w = v/\lvert z \rvert^2$，其比值为$\lvert dz \rvert/v$。
:::

::: lean thm:ccs-hyperbolic-curvature
:::

## 测地线

$E = G = \lambda$、$F = 0$的克里斯托费尔符号是$\Gamma^1_{11} = -\Gamma^1_{22} = \Gamma^2_{12} = \lambda_u/2\lambda$和$\Gamma^2_{22} = -\Gamma^2_{11} = \Gamma^1_{12} = \lambda_v/2\lambda$。对于$\lambda = v^{-2}$，这给出$\Gamma^2_{11} = 1/v$、$\Gamma^1_{12} = \Gamma^2_{22} = -1/v$，其余为$0$。因此，测地线方程是
$$ u'' - \frac{2u'v'}{v} = 0 , \qquad v'' + \frac{u'^2 - v'^2}{v} = 0 . $$ {#eq:ccs-hyperbolic-geodesics}

::: theorem thm:ccs-hyperbolic-geodesics (双曲平面的测地线)
$\mathbb{H}$的测地线以单位速度运行，沿垂直半直线$u = a$和沿半圆弧$(u - a)^2 + v^2 = r^2$、$v > 0$。通过每个点在每个方向上恰好有一条这样的曲线，且其上的单位速度测地线对所有$t \in \mathbb{R}$都有定义。
:::

::: proof
设$(u, v)$是一条单位速度的测地线，因此$u'^2 + v'^2 = v^2$。@eq:ccs-hyperbolic-geodesics的第一个方程说明$(u'/v^2)' = (u'' - 2u'v'/v)/v^2 = 0$。所以$u' = cv^2$，其中$c$为常数。

若$c = 0$，则$u$为常数，$v' = \pm v$与$v = v_0 e^{\pm t}$。测地线沿一条竖直半射线延伸，对所有$t$均有定义。

若$c \ne 0$，设$a = u + v'/(cv)$。由第二个方程得$vv'' - v'^2 = -u'^2 = -c^2v^4$，所以
$$ a' = u' + \frac{vv'' - v'^2}{cv^2} = cv^2 - \frac{c^2v^4}{cv^2} = 0 . $$
所以$a$是一个常数，$u - a = -v'/(cv)$，以及
$$ (u - a)^2 + v^2 = \frac{v'^2 + c^2v^4}{c^2v^2} = \frac{v'^2 + u'^2}{c^2v^2} = \frac{1}{c^2} . $$
测地线沿着以$(a, 0)$为圆心、$r = 1/\lvert c \rvert$为半径的半圆运行，且$u$是单调的，因为$u' \ne 0$。

过点$q$作一条竖直方向的半射线。在任何其他方向上，过$q$且垂直于该方向的直线与$u$轴相交于一点$(a, 0)$。以该点为圆心、经过$q$的半圆是唯一具有该切线的曲线，切点为$q$。具有这些初始值（@thm:geo-existence）的测地线沿着其中一条曲线运行，因此它沿着这条曲线运行。在角$\phi$内，由点$u = a + r\cos\phi$、$v = r\sin\phi$构成的角中，弧长元素为$d\phi/\sin\phi$，其积分在$\phi = 0$和$\phi = \pi$处发散。因此，一条半圆上的测地线需要无限时间才能到达任一端点，且其定义域为全体$t$。
:::

::: lean thm:ccs-hyperbolic-geodesics
:::

@fig:ccs-half-plane展示了通过一个点的测地线。$\mathbb{H}$中的任意两点恰在一条测地线上。通过一条测地线外的一点$\gamma$，有无穷多条测地线不与之相交$\gamma$。因此，在$\mathbb{H}$中欧几里得平行公设不成立，而平面几何的其他公设仍然成立。这是贝尔特拉米于1868年[@beltrami1868]发现的非欧几何的一个模型。点$(0, v_1)$与点$(0, v_2)$之间的距离是$\lvert \log(v_2/v_1) \rvert$（@exr:ccs-distance）。

## 三角形

$\mathbb{H}$中的[测地三角形]{.idx}是由三条测地线弧围成的简单区域，其三个顶点的内角分别为$\alpha$、$\beta$、$\gamma$。

::: proposition prop:ccs-hyperbolic-area (双曲三角形的面积)
一个测地三角形$T$在$\mathbb{H}$中，其角度为$\alpha$、$\beta$、$\gamma$，面积为$\pi - (\alpha + \beta + \gamma)$。特别地$\alpha + \beta + \gamma < \pi$，每个三角形的面积小于$\pi$。
:::

::: proof
半平面是一个图表，且$T$是其中的一个简单区域。由@thm:lgb-angle-sum可知，$\alpha + \beta + \gamma = \pi + \iint_T K\,dA = \pi - \operatorname{area}(T)$。
:::

::: lean prop:ccs-hyperbolic-area
:::

::: figure fig:ccs-half-plane {fig=g3-ccs-half-plane width=1.0}
左：通过点$(0, 1)$、方向相差$15^\circ$的$\mathbb{H}$的测地线。右：一个角分别为$\alpha$、$\beta$、$\gamma$的测地线三角形，以及位于两条直线$u = \pm 1$之间半圆$u^2 + v^2 = 1$上的区域，其面积为$\pi$。
:::

面积趋近于$\pi$，当三个顶点移向$u$轴时，角度趋近于$0$。对于区域$\lvert u \rvert < 1$，是$v > \sqrt{1 - u^2}$的@fig:ccs-half-plane，其边仅在$u$轴和无穷远处相交。
$$ \int_{-1}^{1} \int_{\sqrt{1 - u^2}}^{\infty} \frac{dv}{v^2}\, du = \int_{-1}^{1} \frac{du}{\sqrt{1 - u^2}} = \pi . $$
所以双曲平面上的三角形可以有很长的边，但绝不会有很大的面积。

## 半平面中的伪球面

设$\mathbf{x}(s, \theta)$为从@prop:ccs-pseudosphere出发的伪球面的坐标图，带有$ds^2 + e^{-2s}d\theta^2$，且设$v = e^s$和$u = \theta$。则$ds = dv/v$和$e^{-2s}d\theta^2 = du^2/v^2$，因此度量变为@eq:ccs-hyperbolic-metric。

::: example ex:ccs-pseudosphere-map (伪球面作为双曲平面一部分的商空间)
映射$\Phi(u, v) = \mathbf{x}(\log v, u)$将$\mathbb{H}$中区域$v > 1$映到伪球面上，是局部等距，且$\Phi(u + 2\pi, v) = \Phi(u, v)$。$0 \le u < 2\pi$、$v > 1$的条带一一映到整个伪球面。竖直线映为经线，水平线$v = \text{const}$映为纬线，直线$v = 1$映为边界。
:::

伪球面的测地线是$\mathbb{H}$中测地线部分在$v > 1$中的像。半径为$r > 1$的半圆离开边缘，上升到平行线$s = \log r$，再返回边缘。@fig:ccs-pseudosphere-map展示了带状区域、一个三角形及其像。只有子午线会永远上升。

::: figure fig:ccs-pseudosphere-map {fig=g3-ccs-pseudosphere-map width=1.0}
左图：半平面中的带坐标线的条带$0 \le u \le 2\pi$、$1 \le v \le 5$以及一个测地三角形。右图：它们在伪球面上经$\Phi$的像。三角形在两幅图中具有相同的角和相同的面积。
:::

::: check chk:ccs-hyperbolic-plane
1. 求从$(0, 1)$到$(a, 1)$的水平线段的双曲长度。
2. 求通过$(0, 1)$和$(2, 1)$的测地线。
3. 在$\mathbb{H}$中的测地三角形的角为$\pi/2$、$\pi/4$和$\pi/6$。求其面积。
:::
