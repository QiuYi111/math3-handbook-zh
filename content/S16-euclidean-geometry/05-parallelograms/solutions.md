---
title: 答案与解法
---

## 自我检测

::: answer chk:pgm-properties
1. $\angle D = 107^\circ$，且$\angle A = \angle C = 180^\circ - 107^\circ = 73^\circ$。
2. 5、5、7 和 7。对角线互相平分。
3. 第1、2和9行。它们使用了@thm:pll-parallel-alternate，其证明运用了公理6。
:::

::: answer chk:pgm-tests
1. 不对。点$X$是$KM$的中点，但不是$LN$的中点。事实上，$KLMN$根本就不是平行四边形，因为根据@thm:pgm-properties(c)，平行四边形的对角线互相平分。
2. 不对。风筝形$ABCD$满足$BA = BC$和$DA = DC$，所以有$\angle A = \angle C$；这些角可以是$75^\circ$，而$\angle B = 120^\circ$且$\angle D = 90^\circ$。判定（b）需要两组对角都相等。
3. 判定（c）。交点$O$已知，它表明$B$和$D$位于直线$AC$的两侧。其他判定需要借助凸性，才能由@lem:pgm-diagonals得到这一事实。
:::

::: answer chk:pgm-special
1. 是矩形，由@thm:pgm-rectangle-rhombus(a)可得。
2. 是菱形。由@thm:pgm-tests(c)知它是平行四边形，由@thm:pgm-rectangle-rhombus(b)知对角线互相垂直的平行四边形是菱形。
3. 是的，它是一个矩形，因此是一个平行四边形，其对边相等。由于相邻两边相等，所以四条边都相等。
:::

::: answer chk:pgm-midpoint
1. 3、4 和 5.5。
2. $AX = 4.5$。由@thm:pgm-midpoint-converse知，$X$是$AC$的中点。
3. 第6行从内错角相等推导出平行线，这是判定@thm:pll-alternate-parallel，仅需公理1至公理5。第8行则相反，由平行线推导出内错角相等，这一方向需要公理6。
:::

::: answer chk:pgm-intercepts
1. 4厘米。第二条截线上的三段相等，它们的和是12厘米。
2. $10 + 16 = 26$.
3. 是正方形。正方形的对角线相等且互相垂直，所以中点平行四边形既是菱形又是矩形。
:::

## 练习题

::: solution exr:pgm-angles
（a）$\angle C = 64^\circ$，且$\angle B = \angle D = 180^\circ - 64^\circ = 116^\circ$。

(b) $2 \cdot (11 + 6) = 34$.

（c）$AC = 2 \cdot 4.5 = 9$和$OD = \tfrac{1}{2} \cdot 13 = 6.5$。

（d）$\angle A + 3 \angle A = 180^\circ$，所以$\angle A = \angle C = 45^\circ$和$\angle B = \angle D = 135^\circ$。
:::

::: solution exr:pgm-which-test
(a) 是，由判定(d)。

(b) 不是。不是矩形的等腰梯形有$AB \parallel DC$和$AD = BC$。

(c) 是，由判定(c)。

(d) 是，由判定(b)。

（e）不是。一个风筝形满足$AB = AD = 2$和$CB = CD = 4$。

（f）不是。同一个风筝形的对角线互相垂直。
:::

::: solution exr:pgm-midsegment-numbers
（a）$EF = \tfrac{1}{2} BC = 6$、$FD = \tfrac{1}{2} CA = 5$和$DE = \tfrac{1}{2} AB = 4$。

（b）$DEF$的周长是$15$，等于$ABC$的周长$30$的一半。

（c）$DE$连接$BC$和$CA$的中点，因此$DE \parallel AB$。
:::

::: solution exr:pgm-family-table
| 性质 | 平行四边形 | 矩形 | 菱形 | 正方形 |
| --- | --- | --- | --- | --- |
| 对角线互相平分 | 总是 | 总是 | 总是 | 总是 |
| 对角线相等 | 不总是 | 总是 | 不总是 | 总是 |
| 对角线互相垂直 | 不总是 | 不总是 | 总是 | 总是 |
| 每条对角线平分两个角 | 不总是 | 不总是 | 总是 | 总是 |
| 相邻两角之和等于$180^\circ$ | 总是 | 总是 | 总是 | 总是 |
:::

::: solution exr:pgm-intercepts-numbers
(a) 由@thm:pgm-equal-intercepts依次用于每相邻三条直线，第二条截线上的四段都等于$4.2$。所以$B_1 B_5 = 4 \cdot 4.2 = 16.8$，$B_2 B_4 = 2 \cdot 4.2 = 8.4$。

