---
title: 中点定理
---

设$ABC$是三角形，$M$和$N$是边$AB$和$AC$的中点。线段$MN$是这个三角形的一条**中位线**。每个三角形都有三条中位线，每一对边对应一条。画几个三角形量一量：中位线$MN$总看起来与$BC$平行，长度是它的一半。

::: theorem thm:pgm-midpoint (中点定理)
设$M$和$N$是三角形$ABC$的边$AB$和$AC$的中点。则$MN \parallel BC$和$MN = \tfrac{1}{2} BC$。
:::

证明的思路是把中位线延长一倍。延长$MN$过$N$到点$P$，使$NP = MN$。则$MP$是$MN$的两倍，我们证明$MBCP$是平行四边形，因此$MP = BC$。@fig:pgm-midpoint(b) 画出了这个作图。证明中要注意直线的两侧，所以我们分两栏来写，并在后面解释第 7 行和第 8 行。

::: figure fig:pgm-midpoint {fig=s16-pgm-midpoint width=0.83}
(a) 中位线$MN$与$BC$平行，长度是它的一半。(b) 证明：$P$在射线$MN$上，且$NP = MN$。三角形$AMN$和$CPN$全等，三角形$MBC$和$CPM$也全等。
:::

::: proof
| 命题 | 理由 |
| --- | --- |
| 1. 存在点 $P$，使 $N$ 在 $M$ 与 $P$ 之间，且 $NP = NM$ | 直尺公理，@def:prf-axiom-ruler |
| 2. $AN = CN$ 和 $\angle ANM = \angle CNP$ | $N$ 是 $AC$ 的中点；对顶角，@thm:prf-vertical-angles |
| 3. $\triangle ANM \cong \triangle CNP$ | SAS，@def:cgr-axiom-sas，用 2 和 $NM = NP$ |
| 4. $CP = AM = MB$ 和 $\angle NAM = \angle NCP$ | 由 3 得对应部分；$M$ 是 $AB$ 的中点 |
| 5. $M$ 和 $P$ 在直线 $AC$ 的两侧 | 线段 $MP$ 与直线 $AC$ 交于 $N$，公理 3 (a)，@def:prf-axiom-plane |
| 6. $AB \parallel CP$ | 由 4 和 5，$\angle MAC$ 和 $\angle PCA$ 是相等的内错角，@thm:pll-alternate-parallel |
| 7. $B$ 和 $P$ 位于直线 $MC$ 的两侧 | 见下文 |
| 8. $\angle BMC = \angle PCM$ | 平行线$AB$和$CP$被截线$MC$所截，内错角相等，结合 7，@thm:pll-parallel-alternate |
| 9. $\triangle MBC \cong \triangle CPM$ | SAS，用 4 中的 $MB = CP$、8 和公共边 $MC$ |
| 10. $BC = PM$ 和 $\angle BCM = \angle PMC$ | 由 9 得对应部分 |
| 11. $MP \parallel BC$ | 由 7 和 10，$\angle PMC$ 和 $\angle BCM$ 是相等的内错角，@thm:pll-alternate-parallel |
| 12. $MN \parallel BC$ 和 $MN = \tfrac{1}{2} MP = \tfrac{1}{2} BC$ | $N$ 在直线 $MP$ 上，且是它的中点；10 和 11 |
:::

第7行中使用了@lem:prf-ray-one-side三次。点$M$在直线$MC$上，点$B$位于射线$MA$的反向射线上，因此点$B$在直线$MC$上与点$A$相对的一侧。点$C$在直线$MC$上，点$N$在射线$CA$上，因此点$N$在点$A$的一侧。最后，点$M$在直线$MC$上，点$P$在射线$MN$上，因此点$P$在点$N$的一侧，而该侧正是点$A$所在的一侧。所以点$P$与点$B$位于相对两侧。一幅图可以一目了然地展示这一点。证明不能依赖图形，因为错误证明的图形也看起来正确，如@pit:cgr-all-isosceles所示。

第8行是唯一使用公理6的行。因此，中点定理是欧几里得几何的一个定理，它需要平行公理。在@exr:pgm-midpoint-parallelogram中，你用@thm:pgm-tests(d)给出了一个证明。该证明假设$MBCP$是凸的，这一假设包含了第7行和第8行的推导工作。

::: example ex:pgm-pond
一个池塘位于两根木桩之间$B$和$C$，因此无法用卷尺测量$BC$。选择一个点$A$，从该点可以无障碍地到达两根木桩。测量$AB$和$AC$，并标记它们的中点$M$和$N$。测量$MN$。若$MN = 23$米，则$BC = 46$米由@thm:pgm-midpoint得出。
:::

中点定理的逆定理从一条平行线出发，而不是从另一个中点出发。

::: theorem thm:pgm-midpoint-converse (中点定理的逆定理)
设$M$为三角形$ABC$的边$AB$的中点。过$M$且平行于$BC$的直线交边$AC$于其中点。
:::

::: proof
设$N$为$AC$的中点。由@thm:pgm-midpoint可知，直线$MN$平行于$BC$。已知直线也平行于$BC$，且经过$M$。点$M$不在直线$BC$上，因此由公理6（@def:pll-axiom-parallel）可知，过点$M$且平行于$BC$的直线有且仅有一条。所以该已知直线就是直线$MN$，它与$AC$相交于点$N$。
:::

这个证明遵循了@thm:pll-parallel-alternate的模式：构造出具有该性质的对象，然后通过唯一性公理证明它就是我们一开始所考虑的对象。

三角形的三条中位线把它分成四个三角形。根据中点定理，每条中位线是对应边的一半，所以四个小三角形的三条边对应相等，由SSS可知它们全等（@exr:pgm-medial）。中间的那个三角形叫作中点三角形，它的周长是$ABC$周长的一半。

::: check chk:pgm-midpoint
1. 一个三角形的三边长分别为6、8和11。它的三条中位线各有多长？
2. 在三角形$ABC$中，$M$是$AB$的中点，过$M$且平行于$BC$的直线交$AC$于$X$。若$AC = 9$，求$AX$。
3. 在@thm:pgm-midpoint的证明中，为什么第6行可以使用不需要公理6的@thm:pll-alternate-parallel，而第8行却需要用到@thm:pll-parallel-alternate？
:::
