---
title: 连续还不够
---

## 路上的对数

在一维中，$-u'' = f$且 $f$ 连续，可得 $u \in C^2$。在平面中，该方程给出两个二阶导数之和，而差值可能表现异常。我们要找一个 $\Delta u$ 连续、但 $\partial_{12} u$ 无界的函数。

从 $xy$ 开始。它是调和的，混合导数为 $1$。乘以函数 $g(r)$，它在 $0$ 处趋于无穷，但很慢，$\Delta(xy \, g)$ 察觉不到。计算（@exr:esc-product-laplacian）给出
$$ \Delta \big( xy \, g(r) \big) = xy \Big( g''(r) + \frac{5 g'(r)}{r} \Big) . $$ {#eq:esc-product-laplacian}
对于 $g(r) = r^{-\beta}$，括号中的量大小为 $r^{-\beta-2}$，太大了。我们需要函数满足 $r g'(r) \to 0$ 和 $g(r) \to \infty$。对数的 $r g' = \pm 1$，它的根更慢。

::: proposition prop:esc-counterexample (拉普拉斯算子连续，但海森矩阵无界)
在圆盘 $B_{1/4} \subset \mathbb{R}^2$ 中，设 $u(0) = 0$ 且 $u = xy \, \sqrt{s}$，其中 $s = -\log r$ 对 $r > 0$ 成立。则 $u$ 在 $B_{1/4}$ 上属于类 $C^1$，且在 $0$ 之外光滑。其拉普拉斯算子可延拓为 $B_{1/4}$ 上的连续函数，在 $0$ 处取值为 $0$；并且 $u$ 是方程 $-\Delta u = f$ 的弱解，右端函数取 $f = -\Delta u$。但 $\partial_{12} u \to +\infty$ 在 $0$ 处成立。
:::

::: proof
设 $g(r) = s^{1/2}$。由于 $s'(r) = -\frac1r$，
$$ g' = -\frac{1}{2r} \, s^{-1/2} , \qquad g'' = \frac{1}{2r^2} \, s^{-1/2} - \frac{1}{4r^2} \, s^{-3/2} . $$
由 @eq:esc-product-laplacian，
$$ f = -\Delta u = \frac{xy}{r^2} \Big( 2 s^{-1/2} + \frac14 \, s^{-3/2} \Big) . $$ {#eq:esc-counter-f}
这里 $\big| \frac{xy}{r^2} \big| \le \frac12$，且当 $r \to 0$ 时 $s \to \infty$。所以 $f \to 0$。对于混合导数，$\partial_1 u = y g + x^2 y \, \frac{g'}{r}$，且
$$ \partial_{12} u = g + r g' + x^2 y^2 \, \frac1r \Big( \frac{g'}{r} \Big)' = s^{1/2} - \frac12 \, s^{-1/2} + \frac{x^2 y^2}{r^4} \Big( s^{-1/2} - \frac14 \, s^{-3/2} \Big) . $$ {#eq:esc-counter-mixed}
除$s^{1/2}$外所有项有界，所以$\partial_{12} u \to \infty$。

一阶导数至多为 $C r \, s^{1/2}$，并趋于 $0$。因此 $u \in C^1(B_{1/4})$，满足 $\nabla u(0) = 0$。对测试函数 $\varphi$，在 $B_\varepsilon$ 之外分部积分。圆周上的积分至多为 $C \varepsilon \cdot \varepsilon (-\log \varepsilon)^{1/2} \to 0$。因此 $\int \nabla u \cdot \nabla \varphi \, dx = \int f \varphi \, dx$。
:::

::: example ex:esc-counter-numbers (慢到什么程度才算慢？)
在对角线$x = y$上，我们有$\frac{xy}{r^2} = \frac12$，两个公式给出以下数值。

| $r$ | $s = -\log r$ | $-\Delta u$ | $\partial_{12} u$ |
| --- | --- | --- | --- |
| $10^{-2}$ | $4.605$ | $0.479$ | $2.02$ |
| $10^{-6}$ | $13.82$ | $0.271$ | $3.65$ |
| $10^{-12}$ | $27.63$ | $0.191$ | $5.21$ |

从一厘米到原子宽度的百分之一，二阶导数增大到原来的 $2.6$ 倍。任何数值实验都不会说这个函数奇异。但一个定理若说“$D^2 u$ 被 $\sup |f| + \sup |u|$ 的常数倍所控制”，那就是错的。
:::

也许是 $u$ 选错了，同一方程的另一个解会更好吗？不会。两个弱解之差是调和函数，因而是光滑的。所以，没有 $C^2$ 类函数在 $0$（@exr:esc-no-solution）附近满足 $-\Delta v = f$。

## 一个仅连续的系数

同一个函数还说明，即使 $f = 0$，连续系数也不够。

::: example ex:esc-continuous-coefficient (右端为 0 的方程)
设 $u$ 为 @prop:esc-counterexample 中的函数。由 @eq:esc-counter-mixed，在 $B_{1/4}$ 中 $\partial_{12} u > 0$。事实上，那里 $s \ge \log 4 > 1.38$，所以 $s^{1/2} - \frac12 s^{-1/2} \ge 0.75$，并且最后一个括号为正。令
$$ \eta = \frac{f}{2 \, \partial_{12} u} , \qquad A = \begin{pmatrix} 1 & \eta \\ \eta & 1 \end{pmatrix} . $$
于是 $\sum_{i,j} a_{ij} \, \partial_{ij} u = \Delta u + 2\eta \, \partial_{12} u = 0$。由 @eq:esc-counter-f，$|f| \le s^{-1/2} + \frac18 s^{-3/2} \le 0.93$，所以 $|\eta| \le 0.93 / 1.5 < 0.63$。$A$ 的特征值为 $1 \pm \eta$，因此 $A$ 是一致椭圆的。在 $0$ 附近，$|\eta| \le \frac{C}{s} = \frac{C}{|\log r|}$，所以 $A$ 连续，且 $A(0) = I$。因此 $u$ 在除 $0$ 外的每一点都满足齐次椭圆方程，且 $D^2 u$ 无界。
:::

系数 $\eta$ 在 $0$ 附近的变化约为 $\frac{1}{|\log r|}$，这比任何幂 $r^\gamma$ 都慢。连续性模 $\omega$ 的正确条件是 $\int_0^1 \frac{\omega(r)}{r} \, dr$ 有限。它对 $\frac{1}{|\log r|}$ 不成立，对每个幂都成立。@exr:esc-dini 讨论了这个条件。幂函数满足几乎所有应用，而且还有更多好处：$D^2 u$ 与 $f$ 有相同的幂。

## 能期望什么

::: example ex:esc-gamma-zero (小指数要付出的代价)
在平面的极坐标中，$\Delta (r^m \sin 2\theta) = (m^2 - 4) \, r^{m-2} \sin 2\theta$。所以对 $\gamma > 0$，
$$ u = \frac{r^{2+\gamma} \sin 2\theta}{\gamma (4 + \gamma)} \qquad \text{satisfies} \qquad \Delta u = r^\gamma \sin 2\theta . $$ {#eq:esc-gamma-family}
右端在单位圆盘中的大小为 $1$，且以指数 $\gamma$ 霍尔德连续。二阶导数也具有 $r^\gamma$ 乘以 $\theta$ 的光滑函数的形式，所以指数相同。但当 $\gamma$ 很小时，其大小约为 $\frac{1}{2\gamma}$。因此，我们想要的估计中的常数会随 $\gamma \to 0$ 趋于无穷。

当 $\gamma \to 1$ 时还有第二个极限。含 $m = 3$ 的方程没有问题，但 $r^3 \log r \, \sin 3\theta$ 的拉普拉斯算子为 $6 r \sin 3\theta$。这是利普希茨函数，而 $u$ 的二阶导数大小为 $r |\log r|$，所以不是利普希茨的。指数 $1$ 被排除。
:::

所以定理对 $0 < \gamma < 1$ 成立，并在两端失效。常数计的是尺度：一个点附近有无穷多个球 $B_{2^{-k}}$，每个尺度增加大小为 $2^{-k\gamma}$ 的误差，这些误差之和约为 $\frac1\gamma$。

::: check chk:esc-opening
1. 在 @prop:esc-counterexample 的证明中，$g(r) = -\log r$ 会在哪里失效？
2. 给出 $\mathbb{R}^3$ 上的一个函数，使其拉普拉斯算子连续，但二阶导数无界。
3. 在 @ex:esc-continuous-coefficient 中，$\eta$ 在 $0$ 处是否霍尔德连续？
4. 计算 $\partial_{11} (xy \, g)$ 在 $y = 0$ 轴上和对角线处、$g = \sqrt{-\log r}$ 的值。它有界吗？
:::