(b) 不行。把第二条截线保持方向沿直线移动。各段仍为$4.2$，但$A_1 B_1$会改变。
:::

::: solution exr:pgm-true-false
(a) 正确。由@thm:pgm-tests(c)可知它是平行四边形，由@thm:pgm-rectangle-rhombus(a)可知，对角线相等的平行四边形是矩形。

(b) 错误。取$A = (0, 1)$、$C = (4, 1)$、$B = (1, 3)$、$D = (1, -1)$。两条对角线长为4且互相垂直，但$AB = \sqrt{5}$，$BC = \sqrt{13}$。对角线不互相平分，所以这个四边形连平行四边形都不是。

(c) 正确。设$\angle A = 90^\circ$。则$\angle C = 90^\circ$，由@thm:pgm-properties和同旁内角得$\angle B = \angle D = 180^\circ - 90^\circ = 90^\circ$。

(d) 正确。设$\angle A = \angle B = \angle C = 90^\circ$。直线$AD$和$BC$都垂直于$AB$，所以由@cor:pll-corresponding-parallel知它们平行。直线$DC$垂直于$BC$，所以由@cor:pll-perp-to-parallel知它也垂直于$AD$。因此$\angle D = 90^\circ$。

（e）错误。一个边长依次为2、2、4、4的风筝形。

(f) 正确。如果$AB = BC$，则由@thm:pgm-properties得$CD = AB$和$DA = BC$，因此四边相等。
:::

::: solution exr:pgm-bisectors
$\angle A$和$\angle B$是平行线$AD$与$BC$被截线$AB$所截得的同旁内角，所以$\angle A + \angle B = 180^\circ$。在三角形$ABX$中，$A$处的角是$\tfrac{1}{2} \angle A$，$B$处的角是$\tfrac{1}{2} \angle B$。由内角和定理（@thm:pll-angle-sum），
$$ \angle AXB = 180^\circ - \tfrac{1}{2} (\angle A + \angle B) = 180^\circ - 90^\circ = 90^\circ. $$
:::

::: solution exr:pgm-crossed-proof
（a）三角形$ABC$和$CDA$有$AB = CD$，$BC = DA$，以及公共边$AC$。由SSS得$\triangle ABC \cong \triangle CDA$，所以$\angle BAC = \angle DCA$。

(b) 只有当$B$和$D$位于直线$AC$的两侧时，$\angle BAC$和$\angle DCA$才是内错角。在交叉框架中，$B$和$D$位于同一侧，所以这两个角不是内错角，@thm:pll-alternate-parallel不适用。
:::

::: solution exr:pgm-midpoint-parallelogram
线段$AC$和$MP$有相同的中点$N$。由@thm:pgm-tests(c)可知，$AMCP$是平行四边形，因此由@thm:pgm-properties可知$CP \parallel AM$和$CP = AM$。由于$M$在$AB$上，且$AM = MB$，得$CP \parallel MB$和$CP = MB$。四边形$MBCP$是凸的，由@thm:pgm-tests(d)可知它是平行四边形。所以$MP = BC$和$MP \parallel BC$，且$MN = \tfrac{1}{2} MP = \tfrac{1}{2} BC$。

这个假设替换了第7行和第8行。检验(d)用@lem:pgm-diagonals得到对角线的对边，进而得到相等的内错角。没有这个假设，我们会再次证明第7行。
:::

::: solution exr:pgm-medial
由@thm:pgm-midpoint可知，每条中位线都是它所平行的那条边的一半：$EF = \tfrac{1}{2} BC$、$FD = \tfrac{1}{2} CA$和$DE = \tfrac{1}{2} AB$。同样可知$AF = FB = \tfrac{1}{2} AB$、$BD = DC = \tfrac{1}{2} BC$和$CE = EA = \tfrac{1}{2} CA$。因此这四个三角形中，每个三角形的边长都是$\tfrac{1}{2} AB$、$\tfrac{1}{2} BC$和$\tfrac{1}{2} CA$。由SSS可知，
$$ \triangle AFE \cong \triangle FBD \cong \triangle EDC \cong \triangle DEF. $$
每一种情况下，第一个字母都是$\tfrac{1}{2} AB$和$\tfrac{1}{2} CA$这两条边之间的顶点，第二个字母是$\tfrac{1}{2} AB$和$\tfrac{1}{2} BC$这两条边之间的顶点。
:::

