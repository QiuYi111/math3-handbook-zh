---
title: 用超曲面切割
---

## 一个方程

用平面、次数为$2$的曲面和次数为$3$的曲面切球面$x^2 + y^2 + z^2 = 1$。每次得到的都是曲线（@fig:vdim-cut）。次数改变曲线的形状和条数，但不改变维数。

::: figure fig:vdim-cut {fig=g7-vdim-cut width=0.95}
球面$x^2 + y^2 + z^2 = 1$分别被次数$1$、$2$和$3$的曲面所截：$z = \tfrac{3}{10}$、$z^2 = \tfrac14$和$4z^3 - 3z = \tfrac12(4x^3 - 3x)$。在实图中，平面$z = 2$不与球面相交。在$\mathbb{C}$上，它从球面截出曲线$x^2 + y^2 = -3$。
:::

::: theorem thm:vdim-hypersurface (用超曲面切割）{lean="none: Mathlib 包含克鲁尔主理想定理，但不包含其关于 V(f) 的分支的形式"}) in an irreducible variety with their dimension r - 1"}
1. 设$X$是不可约拟射影簇，维数为$r$，$f \in \mathcal{O}_X(X)$，且$f \ne 0$。那么$V(f) = \{ p \in X : f(p) = 0 \}$的每个分支维数都是$r - 1$。如果$X$是仿射的，则只有当$f$是$k[X]$的单位时，$V(f)$才为空。
2. 设$X \subseteq \mathbb{P}^n$是不可约射影簇，维数为$r$；设$F$是次数至少为$1$的形式，且不在$X$的整体上为零。如果$r \ge 1$，则$X \cap V(F)$非空，且纯维数为$r - 1$。如果$r = 0$，则它为空。
:::

::: proof
*第一部分。* 设$W$是$V(f)$的一个分支，选取与$W$相交的仿射开集$U$。由@eq:vdim-open-chains，$W \cap U$是$V(f) \cap U$的一个分支，且与$W$维数相同。由于$U$在$X$中稠密，函数$f$在$U$上不恒为$0$（@lem:mrat-continuous）。所以设$X = U$为仿射的。分支$W$对应于整环$k[X]$的一个素理想$\mathfrak{p}$，该素理想在$(f)$之上极小。这里$f$既不是$0$，也不是单位。由克鲁尔主理想定理，$\mathfrak{p}$的高度为$1$（A7，@prop:kpit-principal-prime）。又$\operatorname{ht} \mathfrak{p} + \dim k[X]/\mathfrak{p} = \dim k[X]$（A7，@prop:nlst-catenary），所以$\dim W = r - 1$。最后一条是零点定理：如果$V(f) = \emptyset$，则$f$不属于任何极大理想。

*第二部分，维数。* 设$W$是$X \cap V(F)$的一个分支，$x_j$是$W$上不恒为$0$的坐标。在$X \setminus V(x_j)$上，函数$F/x_j^{\deg F}$正则且不为$0$，它的零点集是$(X \cap V(F)) \setminus V(x_j)$。由第一部分得到$\dim W = r - 1$。

*第2部分，非空。* 锥体$C(X) \subseteq \mathbb{A}^{n + 1}$是不可约的，其维数为$r + 1$（@lem:vdim-cone）。多项式$F$是定义在$C(X)$上的函数，它在原点处为零，但并非处处为零。设$W$是其零点集的一个不可约分支，且包含原点。由第1部分可知，它的维数为$r$。若$r \ge 1$，则$W$存在一个不同于原点的点，从而得到$X \cap V(F)$的一个点。若$r = 0$，则$X$是一个点，且$F$在该点处不等于$0$。
:::

第1部分的证明需要$k[X]$中所有素理想的极大链长度相同。主理想定理说明，$W$在$X$之下尽可能*大*。只有当这些链的长度相等时，才能由此得到数$\dim W$。

::: corollary cor:vdim-many-equations (若干方程）{lean="none: Mathlib 中有克鲁尔的高度界，但没有其在 V(f₁, ..., fₘ) 的各分支上的形式"}) in an irreducible variety"}
设$X$是不可约的，维度为$r$。

1. 如果$X$是拟射影的且$f_1, \dots, f_m \in \mathcal{O}_X(X)$，那么$V(f_1, \dots, f_m) \subseteq X$的每一个分支的维数至少为$r - m$。
2. 若$X \subseteq \mathbb{P}^n$是射影的，且$F_1, \dots, F_m$均为次数至少为$1$的齐次多项式，则$X \cap V(F_1, \dots, F_m)$的每一分支的维数至少为$r - m$。若$m \le r$，则该集合非空。
:::

