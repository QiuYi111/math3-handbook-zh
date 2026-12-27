---
title: 练习
---

::: exercise exr:harm-conjugates {level=1}
对每个函数，求一个调和共轭函数，以及满足$\operatorname{Re} f = u$的全纯函数$f$。

1. $u = x^2 - y^2 + 3xy$在$\mathbb{C}$上。
2. $u = e^{-y} \sin x$在$\mathbb{C}$上。
3. $u = \frac{y}{x^2 + y^2}$在$\mathbb{C} \setminus \{0\}$上。
:::

::: exercise exr:harm-poisson-trig {level=1}
把$g(t) = \cos^3 t$和$g(t) = \sin t \cos t$的泊松积分表示为$x$和$y$的多项式。验证每个结果都是调和的。
:::

::: exercise exr:harm-mean-x2y2 {level=1}
设$u = x^2 - y^2$，$a = \alpha + i\beta$。直接积分计算$u$在圆$|z - a| = r$上的平均值，并验证对每个$r > 0$它都等于$u(a)$。
:::

::: exercise exr:harm-abs-cos {level=2}
在圆盘内求解狄利克雷问题，边界值为$g(\theta) = |\cos \theta|$，以级数形式表示。使用$|\cos t| = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k \ge 1} \frac{(-1)^{k + 1}}{4k^2 - 1} \cos 2kt$。计算$u(0)$和$u(1/2)$，保留三位数字。
:::

::: exercise exr:harm-unbounded {level=2}
1. 证明$u = \operatorname{Im} z$和$u = \operatorname{Im}(-1/z)$在$\mathbb{H}$上调和，连续到实轴（第二个不用要求$0$），并且在实轴上取$0$。所以无界区域上的狄利克雷问题可以有许多解。
2. 设$u$在$\mathbb{H}$上有界且调和，在闭包上连续，并且在$\mathbb{R}$上取$0$。利用@thm:harm-schwarz-reflection和@cor:harm-liouville证明$u = 0$。
:::

::: exercise exr:harm-half-plane {level=2}
使用@prop:harm-half-plane求解在$\mathbb{H}$上的有界调和函数，其边界值为$g(t) = \frac{1}{1 + t^2}$。提示：$g = \operatorname{Re} \frac{i}{t + i}$，且$\frac{i}{z + i}$在$\mathbb{H}$上是全纯且有界的。
:::

::: exercise exr:harm-source-vortex {level=2}
1. 设$\Phi = \operatorname{Log} z$在狭缝平面内。证明速度@eq:harm-velocity为$z/|z|^2$，且可延拓至$\mathbb{C} \setminus \{0\}$。求流线，并证明速度从每个圆$|z| = r$流出的通量为$2\pi$。此流动为源流。
2. 对$\Phi = -i \operatorname{Log} z$进行同样的处理。证明速度为$iz/|z|^2$，流线是圆，且在$|z| = r$周围绕行的环量$\oint v \cdot T \, ds$为$2\pi$。这种流动是一种涡流。
:::

::: exercise exr:harm-step {level=2}
证明@eq:harm-step。将傅里叶级数$g(t) = \frac{1}{2} + \frac{2}{\pi} \sum_{k \text{ odd}} \frac{\sin kt}{k}$代入@eq:harm-poisson-series，并使用$|z| < 1$的级数$\operatorname{Log} \frac{1 + z}{1 - z} = 2 \sum_{k \text{ odd}} \frac{z^k}{k}$。然后证明$\operatorname{Arg} \frac{1 + z}{1 - z} = \arctan \frac{2r \sin\theta}{1 - r^2}$。
:::

::: exercise exr:harm-schwarz-example {level=2}
设 $g(t) = \frac{1}{5 - 4\cos t}$。证明 $g = \frac{1}{3} P_{1/2}$。在 $\bar{\mathbb{D}}$ 的邻域内求一个全纯函数 $f$，使其在圆周上满足 $\operatorname{Re} f = g$，且 $f(0)$ 为实数，首先从 @prop:harm-schwarz-formula 入手，然后从 @eq:harm-kernel-complex 入手。
:::

::: exercise exr:harm-poisson-proof {level=3}
本题用柯西积分公式证明@thm:harm-poisson-formula。设$f$在$D(0, R)$上全纯，满足$R > 1$，并设$0 < |z| < 1$。

