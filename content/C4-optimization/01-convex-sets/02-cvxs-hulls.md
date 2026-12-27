---
title: 凸包与卡拉泰奥多里定理
---

每个集合$S \subseteq \mathbb{R}^n$都含于某个凸集中，例如含于$\mathbb{R}^n$本身。由@prop:cvxs-operations可知，所有包含$S$的凸集的交集仍是凸集，并且是其中最小的。

::: definition def:cvxs-convex-hull (凸包)
集合$S \subseteq \mathbb{R}^n$的**凸包**$\operatorname{conv} S$是所有包含$S$的凸集的交集。
:::

::: lean def:cvxs-convex-hull
:::

::: proposition prop:cvxs-hull-combinations (凸包是凸组合的集合)
对于每一个$S \subseteq \mathbb{R}^n$，$\operatorname{conv} S$是$S$中有限多个点的凸组合构成的集合。
:::

::: proof
设$T$为$S$中有限多个点的凸组合构成的集合。每个包含$S$的凸集都包含$T$，由@lem:cvxs-combinations可知，故$T \subseteq \operatorname{conv} S$。反之，$T$包含$S$，且$T$是凸集：设$x = \sum_i \lambda_i x_i$和$y = \sum_j \mu_j y_j$在$T$和$0 \le t \le 1$中。则
$$ (1 - t) x + t y = \sum_i (1 - t) \lambda_i x_i + \sum_j t \mu_j y_j , $$
且权重$(1 - t) \lambda_i$和$t \mu_j$非负，其和为$(1 - t) + t = 1$。所以$T$是交集中的集合之一，且$\operatorname{conv} S \subseteq T$。
:::

::: lean prop:cvxs-hull-combinations
:::

平面上有限个不共线的点的凸包是一个凸多边形，其每个顶点都是这些点之一。@fig:cvxs-hull-caratheodory展示了十二个点及其凸包。

::: figure fig:cvxs-hull-caratheodory {fig=c4-cvxs-hull-caratheodory width=0.8}
平面上的十二个点及其凸包，这是一个六边形，顶点为$(-1, 2)$、$(0, 0)$、$(3, \frac12)$、$(4, 2)$、$(3, 4)$和$(1, \frac72)$。凸包上的点$p = (2, 2)$是其中三个点的凸组合，取$\frac14 (0, 0) + \frac{5}{12} (4, 2) + \frac13 (1, \frac72)$，这正符合@thm:cvxs-caratheodory在平面中的结论。
:::

A. 兰兰的方法用$O(m \log m)$次运算求出平面中$m$个点的凸包[@andrew1979]。它先按坐标给这些点排序，再从左到右扫描一遍得到边界的下部，反方向再扫描一遍得到上部。每次扫描都保留一条折线，使每一步都向左转。程序包`convex`中的函数`Hull2D`实现了这个方法，测试`TestHull2D`在七个点上检验它，其中一点在凸包内部，一点在边上。

## 卡拉斯奥多里定理

hull 的一个点是十二个点的凸组合，而 @fig:cvxs-hull-caratheodory 表明其中只需三个点即可。在 $\mathbb{R}^n$ 中，这个数字是 $n + 1$。

::: theorem thm:cvxs-caratheodory (卡拉斯奥多里定理)
设$S \subseteq \mathbb{R}^n$。$\operatorname{conv} S$中的每一个点都是$S$中至多$n + 1$个点的凸组合。
:::

::: proof
设 $x \in \operatorname{conv} S$。由 @prop:cvxs-hull-combinations知，$x = \sum_{i=1}^k \lambda_i x_i$与$x_i \in S$，$\lambda_i \ge 0$及$\sum_i \lambda_i = 1$。选取$k$最小的组合。则所有$\lambda_i > 0$，因为权重为0的点可以去掉。假设$k \ge n + 2$。向量$k - 1 \ge n + 1$组$x_2 - x_1, \dots, x_k - x_1$来自$\mathbb{R}^n$是线性相关的，因此存在不全为0的$\mu_2, \dots, \mu_k$，满足$\sum_{i \ge 2} \mu_i (x_i - x_1) = 0$。令$\mu_1 = -\sum_{i \ge 2} \mu_i$。则
$$ \sum_{i=1}^k \mu_i x_i = 0 \qquad \text{and} \qquad \sum_{i=1}^k \mu_i = 0 , $$
并非所有的$\mu_i$都为0。由于$\mu_i$相加等于0，其中至少有一个是正数。设
$$ t = \min \Big\{ \frac{\lambda_i}{\mu_i} : \mu_i > 0 \Big\} > 0 , $$
在$i = j$处达到。于是对每个$i$，都有$\lambda_i - t \mu_i \ge 0$：当$\mu_i \le 0$时成立，因为$t > 0$；当$\mu_i > 0$时成立，因为$t$的选取。此外$\lambda_j - t \mu_j = 0$、$\sum_i (\lambda_i - t \mu_i) = 1$和$\sum_i (\lambda_i - t \mu_i) x_i = x - t \cdot 0 = x$。所以$x$是$k - 1$个点$x_i$的凸组合，其中$i \ne j$，这与$k$的选取矛盾。因此$k \le n + 1$。
:::

::: lean thm:cvxs-caratheodory
:::

