---
title: 答案与解法
---

## 自我检测

::: answer chk:cir-chords
1. 5. 从$O$作$M$的垂线，垂足是弦的中点，因此$MB = 12$，且$OM^2 = 13^2 - 12^2 = 25$。
2. @cor:cir-line-twice：无论半径多大，一条直线与一个圆最多有两个公共点。
3. 9 厘米，由@prop:cir-equal-chords可得。
:::

::: answer chk:cir-tangents
1. $PO = 13$。三角形$OAP$在$A$处是直角（@thm:cir-tangent-radius），所以$PO^2 = 5^2 + 12^2 = 169$。
2. 两个、一个或没有公共点，由@prop:cir-line-distance可得。
3. $50^\circ$。四边形$OAPB$在$A$和$B$处的角都是直角，它的四个角加起来等于$360^\circ$，所以$\angle APB = 360^\circ - 90^\circ - 90^\circ - 130^\circ$。
:::

::: answer chk:cir-inscribed
1. 优弧上是$70^\circ$，劣弧上是$110^\circ$，由@thm:cir-inscribed可得。
2. $56^\circ$。由@cor:cir-semicircle，$\angle ACB = 90^\circ$，所以$\angle ABC = 90^\circ - 34^\circ$。
3. 在情况3中，圆心不在三角形$ABC$的内部。因此，三角形在$A$、$B$和$C$处的角不是底角之和，情况2的计算不成立。
:::

::: answer chk:cir-cyclic
1. $\angle C = 180^\circ - 75^\circ = 105^\circ$和$\angle D = 180^\circ - 110^\circ = 70^\circ$，由@thm:cir-cyclic。
2. 是的，风筝形是凸的，且$\angle B + \angle D = 90^\circ + 90^\circ = 180^\circ$，所以由@thm:cir-cyclic-converse（对$B$、$D$这对角）可知它是圆内接四边形。
3. 另一侧是$40^\circ$，由@thm:cir-tangent-chord可得；同侧是$180^\circ - 40^\circ = 140^\circ$，做法与@thm:cir-cyclic的证明相同。
:::

::: answer chk:cir-power
1. $PD = 6 \cdot 4 / 3 = 8$，由@thm:cir-intersecting-chords得出。
2. $\sqrt{5 \cdot 20} = 10$，由@prop:cir-tangent-secant得出。
3. 点的幂是$3^2 - 5^2 = -16$，且$PA \cdot PB = 16$，由@prop:cir-power可得。
:::

## 练习题的解答

::: solution exr:cir-chord-numbers
由@thm:cir-chord-perp，从$O$引出的垂线交弦于其中点，所以由勾股定理得$r^2 = d^2 + (c/2)^2$。

（a）$d^2 = 169 - 25 = 144$，所以 $d = 12$。

（b）$(c/2)^2 = 625 - 49 = 576$，所以$c/2 = 24$和$c = 48$。

（c）$r^2 = 36 + 64 = 100$，所以 $r = 10$。
:::

::: solution exr:cir-words
(a) 正确：直径是两端都在圆上的线段。

(b) 正确，根据圆的切线定义（@def:cir-tangent）。

(c) 正确，由@thm:cir-chord-perp(a)可知。

（d）错误。当两者对着同一条劣弧时，圆周角是圆心角的一半（@thm:cir-inscribed）。

（e）错误。不是正方形的菱形不是圆内接四边形（@ex:cir-rectangle-cyclic）。只有矩形是圆内接平行四边形（@exr:cir-parallelogram）。

(f) 正确。三角形的顶点不共线，因此适用@prop:cir-three-points。
:::

::: solution exr:cir-angle-numbers
（a）$\angle ACB = 42^\circ$，由@thm:cir-inscribed(a)可得。点$D$与$O$在$AB$的两侧，所以由@thm:cir-inscribed(b)得$\angle ADB = 180^\circ - 42^\circ = 138^\circ$。

（b）$\angle AOB = 2 \cdot 62^\circ = 124^\circ$，且$\angle ADB = 180^\circ - 62^\circ = 118^\circ$。

（b）$\angle ACB = 90^\circ$，由@cor:cir-semicircle可得，所以$\angle CBA = 90^\circ - 27^\circ = 63^\circ$。
:::

::: solution exr:cir-cyclic-numbers
（a）由@thm:cir-cyclic得$\angle C = 180^\circ - 68^\circ = 112^\circ$和$\angle D = 180^\circ - 97^\circ = 83^\circ$。

（b）$2x + 3x = 180$，所以$x = 36$，这两个角是$72^\circ$和$108^\circ$。

