---
title: 关联簇
---

## 两个投影

在$\mathbb{P}^3$中，与给定曲线相交的所有直线构成的集合有多大？我们可以先选曲线上的一个点（一个参数），再选经过它的一条直线（两个参数）。但这样数的是“点 *以及* 直线”的配对。一条与曲线交于两点的直线会被数两次。

我们来研究这些点对本身。首先考虑一个点及其过该点的直线的组合：
$$ I = \{ (x, L) \in \mathbb{P}^3 \times \mathrm{Gr}(2, 4) : x \in L \} . $$
它有两个投影（@fig:grsm-incidence）。映射到点$x$上方的纤维是经过$\Pi_x$的所有直线构成的平面（经过$x$）；映射到直线$L$上方的纤维就是这条直线本身。两种计数方式给出相同的维数：$3 + 2 = 5$和$4 + 1 = 5$。

::: figure fig:grsm-incidence {fig=g7-grsm-incidence width=0.85}
空间中点与直线的关联簇及其两个投影。每个数字表示一个维数。两侧都满足：上面的维数等于下面的维数加上纤维的维数。
:::

**关联簇**是若干代数簇乘积中的闭子集，它的点是处于给定相对位置的对象对。相对位置的例子有“$x$位于$W$中”和“$W$位于$X$中”。一个投影的纤维往往容易理解，另一个投影则回答所问的问题。所用的工具是第一个投影的@thm:vdim-irreducible和第二个投影的@thm:vdim-fibres，如@ex:vdim-incidence所示。

对于$d \ge 1$，设$S_d$为$S = k[x_0, \dots, x_{n - 1}]$中次数为$d$的齐次形式的空间。设$\mathbb{P}^{n - 1}$中次数为$d$的超曲面由射影空间$\mathbb{P}(S_d)$中维数为$\binom{n - 1 + d}{d} - 1$的点$[F]$给出。我们允许所有非零齐次形式，也包括具有重因式的形式。

::: proposition prop:grsm-incidence (两个关联簇) {lean="none: Mathlib has no products of Grassmannians with projective spaces as varieties and no theorem on the dimension of fibres, so these incidence varieties have no statement there"}
设 $0 < r < n$ 和 $d \ge 1$。

