---
title: 长度、面积和圆
---

模型中的距离源自双曲面。我们现在在模型本身上测量曲线和区域，使用欧几里得积分，并赋予一个在边界附近逐渐增大的权重。

## 长度

::: definition def:pdh-length (双曲长度)
设$\gamma \colon [a, b] \to \mathbb{U}$是一条具有连续导数的曲线。它的**双曲长度元素**是$|dz| / \operatorname{Im} z$，其长度是
$$L(\gamma) = \int_a^b \frac{|\gamma'(t)|}{\operatorname{Im} \gamma(t)} \, dt.$$
在$\mathbb{D}$中，长度元素是$2 |dz| / (1 - |z|^2)$。
:::

::: lean def:pdh-length
:::

两个元素在凯莱映射下一致。从@prop:pdh-cayley-map，$\psi'(z) = 2i/(1 - z)^2$，所以
$$\frac{|\psi'(z)|}{\operatorname{Im} \psi(z)} = \frac{2}{|1 - z|^2} \cdot \frac{|1 - z|^2}{1 - |z|^2} = \frac{2}{1 - |z|^2}.$$
第一类等距变换$T$由@thm:pdh-half-plane-isometries的证明可知$|T'(z)| = (ad - bc)/|cz + d|^2 = \operatorname{Im} T(z) / \operatorname{Im} z$，反射$z \mapsto -\overline{z}$保持$|dz|$和$\operatorname{Im} z$。因此，等距变换保持每条曲线的长度。

::: theorem thm:pdh-geodesics-shortest (线段是最短的。) {lean="none: the proof is long and is left to a later pass"}
每条从$z$到$w$的曲线长度至少为$d(z, w)$。从$z$到$w$的线段长度为$d(z, w)$，且它是唯一具有此长度的曲线，除参数变化外。
:::

::: proof
将经过$z$和$w$的直线通过等距变换移到虚轴上，使得$z = i y_1$和$w = i y_2$与$y_1 < y_2$对应。写出$\gamma = x + i y$。然后
$$L(\gamma) = \int_a^b \frac{\sqrt{x'^2 + y'^2}}{y} \, dt \ \ge\ \int_a^b \frac{|y'|}{y} \, dt \ \ge\ \int_a^b \frac{y'}{y} \, dt = \ln \frac{y_2}{y_1} = d(z, w).$$
第一步的相等需要$x' = 0$，所以$\gamma$停留在虚轴上，第二步需要$y' \ge 0$，所以$\gamma$沿该线段运行一次。
:::

双曲平面的直线就是它的测地线，就像球面上的大圆一样。

## 面积

::: definition def:pdh-area (双曲面积)
**双曲面积**为一个区域 $R$ 的 $\mathbb{U}$ 是
$$\operatorname{area}(R) = \iint_R \frac{dx \, dy}{y^2}.$$
在$\mathbb{D}$中是$\iint 4 \, dx \, dy / (1 - |z|^2)^2$。
:::

::: lean def:pdh-area
:::

一个莫比乌斯变换$T$将小面积乘以$|T'(z)|^2$，因为它的导数是旋转和一个缩放因子$|T'(z)|$。在$|T'(z)| = \operatorname{Im} T(z) / \operatorname{Im} z$的情况下，等距变换保持面积不变。凯莱变换通过与长度相同的计算，将$\mathbb{D}$的权重变为$\mathbb{U}$的权重。

::: theorem thm:pdh-area-defect (面积与亏量) {lean="none: the proof needs the hyperbolic area as an integral, and it is long"}
内角为$\alpha$、$\beta$、$\gamma$的双曲三角形的面积等于它的角亏$\pi - \alpha - \beta - \gamma$（@def:hyb-defect）。当某些顶点是理想点时，这也成立，此时该处的角为$0$。
:::

::: proof
先令一个顶点为理想点 $\infty$。在 $\infty$处的两条边是竖直的射线，第三条边位于一条半圆上。经过一个映射 $z \mapsto kz + t$，其中 $k > 0$ 和 $t$ 为实数，该映射是等距变换，半圆变为单位圆，有限顶点为 $e^{i(\pi - \alpha)}$ 和 $e^{i\beta}$，其中 $\alpha$ 和 $\beta$ 是它们的角。然后
$$\operatorname{area} = \int_{-\cos \alpha}^{\cos \beta} \int_{\sqrt{1 - x^2}}^{\infty} \frac{dy}{y^2} \, dx = \int_{-\cos \alpha}^{\cos \beta} \frac{dx}{\sqrt{1 - x^2}} = \int_{\beta}^{\pi - \alpha} d\theta = \pi - \alpha - \beta,$$
用$x = \cos \theta$。

现在设$ABC$为一个三角形，其角为$\alpha$、$\beta$、$\gamma$。将边$AC$延长，经过$C$至端点$P$。三角形$ABP$是$ABC$与$CBP$的并集，二者仅在$BC$处相接。设$\delta$为三角形$CBP$在$B$处的角。三角形$CBP$在$C$处的角为$\pi - \gamma$。由第一种情形可知，
$$\operatorname{area}(ABC) = (\pi - \alpha - (\beta + \delta)) - (\pi - (\pi - \gamma) - \delta) = \pi - \alpha - \beta - \gamma.$$
如果$C$是理想的，立即使用第一种情况。如果$A$是理想的，而$B$和$C$不是，就重命名顶点。
:::

在第一种情况下，$e^{i\beta}$处的角是$\beta$。从$e^{i\beta}$引出的半径垂直于圆，竖直边也垂直于实轴。因此，边与圆之间的夹角等于半径与实轴之间的夹角。该定理回答了第十章的问题：三角形的亏缺等于其面积，球面三角形的过剩等于其面积（@thm:sph-girard）。

## 圆

::: theorem thm:pdh-circles (双曲圆) {lean="none: this library has not stated it yet"}
在$\mathbb{D}$和$\mathbb{U}$中，每一个双曲圆都是欧几里得圆，每一个模型内的欧几里得圆都是双曲圆。在$\mathbb{D}$中，以$0$为圆心、半径为$r$的圆是$|z| = \tanh(r/2)$。在$\mathbb{U}$中，以$x_0 + i y_0$为圆心、半径为$r$的圆，其欧几里得圆心是$x_0 + i y_0 \cosh r$，欧几里得半径是$y_0 \sinh r$。
:::

::: proof
在$\mathbb{D}$中，以$0$为圆心的圆是$|z| = \tanh(r/2)$，因为$d(0, z) = 2 \operatorname{artanh} |z|$。一个等距变换将每个点映射到$0$，且它是一个莫比乌斯或反莫比乌斯映射，因此它将欧几里得圆映射到欧几里得圆（@thm:pdh-inversion-circles）。所以，$\mathbb{D}$中的每一个双曲圆都是一个欧几里得圆，而凯莱映射在$\mathbb{U}$中也给出相同结果。在$\mathbb{U}$中，反射$z \mapsto 2x_0 - \overline{z}$固定圆心，因此该圆关于直线$\operatorname{Re} z = x_0$对称。它与这条直线相交于$x_0 + i y_0 e^{-r}$和$x_0 + i y_0 e^{r}$，由$d(ia, ib) = \ln(b/a)$可知。因此，它的欧几里得圆心是中点$x_0 + i y_0 \cosh r$，半径为$y_0 \sinh r$。反之，$\mathbb{U}$中以$x_0 + iY$为圆心、半径为$\rho < Y$的欧几里得圆，是双曲圆，其圆心为$\tanh r = \rho / Y$，半径为$y_0 = \sqrt{Y^2 - \rho^2}$，且凯莱映射将其映射到$\mathbb{D}$。
:::

双曲中心并非欧几里得中心：在$\mathbb{U}$中，它位于其下方，更靠近边界，如@fig:pdh-circles所示。

::: figure fig:pdh-circles {fig=g2-pdh-circles width=0.62}
半径为$1$的双曲圆在$\mathbb{U}$中，中心分别为$i/2$、$i$和$2i$（点）。它们是欧几里得圆，且每个中心位于欧几里得圆心之下。这三个圆全等，因为$z \mapsto 2z$是等距变换。
:::

::: proposition prop:pdh-circumference (圆的周长与面积) {lean="none: the proof is long and is left to a later pass"}
一个双曲圆的半径为$r$，其周长为$2 \pi \sinh r$，它所围成的区域面积为$4 \pi \sinh^2(r/2) = 2\pi (\cosh r - 1)$。
:::

::: proof
将中心置于$0$处于$\mathbb{D}$中，令$s = \tanh(r/2)$。圆$|z| = s$的长度为$2 \cdot 2 \pi s / (1 - s^2) = 2\pi \sinh r$，因为$2 \tanh(r/2)/(1 - \tanh^2(r/2)) = \sinh r$。在极坐标下，面积是
$$\int_0^{2\pi} \int_0^s \frac{4 t \, dt}{(1 - t^2)^2} \, d\theta = 4 \pi \left( \frac{1}{1 - s^2} - 1 \right) = \frac{4 \pi s^2}{1 - s^2} = 4 \pi \sinh^2 (r/2).$$
:::

对于小的 $r$，这些值接近 $2 \pi r$ 和 $\pi r^2$，即欧几里得值。对于大的 $r$，两者都趋近于 $\pi e^r$：双曲盘的周长和面积呈指数增长，而在球面上它们是有界的，在平面上则分别增长如 $r$ 和 $r^2$。

::: check chk:pdh-metric
1. 求从$i$到$1 + i$在$\mathbb{U}$中的水平线段的双曲长度，并与$d(i, 1 + i)$比较。
2. 求一个三角形的面积，其三个角分别为$\pi/2$、$\pi/4$和$\pi/8$。
3. 求双曲圆在$\mathbb{U}$中的欧几里得中心和半径，该双曲圆以$i$为圆心、$\ln 2$为半径。
:::
