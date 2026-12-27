---
title: 圆周角定理
---

圆上的两个点$A$和$B$将圆分为两部分，分别位于直线$AB$的两侧。要谈论圆上的角时，我们给这些部分命名并赋予它们度量。

::: definition def:cir-arc (弧及其度量)
设$A$和$B$是圆心为$O$的圆上的两点。点$A$和$B$，连同圆上位于直线$AB$一侧的点，组成**弧**$AB$。位于另一侧的点组成另一条弧$AB$。

如果$AB$是直径，那么两个弧都是半圆，其度数均为$180^\circ$。否则，位于$AB$一侧且远离$O$的弧是劣弧，其度数为$\angle AOB$，位于$O$一侧的弧是优弧，其度数为$360^\circ - \angle AOB$。
:::

要说明我们指的是哪一条弧，我们需命名其上的一个点：弧$ACB$是指包含点$C$的弧$AB$。两条弧$AB$的度数相加等于$360^\circ$，如同围绕一点的角的度数之和。

::: definition def:cir-inscribed-angle (圆周角)
设$A$、$B$和$C$为圆上的三个点。角$\angle ACB$是一个**圆周角**。它所对的弧是$AB$，该弧不包含$C$。
:::

圆心角$\angle AOB$和圆周角$\angle ACB$都观察同一弦$AB$，一个从圆心，一个从圆上。定理说明了它们之间的关系。

::: theorem thm:cir-inscribed (圆周角定理)
设$A$、$B$和$C$为圆心为$O$的圆上的三点，且设$O$不在直线$AB$上。

（a）若$C$和$O$位于直线$AB$的同侧，则$\angle ACB = \tfrac{1}{2} \angle AOB$。

(b) 若$C$和$O$位于直线$AB$的两侧，则$\angle ACB = 180^\circ - \tfrac{1}{2} \angle AOB$。

在两种情况下，圆周角等于其所对弧度的一半。
:::

最后一句话由（a）和（b）推导得出。在（a）中，角所对的弧位于远离$O$的一侧，是度数为$\angle AOB$的劣弧。在（b）中，角所对的弧是优弧，其度数为$360^\circ - \angle AOB$，一半是$180^\circ - \tfrac{1}{2}\angle AOB$。

## 证明

设$D$为过$C$的直径的另一端点，因此$O$是$CD$的中点。我们分三种情况证明（a）：圆心在角$\angle ACB$的一条边上、在角的内部或在角的外部（@fig:cir-inscribed）。

::: figure fig:cir-inscribed {fig=s16-cir-inscribed width=1.0}
圆周角定理的三种情况。（a）圆心$O$位于边$CB$上，且$\angle AOB$是等腰三角形$OAC$的外角。（b）圆心在角$\angle ACB$内部；三个等腰三角形的底角分别为$x$、$y$和$z$。（c）圆心在角外部；$D$是经过$C$的直径的另一端点。
:::

*情况1：圆心在角的一条边上。* 设$O$在射线$CB$上。由@cor:cir-line-twice，直线$CB$与圆只交于$C$和$B$两点，因此$B = D$，且$O$在$C$与$B$之间。三角形$OAC$中$OA = OC$，所以由@thm:cgr-base-angles得$\angle OAC = \angle OCA$；记这个角为$x$。角$\angle AOB$是三角形$OAC$在顶点$O$处的外角，所以由@cor:pll-exterior-angle得$\angle AOB = x + x = 2x$。由于$\angle ACB = \angle ACO = x$，得到$\angle ACB = \tfrac{1}{2}\angle AOB$。

情况1给出一个事实，我们还会再用到两次。对于圆上除$C$和$D$之外的每一点$X$，
$$\angle XCD = \tfrac{1}{2} \angle XOD. \qquad (*)$$

