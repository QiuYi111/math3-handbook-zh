---
title: 切线
---

由@cor:cir-line-twice可知，一条直线与圆可以有两个公共点、一个公共点，或者没有公共点。这三种情况各有名称。

::: definition def:cir-tangent (割线与切线)
与圆交于两点的直线叫做圆的**割线**。与圆恰好交于一点的直线叫做**圆的切线**。这个公共点叫做切点，我们说这条直线在此处与圆相切。
:::

平路上的车轮显示了切线：路面只在轴正下方的一点与车轮接触。路面垂直于指向下方的辐条。第一个定理说明，这种情况总是如此。

::: theorem thm:cir-tangent-radius (切线垂直于半径)
设$P$为圆心为$O$的圆上的一个点，设$\ell$为经过$P$的一条直线。

（a）如果$\ell \perp OP$，那么$\ell$是圆在点$P$处的切线。

（b）如果$\ell$是圆在点$P$处的切线，那么$\ell \perp OP$。
:::

图@fig:cir-tangent画出了这个定理的两部分。

::: figure fig:cir-tangent {fig=s16-cir-tangent width=0.85}
（a）直线$\ell$垂直于$OP$。$\ell$上任何其他点$Q$都满足$OQ > OP$，所以在圆外。（b）直线$\ell$不垂直于$OP$。满足$FQ = FP$的点$Q$是$\ell$与圆的另一个公共点。
:::

::: proof
（a）这里$P$是从点$O$向$\ell$所作垂线的垂足（@fig:cir-tangent(a)）。对$\ell$上的每个点$Q \ne P$，由@thm:iso-shortest可知$OQ > OP = r$。所以$Q$在圆外，$\ell$与圆只有一个公共点$P$。

（b）我们证明逆否命题：如果$\ell$不垂直于$OP$，那么$\ell$与圆还有第二个公共点。如果$\ell$经过$O$，那么由尺规公理，与$OP$反向的射线上有一点$Q$，使$OQ = r$成立，于是点$Q$是$\ell$与圆的第二个公共点。如果$\ell$不经过$O$，设$F$是从$O$向$\ell$所作垂线的垂足（@fig:cir-tangent(b)）。这时$F \ne P$，因为$\ell$不垂直于$OP$。由尺规公理，$\ell$上存在一点$Q$，使$F$在$P$和$Q$之间，并且$FQ = FP$。三角形$OFP$和$OFQ$有公共边$OF$，在$F$处都是直角，且$FP = FQ$。由SAS可知它们全等，所以$OQ = OP = r$。因此$Q \ne P$在圆上。
:::

由@thm:prf-perpendicular-unique可知，经过点$P$且垂直于$OP$的直线只有一条，所以圆上每一点处都只有一条切线。命题（a）的证明还说明，切线上除$P$以外的每个点都在圆外。下一条说明指出，圆位于它的切线的哪一侧。

::: remark rem:cir-one-side (一个圆位于每条切线的一侧。)
设$\ell$为点$P$处的切线。圆上的每个点$Q \ne P$都在$\ell$的同一侧，与圆心$O$同侧。事实上，线段$OQ$上的每个点$X \ne Q$都满足$OX < OQ = r$，所以它在圆内，不在$\ell$上。点$Q$也不在$\ell$上，因为$Q \ne P$。所以线段$OQ$不与$\ell$相交，由公理3(b)可知，$Q$在$O$的同一侧。
:::

## 到圆心的距离

一条直线是割线还是切线，仅取决于它到圆心的距离（@def:iso-distance-to-line）。

::: proposition prop:cir-line-distance (一条直线和一个圆)
设$d$为从圆心$O$到直线$\ell$的距离。

（a）若$d > r$，则该直线不与圆相交。

（b）若$d = r$，则该直线是圆的切线。

如果$d < r$，这条直线是圆的割线。
:::

::: proof
设$F$为从$O$向$\ell$所作垂线的垂足，因此$OF = d$。由@thm:iso-shortest知，$\ell$上的每一点$Q$都满足$OQ \ge d$。

（a）$\ell$上的每个点到$O$的距离都至少为$d > r$，因此它在圆外。

(b) 点 $F$在圆上，且 $\ell \perp OF$。由 @thm:cir-tangent-radius(a)，$\ell$是点 $F$处的切线。

