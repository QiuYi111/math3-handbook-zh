---
title: 极限圆与镶嵌
---

在欧几里得平面中，大半径的圆看起来像直线，且到一条直线固定距离的曲线也是直线。但在双曲平面中，这两类情形都不成立。每一种都产生一种新的曲线，且每一种在模型中都是欧几里得圆。

## 极限圆与等距曲线

::: definition def:pdh-horocycle (极限圆) {lean="none: the definition uses connected curves that meet lines at right angles, which this library has not defined yet"}
设$p$为理想点。以$p$为中心的**水平线**是一条连通曲线，它与每一个具有端点$p$的直线相交成直角。
:::

在$\mathbb{U}$中以$p = \infty$为基准，终点为$p$的线段是竖直半射线，因此每一点处的水平切线都为水平方向，该曲线是一条直线$\operatorname{Im} z = c$。将$\infty$映射到实轴上的点$p$的莫比乌斯变换，会将这条直线变为通过$p$且与实轴相切的圆。在$\mathbb{D}$中，水平线是位于$\mathbb{D}$内部、与单位圆相切的圆，如@fig:pdh-horocycles所示。最低点为$i$、欧氏半径为$\rho$的圆是一个双曲圆，随着$\rho$增大，它趋近于水平线$\operatorname{Im} z = 1$。因此，水平线是圆心在无穷远的圆。抛物型等距变换$z \mapsto z + t$（@def:hyb-parabolic）会使每一个水平线$\operatorname{Im} z = c$沿自身移动，如同绕某点旋转会使每个圆绕该点沿自身移动。弧$\operatorname{Im} z = c$从$x_1 + ic$到$x_2 + ic$的长度为$|x_2 - x_1|/c$，因此两条终点为$\infty$的线段随高度上升而逐渐靠近，其距离趋于$0$，如@def:hyb-limiting-parallel所示。

::: definition def:pdh-equidistant (等距曲线) {lean="none: the definition uses the distance from a point to a line, which this library has not defined yet"}
设$\ell$为一条直线，$h > 0$为一个点。$\ell$的**等距曲线**是位于$\ell$一侧的所有点的集合，这些点到$\ell$的距离为$h$。点$z$到$\ell$的距离是点$z$到$\ell$上某点的最短距离。
:::

取$\ell$为$\mathbb{U}$的虚轴，且$z = s e^{i\varphi}$与$0 < \varphi < \pi/2$。等距映射$z \mapsto z/s$保持$\ell$，因此可取$s = 1$。对于$\ell$上的点$iy$，
$$\cosh d(e^{i\varphi}, iy) = 1 + \frac{\cos^2 \varphi + (y - \sin \varphi)^2}{2 y \sin \varphi} = \frac{1 + y^2}{2 y \sin \varphi} \ \ge\ \frac{1}{\sin \varphi},$$
当且仅当$y = 1$时取等号。因此，从$s e^{i\varphi}$到$\ell$的距离是$h$，其中$\cosh h = 1/\sin \varphi$。曲线$\ell$的等距曲线是从$0$出发的射线$\arg z = \varphi$。它们与$\ell$有相同的端点，但不是直线，因为它们不以直角与实轴相交。在$\mathbb{D}$中，直径的等距曲线是经过其两个端点的圆弧。

::: figure fig:pdh-horocycles {fig=g2-pdh-horocycles width=0.5}
以$1$为中心的水平圆（即在$1$处与单位圆相切的圆），以及从$-i$到$i$的直径的等距曲线（以高亮显示），后者是经过$\pm i$的弧。
:::

## 理想三角形

::: definition def:pdh-ideal-triangle (理想三角形)
**理想三角形**以三个理想点为顶点，以连接这三个顶点的三条直线为边。@fig:pdh-ideal展示了$\mathbb{U}$中的一个理想三角形。
:::

::: lean def:pdh-ideal-triangle
:::

::: proposition prop:pdh-ideal-area (理想三角形) {lean="none: the proof needs the area of a triangle as its defect, which this library has not stated yet"}
所有理想三角形都全等，且每个三角形的面积为$\pi$。
:::

::: proof
设$p$、$q$、$r$为$\mathbb{U}$中的顶点。@prop:pdh-three-points的证明中的映射$T(z) = (z, q; p, r)$把$p$、$q$、$r$映为$0$、$1$、$\infty$，并且由@lem:pmap-cross-ratio-coordinates知，它具有形式$z \mapsto (az + b)/(cz + d)$，其中$a$、$b$、$c$、$d$为实数。若$ad - bc > 0$，则$T$是等距变换。若$ad - bc < 0$，则映射$z \mapsto T(\overline{z})$是等距变换（@thm:pdh-half-plane-isometries），并且它在实直线上与$T$一致。在这两种情形下，等距变换都把该三角形映为以$0$、$1$、$\infty$为顶点的理想三角形。由@thm:pdh-area-defect知，它的面积为$\pi$。
:::

::: figure fig:pdh-ideal {fig=g2-pdh-ideal width=0.62}
$\mathbb{U}$中顶点为$-1$、$1$和$\infty$的理想三角形（阴影部分）。它延伸至无穷远，但其面积为$\int_{-1}^{1} dx / \sqrt{1 - x^2} = \pi$。
:::

一个理想三角形没有角度可以再变小，所以$\pi$是三角形的最大面积。

## 正多边形密铺

::: definition def:pdh-regular-tiling (正多边形密铺) {lean="none: the definition uses convex polygons that tile the hyperbolic plane, which this library has not defined yet"}
双曲平面上的**正则密铺**$\{p, q\}$是一族覆盖整个平面的全等凸多边形。每个多边形有$p$条相等的边和$p$个相等的角；两个多边形要么不相交，要么共用一个顶点，要么共用一条边；每个顶点处有$q$个多边形相交。
:::