::: solution exr:pgm-diagonal-points
设$O$是$ABCD$的对角线交点，即$AC$的中点。点$E$在射线$AB$上，$F$在射线$CD$上。所以由@lem:prf-ray-one-side可知，$E$和$B$在直线$AC$的同侧，$F$和$D$在另一侧。由@lem:pgm-diagonals可知，这是两条相反的两侧。所以$\angle OAE = \angle BAC$和$\angle OCF = \angle DCA$是平行线$AB$和$DC$的内错角，它们相等。再由$AO = CO$和$AE = CF$，由SAS得$\triangle AOE \cong \triangle COF$。所以$OE = OF$和$\angle AOE = \angle COF$。

与$OE$方向相反的射线与$OC$所成的角等于$\angle AOE$，依据是对顶角，并且这条射线在$D$所在的一侧。由@def:prf-axiom-protractor(b)可知，在该侧只有一条射线能成这个角，而$OF$就是这样一条射线。所以$F$在$OE$的反向射线上，$O$在$E$和$F$之间。因此$O$是$EF$的中点。$AECF$的对角线$AC$和$EF$互相平分，由@thm:pgm-tests(c)知$AECF$是平行四边形。线段$EF$经过$O$。
:::

::: solution exr:pgm-varignon-shapes
(a)由@thm:pgm-varignon可知$PQ \parallel AC$和$QR \parallel BD$。若$AC \perp BD$，则由@cor:pll-perp-to-parallel可知直线$PQ$垂直于$BD$，进而垂直于$QR$。所以平行四边形$PQRS$在$Q$处有一个直角。由@exr:pgm-true-false(c)知它是矩形。

(b)$PQ = \tfrac{1}{2} AC$和$QR = \tfrac{1}{2} BD$。若$AC = BD$，则$PQRS$的两条邻边相等，所以由@exr:pgm-true-false(f)可知它是菱形。

(c)对于正方形，(a)和(b)都适用，所以$PQRS$是正方形。等腰梯形的对角线相等(@exr:pgm-isosceles-trapezoid)，所以$PQRS$是菱形。
:::

::: solution exr:pgm-construct
从线段$AB$的一个端点$A$引出一条射线。用圆规在这条射线上截取$AP_1 = P_1 P_2 = \dots = P_6 P_7$七段相等的线段。连接$P_7$和$B$。过$P_1, \dots, P_6$作平行于$P_7 B$的直线，作法是复制$P_7$处的角。这些直线与$AB$相交于六个点，把这六个交点间的部分分成七等份。理由是@thm:pgm-equal-intercepts，这与八条平行线的情形相同，其中过$A$的直线平行于$P_7 B$，如@ex:pgm-divide所示。
:::

::: hint exr:pgm-isosceles-trapezoid
若$\angle A = 90^\circ$，则梯形为矩形。否则，从$DD'$和$CC'$向直线$AB$作垂线，并用AAS比较三角形$AD'D$与$BC'C$。
:::

::: solution exr:pgm-isosceles-trapezoid
若$\angle A = \angle B = 90^\circ$，则$ABCD$由同旁内角得$\angle C = \angle D = 90^\circ$，所以它是矩形，再由@thm:pgm-properties和@thm:pgm-rectangle-rhombus得出结果。否则，设$D'$和$C'$分别为从$D$和$C$向直线$AB$(@thm:pll-perpendicular-exists)所作垂线的垂足。线段$DD'$和$CC'$是平行线$AB$和$DC$之间的垂线段，所以由@cor:pgm-parallel-segments知$DD' = CC'$。在三角形$AD'D$中，若$D'$在射线$AB$上，则$A$处的角是$\angle A$；若在反向射线上，则是$180^\circ - \angle A$。若$\angle A < 90^\circ$，第二种情况不可能，因为三角形会有两个至少为$90^\circ$的角。若$\angle A > 90^\circ$，第一种情况同样不可能。在$B$处也是如此，且$\angle A = \angle B$。所以在两种情况下，三角形在$A$和$B$处的角相等。三角形$AD'D$和$BC'C$有这些相等的角，在$D'$和$C'$处是直角，且$DD' = CC'$。由AAS(@thm:pll-aas)知它们全等，所以$AD = BC$。

现在三角形$DAB$和$CBA$有$DA = CB$、$\angle DAB = \angle CBA$，以及公共边$AB$。由边角边准则可知它们全等，所以$DB = CA$。
:::

