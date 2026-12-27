---
title: 顺序
---

第二组公理涉及又一个未定义的概念：点$B$位于点$A$和点$C$之间。从现在起，我们在带有这种关系的关联几何中研究。

::: definition def:hax-betweenness (顺序公理)
**顺序公理**是以下四个命题。

- B1：如果$B$在$A$和$C$之间，那么$A$、$B$、$C$是三个不同的共线点，且$B$也在$C$和$A$之间。
- B2：对于任意两个不同的点$A$和$B$，存在一个点$C$，使得$B$位于$A$和$C$之间。
- B3：在一条直线上，对于三个不同的点，恰好有一个点位于其余两个点之间。
- B4：帕施公理，见下面的@def:hax-pasch。
:::

::: lean def:hax-betweenness
:::

B2说明直线可以经过每个点继续延伸，这正是欧几里得的第二公设。B3排除了像圆那样闭合的直线；在那种直线上，任意三个点在某种意义上都彼此位于中间。

::: definition def:hax-segment (线段与射线)
设$A \ne B$。线段$AB$是由$A$、$B$以及$A$和$B$之间的所有点组成的集合。从$A$出发经过$B$的射线，是直线$AB$上满足“$A$不在$P$和$B$之间”的点$P$组成的集合。点$A$是它的端点。
:::

::: lean def:hax-segment
:::

所以，从$A$出发经过$B$的射线包含$A$、线段$AB$上的点，以及使$B$在$A$和$P$之间的点$P$。设$A$、$B$、$C$是三个不共线的点。三角形$ABC$是线段$AB$、$BC$和$CA$的并集，这三条线段是它的边；$A$、$B$和$C$是它的顶点。

::: definition def:hax-pasch (Pasch 公理)
**帕施公理**是命题B4：设$ABC$为三角形，$\ell$为一条不经过$A$、$B$、$C$中任何一点的直线。如果$\ell$与线段$AB$相交，那么$\ell$也与线段$AC$或线段$BC$相交。
:::

::: lean def:hax-pasch
:::

@fig:hax-pasch展示了这个公理：一条直线若穿过三角形的一条边，就必须从另一条边离开。莫里茨·帕斯于1882年提出了这个公理[@pasch1882]。欧几里得在许多地方都使用了它，却从未提及。

::: figure fig:hax-pasch {fig=g2-hax-pasch width=0.55}
帕施公理。直线$\ell$与边$AB$相交于$D$，且不经过任何顶点，所以它与另外两条边中的一条相交；图中它与$AC$相交于$E$。
:::

::: lemma lem:hax-pasch-two-sides (一条直线与零条或两条边相交) {lean="none: the proof is long and is left to a later pass"}
设$ABC$是一个三角形，$\ell$是一条不经过它任何一个顶点的直线。那么$\ell$与三条边中的一条都不相交，或者恰好与其中两条边相交。
:::

::: proof
由帕施公理，如果$\ell$与一条边相交，它就还与另一条边相交。假设$\ell$与三条边都相交：与$AB$相交于$D$，与$BC$相交于$E$，与$CA$相交于$F$。这三个点互不相同。例如，如果$D = E$，那么它就是直线$AB$和$BC$的公共点，但这两条直线只在$B$相交，而$\ell$不经过$B$。由B3，$D$、$E$、$F$中有一个点在另外两个点之间。重新命名顶点，使得$E$位于$D$和$F$之间；其他情形相同。

点$A$、$D$、$F$不共线，因为直线$AB$和$AC$只在$A$相交。直线$BC$不经过$A$、$D$、$F$中任何一点，且与线段$DF$相交于$E$。对三角形$ADF$应用帕施公理，直线$BC$与线段$AD$或线段$AF$相交。直线$BC$与直线$AB$只在$B$相交，所以在第一种情形中，$B$位于$A$和$D$之间。但$D$位于$A$和$B$之间，而B3只允许其中一个成立。同样，第二种情形推出$C$位于$A$和$F$之间，而$F$位于$A$和$C$之间。两种情形都不可能。
:::

## 一条直线的两侧

设$\ell$为一条直线。不在$\ell$上的两点$A$和$B$在$\ell$的同侧，是指$A = B$或线段$AB$不与$\ell$相交。

::: theorem thm:hax-plane-separation (平面的分割) {lean="none: the proof is long and is left to a later pass"}
设$\ell$为一条直线。在$\ell$的同侧”是不在$\ell$上的点上的等价关系，它恰好有两个等价类。
:::

