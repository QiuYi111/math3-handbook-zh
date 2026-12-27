---
title: 测地三角形
---

在平面上，三角形的内角和为$\pi$。在球面上画一个由三条大圆弧构成的三角形，其内角和会更大。例如，一个顶点位于北极，另两个顶点位于赤道、经度相差$90^\circ$的三角形，有三个直角。在双曲面（鞍面）上，内角和则更小。局部高斯-博内定理给出了精确值，而@fig:lgb-triangles展示了这三种情况。

## 角的和

::: definition def:lgb-geodesic-triangle (测地三角形)
**测地多边形**是一个简单区域，其正向边界是一条曲线多边形，各边为测地线的弧段（@def:geo-geodesic）。**测地三角形**是有三个顶点的测地多边形。测地多边形的内角是数$\pi - \theta_i$，其中$\theta_i$是它的外角。
:::

内角在$(0, 2\pi)$中，因为外角在$(-\pi, \pi)$中。单位速度的测地线在每一点处都有$\kappa_g = 0$，所以沿测地多边形的边，@eq:lgb-gauss-bonnet的第一个和等于$0$。

::: theorem thm:lgb-angle-sum (测地多边形的角和) {lean="none: this library has only the step from the local Gauss-Bonnet formula, which is a hypothesis here"}
设$P$为一个测地多边形，有$n$个顶点及内角$\alpha_1, \dots, \alpha_n$。则
$$ \alpha_1 + \dots + \alpha_n = (n - 2)\pi + \iint_P K\,dA . $$ {#eq:lgb-angle-sum}
特别地，一个测地三角形 $T$，其内角为 $\alpha$、$\beta$、$\gamma$，具有 $\alpha + \beta + \gamma = \pi + \iint_T K\,dA$。
:::

::: proof
各边满足$\kappa_g = 0$，所以由@thm:lgb-gauss-bonnet得$\iint_P K\,dA + \sum_{i=1}^{n} (\pi - \alpha_i) = 2\pi$。解出各$\alpha_i$之和。
:::

因此，$K$的符号决定了该差值的符号：在$K > 0$处，测地三角形的三个角之和大于$\pi$；在$K < 0$处小于；而在$K = 0$的曲面上，三个角之和恰好等于$\pi$。角度与曲率都是内蕴的，因此，测量员只要在地面上测量大三角形的角度，就能在不离开这片土地的情况下求出其内部的总曲率。

::: figure fig:lgb-triangles {fig=g3-lgb-triangles width=1.0}
三个测地三角形。（a）在单位球面上，顶点位于北极以及赤道上经度为$0^\circ$和$70^\circ$的点。三个角分别为$70^\circ$、$90^\circ$和$90^\circ$，内角和比$180^\circ$多$70^\circ$，这正是面积$7\pi/18$。（b）在圆柱面上：各边是两条螺旋线和一个圆，内角和为$180^\circ$。（c）在伪球面上，@ex:lgb-pseudosphere-triangle所给的三角形：内角和为$164.9^\circ$，比$180^\circ$少面积$0.264$。
:::

::: example ex:lgb-cylinder-triangle (圆柱面上的三角形)
在圆柱面$\mathbf{x}(u, v) = (\cos u, \sin u, v)$上，系数为$E = G = 1$和$F = 0$，所以该图是平面的局部等距映射，且$K = 0$。测地线是平面中直线的像：圆$v = \text{const}$、竖直线和螺旋线。取平面中顶点为$(0, 0)$、$(2, 0)$和$(1, 1.5)$的三角形。它的像是测地三角形，三条边分别是圆$v = 0$的一段弧和两段螺旋线弧。该图保持角度，所以内角就是平面三角形的内角，它们之和为$\pi$，如@thm:lgb-angle-sum对$K = 0$所述。
:::

## 吉拉德定理

在半径为$r$的球面上，曲率是常数$1/r^2$，测地线是大圆。然后@thm:lgb-angle-sum变为面积的公式。

::: theorem thm:lgb-girard (吉拉德定理) {lean="none: this library has only the step from the angle sum of a geodesic triangle, which is a hypothesis here"}
一个半径为$r$的球面上，内角分别为$\alpha$、$\beta$、$\gamma$的测地三角形$T$的面积为
$$ A(T) = r^2\,(\alpha + \beta + \gamma - \pi) . $$ {#eq:lgb-girard}
:::

::: proof
由@thm:lgb-angle-sum，$\alpha + \beta + \gamma - \pi = \iint_T r^{-2}\,dA = A(T)/r^2$。
:::

数$\alpha + \beta + \gamma - \pi$称为该三角形的[球面过剩]{.idx}。该定理还有一个不用曲率的证明，@fig:lgb-girard展示了这个证明。从点$\mathbf{p}$到对径点$-\mathbf{p}$的两条大圆弧把球面分成两个[月牙形]{.idx}。在角处角度为$\alpha$的月牙形，面积为$2\alpha r^2$。事实上，绕经过$\mathbf{p}$的轴旋转会把月牙形映到具有相同角度的月牙形，所以月牙形的面积与$\alpha$成正比。当$\alpha = \pi$时，月牙形是半球，面积为$2\pi r^2$。

现在将$T$的三条边延长成大圆。每对圆把球面分成四个月牙形。在角为$\alpha$的顶点处，取包含$T$的月牙形，以及包含对径三角形$-T$的对径月牙形。这样得到两个角为$\alpha$的月牙形，同样还有两个角为$\beta$的月牙形和两个角为$\gamma$的月牙形。这六个月牙形覆盖整个球面。它们把$T$和$-T$的每个点各覆盖三次，其余每个点覆盖一次，三个圆上的弧除外，这些弧没有面积。所以
$$ 2(2\alpha r^2 + 2\beta r^2 + 2\gamma r^2) = 4\pi r^2 + 2A(T) + 2A(-T) = 4\pi r^2 + 4A(T) , $$
这就是@eq:lgb-girard。两个证明一致，这是必然的：对于球面，局部高斯-博内定理与月牙形分割衡量的是同一事物。

::: figure fig:lgb-girard {fig=g3-lgb-girard width=1.0}
用月牙形证明吉拉德定理。（a）测地三角形$T$及其三条边所在的三个大圆。（b）角为$\alpha$的两个月牙形：一个包含$T$，另一个是相对的一个，包含$-T$。（c）全部六个月牙形：它们各自把$T$和$-T$各覆盖三次，球面其余部分覆盖一次。
:::

::: example ex:lgb-icosahedron (球面二十面体)
将正二十面体的二十个面从其中心投影到半径为$r$的外接球面上。这得到二十个全等的测地三角形，覆盖整个球面，在十二个顶点中的每个顶点处有五个。所以每个角为$2\pi/5$，由@eq:lgb-girard可知，每个三角形的面积为$r^2(6\pi/5 - \pi) = \pi r^2/5$。二十个三角形的总面积为$4\pi r^2$，即球面的面积，这是必然的。
:::

## 负曲率三角形

第12章表明，伪球面上有$K = -1$，并且上半平面中的区域$v > 1$在度量$(du^2 + dv^2)/v^2$下通过局部等距映射到这个伪球面上（@ex:ccs-pseudosphere-map）。在这个图中，测地线是竖直线以及圆心在$u$轴上的半圆（@thm:ccs-hyperbolic-geodesics）。角度就是平面中的角度，因为该度量是点积的倍数。

::: example ex:lgb-pseudosphere-triangle (伪球面上的三角形)
取半平面内的三点$A = (0, 1.5)$、$B = (0, 4)$和$C = (1.5, 2.5)$。边$AB$位于直线$u = 0$上。边$AC$位于过$A$和$C$的半圆上，其圆心在$u$轴上，即点$(25/12, 0)$；边$BC$位于以$(-5/2, 0)$为圆心的半圆上。三条弧均位于$v > 1$内，因此它们的像构成伪球面上的一个测地三角形。三条弧在顶点处切线之间的夹角约为$35.75^\circ$、$57.99^\circ$和$71.13^\circ$，其和为$164.88^\circ$。该三角形的面积是
$$ \int_0^{1.5} \int_{v_1(u)}^{v_2(u)} \frac{dv\,du}{v^2} \approx 0.26394 , $$
其中$v_1$和$v_2$描述这两个半圆。由于$K = -1$，由@thm:lgb-angle-sum可知内角和为$\pi - 0.26394$，即$164.88^\circ$。@exr:lgb-pseudosphere-triangle要求给出详细过程。
:::

在伪球面上，每个测地三角形的内角和都小于$\pi$，而它的面积等于$\pi$减去内角和，所以无论边长多长，面积都小于$\pi$（@prop:ccs-hyperbolic-area）。

## 小三角形

内角和也表明一个小测地三角形与平面上三角形的差异有多大。在球面上，答案是测量员熟知的一条经典规则。

::: theorem thm:lgb-legendre (勒让德定理)
设$T$是半径为$r$的球面上的测地三角形，边为$a$、$b$、$c$，角为$\alpha$、$\beta$、$\gamma$，球面过剩为$\varepsilon = \alpha + \beta + \gamma - \pi$。设$\alpha'$、$\beta'$、$\gamma'$是与它具有相同边长$a$、$b$、$c$的平面三角形的角。如果三条边都不超过$\ell$，则
$$ \alpha' = \alpha - \frac{\varepsilon}{3} + O\Big( \frac{\ell^4}{r^4} \Big) , $$
对$\beta'$和$\gamma'$也有相同的结论。
:::

这里不证明该定理。它说明，在$\ell^2/r^2$阶精度下，球面从三个角中平均地扣除过剩$\varepsilon$。由@eq:lgb-girard，过剩等于面积除以$r^2$，而面积接近平面三角形的面积。所以测量员可以把球面三角形当作平面三角形来解：从每个测得的角中减去过剩的三分之一，再用平面公式。地球上的一个三角形（$r \approx 6371$千米），若三边都是$50$千米，则面积约为$1083$千米$^2$，过剩约为$2.67 \times 10^{-5}$，即$5.5$弧秒。这个数值很小，但比十八世纪优良仪器的误差还大。

::: check chk:lgb-triangles
1. 一个单位球面上的测地三角形的三个角分别为$\frac{\pi}{2}$、$\frac{\pi}{3}$和$\frac{\pi}{3}$。求它的面积。
2. 一个具有$K < 0$的曲面上的测地三角形可以有两个直角吗？
3. 一个曲面上的测地四边形有四个直角。它的总曲率是多少？
:::
