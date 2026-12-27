---
title: 射影闭包
---

## 齐次化

$\mathbb{A}^n \cong U_0$中的仿射簇在$\mathbb{P}^n$中有闭包。为了求出它的方程，我们需要@prop:pvar-pieces证明中出现的那些齐次形式。

::: definition def:pvar-homogenization (齐次化)
设$f \in k[x_1, \dots, x_n]$是非零的，次数为$d$。$f$的**齐次化**是如下齐次形式：
$$ f^{\mathrm{h}} = x_0^d \, f\!\left( \frac{x_1}{x_0}, \dots, \frac{x_n}{x_0} \right) \in S_d . $$
齐次形式$F \in S$的**去齐次化**是多项式$F(1, x_1, \dots, x_n)$。
:::

::: lean def:pvar-homogenization
:::

实际做时，给$f$的每个单项式乘上$x_0$的适当次幂，使其次数升到$d$。对于$f = x_2 - x_1^2$，我们得到$f^{\mathrm{h}} = x_0x_2 - x_1^2$。在坐标字母为$x, y, z$的平面上，补充的变量是$z$，$y^2 - x^3 + x$的齐次化是$y^2z - x^3 + xz^2$。

::: lemma lem:pvar-homogenization (齐次化的规则) {lean="none: the rules for homogenization and dehomogenization need the degrees of the terms of products of multivariate polynomials, which Mathlib does not give as a short proof"}
设$f$和$g$是$k[x_1, \dots, x_n]$中的非零多项式，设$F \ne 0$是$S$中的非零齐次形式。

1. $f^{\mathrm{h}}$的去齐次化是$f$，且$x_0$不整除$f^{\mathrm{h}}$。
2. 如果$f$是$F$的去齐次化，则$F = x_0^e f^{\mathrm{h}}$，其中$x_0^e$是能整除$F$的$x_0$的最高次幂。
3. $(fg)^{\mathrm{h}} = f^{\mathrm{h}} g^{\mathrm{h}}$.
:::

::: proof
@exr:pvar-homogenize-product证明了第3部分。

1. 将$x_0 = 1$代入定义。次数为$d$的$f$的单项式不含因子$x_0$，因此$x_0 \nmid f^{\mathrm{h}}$。
2. 写$F = \sum_j x_0^j F_j$，其中$F_j$是$x_1, \dots, x_n$中次数为$\deg F - j$的齐次形式。$F_j$的次数各不相同，所以$f = \sum_j F_j$不为$0$，且$F_e \ne 0$使$\deg f = \deg F - e$的指数取到最小值$e$。这个$x_0^e$是$F$中$x_0$的最高次幂。现在有$f^{\mathrm{h}} = \sum_j x_0^{\deg f - (\deg F - j)} F_j = \sum_j x_0^{j - e} F_j$，且$x_0^e f^{\mathrm{h}} = F$。
:::

## 仿射代数簇的闭包

::: definition def:pvar-closure (射影闭包)
设$X \subseteq \mathbb{A}^n$为一个仿射簇。借助$\mathbb{A}^n = U_0 \subseteq \mathbb{P}^n$，$X$的**射影闭包**$\overline{X}$是$X$在$\mathbb{P}^n$中的闭包。$\overline{X}$中满足$x_0 = 0$的点称为$X$的无穷远点。
:::

::: lean def:pvar-closure
:::

::: theorem thm:pvar-closure (闭包的方程) {lean="none: Mathlib has no projective closure of an affine variety and no homogenization of an ideal, so the equations of the closure have no statement there"}
设$X \subseteq \mathbb{A}^n$为一个仿射簇，设$J \subseteq S$是由所有满足$f \in I(X)$$f \ne 0$的$f^{\mathrm{h}}$生成的理想。则$I(\overline{X}) = J$且$\overline{X} = V(J)$。此外$\overline{X} \cap \mathbb{A}^n = X$。
:::

::: proof
设$F \ne 0$为一个形式，其去齐次化为$f$。由@lem:pvar-homogenization可知，$F = x_0^ef^{\mathrm{h}}$。在$\mathbb{A}^n$上的点$(a_1, \dots, a_n)$处，形式$F$为零当且仅当$f(a_1, \dots, a_n) = 0$。因此，$F$在$X$上消失当且仅当$f \in I(X)$。此时，$F \in J$成立。反之，$J$的每一个生成元$f^{\mathrm{h}}$都在$X$上消失。所以，$J$中的形式正是在$X$上消失的形式。

$X$的闭包是包含$X$的所有闭集$V(T)$的交集。这些闭集就是使$T$中所有齐次形式都在$X$上为零的集合，即$T \subseteq J$。其中最小的是$V(J)$，所以$\overline{X} = V(J)$。在$X$上消失的齐次形式也在$\overline{X}$上消失，因为它的零点集是闭集。因此$\overline{X}$和$X$包含相同的齐次形式，即$J$中的那些。由于$I(\overline{X})$和$J$都由齐次形式生成，所以$I(\overline{X}) = J$。

最后设$a \in \mathbb{A}^n$在$V(J)$中。则对每一个$f \in I(X)$，有$f(a) = f^{\mathrm{h}}(1, a_1, \dots, a_n) = 0$，且$a \in X$，因为$X$是$I(X)$的零点集。
:::

只有一个方程时，不会出现这种问题，无穷远点来自最高次齐次项。

