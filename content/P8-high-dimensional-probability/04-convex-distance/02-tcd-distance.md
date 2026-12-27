---
title: 凸距离
---

$x$到乘积空间中一个集合$A$的距离是多少？汉明距离计算从$x$到$A$需要改变的坐标数，每改变一个坐标的代价为$1$。现在由对手来确定价格$\alpha_1, \ldots, \alpha_n \ge 0$。他知道$x$和$A$，并想让这一过程的代价变高。然后我们选择$A$中代价最小的点$y$。为了保证价格有界，我们要求$\sum \alpha_i^2 = 1$。

::: definition def:tcd-convex-distance (乘积空间上的凸距离) {lean="none: a new definition of the handbook, not in Mathlib"}
设$x \in S$，并设$A \subseteq S$非空。$x$到$A$的**乘积空间上的凸距离**为
$$ d_T(x, A) = \sup \Big\{ \min_{y \in A} \sum_{i=1}^n \alpha_i \mathbf{1}_{x_i \ne y_i} : \alpha \in \mathbb{R}^n, \ \alpha_i \ge 0, \ \lvert \alpha \rvert = 1 \Big\} . $$ {#eq:tcd-convex-distance}
:::

最小值存在，因为对于固定的$\alpha$，总和只取有限多个值。定义中没有使用$x_i$与$y_i$在$S_i$中的距离。它只询问二者是否相等。

对所有$i$取$\alpha_i = 1/\sqrt n$。此时最小值为$d_H(x, A)/\sqrt n$。为了得到上界，取$y \in A$，其中$d_H(x, y) = d_H(x, A)$。由柯西-施瓦茨不等式，对每个$\alpha$，其和至多为$\sqrt{d_H(x, y)}$。所以
$$ \frac{d_H(x, A)}{\sqrt n} \le d_T(x, A) \le \sqrt{d_H(x, A)} . $$ {#eq:tcd-compare}
由定义还能得到两个事实：距离等于$0$，当且仅当$x \in A$；集合越大，距离越小：若$A \subseteq B$，则$d_T(x, B) \le d_T(x, A)$。

::: example ex:tcd-one-point (一个点组成的集合)
设$A = \{y\}$，其中$y \ne x$。最优价格在$x$与$y$不同的坐标上相等，在其余坐标上为$0$。它们达到了@eq:tcd-compare中的上界，所以$d_T(x, \{y\})^2 = d_H(x, y)$，即不同的坐标数。当$y = x$时，两边都为$0$。
:::

## 离原点最近的点

定义中的上确界看起来很难计算。另一种描述把它变成了一个最小值。差分模式$h(x, y) \in \{0, 1\}^n$的坐标为$\mathbf{1}_{x_i \ne y_i}$，并且
$$ U(x, A) = \{ h(x, y) : y \in A \} , \qquad V(x, A) = \Big\{ \sum_j \lambda_j u_j : u_j \in U(x, A), \ \lambda_j \ge 0, \ \sum_j \lambda_j = 1 \Big\} . $$ {#eq:tcd-patterns}
集合$U(x, A)$至多有$2^n$个点，而$V(x, A)$是它的凸包，即包含它的最小凸集。@fig:tcd-hull给出了两个例子。

::: figure fig:tcd-hull {fig=p8-tcd-hull width=1.0 panels=2}
差分模式（点）、它们的凸包$V$（阴影或粗线），以及从$0$到$V$的最短向量（箭头）。细线是单位正方形和单位立方体的边。左图：$n = 2$，差分模式为$(1, 0)$、$(0, 1)$和$(1, 1)$。最近点是$(\frac12, \frac12)$，凸距离为$0.707$。右图：$n = 3$，差分模式为$(1, 1, 0)$和$(0, 0, 1)$。最近点是$(\frac13, \frac13, \frac23)$，凸距离为$0.816$。
:::

::: proposition prop:tcd-hull (凸包上的最近点) {lean="none: a new tie, planned for this chapter"}
对于$x \in S$和非空的$A \subseteq S$，
$$ d_T(x, A) = \min \{ \lvert v \rvert : v \in V(x, A) \} . $$ {#eq:tcd-hull}
若$v$是到$0$的最近点且$v \ne 0$，则$\alpha = v/\lvert v \rvert$在@eq:tcd-convex-distance中达到上确界。
:::

在$A$上取最小值，与在$U(x, A)$上或在$V(x, A)$上取$\langle \alpha, u \rangle$的最小值相同。柯西-施瓦茨不等式给出了一个方向。对于另一个方向，凸包位于过$v$且垂直于$v$的超平面的远侧。@exr:tcd-hull给出了步骤。

::: example ex:tcd-two-points (一个点和一个包含两个点的集合)
设$x = (1, 1, 1)$，$A = \{(0, 0, 1), (1, 1, 0)\}$。差分为$(1, 1, 0)$和$(0, 0, 1)$，所以$d_H(x, A) = 1$。凸包上的点为$v = (\lambda, \lambda, 1 - \lambda)$，而$\lvert v \rvert^2 = 2\lambda^2 + (1 - \lambda)^2$在$\lambda = \frac13$时取最小值。因此$d_T(x, A) = \sqrt{\frac23} = 0.816$，其中$\alpha = \frac1{\sqrt6} (1, 1, 2)$。
:::

::: example ex:tcd-levels (立方体的层级)
设$S = \{0, 1\}^n$，设$0 \le m < j \le n$，并令$A$为至多含$m$个 1 的点的集合。设$x$含$j$个 1。我们证明
$$ d_T(x, A) = \frac{j - m}{\sqrt j} . $$ {#eq:tcd-levels}
在$x$取1的位置取$\alpha_i = 1/\sqrt j$，其余位置取$0$。每个$y \in A$在这些位置中至少有$j - m$个零，因此$d_T(x, A)$至少是右边。反方向上，把$x$取1的$j - m$个位置改为$0$。对所有选择取平均，所得模式就是$x$取1的位置取$\frac{j-m}j$的向量，其长度是右边。当$m = \frac n2$时，这就是$x$到@eq:tcd-hull-distance中凸集$K$的距离。
:::

::: check chk:tcd-distance
1. 令$x = (0, 0)$在$\{0, 1\}^2$中。分别对$A = \{(1, 0)\}$、$A = \{(1, 1)\}$和$A = \{(1, 0), (0, 1)\}$求$d_T(x, A)$。
2. 设$A = \{ y : y_1 = 0 \} \subseteq \{0, 1\}^n$，且$x_1 = 1$。求$d_T(x, A)$及最优价格。
:::
