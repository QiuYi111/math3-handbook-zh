---
title: 极值点
---

设$U \subseteq \mathbb{R}^n$为开集，且$f \colon U \to \mathbb{R}$。N1中的说法仍然成立，只需用范数代替绝对值（@def:local-maximum，@def:local-minimum）。如果存在一个$\delta > 0$，使得对所有满足$\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$的$\mathbf{x} \in U$都有$f(\mathbf{x}) \le f(\mathbf{a})$，那么函数$f$在$\mathbf{a} \in U$处有局部最大值。如果对这些$\mathbf{x} \ne \mathbf{a}$有$f(\mathbf{x}) < f(\mathbf{a})$，则它有严格局部最大值。局部最小值的定义与此相同，只是不等式方向相反。局部极值就是局部最大值或局部最小值。全局最大值是满足以下条件的点$\mathbf{a}$：对定义域内的所有$\mathbf{x}$都有$f(\mathbf{x}) \le f(\mathbf{a})$。

## 多变量的费马法则

如果$f$在$\mathbf{a}$处有局部最大值，那么一元函数$t \mapsto f(\mathbf{a} + t\mathbf{e}_i)$在$t = 0$处有局部最大值。费马法则N1表明其导数为零，而该导数是$f$的偏导数。

::: theorem thm:fermat-rn ($\mathbb{R}^n$中的费马法则)
设$U \subseteq \mathbb{R}^n$为开集，设$f \colon U \to \mathbb{R}$，且设$f$在$\mathbf{a} \in U$处有局部极值。

1. 如果偏导数$\partial_i f(\mathbf{a})$存在，则$\partial_i f(\mathbf{a}) = 0$。
2. 如果$f$在$\mathbf{a}$处可微，则$\nabla f(\mathbf{a}) = \mathbf{0}$，且对每个单位向量$\mathbf{u}$，方向导数$D_{\mathbf{u}} f(\mathbf{a})$为零。
:::

::: proof
设$f$在$\mathbf{a}$处有局部最大值，该值为$\delta$。由于$U$是开集，存在一个$r > 0$，使$B(\mathbf{a}, r) \subseteq U$成立，并且我们可以取$r \le \delta$。对$|t| < r$令$g(t) = f(\mathbf{a} + t\mathbf{e}_i)$。点$\mathbf{a} + t\mathbf{e}_i$到$\mathbf{a}$的距离是$|t|$，所以对$|t| < r$有$g(t) \le g(0)$。因此，$g$在其区间的内点0处有局部最大值。导数$g'(0)$是$\big(f(\mathbf{a} + t\mathbf{e}_i) - f(\mathbf{a})\big)/t$的极限，而这个极限是$\partial_i f(\mathbf{a})$（@def:partial-derivative）。由费马法则（@thm:fermat-extremum），$g'(0) = 0$这就完成了第一部分。

若$f$在$\mathbf{a}$处可微，则所有偏导数均存在，且它们是$\nabla f(\mathbf{a})$（@def:gradient）的分量。由第1部分可知，这些分量均为零。因此$D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = 0$。在局部极小值点处，对$-f$应用相同的论证。
:::

::: lean thm:fermat-rn
:::

该定理给出了局部极值的若干候选点。我们给这些点起一个名字，如N1中那样。

::: definition def:critical-point (临界点)
设$U \subseteq \mathbb{R}^n$为开集，且$f \colon U \to \mathbb{R}$在$\mathbf{a} \in U$处可导。当$\nabla f(\mathbf{a}) = \mathbf{0}$成立时，点$\mathbf{a}$是$f$的一个**临界点**。则值$f(\mathbf{a})$是$f$的一个临界值。
:::

::: lean def:critical-point
:::

求临界点时，要解由$\partial_1 f = 0, \dots, \partial_n f = 0$组成的方程组，共$n$个方程，$n$个未知数。这个方程组往往不是线性的，没有通用的解法。能因式分解就因式分解，并用其中一个方程从其他方程中消去一个未知数。

::: example ex:ext-four-critical (四个临界点)
设$f(x, y) = x^3 - 3x + y^3 - 3y$在$\mathbb{R}^2$上。则
$$ \nabla f(x, y) = (3x^2 - 3, \ 3y^2 - 3) , $$
恰好当$x = \pm 1$和$y = \pm 1$时为零。因此$f$有四个临界点，其值为
$$ f(1, 1) = -4, \qquad f(-1, -1) = 4, \qquad f(1, -1) = f(-1, 1) = 0 . $$
这里 $f(x, y) = g(x) + g(y)$与 $g(t) = t^3 - 3t$相加，且 $g$在 $t = 1$处有局部极小值 $-2$，在 $t = -1$处有局部极大值 $2$。在 $(1, 1)$附近，两项均至少为 $-2$，因此 $f$在 $-4$处有局部极小值。同样地，$f$在 $(-1, -1)$处有局部极大值 $4$。在 $(1, -1)$处，函数 $f(x, -1) = g(x) + 2$在 $x = 1$处有局部极小值，但 $f(1, y) = -2 + g(y)$在 $y = -1$处有局部极大值。因此在 $(1, -1)$附近存在比 $f(1, -1)$更大的和更小的值，故 $f$在该点没有局部极值。在 $(-1, 1)$处同样成立。@fig:ext-critical-points展示了函数图像和等高线。

四个点都不是全局极值：$f(x, 0) = x^3 - 3x$当$x \to \infty$时趋于$\infty$，当$x \to -\infty$时趋于$-\infty$。
:::

::: example ex:ext-box (一个表面积最小的盒子)
一个无盖的盒子体积为32。它的底面是$x$乘以$y$，高为$z = 32/(xy)$。其底面和四个侧面的面积是
$$ S(x, y) = xy + 2xz + 2yz = xy + \frac{64}{x} + \frac{64}{y} , \qquad x, y > 0 . $$
临界点满足
$$ \frac{\partial S}{\partial x} = y - \frac{64}{x^2} = 0, \qquad \frac{\partial S}{\partial y} = x - \frac{64}{y^2} = 0 . $$
第一个方程得到 $y = 64/x^2$。将此式代入第二个方程：$x = 64 x^4 / 4096 = x^4/64$，因此得到 $x^3 = 64$ 和 $x = 4$。然后得到 $y = 4$ 和 $z = 2$，以及 $S(4, 4) = 16 + 16 + 16 = 48$。所以 $(4, 4)$ 是唯一的临界点。@sec:ext-second-test 表明它是局部最小值，@sec:ext-compact 表明它是全局最小值。
:::

::: pitfall pit:ext-critical-not-extremum
费马法则只成立一个方向。临界点未必是极值点：@ex:ext-four-critical的$(1, -1)$和$(-1, 1)$是临界点，但$f$在该点没有局部极值。此外，极值点也不一定对应临界点，有两种情况。第一，$f$在该点可能不可导：$\lVert \mathbf{x} \rVert$在$\mathbf{0}$处取得最小值，但该点没有偏导数。第二，该点可能位于定义域的边界上：在闭单位圆盘上，$f(x, y) = x$在$(1, 0)$处取得最大值，但$\nabla f = (1, 0)$在该点不存在。该定理需要一个开集$U$，以便能沿每个轴在$\mathbf{a}$两侧对$f$进行检验。
:::

::: check chk:ext-critical
1. 求$f(x, y) = x^2 + xy + y^2 - 3y$的临界点，并求出该点处$f$的值。
2. 为什么$f(x, y) = 2x - y + 5$在$\mathbb{R}^2$上没有局部极值？
:::
