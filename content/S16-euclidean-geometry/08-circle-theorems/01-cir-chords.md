---
title: 弦与圆心
---

第1章给出了圆的精确定义：以$O$为圆心、$r > 0$为半径的圆，是所有满足$OP = r$的点$P$组成的集合。本章中，除非另有说明，"圆"指以$O$为圆心、$r$为半径的圆。端点$P$在圆上的线段$OP$也叫半径，所以"半径"一词既指这条线段，也指它的长度$r$。点$X$满足$OX < r$时在圆内，满足$OX > r$时在圆外。

::: definition def:cir-chord (弦与圆心角)
圆的**弦**是两端都在圆上的线段。经过圆心的弦是直径。如果弦$AB$不是直径，圆心处的角$\angle AOB$就是它的**圆心角**。
:::

在@fig:cir-chord(a)中，$AB$是一条弦，$\angle AOB$是它的圆心角。直径$AB$按我们的定义没有圆心角，因为$A$、$O$、$B$三点共线。

::: figure fig:cir-chord {fig=s16-cir-chord width=0.85}
(a) 弦$AB$、它的圆心角$\angle AOB$，以及它的中点$M$。直线$OM$垂直于$AB$。(b) $A$与$B$之间的点$X$在圆内。$B$延长线上的点$Y$在圆外。
:::

## 一条弦上的点

图中显示弦在圆内。第一个引理证明了这一点，也指出了直线$AB$上其他点的位置。本章许多关于位置关系的事实都归结于此。

::: lemma lem:cir-inside (一条弦上的点)
设$A$和$B$为圆上的两点，设$X$为直线$AB$上的点，且不同于$A$和$B$。若$X$位于$A$与$B$之间，则$X$在圆内。若$X$不位于$A$与$B$之间，则$X$在圆外。
:::

::: proof
先设$AB$是直径。那么$O$是$AB$的中点。把直尺放在直线$AB$上，使$O$对准0（@def:prf-axiom-ruler），于是$A$和$B$分别对准$-r$和$r$。落在刻度$x$处的点$X$在$A$和$B$之间，当且仅当$-r < x < r$（@prop:prf-between-numbers），即当$OX = |x| < r$时。

现在假设$AB$不是直径，如图@fig:cir-chord(b)所示。三角形$OAB$有$OA = OB = r$。它的底角$\angle OAB$和$\angle OBA$相等，由@thm:cgr-base-angles可知，且它们是锐角，由@cor:pll-one-obtuse可知。

设$X$位于$A$与$B$之间。角$\angle OXA$和角$\angle OXB$构成一个平角，因此其中一个角至少为$90^\circ$。将点命名使得这成立为$\angle OXB$。在三角形$OXB$中，角$X$大于锐角角$B$，所以由@thm:iso-larger-side(b)可知，与角$X$相对的边$OB$比与角$B$相对的边$OX$更长。因此$OX < r$。

设$X$在直线$AB$上，但不在$A$与$B$之间。在一条直线上有三个点时，其中一点必在另两点之间（@prop:prf-between-numbers），所以$A$在$X$与$B$之间，或$B$在$A$与$X$之间。将点命名，使$B$在$A$与$X$之间。角$\angle OBA$与角$\angle OBX$构成一个平角，因此$\angle OBX = 180^\circ - \angle OBA$，且这个值大于$90^\circ$。在三角形$OBX$中，边$OX$是钝角的对边，因此它是最长边，依据@cor:iso-longest-side。所以$OX > OB = r$。
:::

::: corollary cor:cir-line-twice (一条直线与一个圆最多相交两次。)
一条直线和一个圆至多有两个公共点。
:::

::: proof
假设一条直线上有三个点在圆上。其中一点在另外两点之间。由@lem:cir-inside可知，它在圆内，所以不在圆上。这与假设矛盾。
:::

## 从圆心引出的垂线

在@fig:cir-chord(a)中，从圆心到弦中点的线段看起来垂直于弦。它确实垂直。

::: theorem thm:cir-chord-perp (从圆心向弦作垂线，会平分该弦。)
设$AB$为圆心为$O$的圆的一条弦，设$M$为$AB$的中点。

（a）线段$AB$的垂直平分线经过$O$。

（b）如果$AB$不是直径，那么直线$OM$垂直于$AB$，且$M$是从点$O$向直线$AB$所作垂线的垂足。
:::

::: proof
（a）我们有 $OA = OB = r$。所以 $O$到 $A$和 $B$的距离相等，由 @thm:iso-perp-bisector可知，它位于线段 $AB$的垂直平分线上。

