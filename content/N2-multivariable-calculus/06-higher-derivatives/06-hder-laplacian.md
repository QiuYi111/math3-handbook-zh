---
title: 拉普拉斯算子与调和函数
---

一个常见的二阶偏导数组合出现在物理学中：坐标轴方向上的二阶偏导数之和。

::: definition def:laplacian (拉普拉斯算子)
设$U \subseteq \mathbb{R}^n$为开集，且$f \colon U \to \mathbb{R}$属于$C^2$类。函数$f$的**拉普拉斯算子**定义为函数
$$ \Delta f = \frac{\partial^2 f}{\partial x_1^2} + \dots + \frac{\partial^2 f}{\partial x_n^2} = \operatorname{tr} H_f . $$
:::

::: lean def:laplacian
:::

::: definition def:harmonic (调和函数)
一个在开集$U \subseteq \mathbb{R}^n$上属于$C^2$类的函数$u$在$U$上是**调和的**，当且仅当它在$U$上满足$\Delta u = 0$。
:::

::: lean def:harmonic
:::

方程$\Delta u = 0$是拉普拉斯方程。它描述了达到平衡状态的物体中的温度、无电荷区域内的电场势，以及产生引力的质体外部的引力势。

::: example ex:hder-harmonic-examples (调和函数)
1. 每个仿射函数$a + \mathbf{b} \cdot \mathbf{x}$都是调和函数，因为它的所有二阶导数均为0。
2. 函数$x^2 - y^2$和$xy$在$\mathbb{R}^2$上是调和的：对第一个函数，$2 + (-2) = 0$。函数$x^2 + y^2$不是调和函数，因为它的拉普拉斯算子等于4。
3. 函数$e^x \cos y$在$\mathbb{R}^2$上是调和的，因为$u_{xx} = e^x \cos y$，且$u_{yy} = -e^x \cos y$。
4. 在$\mathbb{R}^3 \setminus \{\mathbf{0}\}$中令$u = 1/r$满足$r = \lVert \mathbf{x} \rVert$。由$\partial_i r = x_i / r$得$\partial_i u = -x_i / r^3$和$\partial_i \partial_i u = -1/r^3 + 3x_i^2 / r^5$。对$i = 1, 2, 3$求和得$-3/r^3 + 3r^2/r^5 = 0$。这是点电荷或点质量的势。
:::