设$t = \sqrt{r^2 - d^2}$（正数）。由直尺公理，$\ell$上有两点$Q_1$和$Q_2$，使$F$在它们之间，且$FQ_1 = FQ_2 = t$。若$d = 0$，则$F = O$且$OQ_1 = OQ_2 = t = r$。若$d > 0$，则三角形$OFQ_1$在$F$处为直角，由勾股定理（第7章），$OQ_1^2 = d^2 + t^2 = r^2$。同理$OQ_2 = r$。所以$\ell$与圆交于$Q_1$和$Q_2$两点。
:::

圆内的点$X$到$O$的距离小于$r$，所以每条经过$X$的直线到$O$的距离至多为$OX < r$。由（c），每条经过圆内一点的直线都是割线；由@lem:cir-inside，该点位于直线与圆的两个交点之间。

## 从一点引出的两条切线

从圆外一点$P$可以向圆引两条切线。它们的存在依据第11章的圆公理。这里我们证明这两条切线具有什么共同点。

::: theorem thm:cir-equal-tangents (从一点引出的两条切线)
设$P$为圆外一点，圆心为$O$，从$P$引两条不同的切线，分别与圆相切于$A$和$B$。则

(a) $PA = PB$;

（b）$\angle APO = \angle BPO$和$\angle AOP = \angle BOP$；

（c）直线$PO$是弦$AB$的垂直平分线。
:::

@fig:cir-equal-tangents展示了两条切线，以及它们与半径构成的筝形。

::: figure fig:cir-equal-tangents {fig=s16-cir-equal-tangents width=0.6}
从$P$引出的切线分别与圆相切于$A$和$B$。直角三角形$OAP$和$OBP$全等，因此$PA = PB$，且$OAPB$是一个风筝形。
:::

::: proof
由@thm:cir-tangent-radius(b)，得$\angle OAP = \angle OBP = 90^\circ$(@fig:cir-equal-tangents)。直角三角形$OAP$和$OBP$有相同的斜边$OP$，且相等的直角边$OA = OB = r$。由RHS（@thm:iso-rhs）可知，$\triangle OAP \cong \triangle OBP$，结合$O \to O$、$A \to B$、$P \to P$。对应部分可得(a)和(b)。对于(c)，$P$和$O$到$A$和$B$的距离相等，且$P \ne O$。由@thm:iso-perp-bisector知，二者均位于线段$AB$的垂直平分线上，因此直线$PO$即为此垂直平分线。
:::

线段$PA$和$PB$是从$P$引向圆的切线段。因此该定理说明：从一点到圆的两条切线段相等。

::: example ex:cir-tangent-lengths (一个触碰三条边的圆)
一个三角形$ABC$有$AB = 7$、$BC = 8$和$CA = 9$，一个圆分别与三边相切于点$D$在$BC$上，点$E$在$CA$上，点$F$在$AB$上。第九章说明这样的圆存在。设$x = AE = AF$、$y = BF = BD$和$z = CD = CE$；这些成对的量由@thm:cir-equal-tangents(a)相等。则$x + y = 7$、$y + z = 8$和$z + x = 9$。相加得$2(x + y + z) = 24$，所以$x + y + z = 12$。因此$z = 12 - 7 = 5$、$x = 12 - 8 = 4$和$y = 12 - 9 = 3$。
:::

::: pitfall pit:cir-touch-cross (其他曲线的切线)
对于圆而言，一条只有一个公共点的直线等同于一条与圆相切且不穿过圆的直线，由@rem:cir-one-side可知。对于其他曲线，这两种概念是不同的。直线$x = 1$仅在点$(1, 1)$处与抛物线$y = x^2$相交，但它在该点穿过抛物线，因此不能按照S15中的定义视为切线。不要将“只有一个公共点”这一定义用于除圆以外的曲线。
:::

::: check chk:cir-tangents
1. 从$P$引出的一条切线，与半径为5的圆相切于$A$和$PA = 12$。求$PO$。
2. 一个圆的半径是4。一条直线到圆心的距离为3时，它与圆有几个公共点？距离为4时呢？距离为5时呢？
3. 从$P$引出的切线分别与圆心为$O$的圆相切于$A$和$B$，以及$\angle AOB = 130^\circ$。求$\angle APB$。
:::
