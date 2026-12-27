---
title: 光滑点
---

## 圆上的阶

考虑点$(1, 0)$附近的圆$x^2 + y^2 = 1$，其中$\operatorname{char} k \ne 2$。函数$y$和$x - 1$在该点处都为零。在圆上有$(x - 1)(x + 1) = -y^2$。所以$x - 1$等于局部环中的单位$-1/(x + 1)$乘以$y^2$，其零点集是切线。在光滑点处，每个函数都可以这样与一个函数相比较。

::: theorem thm:pcrv-dvr (光滑点处的局部环) {lean="none: Mathlib has discrete valuation rings, but no local ring of a plane curve at a smooth point to compare with them"}
设$F$是$k[x, y, z]$中的非常量形式，或设$f$是$k[x, y]$中的非常量多项式，且没有重因式。设$C$是簇$V(F)$或$V(f)$，并设$p$是$C$的光滑点。则局部环$\mathcal{O}_{C, p}$是离散赋值环。过$p$且不是切线的每条直线，其方程都是局部参数。
:::

对于形式的情形，我们取包含$p$的仿射部分。$k$的特征是任意的。

::: proof
把$p$移到仿射部分的原点，设$f$为该处的方程。它没有重因式，且只有一个分支经过$p$（@prop:tspc-one-component）。由@prop:pcrv-local-ring，$\mathcal{O}_{C, p} = R/(f)$，其中$R = k[x, y]_{(x, y)}$。环$R$是维数为$2$的正则环（@prop:rlr-polynomial-local）。设$\mathfrak{n} = (x, y)R$为其极大理想。由@prop:pcrv-simple，$f$的最低次部分$f_1$的次数为$1$。$f$在$\mathfrak{n}/\mathfrak{n}^2 = kx \oplus ky$中的类为$f_1 \ne 0$，所以$f \notin \mathfrak{n}^2$。由@cor:rlr-hypersurface，环$R/(f)$是正则的。它的维数是$1$（@prop:hsam-plane-curve）。所以由@prop:rlr-dimension-one可知它是离散赋值环。

设$\ell = \alpha x + \beta y$是一条直线的方程，且该直线不是切线$f_1 = 0$。则$\ell$和$f_1$构成$\mathfrak{n}/\mathfrak{n}^2$的一个基。由中山引理（@thm:jrad-nakayama），$\ell$和$f$生成$\mathfrak{n}$。所以$\ell$的类生成$R/(f)$的极大理想$\mathfrak{m}_p$。由@lem:dede-powers和@def:dede-uniformizer，离散赋值环极大理想的生成元的值为$1$。
:::

设$\operatorname{ord}_p$为$\mathcal{O}_{C, p}$的赋值，并令$\operatorname{ord}_p(0) = \infty$。若$t$是一致化元，则$\operatorname{ord}_p(g) = n$表示$g = ut^n$，其中$u(p) \ne 0$。我们称$\operatorname{ord}_p(g)$为$g$在$p$处的*阶*。乘积的阶相加。形式不是$C$上的函数，但它也有阶。

::: definition def:pcrv-order (形式的阶数) {lean="none: Mathlib has no local ring of a plane curve at a smooth point as a discrete valuation ring, so the order of a form has no statement there"}
设$F$为没有重复因子的曲线，$p$是$C = V(F)$的光滑点。设$G \in k[x, y, z]$是$0$或次数为$e$的形式。*阶*是指$G$在$p$处的阶，其值为$\operatorname{ord}_p(G) = \operatorname{ord}_p(G/L^e)$，其中$L$是满足$L(p) \ne 0$的线性形式。
:::

$L$的选择无关紧要。对于另一个选择$L'$，商$(L/L')^e$是$\mathcal{O}_{C, p}$的一个单位，因此它的阶是$0$。

阶可以是无穷。设$F_1$为$F$经过$p$的不可约分量。由@prop:pcrv-simple可知只有一个。则$\operatorname{ord}_p(G) = \infty$当且仅当$F_1$整除$G$。这是因为$f$的其他不可约因子都是$R$中的单位。于是$R/(f) = R/(f_1)$，其中$f_1$是$F_1$的不可约多项式，并且$g$在该环中为$0$当且仅当$f_1$整除$g$。

