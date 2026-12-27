---
title: 诺特基本定理
---

## 曲线何时属于理想

设$F$和$G$为没有公共分量的两条曲线。每个形式$AF + BG$在其公共点处为零。哪些形式$H$可以这样表示？仅要求$H$在公共点处为零并不够：例如$F = y$和$G = x^2 - yz$时，形式$x$在公共点处为零，但$x \notin (F, G)$。条件必须考虑重数。下述结果就是**诺特基本定理**。

::: theorem thm:bzt-noether (马克斯·诺特) {lean="none: Mathlib has no local conditions of Max Noether with the local rings at the common points of two curves, so this theorem has no statement there"}
设$F, G \in k[x, y, z]$是次数为$d, e \ge 1$且无公因式的形式，$H$是次数为$h$的非零形式。允许有重因式，特征任意。下列条件等价。

1. $H = AF + BG$，其中$A$和$B$都是$0$或形式，次数分别为$h - d$和$h - e$。
2. 在$F$和$G$的每个公共点$p$处，有$H/L^h \in (F, G)_p$，其中$L$是满足$L(p) \ne 0$的线性形式。
:::

在第 2 条中，这意味着：$H$在包含$p$的仿射部分中的去齐次化属于局部环$\mathcal{O}_p$的理想$(f, g)$。若$h < d$，则$A = 0$；若$h < e$，则$B = 0$。

::: proof
若条件 1 成立，除以$L^h$即得条件 2。

设条件 2 成立。与@thm:bzt-bezout的证明一样，选取坐标使没有公共点在$z = 0$上。则@eq:bzt-product成立。由条件 2，$H(x, y, 1)$在右边每个因子中的类都是$0$。所以$H(x, y, 1) = af + bg$，其中$a, b \in k[x, y]$；再乘以$z$的幂，得到$z^rH \in (F, G)$。由@lem:bzt-graded的第 2 部分，$H \in (F, G)$，所以$H = A'F + B'G$，其中$A', B' \in S$。设$A$和$B$分别是$A'$和$B'$中次数为$h - d$和$h - e$的部分。则$H = AF + BG$，因为$H$是次数为$h$的形式。
:::

若每个公共点在$F$上都是光滑的，则条件是数之间的不等式。曲线$G$在这些点处可能是奇点。

::: corollary cor:bzt-noether-smooth (光滑点处的诺特定理) {lean="none: Mathlib has no Max Noether theorem and no local rings of plane curves at smooth points, so this corollary has no statement there"}
设$F, G$是次数为$d, e \ge 1$且无公因式的形式，且$F$和$G$的每个公共点都是$F$的光滑点。设$H$是次数为$h$的非零形式，满足
$$ i_p(F, H) \ge i_p(F, G) \quad \text{at every common point } p \text{ of } F \text{ and } G . $$
则$H = AF + BG$，其中$A$和$B$都是$0$或形式，次数分别为$h - d$和$h - e$。
:::

这里允许$i_p(F, H) = \infty$：当$F$中经过$p$的分支整除$H$时就会出现这种情况。

::: proof
设$p$是公共点。与@prop:bzt-order的证明一样，环$V = \mathcal{O}_p/(F)_p$是离散赋值环，其中$(F)_p$是由$F/L^d$生成的理想。在$V$中，$G/L^e$的阶为$i_p(F, G)$，$H/L^h$的阶为$i_p(F, H)$或无穷。因此在$V$中，$H/L^h$的类是$G/L^e$的类的倍数。由此得$H/L^h \in (F, G)_p$，于是@thm:bzt-noether适用。
:::

若$F$是光滑曲线，则对任意$G$，公共点处的条件都成立。

## 第九点

在@ex:pcrv-grid中，通过网格中九个点的三次曲线构成一个束，尽管我们预料只有一个三次曲线。下述结论是**三次曲线的凯莱-巴查拉赫定理**。

::: theorem thm:bzt-cayley-bacharach (凯莱与巴查拉赫) {lean="none: Mathlib has no Bezout's theorem and no Max Noether theorem, which the theorem of Cayley and Bacharach needs"}
设$F$和$G$是恰好在九个不同点$p_1, \dots, p_9$相交的三次曲线。则通过$p_1, \dots, p_8$的每个三次曲线$H$都可写成$H = aF + bG$，其中$a, b \in k$。特别地，它经过$p_9$。
:::

三次曲线可能有奇点或可约，特征任意。两个有公共因式的三次曲线有无穷多个公共点，因此$F$和$G$没有公共点。

::: proof
由@thm:bzt-bezout可知，九个数$i_{p_i}(F, G)$之和为$9$，因此每个数均为$1$。则$\mathcal{O}_{p_i}/(F, G)_{p_i}$的维数为$1$，且$(F, G)_{p_i}$是$\mathcal{O}_{p_i}$的最大理想。因此，一个形式只要在九个点上都为零，就满足@thm:bzt-noether的条件2。

