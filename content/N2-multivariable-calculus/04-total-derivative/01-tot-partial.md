---
title: 偏导数与方向导数
---

本章中$U$是$\mathbb{R}^n$的一个开子集。对于$U$中的每一点$\mathbf{a}$，都存在一个球$B(\mathbf{a}, r)$位于$U$内，因此对每个向量$\mathbf{u}$和每个足够小的$|t|$，点$\mathbf{a} + t\mathbf{u}$都在$U$内。这就是我们在开集上工作的原因：从$U$中的每一点出发，沿每个方向稍微移动一点，仍然留在$U$内。

## 偏导数

取一个二元函数$f$，固定第二个变量的值$b$。那么$x \mapsto f(x, b)$是单变量函数，且在N1意义下有导数。这个导数是$x$变动而$y$保持在$b$时$f$的变化率。

::: definition def:partial-derivative (偏导数)
设$f \colon U \to \mathbb{R}$，设$\mathbf{a} \in U$，设$1 \le i \le n$。函数$f$关于$x_i$在$\mathbf{a}$处的**偏导数**是
$$ \partial_i f(\mathbf{a}) = \lim_{t \to 0} \frac{f(\mathbf{a} + t\mathbf{e}_i) - f(\mathbf{a})}{t} , $$ {#eq:tot-partial}
当极限存在时。我们也写作$\frac{\partial f}{\partial x_i}(\mathbf{a})$；对于二元函数$(x, y)$，我们把对应于$\partial_1 f$和$\partial_2 f$的偏导数分别写作$f_x$和$f_y$。
:::

::: lean def:partial-derivative
:::

令$\varphi(t) = f(\mathbf{a} + t\mathbf{e}_i)$。这个单变量函数使第$i$个坐标变动，其他坐标保持不变；由@eq:tot-partial可知$\partial_i f(\mathbf{a}) = \varphi'(0)$。因此 N1 的所有法则都适用。要计算$\partial f / \partial x$，就把$y$和其他变量看作常数，对$x$求导。

::: example ex:tot-partial-examples (计算偏导数)
设 $f(x, y) = x^2 y + \sin(xy)$。保持 $y$ 不变，对 $x$ 求导得
$$ f_x(x, y) = 2xy + y\cos(xy) , \qquad \text{and in the same way} \qquad f_y(x, y) = x^2 + x\cos(xy) . $$
在点$(1, \pi)$处得到$f_x = 2\pi - \pi = \pi$和$f_y = 1 - 1 = 0$。

设 $g(x, y, z) = x e^{yz}$。则 $\partial_1 g = e^{yz}$，$\partial_2 g = xz\,e^{yz}$ 和 $\partial_3 g = xy\,e^{yz}$。
:::

平面$y = b$截空间$\mathbb{R}^3$中的图形$z = f(x, y)$，得到曲线$z = f(x, b)$。数$f_x(a, b)$是该曲线在$x = a$处的斜率。同理，平面$x = a$截该图形，得到一条在$y = b$处斜率为$f_y(a, b)$的曲线，如@fig:tot-partial-slices所示。

::: figure fig:tot-partial-slices {fig=n2-partial-slices width=0.8}
$f(x, y) = 1.8 - x^2/2 - 0.4\,y^2$ 在正方形 $[-1, 1]^2$ 上的图形，被平面 $y = 0.5$ 和 $x = 0.6$ 所截。两条截线在 $(0.6, 0.5)$ 上方的点相交，它们在该点的切线斜率分别为 $f_x(0.6, 0.5) = -0.6$ 和 $f_y(0.6, 0.5) = -0.4$。
:::

## 方向导数

坐标轴并不特殊。我们可以沿着任意向量$\mathbf{u}$从$\mathbf{a}$移动，并测量$f$的变化率。

::: definition def:directional-derivative (方向导数)
设$f \colon U \to \mathbb{R}$，设$\mathbf{a} \in U$，且设$\mathbf{u} \in \mathbb{R}^n$。函数$f$在$\mathbf{a}$处沿$\mathbf{u}$方向的**方向导数**是
$$ D_{\mathbf{u}} f(\mathbf{a}) = \lim_{t \to 0} \frac{f(\mathbf{a} + t\mathbf{u}) - f(\mathbf{a})}{t} , $$ {#eq:tot-directional}
当极限存在时。
:::

::: lean def:directional-derivative
:::

偏导数是沿标准基向量方向的方向导数：$\partial_i f(\mathbf{a}) = D_{\mathbf{e}_i} f(\mathbf{a})$。当$\mathbf{u}$是单位向量时，$D_{\mathbf{u}} f(\mathbf{a})$是$f$在$\mathbf{u}$方向上每单位距离的变化率。在一个二元函数的图像上，它是过$\mathbf{a}$且沿$\mathbf{u}$方向的竖直平面从图像上截出的曲线的斜率，如@fig:tot-directional所示。

::: figure fig:tot-directional {fig=n2-directional width=0.8}
函数 $f$ 的 @fig:tot-partial-slices 的图形，被过 $\mathbf{a} = (-0.5, -0.4)$ 且沿单位向量 $\mathbf{u} = (0.8, 0.6)$ 方向的竖直平面所截。截得的曲线是 $t \mapsto f(\mathbf{a} + t\mathbf{u})$，它在 $t = 0$ 处的切线斜率为 $D_{\mathbf{u}} f(\mathbf{a}) = 0.592$。
:::

较长的向量对应更快的移动。对于数$c \ne 0$，我们代入$s = ct$，得到
$$ \frac{f(\mathbf{a} + t c\mathbf{u}) - f(\mathbf{a})}{t} = c \, \frac{f(\mathbf{a} + s\mathbf{u}) - f(\mathbf{a})}{s} . $$
当右边存在时，$D_{c\mathbf{u}} f(\mathbf{a}) = c \, D_{\mathbf{u}} f(\mathbf{a})$ 和 $D_{\mathbf{0}} f(\mathbf{a}) = 0$。对于单位距离的速率，首先将 $\mathbf{u}$ 除以其范数。

::: example ex:tot-directional-example (根据定义求方向导数)
设$f(x, y) = xy^2$，设$\mathbf{a} = (1, 2)$，并设$\mathbf{u} = (3/5, 4/5)$为单位向量。则
$$ \varphi(t) = f(\mathbf{a} + t\mathbf{u}) = \big(1 + \tfrac{3}{5}t\big)\big(2 + \tfrac{4}{5}t\big)^2 , \qquad \varphi'(0) = \tfrac{3}{5} \cdot 4 + 1 \cdot 2 \cdot 2 \cdot \tfrac{4}{5} = \tfrac{28}{5} . $$
所以 $D_{\mathbf{u}} f(\mathbf{a}) = 28/5$。@sec:tot-gradient 给出了从 $f_x$ 和 $f_y$ 得到同一结果的更快方法。
:::

## 取值于$\mathbb{R}^m$的映射

映射$\mathbf{f} \colon U \to \mathbb{R}^m$有$m$个坐标函数，$\mathbf{f} = (f_1, \dots, f_m)$。它的偏导数和方向导数由相同的极限@eq:tot-partial和@eq:tot-directional定义，只是在$\mathbb{R}^m$中取极限。由@prop:top-sequential-criterion和@prop:coordinatewise-convergence可知，$\mathbb{R}^m$中的极限存在，当且仅当每个坐标的极限都存在。因此
$$ \partial_i \mathbf{f}(\mathbf{a}) = \big(\partial_i f_1(\mathbf{a}), \dots, \partial_i f_m(\mathbf{a})\big) , $$
左边存在当且仅当右边的每一项都存在。对于$n = 1$，这是第三章中曲线的速度。

::: check chk:tot-partial
设 $f(x, y) = e^x \cos y$。计算 $f_x$ 和 $f_y$，并对单位向量 $\mathbf{u} = (\cos\theta, \sin\theta)$ 按定义计算 $D_{\mathbf{u}} f(0, 0)$。
:::
