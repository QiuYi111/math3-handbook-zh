---
title: 半平面内的拉普拉斯方程
---

设$U = \{ (x, y) : x \in \mathbb{R}, \ y > 0 \}$为上半平面。我们寻找$U$上的调和函数$u$，使它在直线$y = 0$上满足$u = f$：即边界温度给定时的稳定温度分布。表中的因子$e^{-2\pi y|\xi|}$是N5中某个核的变换，依据是@ex:ftr-four的第4部分和尺度变换。

::: definition def:fpde-half-plane-kernel (半平面的泊松核)
**半平面的泊松核**是函数族
$$ P_y(x) = \frac{1}{\pi} \, \frac{y}{x^2 + y^2} , \qquad y > 0 , \qquad \text{with } \hat P_y(\xi) = e^{-2\pi y |\xi|} . $$ {#eq:fpde-half-plane-kernel}
:::

::: lean def:fpde-half-plane-kernel
:::

N5 对这个核写出了$Q_y$。我们有$P_y > 0$、$\int P_y = \hat P_y(0) = 1$和$P_y(x) = y^{-1} P_1(x/y)$。所以@lem:fpde-means可用于$\varepsilon = y$的情形。各因子的乘积给出$P_y * P_{y'} = P_{y + y'}$。取$z = x + iy$，得到$P_y(x) = -\frac1\pi \operatorname{Im} \frac1z$，它在$U$上是调和的。这个核的衰减只有$x^{-2}$（@fig:fpde-half-plane）的量级。

::: figure fig:fpde-half-plane {fig=n8-fpde-half-plane width=0.8}
半平面在高度$y = 0.1$、$0.5$和$1$处的泊松核。在$x = 0$处的值分别为$\frac{1}{\pi y} = 3.183$、$0.637$和$0.318$，每个区域的面积都是$1$。
:::

::: theorem thm:fpde-half-plane (半平面中的狄利克雷问题) {lean="none: Mathlib has no Poisson integral for the half-plane"}
1. 设$f$在$\mathbb{R}$上有界且连续。则$u(x, y) = (P_y * f)(x)$在$U$上是调和的，满足$|u| \le \sup |f|$，并且当$(x, y) \to (x_0, 0)$时，有$u(x, y) \to f(x_0)$。它是$U$上唯一以这些函数值为边界值的有界调和函数。
2. 设 $f \in L^p(\mathbb{R})$ 与 $1 \le p < \infty$。则 $u(x, y) = (P_y * f)(x)$ 在 $U$、$\lVert u(\cdot, y) \rVert_p \le \lVert f \rVert_p$ 和 $u(\cdot, y) \to f$ 中于 $L^p$ 为 $y \to 0$。
3. 对于$f \in L^2(\mathbb{R})$我们有$\mathcal{F} u(\cdot, y) = e^{-2\pi y|\xi|} \mathcal{F} f$。
:::

::: proof
当$(x, y)$在$U$的一个紧子集内取值时，$P_y(x - s)$关于$x$和$y$的导数至多为$\frac{C}{1 + s^2}$，且$s$的这个函数属于每个$L^q$。因此，对任意有界的$f$以及任意$f \in L^p$，我们可以在积分号下求导，因此$u$与核一样是调和的。相应的界和极限为@lem:fpde-means。

为证唯一性，设$w$是两个具有相同边界值的有界解之差。我们可以取$w$为实值。当$w = 0$在$y = 0$上成立时，它在闭半平面上连续。由@thm:harm-schwarz-reflection，它通过$w(x, -y) = -w(x, y)$延拓为$\mathbb{C}$上的调和函数。该延拓有界，因此由@cor:harm-liouville它是常数，且该常数等于$0$。

第3部分中，@thm:ftr-convolution给出了$f \in \mathcal{S}(\mathbb{R})$的公式。两边在$f$关于$L^2$的范数下都是连续的，且$\mathcal{S}(\mathbb{R})$在那里是稠密的。
:::

有界性不能被忽略：$u(x, y) = y$是调和的，并且在直线上是$0$的。

::: remark rem:fpde-corner (为何不能取所有缓增数据)
函数$e^{-2\pi y|\xi|}$在$\xi = 0$处有一个角，因此它不是缓增的。它与一般的$\hat f \in \mathcal{S}'(\mathbb{R})$的乘积没有定义。积分也显示了同样的极限：对$f(x) = x^2$，乘积$P_y(x - s) \, s^2$当$|s| \to \infty$时趋于$\frac y\pi$，积分发散。
:::

## 从圆盘到半平面

N5 用@thm:harm-poisson-formula求出了单位圆盘上的调和函数。映射$\phi(z) = \frac{z - i}{z + i}$把$U$映到圆盘上，把$i$映到$0$，并把直线映到去掉点$1$的圆。直线上的点$s$映到$e^{i\theta} = \phi(s)$，其中$\frac{d\theta}{ds} = \frac{\phi'(s)}{i \, \phi(s)} = \frac{2}{(s + i)(s - i)} = \frac{2}{1 + s^2}$。对$z \in U$，有$1 - |\phi(z)|^2 = \frac{4y}{|z + i|^2}$和$|\phi(s) - \phi(z)|^2 = \frac{4 |s - z|^2}{(1 + s^2) |z + i|^2}$。于是圆盘的核就变成了我们的核：
$$ \frac{1}{2\pi} \, \frac{1 - |\phi(z)|^2}{|\phi(s) - \phi(z)|^2} \, d\theta = \frac1\pi \, \frac{y}{|s - z|^2} \, ds = P_y(x - s) \, ds . $$
解析变量变换把一个调和函数变为调和函数。

## 共轭函数

在$U$上，一个实调和函数$u$是全纯函数$u + iv$的实部。$v$的边界值是什么？设
$$ \tilde P_y(x) = \frac1\pi \, \frac{x}{x^2 + y^2} , \qquad \text{so that} \qquad P_y(x) + i \tilde P_y(x) = \frac{i}{\pi z} , \quad z = x + iy . $$

::: proposition prop:fpde-conjugate (希尔伯特变换作为边界值) {lean="none: Mathlib has no Hilbert transform and no conjugate Poisson kernel"}
设$f \in L^2(\mathbb{R})$为实值，$u(\cdot, y) = P_y * f$，且$v(\cdot, y) = \tilde P_y * f$。则$u + iv$在$U$上全纯，满足$v(\cdot, y) = P_y * (Hf)$，并且当$y \to 0$时，在$L^2$中有$v(\cdot, y) \to Hf$。
:::

::: proof
我们有$(u + iv)(z) = \frac i\pi \int \frac{f(s)}{z - s} \, ds$。它在$U$上全纯，因为可以在积分号下求导。函数$\tilde P_y$属于$L^2(\mathbb{R})$。它的变换是$-i \operatorname{sgn}(\xi) \, e^{-2\pi y|\xi|}$，因为该函数的逆变换是
$$ 2 \operatorname{Re} \Big( -i \int_0^\infty e^{-2\pi(y - ix)\xi} \, d\xi \Big) = \operatorname{Re} \frac{-i}{\pi (y - ix)} = \frac1\pi \, \frac{x}{x^2 + y^2} . $$
由@prop:plch-product可知，$\tilde P_y * f$是$-i \operatorname{sgn}(\xi) e^{-2\pi y|\xi|} \mathcal{F} f = e^{-2\pi y|\xi|} \mathcal{F}(Hf)$的反变换。由@thm:fpde-half-plane知，这等于$P_y * (Hf)$，且在$L^2$中趋于$Hf$。
:::

::: example ex:fpde-conjugate (一对共轭函数)
设 $f(x) = \frac{1}{1 + x^2} = \pi P_1(x)$。则 $P_y * f = \pi P_{1 + y}$，所以
$$ u(x, y) = \frac{1 + y}{x^2 + (1 + y)^2} , \qquad v(x, y) = \frac{x}{x^2 + (1 + y)^2} , \qquad u + iv = \frac{i}{z + i} . $$
在$y = 0$处，可直接读出$Hf(x) = \frac{x}{1 + x^2}$，无需取主值。
:::

::: check chk:fpde-half-plane
1. 求在$U$上的有界调和函数，其边界值为$\cos x$。
2. 在$U$中哪些调和函数具有边界值$0$且满足$0 \le u \le y$？
3. 设$f \in L^2(\mathbb{R})$为实数。比较$\lVert u(\cdot, y) \rVert_2$和$\lVert v(\cdot, y) \rVert_2$。
:::
