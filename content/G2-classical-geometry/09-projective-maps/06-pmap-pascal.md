---
title: 极线与帕斯卡定理、布里安松定理
---

一条圆锥曲线给出一个从点到直线的映射。通过这种映射，圆锥曲线的切线构成对偶平面中的一个圆锥曲线，每一个关于圆锥曲线上点的定理都对应一个关于其切线的定理。在本节中，$F$是一个具有$1 + 1 \ne 0$的域，$C = C_S$是投影平面中的一个圆锥曲线。

::: definition def:pmap-polar (极坐标)
**极线**的点$P = [p]$关于$C_S$是坐标为$[Sp]$的直线。它是所有满足$p^{\mathsf T} S x = 0$的点$[x]$的集合。
:::

::: lean def:pmap-polar
:::

由于$S$可逆，每条直线都是恰好一个点的极线：直线$[l]$是点$[S^{-1} l]$的极线。

::: proposition prop:pmap-polar-symmetry (极线与切线) {lean="none: this library has not stated it yet"}
1. 点 $Q$ 在点 $P$ 的极线上当且仅当 $P$ 在点 $Q$ 的极线上。
2. 如果$P$在$C$上，其极线仅与$C$相交于$P$，且过$P$的任意其他直线均与$C$相交于另一点。因此，$P$的极线是$P$处的切线。
3. 若$P$不在$C$上，且其极线交$C$于$T_1$和$T_2$，则$PT_1$与$PT_2$分别为$T_1$和$T_2$处的切线。
:::

::: proof
第一部分成立是因为$S$具有对称性：$p^{\mathsf T} S q = q^{\mathsf T} S p$。

第二部分，设$Q = [q] \ne P$。直线$PQ$上除$P$外的点为$[\lambda p + q]$，和
$$(\lambda p + q)^{\mathsf T} S (\lambda p + q) = 2\lambda\, p^{\mathsf T} S q + q^{\mathsf T} S q,$$
因为$p^{\mathsf T} S p = 0$。若$p^{\mathsf T} S q \ne 0$，则$\lambda$的一个值对应$C$上的另一个点。若$p^{\mathsf T} S q = 0$，则直线$PQ$是$P$的极线。那么$q^{\mathsf T} S q \ne 0$。否则该形式在由$p$和$q$张成的平面$U$上恒为零，所以$U$位于其自身的正交空间$U^{\perp}$中，该正交空间的维数为$1$。因此，极线仅与$C$相交于$P$。

对于第3部分，$T_1$位于$P$的极线上，因此由第1部分可知，$P$位于$T_1$的极线上。这是在$T_1$处的切线，由第2部分可知。对于$T_2$也成立。
:::

对于单位圆，当满足$S = \operatorname{diag}(1, 1, -1)$时，点$(p_1, p_2)$的极线是直线$p_1 x + p_2 y = 1$。当点在圆外时，其极线是@fig:pmap-polar的$T_1T_2$。当点在圆上时，其极线是切线，如第2部分所述。当点为圆心时，其极线是无穷远线。

::: figure fig:pmap-polar {fig=g2-pmap-polar width=0.55}
点$P$在圆外的极线。从$P$引出的两条切线接触圆于$T_1$和$T_2$，点$P$的极线是直线$T_1T_2$。
:::

六个不同的圆锥曲线上的点$A, B, C, D, E, F$，按此顺序排列，构成一个六边形，如@fig:pmap-pascal所示，其边为$AB$、$BC$、$CD$、$DE$、$EF$和$FA$。边$AB$与$DE$相对，$BC$与$EF$相对，$CD$与$FA$也相对。两条对边是不同的直线，因为一条直线与圆锥曲线最多相交于两个点。

::: theorem thm:pmap-pascal (帕斯卡定理) {lean="none: the proof is long and is left to a later pass"}
设$A, B, C, D, E, F$为一条射影圆锥上的六个不同的点。则点$X = AB \cap DE$、$Y = BC \cap EF$和$Z = CD \cap FA$共线。
:::

