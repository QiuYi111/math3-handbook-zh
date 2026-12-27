---
title: 圆的反演
---

关于直线的反射固定该直线并交换它的两侧。圆的反演也是如此：它固定该圆，并交换圆内与圆外。

::: definition def:pdh-inversion (圆的反演)
设$C$是圆心为$O$、半径为$r$的圆。**关于圆的反演**$C$把每个点$P \ne O$映射到从$O$出发经过$P$的射线上的点$P'$，使得
$$OP \cdot OP' = r^2.$$
我们记作$\iota_C$；当$C$的圆心为$a$、半径为$r$时，记作$\iota_{a,r}$。
:::

::: lean def:pdh-inversion
:::

圆$C$上的点不动；圆$C$内的点变到圆外；靠近$O$的点变到很远处。又因为$OP' \cdot OP = r^2$也成立，所以$\iota_C(P') = P$，因此$\iota_C \circ \iota_C$是恒等变换。圆心没有像点。我们在平面上添加一个点$\infty$，并规定$\iota_C(O) = \infty$和$\iota_C(\infty) = O$。于是$\iota_C$是$\mathbb{C} \cup \{ \infty \}$的一个双射。

## 公式

在复平面上，从$a$出发经过$z$的射线由满足$t > 0$的点$a + t(z - a)$组成。

::: proposition prop:pdh-inversion-complex (复数形式的反演)
圆心为$a$、半径为$r$的圆的反演是
$$\iota_{a,r}(z) = a + \frac{r^2}{\overline{z} - \overline{a}}.$$
:::

::: proof
像点是$a + t(z - a)$，其中$t > 0$且$t |z - a|^2 = r^2$。所以$t = r^2 / |z - a|^2$。由@prop:cx-conj-rules得$|z - a|^2 = (z - a)(\overline{z} - \overline{a})$，所以$t(z - a) = r^2 / (\overline{z} - \overline{a})$。
:::

::: lean prop:pdh-inversion-complex
:::

对于单位圆，公式是$\iota_{0,1}(z) = 1 / \overline{z}$。映射$s(z) = a + rz$是相似变换（@prop:ipl-complex-form），并且
$$\iota_{a,r} = s \circ \iota_{0,1} \circ s^{-1},$$
因为$s(1 / \overline{w})$与$w = (z - a)/r$相等，结果是$a + r^2 / (\overline{z} - \overline{a})$。

## 圆与直线作为一族图形

经过$O$的直线在$\iota_C$下映射为自身。不经过$O$的直线映射为圆，如@fig:pdh-inversion所示。为了把直线和圆一起处理，我们给它们统一方程。

::: definition def:pdh-generalized-circle (广义圆)
**广义圆**是平面上满足下式的点$z$的集合：
$$A |z|^2 + \overline{B} z + B \overline{z} + C = 0,$$
其中$A$和$C$是实数，$B$是复数，且$|B|^2 > AC$。当$A = 0$时，我们添加点$\infty$。
:::

::: lean def:pdh-generalized-circle
:::

三元组$(A, B, C)$在设定下被固定为一个实数因子以外的$0$。若$A \ne 0$，则除以$A$。经$|z + B/A|^2 = |z|^2 + (\overline{B} z + B \overline{z})/A + |B|^2/A^2$后，方程变为
$$\Big| z + \frac{B}{A} \Big|^2 = \frac{|B|^2 - AC}{A^2},$$
圆心为$-B/A$、半径为$\sqrt{|B|^2 - AC} / |A|$的圆。若$A = 0$，则$B \ne 0$，方程是$2 \operatorname{Re}(\overline{B} z) + C = 0$，它是一条以$B$为法向量的直线。反之，圆$|z - c| = r$对应三元组$(1, -c, |c|^2 - r^2)$（@prop:plane-circle），并且每条直线都有$A = 0$的三元组。经过$0$的圆是$C = 0$的三元组。

::: theorem thm:pdh-inversion-circles (反演把圆映射为圆) {lean="none: Mathlib has the image of a sphere through the centre of an inversion, but not the image of each generalized circle"}
反演把每个广义圆映射为广义圆。对于单位圆，三元组$(A, B, C)$的像是三元组$(C, B, A)$。
:::

