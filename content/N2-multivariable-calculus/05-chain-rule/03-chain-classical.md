---
title: 链式法则的经典形式
---

物理和工程教材常用量的名称代替映射的名称来写链式法则。设 $z = f(x, y)$，其中 $x = x(s, t)$ 和 $y = y(s, t)$ 是另外两个变量的函数。则 $z$ 也依赖于 $s$ 和 $t$，而 @eq:chain-entries 写成
$$ \frac{\partial z}{\partial s} = \frac{\partial z}{\partial x} \frac{\partial x}{\partial s} + \frac{\partial z}{\partial y} \frac{\partial y}{\partial s}, \qquad \frac{\partial z}{\partial t} = \frac{\partial z}{\partial x} \frac{\partial x}{\partial t} + \frac{\partial z}{\partial y} \frac{\partial y}{\partial t} . $$ {#eq:chain-classical}
这里 $\partial z / \partial x$ 表示在点 $(x(s, t), y(s, t))$ 处的 $\frac{\partial f}{\partial x}$，而 $\partial z / \partial s$ 表示函数 $(s, t) \mapsto f(x(s, t), y(s, t))$ 的偏导数。@fig:chain-tree 的树给出了记住 @eq:chain-classical 的规则：要求 $\partial z / \partial s$，沿从 $z$ 到 $s$ 的每条路径，把路径上的导数相乘，再把各路径的乘积相加。

::: figure fig:chain-tree {fig=n2-chain-tree width=0.55}
$z = f(x, y)$ 的变量树，其中 $x = x(s, t)$ 和 $y = y(s, t)$。每条边标出上方变量对下方变量的偏导数。从 $z$ 到 $s$ 的两条路径用颜色标出，它们给出 $\partial z / \partial s$ 在 @eq:chain-classical 中的两项。
:::

::: example ex:chain-classical-example (带数字的树)
设 $z = x^2 y$，其中 $x = s + t$ 和 $y = st$，在 $(s, t) = (1, 2)$ 处，其中 $x = 3$ 和 $y = 2$。则 $\partial z / \partial x = 2xy = 12$、$\partial z / \partial y = x^2 = 9$、$\partial x / \partial s = 1$ 和 $\partial y / \partial s = t = 2$。两条路径给出
$$ \frac{\partial z}{\partial s} = 12 \cdot 1 + 9 \cdot 2 = 30 . $$
检验一下：$z = (s + t)^2 st$，所以 $\partial z / \partial s = 2(s + t) st + (s + t)^2 t = 12 + 18 = 30$。
:::

经典记号很简洁，但也可能误导人。设 $w = f(x, t)$，其中 $x = x(t)$，于是 $w$ 以两种方式依赖于 $t$：直接依赖，以及通过 $x$。这棵树从 $w$ 到 $t$ 有两条路径，并且
$$ \frac{dw}{dt} = \frac{\partial f}{\partial x} \frac{dx}{dt} + \frac{\partial f}{\partial t} . $$
符号 $dw/dt$ 和 $\partial f / \partial t$ 含义不同。例如 $f(x, t) = xt$ 和 $x = t$ 时，函数 $t \mapsto w$ 是 $t^2$，而 $dw/dt = 2t$，但 $\partial f / \partial t = x = t$。公式不清楚时，要把映射连同自变量写出来，如 @eq:chain-entries。

## 曲线上的导数

链式法则最常用的形式是 @eq:chain-along-curve：函数 $f$ 沿曲线 $\boldsymbol{\gamma}$ 的变化率，等于梯度与速度的点积。

::: example ex:chain-ellipse-circle (单位圆上的函数)
设 $f(x, y) = x^2 + 2y^2$ 和 $\boldsymbol{\gamma}(t) = (\cos t, \sin t)$。则 $\varphi(t) = f(\boldsymbol{\gamma}(t)) = \cos^2 t + 2 \sin^2 t = 1 + \sin^2 t$，且 $\varphi'(t) = 2 \sin t \cos t$。在 $t = \pi/4$ 处，这个值是 1。用链式法则，该点是 $\boldsymbol{\gamma}(\pi/4) = (\tfrac{\sqrt 2}{2}, \tfrac{\sqrt 2}{2})$，该点的梯度是 $\nabla f = (2x, 4y) = (\sqrt 2, 2\sqrt 2)$，速度是 $\boldsymbol{\gamma}'(\pi/4) = (-\tfrac{\sqrt 2}{2}, \tfrac{\sqrt 2}{2})$。它们的点积是 $-1 + 2 = 1$。本章开头的 @fig:chain-curve 展示了这两种观点。
:::

如果曲线位于 $f$ 的一个等值集内，则 $f \circ \boldsymbol{\gamma}$ 是常数，其导数为 0。这证明了第 4 章的结论：梯度垂直于等值集。

::: proposition prop:chain-gradient-level-set (梯度与等值线垂直)
设 $f \colon U \to \mathbb{R}$ 可微，设 $\boldsymbol{\gamma} \colon I \to U$ 是可微曲线，且对所有 $t \in I$ 都有 $f(\boldsymbol{\gamma}(t)) = c$。则对所有 $t \in I$ 都有 $\nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = 0$。
:::

::: proof
函数 $t \mapsto f(\boldsymbol{\gamma}(t))$ 是常数，所以它的导数为 0。由 @eq:chain-along-curve，这个导数是 $\nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$。
:::

::: lean prop:chain-gradient-level-set
:::

在 @fig:chain-curve(a) 中，$f$ 的梯度垂直于椭圆，沿椭圆的曲线的速度会与梯度垂直。第 8 章说明，在满足 $\nabla f \ne \mathbf{0}$ 的点附近，平面中的等值集是一条曲线，所以这样的曲线存在。

## 隐函数求导

学校微积分通过对圆 $x^2 + y^2 = 1$ 的方程求导得到其斜率：$2x + 2y y' = 0$，所以 $y' = -x/y$。链式法则解释了这条规则。设 $F \colon U \to \mathbb{R}$ 在开集 $U \subseteq \mathbb{R}^2$ 上可微，并设 $y = \phi(x)$ 是区间上的可微函数，满足 $F(x, \phi(x)) = 0$。曲线 $\boldsymbol{\gamma}(x) = (x, \phi(x))$ 的速度是 $(1, \phi'(x))$，而 $F(\boldsymbol{\gamma}(x)) = 0$ 的导数为
$$ \frac{\partial F}{\partial x} + \frac{\partial F}{\partial y} \, \phi'(x) = 0, \qquad \text{so} \qquad \phi'(x) = -\frac{\partial F / \partial x}{\partial F / \partial y} $$ {#eq:chain-implicit}
在每个满足 $\partial F / \partial y \ne 0$ 的点处，偏导数取在 $(x, \phi(x))$。对于 $F = x^2 + y^2 - 1$，这是 $-2x/(2y) = -x/y$。该规则假设 $\phi$ 存在且可微。第 8 章的隐函数定理证明：在每个满足 $\partial F / \partial y \ne 0$ 的点附近，这一条件成立。

::: check chk:chain-classical
1. 设 $z = xy$，其中 $x = s^2$ 和 $y = s + t$。用树求 $\partial z / \partial s$，并在 $(s, t) = (1, 1)$ 处检验。
2. 用 @eq:chain-implicit 求曲线 $x^3 + y^3 = 9$ 在点 $(1, 2)$ 处的斜率。
:::