在平面中，拉普拉斯算子可写成极坐标形式。@exr:chain-polar-laplacian用链式法则推出它：若$v(r, \theta) = u(r\cos\theta, r\sin\theta)$，则
$$ \Delta u = v_{rr} + \frac{1}{r} v_r + \frac{1}{r^2} v_{\theta\theta} . $$ {#eq:hder-polar-laplacian}
对于$v = r^m \cos m\theta$，当整数$m \ge 1$时，右边等于$\big( m(m - 1) + m - m^2 \big) r^{m-2} \cos m\theta = 0$。所以$r^m \cos m\theta$以及同样地$r^m \sin m\theta$都是调和函数。当$m = 2$时，它们分别是$x^2 - y^2$和$2xy$。

## 邻居的平均值

$\Delta u = 0$对$u$的值说了什么？取平面上一点$\mathbf{a}$，并取一个微小步长$h > 0$，将$u(\mathbf{a})$与网格上其四个邻点$\mathbf{a} \pm h\mathbf{e}_1$和$\mathbf{a} \pm h\mathbf{e}_2$的平均值进行比较，如图@fig:hder-laplacian-stencil所示。

::: figure fig:hder-laplacian-stencil {fig=n2-laplacian-stencil width=0.5}
步长为$h$的网格上的五点差分格式。中心点的值取权重$-4$，四个邻点各取权重$1$；加权和除以$h^2$可近似中心点处的拉普拉斯算子。对调和函数，中心点的值接近四个邻点值的平均。
:::

::: proposition prop:hder-five-point (五点公式) {lean="none: the proof needs Taylor's formula of order three along each axis, and it is long"}
设$u$在开集$U \subseteq \mathbb{R}^2$上属于$C^4$类，该开集包含以$\mathbf{a}$为中心、半边长$h$的正方形。设$M$在此正方形上是$|u_{xxxx}|$和$|u_{yyyy}|$的界。则
$$ \Big| \frac{u(\mathbf{a} + h\mathbf{e}_1) + u(\mathbf{a} - h\mathbf{e}_1) + u(\mathbf{a} + h\mathbf{e}_2) + u(\mathbf{a} - h\mathbf{e}_2) - 4u(\mathbf{a})}{h^2} - \Delta u(\mathbf{a}) \Big| \le \frac{M h^2}{6} . $$
:::

::: proof
设$g(t) = u(\mathbf{a} + t\mathbf{e}_1)$。由@thm:taylor-lagrange（取$n = 3$），存在$\xi_1 \in (0, h)$和$\xi_2 \in (-h, 0)$，使得
$$ g(\pm h) = g(0) \pm g'(0) h + \tfrac12 g''(0) h^2 \pm \tfrac16 g'''(0) h^3 + \tfrac1{24} g''''(\xi_{1,2}) h^4 . $$
在和 $g(h) + g(-h)$ 中，奇数项相互抵消，所以
$$ g(h) + g(-h) - 2g(0) = h^2 g''(0) + \tfrac{1}{24} \big( g''''(\xi_1) + g''''(\xi_2) \big) h^4 . $$
这里$g''(0) = u_{xx}(\mathbf{a})$，且$|g''''| \le M$，所以除以$h^2$后，误差至多为$M h^2 / 12$。在方向$\mathbf{e}_2$上同理，取$u_{yy}$。把两个估计相加。
:::

对于调和函数，中心点的值与四个邻点的平均值之差最多为$M h^4 / 24$。调和函数是在每一个点以及每一个小尺度上，接近其邻点平均值的函数。因此它们被用作平衡状态：如果温度偏离了周围点的平均值，就会发生流动。

::: example ex:hder-stencil-numbers (数值算例)
设$u = e^x \cos y$（它是调和函数），且$\mathbf{a} = \mathbf{0}$。当$h = 0.1$时，@prop:hder-five-point的商为$0.0016667$；当$h = 0.05$时，商为$0.00041667$。将$h$减半，误差变为原来的1/4，正如界$M h^2 / 6$所预测。事实上$e^h + e^{-h} - 2 = h^2 + h^4/12 + \dots$，且$2\cos h - 2 = -h^2 + h^4/12 - \dots$。因此商等于$h^2/6$加上$h^4$阶的项。
:::

## 内部无最大值

一个函数若等于其邻近值的平均值，则它不可能大于所有邻近值。以下形式给出了严格的论证。

::: proposition prop:hder-no-interior-max (没有内部最大值)
设$U \subseteq \mathbb{R}^n$为开集，$u$在$U$上属于$C^2$类，且在$U$上满足$\Delta u > 0$。则$u$在$U$中没有局部最大值。
:::

::: proof
假设$u$在$\mathbf{a} \in U$处取局部最大值。对每个$i$，一元函数$g(t) = u(\mathbf{a} + t\mathbf{e}_i)$在$t = 0$处取局部最大值，所以$g'(0) = 0$（@thm:fermat-extremum）。若$g''(0) > 0$，则由@thm:second-derivative-test，$g$在$0$处取严格局部极小值，所以对一切足够小的$t \ne 0$有$g(t) > g(0)$，这与最大值矛盾。因此对每个$i$有$g''(0) = \partial_i \partial_i u(\mathbf{a}) \le 0$，求和得$\Delta u(\mathbf{a}) \le 0$，与假设矛盾。
:::

::: lean prop:hder-no-interior-max
:::

调和函数满足$\Delta u = 0$，而非$\Delta u > 0$，所以该命题不直接适用。但$u + \varepsilon \lVert \mathbf{x} \rVert^2$的拉普拉斯算子为$2n\varepsilon > 0$，借助这一技巧，@exr:hder-maximum-principle证明了有界开集上的调和函数在边界上取最大值。@fig:hder-harmonic是一个例子。

::: figure fig:hder-harmonic {fig=n2-harmonic width=0.6}
调和函数$u = e^x \cos y$在半径为$1.5$的圆盘上的图像。图像在边界上的曲线用颜色画出。闭圆盘上的最大值是$e^{1.5} \approx 4.48$，在边界点$(1.5, 0)$处取得；最小值也在边界上；内部没有哪一点比它的所有邻点都高或都低。
:::

::: check chk:hder-laplacian
1. $x^3 - 3xy^2$、$x^3 + y^3$和$e^y \sin x$中，哪些在$\mathbb{R}^2$上是调和函数？
2. 利用@eq:hder-polar-laplacian求$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上所有只依赖于$r$的调和函数。
:::