::: corollary cor:pvar-hypersurface-closure (超曲面的闭包) {lean="none: Mathlib has no projective closure of an affine variety, so the closure of a hypersurface and its points at infinity have no statement there"}
设$f \in k[x_1, \dots, x_n]$的次数为$d \ge 1$，设$f_d$为其次数为$d$的齐次部分。$V(f)$的射影闭包是$V(f^{\mathrm{h}})$。其无穷远点是满足$f_d(a_1, \dots, a_n) = 0$的点$[0 : a_1 : \dots : a_n]$。
:::

::: proof
设$f = c\,p_1^{m_1} \cdots p_r^{m_r}$，其中$p_i$是互不相同的不可约因子，并设$g = p_1 \cdots p_r$。则由@prop:avar-hypersurface得$I(V(f)) = (g)$。$(g)$中每个非零元素都是$hg$，其齐次化是$h^{\mathrm{h}}g^{\mathrm{h}}$。因此定理中的理想$J$是$(g^{\mathrm{h}})$。由乘积法则，$f^{\mathrm{h}} = c\,(p_1^{\mathrm{h}})^{m_1} \cdots (p_r^{\mathrm{h}})^{m_r}$与$g^{\mathrm{h}} = p_1^{\mathrm{h}} \cdots p_r^{\mathrm{h}}$有相同的零点。将$x_0 = 0$代入$f^{\mathrm{h}}$时，只有不含$x_0$的项保留，它们相加得$f_d$。
:::

::: example ex:pvar-closures (平面上的三个闭包)
这里，无穷远直线是$z = 0$。

- 抛物线$y = x^2$的闭包是$x^2 = yz$。由$z = 0$得$x^2 = 0$，所以唯一的无穷远点是$[0 : 1 : 0]$，即轴的方向。
- 双曲线$xy = 1$的闭包是$xy = z^2$。由$z = 0$得$xy = 0$。无穷远点是$[1 : 0 : 0]$和$[0 : 1 : 0]$，即两条渐近线的方向。
- 三次曲线$y = x^3$的闭包是$yz^2 = x^3$。由$z = 0$得$x^3 = 0$，唯一的无穷远点仍是$[0 : 1 : 0]$。
:::

抛物线与三次曲线在无穷远点有相同的点，但在该点附近看起来不同。在$y \ne 0$中，这个点是原点。通过$y = 1$，抛物线变为$z = x^2$，呈现出平滑的弧线。三次曲线变为$z^2 = x^3$，形成一个尖锐的点，称为*尖点*（@fig:pvar-cubic-infinity）。第五章说明了什么叫做光滑点，并指出尖点不是光滑点。

::: figure fig:pvar-cubic-infinity {fig=g7-pvar-cubic-infinity width=0.92}
曲线$yz^2 = x^3$分成两片。(a) 片$z = 1$：$y = x^3$的图像。(b) 片$y = 1$：曲线$z^2 = x^3$在无穷远点$[0 : 1 : 0]$附近的图像，该处有尖点。图中数字是各点$[t : t^3 : 1]$的$t$值，在 (b) 中它们为$(t^{-2}, t^{-3})$。
:::

::: example ex:pvar-two-ellipses (两个椭圆)
在$\mathbb{C}$上取$x^2 + 4y^2 = 4$和$4x^2 + y^2 = 4$。第一个方程的四倍减去第二个方程，得$15y^2 = 12$，所以$y^2 = \tfrac45$，进而$x^2 = 4 - \tfrac{16}{5} = \tfrac45$。两椭圆交于四点，这四点满足$x^2 = y^2 = \tfrac45$。在无穷远处，需要$x^2 + 4y^2 = 0$和$4x^2 + y^2 = 0$同时成立，这给出$x = y = 0$，没有点满足。因此两闭包交于四点，它们都是仿射平面中的实点。
:::

## 生成元不够用

@thm:pvar-closure要求对$I(X)$的*所有*元素做齐次化。当$I(X)$有多个生成元时，它们的齐次化可能定义一个更大的集合。

::: example ex:pvar-extra-line (一条不属于曲线闭包的直线)
设$X = \{ (t, t^2, t^3) : t \in k \}$，其位于$\mathbb{A}^3$中。理想$I(X)$由$x_2 - x_1^2$和$x_3 - x_1^3$生成：模掉这两个多项式后，每个多项式都是$x_1$的多项式；而对所有$x_1 = t$都为零的多项式是$0$。将生成元齐次化：
$$ x_0x_2 - x_1^2 , \qquad x_0^2x_3 - x_1^3 . $$ {#eq:pvar-two-generators}
若$x_0 = 0$，则两个方程都给出$x_1 = 0$。因此零点集包含整条直线$x_0 = x_1 = 0$，而这条直线不在$X$的闭包中。多项式$x_1x_3 - x_2^2$也属于$I(X)$（因为$t \cdot t^3 = (t^2)^2$），且它本身就是一个齐次形式。在这条直线$x_0 = x_1 = 0$上，它给出$x_2 = 0$。所以闭包在无穷远处至多有一个点，即$[0 : 0 : 0 : 1]$。@prop:pvar-twisted-cubic表明这个点在闭包中，并且该闭包是三个次数为$2$的齐次形式的零点集。
:::

求$I(X)$的足够多生成元的算法使用一个先比较次数的序下的 Gröbner 基 [@coxlittleoshea2015，第8章]。

::: check chk:pvar-closure
1. 将$y^2 = x^3 + x^2$齐次化，并求出无穷远点。
2. $y = x^4$的闭包在片$y \ne 0$中给出哪一条仿射曲线？
3. 给出一个齐次形式$F$，使得$V(F)$不是$V(F) \cap \mathbb{A}^2$的闭包。
:::
