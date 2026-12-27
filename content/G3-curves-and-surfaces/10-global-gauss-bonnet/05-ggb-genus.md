---
title: 亏格与曲面的分类
---

取一个球面，在它上面挖两个小圆孔，再用一根管子把两个孔的边缘连接起来。结果看起来像环面。每根这样的管子称为一个柄。

## 粘合区域

当沿边界粘合两个区域时，高斯-博内定理给出$\chi$的规则，无需共同的三角剖分。

::: lemma lem:ggb-gluing (粘合区域)
设$R_1$和$R_2$为定向曲面的两个正则区域。假设$R_1 \cap R_2$由$R_1$的若干边界曲线组成，这些曲线也是$R_2$的边界曲线，并且都是光滑闭曲线。那么$R = R_1 \cup R_2$是正则区域，且
$$ \chi(R) = \chi(R_1) + \chi(R_2) . $$ {#eq:ggb-gluing}
:::

::: proof
在公共曲线$C$附近，区域$R_1$位于$C$的一侧，而$R_2$位于另一侧。所以$C$位于$R$的内部，而$R$的边界曲线就是$R_1$和$R_2$的另一条边界曲线。所以$R$是正则区域。把@eq:ggb-gauss-bonnet-region用于$R_1$和$R_2$，将它们相加。每个区域都位于其正向边界曲线的左侧，所以两个区域沿$C$的方向相反。因此，与@thm:ggb-gauss-bonnet-region的证明中一样，$\kappa_g$沿$C$的积分相互抵消。光滑曲线除$0$外没有外角。$K$在$R_1$和$R_2$上的积分之和等于它在$R$上的积分，因为$C$的面积为$0$。剩下的是@eq:ggb-gauss-bonnet-region在$R$上的积分，其中$2\pi(\chi(R_1) + \chi(R_2))$在右边。由@thm:ggb-chi-invariant，这就是$2\pi\chi(R)$。
:::

例如，单位球面是两条纬线之间的一条带，这条带粘在两个帽上。该引理给出$2 = \chi(\text{band}) + 1 + 1$，所以一条带有$\chi = 0$，正如我们在@ex:ggb-region-worked中所得出的。同样地，设$P_k$为单位球面去掉$k$个互不相交的帽的内部。那么$S^2$是由$P_k$与$k$个帽粘合而成的，所以
$$ \chi(P_k) = 2 - k . $$ {#eq:ggb-holes}

## 柄与亏格

::: definition def:ggb-genus (柄与亏格)
设 $S$ 是紧致连通曲面。$S$ 的一个**柄**是一个正则区域 $H \subseteq S$，它由两条光滑边界曲线围成，并且具有下面的性质。存在一个从 $H$ 的邻域到柱面带 $Z = \{ x^2 + y^2 = 1, \ 0 \le z \le 1 \}$ 的邻域的微分同胚，它把 $H$ 映到 $Z$ 上。曲面 $S$ 的**亏格**是 $g$，如果它包含 $g$ 个互不相交的柄 $H_1, \dots, H_g$，且有下面的性质：去掉这些柄的内部后，$S$ 在上述同一种意义下微分同胚于带有 $2g$ 个洞的球面 $P_{2g}$。
:::

球面的亏格是$0$，没有柄。旋转环面的亏格是$1$：它的内半部分$\cos v \le 0$是一个柄，外半部分$\cos v \ge 0$是一条带，与$P_2$微分同胚。一个钻了方孔、棱都磨圆了的立方体，其亏格是$1$。

对每个$g \ge 1$，在$\mathbb{R}^3$中都有一个亏格为$g$的曲面$\Sigma_g$。取$g$个旋转环面，它们的中心都在$x$轴上，相邻两个靠得很近，彼此重叠，再把它们相交处的棱磨圆。@fig:ggb-genus画出了$g = 0, 1, 2, 3$时的这些曲面。每个孔的内壁是一个柄，其余部分是一个有$2g$个孔的球面。

::: figure fig:ggb-genus {fig=g3-ggb-genus width=1.0}
亏格为$0$、$1$、$2$、$3$的闭曲面。每个孔内壁上的深色带是一个柄。去掉柄后，每个曲面都是一个有$2g$个孔的球面。每个曲面下方标出它的欧拉示性数$2 - 2g$和总曲率$4\pi(1 - g)$。
:::

::: proposition prop:ggb-genus-chi (亏格与欧拉示性数) {lean="none: this library has only the last formula from the Gauss-Bonnet theorem, not the Euler characteristic of a surface of genus g"}
亏格为$g$的紧致连通曲面满足$\chi(S) = 2 - 2g$。所以它的亏格由$S$决定，并且
$$ \iint_S K\,dA = 4\pi(1 - g) . $$ {#eq:ggb-genus-total}
:::

::: proof
由@thm:ggb-chi-invariant和@ex:ggb-chi-values的第4项，每个柄$H_i$满足$\chi(H_i) = \chi(Z) = 0$。由@thm:ggb-chi-invariant和@eq:ggb-holes，$S$的其余部分$P$满足$\chi(P) = \chi(P_{2g}) = 2 - 2g$。把柄逐个粘到$P$上。每个柄沿它的两条边界曲线与其余部分相接，这两条边界曲线是光滑的。由@lem:ggb-gluing，每一步增加$0$，所以$\chi(S) = 2 - 2g$。于是$g = (2 - \chi(S))/2$只取决于$S$，而@thm:ggb-gauss-bonnet给出@eq:ggb-genus-total。
:::

@sec:ggb-discrete中的体素表面计数表明，网格也满足同样的规律。数三角形能说明为什么一个柄要付出$2$的代价。从一个三角化的表面上去掉两个不相接触的三角形，再用一个由六个三角形组成的管子把它们的边界连起来，就像棱柱的侧面那样。这个管子不增加顶点，只增加$3$条沿管子的棱和$3$条对角线，并增加$6$个三角形，同时去掉$2$个三角形。所以$V - E + F$变化了$0 - 6 + 4 = -2$。

## 分类

每个紧致曲面都是一个带柄的球面吗？是的，这一陈述就是**紧致曲面的分类**。它是在十九世纪由包括莫比乌斯［@mobius1863］在内的人发现的。我们在此陈述它，证明见第 G5 卷。

::: theorem thm:ggb-classification (紧致曲面的分类)
$\mathbb{R}^3$中的每个紧致连通曲面都有亏格$g \ge 0$。$\mathbb{R}^3$中两个紧致连通曲面微分同胚，当且仅当它们的亏格相同，也就是欧拉示性数相同。
:::

$\mathbb{R}^3$中的紧致曲面是可定向的@samelson1969，所以本章假设的定向对它们没有限制。带有@prop:ggb-genus-chi的定理说明，$\chi(S)$只能取$2, 0, -2, -4, \dots$这些值，而且这一个数就决定了$S$在微分同胚意义下的形状。

::: proposition prop:ggb-positive-sphere (正曲率给出球面)
如果紧致连通曲面处处满足$K > 0$，那么它与球面微分同胚。
:::

::: proof
总曲率为正，所以由@thm:ggb-gauss-bonnet得$\chi(S) > 0$。由@thm:ggb-classification，$S$有亏格$g$，并且由@prop:ggb-genus-chi得$2 - 2g > 0$。所以$g = 0$，再由@def:ggb-genus，曲面$S$与$P_0 = S^2$微分同胚。
:::

## 具有正曲率的曲面上的闭测地线

在旋转环面上，两条经线$u = u_1$和$u = u_2$是不相交的闭测地线。在单位球面上，任意两个大圆都相交。下一个命题说明，球面是$K > 0$的典型情形。

::: proposition prop:ggb-closed-geodesics-meet (当 K > 0 时，闭测地线会相交。)
设$S$是一个满足$K > 0$的紧致连通曲面。那么$S$上任意两条简单闭测地线都相交。
:::

::: proof
首先设$\boldsymbol{\gamma}$是一条简单闭测地线。由@prop:ggb-positive-sphere，存在一个从$S$到$S^2$的微分同胚$\psi$。在$S^2$上选取一点$\mathbf{q}$，它不在$\psi(\boldsymbol{\gamma})$上。从$\mathbf{q}$出发的球极投影把$S^2 \setminus \{\mathbf{q}\}$映到平面（@prop:rsf-stereographic）上，并把$\psi(\boldsymbol{\gamma})$映成一条简单闭曲线。由若尔当曲线定理（@thm:jordan-curve），平面去掉这条曲线后分成两个连通部分，即内部和外部，而这条曲线是每一部分的边界。所以$S$去掉$\boldsymbol{\gamma}$后有两个连通部分，其中一个含有$\psi^{-1}(\mathbf{q})$，它们的闭包$R_1$和$R_2$是以$\boldsymbol{\gamma}$为唯一边界曲线的正则区域。在$\boldsymbol{\gamma}$上，$\kappa_g = 0$，且没有外角，所以由@thm:ggb-gauss-bonnet-region得$\iint_{R_i} K\,dA = 2\pi\chi(R_i)$。两个积分都是正的，所以$\chi(R_1) \ge 1$和$\chi(R_2) \ge 1$。它们的和是$\frac{1}{2\pi}\iint_S K\,dA = \chi(S) = 2$。所以
$$ \iint_{R_1} K\,dA = \iint_{R_2} K\,dA = 2\pi . $$ {#eq:ggb-half-curvature}
每条简单闭测地线都把$S$分成两个区域，每个区域的总曲率都是$2\pi$。

现在假设$\boldsymbol{\gamma}$和$\boldsymbol{\delta}$是两条不相交的简单闭合测地线。设$Q_1$和$Q_2$为$\boldsymbol{\delta}$的两个区域。连接集$\boldsymbol{\gamma}$位于$S$去掉$\boldsymbol{\delta}$后的两部分之一。将它们编号，使得$\boldsymbol{\gamma}$不与$Q_1$相交。那么$Q_1$是一个不与$\boldsymbol{\gamma}$相交的连通集，因此它位于$R_1$或$R_2$的内部，设其在$R_1$的内部。集合$Q_1$是紧致的且不与$\boldsymbol{\gamma}$相交，因此$\boldsymbol{\gamma}$的某个邻域不与$Q_1$相交。该邻域包含$R_1$内部的点，因为$\boldsymbol{\gamma}$是$R_1$内部的边界。所以$R_1 \setminus Q_1$包含一个非空的开集$W$。由于$K > 0$，
$$ \iint_{R_1} K\,dA \ge \iint_{Q_1} K\,dA + \iint_{W} K\,dA > \iint_{Q_1} K\,dA . $$
由@eq:ggb-half-curvature，这个不等式的两边都等于$2\pi$，这是不可能的。所以$\boldsymbol{\gamma}$与$\boldsymbol{\delta}$必相交。
:::

::: example ex:ggb-genus-worked (例题：曲面亏格为2时的曲率)
设$S$是@fig:ggb-genus中的第三个曲面，亏格为$2$。那么$\chi(S) = 2 - 4 = -2$，并且无论$S$的形状如何，由@thm:ggb-gauss-bonnet都得$\iint_S K\,dA = -4\pi$。这个曲面上有满足$K > 0$的点（@thm:gcv-compact-elliptic）。设$A \ge 0$是$K$在满足$K > 0$的部分上的积分。那么$K$在满足$K < 0$的部分上的积分是$-4\pi - A$，所以至多是$-4\pi$。事实上$A \ge 4\pi$，如@exr:ggb-genus-two-total所解释的，于是满足$K < 0$的部分的总和至多是$-8\pi$。
:::

::: pitfall pit:ggb-genus-holes
亏格数的是柄，而不是日常所说的洞。区域$P_k$有$k$个洞，但它有边界，不是紧致曲面，所以它没有亏格。一个带柄的实心杯子的表面，亏格是$1$：去掉柄，杯子就是一个有两个孔的球面，而柄把这两个孔封了起来。
:::

::: check chk:ggb-genus
1. 一个紧致曲面满足$\iint K\,dA = -12\pi$。它的亏格是多少？
2. 用@lem:ggb-gluing求单位球面去掉三个互不相交的帽的内部后的$\chi$。
3. 环面上的两条经线不相交。为什么这不与@prop:ggb-closed-geodesics-meet矛盾？
:::