::: definition def:hax-side (一条直线的两侧)
@thm:hax-plane-separation的两类是直线的**两侧**$\ell$。当两个点都不在$\ell$上，且位于不同类别时，它们在相反两侧，即它们之间的线段与$\ell$相交。
:::

::: proof
当$A$和$B$在同侧时，写出$A \sim B$。该关系由定义可知是自反的且对称的。

传递性。设$A \sim B$和$B \sim C$，其中$A$、$B$、$C$互不相同；其他情形是显然的。若$A$、$B$、$C$不共线，且$\ell$与线段$AC$相交，则帕斯奇公理会使$\ell$与$AB$或$BC$相交。因此$A \sim C$。现在设$A$、$B$、$C$位于直线$m$上。直线$m$不是$\ell$，故它至多与$\ell$有一个交点，由I2可知，存在一点$D$在$\ell$上，且该点不在$m$上。由B2可知，存在一点$E$，使得$A$在$D$与$E$之间。直线$AE$仅在$D$处与$\ell$相交，因此$E$不在$\ell$上。由B3可知，$D$不在线段$AE$上，故$A \sim E$。点$E$不在$m$上，因为直线$AE$不是$m$，且仅在$m$处与$A$相交。现在$A$、$B$、$E$不共线，因此第一种情形由$E \sim A$和$A \sim B$得出$E \sim B$。接着$B$、$C$、$E$也不共线，第一种情形给出$E \sim C$。最后，由$A \sim E$和$E \sim C$得到$A \sim C$，再次由第一种情形得出。

至少有两个类。由I3知，某一点$A$不在$\ell$上。设$D$是$\ell$上的一个点；由B2可知，存在一点$E$，使得$D$在$A$与$E$之间。点$E$不在$\ell$上，因为直线$AE$仅与$\ell$相交于$D$。线段$AE$与$\ell$相交于$D$，所以$A$与$E$属于不同的类。

至多两个类。设$A \not\sim B$和$B \not\sim C$；我们证明$A \sim C$。若$A$、$B$、$C$不共线，则$\ell$交三角形$ABC$的边$AB$和$BC$，因此由@lem:hax-pasch-two-sides知它不交$AC$。三点共线的情况是@exr:hax-separation-collinear。所以不在$\ell$上的点属于$A$类或属于$E$类，这些就是唯一的两类。
:::

::: lean def:hax-side
:::

## 角度与交叉线定理

一个角是两个有共同顶点的射线组成的集合，且这两条射线不在同一条直线上。对于三个不共线的点$A$、$B$、$C$，$\angle BAC$是连接从$A$经过$B$的射线与从$A$经过$C$的射线的并集。当满足@fig:hax-crossbar中的两个条件时，点$D$在角$\angle BAC$的内部。点$D$在直线$AB$与点$C$的同一侧，也在直线$AC$与点$B$的同一侧。

::: theorem thm:hax-crossbar (交叉棒定理) {lean="none: the proof needs plane separation, which this library has not stated yet"}
如果$D$在$\angle BAC$的内部，那么从$A$经由$D$的射线与线段$BC$的交点位于$B$和$C$之间。
:::

::: figure fig:hax-crossbar {fig=g2-hax-crossbar width=0.55}
交叉棒定理。点$D$位于$\angle BAC$的阴影内部，从$A$经$D$的射线与线段$BC$，即交叉棒，相交于点$F$。
:::

**交叉棒定理**的名字来自图示，其中线段$BC$是横跨角的一根棒。图示让这个定理看起来像是无需证明的事实。它的证明使用了三角形的帕斯轴公理，其中一角位于$A$的远侧，且该证明是@exr:hax-crossbar-proof。我们在@sec:hax-neutral中使用交叉棒定理，使一条射线与一条直线相交。

::: check chk:hax-betweenness
1. 在$\mathbb{R}^2$中，当$B = A + t(C - A)$与$0 < t < 1$时，$B$位于$A$和$C$之间。$(1, 1)$、$(3, 3)$、$(-1, -1)$中哪些点在从$(0, 0)$经过$(2, 2)$的射线上？
2. 找一个三角形和一条与它三条边都相交的直线。为什么这不违反@lem:hax-pasch-two-sides？
3. 点$A$和$B$位于$\ell$的两侧，$B$和$C$也是如此。关于$A$和$C$，你能说什么？
:::
