---
title: 答案与解法
---

## 自我检测

::: answer chk:ctr-concurrent
1. 如果三条线共点，就只有一个点；否则有三个点，每两条线交于一个点。
2. 示意图只能画到铅笔线的宽度，而且只对图中画的三角形有效。几条线可能偏离共同点不到1毫米（@pit:ctr-drawing）。
3. $D$位于$A$与$C$之间，且$E$位于$A$与$B$之间，因此@lem:ctr-cevians-cross适用。
4. 由公理3可知，一条直线的两侧（@def:prf-axiom-plane）。
:::

::: answer chk:ctr-circumcentre
1. 斜边是 $\sqrt{25 + 144} = 13$ cm，由 @prop:ctr-right-triangle 可得外接圆半径为 6.5 cm。
2. @prop:cir-three-points说明了垂直平分线$m$与$AB$的垂直平分线$n$与$BC$相交这一步。
3. 我们证明，$m$与$n$的交点$O$在第三条垂直平分线上。因此，第三条垂直平分线经过$O$，并在该点与$m$和$n$相交。
4. $PA = PC$，因为两者都是半径。由@thm:iso-perp-bisector可知，$P$位于$AC$的垂直平分线上。
:::

::: answer chk:ctr-incentre
1. $s = 15$ 厘米，所以 $r = 30 / 15 = 2$ 厘米。
2. 要在$A$处应用@thm:iso-angle-bisector(b)，$AB$和$AC$上的垂足必须落在角的边上。角小于$90^\circ$时，由@exr:iso-feet-on-arms可知确实如此。角为钝角时，这一条件可能不成立（@rem:iso-feet）。
3. $\angle BIC = 90^\circ + 40^\circ = 130^\circ$.
4. 外接圆经过三个顶点。内切圆与三条边相切。
:::

::: answer chk:ctr-centroid
1. $CG = 6$ 厘米 和 $GF = 3$ 厘米。
2. 三角形$ABC$中的中点定理（@thm:pgm-midpoint）。
3. $E$位于$A$与$C$之间，且$F$位于$A$与$B$之间，因此@lem:ctr-cevians-cross适用。
4. $\left(\tfrac{1 + 5 + 3}{3}, \tfrac{2 + 2 + 8}{3}\right) = (3, 4)$.
:::

::: answer chk:ctr-orthocentre
1. 在$B$：两条直角边$BA$和$BC$是两条高，它们相交于$B$。
2. 平行四边形$ABA'C$的对边相等（@thm:pgm-properties）。
3. 高线上没有“到某两点距离相等”之类的性质，因此不能用这种方法检验一个点是否在第三条高线上。
4. 设$D$为$BC$的中点。则$AD \perp BC$和$AD = \sqrt{25 - 9} = 4$厘米。重心位于$AD$上，距$GD = \tfrac{1}{3} AD = \tfrac{4}{3}$厘米，这是它到$BC$的距离。
:::

::: answer chk:ctr-euler-line
1. $GH = 6$ 厘米 和 $OH = 9$ 厘米。
2. 由@thm:smr-sas可用SAS判定全等。边$GA$和$GH'$分别是$GD$和$GO$的两倍。
3. 如果$O$在直线$AD$上，则三角形$GAH'$和$GDO$不存在：它们的顶点共线。
4. 它们是同一个点（@ex:ctr-isosceles-centres）。
:::

## 练习题

::: solution exr:ctr-match
（a）外心，即三条边的垂直平分线的交点。（b）内心，即三条角平分线的交点。（c）重心，即三条中线的交点。（d）垂心，即三条高的交点。
:::

::: solution exr:ctr-right-numbers
（a）$AB = \sqrt{81 + 144} = 15$厘米，由@prop:ctr-right-triangle可得$R = 7.5$厘米。

(b) 在$C$处，如同@sec:ctr-orthocentre所示。

（c）从$C$出发的中线到达$AB$的中点$M$，$CM = MA = 7.5$厘米。所以$CG = \tfrac{2}{3} \cdot 7.5 = 5$厘米。

（d）面积为$\tfrac{1}{2} \cdot 9 \cdot 12 = 54\ \text{cm}^2$，半周长$s = 18$厘米，所以$r = 3$厘米。
:::

::: solution exr:ctr-median-lengths
（a）$GD = 5$厘米和$AD = 15$厘米。（b）$BG = 5$厘米，所以$BE = 7.5$厘米。（c）$CG = \tfrac{2}{3} \cdot 13.5 = 9$厘米。
:::

::: solution exr:ctr-inradius-numbers
（a）这个三角形有一个直角，因为$25 + 144 = 169$。它的面积为$\tfrac{1}{2} \cdot 5 \cdot 12 = 30\ \text{cm}^2$，半周长$s = 15$厘米，所以$r = 2$厘米。

