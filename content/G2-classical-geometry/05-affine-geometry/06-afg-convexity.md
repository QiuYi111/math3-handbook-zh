---
title: 凸集
---

本节中$\mathcal{A}$是$\mathbb{R}$上的一个仿射空间，维度为$n$，例如$\mathbb{R}^n$。从$P$到$Q$的线段是满足$0 \le t \le 1$的点$(1 - t) P + t Q$的集合。

一个点集$C$是凸集，当且仅当其中任意两点之间的线段都包含在该集合内。所有系数之和为1的仿射组合$\sum_i \lambda_i P_i$称为凸组合$\lambda_i \ge 0$。圆盘、半平面和仿射子空间都是凸集，凸集的交集仍是凸集。

::: proposition prop:afg-convex-combinations (凸集与凸组合)
一个凸集包含其所有点的每一组凸组合。
:::

::: proof
对点的个数$k$作归纳。设$X = \sum_{i=1}^{k} \lambda_i P_i$，其中$\lambda_i \ge 0$且$\lambda_k < 1$，并令$s = 1 - \lambda_k$。则$Y = \sum_{i < k} (\lambda_i / s) P_i$是$k - 1$个点的凸组合，所以$Y \in C$，且$X = sY + (1 - s) P_k$位于从$Y$到$P_k$的线段上。若$\lambda_k = 1$，则$X = P_k$。
:::

::: lean prop:afg-convex-combinations
:::

::: definition def:afg-convex-hull (凸包)
**凸包** $\operatorname{conv} X$是指包含$X$的所有凸集的交集，其中点集为$X$。
:::

::: lean def:afg-convex-hull
:::

由@prop:afg-convex-combinations可知，$\operatorname{conv} X$是$X$中各点的凸组合构成的集合。仿射映射$f$保持凸组合，因此$f(\operatorname{conv} X) = \operatorname{conv} f(X)$。

::: theorem thm:afg-caratheodory (卡拉泰奥多里定理)
$\operatorname{conv} X$的每一个点都是$X$中至多$n + 1$个点的凸组合。
:::

::: lean thm:afg-caratheodory
:::

证明是 @exr:afg-caratheodory。康斯坦丁·卡拉泰奥多里于1907年证明了该定理 [@caratheodory1907]。

## 拉东定理

::: theorem thm:afg-radon (拉东定理)
每组$n + 2$个$\mathcal{A}$点可分成两部分，其凸包相交。
:::

::: proof
在$n$维空间中，$n + 1$个向量$X_i - X_1$（$i \ge 2$）线性相关，所以存在不全为零且和为$0$的权重$c_i$，使$\sum_i c_i X_i = 0$。令$I$为满足$c_i > 0$的$i$组成的集合，令$J$为其余部分。两者都非空，且
$$ s = \sum_{i \in I} c_i = - \sum_{j \in J} c_j > 0 . $$
把$J$中的项移到等式另一边，再除以$s$：
$$ \sum_{i \in I} \frac{c_i}{s} X_i = \sum_{j \in J} \frac{-c_j}{s} X_j . $$
两边都是凸组合。因此，两边各自对应的点同时属于两个凸包。
:::

::: lean thm:afg-radon
:::

定理的分割是一种 [Radon 分割]{.idx}。@fig:afg-radon展示了平面上点的三种分割类型。

::: figure fig:afg-radon {fig=g2-afg-radon}
平面上的拉东划分。(a) 一个点位于其余三个点构成的三角形内。(b) 凸四边形的两条对角线相交。(c) 在凸五边形中，五个点的线性相关关系给出一个与三角形相交的线段。
:::

## 赫利定理

平面上的三个凸集可以两两相交却没有公共点，例如@fig:afg-helly(a) 中的条带。

::: theorem thm:afg-helly (赫利定理)
设$C_1, \dots, C_m$是$\mathcal{A}$中的凸集，且$m \ge n + 1$。若其中每$n + 1$个都有公共点，则全部$m$个都有公共点。
:::

::: proof
对$m$进行归纳。当$m = n + 1$时，结论就是假设。设$m \ge n + 2$，并假设结论对$m - 1$个集合成立。对每个$k$，除$C_k$以外的$m - 1$个集合有一个公共点$X_k$。共有$m \ge n + 2$个点$X_1, \dots, X_m$，所以它们仿射相关。由@thm:afg-radon的证明，索引被分成$I$和$J$两部分，且存在一点$X$同时属于$\operatorname{conv} \{ X_i : i \in I \}$和$\operatorname{conv} \{ X_j : j \in J \}$。

我们证明$X$属于每一个$C_k$。若$k \notin I$，则每个具有$i \in I$的$X_i$属于$C_k$，因为$X_i$属于所有集合，除了可能的$C_i$。由于$C_k$是凸集，它包含$\operatorname{conv} \{ X_i : i \in I \}$，因此$X$。若$k \in I$，则$k \notin J$，同样的论证对$J$成立，可得$X \in C_k$。
:::

::: lean thm:afg-helly
:::

::: figure fig:afg-helly {fig=g2-afg-helly}
平面中的 Helly 定理。(a) 三条带两两相交，但没有点同时位于三条带中。(b) 四张圆盘，其中任意三张都相交，因而四张都相交。
:::

爱德华·赫利于1923年发表了该定理 [@helly1923]；此前，约翰·拉东已于1921年用上述论证证明了它 [@radon1921]。

::: check chk:afg-convexity
1. 集合$\{ (x, y) : xy \ge 1, \ x > 0 \}$是凸集吗？集合$\{ (x, y) : xy \ge 1 \}$呢？
2. 找出点 $(0, 0)$、$(2, 0)$、$(0, 2)$、$(2, 2)$ 的一个拉东分割。
3. 平面上给定四个凸集，其中每三个都有公共点。四个集合是否必有公共点？空间的四个凸集也是如此吗？
:::