1. 令$z^* = 1/\bar z$。证明$\oint_{|\zeta| = 1} \frac{f(\zeta)}{\zeta - z^*} \, d\zeta = 0$。
2. 证明对于$|\zeta| = 1$，
$$ \frac{1}{\zeta - z} - \frac{1}{\zeta - z^*} = \frac{1}{\zeta} \cdot \frac{1 - |z|^2}{|\zeta - z|^2} . $$
3. 推出$f(z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{1 - |z|^2}{|e^{it} - z|^2} f(e^{it}) \, dt$，并推导出@eq:harm-poisson适用于$u = \operatorname{Re} f$。
:::

::: exercise exr:harm-dirichlet-proof {level=3}
设$g$具有周期$2\pi$，有界，并在$[0, 2\pi)$内除有限个跳跃外连续。

1. 证明$P[g]$在$\mathbb{D}$上是调和的。
2. 将@thm:harm-dirichlet-disc的证明加以修改，以证明当$g$在$\theta_0$处连续时，$P[g](z) \to g(\theta_0)$等于$z \to e^{i\theta_0}$。
3. 在跳跃点$\theta_0$处，若单侧极限为$g(\theta_0^-)$和$g(\theta_0^+)$，证明$P[g](re^{i\theta_0}) \to \frac{1}{2} \big( g(\theta_0^-) + g(\theta_0^+) \big)$当$r \to 1$。提示：减去函数@eq:harm-step绕$\theta_0$旋转后所得函数的若干倍。
:::

::: exercise exr:harm-harnack-proof {level=3}
设$u \ge 0$在$D(a, R)$上是调和的。

1. 使用@thm:harm-harnack证明$|\nabla u(a)| \le \frac{2}{R} u(a)$。提示：比较$u(a + he)$与$u(a)$，当单位向量为$e$且$h > 0$很小时的情形。
2. 证明常数$2$是最优的，函数$\operatorname{Re} \frac{1 + z}{1 - z}$在$\mathbb{D}$上成立。
3. 推导@cor:harm-liouville：在$\mathbb{C}$上的正调和函数其梯度为$0$。
:::

::: exercise exr:harm-reflection-proof {level=3}
1. 设$f$在开集$W$上全纯，且$W^* = \{ \bar z : z \in W \}$。用差商证明$z \mapsto \overline{f(\bar z)}$在$W^*$上全纯。
2. 证明@thm:harm-schwarz-reflection的第2部分的另一种方法，使用莫雷拉定理。首先证明$\oint_{\partial T} F(z) \, dz = 0$对三角形$T \subseteq U$成立，其一边位于$I$上。将这条边向上平移$\varepsilon$，并利用$F$在紧集上的均匀连续性。
:::

::: exercise exr:harm-perron {level=4 source=perron1923}
开集$U$上的连续函数$v$称为亚调和函数，如果对每个$a \in U$，存在半径$\rho_a$，使得对一切$0 < r < \rho_a$都有$v(a) \le \frac{1}{2\pi} \int_0^{2\pi} v(a + re^{it}) \, dt$。设$U$是有界区域，$g$在$\partial U$上连续。

1. 证明亚调和函数满足最大值原理，并证明两个亚调和函数的最大值仍是亚调和函数。
2. 设$v$为亚调和函数且$\bar D(a, r) \subseteq U$。将$v$在$D(a, r)$上替换为其在圆周上的取值所作的泊松积分。证明新函数是亚调和函数，且不小于$v$。
3. 设$\mathcal{P}$是$U$上满足$\limsup_{z \to \zeta} v(z) \le g(\zeta)$（对一切$\zeta \in \partial U$）的子调和函数$v$的集合，并令$u = \sup_{v \in \mathcal{P}} v$。利用第1和第2部分以及@thm:harm-harnack-principle，证明$u$是调和的。这就是佩龙方法。
4. 设$U = D'(0, 1)$，在单位圆上$g = 0$，且$g(0) = 1$。证明$u = 0$，因此狄利克雷问题无解。提示：对$v \in \mathcal{P}$和$\varepsilon > 0$，将最大值原理应用于$v + \varepsilon \log |z|$。
:::

::: exercise exr:harm-harnack-removable {level=4 source=harnack1887}
设$u$在去心圆盘$D'(0, 1)$上调和且有界。

1. 设$w$在$D(0, 1/2)$上解狄利克雷问题，边界值为$u$，并在$0 < |z| \le 1/2$上令$h = u - w$。对$\varepsilon > 0$，利用在环域$\delta < |z| < 1/2$上的最大值原理，证明$h + \varepsilon \log(2|z|) \le 0$。
2. 设$\varepsilon \to 0$，并对$-h$做同样的处理。得出$u = w$，因此$u$可延拓为在$D(0, 1)$上的调和函数。
3. 证明$\log |z|$不能延拓。哪个假设不成立？
:::

::: exercise exr:harm-compute {level=2 compute=true}
1. 用`examples/N5/poisson`或你的程序，计算$|\cos t|$在$z = 0.5$处关于$N = 16$、$64$和$256$的泊松积分。与@exr:harm-abs-cos比较。误差如何衰减？为何其衰减速度比三角多项式慢？
2. 用$m = 20$、$40$和$80$通过松弛法求解同一问题，并将节点$z = 0.5$处的值与泊松积分比较。
:::

::: exercise exr:harm-lean {level=2 lean=true}
Mathlib 将平均值性质表述为`InnerProductSpace.HarmonicOnNhd.circleAverage_eq`。如果$f$在`closedBall c |R|`的某个邻域内调和，那么`circleAverage f c R = f c`。利用这一结论，证明若$u$和$w$在该邻域内调和，则$u - w$的圆周平均值为$u(c) - w(c)$。
:::

::: lean exr:harm-lean
:::
