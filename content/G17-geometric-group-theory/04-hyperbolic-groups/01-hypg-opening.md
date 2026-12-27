---
title: 两种三角形
---

在平面上取一个顶点为$(0, 0)$、$(n, 0)$和$(0, n)$的三角形。长边的中点$(\frac n2, \frac n2)$到另外两边的距离为$\frac n2$，该距离随$n$增大而增大。

在树中，任意两点之间恰好有一条测地线。三角形的三条边构成一个三脚架，每条边都位于另外两条边的并集中。距离始终是$0$。在双曲平面上，它并非$0$，但所有三角形都有一个上界。

## 理想三角形

设$\mathbb{H}^2$为上半平面。$\mathbb{H}^2$的一条直线是竖直的半射线或一个以实轴上点为圆心的半圆。$\mathbb{R} \cup \{\infty\}$中任意两个不同的点恰好是某一条直线的两个端点。一个理想三角形由$\mathbb{R} \cup \{\infty\}$中的三个不同点——其顶点——及其连接它们的三条直线——其边——构成。这些顶点不属于$\mathbb{H}^2$。

::: lemma lem:hypg-vertical (到竖直线的距离)
点$x + iy$到直线$\operatorname{Re} z = x_0$的距离$s$满足$\sinh s = \frac{\lvert x - x_0 \rvert}{y}$。
:::

::: proof
设 $h = \lvert x - x_0 \rvert$。由 @eq:qiso-half-plane可知，距离 $d$ 到 $x_0 + it$ 满足
$$ \cosh d = 1 + \frac{h^2 + (t - y)^2}{2ty} = \frac{h^2 + y^2}{2ty} + \frac{t}{2y} \geq \frac{\sqrt{h^2 + y^2}}{y} , $$
当且仅当$t = \sqrt{h^2 + y^2}$时取等。因此$\cosh^2 s = 1 + \frac{h^2}{y^2}$。
:::

::: proposition prop:hypg-plane (双曲平面上的三角形)
设一个在$\mathbb{H}^2$中的三角形，其顶点位于$\mathbb{H}^2$，或为理想三角形。每条边上的任意一点到另外两条边的并集的距离至多为$\log(1 + \sqrt2) = 0.8814$。对于理想三角形，不存在更小的常数。
:::

::: proof
理想三角形。映射$z \mapsto -\frac{1}{z - a}$和$z \mapsto \lambda z + t$以及$\lambda > 0$是等距变换。第一个将顶点$a$移动到$\infty$，第二个将两个实点移动到$-1$和$1$。因此设顶点为$-1, 1, \infty$，且$p$位于$-1$与$1$之间的边上。这是半圆$\lvert z \rvert = 1$，以及$p = e^{i\theta}$与$0 < \theta < \pi$。由@lem:hypg-vertical知，它到两条竖直边的距离$s_1$和$s_2$满足
$$ \sinh s_1 \sinh s_2 = \frac{1 - \cos\theta}{\sin\theta} \cdot \frac{1 + \cos\theta}{\sin\theta} = 1 . $$
较小的一个至多是$s$与$\sinh s = 1$的和，即$\log(1 + \sqrt2)$。对于$p = i$，两者都等于它。

*$\mathbb{H}^2$中的角。* 如果三个角点共线，那么每条边都包含在另两条边的并中。因此设$x, y, z$不共线，并设$p$为边$[x, y]$的内点。使用圆盘模型，使$p$位于中心$0$。经过$x$、$y$和$z$的半径终止于单位圆上的点$x', y', z'$，并且$x' = -y'$。由第一部分，从$x'$到$z'$的直线上有某点$q$满足$d(p, q) \leq \log(1 + \sqrt2)$，或者将$x'$换成$y'$时同样成立。两种情形类似。从$x'$到$z'$的直线将圆盘切成两部分，且$x$和$z$位于$0$所在的部分。经过$x$和$z$的直线与它至多相交于一点，因此$[x, z]$仍留在$0$所在的部分。它只在端点处与经过$x$和经过$z$的直径相交，因此它停留在通向$x'$和$z'$的半径之间的扇形内。所以它与经过$q$的半径相交于位于$0$和$q$之间的点$q'$，于是$d(p, q') \leq d(p, q)$。
:::

::: example ex:hypg-ideal (理想三角形的内切圆)
顶点为$-1, 1, \infty$（@fig:hypg-ideal）。欧几里得圆以$2i$为圆心，半径为$1$，与三条边相切于$i$和$\pm 1 + 2i$。该圆与虚轴交于$i$和$3i$，因此其双曲中心为$i\sqrt3$，双曲半径为$\frac12 \log 3 = 0.5493$。三个切点之间的距离为$\operatorname{arcosh} \frac32 = 0.9624$。边$\operatorname{Re} z = 1$上离$i$最近的点是另一个点$1 + i\sqrt2$，距离为$0.8814$。
:::

::: figure fig:hypg-ideal {fig=g17-hypg-ideal width=1.0}
一个理想三角形及其内切圆。（a）在半平面中，顶点为$-1$、$1$和$\infty$。彩色线段把$i$连接到另外两边上最近的点$\pm 1 + i\sqrt2$，距离为$0.8814$。（b）圆盘中的同样情形。
:::

::: check chk:hypg-opening
1. 点$e^{i\theta}$与$\cos\theta = \frac35$到直线$\operatorname{Re} z = 1$的距离是多少？
2. 平面内的一个三角形，顶点为$(0, 0)$、$(0.1, 0)$、$(0, 0.1)$。一条边离另外两条边最多能有多远？为什么这不能说明大三角形的情况？
:::
