---
title: 练习
---

::: exercise exr:chain-practice {level=1}
1. 设 $f(x, y) = x e^y$ 和 $\boldsymbol{\gamma}(t) = (t^2, t^3)$。用 @eq:chain-along-curve 求 $(f \circ \boldsymbol{\gamma})'(1)$，并由 $f(\boldsymbol{\gamma}(t))$ 的公式验证。
2. 设 $\mathbf{F}(x, y) = (x + y, \ x - y)$ 和 $g(u, v) = u^2 - v^2$。用 @thm:jacobian-product 求 $\nabla(g \circ \mathbf{F})(1, 2)$，并由 $g(\mathbf{F}(x, y))$ 的公式验证。
:::

::: exercise exr:chain-jacobian-practice {level=1}
设 $\mathbf{f}(x, y) = (xy, \ x^2 + y)$ 和 $\mathbf{g}(u, v) = (u + v, \ uv, \ v^2)$。把 $J_{\mathbf{g} \circ \mathbf{f}}(1, 1)$ 写成两个矩阵之积，并说明每个矩阵的大小。
:::

::: exercise exr:chain-tree-practice {level=1}
设 $z = e^x \sin y$，并给出 $x = st$ 和 $y = s + t$。绘制变量树，求出 $\partial z / \partial s$ 和 $\partial z / \partial t$ 在 $(s, t) = (0, \pi/2)$ 处的值。
:::

::: exercise exr:chain-homogeneous-practice {level=1}
判断哪些函数是齐次的，以及各是几次的。对于齐次函数，验证@eq:chain-euler。

1. $x^2 y - 4y^3$在$\mathbb{R}^2$上。
2. $(x^2 + y^2 + z^2)^{3/2}$在$\mathbb{R}^3$上。
3. $(x - y)/(x + y)$在半平面$x + y > 0$上。
4. $x^2 + y$在$\mathbb{R}^2$上。
:::

::: exercise exr:chain-coordinates-practice {level=1}
1. 求点 $(1, 1, \sqrt 2)$ 的柱坐标和球坐标。
2. 求球坐标 $\rho = 2$、$\varphi = \pi/3$、$\theta = \pi/2$对应的点。
3. 沿最后一行展开，计算@eq:chain-cylindrical中的$\det J_{\mathbf{C}}$。
:::

::: exercise exr:chain-transport {level=2}
设$c$是一个数。对$\mathbb{R}^2$上的函数$u(x, t)$，输运方程是$\dfrac{\partial u}{\partial t} + c \, \dfrac{\partial u}{\partial x} = 0$。

1. 设$F \colon \mathbb{R} \to \mathbb{R}$可微。证明$u(x, t) = F(x - ct)$是该方程的解。
2. 设$u$是可微解，并令$w(\xi, t) = u(\xi + ct, t)$。证明$\partial w / \partial t = 0$，并推出$u(x, t) = u(x - ct, 0)$。因此每个解都是一个形状固定、以速度$c$传播的波。
:::

::: exercise exr:chain-polar-laplacian {level=2}
设$u(x, y)$在$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上有连续的二阶偏导数（即偏导数的偏导数，第6章会讲），并设$v(r, \theta) = u(r\cos\theta, r\sin\theta)$。

1. 由@eq:chain-polar-partials解出$u_x$和$u_y$：证明$u_x = \cos\theta \, v_r - \frac{\sin\theta}{r} v_\theta$与$u_y = \sin\theta \, v_r + \frac{\cos\theta}{r} v_\theta$。
2. 把第一个公式用于$u_x$（代替$u$），把第二个公式用于$u_y$，推出
$$ \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} = \frac{\partial^2 v}{\partial r^2} + \frac{1}{r} \frac{\partial v}{\partial r} + \frac{1}{r^2} \frac{\partial^2 v}{\partial \theta^2} . $$
3. 检查公式$u = x^2 + y^2$和公式$u = \ln(x^2 + y^2)$。
:::

