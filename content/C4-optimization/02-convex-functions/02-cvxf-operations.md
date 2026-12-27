---
title: 保持凸性的运算
---

直接对每个新函数检验@eq:cvxf-convex效率很低。如同在@sec:cvxs-sets中关于凸集的情况一样，通过保持凸性的运算将简单函数组合成凸函数会更快。本节中所有函数的取值都在$\mathbb{R} \cup \{ +\infty \}$内。

## 求和、缩放与仿射映射

::: proposition prop:cvxf-operations (和与仿射代换)
1. 若$f_1, \dots, f_k$都是凸函数，且$w_1, \dots, w_k \ge 0$，则$w_1 f_1 + \dots + w_k f_k$是凸函数。
2. 若$f \colon \mathbb{R}^m \to \mathbb{R} \cup \{ +\infty \}$是凸函数，$A$是$m \times n$矩阵，且$b \in \mathbb{R}^m$，则$g(x) = f(Ax + b)$在$\mathbb{R}^n$上是凸函数。
:::

::: proof
1. 将$f_i$的不等式@eq:cvxf-convex乘以$w_i \ge 0$后相加。
2. 映射$x \mapsto Ax + b$将$(1 - t) x + t y$映射到$(1 - t)(Ax + b) + t (Ay + b)$。因此$g((1 - t) x + t y) = f((1 - t)(Ax + b) + t(Ay + b)) \le (1 - t) g(x) + t g(y)$。
:::

::: lean prop:cvxf-operations
:::

所以$\lVert Ax - b \rVert$、$\lVert Ax - b \rVert^2 + \lambda \lVert x \rVert^2$结合$\lambda \ge 0$和$\operatorname{lse}(Ax + b)$是凸函数。第二个函数是带有统计岭惩罚的最小二乘函数，其结果在@sec:cvxf-strong-smooth中返回。

## 最大值与上确界

::: proposition prop:cvxf-supremum (凸函数的上确界是凸函数。) {lean="none: Lean has only real valued functions whose supremum is finite at each point of a convex set, not the case with the value +infinity"}
设对集合$I$中的每个$i$，$f_i$都是凸函数，则$f(x) = \sup_{i \in I} f_i(x)$是凸函数。
:::

::: proof
$f$的次图是各个次图的交集：$f(x) \le s$当且仅当$f_i(x) \le s$对每个$i$成立。凸集的交集仍是凸集，因此@prop:cvxf-epigraph-convex适用。
:::

因此，仿射函数的上确界是凸函数。@fig:cvxf-max-affine展示了$\mathbb{R}$上五个仿射函数的情形。第1章给出了逆命题：由@prop:cvxs-intersection-halfspaces可知，闭凸集是包含它的所有半空间的交集，而@sec:cvxf-conjugate将这一结论应用于上图。

::: figure fig:cvxf-max-affine {fig=c4-cvxf-max-affine width=0.8}
五个仿射函数$-2x - 3$、$-x - 1$、$\frac12$、$x - 1$和$2x - 4$的最大值是凸的分段线性函数。其图像在$(-2, 1)$、$(-\frac32, \frac12)$、$(\frac32, \frac12)$和$(3, 2)$处有拐点，这些点是起作用的函数段发生改变的位置。斜率$-2$、$-1$、$0$、$1$、$2$从左到右依次增大。
:::

两个难以用导数处理的上确界：

1. 对称矩阵的最大特征值。根据A2中@thm:man-courant-fischer的柯朗-费舍尔定理，$\lambda_{\max}(X) = \max_{\lVert v \rVert = 1} v^{\mathsf T} X v$。对每个固定的$v$，映射$X \mapsto v^{\mathsf T} X v$在$\mathbb{S}^n$上是线性的。因此$\lambda_{\max}$在$\mathbb{S}^n$上是凸的。
2. 一个集合的支撑函数$S$、$\sigma_S(y) = \sup_{x \in S} \langle y, x \rangle$是凸的，它是$y$的线性函数的上确界。

## 部分最小化

凸函数的最小值通常不是凸的：$\min(x^2, (x - 2)^2)$有两个谷底。但对一组变量取下确界后，联合凸函数仍是凸的。

::: proposition prop:cvxf-partial-min (部分最小化)
设$f(x, y)$在$\mathbb{R}^n \times \mathbb{R}^m$上是凸函数，且$g(x) = \inf_y f(x, y)$。若$g(x) > -\infty$对所有$x$成立，则$g$是凸函数。
:::

