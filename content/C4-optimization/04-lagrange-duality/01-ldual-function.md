---
title: 对偶函数
---

本章的问题是第3章的@eq:kkt-problem：
$$ \text{minimize } f(x) \quad \text{subject to} \quad g_i(x) \le 0 \ (i = 1, \dots, m) , \quad h_j(x) = 0 \ (j = 1, \dots, p) . $$
函数现在可以取值$+\infty$，从而可把定义域包含在内。令$D$为$f$、所有$g_i$和$h_j$均有限的点集，并假设$D$非空。可行集为$S = \{ x \in D : g_i(x) \le 0, \ h_j(x) = 0 \}$，且$p^* = \inf_{x \in S} f(x)$，当$S$为空时$p^* = +\infty$。本章称此问题为**原问题**。拉格朗日函数为
$$ \mathcal{L}(x, \lambda, \nu) = f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^p \nu_j h_j(x) , \qquad x \in D , \ \lambda \in \mathbb{R}^m , \ \nu \in \mathbb{R}^p . $$ {#eq:ldual-lagrange}

::: definition def:ldual-dual-function (对偶函数)
该问题的**对偶函数**是
$$ q(\lambda, \nu) = \inf_{x \in D} \mathcal{L}(x, \lambda, \nu) , \qquad \lambda \in \mathbb{R}^m , \ \nu \in \mathbb{R}^p . $$ {#eq:ldual-dual-function}
它可能取值$-\infty$。
:::

::: lean def:ldual-dual-function
:::

下确界对所有$D$取，无约束。约束仅通过其价格$\lambda_i$和$\nu_j$进入。字母$q$把$g$留给约束。

::: proposition prop:ldual-concave (对偶函数是凹的)
对偶函数是凹函数，无论函数$f$、$g_i$和$h_j$是什么。
:::

::: proof
对于固定的$x \in D$，映射$(\lambda, \nu) \mapsto \mathcal{L}(x, \lambda, \nu)$是仿射的。因此$-q$是仿射函数$-\mathcal{L}(x, \cdot, \cdot)$的上确界，且由@prop:cvxf-supremum可知它是凸的。
:::

::: lean prop:ldual-concave
:::

@fig:ldual-dual-function画出@eq:ldual-running的情形。每个可行或不可行的$x$都给出一条直线$\lambda \mapsto f(x) + \lambda g(x)$，而$q$是这些直线的下边缘。满足$g(x) > 0$的点给出上升直线，满足$g(x) < 0$的点给出下降直线。

::: figure fig:ldual-dual-function {fig=c4-ldual-dual-function width=0.75}
直线$\lambda \mapsto x^2 + 1 + \lambda (x - 2)(x - 4)$对应$x = 0, 1, 1.5, 2, 2.5$和$3$，下包络$q(\lambda)$以强调色显示。$x = 2$对应的直线在高度$5$处水平，因为该处约束活跃。它在最大值$q(2) = 5$处接触$q$。
:::

## 四个例子

对许多问题，对偶函数有闭式解。在下面的每个例子中，对$x$的最小化是一个无约束最小化。

::: proposition prop:ldual-lp-dual (线性规划的对偶问题)
对于线性规划问题“最小化 $\langle c, x \rangle$，满足 $Ax = b$ 和 $x \ge 0$”，其中包含一个 $m \times n$ 矩阵 $A$，
$$ q(\lambda, \nu) = \begin{cases} -\langle b, \nu \rangle & \text{if } c + A^{\mathsf T} \nu - \lambda = 0 , \\ -\infty & \text{otherwise.} \end{cases} $$
:::

::: proof
约束为$-x_i \le 0$，乘子为$\lambda_i$；以及$Ax - b = 0$，乘子为$\nu$。故
$$ \mathcal{L}(x, \lambda, \nu) = \langle c, x \rangle - \langle \lambda, x \rangle + \langle \nu, Ax - b \rangle = -\langle b, \nu \rangle + \langle c + A^{\mathsf T} \nu - \lambda, x \rangle . $$
关于$x$的仿射函数在$\mathbb{R}^n$上有下界，仅当它是常数。
:::

::: lean prop:ldual-lp-dual
:::

*最小范数。* 对“最小化$\lVert x \rVert^2$，约束为$Ax = b$”，拉格朗日函数$\lVert x \rVert^2 + \langle \nu, Ax - b \rangle$是$x$的凸二次函数。其梯度$2x + A^{\mathsf T} \nu$在$x = -\frac12 A^{\mathsf T} \nu$处为零，故
$$ q(\nu) = -\tfrac14 \lVert A^{\mathsf T} \nu \rVert^2 - \langle b, \nu \rangle . $$ {#eq:ldual-least-norm}
这是关于$\nu$的凹二次函数，无约束条件。

*凸二次规划。* 设$Q$正定，在约束$Ax \le b$下最小化$\frac12 \langle x, Qx \rangle + \langle c, x \rangle$。拉格朗日函数关于$x$的梯度为$Qx + c + A^{\mathsf T} \lambda$，它在$x(\lambda) = -Q^{-1}(c + A^{\mathsf T} \lambda)$处为零。代入可得
$$ q(\lambda) = -\tfrac12 \langle c + A^{\mathsf T} \lambda, Q^{-1} (c + A^{\mathsf T} \lambda) \rangle - \langle b, \lambda \rangle . $$ {#eq:ldual-qp-dual}
对偶仍然是一个二次规划问题，现在将$Ax \le b$中的约束替换为$\lambda \ge 0$。一个程序可以通过求解一个线性方程组来计算$q$。

::: algorithm alg:ldual-dual-value (对偶函数通过内层最小化) {lean="none: the routine solves a linear system in floating point, and Mathlib has no specification for its output"}
输入：正定矩阵$Q$，$c$、$A$、$b$和价格$\lambda \ge 0$。
1. 解 $Q x = -(c + A^{\mathsf T} \lambda)$
2. $q \leftarrow \frac12 \langle x, Qx \rangle + \langle c, x \rangle + \langle \lambda, Ax - b \rangle$
3. 返回 $q$，以及 $Ax - b$，函数 $q$ 在 $\lambda$ 处的梯度
:::

第三步是正确的，因为$\nabla_x \mathcal{L} = 0$在$x(\lambda)$。因此链式法则给出$\nabla q(\lambda) = Ax(\lambda) - b$，即$\mathcal{L}$在$\lambda$中的导数。借助梯度，程序在`examples/C4/dual/`中通过步骤$\lambda \leftarrow \max(\lambda + s (Ax - b), 0)$上升$q$。对于三角形最接近$(2, 1)$的@exr:kkt-triangle的点，记为$Q = I$和$c = -(2, 1)$，步骤$s = \frac13$在$10^{-8}$范围内使$q(\lambda)$趋近于$f(x^*) = -\frac32$，经过$200$步后。此外，$\lambda$趋向于第3章中的乘子$(0, 0, 1)$。

```go file=examples/C4/dual/dual.go region=dual-value
r := make([]float64, len(p.C)) // r = −(c + Aᵀλ)
for k := range r {
    r[k] = -p.C[k]
}
for i, a := range p.A {
    addScaled(r, -lam[i], a)
}
x = f.Solve(r) // step 1: Qx = −(c + Aᵀλ)
q = 0.5*dot(x, matVec(p.Q, x)) + dot(p.C, x)
grad = make([]float64, len(p.A))
for i, a := range p.A {
    grad[i] = dot(a, x) - p.B[i] // g_i(x(λ)), the partial derivative of q in λ_i
    q += lam[i] * grad[i]
}
```

*双向划分。* 第四个问题是非凸的。设$W$为对称$n \times n$矩阵，最小化$\langle x, Wx \rangle$，满足对所有$i$成立的$x_i^2 = 1$。一个可行解$x$的元素为$\pm 1$，因此它将$\{ 1, \dots, n \}$划分为两部分，而$\langle x, Wx \rangle = \sum_{i, j} W_{ij} x_i x_j$统计$W_{ij}$中位于同一部分内的项并赋予符号$+$，跨部分的项则赋予符号$-$。可行解共有$2^n$个，目前尚无已知方法能对所有$W$快速找到最优解。不过，对偶函数依然简单：
$$ \mathcal{L}(x, \nu) = \langle x, Wx \rangle + \sum_i \nu_i (x_i^2 - 1) = \langle x, (W + \operatorname{diag} \nu) x \rangle - \sum_i \nu_i . $$
二次型有下界，当且仅当其矩阵半正定；此时二次型的下确界为$0$。所以
$$ q(\nu) = \begin{cases} -\sum_i \nu_i & \text{if } W + \operatorname{diag} \nu \text{ is positive semidefinite,} \\ -\infty & \text{otherwise.} \end{cases} $$ {#eq:ldual-partition-dual}

::: proposition prop:ldual-partition-bound (划分问题的特征值界) {lean="none: the eigenvalue bound on the quadratic form needs spectral theory of symmetric matrices in a form that is long to use"}
设$\lambda_{\min}$为$W$的最小特征值。这里$\lambda_{\min}$以及$W$的特征值$\lambda_k$都不是乘子。则对所有$x \in \{ -1, 1 \}^n$有$\langle x, Wx \rangle \ge n \lambda_{\min}$，且在$\nu = -\lambda_{\min} (1, \dots, 1)$处有$q(\nu) = n \lambda_{\min}$。
:::

::: proof
对这个$\nu$，矩阵$W + \operatorname{diag} \nu = W - \lambda_{\min} I$的特征值为$\lambda_k - \lambda_{\min} \ge 0$，所以由@eq:ldual-partition-dual得$q(\nu) = n \lambda_{\min}$。这个不等式也可由瑞利定理得到：由@thm:rayleigh得$\langle x, Wx \rangle \ge \lambda_{\min} \lVert x \rVert^2 = n \lambda_{\min}$，因为$\lVert x \rVert^2 = n$。
:::

## 通过共轭的对偶函数

当约束是线性时，对偶函数实际上是$f$的共轭函数。回顾@def:cvxf-conjugate：$f^*(y) = \sup_x ( \langle y, x \rangle - f(x) )$。

::: proposition prop:ldual-conjugate-form (对偶函数通过共轭函数)
对于“最小化$f(x)$，满足$Ax \le b$和$Cx = d$”，
$$ q(\lambda, \nu) = -f^*(-A^{\mathsf T} \lambda - C^{\mathsf T} \nu) - \langle b, \lambda \rangle - \langle d, \nu \rangle . $$
:::

::: proof
合并$x$中的各项：
$$ q(\lambda, \nu) = \inf_x \big( f(x) + \langle A^{\mathsf T} \lambda + C^{\mathsf T} \nu, x \rangle \big) - \langle b, \lambda \rangle - \langle d, \nu \rangle , $$
又有$\inf_x ( f(x) - \langle y, x \rangle ) = -f^*(y)$，其中$y = -A^{\mathsf T} \lambda - C^{\mathsf T} \nu$。
:::

::: lean prop:ldual-conjugate-form
:::

可见，共轭函数的公式表就是对偶函数的公式表。对于“最小化$\lVert x \rVert$，满足$Ax = b$”，无论采用哪种范数，该范数的共轭是@sec:cvxf-conjugate的对偶范数$\lVert \cdot \rVert_*$的单位球的指示函数。当$\lVert A^{\mathsf T} \nu \rVert_* \le 1$时，对偶函数为$q(\nu) = -\langle b, \nu \rangle$，否则为$-\infty$。如果把$\nu$换成$-\nu$，对偶问题就是“最大化$\langle b, \nu \rangle$，满足$\lVert A^{\mathsf T} \nu \rVert_* \le 1$”。

::: check chk:ldual-function
求“最小化$x^2$，满足$2 - x \le 0$”的对偶函数。它在何处取最大值？最大值是多少？
:::
