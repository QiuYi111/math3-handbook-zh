---
title: 极坐标中的曲率
---

在测地极坐标下，第一基本形式只有一个系数$G$，而在正交坐标系中，$K$的公式变为沿每条径向测地线的、关于$\sqrt{G}$的微分方程。其初值在所有曲面上都相同。因此，高斯曲率说明了测地圆增长得有多快，而平坦曲面在局部上就是平面的一部分。

## 雅可比方程

::: theorem thm:geo-jacobi-polar (极坐标中的度量)
在关于$\mathbf{p}$的测地极坐标系中，设$E = 1$、$F = 0$和$g = \sqrt{G}$。则在点$\mathbf{x}(\rho, \theta)$处，有$K$。
$$ g_{\rho\rho} + K\,g = 0 , $$ {#eq:geo-jacobi}
且对每个$\theta$，当$\rho \to 0$时，$g \to 0$，$g_\rho \to 1$。此外，$g = \rho\,h$，其中$h(\rho, \theta)$是$(-\varepsilon, \varepsilon) \times \mathbb{R}$上的光滑函数，满足$h(0, \theta) = 1$。
:::

::: proof
利用$u = \rho$、$v = \theta$、$E = 1$和$\sqrt{EG} = g$，公式@eq:egr-orthogonal可表示为
$$ K = -\frac{1}{2g} \Big( \frac{G_\rho}{g} \Big)_\rho = -\frac{1}{2g}\,(2g_\rho)_\rho = -\frac{g_{\rho\rho}}{g} , $$
因为$G_\rho = 2g\,g_\rho$。这是@eq:geo-jacobi。

为求极限，令$\mathbf{u}(\theta) = \cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2$和$\mathbf{u}^\perp(\theta) = -\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2$。由链式法则，$\mathbf{x}_\theta = \rho\,d(\exp_{\mathbf{p}})_{\rho\mathbf{u}}(\mathbf{u}^\perp)$。对$\lvert \rho \rvert < \varepsilon$，令$h(\rho, \theta) = \lVert d(\exp_{\mathbf{p}})_{\rho\mathbf{u}}(\mathbf{u}^\perp) \rVert$。范数内的向量是$(\rho, \theta)$的光滑函数，且不为零，因为$\exp_{\mathbf{p}}$在$B_\varepsilon(\mathbf{0})$上是微分同胚。所以$h$是光滑的，由@thm:geo-exp-diffeo得$h(0, \theta) = \lVert \mathbf{u}^\perp \rVert = 1$。对$\rho > 0$，有$g = \lVert \mathbf{x}_\theta \rVert = \rho h$。于是$g \to 0$，$g_\rho = h + \rho h_\rho \to 1$。
:::

方程@eq:geo-jacobi是沿径向测地线的**雅可比方程**。当$K$为常数时，该方程系数为常数，其满足两个极限条件的解分别为$\sin(\sqrt{K}\rho)/\sqrt{K}$、$\rho$或$\sinh(\sqrt{-K}\rho)/\sqrt{-K}$，对应$K > 0$、$K = 0$或$K < 0$。在单位球面上，该解为$\sqrt{G} = \sin\rho$，正如我们在@sec:geo-exponential末尾所得到的。

## 测地圆的长度

函数$g = \rho h$在$(\rho, \theta)$中直至$\rho = 0$处光滑，因此在那里有关于$\rho$的泰勒展开。我们有$g(0, \theta) = 0$和$g_\rho(0, \theta) = 1$。由@eq:geo-jacobi及连续性，$g_{\rho\rho}(0, \theta) = -K(\mathbf{p}) \cdot 0 = 0$。函数@eq:geo-jacobi关于$\rho$的导数为$g_{\rho\rho\rho} = -(K \circ \mathbf{x})_\rho\,g - (K \circ \mathbf{x})\,g_\rho$。这里$(K \circ \mathbf{x})_\rho = dK(\mathbf{x}_\rho)$有界，因为$\lVert \mathbf{x}_\rho \rVert = 1$，且$g \to 0$，所以$g_{\rho\rho\rho}(0, \theta) = -K(\mathbf{p})$。在紧集$[0, \varepsilon/2] \times [0, 2\pi]$上四阶导数有界，由泰勒定理可得
$$ g(\rho, \theta) = \rho - \frac{K(\mathbf{p})}{6}\,\rho^3 + R(\rho, \theta) , \qquad \lvert R(\rho, \theta) \rvert \le M\rho^4 , $$ {#eq:geo-g-taylor}
有一个与$\theta$无关的常数$M$。

::: theorem thm:geo-circumference (伯特兰、迪居和普西乌) {lean="none: this library has only the step from the first formula to the second, not the expansion of the length of the geodesic circle"}
设$C(r)$为以$\mathbf{p}$为中心、半径为$r$的测地圆的长度。则
$$ C(r) = 2\pi r - \frac{\pi}{3}\,K(\mathbf{p})\,r^3 + O(r^4) , \qquad K(\mathbf{p}) = \lim_{r \to 0} \frac{3}{\pi} \cdot \frac{2\pi r - C(r)}{r^3} . $$ {#eq:geo-circumference}
:::

::: proof
对@eq:geo-g-taylor在$0 \le \theta \le 2\pi$上关于$\rho = r$积分，并使用@eq:geo-circle-length。
:::

曲面上的小虫可以用绳子测量$K(\mathbf{p})$。它从$\mathbf{p}$出发，沿各个方向走距离$r$，标出经过的点，并测量过这些点的闭曲线的长度。如果曲线比$2\pi r$短，曲率为正；如果更长，曲率为负。这又证明了$K$是内蕴的，而且不需要坐标卡。同样地，半径为$r$的测地圆盘的面积是$\pi r^2 - \frac{\pi}{12}K(\mathbf{p})\,r^4 + O(r^5)$（@exr:geo-area-proof）。@fig:geo-circumference比较了三个常曲率曲面。

::: figure fig:geo-circumference {fig=g3-geo-circumference width=0.75}
半径为$r$的测地圆与平面上的圆的周长之比$C(r)/(2\pi r)$，是在常曲率$K = 1$、$0$和$-1$的曲面上的情形。这三个比值分别是$\sin r/r$、$1$和$\sinh r/r$。虚线表示@eq:geo-circumference的前几项$1 - Kr^2/6$。计算机用龙格-库塔法求解了@eq:geo-jacobi，并把闭式解核对到$10^{-10}$的精度。
:::

## 平坦曲面

在所有点上具有$K = 0$的曲面是一个**平坦曲面**。第七章证明了局部等距于平面的曲面是平坦的。现在我们证明其逆命题。

::: corollary cor:geo-flat (平坦曲面局部是平面)
如果曲面上各点处的$K = 0$都为$S$，那么每一点$\mathbf{p}$都有一个邻域$V$，它与平面上的一个开圆盘等距。
:::

::: proof
设$V$是$\mathbf{p}$的半径为$\varepsilon$的正规邻域。由$K = 0$，@eq:geo-jacobi说明$g_{\rho\rho} = 0$，因此对$0 < \rho < \varepsilon$有$g = a(\theta)\rho + b(\theta)$。@thm:geo-jacobi-polar的两个极限给出$b = 0$和$a = 1$，所以有$G = \rho^2$。设$\boldsymbol{\iota} \colon T_{\mathbf{p}}S \to \mathbb{R}^2$是满足$\boldsymbol{\iota}(\mathbf{e}_1) = (1, 0)$和$\boldsymbol{\iota}(\mathbf{e}_2) = (0, 1)$的线性等距变换，并设$\boldsymbol{\psi} = \boldsymbol{\iota} \circ \exp_{\mathbf{p}}^{-1} \colon V \to B_\varepsilon(\mathbf{0})$。它是微分同胚，并把$\mathbf{x}(\rho, \theta)$映到$(\rho\cos\theta, \rho\sin\theta)$。在每个集合$\theta_0 < \theta < \theta_0 + 2\pi$上，$\mathbf{x}$和平面的极坐标图都满足$E = 1$、$F = 0$、$G = \rho^2$（@ex:egr-polar），所以由@thm:ffm-isometry-criterion，$\boldsymbol{\psi}$在$V \setminus \{\mathbf{p}\}$的每一点处保持第一基本形式。在$\mathbf{p}$处，由@thm:geo-exp-diffeo，其微分为$\boldsymbol{\iota}$，它保持内积。因此$\boldsymbol{\psi}$是等距变换。
:::

圆柱面和去掉顶点的圆锥面是平坦的，因此它们的每一小块都能不拉伸地铺到平面上。第12章用同样的方法证明明登定理：两个常曲率相同的曲面局部等距。

::: check chk:geo-polar-curvature
1. 在单位球面上检验$g = \sin\rho$是否满足@eq:geo-jacobi。
2. 在曲面上，以$\mathbf{p}$为中心、半径为$0.1$的测地圆的长度是$0.6280$。估算$K(\mathbf{p})$。
3. 在$\rho = 0$附近给出了一个度量$d\rho^2 + G\,d\theta^2$，它满足$\sqrt{G} = \rho + \rho^2$。为什么它不是某个光滑曲面测地极坐标的度量？
:::