1. 集合$\{ (x, W) \in \mathbb{P}^{n - 1} \times \mathrm{Gr}(r, n) : x \in W \}$是闭的且不可约的，维数为$r(n - r) + r - 1$。
2. 集合$\{ (W, [F]) \in \mathrm{Gr}(r, n) \times \mathbb{P}(S_d) : F = 0 \text{ on } W \}$是闭的且不可约的，维数为
$$ r(n - r) + \dim \mathbb{P}(S_d) - \binom{r - 1 + d}{d} . $$ {#eq:grsm-incidence-dim}
:::

::: proof
我们证明第1部分。第2部分是@exr:grsm-incidence。

设$x = [w]$，并设$\omega$为$W$的一组基的楔积。则$w \in W$当且仅当$w \wedge \omega = 0$（@cor:wedge-span）。$w \wedge \omega$的坐标关于$w$的坐标和$p_I(W)$分别是双齐次的，次数为$(1, 1)$。因此该集合是闭集（@prop:mrat-product）。它是一个射影簇。

现在投影到$\mathrm{Gr}(r, n)$。过$W$的纤维是$\mathbb{P}^{n - 1}$中的线性子空间$\mathbb{P}(W)$。它不可约，维数为$r - 1$，且从不为空。由@prop:grsm-charts可知，簇$\mathrm{Gr}(r, n)$不可约，维数为$r(n - r)$。因此@thm:vdim-irreducible证明了结论。
:::

在第2部分中，数$\binom{r - 1 + d}{d}$是条件的个数：这是$W$上次数为$d$的齐次形式空间的维数。对于一条直线，有$d + 1$个条件。

## 与簇相交的直线

::: proposition prop:grsm-meeting (与簇相交的直线) {lean="none: Mathlib has no Grassmannian as a variety and no theorem on the dimension of fibres, so the variety of lines that meet X has no statement there"}
设$X \subsetneq \mathbb{P}^{n - 1}$为不可约射影簇，维数为$m$，且满足$n \ge 3$。与$X$相交的直线的集合是$\mathrm{Gr}(2, n)$中的闭的不可约子集，维数为$m + n - 2$。
:::

::: proof
设$I_X$为满足$x \in X \cap L$的数对$(x, L)$的集合。由@prop:grsm-incidence的第1部分可知，它是一个射影簇。过$X$中一点$x = [w]$的纤维是过$x$的所有直线的集合。这些直线对应于$[w \wedge v]$中的点，它们在普吕克空间中构成一个线性子空间，维数为$n - 2$。因此由@thm:vdim-irreducible可知，$I_X$不可约，维数为$m + n - 2$。

所讨论的集合是$I_X$在$\mathrm{Gr}(2, n)$中的像$Z$。因此它是闭集（@cor:mrat-image），且不可约。为求其维数，取一点$q \notin X$、一点$x \in X$，以及过$q$和$x$的直线$L$。集合$X \cap L$是$L$的闭子集。它不是$L$，且非空，因此是有限的。于是$I_X \to Z$在$L$处的纤维的维数为$0$。由@thm:vdim-fibres的第1部分可知，$0 \ge \dim I_X - \dim Z$。由于$\dim Z \le \dim I_X$，这两个维数相等。
:::

对于$\mathbb{P}^3$中的点，得到平面$\Pi_x$，其维数为$2$。对于$\mathbb{P}^3$中的直线，得到维数$3$，这与@sec:grsm-klein的超平面截面的情形一致。对于曲线，维数也是$3$。@exr:grsm-chow表明有一个方程，其次数等于一般平面与曲线的交点数。所有直线都与$\mathbb{P}^3$中的曲面相交：维数为$2 + 2 = 4$。

## 旗

$\mathbb{P}^3$中一条直线上的一个点称为一个*旗*。在 A2 中，旗在每个维数上都有一个子空间，我们称之为*完全旗*。这里，旗是指具有给定维数的子空间链。

::: definition def:grsm-flag (旗簇)
设$0 < r_1 < r_2 < \dots < r_m < n$。**旗簇**$\mathrm{Fl}(r_1, \dots, r_m; n)$是如下子空间链的集合：
$$ W_1 \subset W_2 \subset \dots \subset W_m \subset k^n , \qquad \dim W_i = r_i , $$
它作为$\mathrm{Gr}(r_1, n) \times \dots \times \mathrm{Gr}(r_m, n)$的子集。
:::

::: lean def:grsm-flag
:::

该集合是闭的，因此它是一个射影簇。为说明这一点，设$\omega$为$W_2$的一组基的楔积。条件$W_1 \subset W_2$说的是，对$W_1$的基向量$w$，有$w \wedge \omega = 0$。在$\mathrm{Gr}(r_1, n)$的一个坐标卡$G_I$上，这些向量是@prop:grsm-charts的矩阵$X$的各行。因此，该条件由坐标卡坐标和$\omega$中的多项式给出，且关于$\omega$是线性的。由@prop:mrat-product可知，在每个坐标卡上这都是闭集。这些坐标卡构成一个开覆盖，因此该条件是闭的。其他各步的条件同理。

::: example ex:grsm-flags (一个点、一条直线和一个平面)
@fig:grsm-incidence的关联簇$I$是$\mathrm{Fl}(1, 2; 4)$。所有全旗构成的簇$\mathrm{Fl}(1, 2, 3; 4)$定义在$\mathbb{P}^3$中，它通过点映射到$\mathbb{P}^3$。过这个点的直线构成一个$\mathbb{P}^2$，包含给定直线的平面构成一个$\mathbb{P}^1$。因此维数为$3 + 2 + 1 = 6$。
:::

@exr:grsm-full-flags讨论$k^n$中的完全旗。

::: check chk:grsm-incidence
1. 设$\mathbb{P}^3$中一点$x$和一个平面$h$满足$x \in h$，这些数对$(x, h)$构成的簇的维数是多少？用两种投影分别计算。
2. 在$\mathbb{P}^3$中，一个次数为$d$的曲面包含给定平面需要满足多少个条件？与次数为$d - 1$的齐次形式空间的维数进行比较。
3. 设$C$和$C'$是$\mathbb{P}^3$中的两条不相交的曲线。你预计与这两条曲线都相交的直线集合的维数是多少？证明当两条曲线为异面直线时的情形。
:::
