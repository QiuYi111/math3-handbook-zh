---
title: 曲面上的线
---

## 计数条件

$\mathbb{P}^3$中的一个平面包含一个由直线构成的$\mathbb{P}^2$。二次曲面$x_0x_3 = x_1x_2$包含两族直线，每族有一个参数（@ex:mrat-quadric）。次数更高的曲面会怎样？

设$F \ne 0$是$x_0, x_1, x_2, x_3$中次数为$d \ge 1$的齐次形式，并设$X = V(F) \subset \mathbb{P}^3$。直线$L$位于$X$中，当且仅当$F$在$L$上的限制为$0$。这个限制是关于两个变量、次数为$d$的齐次形式，有$d + 1$个系数。因此，我们对$L$的四个参数有$d + 1$个条件。我们期望一个维数为$3 - d$的族：次数为$3$的曲面应该有有限条直线，而次数为$4$的曲面应该没有直线。

这是一个猜测。**曲面上的直线簇**$X = V(F)$是满足$L \subset X$的直线$L \in \mathrm{Gr}(2, 4)$的集合$\mathcal{L}(X)$。它是关联簇的一个投影的纤维，
$$ J = \{ (L, [F]) \in \mathrm{Gr}(2, 4) \times \mathbb{P}(S_d) : F = 0 \text{ on } L \} \ \to \ \mathbb{P}(S_d) $$ {#eq:grsm-lines-incidence}
这个关联簇来自@prop:grsm-incidence，因此它是$\mathrm{Gr}(2, 4)$的闭子集。这里$S = k[x_0, x_1, x_2, x_3]$。

::: example ex:grsm-three-lines (含三条直线的三次曲面)
用$x, y, z, w$表示$\mathbb{P}^3$的坐标，设$X$为曲面$xyz = w^3$。在平面$w = 0$中，方程变为$xyz = 0$。因此$X$包含三条直线$x = w = 0$、$y = w = 0$和$z = w = 0$（@fig:grsm-three-lines）。没有其他直线。

为说明这一点，设$L \subset X$为一条不在平面$w = 0$中的直线。在$L$上，四个坐标是线性形式$x, y, z, w \in k[s, t]$，且$w \ne 0$。在$k[s, t]$中有$xyz = w^3$。线性形式$w$不可约，且$k[s, t]$具有唯一分解。因此$x$、$y$和$z$都是$w$的常数倍。但这样一来，在$w$的零点处四个坐标都为$0$，这对$\mathbb{P}^3$中的点是不可能的。该证明在任何特征下都成立。
:::

::: figure fig:grsm-three-lines {fig=g7-grsm-three-lines width=0.62}
曲面$xyz = w^3$的三条直线是平面$w = 0$中一个三角形的三条边。这个平面外的直线不在曲面上。
:::

## 每个三次曲面都包含一条直线

::: theorem thm:grsm-lines-surfaces (曲面上的线) {lean="none: Mathlib has no incidence variety of lines and surfaces and no theorem on the dimension of fibres, so the lines on surfaces have no statement there"}
设$S_d$为$k$上四个变量的次数为$d$的齐次形式空间。

1. 每个次数为$3$的形式$F \ne 0$对应的曲面$V(F) \subset \mathbb{P}^3$都包含一条直线。
2. $\mathbb{P}(S_3)$中存在一个非空开子集，使得其中每个$[F]$对应的曲面$V(F)$只包含有限条直线。
3. 对于$d \ge 4$，存在$\mathbb{P}(S_d)$的一个非空开子集，使得其中每一个$[F]$对应的曲面$V(F)$都不含直线。
:::

::: proof
设$N = \dim \mathbb{P}(S_d)$。由@prop:grsm-incidence，取$r = 2$和$n = 4$，可知@eq:grsm-lines-incidence中的簇$J$是射影且不可约的，并且
$$ \dim J = 4 + N - (d + 1) = N + 3 - d . $$
设$\pi : J \to \mathbb{P}(S_d)$为投影。其像$\pi(J)$是所有满足$V(F)$包含一条直线的$[F]$的集合。它是闭的（@cor:mrat-image）。它不可约，因为$J$不可约，且$\dim \pi(J) \le \dim J$（@thm:vdim-fibres）。

*次数至少为4。* 现在$\dim \pi(J) \le N + 3 - d < N$。因此$\pi(J) \ne \mathbb{P}(S_d)$，而$\pi(J)$的补集是第3部分中的开集。

*次数为3。* 现在$\dim J = N$。由@ex:grsm-three-lines可知，$\pi$在点$[xyz - w^3]$处的纤维恰好有三个点，所以其维数为$0$。将@thm:vdim-fibres的第1部分应用于$J \to \pi(J)$，该纤维的每个分支的维数至少为$\dim J - \dim \pi(J)$。因此$\dim \pi(J) \ge \dim J = N$。不可约簇$\mathbb{P}(S_3)$中维数为$N$的闭子集就是整个空间。所以$\pi$是满射，这就是第1部分。由@thm:vdim-fibres的第2部分可知，存在一个非空开集，其上的纤维都具有纯维数$N - N = 0$。这些纤维是有限集。
:::

光滑三次曲面上的直线条数总是相同的。第11章证明了这一点并求出了这个数，其证明从第1部分中的一条直线出发。

::: pitfall pit:grsm-special (“一般”并不表示“每一个”。)
第3部分讨论的是某个开集中的点，而不是所有次数为$d \ge 4$的曲面。曲面$x^d + w^d = y^d + z^d$包含直线$x = y$，因为对每个$d$都有$w = z$。一个平面与任意一个次数为$d - 1$的曲面的并是一个次数为$d$、含有无穷多条直线的曲面。
:::

在其他域上，第1部分可能不成立。@exr:grsm-f2-cubic要求给出一个定义在$\mathbb{F}_2$上的光滑三次曲面，它不含系数在$\mathbb{F}_2$中的直线。

## 其他次数和维数

对于$d = 1$，这些直线构成的集合是克莱因二次曲面中的一个平面$\Pi_h$。对于$d = 2$，每个曲面都包含一条直线（@exr:grsm-quadric-line）。对于光滑的二次曲面，这些直线在克莱因二次曲面中构成两条圆锥曲线（@exr:grsm-quadric-conics）。

::: example ex:grsm-expected (超曲面上的直线)
在$\mathbb{P}^{n - 1}$中，直线有$2(n - 2)$个参数，一个次数为$d$的超曲面给出$d + 1$个条件。因此，其直线族的预期维数是
$$ 2(n - 2) - (d + 1) . $$ {#eq:grsm-expected}
如果这个数是负数，第3部分的证明表明，次数为$d$的一般超曲面不包含直线。这个数在$\mathbb{P}^3$中的三次曲面上为$0$，在$\mathbb{P}^4$中次数为$5$的超曲面上为0，更一般地，在$\mathbb{P}^{n - 1}$中次数为$2n - 5$的超曲面上也为0。在这些情形下，可以问直线有多少条。对于$\mathbb{P}^4$中次数为$5$的超曲面，答案是$2875$（@exr:grsm-quintic）。
:::

::: check chk:grsm-lines
1. 第一部分的证明在$d = 4$时为何失效？
2. 表面$xyz = w^3$有有限多条直线。这是否说明一个在其附近的表面$V(F)$，在包含$xyz - w^3$的某个非空开集内有$F$，也有有限多条直线？使用@cor:vdim-semicontinuous。
3. $\mathbb{P}^4$中次数为$3$的超曲面上的直线族，其预期维数是多少？
:::
