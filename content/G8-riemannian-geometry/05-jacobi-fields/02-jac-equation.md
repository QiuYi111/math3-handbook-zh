---
title: 雅可比方程
---

## 曲面上的两个导数

设$f(s, t)$是从平面开集到$M$的光滑映射，且$V(s, t) \in T_{f(s, t)}M$关于$s, t$光滑。用$D_s$和$D_t$表示沿曲线$s \mapsto f(s, t)$和$t \mapsto f(s, t)$的协变导数。由@eq:lcc-symmetry，$D_s \partial_t f = D_t \partial_s f$。求二阶导数时，次序会有影响。

::: lemma lem:jac-commute ($D_s$与$D_t$的交换)
$$ D_s D_t V - D_t D_s V = R(\partial_s f, \partial_t f) V . $$ {#eq:jac-commute}
:::

::: proof
$V$是丛$f^*TM$的截面，$D_s, D_t$是联络$f^*\nabla$（@prop:lcc-induced的第5部分）沿方向$\partial_s, \partial_t$的导数。左边是$f^*\nabla$在$\partial_s, \partial_t$上的曲率，因为$[\partial_s, \partial_t] = 0$。设$\omega$是联络$\nabla$在局部标架中的联络形式矩阵。则$f^*\nabla$的矩阵为$f^*\omega$，由@thm:lcc-structure知曲率矩阵
$$ d(f^*\omega) + f^*\omega \wedge f^*\omega = f^*(d\omega + \omega \wedge \omega) = f^*\Omega . $$
它在$\partial_s, \partial_t$上的值为$\Omega(\partial_s f, \partial_t f)$，这是$R(\partial_s f, \partial_t f)$的矩阵。
:::

## 方程

设$\gamma \colon I \to M$为测地线。对沿$\gamma$的向量场$J$，记$J' = D_t J$，$J'' = D_t D_t J$。设
$$ R_\gamma X = R(X, \gamma') \gamma' . $$ {#eq:jac-r-gamma}
在每个$t$处，这是$T_{\gamma(t)}M$上的线性映射，满足$R_\gamma \gamma' = 0$。它是对称的：由@prop:rcur-symmetries的第 3 部分和第 1 部分，
$$ \langle R_\gamma X, Y \rangle = R(X, \gamma', \gamma', Y) = R(\gamma', Y, X, \gamma') = R(Y, \gamma', \gamma', X) = \langle X, R_\gamma Y \rangle . $$ {#eq:jac-symmetric}

::: definition def:jac-field (雅可比场)
沿测地线$\gamma$的**雅可比场**是沿$\gamma$的光滑向量场$J$，满足
$$ J'' + R(J, \gamma') \gamma' = 0 . $$ {#eq:jac-equation}
这是**沿黎曼测地线的雅可比方程**。
:::

*符号。* 设$M$具有常曲率$k$，且$|\gamma'| = 1$，$J \perp \gamma'$。由@eq:rcur-constant，$R(J, \gamma')\gamma' = k \big( \langle \gamma', \gamma' \rangle J - \langle J, \gamma' \rangle \gamma' \big) = kJ$。方程为$J'' = -kJ$，其解为单位球面上的$\sin$和$\cos$，如@eq:jac-surface所示。

::: theorem thm:jac-equation (变分场是雅可比场)
设$\gamma \colon [a, b] \to M$是一条测地线。

1. 设$f \colon (-\delta, \delta) \times [a, b] \to M$光滑且满足$f(0, t) = \gamma(t)$，并且每条曲线$t \mapsto f(s, t)$都是测地线。则$J(t) = \partial_s f(0, t)$是雅可比场。
2. 对$u, w \in T_{\gamma(a)}M$，存在唯一的雅可比场满足$J(a) = u$和$J'(a) = w$。沿$\gamma$的雅可比场构成$2n$维向量空间。
3. 沿$\gamma$的每个雅可比场，都是由第 1 部分中的一族曲线给出的$\partial_s f(0, \cdot)$。
:::

::: proof
1. 先由@eq:lcc-symmetry，再由@eq:jac-commute取$V = \partial_t f$，交换求导次序：
$$ D_t D_t \partial_s f = D_t D_s \partial_t f = D_s D_t \partial_t f - R(\partial_s f, \partial_t f) \partial_t f . $$
固定$t$时，曲线是测地线，因此$D_t \partial_t f = 0$。在$s = 0$处，方程为$J'' = -R(J, \gamma')\gamma'$。

2. 设$E_1, \dots, E_n$为沿$\gamma$的平行场，在$a$处正交归一，且在每个$t$处也如此。写出$J = J^i E_i$。则$J'' = (J^i)'' E_i$，而@eq:jac-equation是线性系统。
$$ (J^i)'' + r_{ij}(t) J^j = 0 , \qquad r_{ij} = \langle R_\gamma E_j, E_i \rangle , $$ {#eq:jac-system}
在$[a, b]$上具有光滑系数。作为关于$(J^i, (J^i)')$的一阶系统，它是线性的，因此在整个$[a, b]$上关于一个常数满足利普希茨条件。由@thm:cmap-picard-lindelof可知，对于每一对初值，在$[a, b]$上存在唯一一个解。解的和与倍数仍是解。所以$J \mapsto (J(a), J'(a))$是$T_{\gamma(a)}M \times T_{\gamma(a)}M$上的线性同构。

3. 设$J$为一个雅可比场，设$\sigma(s)$为一条光滑曲线，满足$\sigma(0) = \gamma(a)$和$\sigma'(0) = J(a)$。设$W(s) \in T_{\sigma(s)}M$为$\gamma'(a) + s J'(a)$沿$\sigma$从$0$到$s$的平行移动。它在$s$上是光滑的，满足$W(0) = \gamma'(a)$和$D_s W(0) = J'(a)$。如同@fig:jac-variation中所定义的，
$$ f(s, t) = \gamma_{W(s)}(t - a) . $$ {#eq:jac-family}
由@thm:rgeo-geodesic-flow的第2部分可知，使得$\gamma_v(t)$存在的$(t, v)$的集合构成一个开集，在该集合上$\gamma_v(t)$是光滑的。该集合包含所有满足$a \le t \le b$的$(t - a, W(0))$的紧致集合。因此，当$|s|$足够小时，它包含所有$t \in [a, b]$对应的$(t - a, W(s))$，且$f$在这些点上有定义并且是光滑的。

由第1部分可知，$\partial_s f(0, \cdot)$是一个雅可比场。它在$a$处的值为$\sigma'(0) = J(a)$，该点处的导数为$D_t \partial_s f = D_s \partial_t f = D_s W(0) = J'(a)$。由第2部分可知，它等于$J$。
:::

::: figure fig:jac-variation {fig=g8-jac-variation width=1.0}
在表面$z = \frac{1}{4}(x^2 - y^2)$上的一族测地线，从曲线$\sigma$出发，如@eq:jac-family所示。粗曲线是$\gamma$。箭头表示$J = \partial_s f$，乘以$0.4$。
:::

## 切向部分

对于雅可比场 $\langle J, \gamma' \rangle'' = \langle J'', \gamma' \rangle = -\langle R_\gamma J, \gamma' \rangle = -\langle J, R_\gamma \gamma' \rangle = 0$。所以
$$ \langle J, \gamma' \rangle = \alpha + \beta t , \qquad \alpha, \beta \in \mathbb{R} . $$ {#eq:jac-tangential}
对于$|\gamma'| = 1$，场$(\alpha + \beta t)\gamma'$本身是一个Jacobi场，因为它的二阶导数和$R_\gamma \gamma'$消失。其余部分$J - (\alpha + \beta t) \gamma'$是与$\gamma'$正交的Jacobi场。切向部分来自族$\gamma(t + s(\alpha + \beta t))$，即速度的平移和改变。只有正交部分感受到曲率。

::: lemma lem:jac-wronskian (两个雅可比场的常数)
如果$J$和$V$是同一条测地线上的雅可比场，则$\langle J', V \rangle - \langle J, V' \rangle$为常数。
:::

导数是$\langle J'', V \rangle - \langle J, V'' \rangle$，因为它在$R_\gamma$对称（@exr:jac-wronskian）的情况下为零。对于$n = 2$和场$J = xE$，$V = yE$以及平行单位场$E \perp \gamma'$，它是Wronski行列式$x'y - xy'$。

::: check chk:jac-equation
1. 在单位球面上，设$E$沿一条单位速度测地线平行移动，且满足$|E| = 1$和$E \perp \gamma'$。求满足$J(0) = E(0)$和$J'(0) = 0$的雅可比场。它来自哪一族大圆？
2. 沿着$\gamma$的雅可比场中，哪些具有$J(a) = 0$和$J'(a) = \gamma'(a)$？
3. @eq:jac-equation在$R$的另一种符号约定下会是什么？
:::
