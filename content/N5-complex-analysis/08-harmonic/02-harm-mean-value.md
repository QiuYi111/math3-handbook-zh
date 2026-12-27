---
title: 平均值性质
---

一个全纯函数在圆心处的值等于其在圆周上的值的平均值（@prop:cif-mean-value）。全纯函数实部继承这一性质，调和函数也继承这一性质。

## 圆上的平均值

::: definition def:harm-mean-value-property (平均值性质)
开集$U$上的连续函数$u \colon U \to \mathbb{R}$具有**平均值性质**，是指对每个$a \in U$，都存在半径$\rho_a > 0$，使得
$$ u(a) = \frac{1}{2\pi} \int_0^{2\pi} u(a + re^{it}) \, dt \qquad \text{for } 0 < r < \rho_a . $$ {#eq:harm-mean}
:::

::: lean def:harm-mean-value-property
:::

定义只要求在小圆上取平均值。调和函数对每个圆都满足这一性质，只要该圆连同其内部都包含在$U$中。

::: theorem thm:harm-mean-value (调和函数的中值定理)
设$u$在开集$U$上是调和的，且设$\bar D(a, r) \subseteq U$。则@eq:harm-mean对这个$r$成立。特别地，$u$具有平均值性质。
:::

::: proof
闭圆盘是紧致的，且$U$是开集，因此对某个$R > r$，有$D(a, R) \subseteq U$。由@thm:harm-conjugate-exists可知，在$D(a, R)$上存在全纯函数$f$，满足$\operatorname{Re} f = u$。对@eq:cif-mean-value两边取实部。
:::

::: lean thm:harm-mean-value
:::

@fig:harm-mean-value展示了调和函数在圆上的取值。这些值位于中心值的上方和下方，且上下两部分的面积相等。

::: figure fig:harm-mean-value {fig=n5-harm-mean-value width=0.6}
$u(a + e^{it})$在单位圆周上关于$a = 0.5 + 0.3i$的调和函数$u = e^x \cos y$的值为$0 \le t \le 2\pi$。水平线表示中心处的值$u(a) = e^{0.5} \cos 0.3 \approx 1.575$，曲线的平均值也是这个数。
:::

## 最大原理

::: theorem thm:harm-maximum (最大原理)
设$U$为一个区域，$u$在$U$上是调和的。

1. 如果$u$在$U$的某点处有局部极大值或局部极小值，则$u$在$U$上为常数。
2. 若$U$有界，且$u$可延拓为$\bar U$上的连续函数，则$u$在$\bar U$上的最大值和最小值都在边界$\partial U$上取得。
:::

::: proof
1. 设$u$在$M = u(a)$处有局部最大值，且在$D(a, \rho)$上$u \le M$。对$0 < r < \rho$，@thm:harm-mean-value给出
$$ 0 = \frac{1}{2\pi} \int_0^{2\pi} \big( M - u(a + re^{it}) \big) \, dt . $$
被积函数连续且非负，所以它是 $0$。因此 $u = M$ 在 $D(a, \rho)$ 上成立。

设$E$为$U$中具有邻域上满足$u = M$的点的集合。它是一个开集，并且包含$a$。设$b \in U$是$E$中一点列的极限点，取一个圆盘$D(b, s) \subseteq U$。在该圆盘上，$u = \operatorname{Re} f$对一个全纯函数$f$成立。该圆盘与$E$的交集是一个非空开集，在此区域内$f' = u_x - iu_y = 0$成立。由恒等定理可知，$f' = 0$在$D(b, s)$上成立，因此$f$为常数，且$b \in E$成立。所以$E$在$U$中是闭集。区域$U$是连通的，故$E = U$成立。对于局部极小值，将上述结论应用于$-u$。

2. 集合$\bar U$是紧的，所以$u$在某个点$b$处取到最大值。若$b \in U$，则第1部分说明$u$在$U$上为常数，再由连续性可知它在$\bar U$上也为常数。于是最大值也在$\partial U$上取到，而该集合非空，因为$U$有界。最小值也有同样的结论。
:::

::: lean thm:harm-maximum
:::

第1部分的证明还表明：在一个区域上，若调和函数在某个非空开子集上为常数，则该函数在整个区域上都是常数。N2 用另一种方法证明了第2部分（@prop:hder-no-interior-max）。

## 狄利克雷问题

::: definition def:harm-dirichlet-problem (狄利克雷问题)
设$U$是有界区域，$g \colon \partial U \to \mathbb{R}$连续。对于$U$和$g$，**狄利克雷问题**是：求一个函数$u$，它在$\bar U$上连续，在$U$上调和，并且在$\partial U$上等于$g$。
:::

::: lean def:harm-dirichlet-problem
:::

在物理中，$g$是板边缘处固定的温度，$u$是板内部的稳态温度。或者，$g$是无电荷区域边界上的电势，$u$是区域内部的电势。@sec:harm-physics将回到这些模型。

::: corollary cor:harm-uniqueness (狄利克雷问题的唯一性)
对于有界区域的狄利克雷问题至多有一个解。
:::

::: proof
设$u_1$和$u_2$都是解。则$w = u_1 - u_2$在$\bar U$上连续，在$U$上调和，且在$\partial U$上$0$。由@thm:harm-maximum，它在$\bar U$上的最大值和最小值都是$0$。所以$w = 0$。
:::

::: lean cor:harm-uniqueness
:::

该推论还给出了稳定性。若$u_1$和$u_2$分别是边界值为$g_1$和$g_2$的解，则在$\bar U$上$|u_1 - u_2| \le \max_{\partial U} |g_1 - g_2|$。边界值的误差小，内部的误差也小。

存在性更难。对于圆盘，@sec:harm-dirichlet把解写成一个积分。对于一般的有界区域，该问题可能无解。去心圆盘$0 < |z| < 1$就是一个例子：@exr:harm-perron要求你证明这一点，并观察皮龙方法在什么情况下有效。

有界性是保证唯一性的必要条件。在上半平面中，$u = 0$和$u = \operatorname{Im} z$都是调和函数，并且都在实轴上为零。

::: check chk:harm-mean-value
1. 对$u = x^2 - y^2$、$a = 0$以及每个$r > 0$，通过直接积分检验@eq:harm-mean。
2. 设$u$在$D(0, 2)$上是调和的，且在圆$|z| = 1$上$u = 3$。$u(0)$是多少？$u$在$D(0, 1)$上是什么？
3. $D(0, 1)$上的非常数调和函数，能在$0$处取到它在$D(0, 1/2)$上的最大值吗？
:::