::: proof
设$x_1, x_2 \in \operatorname{dom} g$，设$0 \le t \le 1$且设$\varepsilon > 0$。选取$y_1, y_2$满足$f(x_i, y_i) \le g(x_i) + \varepsilon$。则
$$ \begin{aligned} g((1 - t) x_1 + t x_2) &\le f((1 - t)(x_1, y_1) + t (x_2, y_2)) \\ &\le (1 - t) f(x_1, y_1) + t f(x_2, y_2) \\ &\le (1 - t) g(x_1) + t g(x_2) + \varepsilon . \end{aligned} $$
由于$\varepsilon > 0$是任意的，因此$g$满足@eq:cvxf-convex。若$x_1$或$x_2$不在$\operatorname{dom} g$中，不等式显然成立。
:::

::: lean prop:cvxf-partial-min
:::

到非空凸集$C$的距离是一个例子。函数$f(x, y) = \lVert x - y \rVert + \iota_C(y)$是联合凸的，它对$y$的下确界是$d(x, C) = \inf_{y \in C} \lVert x - y \rVert$。因此$d(\cdot, C)$是凸的。当$C$为闭集时，下确界在@thm:cvxs-projection的投影$P_C(x)$处取到。

## 透视函数

::: proposition prop:cvxf-perspective (凸函数的透视函数) {lean="none: Lean has only a real valued convex function on the whole space, not a function with the value +infinity"}
设$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$为凸函数。则其透视函数$g(x, s) = s f(x / s)$（$s > 0$）在$\mathbb{R}^n \times (0, \infty)$上是凸函数。
:::

::: proof
设$(x, s)$和$(y, r)$满足$s, r > 0$，设$0 \le t \le 1$，并令$\sigma = (1 - t) s + t r > 0$。权重$\alpha = (1 - t) s / \sigma$和$\beta = t r / \sigma$非负且和为1，且$((1 - t) x + t y) / \sigma = \alpha (x / s) + \beta (y / r)$。因此
$$ g((1 - t)(x, s) + t (y, r)) = \sigma f(\alpha (x / s) + \beta (y / r)) \le \sigma \alpha f(x / s) + \sigma \beta f(y / r) = (1 - t) g(x, s) + t g(y, r) . $$
:::

$f(x) = x^{\mathsf T} x$的透视函数是$x^{\mathsf T} x / s$，它在$s > 0$上是凸函数。$-\log x$的透视函数是$s \log (s / x)$，即相对熵。相对熵在变量$(x, s)$上是凸的。

## 复合

凸函数的复合不一定是凸函数：$e^{-x}$是凸函数，但$e^{-(x^2)}$不是。这条规则需要关于单调性的条件。

::: proposition prop:cvxf-composition (复合规则)
设$g \colon \mathbb{R}^n \to \mathbb{R}$和$h \colon \mathbb{R} \to \mathbb{R}$，并设$f = h \circ g$。

1. 如果$g$是凸函数，且$h$是凸函数且非减，那么$f$是凸函数。
2. 如果$g$是凹函数，且$h$是凸函数且非增，那么$f$是凸函数。
:::

::: proof
1. 由$g$的凸性可知，$g((1 - t) x + t y) \le (1 - t) g(x) + t g(y)$。由于$h$是非减且凸的，
$$ h(g((1 - t) x + t y)) \le h((1 - t) g(x) + t g(y)) \le (1 - t) h(g(x)) + t h(g(y)) . $$
2. 这里$g((1 - t) x + t y) \ge (1 - t) g(x) + t g(y)$，且$h$是不增的，因此第1部分的第一个不等式再次成立。
:::

::: lean prop:cvxf-composition
:::

$e^{g(x)}$ 对于凸的 $g$ 是凸的，而 $1 / g(x)$ 在凹的 $g$ 为正的区域是凸的，因为 $1/u$ 在 $u > 0$ 上是凸且递减的。同样的证明适用于多个变量的 $h$，当它在每个变量上非递减，且其 $g_i$ 在每个变量上是凸且非递增，且其 $g_i$ 是凹时成立。对于 $h = \operatorname{lse}$，它表明 $\log \sum_i e^{g_i(x)}$ 对于凸的 $g_i$ 是凸的。

::: check chk:cvxf-operations
运用本节的规则，证明$f(x) = \max(\lVert x \rVert, \, 1 - x_1) + (x_1 + x_2)^2$在$\mathbb{R}^2$上是凸函数。
:::