（c）角$\angle ABC$和$\angle CBE$是邻补角，所以$\angle ABC = 106^\circ$。于是$\angle D = 180^\circ - 106^\circ = 74^\circ$。$B$处的外角等于对顶点$D$处的内角。
:::

::: solution exr:cir-power-numbers
（a）$8 \cdot 3 = 4 \cdot PD$，所以由@thm:cir-intersecting-chords得$PD = 6$。

（b）$PB = PA + AB = 16$，所以由@prop:cir-tangent-secant得$PT^2 = 4 \cdot 16 = 64$和$PT = 8$。

（b）$3 \cdot 10 = 5 \cdot PD$，所以由@prop:cir-secants得$PD = 6$和$CD = PD - PC = 1$。
:::

::: solution exr:cir-tangent-numbers
（a）角$\angle OAP$是直角（@thm:cir-tangent-radius），所以$PA^2 = 10^2 - 6^2 = 64$和$PA = 8$。

（b）四边形$OAPB$在$A$和$B$处的角是直角，所以$\angle AOB = 360^\circ - 180^\circ - 74^\circ = 106^\circ$。@exr:cir-tangent-angle证明了这个规律。
:::

::: solution exr:cir-diameter-longest
每条直径的长都是$2r$。设$AB$是一条不是直径的弦。那么$O$不在直线$AB$上（见@thm:cir-chord-perp的证明），$OAB$是一个三角形。由三角形不等式（@thm:iso-triangle-inequality）得$AB < OA + OB = 2r$。
:::

::: solution exr:cir-parallel-chords
凸四边形$ABDC$的四条边是$AB$、$BD$、$DC$和$CA$，四个顶点都在圆上，所以它是圆内接四边形。它的对角在$A$和$D$处，由@thm:cir-cyclic得$\angle BAC + \angle BDC = 180^\circ$。直线$AB$与$CD$平行，由凸性可知$B$与$D$在其截线$AC$的同侧。因此同旁内角之和为$180^\circ$：$\angle BAC + \angle ACD = 180^\circ$（由@thm:pll-parallel-alternate与邻补角可得）。所以$\angle ACD = \angle BDC$。

点$B$和点$D$在直线$AC$的同侧，因此由@cor:cir-same-arc得$\angle ADC = \angle ABC$。平行线被截线$BC$所截时，形成相等的内错角$\angle ABC = \angle BCD$，因为$A$与$D$位于$BC$的两侧（@lem:pgm-diagonals）。所以$\angle ADC = \angle BCD$。

三角形$ACD$和$BDC$有公共边$CD$，$\angle ACD = \angle BDC$和$\angle ADC = \angle BCD$。由ASA（@thm:cgr-asa），在$A \to B$、$C \to D$、$D \to C$处，它们全等。所以$AC = BD$。
:::

::: solution exr:cir-tangent-angle
由@thm:cir-equal-tangents(c)，直线$OP$是$AB$的垂直平分线；设它与$AB$相交于中点$Y$。在直角三角形$OAP$中，$O$处和$P$处的角都是锐角，所以从$A$向它所作垂线的垂足$Y$在$O$和$P$之间。若不然，$AYO$和$AYP$这两个三角形中有一个至少有两个角不小于$90^\circ$，这与@cor:pll-one-obtuse矛盾。由于$Y$在$A$和$B$之间，它在角$\angle AOB$和角$\angle APB$的内部，所以
$$\angle AOB + \angle APB = (\angle AOY + \angle YOB) + (\angle APY + \angle YPB).$$
在直角三角形$OAP$和$OBP$中，锐角之和为$90^\circ$（@cor:pll-angle-facts），所以$\angle AOP + \angle APO = 90^\circ$和$\angle BOP + \angle BPO = 90^\circ$。和为$180^\circ$。

如果$C$在优弧上，则它位于$O$的一侧，因此$\angle ACB = \tfrac{1}{2}\angle AOB$由@thm:cir-inscribed(a)得证，且$\angle APB = 180^\circ - 2\angle ACB$。
:::

::: solution exr:cir-pitot
圆与$AB$、$BC$、$CD$和$DA$相切于$K$、$L$、$M$和$N$。由@thm:cir-equal-tangents(a)可知，从每个顶点引出的两条切线段相等：$AK = AN = a$、$BK = BL = b$、$CL = CM = c$和$DM = DN = d$。每个切点位于其对应边上，因此有$AB = a + b$、$CD = c + d$、$BC = b + c$和$DA = d + a$。两个和$AB + CD$与$BC + DA$都等于$a + b + c + d$。
:::

::: solution exr:cir-parallelogram
平行四边形具有相等的对角，$\angle A = \angle C$（@thm:pgm-properties）。如果它是圆内接四边形，则$\angle A + \angle C = 180^\circ$（@thm:cir-cyclic），所以$\angle A = \angle C = 90^\circ$，同样地$\angle B = \angle D = 90^\circ$。因此它是一个矩形。

