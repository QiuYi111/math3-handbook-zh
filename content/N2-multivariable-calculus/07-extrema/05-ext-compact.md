---
title: 在紧集上的全局极值
---

局部测试无法找到全局极值，且全局极值未必存在：@ex:ext-four-critical的$x^3 - 3x + y^3 - 3y$就没有。在紧集上，极值定理（@thm:extreme-value-rn）保证每个连续函数都有最大值和最小值。费马法则则说明应在何处寻找这些极值。

## 内部与边界

::: proposition prop:ext-candidates (函数在紧集上的极值点可能在哪里)
设$K \subseteq \mathbb{R}^n$非空且紧致，函数$f \colon K \to \mathbb{R}$连续，且在$K$的每个内点处可导。则$f$在$K$上取得最大值和最小值。取得极值的每个点，要么是$f$在$K$内部的临界点，要么是边界$\partial K$上的点。
:::

::: proof
这些值由@thm:extreme-value-rn存在。设$f(\mathbf{q})$为最大值。若$\mathbf{q}$是$K$（@def:interior）的内点，则存在一个球$B(\mathbf{q}, r) \subseteq K$。在此开球上，$f$在$\mathbf{q}$处取得局部最大值，因此由@thm:fermat-rn得$\nabla f(\mathbf{q}) = \mathbf{0}$。若$\mathbf{q}$不是内点，则每个以$\mathbf{q}$为中心的球都与$K$的补集相交，且其中存在一点$\mathbf{q}$，它是$K$的点。所以$\mathbf{q} \in \partial K$（@def:boundary）。对最小值同样适用此论证。
:::

::: lean prop:ext-candidates
:::

这提供了一种三步法。

1. 在$K$的内部求$f$的临界点，并求出这些点处的$f$的值。
2. 在边界$\partial K$上求$f$的最大值和最小值。通常可以用参数表示边界，再用一元微积分的方法。
3. 比较所有这些值。最大的是$f$在$K$上的最大值，最小的是最小值。

你不必在第1步中对临界点进行分类：第3步的比较已完成了这项工作。

::: example ex:ext-disc (闭圆盘上的函数)
设$f(x, y) = x^2 + 2y^2 - x$在闭单位圆盘$K = \{x^2 + y^2 \le 1\}$上。

*内部*。梯度 $(2x - 1, \ 4y)$ 仅在 $(\tfrac12, 0)$ 处为零，该点位于开圆盘内。那里 $f = \tfrac14 - \tfrac12 = -\tfrac14$。

*边界*。在圆上，$x = \cos\theta$ 和 $y = \sin\theta$，所以
$$ f = \cos^2\theta + 2\sin^2\theta - \cos\theta = 2 - \cos^2\theta - \cos\theta . $$
记$c = \cos\theta \in [-1, 1]$，则这是$p(c) = 2 - c^2 - c$。其导数$-2c - 1$在$c = -\tfrac12$处为零，此时$p = \tfrac94$。在端点处，$p(1) = 0$和$p(-1) = 2$。因此，在圆上最大值为$\tfrac94$，出现在两个点$(-\tfrac12, \pm\tfrac{\sqrt3}{2})$，最小值为0，出现在$(1, 0)$。

*比较*。这些值分别为 $-\tfrac14$、$\tfrac94$ 和 $0$。因此，函数 $f$ 在紧集 $K$ 上的最小值为 $-\tfrac14$，出现在内部点 $(\tfrac12, 0)$；最大值为 $\tfrac94$，出现在边界上的两个点。@fig:ext-compact-extrema 展示了图形和等值线。在最大值的两个点处，等值线 $f = \tfrac94$ 从外侧与圆相切。
:::

::: figure fig:ext-compact-extrema {fig=n2-compact-extrema width=0.95}
闭单位圆盘上的函数 $x^2 + 2y^2 - x$。(a) 高度按 $1/2$ 缩放的图形，以及边界曲线。最小值 $-\tfrac14$ 出现在内部一点，最大值 $\tfrac94$ 出现在边界上的两个点。(b) 等值线是以 $(\tfrac12, 0)$ 为中心的椭圆。虚线椭圆 $f = \tfrac94$ 在取得最大值的两个点处与圆相切。
:::

在最大值点处梯度不为零：在$(-\tfrac12, \tfrac{\sqrt3}{2})$处，梯度为$(-2, 2\sqrt3)$，方向指向圆盘外，沿半径方向。第九章将这一观察转化为拉格朗日乘数法。

## 强制函数

在有界性不保证集合上，可能不存在最小值：$e^x$在$\mathbb{R}$上没有最小值。在无穷远处的增长条件可以弥补这一点。

