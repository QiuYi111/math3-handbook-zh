---
title: 拟凸函数和对数凹函数
---

有些问题不是凸的，但保留了使凸问题易于求解的性质：它们的下水平集是凸的。本节介绍两类具有这种性质的函数。

## 拟凸函数

::: definition def:cvxf-quasiconvex (拟凸函数)
如果函数$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$的所有下水平集$\{ x : f(x) \le \alpha \}$都是凸集，就称它是**拟凸**的。
:::

::: lean def:cvxf-quasiconvex
:::

由@def:cvxf-sublevel-set后的注记可知，每个凸函数都是拟凸的。反之不成立。在$\mathbb{R}$上，连续函数是拟凸的，当且仅当它先递减到某一点后递增，或者单调（@exr:cvxf-quasiconvex-line）。所以$\sqrt{\lvert x \rvert}$、$x > 0$上的$\log x$以及阶梯函数$\lceil x \rceil$都是拟凸的，但都不是凸的。@fig:cvxf-quasiconvex展示了其中第一个函数，它的下水平集是一个区间。

::: figure fig:cvxf-quasiconvex {fig=c4-cvxf-quasiconvex width=0.95}
(a) 函数$\sqrt{\lvert x \rvert}$是拟凸的：它的$1$水平集是区间$[-1, 1]$。它不是凸的，从$(0, 0)$到$(1, 1)$的弦位于图像下方。(b) $f(x, y) = (x + 1) / (y + 1)$在区域$y > -1$上的等值线是经过点$(-1, -1)$的直线，每个下水平集都是该区域位于某条直线一侧的部分。下水平集$f \le 1$用颜色标出。
:::

::: proposition prop:cvxf-quasiconvex-max (拟凸性的判别方法)
一个函数$f$是拟凸的，当且仅当对所有$x, y$和$0 \le t \le 1$
$$ f((1 - t) x + t y) \le \max \big( f(x), f(y) \big) . $$ {#eq:cvxf-quasiconvex}
:::

::: proof
设子水平集为凸集，并令$\alpha = \max(f(x), f(y))$。$x$和$y$均位于子水平集$\alpha$中，因此点$(1 - t) x + t y$也位于其中。反之，若@eq:cvxf-quasiconvex成立且$f(x), f(y) \le \alpha$，则$f((1 - t) x + t y) \le \alpha$。
:::

::: lean prop:cvxf-quasiconvex-max
:::

拟凸函数可能有不是全局极小值点的局部极小值点，例如$\lceil x \rceil$的平坦部分上的点；也可能有满足$\nabla f(x) = 0$但不是极小值点的点，例如$x^3$在$0$处。所以@sec:cvxf-first-order的一阶理论不能直接沿用。对每个$\alpha$，“是否存在$x$使$f(x) \le \alpha$？”是一个凸可行性问题。再对$\alpha$二分，就能求出$\min f$：如果水平$\alpha$下的集合为空，则最小值大于$\alpha$；否则它不超过$\alpha$。

线性分式函数$f(x) = (a^{\mathsf T} x + b) / (c^{\mathsf T} x + d)$在半空间$c^{\mathsf T} x + d > 0$上是最主要的例子。它的$\alpha$下水平集是
$$ \{ x : a^{\mathsf T} x + b \le \alpha (c^{\mathsf T} x + d) , \ c^{\mathsf T} x + d > 0 \} , $$
两个半空间的交集，因此是凸集。超水平集也是如此，所以$f$和$-f$都是准凸的。其在多面体上的最小化，通过变量替换后变为线性规划问题（@exr:cvxf-linear-fractional）。

## 对数凹函数

::: definition def:cvxf-log-concave (对数凹函数)
如果$\log f$是凹函数（约定$\log 0 = -\infty$），就称函数$f \colon \mathbb{R}^n \to [0, \infty)$是**对数凹**的。等价地，对所有$x, y$和$0 \le t \le 1$，
$$ f((1 - t) x + t y) \ge f(x)^{1 - t} f(y)^t . $$ {#eq:cvxf-log-concave}
:::

::: lean def:cvxf-log-concave
:::

因此，当$-\log f$是凸函数时，$f$是对数凹的。此时$-\log f$是拟凸的，且$f$的超水平集$\{ x : f(x) \ge \alpha \}$是凸集。例如：

1. 标准正态分布的密度 $e^{-\lVert x \rVert^2 / 2} / (2\pi)^{n/2}$ 是对数凹的，因为它的 $-\log$ 等于 $\frac12 \lVert x \rVert^2$ 加上一个常数。更一般地，对于每一个凸函数 $g$，$e^{-g}$ 都是对数凹的。
2. 凸集的指示函数 $\mathbf{1}_C$，$1$ 在 $C$ 上，$0$ 在其外部，是对数凹的：$-\log \mathbf{1}_C = \iota_C$。
3. 逻辑函数$\sigma(u) = 1 / (1 + e^{-u})$是对数凹的，因为$-\log \sigma(u) = \log(1 + e^{-u})$是凸的。
4. 对数凹函数的乘积仍是对数凹函数，因为对数相加。

对数凹函数的和不一定是对数凹的：两个中心相距较远的正态密度函数之和具有两个峰值，其超水平集不是凸的。一个更深层次的事实是普雷科帕定理：若$f(x, y)$在$\mathbb{R}^n \times \mathbb{R}^m$上是对数凹的，则$\int f(x, y) \, dy$在$x$中也是对数凹的[@boyd2004，第3.5节]。

::: check chk:cvxf-quasiconvex
$f(x) = x_1 x_2$ 在 $\mathbb{R}^2$ 上是拟凸的吗？它在象限 $x_1, x_2 > 0$ 上是拟凸的吗？在那里它是对数凹的吗？
:::
