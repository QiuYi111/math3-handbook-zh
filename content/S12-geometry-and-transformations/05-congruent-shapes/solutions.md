---
title: 答案与解法
---

::: answer chk:cng-same-size
1. $LM = YZ$，因为$L$对应$Y$，且$M$对应$Z$。$X$处的角等于$K$处的角。
2. 是的。先平移，再旋转，这一连串运动能把$F$变到$H$。
3. 不对。底为4、高为1的三角形与底为2、高为2的三角形面积都是2，但它们的边长不相等。
:::

::: answer chk:cng-sas-asa
1. 用SAS判定。$Q$处的角在边$PQ$和$QR$之间，$Y$处的角在边$XY$和$YZ$之间。
2. 是的，由@prop:cng-legs可知。直角位于两腰之间，所以适用SAS判定。
3. 射线$DF$和射线$EF$在不同的直线上，因为$D$、$E$和$F$不在同一条直线上。两条不同的直线至多相交于一点。
:::

::: answer chk:cng-isosceles
1. $KM = 6$，根据@thm:cng-base-angles-converse。
2. $90^\circ$。由@thm:cng-equidistant知，$P$在$AB$的垂直平分线上，所以$PM$垂直于$AB$。
3. 沿这个三角形的对称轴翻折。这样$A$不动，$B$变到$C$，$C$变到$B$。
:::

::: answer chk:cng-sss
1. 是的，由SSS判定。把边5与边5、6与6、7与7对应。
2. 是的。两个第三个角都是$60^\circ$，所以$\angle C = \angle F$。边$BC$在角$B$和角$C$之间，边$EF$在角$E$和角$F$之间，因此适用ASA判定。
3. 画一个直角三角形，两条直角边分别为 2 厘米，再画一个直角三角形，两条直角边分别为 3 厘米。两个三角形的角分别是 $90^\circ$、$45^\circ$ 和 $45^\circ$，但它们的直角边长度不同。
:::

::: answer chk:cng-quadrilaterals
1. $CD = 7$和$\angle C = 65^\circ$，由@thm:cng-parallelogram。
2. 对角线互相平分，因此两半分别为 5、5、3 和 3。
3. 每一个菱形都是风筝形，因为它的四条边相等。并非每一个风筝形都是菱形：一个具有$AB = AD = 2$和$CB = CD = 3$的风筝形，其四条边并不全相等。
:::

::: solution exr:cng-name-parts
$AB = RS$，$BC = ST$和$CA = TR$。$\angle A = \angle R$，$\angle B = \angle S$和$\angle C = \angle T$。
:::

::: solution exr:cng-pairs
1. 全等，由SSS准则得证。
2. 全等，由边角边准则：标出的角位于两条标出的边之间。
3. 未证明。标记的角并不在两条标记边之间，因此这是SSA情况。两个三角形实际上不同，因为它们第三边的长度不同。
4. 全等，依据角角边准则：两个角及其中一个角所对的边。
:::

::: solution exr:cng-which-test
1. 是的，边角边。
2. 是的，ASA。
3. 不对。这些三角形可以有不同的大小。
4. 是的，SSS。
5. 不对。角$B$不在$AB$和$AC$之间，因此这是SSA情况。
6. 是的，AAS。
:::

::: solution exr:cng-base-numbers
1. $\angle C = 50^\circ$ 和 $\angle A = 180^\circ - 100^\circ = 80^\circ$。
2. $\angle B = \angle C = 90^\circ \div 2 = 45^\circ$.
3. $\angle B = \angle C = 80^\circ \div 2 = 40^\circ$.
:::

::: solution exr:cng-para-numbers
$CD = 6$厘米 和 $DA = 4$厘米，因为对边相等。$\angle C = 110^\circ$，因为对角相等。$\angle B = 180^\circ - 110^\circ = 70^\circ$，由@thm:apl-co-interior作用于平行线$AD$和$BC$。所以$\angle D = 70^\circ$也成立。
:::

::: solution exr:cng-diagonal-numbers
1. $BD = 10$厘米，由@prop:cng-rectangle得出。对角线互相平分，因此$AM = BM = 5$厘米。
2. 由@prop:cng-kite可知，$AC$是$BD$的垂直平分线。因此，$BM = 4$厘米，$\angle AMB = 90^\circ$。
:::

::: solution exr:cng-true-false
1. 对。对应边相等，因此和也相等。
2. 错。边长为 3、4、5 和边长为 4、4、4 的三角形都具有周长 12。
3. 对，根据SSS准则。
4. 错误。一个三角形可以是另一个的放大版本。两个三角形具有相同的角，但边长不同。
:::

::: solution exr:cng-cross
比较三角形$AMC$和$BMD$，以及$AM = BM$和$CM = DM$，因为$M$是每条线段的中点。角$AMC$和$BMD$是对顶角，所以它们相等由@thm:apl-vertically-opposite。根据SAS准则，$AMC \cong BMD$，因此$AC = BD$。
:::

::: solution exr:cng-kite-angles
比较三角形$ABC$和$ADC$。$AB = AD$、$CB = CD$和$AC$是公共边。根据SSS准则，$ABC \cong ADC$。所以$\angle B = \angle D$、$\angle BAC = \angle DAC$和$\angle BCA = \angle DCA$。
:::