(b) $s = 21$ 厘米，所以 $r = 84 / 21 = 4$ 厘米。

(c) $s = 9$ 厘米，所以 $r = 9\sqrt{3} / 9 = \sqrt{3} \approx 1.73$ 厘米。
:::

::: solution exr:ctr-draw
仔细画图可得 $OG \approx 0.7$ 厘米和 $GH \approx 1.4$ 厘米，因此 $GH : OG \approx 2$。精确值为 $OG \approx 0.715$ 厘米和 $GH \approx 1.430$ 厘米。由于 $8^2 < 6^2 + 7^2$，该三角形是锐角三角形，所以三个点均在其内部。
:::

::: solution exr:ctr-folds
（a）折痕是$AB$的垂直平分线：折叠使$A$落在$B$上，因此折痕上的每一个点到$A$和$B$的距离相等。三条折痕交于外心。

（b）折痕是$\angle A$的平分线，因为折叠时一条边与另一条边重合。三条折痕相交于内心。

（c）首先通过将一个端点对折到另一个端点上，找出每条边的中点。然后沿每个顶点与对边中点的连线进行折叠。三条折痕相交于重心。
:::

::: solution exr:ctr-euler-coordinates
(a) $G = \left(\tfrac{0 + 8 + 2}{3}, \tfrac{0 + 0 + 6}{3}\right) = \left(\tfrac{10}{3}, 2\right)$.

（b）线段$AB$的垂直平分线是直线$x = 4$。线段$AC$的中点是$(1, 3)$，且$AC$的斜率为3，因此它的垂直平分线是$y - 3 = -\tfrac{1}{3}(x - 1)$。在$x = 4$处得到$y = 2$，所以$O = (4, 2)$。

（c）从$C$出发的高是直线$x = 2$。边$BC$的斜率为$\tfrac{6 - 0}{2 - 8} = -1$，所以从$A$出发的高斜率为1，是直线$y = x$。所以$H = (2, 2)$。

三个点位于直线$y = 2$。$GH = \tfrac{10}{3} - 2 = \tfrac{4}{3}$和$OG = 4 - \tfrac{10}{3} = \tfrac{2}{3}$上，所以$GH = 2\,OG$，且$G$在$H$和$O$之间。
:::

::: solution exr:ctr-collinear
$AB$和$BC$的中点不是同一点，因为$A \ne C$。$AB$和$BC$的垂直平分线都垂直于$\ell$，并且经过$\ell$上不同的点，所以它们是不同的直线。由@cor:pll-corresponding-parallel可知它们平行，因此没有公共点。经过$A$、$B$、$C$的圆的圆心到这三点距离相等，所以由@thm:iso-perp-bisector可知，它同时在两条垂直平分线上。因此不存在这样的圆。
:::

::: solution exr:ctr-right-converse
$OA = OC$，所以由底角定理（@thm:cgr-base-angles）得$\angle OCA = \angle OAC = \angle A$。同理，$\angle OCB = \angle B$。点$O$在$A$和$B$之间，因此它在$\angle ACB$的内部，由公理4得$\angle C = \angle OCA + \angle OCB = \angle A + \angle B$。利用角的和，$180^\circ = \angle A + \angle B + \angle C = 2 \angle C$，所以$\angle C = 90^\circ$。
:::

::: solution exr:ctr-six-triangles
三角形$GBD$和$GDC$的底边$BD = DC$相等，且都在直线$BC$上，它们的高也相同，即从$G$到$BC$的距离。因此它们的面积相等，记每个面积为$x$。同理可得，在$E$处有两个面积为$y$的三角形，在$F$处有两个面积为$z$的三角形。三角形$ABD$和$ADC$的底边也相等，高也相同，所以$\operatorname{area}(ABD) = \operatorname{area}(ADC)$，即$2z + x = 2y + x$，且$y = z$。同理，中线$BE$和$CF$给出$x = z$和$x = y$。因此六个面积都相等，每个面积是$ABC$面积的六分之一。
:::

::: solution exr:ctr-median-strips
在三角形$ABD$中，线段$PR$平行于$BD$。由@cor:smr-intercept-third得$PR / BD = AR / AD$。在三角形$ADC$中，线段$RQ$平行于$DC$，所以$RQ / DC = AR / AD$。由于$BD = DC$，得$PR = RQ$。
:::

::: solution exr:ctr-centroid-mean
$BC$的中点是$D = \left(\tfrac{1}{2}(x_2 + x_3), \tfrac{1}{2}(y_2 + y_3)\right)$。从$A$到$D$两点之间距离的三分之二处的点，其第一个坐标是
$$ x_1 + \tfrac{2}{3} \left(\tfrac{1}{2}(x_2 + x_3) - x_1\right) = \tfrac{1}{3} x_1 + \tfrac{1}{3}(x_2 + x_3) , $$
同样地处理第二个坐标。
:::

