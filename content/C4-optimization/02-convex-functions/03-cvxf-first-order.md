---
title: 可微的凸函数
---

后来各章中的大多数函数都是可微的，对于这些函数，凸性可以通过梯度和Hessian矩阵来判断。N2证明了其中的主要结论。本节收集这些结论，增加了单调梯度的条件，并得出优化中最重要的一项推论：对于凸函数，局部极小值条件可推出全局最小值。

## 切平面位于图形之下

本节中$C \subseteq \mathbb{R}^n$是开集且凸集，$f \colon C \to \mathbb{R}$是可微的。

::: theorem thm:cvxf-first-order (一阶条件)
1. 函数$f$是凸函数，当且仅当
$$ f(y) \ge f(x) + \langle \nabla f(x), y - x \rangle \qquad \text{for all } x, y \in C . $$ {#eq:cvxf-first-order}
2. 函数$f$严格凸，当且仅当不等式@eq:cvxf-first-order对所有$x \ne y$严格成立。
:::

::: proof
第一部分是 N2 的@prop:ext-convex-tangent。第二部分是@exr:cvxf-first-order-proof。
:::

::: lean thm:cvxf-first-order
:::

@eq:cvxf-first-order的右边是仿射函数，其图像是在$x$处的切平面。因此，可微的凸函数位于其每个切平面之上；又因为在$x = y$处取等，所以它是这些切平面的上确界：
$$ f(y) = \sup_{x \in C} \big( f(x) + \langle \nabla f(x), y - x \rangle \big) . $$
不等式@eq:cvxf-first-order将$x$处的局部信息——值和梯度——转化为$f$在整个$C$上的下界。这就是为什么凸问题可以被确定地求解，而第6至第8章的方法在每一步都使用这个下界。

## 单调梯度

在@eq:cvxf-first-order中将$x$和$y$互换，再把两个不等式相加。$f$的值相互抵消，剩下的只是映射$\nabla f$的性质。

::: proposition prop:cvxf-monotone-gradient (凸性与单调梯度)
函数$f$是凸函数，当且仅当
$$ \langle \nabla f(x) - \nabla f(y), x - y \rangle \ge 0 \qquad \text{for all } x, y \in C . $$ {#eq:cvxf-monotone}
:::

::: proof
若$f$是凸函数，则将$f(y) \ge f(x) + \langle \nabla f(x), y - x \rangle$与$f(x) \ge f(y) + \langle \nabla f(y), x - y \rangle$相加可得@eq:cvxf-monotone。其逆命题为@exr:cvxf-monotone-convex：将$f$限制在从$x$到$y$的线段上，并证明$\varphi(t) = f(x + t(y - x))$的导数是非递减的。
:::

::: lean prop:cvxf-monotone-gradient
:::

映射$F \colon C \to \mathbb{R}^n$若满足$\langle F(x) - F(y), x - y \rangle \ge 0$，则称为单调映射。当$n = 1$时，该条件变为$(f'(x) - f'(y))(x - y) \ge 0$，因此$f'$非减，这正是N1中的判别法。在$\mathbb{R}^n$中，它表示梯度不会回头：两点之间梯度的变化向量与两点之间的步长向量的夹角至多为$90°$。对于$f(x) = \frac12 x^{\mathsf T} A x$，其中对称矩阵$A$，有$\nabla f(x) = Ax$，且@eq:cvxf-monotone就是$(x - y)^{\mathsf T} A (x - y) \ge 0$。因此二次函数是凸的，当且仅当$A$是半正定的。

## 二阶判别法

::: proposition prop:cvxf-hessian-test (Hessian 判别法) {lean="none: Mathlib has the second derivative test for convexity only for functions of one real variable"}
设$f$在$C$上属于$C^2$类。

1. 函数$f$是凸函数当且仅当$\nabla^2 f(x)$对每个$x \in C$为半正定。
2. 若$\nabla^2 f(x)$对每个$x \in C$为正定，则$f$是严格凸的。
:::

::: proof
这是N2的@prop:ext-convex-hessian，其中$\nabla^2 f(x)$记作$H_f(x)$。
:::

第2部分的逆命题不成立：$f(x) = x^4$在$\mathbb{R}$上是严格凸的，但$f''(0) = 0$。对于负熵，Hessian 是$\operatorname{diag}(1/x_1, \dots, 1/x_n)$；对于对数求和指数函数，Hessian 是@prop:cvxf-log-sum-exp的矩阵。对于单个样本$(a, b)$的逻辑损失$\ell(w) = \log(1 + e^{-b \langle a, w \rangle})$，其中$b = \pm 1$，记$\sigma(u) = 1 / (1 + e^{-u})$和$u = b \langle a, w \rangle$。由链式法则可得
$$ \nabla \ell(w) = -\sigma(-u) \, b a , \qquad \nabla^2 \ell(w) = \sigma(u) \sigma(-u) \, a a^{\mathsf T} , $$
且$a a^{\mathsf T}$是半正定的，因此$\ell$是凸函数。由于$\sigma(u) \sigma(-u) \le \frac14$，海森矩阵在每个方向上至多为$\frac14 \lVert a \rVert^2$。@exr:cvxf-logistic利用了这一界限。

## 凸函数的极小值

::: proposition prop:cvxf-minimizers (凸函数的局部极小值都是全局极小值)
设$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$为凸函数。

1. 每个局部最小值$x^\star$的$f$在$f(x^\star) < \infty$处都是全局最小值。
2. 全局最小值点的集合是凸的。
3. 若$f$在$\operatorname{dom} f$上严格凸，则其至多有一个最小值点。
4. 若$f$在开凸集$C$上可微，则$x^\star \in C$是$f$在$C$上的极小值点，当且仅当$\nabla f(x^\star) = 0$。
:::

::: proof
1. 设$x^\star$为局部极小值点，即$f(x^\star) \le f(z)$对$\lVert z - x^\star \rVert < r$成立，并设$y$为任意一点。当$t > 0$很小时，点$z = (1 - t) x^\star + t y$到$x^\star$的距离小于$r$，因此$f(x^\star) \le f(z) \le (1 - t) f(x^\star) + t f(y)$。减去$(1 - t) f(x^\star)$并除以$t$得$f(x^\star) \le f(y)$。
2. 极小值点的集合是在水平$\min f$处的下水平集，由@sec:cvxf-definition可知它是凸集。
3. 若$x \ne y$都是$f$的极小值点，且最小值为$m$，则$f(\frac12 (x + y)) < \frac12 m + \frac12 m = m$，这是不可能的。
4. 若$\nabla f(x^\star) = 0$，则由@eq:cvxf-first-order可得对所有$y \in C$都有$f(y) \ge f(x^\star)$。这是N2的@thm:convex-critical-global。反过来，若极小值在内部点处取到，则由@thm:fermat-rn该点处的梯度为零。
:::

::: lean prop:cvxf-minimizers
:::

对于凸函数，$\nabla f(x) = 0$是全局最优性的证明，只需在一个点上检验即可。对于双阱函数$(x^2 - 1)^2$，它不是凸函数，在$x = 0$处梯度为零，但该点是局部极大值点。第3章将第4部分推广到带约束的情形，并将@sec:cvxf-subgradients推广到没有梯度的函数。

程序 `CheckConvex` 在 `examples/C4/convfn/` 中于随机点上检验凸性不等式；若给定梯度，还检验 @eq:cvxf-monotone。对双阱情况，程序发现约 $0.93$ 的不成立率；最大可能值为 $1$。

::: check chk:cvxf-first-order
设 $f(x, y) = x^2 + xy + y^2 - 3x$。求其海森矩阵，并证明 $f$是严格凸的。然后求其最小化点及最小值。
:::