::: solution exr:cng-equilateral
设$ABC$的三条边相等。$AB = AC$，所以由@thm:cng-base-angles得$\angle B = \angle C$。同理，因$BA = BC$，得$\angle A = \angle C$。所以三个角都相等。它们加起来是$180^\circ$，因此每个角都是$60^\circ$。
:::

::: solution exr:cng-median
比较三角形$ABM$和$ACM$。$AB = AC$、$BM = CM$、$AM$是公共边。根据SSS准则，$ABM \cong ACM$。所以$\angle BAM = \angle CAM$，且$AM$平分$A$处的角。另外$\angle AMB = \angle AMC$。这两个角在直线$BC$上相邻，因此它们的和为$180^\circ$，每个角都是$90^\circ$。
:::

::: solution exr:cng-copy-triangle
画一条直线，在上面标出一点$D$。从$D$出发，沿直线量取长度$AB$，把终点叫做$E$。以$D$为圆心、$AC$为半径画弧，再以$E$为圆心、$BC$为半径画弧。两弧的一个交点叫做$F$。那么$DE = AB$，$DF = AC$，$EF = BC$，所以由SSS准则得$ABC \cong DEF$。
:::

::: solution exr:cng-aas
由@thm:asum-triangle-sum，三角形的内角和为$180^\circ$。所以$\angle C = 180^\circ - \angle A - \angle B = 180^\circ - \angle D - \angle E = \angle F$。边$BC$在角$B$和角$C$之间，边$EF$在角$E$和角$F$之间，且$\angle B = \angle E$，$\angle C = \angle F$，$BC = EF$。由@thm:cng-asa得$ABC \cong DEF$。
:::

::: solution exr:cng-rectangle-test
比较三角形$ABC$和$BAD$。$AB$是公共边，由@thm:cng-parallelogram得$BC = AD$，且$AC = BD$。由SSS准则，$ABC \cong BAD$，所以$\angle B = \angle A$。边$AD$和$BC$平行，$AB$与它们相交，所以由@thm:apl-co-interior得$\angle A + \angle B = 180^\circ$。因此这两个角都是$90^\circ$。它们的对顶角$C$和$D$也等于它们，所以四个角都是直角。
:::

::: solution exr:cng-rhombus-test
设对角线相交于$M$。由@thm:cng-parallelogram，$AM = CM$。比较三角形$ABM$和$CBM$。$AM = CM$，$BM$是公共边，且$M$处的两个角都是直角。由SAS准则，$ABM \cong CBM$，所以$AB = CB$。平行四边形的对边相等，所以$CD = AB$和$DA = BC$。四条边都相等。
:::

::: hint exr:cng-right-leg
将$ABC$移动，使得$A$落在$D$上，$C$落在$F$上，且$B$移至直线$DF$的另一侧，与$E$相对。然后观察由此得到的大三角形。
:::

::: solution exr:cng-right-leg
使用证明@thm:cng-sas中的步骤1和步骤2，结合射线$AC$与射线$DF$。由于$AC = DF$，这些变换将$A$映射到$D$，并将$C$映射到$F$。设$B'$为$B$的像。如果$B'$位于直线$DF$与$E$同侧，则关于直线$DF$作对称翻折。

角$DFB'$和角$DFE$都是直角，且位于$DF$的两侧。所以它们合起来是$180^\circ$，于是$B'$、$F$和$E$在同一条直线上。又因为$DB' = AB = DE$，所以由@thm:cng-equidistant得$D$在$B'E$的垂直平分线上。直线$DF$垂直于直线$B'E$，由@prop:apl-one-perpendicular-through可知它是经过$D$的唯一一条这样的直线。所以$DF$是垂直平分线，$F$是$B'E$的中点。所以$CB = FB' = FE$。现在$AB = DE$，$BC = EF$，$CA = FD$，由SSS准则得$ABC \cong DEF$。
:::

::: hint exr:cng-bisector-distance
看三角形$OXP$和$OYP$。哪几对角相等？它们共有一条哪条边？
:::

::: solution exr:cng-bisector-distance
如果$P = O$，那么$PX = PY = 0$。否则，比较三角形$OXP$和$OYP$。$O$处的角相等，因为$OP$是角平分线。$X$处和$Y$处的角是直角。边$OP$是公共边，而且它不在两对角的中间。由@exr:cng-aas中的AAS判定，$OXP \cong OYP$。所以$PX = PY$。
:::

::: hint exr:cng-square-test
设对角线相交于$M$。证明$MA$、$MB$、$MC$和$MD$相等。然后观察围绕$M$的四个直角三角形。
:::

::: solution exr:cng-square-test
设对角线相交于$M$。它们互相平分且相等，所以$MA = MB = MC = MD$。四个三角形$AMB$、$BMC$、$CMD$和$DMA$在$M$处有直角，且具有相同的两条直边。由@prop:cng-legs可知它们全等，所以$AB = BC = CD = DA$。

这四个三角形都是等腰直角三角形，直角都在$M$处。由@thm:cng-base-angles，另外两个角相等，它们加起来是$90^\circ$，所以每个角是$45^\circ$。$ABCD$在$B$处的角是$\angle ABM + \angle MBC = 45^\circ + 45^\circ = 90^\circ$。另外三个角也一样。所以$ABCD$有四条相等的边和四个直角：它是正方形。
:::