::: solution exr:ctr-obtuse-h
点$P$不在$C$上：否则$\angle ACB = 90^\circ$。假设$P$在射线$CB$上。则$\angle ACP = \angle ACB$是钝角，三角形$ACP$在$P$处有一个直角，在$C$处有一个钝角。这与@cor:pll-one-obtuse矛盾。所以$P$在与$CB$相反的射线上。
:::

::: solution exr:ctr-incentre-euler
由@ex:ctr-isosceles-centres可知，四个中心在直线$AD$上，其中$D$是$BC$的中点。该三角形不是等边三角形，所以由@thm:ctr-euler-line得$O \ne G$，欧拉线是直线$OG$，即$AD$。因此$I$在这条直线上。
:::

::: solution exr:ctr-student-gap
第（b）部分需要$I$在直线$AB$和$AC$上的垂足分别落在射线$AB$和$AC$上，并且与$A$不同。对于钝角这种情况可能不成立。@rem:iso-feet描述了一个位于角内部靠近一条边的点，它在另一条直线上的垂足落在相反的射线上；该点到两条直线的距离相等，但不在角平分线上。文中对顶点进行命名，使得$\angle A$为锐角，并仅在该顶点使用第（b）部分。在另外两个顶点处，则使用第（a）部分，而该部分没有这样的条件。
:::

::: solution exr:ctr-circumcentre-position
角$\angle AOB$是三角形$OAB$的一个角，因此$\angle AOB < 180^\circ$。点$C$和点$O$不在直线$AB$上，所以它们位于该直线的同侧或异侧。如果它们在同侧，则由@thm:cir-inscribed(a)得$\angle C = \tfrac{1}{2} \angle AOB < 90^\circ$。如果它们在异侧，则由@thm:cir-inscribed(b)得$\angle C = 180^\circ - \tfrac{1}{2} \angle AOB > 90^\circ$。因此$\angle C < 90^\circ$排除了第二种情况，而$\angle C > 90^\circ$排除了第一种情况。

现在设该三角形为锐角三角形。如果$O$在直线$AB$上，那么它既在$AB$上，又在$AB$的垂直平分线上，所以它是$AB$的中点。那么$AB$是外接圆的直径，由@cor:cir-semicircle(a)得$\angle C = 90^\circ$，这是错误的。所以$O$不在直线$AB$上，由第一部分可知，$O$与$C$在$AB$的同侧。同理，$O$与$A$在$BC$的同侧，与$B$在$CA$的同侧。因此$O$在三角形内部。
:::

::: solution exr:ctr-centroid-parallelogram
在三角形$ABC$中，由中点定理得$FE \parallel BC$和$FE = \tfrac{1}{2} BC$。在三角形$GBC$中，得$PQ \parallel BC$和$PQ = \tfrac{1}{2} BC$。因此$FE = PQ$，由@cor:pll-transitive得$FE \parallel PQ$。由@thm:pgm-tests(d)可知，$FPQE$是平行四边形。它的对角线$PE$和$FQ$分别在直线$BE$和$CF$上，因此相交于$G$，并且互相平分（@thm:pgm-properties）。所以$GE = GP = PB$，且$BG = 2\,GE$。同理，$CG = 2\,GF$。
:::

::: solution exr:ctr-orthocentre-swap
三角形是锐角三角形，所以$H$在其内部，且不在边上。在三角形$HBC$中，从$H$引出的高是经过$H$且垂直于$BC$的直线，即直线$AH$；它经过点$A$。从$B$引出的高垂直于$HC$。直线$HC$是$ABC$从$C$引出的高，因此它垂直于$AB$，而经过$B$且垂直于$HC$的直线是直线$BA$，它经过点$A$。同样地，从$C$引出的高是直线$CA$。所以$A$是三角形$HBC$的垂心。同样地，$B$是三角形$HCA$的垂心，$C$是三角形$HAB$的垂心。
:::

::: solution exr:ctr-equal-centres
设$D$为$BC$的中点。每种情况下我们都证明$AB = AC$。在其他顶点用同样的论证可得$BA = BC$，所以该三角形是等边三角形。

（a）直线$AG$是中位线$AD$，直线$AH$是从$A$引出的高。若$G = H$，则它们重合，所以$AD \perp BC$。三角形$ADB$和$ADC$由SAS全等，所以$AB = AC$。