::: theorem thm:pdh-tilings (正镶嵌) {lean="none: the statement uses regular tilings, which this library has not defined yet"}
对于$p, q \ge 3$，双曲平面上存在正则密铺$\{p, q\}$，当且仅当
$$\frac{1}{p} + \frac{1}{q} < \frac{1}{2}.$$
每块砖的面积为$(p - 2)\pi - 2\pi p / q$，从砖的中心到顶点的距离$R$满足$\cosh R = \cot(\pi/p) \cot(\pi/q)$。
:::

::: proof
顶点处的$q$个角相等，其和为$2\pi$，所以每块砖的每个角都是$2\pi/q$。从一个顶点作对角线，把一块砖分成$p - 2$个三角形。这些三角形的角合起来就是砖的各个角，因此由@thm:pdh-area-defect
$$\operatorname{area} = (p - 2)\pi - p \cdot \frac{2\pi}{q},$$
而该式为正当且仅当$1/p + 1/q < 1/2$。

反之，设$1/p + 1/q < 1/2$。于是$\pi/p + \pi/q < \pi/2$，所以$\tan(\pi/p) \tan(\pi/q) < 1$，从而存在$R > 0$满足$\cosh R = \cot(\pi/p) \cot(\pi/q)$。在$\mathbb{D}$中取$p$个点$V_k = \tanh(R/2) e^{2\pi i k/p}$，它们到$0$的距离都是$R$，再按顺序用线段把它们连接起来。设$M$为$V_0 V_1$的中点。关于直线$OM$的反射交换$V_0$和$V_1$，所以三角形$O M V_0$在$M$处是直角，它在$O$处的角是$\pi/p$。设$\theta$为它在$V_0$处的角。对角应用余弦定理（@thm:hyb-dual-law-cosines），其中直角所对的边是$O V_0$，得到
$$0 = -\cos \frac{\pi}{p} \cos \theta + \sin \frac{\pi}{p} \sin \theta \cosh R,$$
所以$\cot \theta = \tan(\pi/p) \cosh R = \cot(\pi/q)$，且$\theta = \pi/q$。因此该多边形的角为$2\pi/q$。绕$0$旋转$2\pi/p$以及在多边形各边上的反射生成一个等距变换群。庞加莱多边形定理[@poincare1882; @ratcliffe2019]表明，该多边形在这个群作用下的像覆盖$\mathbb{D}$，并且只在边和顶点处相交。这里不证明该定理。@fig:pdh-opening展示了$\{7, 3\}$的情形。
:::

对于$\{7, 3\}$，公式给出$\cosh R = \cot(\pi/7) \cot(\pi/3) \approx 1.199$，所以$R \approx 0.621$，顶点位于$|z| = \tanh(R/2) \approx 0.301$上。每块砖的面积为$5\pi - 14\pi/3 = \pi/3$。在平面上，同样的角的计数给出$1/p + 1/q = 1/2$，以及三种密铺$\{3, 6\}$、$\{4, 4\}$和$\{6, 3\}$。

## 模密铺 {#sec:pdh-complex link=N5}

复分析研究半平面及其上的整数矩阵映射群。设$\Delta$为$\mathbb{U}$中顶点为$i$、$\omega = e^{i\pi/3}$和$\infty$的三角形。它的三条边分别在直线$\operatorname{Re} z = 0$、$\operatorname{Re} z = 1/2$和$|z| = 1$上，在$i$、$\omega$和$\infty$处的角分别为$\pi/2$、$\pi/3$和$0$。由@thm:pdh-area-defect知，它的面积为$\pi - \pi/2 - \pi/3 = \pi/6$。它各边上的反射为
$$s_1(z) = -\overline{z}, \qquad s_2(z) = 1 - \overline{z}, \qquad s_3(z) = 1/\overline{z}.$$
乘积$s_2 s_1(z) = z + 1$和$s_3 s_1(z) = -1/z$具有整数矩阵，行列式为$1$，它们生成@def:ell-modular-group的模群的作用，该群通过莫比乌斯变换作用于$\mathbb{U}$（@def:conf-mobius）。$\Delta$在由$s_1$、$s_2$、$s_3$生成的群作用下的像铺满$\mathbb{U}$，如@fig:pdh-modular所示。$\Delta$与$s_1(\Delta)$的并集是@prop:ell-fundamental-domain的基本域，面积为$\pi/3$。

::: figure fig:pdh-modular {fig=g2-pdh-modular width=0.9}
$\mathbb{U}$由三角形$\Delta$（以高亮显示）及其关于各边的反射像组成的密铺，该三角形的三个角为$\pi/2$、$\pi/3$和$0$。每块砖的面积为$\pi/6$。
:::

$\mathbb{D}$的全纯双射是@thm:conf-disc-automorphisms中的映射，它们正是保持定向的@thm:pdh-disc-isometries的等距变换。@def:conf-hyperbolic-distance的距离正是这里的距离，因为$d(z, w) = d(0, \varphi_w(z)) = 2 \operatorname{artanh} |\varphi_w(z)|$。于是 Schwarz-Pick 引理（@thm:conf-schwarz-pick）说明，从$\mathbb{D}$到自身的全纯映射不会增大双曲距离。

::: check chk:pdh-tilings
1. 求$\mathbb{U}$中以$0$为中心、经过$i$的水平圆。
2. $\{3, 7\}$、$\{4, 4\}$、$\{5, 4\}$和$\{3, 6\}$中哪些是双曲密铺？对其中每个是双曲密铺的，给出其砖的面积。
3. 证明$s_3 s_2$的阶为$3$。
:::