::: hint exr:pgm-trapezoid-midsegment
设$K$为对角线$AC$的中点。在三角形$ACD$和$CAB$中应用定理，再用公理6证明$M$、$K$和$N$共线。
:::

::: solution exr:pgm-trapezoid-midsegment
设$K$为$AC$的中点。在三角形$ADC$中，$MK$是中位线，所以$MK \parallel DC$，且$MK = \tfrac{1}{2} DC$。在三角形$CBA$中，$KN$是中位线，所以$KN \parallel AB$，且$KN = \tfrac{1}{2} AB$。直线$MK$平行于$DC$，又$DC \parallel AB$，所以由@cor:pll-transitive得$MK \parallel AB$。直线$MK$和$KN$都经过$K$，且都平行于$AB$，所以由公理6知它们是同一条直线。因此$M$、$K$和$N$共线，且平行于$AB$。

由@lem:pgm-diagonals可知，$B$和$D$在直线$AC$的两侧。点$M$在射线$AD$上，$N$在射线$CB$上，所以由@lem:prf-ray-one-side知$M$和$N$也在两侧。因此线段$MN$与直线$AC$相交，交点是$K$，即直线$MN$和$AC$的唯一公共点。所以$K$在$M$和$N$之间，且
$$ MN = MK + KN = \tfrac{1}{2} DC + \tfrac{1}{2} AB = \tfrac{1}{2} (AB + DC). $$
:::

::: hint exr:pgm-third
过$M$作平行于$BQ$的直线，它交$AC$于$Y$。在三角形$BCQ$中应用@thm:pgm-midpoint-converse，再在三角形$AMY$中应用。
:::

::: solution exr:pgm-third
过$M$作平行于$BQ$的直线，交$AC$于$Y$。在三角形$CBQ$中，$M$是$CB$的中点，直线$MY$平行于$BQ$。由@thm:pgm-midpoint-converse知$Y$是$CQ$的中点，所以$QY = YC$。在三角形$AMY$中，$P$是$AM$的中点，直线$BQ$经过$P$且平行于$MY$。再由@thm:pgm-midpoint-converse可知，直线$BQ$与$AY$交于其中点。直线$BQ$与$AC$只交于$Q$，所以$Q$是$AY$的中点，且$AQ = QY$。因此$AQ = QY = YC$，且$AQ = \tfrac{1}{3} AC$。
:::

::: hint exr:pgm-varignon-dent
先证明直线$QR$和$PS$不同，它们位于直线$BD$的两侧。这样直线$PQ$和$SR$也不可能相同。
:::

::: solution exr:pgm-varignon-dent
@thm:pgm-varignon证明的第一段没有用到凸性：它给出了$PQ \parallel AC \parallel SR$和$QR \parallel BD \parallel PS$以及长度。只需改动证明这些直线不同那一步，因为$B$和$D$现在在直线$AC$的同侧。

使用直线$BD$。点$Q$在射线$BC$上，$R$在射线$DC$上，所以由@lem:prf-ray-one-side知它们都在$C$的一侧。点$P$和$S$分别在射线$BA$和$DA$上，所以它们都在$A$的一侧。这两侧不同，所以不与$BD$相交的直线$QR$在$C$的一侧，直线$PS$在$A$的一侧。因此直线$QR$和$PS$不同，由@cor:pll-transitive知它们平行。如果直线$PQ$和$SR$是同一条直线，那么$P$、$Q$、$R$和$S$都在它上面，直线$QR$和$PS$也都是这条直线。这是错的。所以$PQ$和$SR$是不同的平行线，$PQRS$是平行四边形。
:::

::: hint exr:pgm-square-inside
证明四个三角形$HAE$、$EBF$、$FCG$和$GDH$全等。然后从直线$AB$上点$E$处的角求出角$\angle HEF$。
:::

::: solution exr:pgm-square-inside
设正方形的边长为$a$，且$AE = x$。则$EB = FC = GD = HA = a - x$。三角形$HAE$、$EBF$、$FCG$和$GDH$中，$a - x$和$x$的夹角是直角，所以由SAS知它们全等。所以$HE = EF = FG = GH$，$EFGH$是菱形，因此由@prop:pgm-special-parallelogram知它是平行四边形。

