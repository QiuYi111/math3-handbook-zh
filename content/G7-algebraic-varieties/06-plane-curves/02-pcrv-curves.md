---
title: 具有重数的曲线
---

## 一条圆锥曲线退化为一条直线

$x(x - tz) = 0$在$\mathbb{P}^2$中的曲线是若干条直线组成的组合，对应于$t \ne 0$。对于$t = 0$的情况，两条直线重合，集合$V(x^2)$已忘记自己原本是圆锥曲线。因此我们不将曲线定义为一个集合。我们将其定义为一个方程。

我们用 $[x : y : z]$ 表示 $\mathbb{P}^2$ 和 $S = k[x, y, z]$ 的点。仿射平面是 $z \ne 0$ 部分，具有 $(x, y) = [x : y : 1]$，而 $z = 0$ 是无穷线。因此 $z$ 扮演了第二章变量 $x_0$ 的角色。

::: definition def:pcrv-curve (代数平面曲线)
设 $d \ge 1$。一个**代数平面曲线**的次数为 $d$，是某个非零齐次式 $F \in S_d$，除一个常数因子外：$F$ 和 $cF$，其中 $c \ne 0$ 属于 $k$，表示同一条曲线。它的*点*是 $V(F) \subseteq \mathbb{P}^2$ 的点。设 $F = cF_1^{e_1} \cdots F_r^{e_r}$，其不可约因式为 $F_i$，其中没有两个成比例。曲线 $F_i$ 称为该曲线的*分量*，而 $e_i$ 是分量 $F_i$ 的*重数*。若 $e_i \ge 2$，则称 $F_i$ 为*重复分量*，也称为重复因式。
:::

::: lean def:pcrv-curve
:::

我们说“曲线$F$”或“曲线$y^2z = x^3$”。一个仿射方程$f(x, y) = 0$，其中$f$不是常数，表示由齐次化$f^{\mathrm{h}}$所给出的曲线。在另一个方向上，$f(x, y) = F(x, y, 1)$是去齐次化。它仅丢失了$F$中的因子$z$（@lem:pvar-homogenization）。次数为$1$、$2$、$3$、$4$的曲线分别是一条直线、一个二次曲线、一个三次曲线、一个四次曲线。

何时集合$V(F)$能确定曲线？由@prop:avar-hypersurface应用于$\mathbb{A}^3$中的仿射锥，得$V(F)$的理想是
$$ I(V(F)) = (F_1F_2 \cdots F_r) . $$ {#eq:pcrv-ideal}
一条没有重复因子的曲线由其上的点决定，且$V(F)$的组成部分为$V(F_1), \dots, V(F_r)$。每一个部分的维数是$1$（@thm:vdim-hypersurface）。

::: proposition prop:pcrv-finite-singular (少数奇点) {lean="none: Mathlib has no finiteness of the common zeros of two coprime plane curves, which needs resultants or Bezout's theorem"}
设$F$为无重因式的曲线。则$V(F)$仅有有限个奇点。
:::

::: proof
簇$V(F)$的光滑点是开集且稠密（@thm:tspc-smooth-dense）。所以$\operatorname{Sing} V(F)$是闭集，且不含任何分支。它与某个分支的交是该不可约曲线的真闭子集。这样的集合维数至多为$0$，且是有限的。
:::

## 所有次数为 d 的曲线的空间

有$\binom{d + 2}{2}$个形如$x^iy^jz^l$的单项式$i + j + l = d$。因此，$F$的系数是射影空间中一个点的坐标，该射影空间的维数为
$$ \binom{d + 2}{2} - 1 = \frac{d(d + 3)}{2} . $$ {#eq:pcrv-dimension}
直线构成一个$\mathbb{P}^2$，圆锥曲线构成一个$\mathbb{P}^5$，三次曲线构成一个$\mathbb{P}^9$。

例如，设 $\operatorname{char} k \ne 2$。一个二次曲线是大小为 $3$ 的非零对称矩阵 $A$，乘以一个因子后得到，且由 @thm:pvar-quadrics 知，它不可约当且仅当 $\det A \ne 0$。其余的二次曲线构成 $\mathbb{P}^5$ 中的一个三次超曲面。

一条直线$L$由一个线性形式给出，$F$在$L$上的限制是一个二元次数为$d$或$0$的形式。如果它不是$0$，则当我们将每个一次因子计数一次时，它恰好有$d$个零点（@prop:pvar-line-hypersurface）。

::: check chk:pcrv-curves
1. 求曲线$x^2y^2z - x^2z^3$的分量及其重数，其中$\operatorname{char} k \ne 2$。在特征$2$下，答案如何变化？
2. 度为$5$的曲线的射影空间的维数是多少？
3. 曲线$x^3 + y^3 = 3xy$在什么无穷远点有定义？对于$k = \mathbb{C}$？
:::
