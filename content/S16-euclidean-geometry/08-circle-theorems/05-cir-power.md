---
title: 相交弦与点的幂
---

圆的两条弦相交于点$P$。每条弦都被分成两段。在几张图上量一量：各段长度会变化，但一条弦的两段长度之积总等于另一条弦的两段长度之积。相似三角形（第6章）可以解释这一现象。

::: theorem thm:cir-intersecting-chords (相交的弦)
设$AB$和$CD$是圆的两条弦，相交于点$P$，使得$P$位于$A$与$B$之间，且位于$C$与$D$之间。则
$$PA \cdot PB = PC \cdot PD.$$
:::

@fig:cir-power(a) 显示了两条弦。

::: figure fig:cir-power {fig=s16-cir-power width=1.0}
(a) 相交的弦：$\triangle PAC \sim \triangle PDB$，所以$PA \cdot PB = PC \cdot PD$。(b) 从圆外一点引出的两条割线：$PA \cdot PB = PC \cdot PD$。(c) 一条切线和一条割线：$PT^2 = PA \cdot PB$。
:::

::: proof
看@fig:cir-power(a)中的三角形$PAC$和$PDB$。角$\angle APC$和角$\angle DPB$是对顶角，所以相等（@thm:prf-vertical-angles）。

点$A$和点$D$在直线$BC$的同一侧。确实，点$A$在射线$BP$上，因为点$P$在点$A$与点$B$之间；点$D$在射线$CP$上，因为点$P$在点$C$与点$D$之间。由@lem:prf-ray-one-side，二者都在直线$P$的同一侧。所以由@cor:cir-same-arc，弦$BC$所对的圆周角$\angle BAC$和$\angle BDC$相等，即$\angle PAC = \angle PDB$。

由AA（@thm:smr-aa），$\triangle PAC \sim \triangle PDB$，其中$P \to P$、$A \to D$、$C \to B$。对应边的比相等：$PA : PD = PC : PB$。两边相乘得$PA \cdot PB = PC \cdot PD$。
:::

::: example ex:cir-arch (拱的半径)
拱顶的石拱是圆的一部分。拱在地面处宽24 m，中间高4 m。求它的半径。设拱的两端为$A$和$B$，$M$为$AB$的中点。过$M$且垂直于$AB$的直线经过圆心（@thm:cir-chord-perp），与圆交于拱顶$T$和路下方的一点$S$，且$TS = 2r$。弦$AB$和$TS$相交于$M$，所以$MA \cdot MB = MT \cdot MS$，即$12 \cdot 12 = 4 \cdot (2r - 4)$。因此$2r - 4 = 36$，$r = 20$ m。
:::

当点在圆外时，也会出现相同的乘积。

::: proposition prop:cir-secants (从一点引出的两条割线)
设$P$为圆外一点。一条过$P$的直线与圆交于$A$和$B$，其中$A$在$P$与$B$之间。另一条过$P$的直线与圆交于$C$和$D$，其中$C$在$P$与$D$之间。则
$$PA \cdot PB = PC \cdot PD.$$
:::

::: proof
三角形$PAD$和$PCB$有公共角，顶点为$P$。点$B$在直线$AC$的远离$P$的一侧，因为$A$在$P$与$B$之间。同样，点$D$在直线$AC$的远离$P$的一侧。所以$B$和$D$在直线$AC$的同一侧，由@cor:cir-same-arc得$\angle ABC = \angle ADC$，即$\angle PBC = \angle PDA$。由AA，$\triangle PAD \sim \triangle PCB$，其中$P \to P$、$A \to C$、$D \to B$。所以$PA : PC = PD : PB$，且$PA \cdot PB = PC \cdot PD$。
:::

如果第二条线转动到与圆相切，$C$和$D$在切点$T$处重合，乘积$PC \cdot PD$变为$PT^2$。切线割线定理证明了这一极限情形。

::: proposition prop:cir-tangent-secant (一条切线和一条割线)
设$P$为圆外一点，从$P$引的切线切圆于$T$。一条过$P$的直线与圆交于$A$和$B$，其中$A$在$P$与$B$之间。则
$$PT^2 = PA \cdot PB.$$
:::

