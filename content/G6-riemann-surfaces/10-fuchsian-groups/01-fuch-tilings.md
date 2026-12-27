---
title: 圆盘的铺砌
---

由第9.6节，每个亏格为$g \geq 2$的紧黎曼面都可由$\mathbb{D}$的自同构群$\Gamma$写成$\mathbb{D}/\Gamma$。该证明并未给出具体的群。本节通过图形寻找这些群。用一个多边形的若干副本铺满圆盘，就得到一个曲面：保留一个副本，把它的边粘合起来。

## 多边形的面积

我们使用圆盘和半平面，其度量由@prop:unfm-hyperbolic-metric给出。无穷远点是单位圆上的点，或是$\mathbb{R} \cup \{ \infty \}$中的点，用于$H$。一个集合是凸的，是指它包含其任意两点间的测地线段。具有$n$个顶点的测地多边形是由$n$条测地边围成的闭凸集，这些边依次在$n$个顶点处相交。顶点可以是无穷远点，此时其角度为$0$，因为两条边都在那里与边界正交。我们也允许在一条直边内部有角度为$\pi$的顶点。测地三角形的三个顶点不共一条测地线。

::: proposition prop:fuch-triangle-area (三角形的面积) {lean="none: Mathlib has the hyperbolic distance on the upper half-plane but no hyperbolic area and no geodesic triangles"}
角为$\alpha$、$\beta$、$\gamma$的测地三角形，其面积为$\pi - \alpha - \beta - \gamma$。允许顶点在无穷远，此时对应的角为$0$。
:::

::: proof
令第一个顶点位于无穷远。通过$H$的自同构，将它移到$\infty$。其余两个顶点就在以$\mathbb{R}$为圆心的半圆上，经过$z \mapsto \lambda z + b$后，这个半圆成为单位圆。三角形位于这个圆的上方，夹在过$e^{i(\pi - \alpha)}$和$e^{i \beta}$的两条竖直线之间（图@fig:fuch-octagon(a)）。从$e^{i\beta}$到圆心的半径与$\mathbb{R}$成$\beta$角，因此该圆与竖直线的夹角为$\beta$。对$\alpha$同理。由@prop:unfm-area可得，面积为
$$ \int_{- \cos \alpha}^{\cos \beta} \int_{\sqrt{1 - x^2}}^\infty \frac{dy \, dx}{y^2} = \int_{- \cos \alpha}^{\cos \beta} \frac{dx}{\sqrt{1 - x^2}} = (\pi - \alpha) - \beta . $$
现在设$A$、$B$、$C$在$H$中。延长从$A$经过$B$的边，使其延伸至无穷远点$E$，并设$\delta$为三角形$BEC$在$C$处的角。则$AEC$的角为$\alpha$、$0$、$\gamma + \delta$，而$BEC$的角为$\pi - \beta$、$0$、$\delta$。三角形$ABC$是差值，其面积为
$$ (\pi - \alpha - \gamma - \delta) - (\pi - (\pi - \beta) - \delta) = \pi - \alpha - \beta - \gamma . $$
:::

::: corollary cor:fuch-polygon-area (多边形的面积) {lean="none: the proof uses the area of a hyperbolic triangle, and Mathlib has no hyperbolic area"}
一个测地多边形有$n \geq 3$个顶点和$\alpha_1, \dots, \alpha_n$个角，其面积为$(n - 2) \pi - (\alpha_1 + \dots + \alpha_n)$。
:::

::: proof
一个角为$\pi$的顶点会使两项各增加$\pi$，因此我们可以将其省略。从一个顶点引出的对角线将凸多边形分割成$n - 2$个三角形，这些三角形的内角之和等于多边形的内角和。
:::

在平面上，角度之和总是为$(n - 2)\pi$，且与面积无关。较大的多边形具有较小的角度。

## 亏格为2曲面的八边形模型

亏格为$2$的曲面$M_2$是一个八边形，其边按单词$a b a^{-1} b^{-1} c d c^{-1} d^{-1}$粘合，八个顶点都成为同一个点（@prop:svk-surfaces）。对于平坦的八边形，这个点是奇点。各个角之和为$6 \pi$，但曲面上的一个点周围只能容纳$2 \pi$。在圆盘模型中，我们可以自由选择各个角。

