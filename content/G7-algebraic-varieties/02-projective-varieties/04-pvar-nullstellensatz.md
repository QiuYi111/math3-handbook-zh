---
title: 射影Nullstellensatz
---

## 零点集何时为空？

在代数闭域$k$上的仿射空间中，方程组无解，当且仅当理想包含$1$。在$\mathbb{P}^1$中，形式$x^2$和$y^2$没有公共零点，并且$(x^2, y^2)$不包含$1$。它们在仿射空间中唯一的公共零点是原点，而原点不是$\mathbb{P}^1$的点。下一个定理说明，这是没有解的唯一新情况。

::: theorem thm:pvar-nullstellensatz (射影Nullstellensatz) {lean="none: Mathlib has the affine Nullstellensatz, but not the projective form with the irrelevant ideal and homogeneous ideals"}
设$J$是$S = k[x_0, \dots, x_n]$的齐次理想，其中$k$是代数闭的。

1. $V(J) = \emptyset$当且仅当对某个$d \ge 0$有$S_d \subseteq J$。于是对所有$e \ge d$都有$S_e \subseteq J$。
2. 如果 $V(J) \ne \emptyset$，那么 $I(V(J)) = \operatorname{rad}(J)$。
:::

::: proof
若$J = S$，则$V(J) = \emptyset$和$S_0 \subseteq J$，因此设$J \ne S$。由@prop:pvar-cone得$V_{\mathrm{aff}}(J) = C(V(J))$。强零点定理（A7，@thm:nlst-strong）说明$V_{\mathrm{aff}}(J)$在$S$中的理想为$\operatorname{rad}(J)$。

1. $V(J)$为空当且仅当$V_{\mathrm{aff}}(J) = \{0\}$。点$0$的理想是$(x_0, \dots, x_n)$。所以若$V(J) = \emptyset$，则$\operatorname{rad}(J) = (x_0, \dots, x_n)$，且对每个$i$都有$m \ge 1$满足$x_i^m \in J$。令$d = (n + 1)(m - 1) + 1$。次数为$d$的单项式中，某个变量的指数至少为$m$，否则次数至多为$(n + 1)(m - 1)$。所以次数为$d$的每个单项式都在$J$中，且$S_d \subseteq J$。反过来，令$S_d \subseteq J$。则对每个$i$都有$x_i^d \in J$。在公共零点处所有坐标都是$0$，这不是$\mathbb{P}^n$中的点。若$S_d \subseteq J$，则$J$包含次数为$d + 1$的所有单项式，因为每个都是某个变量乘以次数为$d$的单项式。
2. 设 $V(J) \ne \emptyset$。由 @prop:pvar-cone知，$I(V(J))$是仿射簇 $C(V(J)) = V_{\mathrm{aff}}(J)$的理想，即 $\operatorname{rad}(J)$。
:::

这个定理是**射影零点定理**。理想$\mathfrak{m} = (x_0, \dots, x_n)$的零点集是$\emptyset$，且没有射影簇$X$满足$I(X) = \mathfrak{m}$，因为$I(\emptyset) = S$。为此，有些书把$\mathfrak{m}$叫作*无关理想*。

::: corollary cor:pvar-dictionary (射影簇与理想) {lean="none: Mathlib has the affine Nullstellensatz, but not the projective form with the irrelevant ideal, so the bijection with homogeneous radical ideals is not there"}
映射$X \mapsto I(X)$和$J \mapsto V(J)$是$\mathbb{P}^n$中的射影簇与$S$中不同于$\mathfrak{m}$的齐次根理想之间的互逆双射。它们反转包含关系，且不可约的簇对应这些理想中的素理想。
:::