::: example ex:pcrv-order-infinity (无穷远点)
设$\operatorname{char} k \ne 2$，并设$F = y^2z - x^3 + xz^2$为$y^2 = x^3 - x$所定义的曲线。其唯一的$z = 0$点是$p = [0 : 1 : 0]$。在仿射部分$y = 1$中，方程是$z = x^3 - xz^2$。线性部分为$z$，所以$p$是光滑点，切线为$z = 0$，且$x$是一致化元。由$z(1 + xz) = x^3$得$\operatorname{ord}_p(z) = 3$。
:::

## 过一点的直线

在每一个点，包括奇点，我们都可以将方程限制到一条线上。

::: proposition prop:pcrv-lines (过一点的直线) {lean="none: Mathlib has no restriction of a form to a line of P^2 with the order of its zero, so the comparison with the multiplicity has no statement there"}
设$F$为次数为$d$的曲线，$p \in \mathbb{P}^2$，$L$为经过$p$的直线。若$L$不是$F$的分量，设$r$为形式$F|_L$在$p$处的零的阶；若$F(p) \neq 0$，则$r = 0$。

1. 若$L$不是$F$的分量，则$m_p(F) \le r \le d$。有$r = m_p(F)$当且仅当$L$不是$F$在$p$处的切线。
2. 若$L$是$F$的分量，则$L$是$F$在其每个点处的切线。
3. 如果$q \ne p$是$L$和$m_p(F) + m_q(F) > d$的第二个点，那么$L$是$F$的一个组成部分。
4. 若$p$是$F$的光滑点，$F$无重因式且$L$不是其组成部分，则$r = \operatorname{ord}_p(L)$为线性形式$L$在$V(F)$上的阶数。
:::

::: proof
把$p$放在仿射部分的原点，并令$L$由点$(t\alpha, t\beta)$组成。当$m = m_p(F)$时，限制为
$$ f(t\alpha, t\beta) = t^m f_m(\alpha, \beta) + t^{m + 1} f_{m + 1}(\alpha, \beta) + \cdots . $$
所以它在$t = 0$处的阶至少为$m$，当且仅当$f_m(\alpha, \beta) \ne 0$时恰为$m$，即当$L$不是切线时。二元变量的非零形式若次数为$d$，其零点的阶至多为$d$。这证明了 1。若$L$是分量，则所有$f_j(\alpha, \beta)$都是$0$，特别地$f_m(\alpha, \beta)$。这证明了 2。在 3 中，若$L$不是分量，则次数为$d$的形式$F|_L$的零点总阶将大于$d$。

对于 4，设$\ell$为$L$在原点处的方程。环$R/(f, \ell)$是$R/(\ell) \cong k[t]_{(t)}$对$f(t\alpha, t\beta)$所生成理想的商，所以它在$k$上的维数为$r$。它也是赋值环$R/(f)$对$\ell = u\pi^n$所生成理想的商，其中$n = \operatorname{ord}_p(\ell)$，$u$是单位，$\pi$是一致化元。其维数为$n$，因为每个商$\mathfrak{m}_p^i/\mathfrak{m}_p^{i + 1}$的维数为$1$。所以$r = n$。
:::

所以$m_p(F)$是经过$p$的直线与曲线相交的最小阶（@fig:pcrv-line-order）。

::: figure fig:pcrv-line-order {fig=g7-pcrv-line-order width=0.62}
$y^2 = x^3$的尖点处的直线。直线$y = cx$满足$c \neq 0$时，在尖点处的零点阶为$2$，并在$(c^2, c^3)$处与曲线再次相交。切线$y = 0$的零点阶为$3$，没有其他交点。
:::

第四部分把同一个数分别计入直线和曲线。第七章把这样的数赋予任意两条没有公共分量的曲线。

::: check chk:pcrv-order
1. 设$C$为抛物线$y = x^2$，$p$为原点。求$x$、$y$、$y - x$和$y^3 - x^5$在$p$处的阶数。
2. 一条曲线$F$的次数为$4$，且有两个三重点。证明$F$有一条直线作为其组成部分。
3. 证明@thm:pcrv-dvr对原点处的尖点$y^2 = x^3$为何失效？
:::