*情况2：圆心在角的内部。* 由内部的定义，$O$与$B$在$CA$的同侧，且与$A$在$CB$的同侧。由（a）的假设，$O$也与$C$在$AB$的同侧。因此$O$在三角形$ABC$的三个角内部，公理4（c）把这三个角各自分成两个角。三角形$OBC$、$OCA$和$OAB$是等腰三角形；设它们的底角分别为$x$、$y$和$z$，如@fig:cir-inscribed（b）所示。则
$$\angle A = y + z, \qquad \angle B = z + x, \qquad \angle C = x + y.$$
$ABC$的内角和为$180^\circ$（@thm:pll-angle-sum），所以$2x + 2y + 2z = 180^\circ$，且$x + y = 90^\circ - z$。$OAB$的内角和给出$\angle AOB = 180^\circ - 2z$。所以
$$\angle ACB = x + y = 90^\circ - z = \tfrac{1}{2}\angle AOB.$$

*情况3：圆心在角的外部。* 首先，$A$和$B$位于直线$CD$的同侧。若不是，则线段$AB$与直线$CD$交于点$Y$。由@lem:cir-inside，$Y$在圆内，因为它在$A$和$B$之间；再由@lem:cir-inside，$Y$在$C$和$D$之间。所以$Y$在射线$CO$上。但$Y$在$A$和$B$之间，所以由@lem:prf-ray-one-side，它在角$\angle ACB$的内部，射线$CY$上除$C$外的每一点也都在此角内部，其中就包括点$O$。这与本情况矛盾。

角$\angle ACD$和$\angle BCD$不相等，否则射线$CA$和$CB$是同一条射线（公理4（b））。给点命名，使$\angle BCD < \angle ACD$，如@fig:cir-inscribed（c）所示。射线$CA$和$CB$位于直线$CD$的同侧，所以由量角器公理，射线$CB$在角$\angle ACD$内部，且
$$\angle ACB = \angle ACD - \angle BCD = \tfrac{1}{2}\angle AOD - \tfrac{1}{2}\angle BOD,$$
由$(*)$。同样地，$\angle BOD < \angle AOD$、$A$和$B$都在直线$OD$的同一侧，而$CD$正是这条直线。所以射线$OB$在$\angle AOD$内部，且$\angle AOD - \angle BOD = \angle AOB$。由此得到$\angle ACB = \tfrac{1}{2}\angle AOB$，(a)得证。

*（b）部分。* 现在$C$和$O$位于直线$AB$的两侧，如@fig:cir-far-side所示。由公理3，线段$CO$与直线$AB$相交于点$X$。由于$X$在$C$和$O$之间，我们有$OX < OC = r$，所以$X$在圆内，并且由@lem:cir-inside，它在$A$和$B$之间。因此$X$在角$\angle ACB$内，也在角$\angle AOB$内。点$D$在射线$CX$上，即射线$CO$，所以$D$也在$\angle ACB$内，并且由$(*)$
$$\angle ACB = \angle ACD + \angle DCB = \tfrac{1}{2}\angle AOD + \tfrac{1}{2}\angle DOB.$$
射线$OD$与射线$OC$方向相反，且$X$在$OC$上。因此$\angle AOD$与$\angle AOX$构成一个邻补角对，$\angle DOB$与$\angle XOB$也构成一个邻补角对。所以
$$\angle AOD + \angle DOB = (180^\circ - \angle AOX) + (180^\circ - \angle XOB) = 360^\circ - \angle AOB,$$
和 $\angle ACB = 180^\circ - \tfrac{1}{2}\angle AOB$。

::: figure fig:cir-far-side {fig=s16-cir-far-side width=0.42}
（b）部分：$C$和$O$在$AB$的两侧。线段$CO$与$AB$相交于$X$，并且$\angle ACB = \tfrac{1}{2}\angle AOD + \tfrac{1}{2}\angle DOB$。
:::

::: pitfall pit:cir-one-case (对一幅图给出的证明)
许多书用情形2的图来证明圆周角定理，然后就到此为止。情形2中的等腰三角形在情形3中不适用：圆心不在三角形$ABC$内部，三角形的角也不是两个底角之和。只根据一幅图得出的证明，只覆盖这幅图所画的位置。在完成证明前，要问一问：这些点能不能按另一种顺序排列，如@pit:cgr-all-isosceles所示？
:::

## 两个推论

当$O$位于直线$AB$上时，弦$AB$是直径，定理不再适用。此情形有其独立结论。欧几里得将其记载于《几何原本》第三卷第31命题，通常称为泰勒斯定理。