由$\triangle HAE \cong \triangle EBF$得$\angle AHE = \angle BEF$。在三角形$HAE$中，由内角和知$\angle AHE + \angle AEH = 90^\circ$。所以$\angle AEH + \angle BEF = 90^\circ$。角$\angle AEH$、$\angle HEF$和$\angle FEB$构成$E$处的平角，所以$\angle HEF = 180^\circ - 90^\circ = 90^\circ$。由@exr:pgm-true-false(c)知，有一个直角的平行四边形是矩形。四条边相等的矩形是正方形。
:::

::: hint exr:pgm-centroid
设$X$和$Y$分别为$BG$和$CG$的中点。证明$MNYX$是平行四边形，其对角线为$MY$和$NX$，且它们相交于$G$。
:::

::: solution exr:pgm-centroid
设$X$和$Y$分别为$GB$和$GC$的中点。在三角形$ABC$中，$MN \parallel BC$。在三角形$GBC$中，$XY \parallel BC$。在三角形$BAG$中，$MX \parallel AG$，而在三角形$CAG$中，$NY \parallel AG$。直线$MN$和$XY$不同。确实，$X$在直线$BN$上，而这条直线仅与直线$MN$相交于$N$。但$X \ne N$，因为$X$位于$B$和$G$之间，且$G$位于$B$和$N$之间。所以$X$不在直线$MN$上。因此$MN \parallel XY$由@cor:pll-transitive得出。同样地，$MX \parallel NY$也成立。所以$MNYX$是平行四边形。

它的对角线是 $MY$，位于直线 $CM$上，而 $NX$位于直线 $BN$上。这两条直线相交于 $G$，所以对角线相交于 $G$。由 @thm:pgm-properties(c) 可得 $GX = GN$和 $GY = GM$。由于 $X$是 $BG$的中点，因此 $BG = 2 \, GX = 2 \, GN$。同样地，$CG = 2 \, GY = 2 \, GM$也成立。

现在，设从$A$引向$BC$中点的中线与$BN$相交于$G'$。对从$A$和$B$引出的中线作同样的论证，可得$BG' = 2 \, G'N$。因此，$G$和$G'$是线段$BN$上的点，且$BG = BG' = \tfrac{2}{3} BN$。根据尺规公理，这样的点只有一个，所以$G' = G$。三条中线都经过$G$。
:::

::: hint exr:pgm-bimedians
证明$PK$和$LR$都平行于$BC$，且$PL$和$KR$都平行于$AD$。第二部分用两个平行四边形的对角线。
:::

::: solution exr:pgm-bimedians
在三角形$ABC$中，$PK$是中位线，所以$PK \parallel BC$。在三角形$DBC$中，$LR$是中位线，所以$LR \parallel BC$。在三角形$BAD$中，$PL \parallel AD$；在三角形$CAD$中，$KR \parallel AD$。若直线$PK$和$LR$是同一条直线，则$P$、$K$、$L$和$R$都在这条直线上，且这条直线平行于$BC$，又经过$PL$，所以平行于$AD$。这样就有$AD \parallel BC$，这是错误的。所以$PK$和$LR$是不同的直线，且都平行于$BC$，因此它们互相平行。同理，$PL \parallel KR$。所以$PKRL$是平行四边形。它的两条对角线是$PR$和$KL$，由@thm:pgm-properties(c)知它们互相平分。所以$KL$的中点是$PR$的中点。

由@thm:pgm-varignon可知，$PQRS$是平行四边形，对角线为$PR$和$QS$。它们互相平分，所以$QS$的中点也是$PR$的中点。因此，这三条线段有同一个中点。
:::

::: hint exr:pgm-ruler-only
将直尺放置，使其两条边经过$A$和$B$，画出两条直线。然后将直尺以另一种方式穿过$AB$，再画出两条直线。寻找一条对角线为$AB$的平行四边形。
:::

::: solution exr:pgm-ruler-only
放置直尺，使一条边经过$A$，另一条边经过$B$。因为$AB > 3$ cm，所以可以这样放。沿这条边过$A$画直线$\ell$，沿另一条边过$B$画直线$m$。然后把直尺斜着横放在$AB$上，方向与刚才相反，仍使$A$在一条边上、$B$在另一条边上，过$A$画直线$\ell'$，过$B$画直线$m'$。设$\ell$与$m'$相交于$X$，$m$与$\ell'$相交于$Y$。在四边形$AXBY$中，$AX$在$\ell$上，$BY$在$m$上，这两条直线平行；$XB$在$m'$上，$YA$在$\ell'$上，这两条直线也平行。所以$AXBY$是平行四边形。沿一条边画直线$XY$。根据@thm:pgm-properties(c)，它与$AB$相交于$AB$的中点。
:::
