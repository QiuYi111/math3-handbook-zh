---
title: 四边形中的全等
---

在S7中，你认识了四边形家族：平行四边形、矩形、菱形、风筝形和正方形。你通过折叠和测量，发现了它们的边、角和对角线的性质。现在，一条对角线把每个图形分成两个三角形，判定方法可以证明这些性质。

## 平行四边形

在S7中，@prop:shp-para-opposite已经说明：平行四边形的对边相等，对角也相等。当时的理由是沿对角线剪开，再把其中一半转过去。现在我们有了证明。

::: theorem thm:cng-parallelogram (平行四边形的边、角和对角线)
设$ABCD$为一个平行四边形。

1. 其对边相等：$AB = CD$和$BC = DA$。
2. 其对角相等：$\angle A = \angle C$和$\angle B = \angle D$。
3. 它的对角线互相平分。
:::

@fig:cng-parallelogram显示了证明的两个步骤。

::: figure fig:cng-parallelogram {fig=s12-cng-parallelogram width=0.8}
(a) 对角线$AC$把平行四边形分成三角形$ABC$和$CDA$。一条弧和两条弧分别表示两组内错角。(b) 两条对角线相交于$M$，每条对角线都被分成相等的两半。
:::

::: proof
第一部分和第二部分。对角线$AC$穿过平行线$AB$和$DC$。由@thm:apl-alternate得，$\angle BAC = \angle DCA$。它也穿过平行线$AD$和$BC$，所以$\angle BCA = \angle DAC$。三角形$ABC$和$CDA$有共同边$AC$，且在该边两端的角相等。由@thm:cng-asa得，$ABC \cong CDA$。因此，$AB = CD$，$BC = DA$和$\angle B = \angle D$。角$A$是角$BAC$与角$CAD$之和，角$C$是两个等于它们的角之和。所以$\angle A = \angle C$。

第3部分。设两条对角线相交于$M$。比较三角形$ABM$和$CDM$。由第1部分知，$AB = CD$。对角线$AC$给出$\angle BAM = \angle DCM$，对角线$BD$给出$\angle ABM = \angle CDM$，两者都依据@thm:apl-alternate。由@thm:cng-asa得，$ABM \cong CDM$。所以$AM = CM$且$BM = DM$。
:::

第1部分的逆命题也成立。如果四边形$ABCD$有$AB = CD$和$BC = DA$，那么由@thm:cng-sss得$ABC \cong CDA$。所以$\angle BAC = \angle DCA$，再由@thm:apl-parallel-test得$AB \parallel DC$。同样可得$AD \parallel BC$，所以$ABCD$是平行四边形。

还有一个判定平行四边形的方法，它只用一组对边。

::: proposition prop:cng-para-test (一组相等的平行边)
如果四边形$ABCD$有$AB = DC$且$AB \parallel DC$，那么它是平行四边形。
:::

::: proof
对角线$AC$交于平行线$AB$和$DC$，所以$\angle BAC = \angle DCA$由@thm:apl-alternate得出。三角形$ABC$和$CDA$有$AB = CD$，公共边$AC$，以及它们之间的相等角。由@thm:cng-sas可知，$ABC \cong CDA$。因此$\angle BCA = \angle DAC$。这些是直线$BC$和$AD$与截线$AC$的内错角。由@thm:apl-parallel-test可知，$AD \parallel BC$。
:::

平移可以得到这样的四边形。把线段$AB$平移到$DC$。这两条线段相等，并且平行或在同一条直线上。如果它们不在同一条直线上，由@prop:cng-para-test可知$ABCD$是平行四边形。

## 矩形、菱形、风筝形和正方形

矩形有四个直角。两条对边都垂直于第三条边，所以由@cor:apl-test-forms可知，这两条对边平行。因此，矩形是平行四边形，@thm:cng-parallelogram对矩形也成立。

::: proposition prop:cng-rectangle (矩形的对角线)
矩形的对角线相等。
:::

::: proof
设$ABCD$为矩形。比较三角形$ABC$和$BAD$。它们有公共边$AB$。$B$处和$A$处的角都是直角。并且$BC = AD$，因为矩形是平行四边形。由@thm:cng-sas得，$ABC \cong BAD$。所以$AC = BD$。
:::

::: proposition prop:cng-kite (风筝的对角线)
设$ABCD$是风筝形，$AB = AD$且$CB = CD$。那么直线$AC$是对角线$BD$的垂直平分线。所以两条对角线互相垂直，且$AC$平分$BD$。
:::

::: proof
点$A$到$B$的距离等于它到$D$的距离。由@thm:cng-equidistant得，点$A$在$BD$的垂直平分线上，点$C$也在其上。两个不同的点确定一条直线，所以直线$AC$就是这个垂直平分线。
:::

菱形的四条边都相等。所以它可以用两种方式看成风筝形：一种是$AB = AD$且$CB = CD$，另一种是$BA = BC$且$DA = DC$。由@prop:cng-kite得，每条对角线都是另一条对角线的垂直平分线。菱形的对边也相等，所以菱形是平行四边形。

正方形有四个直角和四条相等的边。所以它既是矩形又是菱形，具有上面所有性质。@fig:cng-special展示了这三种图形。

::: figure fig:cng-special {fig=s12-cng-special width=0.9}
各含四条对角线半段的矩形，两条对角线互相垂直的菱形，以及$ABCD$这样的风筝形，其中$AB = AD$且$CB = CD$。
:::

::: pitfall pit:cng-converse (一个事实及其逆命题)
矩形的对角线相等。一名学生把这句话倒过来读：“对角线相等的四边形是矩形。”这是错的。画两条长6厘米的线段，让它们在一条线段的中点处垂直相交，交点到另一条线段的端点1厘米。四个端点连成一个风筝形，它的对角线相等，但没有直角。如@exr:cng-rectangle-test所示，只有当四边形是平行四边形时，逆命题才成立。
:::

::: example ex:cng-rhombus (菱形的一条对角线)
一个菱形$ABCD$的边长为5厘米，其一条对角线$AC$为8厘米。另一条对角线$BD$的长度是多少？

第一步：对角线相交于一点$M$，互相垂直，且互相平分。所以$AM = 4$厘米。

第2步。三角形$ABM$在$M$处是直角，其中$AB = 5$厘米，$AM = 4$厘米。过$M$作与$AM$垂直的直线，以$A$为圆心、5厘米为半径画弧。弧与这条垂线相交于$B$，量得$BM = 3$厘米。第9章用计算求出这个长度（@thm:pyth-theorem）。

第三步。所以$BD = 2\,BM = 6$厘米。
:::

::: check chk:cng-quadrilaterals
1. 在平行四边形中，$ABCD$，$AB = 7$和$\angle A = 65^\circ$。求$CD$和$\angle C$。
2. 平行四边形的两条对角线长为10和6。对角线被分成的四条线段各多长？
3. 每一个菱形都是风筝形吗？每一个风筝形都是菱形吗？
:::