设$ABCD$为一个梯形，具有$AB \parallel DC$；它是凸的。平行线产生$\angle A + \angle D = 180^\circ$和$\angle B + \angle C = 180^\circ$，它们是同侧内角，对应截线为$AD$和$BC$。若$ABCD$是圆内接四边形，则$\angle A + \angle C = 180^\circ$，因此$\angle C = \angle D$，且$\angle A = 180^\circ - \angle D = 180^\circ - \angle C = \angle B$。反之，若$\angle A = \angle B$，则$\angle A + \angle C = \angle B + \angle C = 180^\circ$，且$ABCD$是圆内接四边形，由@thm:cir-cyclic-converse得证。
:::

::: solution exr:cir-median-right
点$M$是$AB$的中点，所以$MA = MB = \tfrac{1}{2}AB = MC$。因此，$A$、$B$和$C$在以$M$为圆心、$MA$为半径的圆上，且$AB$是该圆的直径。由@cor:cir-semicircle(a)得，$\angle ACB = 90^\circ$。
:::

::: solution exr:cir-horizon
以公里为单位计算，使用$2R = 12\,742$。如同@ex:cir-horizon所示，从高度$h$处看到地平线的距离为$\sqrt{h(2R + h)}$。对于灯塔，距离为$\sqrt{0.045 \cdot 12\,742.045} \approx \sqrt{573.4} \approx 23.9$公里；对于船只，距离为$\sqrt{0.010 \cdot 12\,742.01} \approx \sqrt{127.4} \approx 11.3$公里。两盏灯之间的视线必须高于海面。在最远距离时，视线恰好接触两盏灯的地平线上的一个点，因此距离约为$23.9 + 11.3 = 35.2$公里。
:::

::: solution exr:cir-common-chord
两圆的圆心不同：同心且有一个公共点的两个圆半径相同，所以是同一个圆。圆心$O_1$到$A$和$B$的距离相等，因为这两点都在第一个圆上；$O_2$也是如此。由@thm:iso-perp-bisector，两个圆心都在$AB$的垂直平分线上。两点确定一条直线，所以直线$O_1 O_2$就是这条垂直平分线。
:::

::: solution exr:cir-altitudes
角度$\angle BEC$和$\angle BFC$是直角，因此由@cor:cir-semicircle(b)可知，点$E$和$F$位于以$BC$为直径的圆上。在锐角三角形中，垂足落在边上，所以$E$在$A$与$C$之间，且$F$在$A$与$B$之间。

点$E$和点$B$位于直线$CF$的两侧。确实，$F$在$A$与$B$之间，因此$A$和$B$位于相反侧，且$E$在射线$CA$上，所以它在$A$的一侧。如同证明@thm:cir-cyclic一样，$\angle FEC + \angle FBC = 180^\circ$。角$\angle AEF$和角$\angle FEC$构成一个平角，所以$\angle AEF = 180^\circ - \angle FEC = \angle FBC = \angle ABC$。
:::

::: solution exr:cir-arc-locus
设$M$为$AB$的中点。它在圆（@lem:cir-inside）内部，因此直线$MP$是割线，与圆相交于射线$MP$上的点$P'$。点$P'$位于点$AB$的某一侧，该侧包含$P$和$C$（@lem:prf-ray-one-side），所以$\angle AP'B = \angle ACB = \angle APB$由@cor:cir-same-arc得证。若$P \ne P'$，则其中一点在$M$与另一点之间，而证明@thm:cir-cyclic-converse中的外角论证表明，点$P$和点$P'$处的角不相等。所以$P = P'$。
:::

::: solution exr:cir-tangent-chord-converse
在$A$处的切线不是直线$AB$，因此它在$AB$的两侧都有点；设$T'$是位于$T$一侧的点。由@thm:cir-tangent-chord知，$\angle T'AB = \angle ACB = \angle TAB$。射线$AT$和$AT'$在直线$AB$的同一侧，并且与$AB$成相同的角，所以根据公理4(b)，它们是同一条射线。因此，$T$在$A$处的切线上。
:::

::: solution exr:cir-two-tangent-circles
设$O_1$和$O_2$为圆心。两个半径$O_1 P$和$O_2 P$均垂直于$\ell$（@thm:cir-tangent-radius），且两圆位于$\ell$的两侧，因此$P$在线段$O_1$与$O_2$之间，在一条直线$m \perp \ell$上。

