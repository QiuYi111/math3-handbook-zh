---
title: 留数
---

Laurent级数中$1/z$的系数与坐标图无关，它是留数。在紧致曲面上，一个亚纯微分的留数之和为$0$。这限制了亚纯函数极点可能出现的位置。

## 在一点的留数

::: definition def:sdf-residue (微分的留数)
设$p \in X$，并设$\omega$是$U \setminus \{ p \}$上的全纯微分，其中$U$是$p$的一个邻域。设$z$是以$p$为中心的坐标图，且$\omega = f(z) \, dz$在$0 < |z| < r$上有 Laurent 级数展开$f(z) = \sum_{n \in \mathbb{Z}} c_n z^n$。亚纯微分$\omega$在$p$处的**留数**定义为
$$ \operatorname{Res}_p \omega = c_{-1} . $$ {#eq:sdf-residue}
当$p$是本性奇点时，我们使用相同的定义。
:::

::: lean def:sdf-residue
:::

::: proposition prop:sdf-residue-chart (留数与坐标图无关) {lean="none: Mathlib has no rule for the change of Laurent coefficients under a holomorphic change of coordinate"}
对每个小的$\rho > 0$，有$\operatorname{Res}_p \omega = \frac{1}{2 \pi i} \int_{|z| = \rho} \omega$，其中圆周按逆时针方向绕行。数$\operatorname{Res}_p \omega$对每个以$p$为中心的坐标图都相同。
:::

::: proof
在坐标图$z$中，该公式为@eq:res-residue-integral。设$w$是另一个以$p$为中心的坐标图，并设$c'_{-1}$是$\omega$在$w$中的系数。当$\rho$很小时，圆$|z| = \rho$是去心圆盘$0 < |w| < r'$中的一条闭路。它在$w$平面中关于$0$的卷绕数等于$w(z)$在$|z| < \rho$（@thm:argp-argument-principle）中的零点个数，而该数等于$1$。于是由@thm:res-residue-theorem，在坐标图$w$中$\omega$沿该圆的积分为$2 \pi i \, c'_{-1}$。因此$c'_{-1} = c_{-1}$。
:::

函数在曲面上没有留数：在坐标图$w = 2z$中，函数$1/z$是$2/w$。但$dz/z = dw/w$。

由@prop:sdf-residue-chart，若$F$在$U \setminus \{ p \}$上全纯，则$dF$的留数为$0$，因为$dF$沿闭路的积分为$0$。对于亚纯函数$f \neq 0$，@eq:sdf-order-df后的公式给出
$$ \operatorname{Res}_p \frac{df}{f} = \operatorname{ord}_p f . $$ {#eq:sdf-residue-log}

## 留数定理

::: theorem thm:sdf-residue-theorem (紧致曲面上的留数定理) {lean="none: Mathlib has no integration of forms on a compact surface and no theorem of Stokes on a manifold"}
设$X$为一个紧致黎曼面，$S \subset X$为一个有限集，$\omega$为$X \setminus S$上的全纯微分。则
$$ \sum_{p \in S} \operatorname{Res}_p \omega = 0 . $$ {#eq:sdf-residue-theorem}
特别地，一个亚纯微分在$X$上的留数之和为$0$。
:::

::: proof
对每个$p \in S$，取以$p$为中心的坐标图$z_p$，以及一个闭圆盘$D_p = \{ |z_p| \leq \rho \}$，使其足够小，从而使各圆盘互不相交。令$M$为$X$去掉这些圆盘的内部。它是紧致的，且边界光滑，并且由@thm:sdf-closed，$\omega$在它上面是闭的。在边界定向下，$M$位于$\partial M$的左侧，因此$\partial M$沿每个圆$|z_p| = \rho$顺时针绕行（@fig:sdf-residues）。由@eq:sdf-stokes和@prop:sdf-residue-chart，
$$ 0 = \int_M d\omega = \int_{\partial M} \omega = - \sum_{p \in S} \int_{|z_p| = \rho} \omega = - 2 \pi i \sum_{p \in S} \operatorname{Res}_p \omega . $$
在紧致曲面$X$上的亚纯微分仅有有限多个极点，因此第一部分适用于它。
:::

::: figure fig:sdf-residues {fig=g6-sdf-residues width=0.75}
亏格为$2$的曲面上的留数定理的证明。绕极点$p_1, p_2, p_3$的圆盘被移除。其余部分$M$用阴影表示。
:::

这是**紧致曲面上的留数定理**。若$D \subseteq X$是任意具有光滑边界的紧致区域，且$\omega$在$D$的一个邻域内全纯，除了在$D$的有限个内部点处外，同一证明可得
$$ \int_{\partial D} \omega = 2 \pi i \sum_{p \in D} \operatorname{Res}_p \omega . $$ {#eq:sdf-residue-region}

## 两种情形

*球面。* 设$f$在$\mathbb{C}$上除有限个点外全纯，且$\omega = f(z) \, dz$。在$\infty$处，取$w = 1/z$，有$\omega = - f(1/w) \, dw/w^2$。若$f(z) = \sum c_n z^n$对大$|z|$成立，则$\operatorname{Res}_\infty \omega = - c_{-1}$，其中$\operatorname{Res}(f, \infty)$是 N5 的个数。因此@eq:sdf-residue-theorem在$\mathbb{P}^1$上又等于@thm:res-sphere-sum。

*环面。* 在$\mathbb{C}/\Lambda$上的亚纯函数是椭圆函数$f$，且$\operatorname{Res}_{[a]} (f \, dz) = \operatorname{Res}(f, a)$。这得到@thm:ell-residue-sum。

::: proposition prop:sdf-elliptic-residue (不能只有一个单极点) {lean="none: the proof needs the residue theorem on a parallelogram, which Mathlib does not have"}
设$f$是$\mathbb{C}/\Lambda$上的亚纯函数。$f \, dz$的留数之和为$0$。因此$f$不能恰好有一个极点，且该极点是一阶极点。
:::

::: proof
第一个陈述是@thm:sdf-residue-theorem。在一阶极点处，$f \, dz$的留数不是$0$，因为$dz$没有零点。所以如果只有一个一阶极点而没有别的极点，留数之和就不等于$0$。
:::

## 极点上的一个约束

设$X$是紧致黎曼面，$f$是其上的亚纯函数，$\omega$是$X$上的全纯微分。那么$f \omega$是亚纯微分，并且
$$ \sum_{p \in X} \operatorname{Res}_p (f \omega) = 0 \quad \text{for each } \omega \in \Omega(X) . $$ {#eq:sdf-pole-constraint}
每个$\omega$对$f$在其各极点处的主部给出一个线性方程。在$\mathbb{P}^1$上没有方程，因为$\Omega(\mathbb{P}^1) = 0$，并且由部分分式，有限多个点上主部的任意指定都能实现（@prop:rsurf-sphere-functions）。

::: example ex:sdf-two-poles ($y^2 = x^5 - 1$上的两个单极点)
设$f$是曲面$y^2 = x^5 - 1$上的亚纯函数$X$，它恰有两个极点，且都是单极点，分别在$p_1 = (x_1, y_1)$和$p_2 = (x_2, y_2)$，其中$y_1, y_2 \neq 0$。在$p_j$附近，函数$x - x_j$是一个坐标卡，并且$f = a_j/(x - x_j) + \cdots$，其中$a_j \neq 0$。微分$dx/y$和$x \, dx/y$分别给出$a_1/y_1 + a_2/y_2 = 0$和$a_1 x_1/y_1 + a_2 x_2/y_2 = 0$。所以$(x_1 - x_2) \, a_1/y_1 = 0$和$x_1 = x_2$。由于$p_1 \neq p_2$，有$y_2 = - y_1$，进而$a_1 = a_2$。所以这两个极点必位于$x$平面上的同一个点之上。函数$1/(x - x_1)$就有这样的极点。
:::

第六章表明，这是唯一的约束：紧致曲面上有限多个点处的主部可以由一个亚纯函数产生，当且仅当对所有$\omega \in \Omega(X)$，@eq:sdf-pole-constraint成立。

::: check chk:sdf-residues
1. 求$z^3 \, dz/(z^2 - 1)$在$\mathbb{P}^1$的所有点处的留数，并验证它们的和。
2. 一个在紧致曲面上的亚纯微分能否恰好有一个极点，且是单极点？能否恰好有一个极点，且是二阶极点？
3. 求$x^2 \, dx/y$在$y^2 = x^5 - 1$上的所有留数。
:::
