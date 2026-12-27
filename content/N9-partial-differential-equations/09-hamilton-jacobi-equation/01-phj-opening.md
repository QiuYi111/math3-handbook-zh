---
title: 波前
---

设$K \subset \mathbb{R}^n$为非空闭集。从$K$出发、以速度$1$传播的火，经过距离之后到达$x$，这段距离是
$$ d_K(x) = \min_{y \in K} |x - y| , $$ {#eq:phj-distance}
从$x$到$K$的距离。最小值存在，因为仅$K$中位于以$x$为中心的闭球内的点是重要的。该函数满足什么方程？

::: proposition prop:phj-distance (距离的方程) {lean="none: this library has only that the distance is Lipschitz, not that its gradient has length `1`"}
函数$d_K$是常数为$1$的利普希茨函数。若$x \notin K$，且$d_K$在$x$处可微，则$|\nabla d_K(x)| = 1$。此时恰有一点$y \in K$距$x$最近，且$\nabla d_K(x) = \frac{x - y}{|x - y|}$。
:::

::: proof
利普希茨界为 @prop:ms-distance-to-set-lipschitz。它在可微点处给出 $|\nabla d_K(x)| \le 1$。

设$y$为最近点，$r = |x - y| = d_K(x) > 0$，$e = \frac{x - y}{r}$。对$0 < h < r$，点$x - he$到$y$的距离为$r - h$，因此$d_K(x - he) \le r - h$。故有$d_K(x) - d_K(x - he) \ge h$，两边分别除以$h$并令$h \to 0$，得到$\nabla d_K(x) \cdot e \ge 1$。由柯西-施瓦茨不等式，$|\nabla d_K(x)| \ge 1$，故$1$。该不等式取等号，得到$\nabla d_K(x) = e$。因此梯度决定了$y = x - re$。
:::

::: definition def:phj-eikonal (程函方程)
设$c$是定义在开集$U \subseteq \mathbb{R}^n$上的正连续函数。方程
$$ |\nabla u(x)| = \frac{1}{c(x)} $$ {#eq:phj-eikonal}
称为速度为$c$的**程函方程**。
:::

::: lean def:phj-eikonal
:::

这个名字源自希腊语中“图像”一词，因为该方程描述光学中光的前沿。光前沿沿其法线方向以速度$c(x)$传播，在时刻在位置$x$处，光前沿在该处的值为$u(x)$。根据前面的命题，若$x \notin K$有两个最近点，则$d_K$在该点不可微。

::: example ex:phj-disc (在一个圆内)
设$K$为单位圆。则$d_K(x) = \big| 1 - |x| \big|$。在闭圆盘外部，它是$|x| - 1$，是光滑的。在内部它是$1 - |x|$，在圆心有角点，因为圆上每一点都是（圆心的）最近点。没有其他选择能避免这个角点。设$u$在开圆盘内属于$C^1$类，在闭圆盘上连续，且在圆周上等于$0$。则$u$在圆盘内部某点取得最大值或最小值（@thm:extreme-value-rn）。在该点$\nabla u = 0$，所以$|\nabla u| = 1$不成立。
:::

因此，圆盘内$|\nabla u| = 1$的边值问题没有$C^1$解。如果只要求方程几乎处处成立，则解太多。

::: example ex:phj-zigzag (解太多)
考虑$|u'| = 1$在$(-1, 1)$上，满足$u(\pm 1) = 0$。到边界的距离是$1 - |x|$。但任何斜率为$1$或$-1$，且起点和终点均为$0$的锯齿函数都满足该方程，拐角处除外。距离函数只有一个向上的拐角。其他每条锯齿函数都有一个向下的拐角。
:::

本章提出两个问题：何处存在光滑解，其范围如何？如何用折点继续该解，又是什么决定了正确的延续方式？

::: check chk:phj-opening
1. 设$K = \{(1, 0), (-1, 0)\}$在平面上。$d_K$在何处不可导？
2. 一个前沿以速度$c = 2$运动，从直线$x_2 = 0$出发。求$x_2 > 0$中的$u$，并验证@eq:phj-eikonal。
:::
