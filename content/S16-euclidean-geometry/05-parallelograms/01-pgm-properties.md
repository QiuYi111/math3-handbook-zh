---
title: 平行四边形的性质
---

四边形$ABCD$有四个顶点$A$、$B$、$C$和$D$，其中任意三点都不共线，还有四条边$AB$、$BC$、$CD$和$DA$。字母的顺序很重要：$A$和$C$是相对的顶点，边$AB$和$CD$是相对的边。线段$AC$和$BD$是它的对角线。如 S7 第3章所述，平行四边形是两组对边分别平行的四边形。因此，当$AB \parallel DC$且$AD \parallel BC$时，$ABCD$是平行四边形。这里说两条线段平行，是指它们所在的直线平行。

S7 测量了平行四边形的边和角，发现对边相等、对角相等，并给出了理由：沿对角线剪开平行四边形，把一半转过去与另一半重合。本节我们用公理证明这些事实，并再证明一条关于对角线的结论。

## 对角线相交

在平行四边形的任何画法中，两条对角线都相交。证明需要这个事实，因为证明需要顶点$B$和$D$位于直线$AC$的两侧。只有这样，$A$和$C$处的角才是@fig:pgm-properties中的一对内错角。我们对每个凸四边形证明这一事实。回忆@def:pll-convex：如果一个多边形中，每条边所在直线的同一侧都有其余所有顶点，那么这个多边形是凸的。没有顶点在这条直线上。

::: lemma lem:pgm-convex (平行四边形是凸的)
每个平行四边形都是凸多边形。
:::

::: proof
设$ABCD$是平行四边形。取边$AB$。直线$DC$与直线$AB$平行，所以线段$CD$不与直线$AB$相交。由公理3(b)，@def:prf-axiom-plane、$C$和$D$在直线$AB$的同侧。对其余三条边同理，因为每条边都与对边平行。
:::

::: lemma lem:pgm-diagonals (凸四边形的对角线相交)
设$ABCD$为一个凸四边形。则$B$和$D$位于直线$AC$的两侧，且$A$和$C$位于直线$BD$的两侧。因此对角线$AC$和$BD$相交于一点$O$，该点位于$A$与$C$之间，也位于$B$与$D$之间。
:::

::: proof
首先，$D$不在直线$AC$上。如果它在，那么$A$也会在直线$CD$上，但凸性说明$A$位于直线$CD$的一侧。同样地，$B$也不在直线$AC$上。

假设$B$和$D$在直线$AC$的同一侧。由凸性，$B$与$C$在直线$AD$的同侧，所以$B$在角$\angle CAD$（@def:prf-angle）的内部。又由凸性，$C$与$D$在直线$AB$的同侧，与$B$在直线$AD$的同侧，所以$C$在角$\angle BAD$的内部。由角的加法@def:prf-axiom-protractor(c)，得到两个等式：
$$ \angle CAD = \angle CAB + \angle BAD, \qquad \angle BAD = \angle BAC + \angle CAD. $$
把它们相加，消去$\angle CAD + \angle BAD$，得到$0 = 2 \angle BAC$。但角的度数大于$0$。这是矛盾，所以$B$和$D$在直线$AC$的两侧。对四边形$BCDA$把字母轮换，同样的论证表明$A$和$C$在直线$BD$的两侧。

由公理3(b)，线段$BD$与直线$AC$相交于一点$O$，线段$AC$与直线$BD$相交于一点$O'$。直线$AC$与直线$BD$不同，因此由@thm:prf-lines-meet-once可知，它们仅有一个交点。点$O$和点$O'$都在这两条直线上，所以$O = O'$。该点位于两条对角线上。它不是顶点，因为没有顶点位于另一条对角线所在的直线上。
:::

这个引理对有凹陷的四边形不成立，例如@fig:pgm-diagonals(b)所示。在该图中，对角线$AC$位于四边形外部，且$B$与$D$在直线$AC$的同一侧。在证明过程中失效的步骤是“$B$在$\angle CAD$的内部”和“$C$在$\angle BAD$的内部”：这两个步骤都依赖于凸性。而实际上，$D$在$\angle BAC$的内部。

::: figure fig:pgm-diagonals {fig=s16-pgm-diagonals width=0.68}
(a) 在凸四边形中，两条对角线相交于一个点$O$，这个点在两条对角线内部。(b) 在$D$处凹进去的四边形中，对角线$BD$在内部，对角线$AC$（虚线）在外部。线段$AC$和$BD$不相交。
:::

## 三个性质

::: theorem thm:pgm-properties (平行四边形的性质)
设$ABCD$为一个对角线相交于$O$的平行四边形。则：

（a）对边相等：$AB = CD$和$BC = DA$；