::: exercise exr:chain-euler-second {level=2}
设$f$在某个开锥上是$k$次齐次函数，且有连续的二阶偏导数。对函数$\mathbf{x} \mapsto \mathbf{x} \cdot \nabla f(\mathbf{x})$应用@eq:chain-euler，或把$f(t\mathbf{x}) = t^k f(\mathbf{x})$对$t$求两次导，证明
$$ \sum_{i=1}^{n} \sum_{j=1}^{n} x_i x_j \frac{\partial^2 f}{\partial x_i \partial x_j}(\mathbf{x}) = k(k - 1) f(\mathbf{x}) . $$
在$(1, 1)$处检查$f(x, y) = x^3 - 3xy^2$。
:::

::: exercise exr:chain-inverse-polar {level=2}
在右半平面$x > 0$，极坐标是$r = \sqrt{x^2 + y^2}$和$\theta = \arctan(y/x)$。

1. 求矩阵 @eq:chain-polar-jacobian的逆矩阵，并从中读出 $\partial r / \partial x$、$\partial r / \partial y$、$\partial \theta / \partial x$ 和 $\partial \theta / \partial y$ 关于 $r$ 与 $\theta$ 的函数表达式。
2. 对$r$和$\theta$的公式求导，验证这四个结果。
3. 请注意，$\partial r / \partial x = \cos\theta$虽然$\partial x / \partial r = \cos\theta$也如此，但$\partial \theta / \partial x \ne 1 / (\partial x / \partial \theta)$。解释为何偏导数不能逐个逆推。
:::

::: exercise exr:chain-level-tangent {level=2}
设 $f(x, y) = x^2 + xy + y^2$。

1. 求$\nabla f(1, 1)$，并求水平曲线$f = 3$在$(1, 1)$处的切向量，满足@prop:chain-gradient-level-set。
2. 求水平曲线在$(1, 1)$处以@eq:chain-implicit为参数的斜率$dy/dx$，并写出其切线方程。
3. 在水平曲线 $f = 3$ 的哪些点上切线是垂直的？
:::

::: exercise exr:chain-little-o {level=3}
若$\lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$当$\mathbf{h} \to \mathbf{0}$时成立，则写$\mathbf{r}(\mathbf{h}) = o(\lVert \mathbf{h} \rVert)$，如N1（@def:little-o-at-point）所示。

1. 设$T$是线性的。证明：若$\mathbf{r}(\mathbf{h}) = o(\lVert \mathbf{h} \rVert)$，则$T\mathbf{r}(\mathbf{h}) = o(\lVert \mathbf{h} \rVert)$。
2. 设$\mathbf{s}(\mathbf{k}) = o(\lVert \mathbf{k} \rVert)$，且$\mathbf{s}(\mathbf{0}) = \mathbf{0}$，并设$\mathbf{k}(\mathbf{h})$在$\mathbf{0}$附近满足$\lVert \mathbf{k}(\mathbf{h}) \rVert \le C \lVert \mathbf{h} \rVert$。证明$\mathbf{s}(\mathbf{k}(\mathbf{h})) = o(\lVert \mathbf{h} \rVert)$。
3. 证明两个$o(\lVert \mathbf{h} \rVert)$函数之和仍是$o(\lVert \mathbf{h} \rVert)$，并参照第1、2部分，用几行写出@thm:chain-rule-rn的证明。
:::

::: exercise exr:chain-mvt-curves {level=3}
设$\mathbf{f} \colon [a, b] \to \mathbb{R}^m$在$(a, b)$上连续且可导。

1. 证明存在一个$c \in (a, b)$，具有$\lVert \mathbf{f}(b) - \mathbf{f}(a) \rVert \le \lVert \mathbf{f}'(c) \rVert \, (b - a)$。
2. 设$\mathbf{f}(t) = (\cos t, \sin t)$在$[0, \pi]$上，证明对每个$c$，第1部分的不等式都是严格的。
3. 设$\mathbf{f}(t) = (t, t^2)$在$[0, 1]$上，求使第1部分成立的所有$c$。
:::

