---
title: 过一点的直线
---

## 平面截面

::: definition def:cubs-surface (三次曲面)
**三次曲面**是$S = V(F) \subset \mathbb{P}^3$这样的簇，其中$F \ne 0$是四个变量的$3$次形式。如果$F$是光滑形式，即$F$和它的四个偏导数在$\mathbb{P}^3$中没有公共零点，那么它就是*光滑三次曲面*。
:::

::: lean def:cubs-surface
:::

由@prop:tspc-smooth-form，此时簇$S$是光滑的，维数为$2$，且$I(S) = (F)$。因此，$S$上点$p = [a]$处的切平面$\mathbb{T}_pS$的方程为$\sum_j \frac{\partial F}{\partial x_j}(a) \, x_j = 0$。平面$x^3 = 0$表明，条件应当要求【F】为光滑形式，而不只是要求簇光滑。

要找出$S$上的直线，我们用平面截$S$。设$H$是一个平面。我们选取坐标$x, y, z, w$，使得$H$为$w = 0$。那么$F_H(x, y, z) = F(x, y, z, 0)$是$0$，或是$H = \mathbb{P}^2$上的$3$次形式，而$S \cap H$是它的零点集。我们称$F_H$为$S$被$H$截得的*截线*。

::: proposition prop:cubs-plane-sections (平面截面) {lean="none: Mathlib has no smooth cubic surfaces with their tangent planes and no factorization of plane cubics, so the plane sections have no statement there"}
设$S = V(F)$为一个光滑的三次曲面，$H$为一个平面。

1. $F_H \ne 0$，且$F_H$没有多重因子。
2. $S \cap H$是一条不可约的三次曲线，或是一条不可约的圆锥曲线与一条直线，或三条不同的直线的并集。
3. 点$p \in S \cap H$是$F_H$的奇点，当且仅当$H = \mathbb{T}_pS$。
4. $S$是不可约的。
:::

::: proof
*第一部分.* 我们有 $F = wQ + F_H(x, y, z)$，其中 $Q$ 是关于 $x, y, z, w$ 的 $2$ 次形式。假设 $F_H = g^2h$，其中 $g \ne 0$ 和 $h$ 是关于 $x, y, z$ 的一次形式。这涵盖了所有与命题相矛盾的情况，也包括 $F_H = 0$ 和 $h = 0$。集合 $w = g = 0$ 是一条直线。因此它有一个点 $p$，满足 $Q(p) = 0$（@prop:pvar-line-hypersurface）。乘积 $wQ$ 和 $g^2h$ 的所有导数都是含有因子 $w$、$g$ 或 $Q$ 的项之和。所以 $F$ 及其导数在 $p$ 处均为 $0$。这是矛盾的。

*第二部分* 随即得证。$F_H$的因式次数分别为$3$，或为$2$和$1$，或为$1$、$1$和$1$，并且它们彼此不成比例。

*第三部分.* 点$p$是$F_H$上的奇点，当且仅当$F$关于$x$、$y$、$z$的导数在$p$处均为$0$。这意味着$\mathbb{T}_pS$的方程是$w$的倍数。

*第四部分.* 若$S$可约，则$F$有真因式，且其中有一个是一次因式。这个一次因式所对应的平面截线为$0$，与第一部分矛盾。
:::

## 至多三条直线

::: proposition prop:cubs-three-lines (过一点的直线) {lean="none: Mathlib has no tangent planes of a cubic surface with the lines through a point, so this statement is not there"}
设$p$是光滑三次曲面$S = V(F)$上的一个点。

1. 经过$p$且位于$S$内的所有直线都位于切平面$H = \mathbb{T}_pS$内。
2. 至多有三条。
3. 恰好有三条，当且仅当$p$是$F_H$的重数为$3$的点。此时$S \cap H$是这三条直线的并集。
:::

::: proof
设 $p = [a]$。若过 $p$ 和 $[v]$ 的直线位于 $S$ 内，则对所有 $t$ 都有 $F(a + tv) = 0$。该多项式中 $t$ 的系数为 $\sum_j \frac{\partial F}{\partial x_j}(a) \, v_j$。因此 $[v] \in \mathbb{T}_pS$，这就是第一部分。于是这些直线都包含于 $S \cap H$ 中，每条直线都给出 $F_H \ne 0$ 的一个一次因式。所以至多有三个。@exr:cubs-three-lines 要求的是第三部分。
:::

所有情形均会发生（@fig:cubs-point）。$S$的大多数点都不在$S$的任何一条线上，因为我们将看到$S$仅有有限条直线。

::: figure fig:cubs-point {fig=g7-cubs-point width=0.95}
用切平面截光滑三次曲面，所截得的曲线，其中切点是曲面上一、二或三条直线上的点$p$。当有一条直线时，该平面中还有一条过$p$的二次曲线。当有两条直线时，该平面中的第三条直线不经过$p$。
:::

过同一点的三条直线是例外情况，发生这种情况的点有专门的名称。

::: definition def:cubs-eckardt (埃卡特点)
光滑三次曲面$S$上的点$p$称为$S$的**埃卡特点**，如果$S$有三条直线经过$p$。
:::

::: lean def:cubs-eckardt
:::

::: example ex:cubs-eckardt-fermat (费马曲面的埃卡特点)
设$\operatorname{char} k \ne 3$，并设$S$为费马曲面@eq:cubs-fermat。在满足$\omega^3 = 1$的$p = [1 : -\omega : 0 : 0]$处，导数为$3$、$3\omega^2$、$0$、$0$。因此切平面为$x + \omega^2y = 0$。在这个平面内，$x^3 = -y^3$，截线为$z^3 + w^3$。它是三个一次因式的乘积，这些因式在$p$处都等于$0$。所以$p$是埃卡特点，这些直线为$x + \omega^2y = z + \omega'w = 0$。变量共有$6$对，立方根有$3$个。因此该曲面至少有$18$个埃卡特点。@sec:cubs-real表明：当特征不为$2$时没有其他埃卡特点；特征为$2$时情况不同。
:::

::: check chk:cubs-points
1. 曲面$xyz = w^3$包含点$p = [0 : 0 : 1 : 0]$。$p$是光滑点吗？曲面上的哪些直线经过$p$？
2. 光滑三次曲面被平面$H$所截，截线由三条不共点的直线组成。在$S$上的哪些点处，$H$是切平面？
3. 为何光滑三次曲面上的无穷多个点不可能有相同的切平面？
:::