(b) 如果$O = H$和$O \ne D$，那么直线$OD$是$BC$的垂直平分线，也是经过$O$且垂直于$BC$的直线，即从$A$引出的高。因此$A$在$BC$的垂直平分线上，且$AB = AC$。如果$O = D$，则$A$处的角是直角（@exr:ctr-right-converse），所以$H = A \ne D = O$，这与事实不符。

（c）如果$I = G$，那么$\angle A$的角平分线经过$G$，因此与$BC$相交于$D$。根据第6章的角平分线定理（@thm:smr-angle-bisector），$AB / AC = BD / DC = 1$。
:::

::: solution exr:ctr-tangent-lengths
（a）三角形$AYI$和$AZI$分别在$Y$和$Z$处有直角，有公共斜边$AI$，且$IY = IZ$。由RHS（@thm:iso-rhs）可知它们全等，所以$AY = AZ$。另外两个等式同理可得。

（b）设$x = AY = AZ$、$y = BZ = BX$和$z = CX = CY$。点$X$、$Y$、$Z$在边上，因此$x + y = c$、$y + z = a$和$z + x = b$。相加得$x + y + z = s$，所以$x = s - a$、$y = s - b$和$z = s - c$。因此$BX = s - b$和$CX = s - c$。

（c）当$a = 5$、$b = 12$、$c = 13$、$s = 15$时：$AY = AZ = 10$、$BZ = BX = 3$和$CX = CY = 2$。每条边都等于它的两段之和：$5 = 3 + 2$、$12 = 10 + 2$、$13 = 10 + 3$。
:::

::: solution exr:ctr-largest-circle
点$P$将三角形分成三个三角形$PBC$、$PCA$和$PAB$，它们以$a$、$b$、$c$为底的高分别是$d_a$、$d_b$、$d_c$。将它们的面积相加得$\operatorname{area}(ABC) = \tfrac{1}{2}(a\, d_a + b\, d_b + c\, d_c)$。若圆在三角形内部，则$d_a \ge \rho$。否则$P$在$BC$上的垂足在圆内。那么圆上位于从$P$出发、经过该垂足的射线上的点，在线$BC$的另一侧，即在三角形外部。同理$d_b \ge \rho$和$d_c \ge \rho$。因此$2 \operatorname{area}(ABC) \ge \rho\,(a + b + c) = 2 \rho s$。由于$\operatorname{area}(ABC) = r s$，可得$\rho \le r$。
:::

::: hint exr:ctr-nine-point
在（a）中，$FL$ 平行于 $AH$，而它垂直于 $BC$。在（e）中，$AK = \tfrac{1}{2} AH = OD$。
:::

::: solution exr:ctr-nine-point
（a）在三角形$ABC$和$HBC$中，根据中点定理，线段$FE$和$LM$平行于$BC$，所以$FE \parallel LM$。在三角形$ABH$和$CAH$中，线段$FL$和$EM$平行于$AH$，所以$FL \parallel EM$。因此$FEML$是平行四边形。线段$AH$垂直于$BC$，所以由@cor:pll-perp-to-parallel可知，$FL$和$EM$分别垂直于$FE$和$LM$。四个角都是直角，因此$FEML$是矩形。

(b) 在三角形 $ABC$ 和 $AHC$ 中，直线 $FD$ 和 $KM$ 都平行于 $AC$。在三角形 $ABH$ 和 $CBH$ 中，直线 $FK$ 和 $DM$ 都平行于 $BH$，而它又垂直于 $AC$。用（a）中的方法可知，$DFKM$ 是矩形。

(c) 矩形的对角线相等且互相平分，所以四个顶点到$FM$的中点$N$的距离都是$\tfrac{1}{2} FM$。两个矩形都有对角线$FM$，所以六个点都在以$N$为圆心、$\tfrac{1}{2} FM$为半径的圆上。第二个矩形的另一条对角线$DK$的中点也是$N$，所以它是直径。

(d) 若$P$是$D$或$K$，则由(c)知它在圆上。否则$P$在直线$AH$上，该直线垂直于$BC$，所以三角形$KPD$在$P$处有直角。由@prop:ctr-right-triangle可知，其斜边$DK$的中点$N$满足$NP = ND$。所以$P$在圆上。

(e) $AK = \tfrac{1}{2} AH = OD$且$AK \parallel OD$。在@thm:ctr-euler-line的证明中，$H$和$O$在直线$AD$的两侧，$K$在$H$所在的一侧。所以$AKDO$是有一组对边相等且平行的凸四边形，由@thm:pgm-tests(d)，它是平行四边形。所以$KD = AO = R$，半径是$\tfrac{1}{2} KD = \tfrac{1}{2} R$。同理$KH = OD$且$KH \parallel OD$，所以$KHDO$是平行四边形。它的对角线$KD$和$HO$互相平分，所以$KD$的中点$N$是$OH$的中点。
:::
