---
title: 近端算子
---

带有步长$t$的梯度下降法从$v$移动到$v - t \nabla f(v)$，到达模型$f(v) + \langle \nabla f(v), x - v \rangle + \frac{1}{2t} \lVert x - v \rVert^2$的最小化点。近端算子保持$f$在其切平面处不动。在本节中，$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$是恰当的、凸的且闭合的：其定义域非空，其上图是一个闭集（@sec:cvxf-conjugate）。值$+\infty$使$f$承载一个约束。

## 定义

::: definition def:prox-operator (近端算子)
设$f$为恰当、凸且闭的，且设$\lambda > 0$。函数$\lambda f$的**近端算子**是映射
$$ \operatorname{prox}_{\lambda f}(v) = \operatorname*{argmin}_{x \in \mathbb{R}^n} \Big( f(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2 \Big) , \qquad v \in \mathbb{R}^n . $$ {#eq:prox-operator}
:::

::: lean def:prox-operator
:::

点$\operatorname{prox}_{\lambda f}(v)$要兼顾两点：让$f$小，同时让$v$离它近。$\lambda$决定这两个要求各占多少分量。当$\lambda \to 0$时，点趋向于$v$；当$\lambda$增大时，点向$f$的极小点移动。这个名字来自 J. Moreau [@moreau1965]：他把这个点称为$v$的近端点。这个映射也叫近端映射，当$\lambda = 1$时，我们记作$\operatorname{prox}_f$。

::: proposition prop:prox-well-defined (近邻算子是良好定义的。) {lean="none: the existence of the minimizer needs an affine lower bound for a closed convex function, which Mathlib gives only when its domain is closed"}
设$f$为恰当的、凸的且闭合的，且设$\lambda > 0$。对每一个$v \in \mathbb{R}^n$，函数$h(x) = f(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2$有且仅有一个最小化点。
:::

::: proof
以下是一个仿射函数$f$。共轭$f^*$永远不会取值$-\infty$，因为$f$是凸的。若$f^* = +\infty$处处成立，则$f^{**} = -\infty$，这与$f^{**} = f$（@thm:cvxf-biconjugate）矛盾。因此存在一个$y$，使得$f^*(y) < \infty$，且@eq:cvxf-fenchel-young给出对所有$x$成立的$f(x) \ge \langle y, x \rangle - f^*(y)$。

*存在性。* 然后 $h(x) \ge \langle y, x \rangle - f^*(y) + \frac{1}{2\lambda} \lVert x - v \rVert^2$，且右边趋近于 $+\infty$ 当 $\lVert x \rVert \to \infty$ 趋近于某值时。取一点 $x_0$ 满足 $h(x_0) < \infty$。集合 $S = \{ x : h(x) \le h(x_0) \}$ 非空且有界，因此 $m = \inf h$ 为有限值。选取一点 $x_j \in S$ 满足 $h(x_j) \to m$。在 $S$ 上，值 $f(x_j)$ 介于仿射界与 $h(x_0)$ 之间，因此存在一个子列满足 $x_j \to \bar x$ 且 $f(x_j) \to \varphi$。点 $(x_j, f(x_j))$ 位于闭集 $\operatorname{epi} f$ 内，所以 $(\bar x, \varphi)$ 也在其中，且 $f(\bar x) \le \varphi$。故得 $h(\bar x) \le \varphi + \frac{1}{2\lambda} \lVert \bar x - v \rVert^2 = \lim h(x_j) = m$。

唯一性。对于任意点$p$和$q$，
$$ \Big\lVert \frac{p + q}{2} - v \Big\rVert^2 = \frac12 \lVert p - v \rVert^2 + \frac12 \lVert q - v \rVert^2 - \frac14 \lVert p - q \rVert^2 . $$
如果$p \ne q$同时最小化$h$，则由于$f$的凸性，得到$h(\frac{p + q}{2}) < \frac12 h(p) + \frac12 h(q) = m$，这是不可能的。
:::

## 亚梯度条件

一个点$p$是$v$的近端点，当且仅当在$p$处二次项的梯度被$f$的一个次梯度所平衡。

::: proposition prop:prox-characterization (亚梯度条件)
设$f$为恰当、凸且闭合，且设$\lambda > 0$。则$p = \operatorname{prox}_{\lambda f}(v)$当且仅当
$$ \frac{v - p}{\lambda} \in \partial f(p) . $$ {#eq:prox-characterization}
:::

::: proof
写出$g = (v - p)/\lambda$和$h$，格式如@prop:prox-well-defined。展开关于$p$的平方项：
$$ \frac{1}{2\lambda} \lVert x - v \rVert^2 = \frac{1}{2\lambda} \lVert p - v \rVert^2 - \langle g, x - p \rangle + \frac{1}{2\lambda} \lVert x - p \rVert^2 . $$
若$g \in \partial f(p)$，则$f(x) \ge f(p) + \langle g, x - p \rangle$。把两式相加，得$h(x) \ge h(p) + \frac{1}{2\lambda} \lVert x - p \rVert^2 \ge h(p)$。

反之，设$p$使$h$取到最小，于是$p \in \operatorname{dom} f$。固定$x$和$s \in (0, 1)$，并令$x_s = p + s(x - p)$。由凸性得$f(x_s) \le f(p) + s (f(x) - f(p))$，再由$h(x_s) \ge h(p)$结合展开式得$f(x_s) - f(p) \ge s \langle g, x - p \rangle - \frac{s^2}{2\lambda} \lVert x - p \rVert^2$。所以$f(x) - f(p) \ge \langle g, x - p \rangle - \frac{s}{2\lambda} \lVert x - p \rVert^2$。令$s \to 0$，则$g$是$p$处的次梯度。
:::

::: lean prop:prox-characterization
:::

::: proposition prop:prox-fixed-points (不动点)
设$f$是恰当的、凸的且闭的，并设$\lambda > 0$。点$x$满足$x = \operatorname{prox}_{\lambda f}(x)$，当且仅当$x$使$f$取到最小。
:::

::: proof
由@prop:prox-characterization取$v = p = x$，点$x$是不动点，当且仅当$0 \in \partial f(x)$。根据次梯度的定义，这表示对所有$y$，都有$f(y) \ge f(x)$。
:::

::: lean prop:prox-fixed-points
:::

重复这个映射，得到 B. Martinet [@martinet1970] 和 R. Rockafellar [@rockafellar1976] 的邻近点法$x_{k+1} = \operatorname{prox}_{\lambda f}(x_k)$。一般说来，每一步都与原问题一样难，因此@sec:prox-gradient只把算子用于函数中算子易于计算的那一部分。

例如，设$f(x) = \max(-x, 2x)$在$\mathbb{R}$上，其中$\partial f(0) = [-1, 2]$，且$\lambda = \frac12$。在$v = 2$处，取候选点$p = 1$，得$(v - p)/\lambda = 2 = f'(1)$，因此$\operatorname{prox}_{\lambda f}(2) = 1$。在$v = \frac12$处，取候选点$p = 0$，得$(v - p)/\lambda = 1 \in [-1, 2]$，因此$\operatorname{prox}_{\lambda f}(\frac12) = 0$。每个$v \in [-\frac12, 1]$都被映到拐点$0$。@fig:prox-operator画出了这两个最小化过程。

::: figure fig:prox-operator {fig=c4-prox-operator width=1}
$f(x) = \max(-x, 2x)$在$\lambda = \frac12$时的邻近算子。每幅图都画出$f$（实线）、二次函数$(x - v)^2/(2\lambda)$（虚线）及二者之和，并标出其最小点$p$。(a) 当$v = 2$时，和函数在$p = 1$处取到最小值，此处$f$光滑，斜率为$2 = (v - p)/\lambda$。(b) 当$v = \frac12$时，最小值在拐点$p = 0$处取到，且$(v - p)/\lambda = 1$落在$\partial f(0) = [-1, 2]$内。
:::

## 例子

*集合的指示函数。* 设$C$为非空闭凸集，$\iota_C$为其指示函数（@def:cvxf-indicator）。

::: proposition prop:prox-indicator-projection (指示函数的近邻算子)
对每个$\lambda > 0$，$\operatorname{prox}_{\lambda \iota_C} = P_C$就是向$C$的投影。
:::

::: proof
函数$\iota_C(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2$在$C$之外取值为$+\infty$，在$C$上取值为$\frac{1}{2\lambda} \lVert x - v \rVert^2$。因此其最小化点是$C$中离$v$最近的点；由@thm:cvxs-projection知，该点为$P_C(v)$。
:::

::: lean prop:prox-indicator-projection
:::

所以，邻近算子将投影从集合推广到函数。条件@eq:prox-characterization变为$v - p \in \partial \iota_C(p)$，即$C$在$p$处的法锥，其为@eq:cvxs-obtuse。

*绝对值。* $\lambda \lvert x \rvert$的邻近算子把$v$向$0$收缩$\lambda$，并在$0$处停住。

::: definition def:prox-soft-thresholding (软阈值化)
设 $\lambda > 0$。**软阈值化**在 $\lambda$处是映射 $S_\lambda \colon \mathbb{R} \to \mathbb{R}$，其中
$$ S_\lambda(v) = \operatorname{sign}(v) \max(\lvert v \rvert - \lambda, 0) = \begin{cases} v - \lambda , & v > \lambda , \\ 0 , & \lvert v \rvert \le \lambda , \\ v + \lambda , & v < -\lambda . \end{cases} $$ {#eq:prox-soft}
对于一个向量，$S_\lambda$作用于每个分量。
:::

::: lean def:prox-soft-thresholding
:::

::: proposition prop:prox-soft-thresholding (1-范数的邻近算子)
对$\lambda > 0$，有$\operatorname{prox}_{\lambda \lvert \cdot \rvert} = S_\lambda$在$\mathbb{R}$上，且$\operatorname{prox}_{\lambda \lVert \cdot \rVert_1} = S_\lambda$在$\mathbb{R}^n$上，逐分量成立。
:::

::: proof
令$p = S_\lambda(v)$，用@eq:prox-characterization检验：当$p \ne 0$时取$\partial \lvert \cdot \rvert (p) = \{ \operatorname{sign} p \}$，当$p = 0$时取$[-1, 1]$。若$v > \lambda$，则$p = v - \lambda > 0$，且$(v - p)/\lambda = 1$。若$\lvert v \rvert \le \lambda$，则$p = 0$，且$(v - p)/\lambda = v/\lambda \in [-1, 1]$。若$v < -\lambda$，则$(v - p)/\lambda = -1$。1-范数是各分量之和，所以$\mathbb{R}^n$的结论可由下面的@prop:prox-separable得出。
:::

::: lean prop:prox-soft-thresholding
:::

所以$\operatorname{prox}_{\lvert \cdot \rvert}(3) = 2$，$\operatorname{prox}_{\lvert \cdot \rvert}(0.5) = 0$。区间$[-\lambda, \lambda]$被映到$0$，开头的例子中出现的精确零就来自这里。@fig:prox-soft把$S_1$与硬阈值化作对比。`examples/C4/proximal/`中的函数`Soft`是

```go file=examples/C4/proximal/proximal.go region=soft
switch {
case v > lam:
    return v - lam
case v < -lam:
    return v + lam
}
return 0
```

::: figure fig:prox-soft {fig=c4-prox-soft width=1}
(a) 软阈值化$S_1$，即$\lvert x \rvert$的邻近算子。它在$[-1, 1]$上取值为$0$，在外面与对角线（点线）平行，且$S_1(3) = 2$，$S_1(-2) = -1$。它连续，且$\lvert S_1(v) - S_1(w) \rvert \le \lvert v - w \rvert$。(b) 硬阈值化$H_1$：当$\lvert v \rvert > 1$时保留$v$，否则把它置为$0$。它在$v = \pm 1$处跳跃$1$，因此它不是任何凸函数的邻近算子。
:::

*二次函数。* 设$f(x) = \frac12 x^{\mathsf T} A x + b^{\mathsf T} x$，其中$A$是半正定的对称矩阵。则$\partial f(p) = \{ Ap + b \}$，且@eq:prox-characterization可写成$v - p = \lambda (Ap + b)$，所以
$$ \operatorname{prox}_{\lambda f}(v) = (I + \lambda A)^{-1} (v - \lambda b) . $$ {#eq:prox-quadratic}
当$f = \frac12 \lVert x \rVert^2$时，这就是$v/(1 + \lambda)$：按一个因子收缩；而软阈值化是收缩固定的量。对$I + \lambda A$做一次 Cholesky 分解，就能用于所有$\lambda$相同的步。

*可分离的和。* 把$x = (x_1, \dots, x_m)$按块写成$x_i \in \mathbb{R}^{n_i}$。

::: proposition prop:prox-separable (可分离的和)
设$f(x) = \sum_{i=1}^m f_i(x_i)$，其中每个$f_i$在$\mathbb{R}^{n_i}$上都是恰当的、凸的且闭的。则$\operatorname{prox}_{\lambda f}(v)$的各块为$\operatorname{prox}_{\lambda f_i}(v_i)$。
:::

::: proof
要最小化的函数是$\sum_i \big( f_i(x_i) + \frac{1}{2\lambda} \lVert x_i - v_i \rVert^2 \big)$，它是若干项之和，每一项只依赖一个块。只要分别最小化每一项，就使整体最小。
:::

::: lean prop:prox-separable
:::

一般的和不可分离，例如$\lVert x \rVert_1 + \iota_C(x)$。这类和的邻近算子通常不是两个算子的复合。@sec:prox-admm说明如何处理这类和。

::: check chk:prox-operator
设$f(x) = \max(-x, 2x)$，$\lambda = \frac12$。计算$\operatorname{prox}_{\lambda f}(-2)$，并用@eq:prox-characterization检验它。然后计算向量$(1.5, -0.2, -4)$的$\operatorname{prox}_{\lambda f}$：对$f = \lVert x \rVert_1$取$\lambda = 1$，并对同一个向量对$f = \frac12 \lVert x \rVert^2$取$\lambda = 1$。
:::