::: example ex:fuch-octagon (内角为 π/4 的正八边形)
以$c \, e^{i k \pi/4}$、$0 \leq k \leq 7$为圆心、以$s = \sqrt{c^2 - 1}$为半径（其中$c > 1$）作八个圆。它们都与单位圆正交，因此是测地线。若相邻的圆相交，则$\mathbb{D}$中位于这八个圆之外的部分构成一个正八边形。设$v$为$\mathbb{D}$中两个相邻圆的公共交点。从$v$到两个圆心的半径之间的夹角为$\pi - \alpha$，其中$\alpha$是八边形的内角。由$v$和这两个圆心构成的三角形，其一半给出
$$ c \sin \frac{\pi}{8} = s \cos \frac{\alpha}{2} . $$
对于$\alpha = \frac{\pi}{4}$我们得到$c^2 \sin^2 \frac{\pi}{8} = (c^2 - 1) \cos^2 \frac{\pi}{8}$，所以$c^2 = \cos^2 \frac{\pi}{8} / \cos \frac{\pi}{4} = \frac{1 + \sqrt{2}}{2}$和$c = 1.0987$，$s = 0.4551$。面积是$6 \pi - 8 \cdot \frac{\pi}{4} = 4 \pi = 2 \pi (2 \cdot 2 - 2)$。
:::

::: figure fig:fuch-octagon {fig=g6-fuch-octagon width=1.0}
(a) 一个顶点在$\infty$的三角形，另外两个角为$\alpha$和$\beta$。(b) 各角均为$\frac{\pi}{4}$的正八边形。标有同一字母的边粘合在一起，使箭头方向一致。(c) 所得曲面是亏格为$2$的曲面，各边成为一个点的四条闭环路。
:::

现在的八个角加起来是$2 \pi$。对于具有相同字母的两条边，存在一个$\mathbb{D}$的自同构，它按照箭头所示将第一条边移动到第二条边，并将八边形置于它的另一侧。四个自同构$g_a, g_b, g_c, g_d$生成一个群$\Gamma$，我们预期在$\Gamma$作用下，八边形的像会无重叠地填满整个圆盘，如@fig:fuch-opening所示。每个顶点处有八个八边形相接。第10.4节证明了这一点，并且说明$\mathbb{D}/\Gamma$是一个亏格为$2$的黎曼曲面。图@fig:fuch-octagon(b)展示了粘合过程。

## 七边形铺砌

若三个七边形的内角为$\frac{2 \pi}{3}$，则可以在一个顶点处拼合。由例题的计算可知，这样的正七边形存在，只需把$\frac{\pi}{8}$、$\alpha = \frac{2 \pi}{3}$分别换成$\frac{\pi}{7}$。它的面积是$5 \pi - 7 \cdot \frac{2 \pi}{3} = \frac{\pi}{3}$。由这些七边形构成的@fig:fuch-klein的铺砌记为$\{ 7, 3 \}$。其中24个的面积是
$$ 24 \cdot \frac{\pi}{3} = 8 \pi = 2 \pi (2 \cdot 3 - 2) , $$
这适用于一个亏格为$3$的曲面。克莱因四次曲面的亏格是$3$，它由$24$个七边形[@klein1879; @levy1999]粘合而成。第10.5节利用它们构建了一个亏格为$3$的曲面。

::: figure fig:fuch-klein {fig=g6-fuch-klein width=0.75}
圆盘的铺砌$\{ 7, 3 \}$。阴影部分由$24$个七边形组成：中间1个，紧邻它的$7$个，下一环中的$14$个（共有$21$个），以及再下一环中的$2$个。该铺砌中的每个七边形都能经该曲面的群作用，恰好移到阴影部分的一个七边形上。
:::

那么我们要问：哪些自同构群属于铺砌？对给定的群如何找出一个基本多边形？哪些多边形能作为基本多边形？接下来三节回答这些问题。

::: check chk:fuch-tilings
1. 求顶点为$0$、$1$和$\infty$的三角形在$H$中的面积。
2. 一个具有$4g$条边的正多边形要贴附在一个亏格为$g \geq 2$且有一个顶点的曲面上。它的内角和面积是多少？
3. 为何不存在四个角都是直角的测地四边形？
:::