::: proof
设$\iota = \iota_{0,1}$，且设$w = \iota(z) = 1 / \overline{z}$，因此得$z = 1 / \overline{w}$。将此代入方程并乘以$|w|^2 = w \overline{w}$：
$$\frac{A}{|w|^2} + \frac{\overline{B}}{\overline{w}} + \frac{B}{w} + C = 0 \iff A + \overline{B} w + B \overline{w} + C |w|^2 = 0.$$
所以$w$在$(C, B, A)$上，且$|B|^2 > CA$仍然成立。点$0$和$\infty$也同样对应：$0$在$(A, B, C)$上当且仅当$C = 0$，此时$\infty$在其像上，而该像的第一项为$0$。对于其他圆，使用$\iota_{a,r} = s \circ \iota \circ s^{-1}$。相似变换把直线映射为直线，把圆映射为圆。
:::

经过中心$O$的圆变为一条不经过$O$的直线，不经过$O$的圆变为不经过$O$的圆，经过$O$的直线作为集合保持不变。

::: figure fig:pdh-inversion {fig=g2-pdh-inversion width=0.62}
单位圆中的反演。点$P$和它的像$P'$在从$O$出发的同一条射线上，并且$OP \cdot OP' = 1$。直线$\operatorname{Re} z = 1/2$变成过$O$的圆$|z - 1| = 1$，以$1.6 i$为圆心的小圆变成内部的一个圆。
:::

::: example ex:pdh-inversion-line (一条直线变成一个圆)
直线$\operatorname{Re} z = 1/2$是$z + \overline{z} - 1 = 0$，三元组为$(0, 1, -1)$。关于单位圆的反演得到$(-1, 1, 0)$，即$-|z|^2 + z + \overline{z} = 0$，也就是$|z - 1|^2 = 1$。直线上的点$1/2$和$1/2 \pm i/2$分别变到$2$和$1 \pm i$，它们在这个圆上。
:::

关于直线的反射具有相同形式的公式。对于直线$\overline{B} z + B \overline{z} + C = 0$，反射把$z$沿法向量$B$移动它到直线距离的两倍，简单计算得$z \mapsto -(B \overline{z} + C) / \overline{B}$。对于圆，@prop:pdh-inversion-complex与三元组$(1, -a, |a|^2 - r^2)$给出$-(B \overline{z} + C)/(\overline{z} + \overline{B})$。两者都是同一个公式的特例：映射
$$z \mapsto -\frac{B \overline{z} + C}{A \overline{z} + \overline{B}}$$
当$A \ne 0$时，它是关于三元组$(A, B, C)$的反演；当$A = 0$时，它是关于该直线的反射。从现在起，我们把关于直线的反射称为关于该直线的反演。

## 角度

::: theorem thm:pdh-inversion-angles (反演保持角度不变) {lean="none: Mathlib has the derivative of an inversion, but not the fact that it keeps angles"}
如果两条曲线在点$P \ne O$处相交成角$\theta$，则它们在反演下的像在点$\iota(P)$处相交成角$\theta$。反演会反转方向。
:::

::: proof
由相似变换$s$，只需考虑单位圆的情形。在实坐标下，$\iota(x) = x / |x|^2$。其偏导数为
$$\frac{\partial}{\partial x_j} \frac{x_i}{|x|^2} = \frac{\delta_{ij}}{|x|^2} - \frac{2 x_i x_j}{|x|^4},$$
所以$x$处的导数是矩阵$|x|^{-2} (I - 2 u u^{\mathsf{T}})$，其中$u = x / |x|$。矩阵$I - 2 u u^{\mathsf{T}}$是关于过$0$且垂直于$u$的直线的反射。它保持两个切向量之间的夹角，行列式为$-1$，而因子$|x|^{-2} > 0$不改变这一点。
:::

该证明也展示了反演如何拉伸长度。在$x$附近，它将短长度乘以$|x|^{-2}$，而在$\iota_{a,r}$处乘以$r^2 / |z - a|^2$。我们在@sec:pdh-metric中应用了这一点。

## 正交圆

