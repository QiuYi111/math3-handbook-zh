---
title: 初步推论
---

## 光滑曲线是不可约的

第六章通过维数证明了下一个结果（@exr:pcrv-product）。

::: corollary cor:bzt-smooth-irreducible (光滑曲线是不可约的) {lean="none: Mathlib has no Bezout's theorem for plane curves, which shows that two components meet in a singular point"}
设$F$是次数至少为$1$的微分形式，且对$V(F)$上的每一点$p$都有$m_p(F) = 1$。则微分形式$F$不可约，代数簇$V(F)$也不可约。特征任意。
:::

::: proof
假设$F = GH$，其中各因子的次数至少为$1$。曲线$G$和$H$有公共点$p$：若它们没有公因式，则由@thm:bzt-bezout可知这一点；否则，它们的公共分量上的每一点都是公共点。于是$m_p(F) = m_p(G) + m_p(H) \ge 2$（@exr:pcrv-product），这与假设矛盾。因此$F$不可约，再由@eq:pcrv-ideal知$V(F)$也不可约。
:::

在仿射平面中这不对：曲线$y(y - 1) = 0$是光滑的，它的两条直线在无穷远处相交。

## 奇点数

点$p$的贡献是$\frac{1}{2}m_p(m_p - 1)$：二重点为$1$，三重点为$3$。

::: proposition prop:bzt-singular-bound (奇点数的界) {lean="none: Mathlib has no Bezout's theorem and no count of the conditions of multiple points, which this bound needs"}
设$F$是次数为$d$的不可约曲线，特征任意。记$m_p = m_p(F)$。则
$$ \sum_{p \in V(F)} \tfrac{1}{2}m_p(m_p - 1) \;\le\; \tfrac{1}{2}(d - 1)(d - 2) . $$
:::

::: proof
当$d = 1$时，两边都是$0$。设$d \ge 2$，并设$N$为左边的式子；由@prop:pcrv-finite-singular可知这是一个有限和。我们用两条次数为$d - 1$的曲线截$F$。第一条曲线给出$N$的一个粗略上界，这个上界使我们能够选取第二条曲线。

