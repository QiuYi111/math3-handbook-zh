---
title: 凸函数及其上图
---

回顾N2的内容，定义在凸集$C \subseteq \mathbb{R}^n$上的函数$f \colon C \to \mathbb{R}$是凸函数当且仅当
$$ f((1 - t) x + t y) \le (1 - t) f(x) + t f(y) \qquad \text{for all } x, y \in C \text{ and } 0 \le t \le 1 $$ {#eq:cvxf-convex}
（@def:convex-function-rn）。图上连接两点的弦位于函数图像上方或与图像重合。函数$f$是凹函数，当且仅当$-f$是凸函数。在一元情况下，这就是 N1 中的凸函数，N1 证明了它的詹森不等式（@prop:jensen-finite）。

## 扩展实数直线上的值

优化问题常有约束：在凸集$C$的点$x$上极小化$f(x)$。把这样的问题写成一个定义在整个$\mathbb{R}^n$上的函数会很有用。为此，我们允许取值为$+\infty$，并规定法则：对实数$a$，$a + \infty = \infty$；对$t > 0$，$t \cdot \infty = \infty$；以及$0 \cdot \infty = 0$。

::: definition def:cvxf-extended (扩展值凸函数)
当 @eq:cvxf-convex 对所有 $x, y \in \mathbb{R}^n$ 成立时，函数 $f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ 是凸函数。其定义域是集合 $\operatorname{dom} f = \{ x : f(x) < \infty \}$。当其定义域非空时，函数称为恰当函数。
:::

::: lean def:cvxf-extended
:::

凸函数的定义域是凸集：如果$f(x)$和$f(y)$是有限的，那么@eq:cvxf-convex的右侧也是有限的。在凸集$C$上定义的凸函数$f$，可以视为在$\mathbb{R}^n$上定义的函数：在$C$之外取值为$+\infty$。最简单的情况是在$C$上取值为 0 的函数。

::: definition def:cvxf-indicator (集合的指示函数)
**集合的指示函数**$C \subseteq \mathbb{R}^n$：当$x \in C$时，$\iota_C(x) = 0$；当$x \notin C$时，$\iota_C(x) = +\infty$。
:::

::: lean def:cvxf-indicator
:::

函数$\iota_C$是凸函数当且仅当$C$是凸函数。在$C$上最小化$f$的问题，等价于在$\mathbb{R}^n$上最小化$f + \iota_C$的问题，且无约束。第10章使用了这种形式。

## 上图

::: definition def:cvxf-epigraph (上图)
$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$的**上图**是集合
$$ \operatorname{epi} f = \{ (x, s) \in \mathbb{R}^n \times \mathbb{R} : f(x) \le s \} . $$
:::

::: lean def:cvxf-epigraph
:::

::: proposition prop:cvxf-epigraph-convex (一个函数是凸函数，当且仅当它的上图是凸集。)
一个函数$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$是凸函数，当且仅当$\operatorname{epi} f$是$\mathbb{R}^{n+1}$的凸子集。
:::

::: proof
设$f$为凸集，且$(x, s)$与$(y, r)$在$\operatorname{epi} f$中。对于$0 \le t \le 1$，
$$ f((1 - t) x + t y) \le (1 - t) f(x) + t f(y) \le (1 - t) s + t r , $$
所以$(1 - t)(x, s) + t (y, r)$在$\operatorname{epi} f$中。反之，设$\operatorname{epi} f$是凸集，设$x, y \in \operatorname{dom} f$，且设$0 \le t \le 1$。点$(x, f(x))$和$(y, f(y))$在$\operatorname{epi} f$中，因此它们的组合$((1 - t) x + t y, (1 - t) f(x) + t f(y))$也在其中。这是@eq:cvxf-convex。若$x$或$y$在$\operatorname{dom} f$和$0 < t < 1$之外，则@eq:cvxf-convex右边为$+\infty$，无需证明；因为$t = 0$或$t = 1$两边相等。
:::

::: lean prop:cvxf-epigraph-convex
:::

@fig:cvxf-epigraph展示了凸函数与非凸函数的上图。通过上图，每一个关于凸集的命题都可推出一个关于凸函数的命题。其中两个命题立即成立。

::: figure fig:cvxf-epigraph {fig=c4-cvxf-epigraph width=0.9}
(a) 凸函数$f(x) = \frac12 x^2 + \frac12$的上镜图是抛物线之上的凸区域。(b)$g(x) = (x^2 - 1)^2$的上镜图在$-1$与$1$之间有一个凹陷：从$(-1, 0)$到$(1, 0)$的线段两端都在其中，但其中点$(0, 0)$在图像下方，因为$g(0) = 1$。
:::

$\mathbb{R}^n$中的詹森不等式可由@lem:cvxs-combinations推出。设$f$为凸函数，设$x_1, \dots, x_k \in \operatorname{dom} f$，且$\lambda_1, \dots, \lambda_k \ge 0$之和为 1。点$(x_i, f(x_i))$都在凸集$\operatorname{epi} f$中，所以它们的凸组合也在其中：
$$ f\Big( \sum_{i=1}^k \lambda_i x_i \Big) \le \sum_{i=1}^k \lambda_i f(x_i) . $$ {#eq:cvxf-jensen}

第二个结论是关于$f$值较小的点的情况。

::: definition def:cvxf-sublevel-set (下水平集)
$f$在水平$\alpha \in \mathbb{R}$处的**下水平集**是$\{ x : f(x) \le \alpha \}$。
:::

::: lean def:cvxf-sublevel-set
:::

若$f$是凸函数且$f(x), f(y) \le \alpha$，则$f((1 - t) x + t y) \le (1 - t) \alpha + t \alpha = \alpha$。因此，凸函数的每个下水平集都是凸集。反之不成立：$f(x) = x^3$在$\mathbb{R}$上具有下水平集$(-\infty, \alpha^{1/3}]$，这些下水平集是凸的，但$f$不是凸函数。@sec:cvxf-quasiconvex研究具有凸下水平集的函数。凸函数$f$的最小值点集合，就是它在水平$\min f$处的下水平集，所以它也是凸集。

## 例子

本书后续章节最常使用的凸函数如下。其证明要么直接验证@eq:cvxf-convex，要么使用@sec:cvxf-first-order的判别法。

1. 一个仿射函数 $f(x) = \langle a, x \rangle + b$ 是凸的且是凹的，@eq:cvxf-convex 中取等号。
2. 每一个范数都是凸的。由三角不等式和齐次性，$\lVert (1 - t) x + t y \rVert \le (1 - t) \lVert x \rVert + t \lVert y \rVert$。
3. 对于矩阵$A$和向量$b$，函数$f(x) = \lVert Ax - b \rVert^2$是凸函数。其海森矩阵$2 A^{\mathsf T} A$是半正定的，因此@prop:ext-convex-hessian成立。这是最小二乘函数。
4. 仿射函数的最大值$f(x) = \max_i \, (\langle a_i, x \rangle + b_i)$是凸的。它的上镜图是半空间$\{ (x, s) : \langle a_i, x \rangle + b_i \le s \}$的交集，是一个多面体。
5. 函数$f(x) = -\log x$在$(0, \infty)$上是凸函数，因为$f''(x) = 1/x^2 > 0$。
6. 负熵$f(x) = \sum_i x_i \log x_i$在$x > 0$上是凸的。其海森矩阵是主对角线元素为$1/x_i > 0$的对角矩阵。借助$0 \log 0 = 0$，它可扩展为在$x \ge 0$上的连续凸函数。
7. 函数$f(X) = -\log \det X$在$\mathbb{S}^n$的正定矩阵上是凸的。只要它在每条直线上的限制是凸的就够了。设$X$正定，设$V \in \mathbb{S}^n$，并设$\mu_1, \dots, \mu_n$是$X^{-1/2} V X^{-1/2}$的特征值，其中A1取正定平方根。那么$-\log \det (X + tV) = -\log \det X - \sum_i \log (1 + t \mu_i)$，即$t$的若干凸函数之和。

## 对数-和-指数

这个函数出现在统计学中，也出现在第九章。

::: definition def:cvxf-log-sum-exp (对数-和-指数)
**对数-和-指数**函数是$\operatorname{lse}(x) = \log (e^{x_1} + \dots + e^{x_n})$，其中$x \in \mathbb{R}^n$。
:::

::: lean def:cvxf-log-sum-exp
:::

设 $m = \max_i x_i$。和 $e^{x_1} + \dots + e^{x_n}$ 介于 $e^m$ 与 $n e^m$ 之间，所以
$$ \max_i x_i \le \operatorname{lse}(x) \le \max_i x_i + \log n . $$ {#eq:cvxf-lse-bounds}
对数-和-指数函数与最大值的差不超过$\log n$，并且是光滑的。程序按$m + \log \sum_i e^{x_i - m}$计算它：每一项$e^{x_i - m}$都不超过1，而且总和不会溢出。

::: proposition prop:cvxf-log-sum-exp (对数-和-指数函数是凸函数)
设向量$p = p(x)$的分量为$p_i = e^{x_i} / \sum_j e^{x_j}$。则$\nabla \operatorname{lse}(x) = p$和$\nabla^2 \operatorname{lse}(x) = \operatorname{diag}(p) - p p^{\mathsf T}$，且该矩阵是半正定的。所以$\operatorname{lse}$是凸的。
:::

::: proof
第一个公式是链式法则，第二个公式由$\partial p_i / \partial x_j = p_i \delta_{ij} - p_i p_j$得出。对于$v \in \mathbb{R}^n$，
$$ v^{\mathsf T} (\operatorname{diag}(p) - p p^{\mathsf T}) v = \sum_i p_i v_i^2 - \Big( \sum_i p_i v_i \Big)^2 \ge 0 , $$
由凸函数$u \mapsto u^2$在权重$p_i > 0$（它们加起来等于1）下的 Jensen 不等式@eq:cvxf-jensen，再由@prop:ext-convex-hessian，可知$\operatorname{lse}$是凸的。
:::

::: lean prop:cvxf-log-sum-exp
:::

向量$p(x)$是$x$的softmax。该证明的二次型是某个随机变量的方差，该随机变量以概率$p_i$取值$v_i$。当且仅当$v$是$(1, \dots, 1)$的倍数时，方差为0：在此线上$\operatorname{lse}(x + t \mathbf{1}) = \operatorname{lse}(x) + t$，因此lse是凸的但不是严格凸的。

::: check chk:cvxf-definition
$f(x, y) = \max(x + y, \, 2x - y, \, 0)$是凸函数吗？求它在水平 0 处的子水平集，并说明它为什么是凸集。
:::