::: proof
我们知道$V(I(X)) = X$。理想$I(X)$是齐次的（@exr:pvar-ideal-homogeneous）且是根理想，因为$f^m(a) = 0$给出$f(a) = 0$。若$I(X) = \mathfrak{m}$，则$X = V(\mathfrak{m}) = \emptyset$且$I(X) = S$，这是矛盾。现在设$J \ne \mathfrak{m}$是齐次的且是根理想。若$V(J) \ne \emptyset$，则由定理的第 2 部分得$I(V(J)) = J$。若$V(J) = \emptyset$，则$J$包含每个变量的某个幂，所以$\mathfrak{m} \subseteq \operatorname{rad}(J) = J$。由于$J \ne \mathfrak{m}$，得到$J = S = I(\emptyset)$。关于素理想的陈述是@exr:pvar-irreducible-cone的一部分。
:::

这个域必须是代数闭域。在$\mathbb{R}$上，形式$x^2 + y^2 + z^2$在$\mathbb{P}^2(\mathbb{R})$中没有零点，且它的倍式不包含任何次数的全部形式。在$\mathbb{C}$上，它有许多零点，例如$[1 : i : 0]$。

## 一条直线与一个超曲面

这是代数基本定理的射影形式。有了无穷远点，它就没有例外。

::: proposition prop:pvar-line-hypersurface (直线与超曲面相交) {lean="none: Mathlib has no factorization of a binary form over an algebraically closed field into linear forms, nor the zeros of a form on a line of P^n"}
1. $k$上次数为$d \ge 1$的非零二元形式$F(s, t)$是$d$个线性形式的乘积。所以$F$在$\mathbb{P}^1$中至少有一个、至多有$d$个零点；把每个线性因子计算在内时，恰好有$d$个。
2. 设$F$是$\mathbb{P}^n$上次数为$d \ge 1$的形，$L$是$\mathbb{P}^n$中的直线。则$L \subseteq V(F)$，或者$L$与$V(F)$至少有一个、至多有$d$个交点。
:::

::: proof
1. 设$t^e$为能整除$F$的$t$的最高次幂。则$F = t^eG$，其中$G$的次数为$m = d - e$，且$G$中$s^m$的系数为某个$c \ne 0$。多项式$G(s, 1)$的次数为$m$，它分解为$c(s - \beta_1) \cdots (s - \beta_m)$，因为$k$是代数闭域。由@eq:pvar-scaling得$G(s, t) = t^mG(s/t, 1) = c(s - \beta_1t) \cdots (s - \beta_mt)$。线性形式$\alpha s - \beta t \ne 0$在$\mathbb{P}^1$中有一个零点，该点为$[\beta : \alpha]$。
2. 设$L$为经过点$[a]$和$[b]$的直线，它包含点$[sa + tb]$。多项式$F(sa + tb)$是$0$，或者是$s$与$t$的次数为$d$的齐次形式。在第一种情况下$L \subseteq V(F)$。在第二种情况下应用第1部分。
:::

一条直线与不含这条直线的圆锥曲线交于两点，或者交于一点（该点计两次）。在实仿射平面中，它们也可能不相交，原因有两个：交点的坐标可能在$\mathbb{R}$之外，或者交点可能位于无穷远处。直线$x = 1$与抛物线$y = x^2$交于一个仿射点$(1, 1)$。将$x = z$代入$x^2 = yz$，得$z(z - y) = 0$：第二个交点是$[0 : 1 : 0]$。

第二部分的证明也给出一个我们经常使用的规则：一个次数为$d$的形，若在一条线上有超过$d$个零点，则在整个线上恒为零。对于这个规则，场不必是代数闭域，因为在一个二元变量中，次数为$d$的非零形在任意域上每条线至多有$d$个零点。要看到这一点，可考虑一个包含该域的代数闭域。其中不同的点仍保持不同。

::: check chk:pvar-nullstellensatz
1. 找出最小的$d$，使得$(x^3, y^2)$包含$k[x, y]$中所有次数为$d$的形式。
2. $\mathbb{P}^1$中射影簇$V(x^2y, \, xy^2)$的理想是什么？
3. 直线$y = 0$与曲线$y^2z = x^3 - xz^2$的示意图@fig:pvar-cone：它们交于哪些点？
:::