::: proof
点$P$和$B$在直线$TA$的两侧，因为$A$在它们之间。对弦$TA$和切线上的点$P$应用@thm:cir-tangent-chord，得$\angle PTA = \angle TBA$，即$\angle PTA = \angle PBT$。三角形$PTA$和$PBT$也有公共角，顶点为$P$。由AA，$\triangle PTA \sim \triangle PBT$，其中$P \to P$、$T \to B$、$A \to T$。所以$PT : PB = PA : PT$，且$PT^2 = PA \cdot PB$。
:::

::: example ex:cir-horizon (地平线有多远？)
从一座高100 m的塔顶，在海面平静时能看多远？把地球看作半径为$R = 6371$ km的球，用通过塔和地心的平面去截它。在这个平面内，塔立在一个半径为$R$的圆上，视线切此圆于海平线上的点$T$。从塔顶$P$经圆心引出直线，与圆交于塔底$A$和对面的一点$B$。由@prop:cir-tangent-secant，得$PT^2 = PA \cdot PB = 0.1 \cdot (0.1 + 12\,742)$，单位为千米，约为$1274.2$。所以$PT \approx 35.7$ km。
:::

## 点的幂

在本节的三个结果中，圆外一点$P$与过它的一条直线给出一个乘积$PA \cdot PB$，且对过$P$的每条直线，这个乘积都相同。所以这个乘积属于这个点和这个圆。现在我们来计算它。

::: definition def:cir-power (点的幂)
设圆的圆心为$O$，半径为$r$，$P$为一点。数$OP^2 - r^2$叫做点$P$关于这个圆的**幂**。
:::

当$P$在圆内时，幂为负；当$P$在圆上时，幂为零；当$P$在圆外时，幂为正。

::: proposition prop:cir-power (乘积就是幂)
设$P$是不在以$O$为圆心、$r$为半径的圆上的点。如果过$P$的直线与圆交于$A$和$B$，则
$$PA \cdot PB = |OP^2 - r^2|.$$
如果$P$在圆外，从$P$引的切线切圆于$T$，则$PT^2 = OP^2 - r^2$。
:::

::: proof
如果$P = O$，那么每条过$P$的弦都是直径，且$PA \cdot PB = r \cdot r = r^2 = |0 - r^2|$。否则，由尺规公理，直线$OP$与圆交于两点$E$和$F$，且$OE = OF = r$，两点在$O$的两侧。在这条直线上取一把尺，使$O$在0处，$P$在$p = OP > 0$处，则点$E$和$F$分别在$-r$和$r$处。所以
$$PE \cdot PF = |p + r| \cdot |p - r| = |p^2 - r^2| = |OP^2 - r^2|.$$
如果$P$在圆内，@thm:cir-intersecting-chords给出：对每条过$P$的弦$AB$，都有$PA \cdot PB = PE \cdot PF$。如果$P$在圆外，@prop:cir-secants给出：对每条过$P$的割线，都有同样的结论；@prop:cir-tangent-secant又给出$PT^2 = PE \cdot PF$。
:::

对于切线，勾股定理提供了第二种证明：三角形$OTP$在$T$处有一个直角，所以$PT^2 = OP^2 - r^2$。

::: pitfall pit:cir-power-pieces (错误的部分)
从圆外一点$P$引两条割线时，规则是把从$P$到每条直线上两个交点的距离相乘：$PA \cdot PB$，其中$PB$是整条割线段。常见的错误是把外段与内段相乘，即$PA \cdot AB$。取$PA = 4$、$AB = 5$和$PC = 3$时，正确规则给出$4 \cdot 9 = 3 \cdot PD$，所以$PD = 12$，$CD = 9$。错误规则给出$4 \cdot 5 = 3 \cdot CD$，$CD = 20/3$，这是错的。对于相交的弦，两段都从$P$量起，所以在那里用各段之积是正确的。
:::

::: check chk:cir-power
1. 两条弦在$P$相交，有$PA = 6$、$PB = 4$和$PC = 3$。求$PD$。
2. 从$P$引出一条割线，它与圆相交于$A$和$B$，其中$PA = 5$和$PB = 20$。从$P$到圆的切线段长度是多少？
3. 一个圆的半径为5，且$OP = 3$。求$P$的幂，以及经过$P$的弦$AB$的乘积$PA \cdot PB$。
:::