::: definition def:coercive (强制函数)
函数$f \colon \mathbb{R}^n \to \mathbb{R}$是**强制的**，当$f(\mathbf{x}) \to \infty$随着$\lVert \mathbf{x} \rVert \to \infty$增大时。也就是说，对每个$M$，存在一个$R$，使得对所有满足$\lVert \mathbf{x} \rVert > R$的$\mathbf{x}$都有$f(\mathbf{x}) > M$。
:::

::: lean def:coercive
:::

::: proposition prop:ext-coercive-min (强制函数有最小值)
设$f \colon \mathbb{R}^n \to \mathbb{R}$连续且是强制函数。则$f$存在全局最小值。若$f$可微，则每个最小值点都是临界点。
:::

::: proof
取任意一点 $\mathbf{p}$，并置 $M = f(\mathbf{p})$。选择 $R$ 使得 $f(\mathbf{x}) > M$ 对于 $\lVert \mathbf{x} \rVert > R$ 成立。然后 $\lVert \mathbf{p} \rVert \le R$。闭球 $\overline{B}(\mathbf{0}, R)$ 是紧集，因此 $f$ 在其上取得最小值于某点 $\mathbf{q}$（@thm:extreme-value-rn）。则 $f(\mathbf{q}) \le f(\mathbf{p}) = M$，且在球外有 $f > M \ge f(\mathbf{q})$。所以 $f(\mathbf{q})$ 是 $f$ 在 $\mathbb{R}^n$ 上的最小值。全局最小值是开集 $\mathbb{R}^n$ 上的局部最小值，因此它是临界点（由 @thm:fermat-rn）。
:::

::: lean prop:ext-coercive-min
:::

因此，对于强制的可微函数，全局最小值就是函数值最小的临界点，且无需检查边界。

::: example ex:ext-coercive (有两个最小值的强制函数)
设 $f(x, y) = x^4 + y^4 - 4xy$。令 $r = \lVert (x, y) \rVert$。由于 $(a + b)^2 \le 2(a^2 + b^2)$，得 $r^4 = (x^2 + y^2)^2 \le 2(x^4 + y^4)$。另外 $|4xy| \le 2(x^2 + y^2) = 2r^2$。因此 $f \ge \tfrac12 r^4 - 2r^2$，它趋近于 $\infty$，所以 $f$是强制的。

临界点满足 $4x^3 - 4y = 0$ 和 $4y^3 - 4x = 0$。因此得到 $y = x^3$ 和 $x = y^3 = x^9$，得出 $x = 0$ 或 $x^8 = 1$，即 $x \in \{0, 1, -1\}$。临界点为 $(0, 0)$、$(1, 1)$ 和 $(-1, -1)$，对应的函数值分别为 $0$、$-2$ 和 $-2$。由 @prop:ext-coercive-min 可知全局最小值为 $-2$，出现在 $(1, 1)$ 和 $(-1, -1)$。在原点处，海森矩阵为 $\begin{bmatrix} 0 & -4 \\ -4 & 0 \end{bmatrix}$，且 $D = -16 < 0$，因此原点是两个最小值之间的鞍点。
:::

同样的想法也适用于开集，只要$f$在边界附近增长。

::: example ex:ext-box-global (再谈盒子)
@ex:ext-box的曲面 $S(x, y) = xy + 64/x + 64/y$ 存在于开象限 $x, y > 0$ 上。令 $K = [1, 48]^2$。在 $K$ 之外，有 $S > 48$。事实上，若 $x < 1$，则 $64/x > 64$，对 $y$ 也有同样的结论。若 $x, y \ge 1$ 且 $x > 48$，则 $xy > 48$，对 $y$ 也有同样的结论。在 $K$ 的边界上，即 $x$ 或 $y$ 为 1 或 48 处，同样的估计也给出 $S > 48$。正方形 $K$ 是紧集，所以 $S$ 在 $K$ 上取得最小值，且该值至多为 $S(4, 4) = 48$。所以最小值不在 $\partial K$ 上，由 @prop:ext-candidates 可知它在某个临界点处。唯一的临界点是 $(4, 4)$。所以 $S(4, 4) = 48$ 是$K$上的最小值，又因为 $S > 48$ 在 $K$ 之外，它是全局最小值。
:::

::: check chk:ext-compact
1. 在闭单位圆盘上求$f(x, y) = x + y$的最大值和最小值。
2. $f(x, y) = x^2 - y^2$是否是强制函数？$x^2 + y^2 - 10x$是否是强制函数？
:::