（b）首先，点$O$不在直线$AB$上。否则的话，$O$是这条直线上与$OA = OB$重合的点，而这样的点只有中点$M$。（直线上的点若超出$A$或超出$B$，就离其中一端更近。）这样$AB$就是直径了。所以$O \ne M$。线段$AB$的垂直平分线经过$M$，由（a）也经过$O$，所以它就是直线$OM$。因此$OM \perp AB$。由@thm:pll-perpendicular-exists可知，过$O$且垂直于直线$AB$的直线只有一条，所以垂足是$M$。
:::

用文字说：从圆心向弦作的垂线，交弦于弦的中点；从圆心到弦中点的线段垂直于弦。

::: example ex:cir-chord-length (弦的长度)
一个圆的半径是10 cm，弦$AB$到圆心的距离是6 cm。设$M$是从$O$向$AB$所作垂线的垂足。由@thm:cir-chord-perp可知，$M$是$AB$的中点。三角形$OMB$在$M$处是直角，所以由勾股定理（第7章），$MB^2 = 10^2 - 6^2 = 64$。所以$MB = 8$cm，$AB = 16$cm。
:::

## 过三点的圆

在地面上发现了一块破损的圆盘碎片。要画出整个圆盘，需要找到它的圆心。在碎片边缘标出三个点$A$、$B$和$C$。由@thm:cir-chord-perp(a)可知，圆心在线段$AB$的垂直平分线上，也在线段$BC$的垂直平分线上。圆心就是这两条线的交点（@fig:cir-three-points）。下一个命题说明，这样作图总是可行的。

::: proposition prop:cir-three-points (过三点的唯一的圆)
设$A$、$B$和$C$是三个不共线的点。经过$A$、$B$和$C$的圆只有一个。它的圆心是$AB$和$BC$的垂直平分线的交点。
:::

::: figure fig:cir-three-points {fig=s16-cir-three-points width=0.5}
$AB$的垂直平分线$m$与$BC$的垂直平分线$n$相交于$O$。以$O$为圆心、过$B$的圆也经过$A$和$C$。
:::

::: proof
设$m$和$n$分别是$AB$和$BC$的垂直平分线。

直线$m$和$n$相交。假设它们不相交，那么$m \parallel n$。直线$AB$垂直于$m$，所以由@cor:pll-perp-to-parallel可知，它也垂直于$n$。直线$BC$也垂直于$n$。因此，直线$AB$和$BC$都垂直于$n$，并且都经过$B$。点$B$不在$n$上，因为$B$到$B$和$C$的距离不相等。所以由@thm:pll-perpendicular-exists可知，这两条直线是同一条直线，于是$A$、$B$、$C$三点共线。这与假设矛盾。

设$O$是$m$和$n$的交点。由@thm:iso-perp-bisector可知，$OA = OB$，$OB = OC$。所以以$O$为圆心、以$OB$为半径的圆经过这三个点。

这样的圆只有一个。过$A$、$B$和$C$的任意一个圆，其圆心到$A$和$B$的距离相等，到$B$和$C$的距离也相等，所以圆心在$m$上，也在$n$上。两条不同的直线至多相交于一点（@thm:prf-lines-meet-once），所以圆心是$O$，半径是$OB$。
:::

所以两个不同的圆至多有两个公共点：如果它们有三个公共点，它们就是同一个圆。第9章会给这个圆起名字，并说明第三条垂直平分线也经过$O$。

## 等弦

同一个圆中，长度相等的弦到圆心的距离相等；反过来也对。

::: proposition prop:cir-equal-chords (等弦)
设$AB$和$CD$是同一个圆的两条弦，都不是直径。下面三个说法等价：(i) $AB = CD$；(ii) $\angle AOB = \angle COD$；(iii) 两条弦到圆心的距离相等。
:::

::: proof
（i）和（ii）。三角形$OAB$和$OCD$中$OA = OC$，$OB = OD$，（四条线段都是半径）。如果$AB = CD$，那么由SSS（@thm:cgr-sss）可知两个三角形全等，所以$\angle AOB = \angle COD$。如果$\angle AOB = \angle COD$，那么由SAS可知它们全等，所以$AB = CD$。

（i）和（iii）。设$M$和$N$分别是$AB$和$CD$的中点。由@thm:cir-chord-perp可知，$OM$和$ON$分别是点$O$到两条弦的距离，三角形$OMB$和$OND$分别在$M$和$N$处是直角。它们的斜边$OB$和$OD$相等。如果$AB = CD$，那么$MB = ND$，由RHS（@thm:iso-rhs）可知两个三角形全等，所以$OM = ON$。如果$OM = ON$，那么同样由RHS可知两个三角形全等，所以$MB = ND$，$AB = 2MB = 2ND = CD$。
:::

::: check chk:cir-chords
1. 一个圆的半径是13，一条弦长24。这条弦到圆心的距离是多少？
2. 一名学生说，如果圆足够大，一条直线可以截圆于三点。哪个结论说明这是错的？
3. 一个圆中两条弦到圆心的距离都是4 cm，其中一条长9 cm。另一条长多少？
:::