::: exercise exr:chain-partial-x-zero {level=3}
设$U = \mathbb{R}^2 \setminus \{(0, y) : y \ge 0\}$，即平面去掉一条射线。设：若$x > 0$且$y > 0$，则$f(x, y) = y^2$；在$U$的其他点处，$f(x, y) = 0$。

1. 证明$U$是开集且路径连通。
2. 证明$f$在$U$上可导，且在$U$中的每一点处导数为$\partial f / \partial x = 0$。
3. 证明$f(1, 1) \ne f(-1, 1)$。因此$f$不只是$y$的函数，尽管在路径连通开集上有$\partial f / \partial x = 0$。
4. 若$U$是凸集，或$U$与每条水平线的交集是一个区间，则$\partial f / \partial x = 0$在$U$上成立确实可推出$f(x, y)$只依赖于$y$。
:::

::: exercise exr:chain-homogeneous-linear {level=3}
1. 设$f \colon \mathbb{R}^n \to \mathbb{R}$是1次齐次函数。证明$f(\mathbf{0}) = 0$。若$f$在$\mathbf{0}$处可微，则对所有$\mathbf{x}$有$f(\mathbf{x}) = \nabla f(\mathbf{0}) \cdot \mathbf{x}$，因此$f$是线性的。
2. 设当$(x, y) \ne (0, 0)$时$f(0, 0) = 0$，且$f(x, y) = x^3 / (x^2 + y^2)$。证明$f$是1次齐次函数，且在原点沿每个方向都有方向导数，并由第1部分推出$f$在原点不可微。
:::

::: exercise exr:chain-hadamard {level=4 source=hadamard1906}
在每一点处雅可比矩阵都可逆的映射未必是单射。哈达玛找到了一个使它成为双射的条件。

1. 设 $\mathbf{F}(x, y) = (e^x \cos y, \ e^x \sin y)$。证明对所有 $(x, y)$，有 $\det J_{\mathbf{F}}(x, y) = e^{2x} > 0$，且 $\mathbf{F}$不是单射的。
2. 设$\mathbf{F} \colon \mathbb{R}^n \to \mathbb{R}^n$可微，且对所有$\mathbf{x}$都有$\lVert D\mathbf{F}(\mathbf{x}) - I \rVert \le \tfrac12$。对$\mathbf{G}(\mathbf{x}) = \mathbf{F}(\mathbf{x}) - \mathbf{x}$应用@cor:chain-convex-lipschitz，证明$\lVert \mathbf{F}(\mathbf{x}) - \mathbf{F}(\mathbf{y}) \rVert \ge \tfrac12 \lVert \mathbf{x} - \mathbf{y} \rVert$。由此推出$\mathbf{F}$是单射。
3. 哈达玛定理说：若$\mathbf{F} \colon \mathbb{R}^n \to \mathbb{R}^n$是$C^1$类，每个$\mathbf{x}$处$J_{\mathbf{F}}(\mathbf{x})$都可逆，且对所有$\mathbf{x}$有$\lVert J_{\mathbf{F}}(\mathbf{x})^{-1} \rVert \le M$，则$\mathbf{F}$是$\mathbb{R}^n$上的双射。证明第1部分的映射不满足这个界。
4. 证明$n = 1$的哈达玛定理。
:::

## 讨论

- 链式法则复合线性映射的顺序，与映射本身的复合顺序相同。为什么矩阵乘积$J_{\mathbf{g}} J_{\mathbf{f}}$中$J_{\mathbf{f}}$在右边？
- 经典记法$\partial z / \partial x$命名一个量，而非一个函数。这种记法在什么情况下有利？在什么情况下会掩盖哪些变量保持不变？
- 对实值函数，中值定理是等式；对映射到$\mathbb{R}^2$的情形，只是不等式。N1的证明中，哪一步用到了实数的顺序？
- 欧拉恒等式将沿射线的性质（齐次性）与每个点处的性质（微分方程）联系起来。你能否想到其他函数在整个集合上具有某种性质，因为其导数在每个点都满足某个条件？