这是**卡拉斯奥多里定理**[@caratheodory1907]。界 $n + 1$ 是最优的：$n + 1$ 个点的重心需要全部$0, e_1, \dots, e_n$个点，因为任意$n$个点的凸包都位于一个不含该重心的超平面内。证明本身也是一个算法。每一步求解一个关于$\mu$的线性方程组，并去掉一个点。

这个定理立刻就有应用。闭集的凸包不一定闭。设$S$是$\mathbb{R}^2$中点$(0, 0)$与直线$y = 1$的并集。那么$\operatorname{conv} S$是带点$(0, 0)$的区域$0 < y \le 1$，它不闭：其中包含点$(1, \frac1k)$，但它们的极限点$(1, 0)$不在其中。对于紧集这种情况不会发生。

::: proposition prop:cvxs-hull-compact (紧集的凸包是紧的)
如果$K \subseteq \mathbb{R}^n$是紧致的，则$\operatorname{conv} K$是紧致的。
:::

::: proof
由@thm:heine-borel可知，只需证明$\operatorname{conv} K$有界且闭。若$\lVert x \rVert \le R$对所有$x \in K$成立，则$\lVert \sum_i \lambda_i x_i \rVert \le \sum_i \lambda_i R = R$，因此凸包有界。设$z_k \in \operatorname{conv} K$收敛于$z$。由@thm:cvxs-caratheodory知，$z_k = \sum_{i=1}^{n+1} \lambda_{k,i} x_{k,i}$满足$(\lambda_{k,1}, \dots, \lambda_{k,n+1}) \in \Delta_{n+1}$和$x_{k,i} \in K$，其中当所需点数少于$n + 1$时，补上权重为0的点。点列$(\lambda_{k,1}, \dots, \lambda_{k,n+1}, x_{k,1}, \dots, x_{k,n+1})$有界，故由@thm:bolzano-weierstrass-rn可知存在收敛的子列。该极限点的权重属于闭集$\Delta_{n+1}$，其点属于闭集$K$。沿该子列，$z_k$趋于极限点的凸组合，因此$z$即为此组合，且位于$\operatorname{conv} K$中。
:::

::: lean prop:cvxs-hull-compact
:::

特别地，有限个点的凸包是紧的，因此是闭的且有界的。

## 仿射包络与相对内部

$\mathbb{R}^2$中的线段没有内部点：线段上任一点周围的圆盘都有一部分在线段之外。但线段有内部点和端点，$\mathbb{R}^3$中的三角形也是如此。要谈论这些点，我们在包含该集合的最小平面内度量内部。一个和$\sum_i \lambda_i x_i$满足$\sum_i \lambda_i = 1$，且对$\lambda_i$的符号无限制，称为仿射组合。

::: definition def:cvxs-affine-hull (仿射包)
**仿射包络** $\operatorname{aff} S$ 是集合 $S \subseteq \mathbb{R}^n$ 中有限多个点的所有仿射组合构成的集合 $S$。
:::

::: lean def:cvxs-affine-hull
:::

两点不同时，它们的仿射包络是连接这两点的直线；三点不共线时，它们的仿射包络是经过这三点的平面。若$x_0 \in S$，则$\operatorname{aff} S = x_0 + V$，其中$V$是由向量$x - x_0$张成的子空间，且满足$x \in S$：确实当$\sum_i \lambda_i = 1$时，有$\sum_i \lambda_i x_i = x_0 + \sum_i \lambda_i (x_i - x_0)$。因此，仿射包络是某个子空间的平移，且是闭集。凸集$C$的维数等于该子空间$V$的维数。

::: definition def:cvxs-relative-interior (相对内部)
凸集 $C \subseteq \mathbb{R}^n$ 的**相对内部**是
$$ \operatorname{ri} C = \{ x \in C : B(x, r) \cap \operatorname{aff} C \subseteq C \text{ for some } r > 0 \} . $$
:::

::: lean def:cvxs-relative-interior
:::

从$(0, 0)$到$(1, 0)$在$\mathbb{R}^2$中的内部是空集，仿射包是$x$轴，相对内部是不含两个端点的线段。当$\operatorname{aff} C = \mathbb{R}^n$时，相对内部就是内部。

每一个非空凸集$C$都有其相对内部的一个点。设$d$为它的维数，选取$d + 1$个点$x_0, \dots, x_d$属于$C$，使得向量$x_i - x_0$张成$V$。点$x_0 + \sum_{i \ge 1} \lambda_i (x_i - x_0)$满足$\lambda_i > 0$和$\sum_{i \ge 1} \lambda_i < 1$构成$\operatorname{aff} C$的一个开子集，且该子集位于$C$内。重心$(x_0 + \dots + x_d)/(d + 1)$，其所有权重均为$\lambda_i = 1/(d + 1)$，位于该子集中，因此是$\operatorname{ri} C$的一个点。段原理@lem:cvxs-segment在将“内部”替换为“相对内部”的情况下成立，其证明在$\operatorname{aff} C$内相同。

::: check chk:cvxs-hulls
1. 求出四个点 $(0, 0)$、$(2, 0)$、$(0, 2)$ 和 $(1, 1)$ 的凸包，并将 $(\frac12, \frac12)$ 表示为其中三个点的凸组合。
2. 在 $\mathbb{R}^3$ 中，顶点为 $e_1$、$e_2$ 和 $e_3$ 的三角形的仿射包络和相对内部是什么？
:::