*一个导数。* $F$的三个一阶导数中至少有一个不是$0$。否则，$k$的特征$c$为正，且$F$中所有指数都能被$c$整除。那么$F$是$c$次幂，因为每个系数在$k$中都有$c$次根。这与$F$不可约矛盾。取一个一阶导数$F' \ne 0$。它的次数为$d - 1$，所以不可约的$F$不整除它，二者没有公因式。在每一点$p$处有$m_p(F') \ge m_p - 1$。当$p = [a : b : 1]$时，由$f$在$p$处的泰勒展开，这对$\partial F/\partial x$和$\partial F/\partial y$成立。当$\partial F/\partial z$时，它由$z = 1$处的欧拉恒等式推出。由@thm:bzt-bezout和@prop:bzt-multiplicities
$$ d(d - 1) = \sum_p i_p(F, F') \ge \sum_p m_p(m_p - 1) = 2N . $$

*一条更好的曲线。* 令$n = \frac{1}{2}(d - 1)(d + 2) - N$。则$n \ge \frac{1}{2}(d - 1)(d + 2) - \frac{1}{2}d(d - 1) = d - 1 \ge 1$。选取$F$的$n$个光滑点$q_1, \dots, q_n$。这是可能的，因为$V(F)$是无限的，且只有有限个奇点。考虑次数为$d - 1$的形式$G$，满足
$$ m_p(G) \ge m_p - 1 \ \text{ at the singular points } p \text{ of } F , \qquad G(q_1) = \dots = G(q_n) = 0 . $$
由@prop:pcrv-conditions可知，这些点至多给出$N + n = \frac{1}{2}(d - 1)(d + 2)$个线性条件，且$\dim S_{d - 1} = \frac{1}{2}d(d + 1) = N + n + 1$。因此存在这样的形式$G \ne 0$。它的次数小于$d$，所以同样与$F$没有公因式。现在
$$ d(d - 1) = \sum_p i_p(F, G) \ge \sum_p m_p(m_p - 1) + n = 2N + n = N + \tfrac{1}{2}(d - 1)(d + 2) . $$
因此$N \le d(d - 1) - \frac{1}{2}(d - 1)(d + 2) = \frac{1}{2}(d - 1)(d - 2)$。
:::

证明中两处用到$F$不可约：次数更小的曲线不能含有$F$的一部分。一般情形下，这个界不成立。三条两两相交于三个不同点的直线满足$N = 3$和$\frac{1}{2}(d - 1)(d - 2) = 1$。@exr:bzt-reducible-bound给出了这类曲线的正确界。对不可约曲线，等号可以取到，例如有一个$d - 1$重奇点时（@prop:pcrv-monoid）。在第九章中，两边之差就是具有普通多重点的曲线的亏格。

## 数拐点

由第六章可知，拐点是曲线与其海森曲线的公共点。因此我们可以数出它们。

::: corollary cor:bzt-flexes (拐点数) {lean="none: Mathlib has no Bezout's theorem and no intersection numbers of a curve with its Hessian, so the count of flexes has no statement there"}
设$\operatorname{char} k = 0$，并设$F$是次数为$d \ge 2$的光滑曲线。对$p \in V(F)$，设$T_p$为切线。则对每个$p \in V(F)$有$i_p(F, h_F) = i_p(F, T_p) - 2$，且
$$ \sum_{p \in V(F)} \bigl(i_p(F, T_p) - 2\bigr) = 3d(d - 2) . $$
所以$F$有$3d(d - 2)$个拐点，其中拐点$p$按$i_p(F, T_p) - 2$次计算。
:::

当$d = 1$时，公式给出$-3$；而按定义，直线上的每一点都是拐点。

::: proof
由@cor:bzt-smooth-irreducible可知$F$不可约，所以$T_p$不是分支，且$n = i_p(F, T_p)$有限。由@eq:pcrv-hessian-change可以选取坐标，使$p = [0 : 0 : 1]$和$T_p : y = 0$。令$f = F(x, y, 1)$，并用$f_x$、$f_{xy}$等表示它的导数。

*曲线上的海森式。* 在$z = 1$处取$H(F)$。将第一行的$x$倍和第二行的$y$倍加到第三行，再对列做同样的操作。由$F$及其一阶导数的欧拉恒等式，得到
$$ h_F(x, y, 1) = \det \begin{pmatrix} f_{xx} & f_{xy} & (d - 1)f_x \\ f_{xy} & f_{yy} & (d - 1)f_y \\ (d - 1)f_x & (d - 1)f_y & d(d - 1)f \end{pmatrix} . $$
所以在曲线上，即$f = 0$时，
$$ h_F(x, y, 1) = -(d - 1)^2\bigl(f_{xx}f_y^2 - 2f_{xy}f_xf_y + f_{yy}f_x^2\bigr) . $$ {#eq:bzt-hessian-affine}

*次数。* 直线$x = 0$不是切线，所以$x$是$p$处的素元。由@prop:tspc-power-series，局部环$\mathcal{O}_{V(F), p}$嵌入$k[[x]]$。令$\varphi \in k[[x]]$为$y$的像。嵌入保持次数，所以$\varphi$的次数为$n$。现在对$f(x, \varphi(x)) = 0$求两次导数：
$$ f_x + f_y\varphi' = 0 , \qquad f_{xx} + 2f_{xy}\varphi' + f_{yy}\varphi'^2 + f_y\varphi'' = 0 . $$
将第二个方程乘以$f_y^2$，再利用第一个方程。@eq:bzt-hessian-affine中的括号化为$-f_y^3\varphi''$，所以$h_F(x, \varphi, 1) = (d - 1)^2f_y^3\varphi''$。这里$f_y(0, 0) \ne 0$，因为$p$是光滑的，切线为$y = 0$。在特征$0$下，$\varphi''$的阶为$n - 2$。因此$\operatorname{ord}_p(h_F) = n - 2$，由@prop:bzt-order可知它等于$i_p(F, h_F)$。

*求和。* 特别地，$h_F$在$V(F)$上不恒为$0$。当$d = 2$时，它是非零常数，公式两边都是$0$。当$d \ge 3$时，它是次数为$3(d - 2)$的形式，$F$不整除它，由@thm:bzt-bezout得到总和$3d(d - 2)$。
:::

三次曲线与其切线的交数为$i_p(F, T_p) \le 3$。所以特征为$0$的光滑三次曲线恰有九个不同的拐点，如@ex:pcrv-fermat的曲线。光滑四次曲线有$24$个拐点（计重数）。当$x^4 + y^4 + z^4$时，海森式等于常数乘以$x^2y^2z^2$。它与四次曲线交于$12$个点，每点计两次。因此@fig:bzt-flexes的四次曲线有$24$个不同的拐点。

::: figure fig:bzt-flexes {fig=g7-bzt-flexes width=0.95}
左图是四次曲线$(x^2 + 4y^2 - 4z^2)(4x^2 + y^2 - 4z^2) = -\frac{1}{2}z^4$在$z = 1$部分的实点，以及它的$8$个实拐点。右图是$24$个拐点处$x^2$的六个值，每个值对应四个拐点$[\pm x : \pm y : 1]$。其中四个值为复数，所以左图省略了$16$个拐点。
:::

::: check chk:bzt-consequences
1. 一个不可约五次曲线有一个三重点。它最多可以有多少个二重点？
2. @cor:bzt-flexes的证明在哪里用到特征$0$？考察特征$3$下的$yz^3 = x^2z^2 + x^4$。
3. 光滑五次曲线$\mathbb{C}$有多少个拐点（计重数）？
:::