（b）对角相等：$\angle A = \angle C$和$\angle B = \angle D$；

（c）对角线互相平分：$AO = OC$和$BO = OD$。
:::

::: figure fig:pgm-properties {fig=s16-pgm-properties width=0.83}
(a) 对角线$AC$把平行四边形分成两个三角形，$A$和$C$处的内错角分别相等。(b) 三角形$AOB$和$COD$给出对角线被分成的两半。
:::

::: proof
由@lem:pgm-convex和@lem:pgm-diagonals可知，$B$与$D$位于直线$AC$的两侧，$A$与$C$位于直线$BD$的两侧。观察@fig:pgm-properties(a)。

| 命题 | 理由 |
| --- | --- |
| 1. $\angle BAC = \angle DCA$ | 平行线$AB$和$DC$被截线$AC$所截的内错角，@thm:pll-parallel-alternate |
| 2. $\angle BCA = \angle DAC$ | 平行线$BC$和$AD$被截线$AC$所截的内错角，@thm:pll-parallel-alternate |
| 3. $AC = CA$ | 同一条线段 |
| 4. $\triangle ABC \cong \triangle CDA$ | 由1、3和2，用 ASA，@thm:cgr-asa |
| 5. $AB = CD$、$BC = DA$和$\angle B = \angle D$ | 由4，对应部分相等 |
| 6. $\angle A = \angle BAC + \angle CAD$和$\angle C = \angle DCA + \angle ACB$ | 由凸性，$C$在$\angle BAD$内部，$A$在$\angle BCD$内部；角的加法，@def:prf-axiom-protractor |
| 7. $\angle A = \angle C$ | 由6，用1和2 |

这证明了（a）和（b）。对于（c），看@fig:pgm-properties（b）。

| 命题 | 理由 |
| --- | --- |
| 8. $\angle OAB = \angle OCD$ | 与1中相同的角，因为$O$在射线$AC$上，也在射线$CA$上 |
| 9. $\angle OBA = \angle ODC$ | 平行线$AB$和$DC$被截线$BD$所截的内错角，@thm:pll-parallel-alternate |
| 10. $\triangle OAB \cong \triangle OCD$ | 由8、5中的$AB = CD$和9，用 ASA |
| 11. $AO = CO$ 和 $BO = DO$ | 10 的对应部分 |
:::

在第9行中，角为内错角，因为$A$和$C$位于直线$BD$的两侧。这里用到了@lem:pgm-diagonals的后半部分。

两条平行线的同旁内角之和为$180^\circ$（@thm:pll-parallel-alternate）。边$AB$是平行线$AD$和$BC$的截线，且$C$和$D$位于它的同侧。因此$\angle A + \angle B = 180^\circ$。同样地，平行四边形中每一对相邻角之和为$180^\circ$。所以一个角决定了其余三个角。

::: example ex:pgm-numbers
在平行四边形$PQRS$中，$\angle P = 58^\circ$，$PQ = 9$，$QR = 5$，对角线相交于$O$，其中$PO = 6$和$QO = 4$。于是$\angle R = 58^\circ$和$\angle Q = \angle S = 180^\circ - 58^\circ = 122^\circ$。各边为$RS = 9$和$SP = 5$。对角线为$PR = 2 \cdot 6 = 12$和$QS = 2 \cdot 4 = 8$。这两条对角线不相等，也没有互相平分。定理中没有任何内容说它们相等或互相平分。
:::

## 平行线始终保持相同的距离。

第(a)部分对两条平行线给出了一个有用的形式。

::: corollary cor:pgm-parallel-segments (平行线之间的平行线段)
设$\ell$和$m$为平行线。若两条平行线截$\ell$于$A$和$B$，截$m$于$D$和$C$，则$AD = BC$。特别地，所有垂直于$\ell$、一端在$\ell$上、另一端在$m$上的线段都等长。
:::

::: proof
四边形$ABCD$有$AB \parallel DC$，在$\ell$和$m$上，且$AD \parallel BC$。所以它是平行四边形，且@thm:pgm-properties（a）得出$AD = BC$。两条垂直于$\ell$的直线互相平行，依据@cor:pll-corresponding-parallel，因此第二句话是第一句话的特例。
:::

因此，$\ell$和$m$之间的垂线段长度，不随它画在哪里而改变。我们称它为这两条平行线之间的距离。铁轨、写字本上的横线以及尺子的两条边，都是平行线。这条推论说明，在一处量得的间隙，在任何地方都一样。

::: check chk:pgm-properties
1. 在平行四边形$ABCD$中，$\angle B = 107^\circ$。求其余三个角。
2. 平行四边形的两条对角线长分别为10和14。每条对角线被分成的两半各有多长？
3. 在证明@thm:pgm-properties时，哪一行使用了公理6？
:::
