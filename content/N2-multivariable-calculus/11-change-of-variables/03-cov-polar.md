---
title: 极坐标
---

具有圆边的盘形、环形、扇形及其他区域在极坐标中是矩形。变量替换定理将这些区域上的积分转化为在$r$和$\theta$中的迭代积分，并带有额外因子$r$。

## 极坐标中的积分

::: theorem thm:polar-integral (极坐标中的积分)
设$\alpha < \beta \le \alpha + 2\pi$，设$g, h \colon [\alpha, \beta] \to \mathbb{R}$在$0 \le g \le h$上连续，且
$$ E = \{ (r\cos\theta, \, r\sin\theta) : \alpha \le \theta \le \beta, \ g(\theta) \le r \le h(\theta) \} . $$
然后对于每个在$E$上连续的函数$f$，
$$ \iint_E f \, dA = \int_\alpha^\beta \Big( \int_{g(\theta)}^{h(\theta)} f(r\cos\theta, \, r\sin\theta) \, r \, dr \Big) d\theta . $$ {#eq:cov-polar}
:::

::: proof
设$D = \{ (r, \theta) : \alpha \le \theta \le \beta, \ g(\theta) \le r \le h(\theta) \}$，是第10章中第二类区域，其中$\theta$扮演$y$的角色。它是一个紧致且乔丹可测的区域，极坐标映射$\mathbf{P}$，在$\mathbb{R}^2$上由相同公式定义，将其映射到$E$。$D$内部一点具有$\alpha < \theta < \beta$和$r > g(\theta) \ge 0$。在这些点上，雅可比行列式$r$不为零，且$\mathbf{P}$在此处是一一对应的。假设$\mathbf{P}(r, \theta) = \mathbf{P}(r', \theta')$满足$r, r' > 0$。则$r = r'$是到原点的距离。同时$\theta - \theta'$是$2\pi$的倍数，其绝对值小于$2\pi$，因此$\theta = \theta'$。由@cor:cov-boundary及在$D$上的菲比定理（@thm:fubini-region），
$$ \iint_E f \, dA = \iint_D f(r\cos\theta, \, r\sin\theta) \, r \, dr \, d\theta = \int_\alpha^\beta \int_{g(\theta)}^{h(\theta)} f(r\cos\theta, \, r\sin\theta) \, r \, dr \, d\theta . $$
:::

::: lean thm:polar-integral
:::

简言之：$dA = r \, dr \, d\theta$。本章开头的@fig:cov-polar-area-element说明了这个因子的来源。直线$r = \text{const}$和$\theta = \text{const}$把平面切成小的极坐标矩形。其中一个的边长沿径向为$\Delta r$，沿圆周为$r \, \Delta\theta$，所以面积约为$r \, \Delta r \, \Delta\theta$。精确面积是$\frac12 \big( (r + \Delta r)^2 - r^2 \big) \Delta\theta = (r + \frac12 \Delta r) \, \Delta r \, \Delta\theta$。

::: example ex:cov-disc (盘片与环形区域)
对于以原点为圆心、半径为$R$的圆盘$D_R$，取$g = 0$、$h = R$和$[\alpha, \beta] = [0, 2\pi]$。它的面积是
$$ \iint_{D_R} dA = \int_0^{2\pi} \int_0^R r \, dr \, d\theta = 2\pi \cdot \frac{R^2}{2} = \pi R^2 . $$
函数$e^{-x^2 - y^2} = e^{-r^2}$只依赖于$r$，而$r e^{-r^2}$的原函数是$-\frac12 e^{-r^2}$，所以
$$ \iint_{D_R} e^{-x^2 - y^2} \, dA = 2\pi \int_0^R r e^{-r^2} \, dr = \pi \big( 1 - e^{-R^2} \big) . $$ {#eq:cov-gauss-disc}
在直角坐标系中，内层积分$\int e^{-y^2} \, dy$无法用初等函数表示。在极坐标系中，因子$r$使积分变得简单。
:::

::: example ex:cov-cardioid (一个心形线)
心形线 $r \le 1 + \cos\theta$、$-\pi \le \theta \le \pi$的面积
$$ \int_{-\pi}^{\pi} \int_0^{1 + \cos\theta} r \, dr \, d\theta = \frac12 \int_{-\pi}^{\pi} (1 + 2\cos\theta + \cos^2\theta) \, d\theta = \frac12 (2\pi + 0 + \pi) = \frac{3\pi}{2} . $$
:::

::: example ex:cov-paraboloid (在抛物面之下)
位于平面$z = 0$与抛物面$z = 4 - x^2 - y^2$之间的实心体覆盖在圆盘$D_2$之上。其体积是
$$ \iint_{D_2} (4 - x^2 - y^2) \, dA = \int_0^{2\pi} \int_0^2 (4 - r^2) \, r \, dr \, d\theta = 2\pi \Big( 8 - 4 \Big) = 8\pi . $$
:::

::: pitfall pit:cov-forgot-r
最常见的错误是忘记因子$r$。没有这个因子，圆盘$D_R$的“面积”将是$\int_0^{2\pi} \int_0^R dr \, d\theta = 2\pi R$，这只是一个长度。单位可以快速检验：面积必须按$R^2$缩放。
:::

## 高斯积分再次出现

N1 通过对积分号下求导的方法证明了$\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$（@thm:gaussian-integral），而@ex:mult-gaussian表明，这给出了$e^{-x^2 - y^2}$在平面上的积分为$\pi$。极坐标把这个论证反过来，给出一个不需要特殊技巧的证明。

::: proposition prop:gaussian-integral-polar (用极坐标计算高斯积分)
$$ \int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi} . $$
:::

::: proof
设$I(a) = \int_{-a}^a e^{-x^2} \, dx$。由@ex:mult-product，函数$e^{-x^2 - y^2} = e^{-x^2} e^{-y^2}$在正方形$Q_a = [-a, a]^2$上的积分是$I(a)^2$。圆盘$D_a$包含在$Q_a$中，且$Q_a$包含在$D_{a\sqrt2}$中。被积函数为正，所以由@eq:cov-gauss-disc得
$$ \pi \big( 1 - e^{-a^2} \big) \le I(a)^2 \le \pi \big( 1 - e^{-2a^2} \big) . $$
当$a \to \infty$时，两个界都趋于$\pi$。所以$I(a)^2 \to \pi$，又因为$I(a) > 0$，得到$I(a) \to \sqrt\pi$。由于被积函数为正，且在$[0, a]$上的积分都以$\sqrt\pi / 2$为界，所以$e^{-x^2}$在$[0, \infty)$上的积分作为广义积分存在。因此该广义积分是$I(a)$的极限，即$\sqrt\pi$。
:::

::: lean prop:gaussian-integral-polar
:::

@fig:cov-gaussian-polar画出了钟面曲面$z = e^{-x^2 - y^2}$。它是旋转曲面，因此自然会把它下方的立体沿$z$轴切成许多薄环。半径为$r$的环面积约为$2\pi r \, \Delta r$，高为$e^{-r^2}$，而因子$r$正是使$r e^{-r^2}$容易积分的原因。

::: figure fig:cov-gaussian-polar {fig=n2-gaussian-polar width=0.6}
铃面$z = e^{-x^2 - y^2}$覆盖正方形$[-2, 2]^2$，其上画有圆$r = 0.5, 1, 1.5$。整个表面下的体积是$\pi$。半径为$R$的圆盘上的体积是$\pi(1 - e^{-R^2})$，因此半径为2的圆盘已包含其中98%的体积。
:::

## 可积奇点

第10章曾承诺判定函数$(x^2 + y^2)^{-p/2} = r^{-p}$在原点附近是否积分有限。该函数在每个环$\varepsilon \le r \le 1$上连续，由@eq:cov-polar得
$$ \iint_{\varepsilon \le r \le 1} \frac{dA}{r^p} = 2\pi \int_\varepsilon^1 r^{1 - p} \, dr = \begin{cases} \dfrac{2\pi}{2 - p} \big( 1 - \varepsilon^{2 - p} \big), & p \ne 2, \\[2mm] 2\pi \ln(1/\varepsilon), & p = 2 . \end{cases} $$
当$\varepsilon \to 0$时，极限为$2\pi/(2 - p)$当$p < 2$，为无穷大当$p \ge 2$。因此$r^{-1}$在平面原点附近可积，而$r^{-2}$不可积。在一维情形中分界线是$p = 1$：面积元中的因子$r$把分界线提高了一。在三维情形中该因子为$\rho^2$，@sec:cov-spherical表明分界线是$p = 3$。

::: check chk:cov-polar
1. 计算 $\iint_{D_2} (x^2 + y^2) \, dA$。
2. 求玫瑰曲线$r = \cos 2\theta$、$-\pi/4 \le \theta \le \pi/4$的一个花瓣的面积。
3. 计算 $\iint y \, dA$ 在单位圆上半部分的极坐标表示，并与 @ex:mult-half-disc 比较。
:::
