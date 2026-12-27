---
title: 角平分线作为轨迹
---

角平分线是到两个点距离相等的点的轨迹。现在我们将两个点替换为两条直线。哪些点到一个角的两边距离相等？答案是角平分线（S12，以及@exr:prf-bisector-unique）：射线$OD$位于$\angle AOB$的内部，且满足$\angle AOD = \angle DOB$。到直线的距离沿垂线测量，如图@def:iso-distance-to-line所示，因此证明使用了直角三角形，如图@fig:iso-angle-bisector所示。

::: figure fig:iso-angle-bisector {fig=s16-iso-angle-bisector width=0.6}
射线$OD$平分$\angle AOB$。它上的点$P$在$OA$和$OB$上的投影分别为$F$和$G$。直角三角形$OFP$和$OGP$共用斜边$OP$，因此全等，且$PF = PG$。
:::

::: theorem thm:iso-angle-bisector (角平分线定理)
设$\angle AOB$为一个角，设$P \ne O$为一个点。对于直线$OA$和$OB$，设$F$和$G$分别为从$P$向它们所作的垂线的垂足。

（a）如果$P$位于$\angle AOB$的角平分线上，则$F$位于射线$OA$上，$G$位于射线$OB$上，且$PF = PG$。

(б) 若$P$位于$\angle AOB$内部，脚$F$和$G$分别在射线$OA$和$OB$上，且不同于$O$和$PF = PG$，则$P$位于$\angle AOB$的角平分线上。
:::

::: proof
（a）设$P$位于角平分线上，如图@fig:iso-angle-bisector所示。则$\angle AOP = \frac{1}{2}\angle AOB < 90^\circ$。首先证明$F$在射线$OA$上且在射线$F \ne O$上。若$F = O$，则$\angle AOP = 90^\circ$，这与事实不符。若$F$位于$OA$的反向射线上，则$\angle POF = 180^\circ - \angle AOP > 90^\circ$（邻补角），且$\triangle POF$在$F$处为直角，在$O$处为钝角，与角度和@thm:pll-angle-sum矛盾。所以$F$在射线$OA$上，且$\angle POF = \angle AOP$。同理，$G$在射线$OB$上，且$\angle POG = \angle BOP$。

| 结论 | 理由 |
| --- | --- |
| 1. $\angle POF = \angle POG$ | 两者都等于$\frac{1}{2}\angle AOB$ |
| 2. $\angle PFO = \angle PGO = 90^\circ$ | $F$和$G$是垂足 |
| 3. $OP = OP$ | 同一条边，对着两个直角 |
| 4. $\triangle POF \cong \triangle POG$ | 由1、2、3和AAS（@thm:pll-aas） |
| 5. $PF = PG$ | 4 |

（b）现在设$P$在角的内部，且$PF = PG$，垂足落在角的两边上。

| 结论 | 理由 |
| --- | --- |
| 1. $\angle PFO = \angle PGO = 90^\circ$ | $F$和$G$是垂足 |
| 2. $OP = OP$, $PF = PG$ | 同一条斜边，且已知 |
| 3. $\triangle OFP \cong \triangle OGP$ | 由1、2和RHS（@thm:iso-rhs） |
| 4. $\angle FOP = \angle GOP$ | 3 |
| 5. $\angle AOP = \angle POB$ | 4，因为$F$在射线$OA$上，而$G$在射线$OB$上 |
| 6. 射线$OP$是角平分线 | 5，$P$在内部，且@exr:prf-bisector-unique |
:::

所以，在角的内部，角平分线是到角的两边距离相等的点的轨迹，只要垂足落在角的两边上。

::: remark rem:iso-feet (垂足何时落在角的两边上)
（b）中对垂足的条件只在钝角时才会用到。若$\angle AOB \le 90^\circ$，且$P$在角的内部，那么两个垂足都落在角的两边上；@exr:iso-feet-on-arms要求给出证明。对于钝角，在角的内部、靠近边$OA$的地方取$P$。它到直线$OB$的垂足可能落在$OB$的反向射线上。这时，$P$到两条直线的距离可以相等，却不在角平分线上。
:::

如果我们量的是到整条直线$OA$和$OB$的距离，而不是到射线的距离，那么轨迹会更大。两条相交于点$O$的直线形成四个角，到两条直线距离相等的点，就是平分这四个角的两条直线上的点。这两条角平分线互相垂直，因为一个角的一半加上它的补角的一半等于$90^\circ$。

::: example ex:iso-bisector-distance (60°角的角平分线上的一点)
设$\angle AOB = 60^\circ$，且设$P$在其角平分线上，$OP = 10$厘米。由（a）可知，垂足$F$和$G$落在角的两边上，且$PF = PG$。三角形$OFP$中，$30^\circ$在$O$处，$90^\circ$在$F$处，所以$60^\circ$在$P$处。它是边长为$OP$的等边三角形的一半，如图@pit:iso-proportional所示，所以$PF = \frac{1}{2} OP = 5$厘米。因此，$P$到角的两边的距离都是5厘米。
:::

::: example ex:iso-bisector-two-column (用角平分线定理证明)
在$\triangle ABC$中，$\angle A$的角平分线交$BC$于$D$，且$AB = AC$。设$F$和$G$分别是点$D$到$AB$和$AC$的垂足。下面证明$BF = CG$。

| 结论 | 理由 |
| --- | --- |
| 1. $DF = DG$ | $D$在$\angle A$的角平分线上：由@thm:iso-angle-bisector（a） |
| 2. $BD = CD$ | 从顶点出发的角平分线平分底边：由@prop:iso-apex-line |
| 3. $\angle DFB = \angle DGC = 90^\circ$ | $F$和$G$是垂足 |
| 4. $\triangle DFB \cong \triangle DGC$ | 由1、2、3和RHS（@thm:iso-rhs） |
| 5. $BF = CG$ | 4 |
:::

::: example ex:iso-incentre-preview (三角形的三条角平分线)
在$\triangle ABC$中，设$\angle B$和$\angle C$的角平分线交于$I$。由（a）可知，$I$到直线$BA$和$BC$的距离相等，到直线$CB$和$CA$的距离也相等。所以$I$到直线$AB$和$AC$的距离相等。第九章验证了垂足的条件，并用（b）得出结论：$I$也在$\angle A$的角平分线上。点$I$是与三条边都相切的圆的圆心。
:::

::: check chk:iso-angle-bisector
1. $P$位于$\angle AOB$的角平分线上，且到直线$OA$的距离为4厘米。它到直线$OB$的距离是多少？
2. 在$\angle AOB = 70^\circ$内，点$P$到每条边的距离是3厘米。$\angle AOP$是多少？
3. 为什么（a）的证明要用到第三章的三角形内角和？
:::