如果直线$AB$是$m$，那么在$A$和$B$处的切线都垂直于$m$，因此它们互相平行。否则，三角形$O_1 PA$和$O_2 PB$是等腰三角形。它们在$P$处的角是竖直角，因此相等，底角也相等：$\angle O_1 AP = \angle O_2 BP$。这些是直线$O_1 A$和$O_2 B$与截线$AB$的内错角，所以$O_1 A \parallel O_2 B$（@thm:pll-alternate-parallel）。在$A$处的切线垂直于$O_1 A$，因此也垂直于$O_2 B$（@cor:pll-perp-to-parallel）。在$B$处的切线也垂直于$O_2 B$。两条不同的直线若都垂直于同一条直线，则它们平行（@cor:pll-corresponding-parallel），因此只需证明这两条切线是不同的直线。在$A$处的切线仅与第一个圆相交于$A$，而直线$AB$也经过该圆上的点$P \ne A$，因此在$A$处的切线不是直线$AB$。过点$A$和$B$的直线是直线$AB$，因此在$A$处的切线不经过$B$，也不是在$B$处的切线。所以这两条切线不同，且互相平行。
:::

::: solution exr:cir-all-isosceles
（a）由@thm:cir-inscribed可知，圆周角等于其所对弧度的一半。相等的角$\angle BAP$和$\angle CAP$分别对应不包含$A$的弧$BP$和$CP$，因此这两段弧的度数相等。由于每个角都是$\angle A < 180^\circ$的一半，这两段弧均小于$180^\circ$，故均为劣弧，且对应的圆心角$\angle BOP = \angle COP$相等。由@prop:cir-equal-chords、$PB = PC$及@thm:iso-perp-bisector可知，点$P$位于线段$BC$的垂直平分线上。

角平分线$A$与线段$BC$的垂直平分线是不同的直线。如果它们相同，那么$A$会在线段$BC$的垂直平分线上，且$AB = AC$。两条不同的直线至多有一个交点，因此$P$是它们的交点，即$P$点，为@pit:cgr-all-isosceles的点。

（b）线段$BC$与直线$AP$相交于$D$，因此$B$和$C$位于直线$AP$的两侧。它们都在圆上，所以如同证明@thm:cir-cyclic中弦$AP$的情形一样，$\angle ABP + \angle ACP = 180^\circ$。如果这两个角都是直角，那么三角形$ABP$和$ACP$在$B$和$C$处都有直角，在$A$处有相等的角，并且共有边$AP$。由AAS（@thm:pll-aas）可知它们全等，故$AB = AC$。

由（b）可知，两个角中一个为钝角，另一个为锐角。命名点，使得 $\angle ABP > 90^\circ > \angle ACP$。

垂足$E$不是$B$，因为$\angle ABP \ne 90^\circ$。如果$E$在射线$BA$上，那么三角形$PBE$在$E$处是直角，在$B$处是钝角$\angle PBE = \angle PBA$，这与@cor:pll-one-obtuse矛盾。所以$E$在$BA$的反向射线上：它在直线$AB$上，位于$B$之外，在边$AB$的外侧。

垂足$F$不在$C$处，因为$\angle ACP \ne 90^\circ$；它也不在$A$处，因为$\angle PAC = \tfrac{1}{2}\angle A < 90^\circ$。如果$F$在$C$的另一侧，那么三角形$PCF$在$F$处是直角，而$\angle PCF = 180^\circ - \angle ACP > 90^\circ$处的角在$C$处。如果$F$在$A$的另一侧，那么三角形$PAF$在$F$处是直角，而$\angle PAF = 180^\circ - \angle PAC > 90^\circ$处的角在$A$处。这两种情况都不可能，所以$F$在$A$和$C$之间，位于它们所在直线的一侧。

所以在错误证明的第4步中，$AC = AF + FC$但$AB = AE - EB$，结论不成立。
:::

::: solution exr:cir-power-line
点$P$在直线$AB$上，但不在$A$与$B$之间，因此由@lem:cir-inside可知，它在两个圆之外。设$PT_1$和$PT_2$为两个圆的切线段。由@prop:cir-tangent-secant，$PT_1^2 = PA \cdot PB$和$PT_2^2 = PA \cdot PB$。所以$PT_1 = PT_2$。

设一条公切线分别在$T_1$和$T_2$处与两圆相切，并与直线$AB$交于$M$。切线上除切点外的任意一点都在其所在圆的外部，因此$M$不在$A$与$B$之间，由@lem:cir-inside可知。若$M$等于$A$，则$A$将同时位于两条切线上，即为每条切线的切点，从而有$T_1 = T_2 = A$；我们排除此情形。因此由第一部分可知，$MT_1 = MT_2$。由于$T_1 \ne T_2$共线且过$M$，而$M$到它们的距离相等，故$M$是$T_1 T_2$的中点。
:::