::: definition def:pdh-orthogonal-circles (正交圆)
若两个圆在点$P$相交，且它们在$P$处的切线互相垂直，则称它们为**正交圆**。一条直线与一个圆正交，当且仅当该直线经过圆心。
:::

::: lean def:pdh-orthogonal-circles
:::

::: lemma lem:pdh-power-of-point (正交圆与点的幂) {lean="none: this library has not stated it yet"}
设圆$C_1$和$C_2$的圆心分别为$O_1$、$O_2$，半径分别为$r_1$、$r_2$。下列条件等价。

1. $C_1$和$C_2$是正交的。
2. $O_1 O_2^2 = r_1^2 + r_2^2$.
3. $O_1$关于$C_2$的幂是$r_1^2$。

对于两个广义圆的三元组$(A_1, B_1, C_1)$和$(A_2, B_2, C_2)$，它们正交当且仅当$2 \operatorname{Re}(B_1 \overline{B_2}) = A_1 C_2 + A_2 C_1$。
:::

::: proof
设$C_1$与$C_2$相交于$P$。$C_2$在$P$处的切线与$O_2 P$垂直（@thm:cir-tangent-radius）。因此，两条切线互相垂直，当且仅当$O_2 P$沿着$C_1$的切线方向，即当$O_1 P \perp O_2 P$。根据勾股定理及其逆定理，这就是第2部分。若第2部分成立，则$|r_1 - r_2| < O_1 O_2 < r_1 + r_2$，所以两圆确实相交。第3部分是第2部分应用于@def:cir-power关于$O_1 O_2^2 - r_2^2$的幂。对于$A_1 = A_2 = 1$的三元组，圆心是$-B_1$和$-B_2$，第2部分给出$|B_1 - B_2|^2 = |B_1|^2 - C_1 + |B_2|^2 - C_2$，即$2 \operatorname{Re}(B_1 \overline{B_2}) = C_1 + C_2$。在直线情形$A_1 = 0$下，它说的是这条直线经过中心$-B_2$。
:::

单位圆是三元组$(1, 0, -1)$。广义圆$(A, B, C)$与它正交当且仅当$0 = -A + C$，即当$A = C$。这些是下个定理中的圆，画在@fig:pdh-orthogonal中。

::: theorem thm:pdh-orthogonal-fixed (正交圆保持不变) {lean="none: this library has not stated it yet"}
设$C$是以$O$为圆心的圆。

1. 反演$\iota_C$把每个与$C$正交的圆都映射到自身。
2. 如果$P \ne O$不在$C$上，那么每一个经过$P$和$\iota_C(P)$的圆都与$C$正交。
:::

::: proof
1. 设$D$与$C$正交。由@lem:pdh-power-of-point可知，点$O$关于$D$的幂是$r^2 > 0$，所以$O$在$D$外。设$P$在$D$上。直线$OP$与$D$交于$P$和另一点$Q$，当直线为切线时，$Q = P$。由@prop:cir-power可知，$OP \cdot OQ = r^2$。因为$O$在$D$外，所以$Q$在从$O$出发经过$P$的射线上。因此$Q = \iota_C(P)$，且$\iota_C$把$D$映射到$D$。因为$\iota_C$是自己的逆，它把$D$映射到$D$。
2. 设$D$经过$P$和$P' = \iota_C(P)$。点$P$和$P'$在同一条从$O$出发的射线上，所以$O$在$D$外，且由@prop:cir-power可知，$O$的幂是$OP \cdot OP' = r^2$。所以由@lem:pdh-power-of-point可知，$D$与$C$正交。
:::

::: figure fig:pdh-orthogonal {fig=g2-pdh-orthogonal width=0.6}
三个与单位圆$C$正交的圆。在交点处，两圆的半径互相垂直，所以$O_1 O^2 = 1 + r_1^2$。过$P$和$P' = \iota_C(P)$的圆是其中一个，$\iota_C$把其中每个圆都映射到自身。
:::

::: check chk:pdh-inversion
1. 求$2 + 2i$关于单位圆的反演像。
2. 求圆$|z - 2| = 1$在单位圆下的反演像。
3. 圆$|z| = 1$和$|z - 2| = \sqrt{3}$正交吗？
:::