::: proof
对$m$归纳，$m = 0$时无需证明。设$W$是$m$个方程的公共零点集的一个分支。它位于前$m - 1$个方程零点集的某个分支$W'$中，且$\dim W' \ge r - m + 1$。现在$W$是最后一个方程在$W'$上的零点集的一个分支。所以$W = W'$，或由@thm:vdim-hypersurface得$\dim W = \dim W' - 1$。这给出了两部分的界。若$X$是射影的且$m \le r$，则由归纳法存在一个$W'$，且$\dim W' \ge 1$。因此最后一个齐次多项式在$W'$上有零点。
:::

对于$X = \mathbb{P}^n$，这说明$n + 1$个变量中的$n$个正次数齐次多项式总有公共零点，且该零点不是$0$。例如，$\mathbb{P}^2$中的两条曲线$V(F)$和$V(G)$必定相交。它还给出了方程个数的下界：$\mathbb{P}^3$或$\mathbb{A}^3$中的曲线至少需要两个方程。

## 两个子簇

在线性代数中，$k^n$中维数分别为$r$和$s$的两个子空间，其交集的维数至少为$r + s - n$。对代数簇也成立同样的界。一个技巧是把一对$X$、$Y$换成一个代数簇：交集$X \cap Y$等于$X \times Y$与对角线的交集。@fig:vdim-diagonal展示了直线上的有限集情形。

::: figure fig:vdim-diagonal {fig=g7-vdim-diagonal width=0.55}
两条直线上的有限子集，分别表示为两个轴上的子集$X$和$Y$。集合$X \times Y$上的点位于对角线上，这些点也属于集合$X \cap Y$的点。
:::

::: theorem thm:vdim-intersection (交集的维数) {lean="none: Mathlib has no reduction to the diagonal for varieties and no dimension of a product, so the dimension of an intersection has no statement there"}
设$X$和$Y$是$\mathbb{A}^n$或$\mathbb{P}^n$中的不可约闭子集，且$\dim X = r$、$\dim Y = s$。

1. $X \cap Y$的每一个分量的维度至少为$r + s - n$。
2. 在$\mathbb{P}^n$中，若$r + s \ge n$，则$X \cap Y$非空。
:::

::: proof
*第1部分在$\mathbb{A}^n$中。* 映射$p \mapsto (p, p)$是从$X \cap Y$到$X \times Y \subseteq \mathbb{A}^{2n}$中由$n$个方程$x_1 - y_1 = 0, \dots, x_n - y_n = 0$所定义的子集的同构。由@prop:vdim-product可知，簇$X \times Y$不可约，维数为$r + s$。因此由@cor:vdim-many-equations得证。

*第1部分在$\mathbb{P}^n$中。* $X \cap Y$的一个分支$W$与某个$U_j \cong \mathbb{A}^n$相交。在那里，$W \cap U_j$是$X \cap U_j$与$Y \cap U_j$的交集的一个分支。这两个集合是$U_j$中的不可约闭集，维数分别为$r$和$s$。

*第2部分。* 公锥$C(X)$和$C(Y)$是$\mathbb{A}^{n + 1}$中的不可约子集，维数分别为$r + 1$和$s + 1$，且都包含原点。由第1部分可知，包含原点的$C(X) \cap C(Y)$的一个分支，其维数至少为$(r + 1) + (s + 1) - (n + 1) \ge 1$。因此它包含另一个不同于原点的点，从而得到$X \cap Y$中的一个点。
:::

::: pitfall pit:vdim-ambient (事物周围的空间很重要)
第2部分在$\mathbb{A}^n$中不成立：想想平行线。如果把$\mathbb{P}^2$换成曲面$\mathbb{P}^1 \times \mathbb{P}^1$，它也不成立，因为当$p \ne q$时，$\{ p \} \times \mathbb{P}^1$和$\{ q \} \times \mathbb{P}^1$不相交。所以$\mathbb{P}^1 \times \mathbb{P}^1$与$\mathbb{P}^2$不同构。即使第1部分，在含有“坏点”的簇中也可能不成立（@exr:vdim-two-surfaces）。
:::

这个界限并不总是等式。$\mathbb{P}^3$中的两个平面$z = 0$和$w = 0$相交于一条直线，正如界限所述。如果$Y = X$，则$X \cap Y$的维数为$r$，而界限仅给出$2r - n$。

::: check chk:vdim-cutting
1. 设 $X = V(xy) \subseteq \mathbb{A}^2$ 和 $f = x$。$V(f) \subseteq X$ 的维数是多少？@thm:vdim-hypersurface 中哪一假设失效？
2. 设$X$不可约、射影，且维数为$2$，并设$F$和$G$是正次数的齐次多项式。$X \cap V(F, G)$可以为空吗？它可以是一条曲线吗？
3. 在$\mathbb{P}^4$中的两个不可约曲面有一个公共点。这个公共点可以是它们唯一的公共点吗？在$\mathbb{P}^3$中的两个不可约曲面可以只有唯一一个公共点吗？
:::