::: corollary cor:cir-semicircle (半圆中的角)
（a）如果$AB$是圆的直径，且$C$是圆上的另一点，则$\angle ACB = 90^\circ$。

（b）反之，若$\angle ACB = 90^\circ$，则$C$在以$AB$为直径的圆上。
:::

@fig:cir-same-arc(b)说明(a)；@fig:cir-same-arc(a)说明下一个推论。

::: figure fig:cir-same-arc {fig=s16-cir-same-arc width=0.85}
(a) 位于$C$和$D$的角都对着同一条弧$AB$，所以它们相等。(b) 半圆所对的角：$AB$是直径，并且$\angle ACB = 90^\circ$。
:::

::: proof
(a) 圆心$O$是$AB$的中点，所以它在角$\angle ACB$内部，并且$\angle ACB = \angle ACO + \angle OCB$（@fig:cir-same-arc(b)）。三角形$OAC$和$OBC$是等腰三角形，所以$\angle ACO = \angle A$，$\angle OCB = \angle B$。因此$\angle ACB = \angle A + \angle B$。再结合内角和$\angle A + \angle B + \angle ACB = 180^\circ$，就得到$2\angle ACB = 180^\circ$。

(b) 设$M$是$AB$的中点。由尺规公理，在射线$MC$的反向延长线上存在一点$E$，使$ME = MC$。四边形$ACBE$的两条对角线$AB$和$CE$在$M$处互相平分，所以由@thm:pgm-tests(c)可知它是平行四边形。由@thm:pgm-properties，有一个直角的平行四边形有四个直角，因此$ACBE$是矩形。由@thm:pgm-rectangle-rhombus(a)，矩形的两条对角线相等，所以$CE = AB$。于是$MC = \tfrac{1}{2}CE = \tfrac{1}{2}AB = MA$，并且$C$在以$M$为圆心、$MA$为半径的圆上。
:::

(b)部分说明：直角三角形斜边的中点到三个顶点的距离相等。一位木匠用三角板检查一个半圆形切口。他把三角板的直角顶点放进口，两条直角边分别穿过切口的两个端点。由(b)部分，这时直角顶点在以这两个端点为直径的圆上。如果直角顶点在每个位置都贴着曲线，切口就是真正的半圆。

::: corollary cor:cir-same-arc (同弧所对的角)
设$A$、$B$、$C$和$D$为圆上的四个点，其中$C$和$D$位于直线$AB$的同侧。则$\angle ACB = \angle ADB$。
:::

::: proof
如果$AB$是直径，那么两个角都是$90^\circ$，依据@cor:cir-semicircle。否则，如果$C$和$D$在$O$的同一侧，那么两个角都是$\tfrac{1}{2}\angle AOB$，依据@thm:cir-inscribed(a)。如果它们在另一侧，那么两个角都是$180^\circ - \tfrac{1}{2}\angle AOB$，依据@thm:cir-inscribed(b)。
:::

这回答了开头的问题。在@fig:cir-opening中，点$C_1$、$C_2$和$C_3$位于$AB$的一侧，因此它们看到的角度相同。点$D$位于另一侧，其角度为$180^\circ$减去它们的角度。

::: example ex:cir-angles (求角度)
在以$O$为圆心的圆中，弦$AB$满足$\angle AOB = 100^\circ$。优弧上一点$C$给出$\angle ACB = 50^\circ$，劣弧上一点$D$给出$\angle ADB = 180^\circ - 50^\circ = 130^\circ$。反过来：如果弦$PQ$的劣弧所对的圆周角是$35^\circ$，那么弦$PQ$的圆心角是$70^\circ$。
:::

::: check chk:cir-inscribed
1. 弦$AB$所对的圆心角为$\angle AOB = 140^\circ$。求$\angle ACB$：当$C$在优弧上时，以及当$C$在劣弧上时。
2. $AB$是一条直径，$C$在圆上，且$\angle CAB = 34^\circ$。求$\angle ABC$。
3. 在证明的第3种情形中，为什么不能使用第2种情形的三个等腰三角形？
:::