::: proof
由@thm:pmap-conic-normal-form可知，可取锥面$xz = y^2$，其上的点$p(s) = [1 : s : s^2]$为$s \in F$与$p(\infty) = [0 : 0 : 1]$的@prop:pmap-conic-parametrization。一个可逆的$2 \times 2$矩阵作用于$[s:t]$，并由此通过$F^3$的线性变换作用于$[s^2 : st : t^2]$。此变换是可逆的，并将锥面映射到自身。由@thm:pmap-three-points可知，它可以将锥面上任意三点移动到另一组任意三点。因此，我们可以取$A = p(\infty)$、$B = p(0)$和$C = p(1)$，以及$D = p(d)$、$E = p(e)$和$F = p(f)$。

对于有限$s \ne t$，经过$p(s)$和$p(t)$的直线是$[st : -(s + t) : 1]$，经过$p(s)$和$p(\infty)$的直线是$[s : -1 : 0]$。你可以通过代入法验证两者。对边的交点是
$$X = [1 : 0 : -de], \quad Y = [e + f - 1 : ef : ef], \quad Z = [1 : f : f + df - d].$$
沿第一行展开矩阵的行列式：
$$1 \cdot \big(ef(f + df - d) - ef \cdot f\big) - de\big((e + f - 1)f - ef\big) = def(f - 1) - def(f - 1) = 0.$$
所以$X$、$Y$和$Z$共线。
:::

::: figure fig:pmap-pascal {fig=g2-pmap-pascal width=0.85}
帕斯卡定理：六个点在椭圆上。六边形$ABCDEF$自相交。其三组对边分别交于$X$、$Y$和$Z$，这三个点共线。
:::

我们称@thm:pmap-pascal为**帕斯卡定理**，经过$X$、$Y$和$Z$的直线称为该六边形的帕斯卡线。帕斯卡十六岁时在圆上发现了这个定理，随后通过投影方法将其推广到所有二次曲线@pascal1640。若将二次曲线替换为两条直线，其中$A$、$C$、$E$位于一条直线上，$B$、$D$、$F$位于另一条直线上，则相同的结论即为帕普斯定理。我们在@thm:rpp-pappus中证明了它。在$\mathbb{R}$处，可通过@exr:pmap-pappus中的极限过程从帕斯卡定理重新得到它。

一条直线$[l]$与$C_S$相切，当且仅当$l = Sp$对$C_S$上的点$[p]$成立。由于$p = S^{-1}l$，这意味着$l^{\mathsf T} S^{-1} l = 0$。因此，$C_S$的切线在对偶平面中构成二次曲线$C_{S^{-1}}$。帕斯卡定理的对偶现在成为一条独立的定理，绘于@fig:pmap-brianchon中。

::: theorem thm:pmap-brianchon (布里安松定理) {lean="none: the proof needs the theorem of Pascal and duality for conics, which this library has not stated yet"}
设$a_1, \dots, a_6$为一个射影圆锥的六个不同的切线，设$V_i = a_i \cap a_{i+1}$，且$a_7 = a_1$。则直线$V_1V_4$、$V_2V_5$和$V_3V_6$共点。
:::

::: proof
直线$a_1, \dots, a_6$经过二次曲线$C_{S^{-1}}$在对偶平面中的六个点。将@thm:pmap-pascal应用于该六边形$a_1 a_2 \cdots a_6$。其边是点$V_i$。对边的交点是直线$V_1V_4$、$V_2V_5$和$V_3V_6$，且它们共线于对偶平面中的一条直线。也就是说，它们通过一个公共点。
:::

::: figure fig:pmap-brianchon {fig=g2-pmap-brianchon width=0.6}
布兰查德定理：椭圆的六条切线构成一个六边形，其顶点为$V_1, \dots, V_6$。三条对角线$V_1V_4$、$V_2V_5$和$V_3V_6$共点。
:::

兰兰于1806年通过取帕斯卡图形的极线[@brianchon1806]发现了他的定理。这比帕斯卡晚了150多年，是双重性应用的最早实例之一。

::: check chk:pmap-pascal
1. 求点$(0, 3)$关于单位圆的极线。
2. 对于哪些点 $P$，点 $P$ 的极线是图表 $z = 1$ 中的无穷线，关于圆锥曲线 $xz = y^2$？
3. 在$\mathbb{F}_5$上，有多少个不同的点构成的六边形，作为六个点的有序列表？
:::
