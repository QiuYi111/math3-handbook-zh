---
title: 垂线的垂直平分线作为轨迹
---

本章的开头问题要求找出到两个城镇距离相等的点。这类问题要求找出满足某一条件的点的集合。这样的集合有一个名称。

::: definition def:iso-locus (轨迹)
**轨迹**是满足给定条件的所有点的集合。复数形式为*轨迹*。
:::

要找出轨迹，我们必须证明两件事：满足条件的每一个点都在我们命名的集合中，且该集合中的每一个点都满足条件。仅证明一个方向是不够的。例如，$AB$的中点到$A$和$B$的距离相等，但它并不是整个轨迹。

回顾S12的内容，线段$AB$的*垂直平分线*是经过$AB$中点且垂直于$AB$的直线。由@prop:prf-midpoint和@thm:prf-perpendicular-unique可知，每条线段都有且仅有一条垂直平分线。在@fig:iso-perp-bisector中，它是直线$m$。

::: figure fig:iso-perp-bisector {fig=s16-iso-perp-bisector width=0.6}
直线$m$是$AB$的垂直平分线，$M$为中点。点$P$在$m$上，形成两个三角形$PMA$和$PMB$，它们由SAS判定全等，因此$PA = PB$。
:::

::: theorem thm:iso-perp-bisector (垂直平分线定理)
设$A \ne B$为点。点$P$满足$PA = PB$当且仅当$P$位于线段$AB$的垂直平分线上。因此，线段$AB$的垂直平分线是到$A$和$B$距离相等的所有点的轨迹。
:::

::: proof
设$m$为垂直平分线，$M$为$AB$的中点，如图@fig:iso-perp-bisector所示。

$m$上的点到$A$和$B$的距离相等。设$P$在$m$上。若$P = M$，则$PA = PB$由中点的定义得出。若$P \ne M$，这即是@exr:cgr-perp-midpoint：

| 命题 | 原因 |
| --- | --- |
| 1. $MA = MB$ | $M$是中点 |
| 2. $\angle PMA = \angle PMB = 90^\circ$ | $m \perp AB$在$M$ |
| 3. $PM = PM$ | 同一条线段 |
| 4. $\triangle PMA \cong \triangle PMB$ | 1, 2, 3 和 SAS（@def:cgr-axiom-sas） |
| 5. $PA = PB$ | 4 |

到$A$和$B$距离相等的点都在$m$上。设$PA = PB$。若$P$在直线$AB$上，则$P$位于$A$与$B$之间。否则，一个端点，比如$A$，等于$P$或在$P$与$B$之间，于是$PB = PA + AB > PA$（@prop:prf-between-numbers）。因此，$P$是中点$M$，由@prop:prf-midpoint可知，且在$m$上。若$P$不在直线$AB$上：

| 命题 | 原因 |
| --- | --- |
| 1. $PA = PB$, $MA = MB$, $PM = PM$ | 已知，中点，同一线段 |
| 2. $\triangle PMA \cong \triangle PMB$ | 1 和 SSS（@thm:cgr-sss） |
| 3. $\angle PMA = \angle PMB$ | 2 |
| 4. $\angle PMA + \angle PMB = 180^\circ$ | 一个邻补角（@def:prf-linear-pair） |
| 5. $\angle PMA = 90^\circ$ | 3 和 4 |
| 6. 直线 $PM$是 $m$ | 5，且 @thm:prf-perpendicular-unique在 $M$ |
:::

证明的后半部分与@prop:iso-apex-line中的论证相同：在等腰三角形$PAB$中，从顶点到底边中点的连线垂直于底边。

该定理有一个有用的推论。一条直线由其两个点确定（公理1），因此，若两个点到$A$和$B$的距离相等，则这两个点确定了垂直平分线。

::: corollary cor:iso-two-points (两个点确定垂直平分线)
设$P \ne Q$为满足$PA = PB$和$QA = QB$的点。则直线$PQ$是$AB$的垂直平分线。
:::

::: proof
由@thm:iso-perp-bisector，$P$和$Q$都位于$AB$的垂直平分线上。由公理 1，经过$P$和$Q$的直线只有一条，所以它就是垂直平分线。
:::

这就是为何S12的尺规作图有效的原因。以$A$和$B$为圆心，画两个半径相同的圆。它们相交于$P$和$Q$，于是得到$PA = PB$和$QA = QB$。直线$PQ$是垂直平分线。（两个圆相交的前提需要第11章的圆公理。）

::: example ex:iso-kite (风筝的对角线)
一个风筝形$ABCD$具有$AB = AD$和$CB = CD$，且$A \ne C$。由@cor:iso-two-points可知，线段$AC$是另一条对角线$BD$的垂直平分线。因此，风筝形的对角线互相垂直，且线段$AC$经过$BD$的中点。
:::

::: example ex:iso-station (两镇之间的车站)
两镇$A$和$B$在铁路$r$的同一侧。车站$S$应建在$r$上的哪里，才能使$SA = SB$？由@thm:iso-perp-bisector，$S$必须在$AB$的垂直平分线$m$上，同时也在$r$上。所以$S$就是$m$与$r$的交点。如果$m$不平行于$r$，这样的点恰好有一个（@thm:prf-lines-meet-once）。如果$m$平行于$r$，也就是当$AB$垂直于$r$时，就不存在这样的车站。这就回答了开头的问题。
:::

::: example ex:iso-two-loci (满足两个条件的点)
求点$P$，使它到$A$和$B$的距离相等，并且到$B$和$C$的距离也相等，其中$A$、$B$、$C$不共线。由@thm:iso-perp-bisector，第一个条件说明$P$在$AB$的垂直平分线$m_1$上，第二个条件说明$P$在$BC$的垂直平分线$m_2$上。所以答案是$m_1$与$m_2$的公共点：如果两条线相交，就有一个点；如果平行，就没有点。两个轨迹合在一起，常常这样确定一个点。
:::

::: pitfall pit:iso-one-direction (仅证明一个方向)
一个学生写道：“垂直平分线上的每一个点到$A$和$B$的距离相等，因此垂直平分线是轨迹。” 这只能证明平分线是轨迹的一部分。位于直线外的其他点也可能到$A$和$B$的距离相等。要命名一个轨迹，必须证明两个方向，如@thm:iso-perp-bisector所示。
:::

第九章利用这个定理处理三个不共线的点$A$、$B$、$C$。位于$AB$与$BC$的垂直平分线上的点到$A$、$B$和$C$的距离相等，因此它也在$AC$的垂直平分线上。这三条垂直平分线交于一点，即经过$A$、$B$和$C$的圆的圆心。

::: check chk:iso-perp-bisector
1. $PA = PB = 7$，$AB = 10$。线段$AB$的中点$M$离$A$多远，$\angle PMA$是多少？
2. 描述平面内到定点$O$的距离为3 cm的点的轨迹。
3. $P$和$Q$到$A$和$B$以及$P \ne Q$的距离都是5厘米，求线段$PQ$与$AB$之间的夹角。
:::