设$\ell_1 = 0$和$\ell_2 = 0$为过$p_9$的两条不同直线。四次曲线$\ell_1H$和$\ell_2H$在九个点上均为零。由@thm:bzt-noether
$$ \ell_1H = A_1F + B_1G , \qquad \ell_2H = A_2F + B_2G , $$
其中$A_1, A_2, B_1, B_2$是线性形式或$0$。我们将第一个方程乘以$\ell_2$，第二个方程乘以$\ell_1$，然后相减：
$$ (\ell_2A_1 - \ell_1A_2)\,F = (\ell_1B_2 - \ell_2B_1)\,G . $$
立方$G$与$F$没有公因式，因此它整除第一个括号。这个括号的次数为$2$或为$0$。所以它是$0$，第二个括号也是$0$。因此$\ell_1$整除$\ell_2A_1$和$\ell_2B_1$，进而也整除$A_1$和$B_1$。现在将$\ell_1$从第一个方程中约去。
:::

@fig:bzt-nine展示了这种线束中的三个三次曲线。

::: figure fig:bzt-nine {fig=g7-bzt-nine width=0.66}
三个三次曲线构成一个射影束，经过八个点。开放的点是第九个公共点，所有该射影束中的三次曲线都经过此点。此处所有九个点都是实点。对于其他射影束，其中一些点可能是虚点，图像中仅显示部分点。
:::

九个点必须互不相同。否则，一条通过所有公共点中除一个外的三次曲线不一定经过最后一个点，也不一定经过$aF + bG$。设$\operatorname{char} k \ne 2$、$F = y(y^2 - z^2)$和$G = x^2(x - z)$。它们在六个点$[a : b : 1]$处相交，包含$a \in \{0, 1\}$和$b \in \{-1, 0, 1\}$，而包含$a = 0$的点计两次。三次曲线$y(y - z)(x - z)$经过其中所有点，除了$[0 : -1 : 1]$。要修正该命题，必须要求更多的条件，例如@cor:bzt-noether-smooth。高次情形是@exr:bzt-cayley-bacharach。

## 一个圆锥曲线中的六边形

帕斯卡于1640年印行的一个定理是一个特殊情形（@fig:bzt-pascal）。其中两个三次曲线都是直线的乘积。

::: corollary cor:bzt-pascal (帕斯卡定理) {lean="none: Mathlib has no Cayley-Bacharach theorem for cubics, and the lines and points of P^2 in Pascal's configuration are not there either"}
设$Q$为一条光滑圆锥曲线，设$q_1, \dots, q_6$为$Q$上的六个不同的点。设$L_i$为过$q_i$和$q_{i + 1}$且满足$q_7 = q_1$的直线。则三个交点
$$ r_1 = L_1 \cap L_4 , \qquad r_2 = L_2 \cap L_5 , \qquad r_3 = L_3 \cap L_6 $$
它们不同，不在$Q$上，且共线。
:::

::: proof
一条直线最多与二次曲线相交于两个点，因此$L_i$恰好在$Q$处相交于$q_i$和$q_{i + 1}$。特别地，这六条直线互不相同。点$r_i$不在$Q$上，因为例如$\{q_1, q_2\}$和$\{q_4, q_5\}$没有公共元素。若$r_1 = r_2$，则该点将位于$L_1$和$L_2$上，因此它将是$q_2$，即$Q$上的一个点。同样地，$r_1 = r_3$将在$L_3$和$L_4$上，而$r_2 = r_3$将在$L_2$和$L_3$上。

把$F = L_1L_3L_5$和$G = L_2L_4L_6$放在一起。一条$F$和一条$G$相交于一点。九组给出点$q_1, \dots, q_6$和$r_1, r_2, r_3$，共为九个不同的点。设$M$是经过$r_1$和$r_2$以及$H = QM$的直线，这条三次曲线经过八个点，可能除外$r_3$。由@thm:bzt-cayley-bacharach可知它经过$r_3$。由于$r_3$不在$Q$上，故它在$M$上。
:::

::: figure fig:bzt-pascal {fig=g7-bzt-pascal width=0.7}
一个自相交的椭圆内接六边形，其三组对边的交点。对于凸六边形，这些交点位于二次曲线之外，某些点可能在无穷线上。
:::

::: check chk:bzt-noether
1. 两个三次曲线在九个不同的点相交，其中三个点共线，这条直线$L$不是任一三次曲线的组成部分。证明其余六个点共圆锥曲线。（提示：选取通过$L$上第四点的该族三次曲线。）
2. 在证明@cor:bzt-pascal时，我们为何需要$r_i$不在$Q$上？
:::
