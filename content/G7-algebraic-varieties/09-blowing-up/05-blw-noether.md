---
title: 无穷接近的点
---

## 一点之上之点

::: definition def:blw-near (无穷接近的点) {lean="none: Mathlib has no blow-ups of surfaces at points with their exceptional curves, so infinitely near points have no statement there"}
设$p$是曲面$S$的一个光滑点。$p$的**无穷近点**是链$q_0 = p, q_1, \dots, q_n$末端的点$q_n$$n \ge 1$。这里$S_0 = S$，曲面$S_{i + 1}$是曲面$S_i$在$q_i$处的吹胀，而$q_{i + 1}$是这个吹胀的例外曲线上的一点。
:::

设$F$为非零形式，允许有重复因子。我们沿链传递$F$的方程。在以$q_i$为原点的坐标下，我们除以$x$或$y$的幂，如@eq:blw-strict所示。$m_q(F)$（无穷近点$q$处的*乘数*）是最后严格变换在该点的重数。我们说$q$*位于*$F$上，如果$m_q(F) \ge 1$成立。由@prop:blw-strict、$m_{q_1}(F) \le m_p(F)$可知，重数沿链不会增加。

## 诺特公式

由@prop:bzt-multiplicities可知，$i_p(F, G)$至少为$m_p(F)m_p(G)$。无穷近点给出了精确的差值。

::: theorem thm:blw-noether (诺特公式) {lean="none: Mathlib has no infinitely near points and no Bezout's theorem, so Noether's formula has no statement there"}
设$F$和$G$是$k[x, y, z]$中的非零形式，且$p \in \mathbb{P}^2$是它们没有公共因子的点。则
$$ i_p(F, G) = \sum_q m_q(F)\,m_q(G) , $$ {#eq:blw-noether}
其中$q$遍历$p$及其无穷近点。仅有有限项不是$0$。
:::

::: proof
设$p$为仿射平面的原点，设$f, g$为方程，$m, m'$为它们在$p$处的重数。若$m = 0$，则$p$及其无穷近点不在$F$上，且两边均为$0$。同样的结论适用于$m' = 0$。设$m, m' \ge 1$。我们可以假设$x = 0$不是$f$的切线，并使用@lem:blw-ring；该引理允许重复因子。由于$f$与$g$通过$p$没有公共因子，$g$的类在$\mathcal{O} = R/(f)$中不是零因子。在$\mathcal{O}_1$中，由@eq:blw-strict得$g = x^{m'}g_1$。乘以$x$在$\mathcal{O}_1$上是单射，所以
$$ i_p(f, g) = \dim \mathcal{O}_1/g\mathcal{O}_1 = \dim \mathcal{O}_1/x^{m'}\mathcal{O}_1 + \dim \mathcal{O}_1/g_1\mathcal{O}_1 . $$
由引理第3部分，第一项为$m'm$。第二项是$p$上方各点$q$所对应数$\dim \mathcal{O}_q/g_1\mathcal{O}_q = i_q(f_1, g_1)$之和。因此
$$ i_p(f, g) = mm' + \sum_{q \in E}i_q(f_1, g_1) . $$ {#eq:blw-noether-step}
由于$mm' \ge 1$，所有数$i_q(f_1, g_1)$都小于$i_p(f, g)$。所以$f_1$与$g_1$通过$q$没有公因子，只有有限个这些数不是$0$，而由对$i_p(f, g)$的归纳可得定理。
:::

特别地，$i_p(F, G) = m_p(F)m_p(G)$当且仅当$E$上没有点在两条严格变换上。由@prop:blw-strict，这意味着$F$与$G$在$p$处没有公切线。两条在$p$处光滑的曲线有一个公共点链，其中共含$n$个公共点（包含$p$），当且仅当$i_p(F, G) = n$。

::: example ex:blw-two-cusps (两个尖点)
设$\operatorname{char} k \ne 2$。尖点$y^2 = x^3$和$y^2 = 2x^3$在原点处的交数为$6$，因为$(y^2 - x^3, y^2 - 2x^3) = (y^2, x^3)$。重数说明了这个数来自哪里（@fig:blw-noether）。在原点处有$2 \cdot 2$。在坐标系$y = xy_1$中，严格变换是抛物线$x = y_1^2$和$2x = y_1^2$。它们与$E$相切，并且彼此在一点$q_1$相切，该点处两条曲线的重数均为$1$。我们以$x = x_1y_1$吹胀$q_1$，得到直线$y_1 = x_1$和$y_1 = 2x_1$。它们在另一点$q_2$相交，且在该点方向不同。因此$6 = 2 \cdot 2 + 1 \cdot 1 + 1 \cdot 1$。
:::

::: figure fig:blw-noether {fig=g7-blw-noether width=0.95}
@ex:blw-two-cusps的两个尖点，一次吹胀后的严格变换，以及两次吹胀后的严格变换。数字是公共点$p$、$q_1$和$q_2$处重数的乘积。粗线是例外曲线：第二幅图中有一条，最后一幅图中是两条坐标轴。
:::

::: check chk:blw-noether
1. 求尖点$y^2 = x^3$与直线$y = 0$的公共无穷近点，并验证@eq:blw-noether。
2. 曲线$y = x^2$和$y = x^2 + x^5$在原点相交。按本节的计法，它们有多少个公共点？
3. 设$F$和$G$在$p$处有通常的$m$重点，且有相同的$m$条切线，并设$i_p(F, G)$为有限。证明$i_p(F, G) \ge m^2 + m$。
:::
