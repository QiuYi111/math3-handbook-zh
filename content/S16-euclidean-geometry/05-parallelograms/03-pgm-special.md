---
title: 矩形、菱形和正方形
---

我们使用S7第3章中的名称。矩形是四个角都是直角的四边形。菱形是四条边都相等的四边形。正方形是四个角都是直角且四条边都相等的四边形，因此它既是矩形又是菱形。首先我们验证这些图形是平行四边形，所以@thm:pgm-properties适用于它们。

::: proposition prop:pgm-special-parallelogram (矩形和菱形都是平行四边形)
每一个矩形和每一个菱形都是平行四边形。
:::

::: proof
设$ABCD$是一个矩形。直线$AB$和$DC$都垂直于直线$AD$，所以它们互相平行，依据是@cor:pll-corresponding-parallel。同样，直线$AD$和$BC$都垂直于$AB$，所以它们互相平行。

设$ABCD$是菱形，四条边都等于$s$。先证明$B$和$D$在直线$AC$的两侧。假设它们在同一侧。三角形$ABC$和$ADC$有$AB = AD$、$BC = DC$和公共边$AC$，所以由 SSS 可知它们全等，且$\angle CAB = \angle CAD$。射线$AB$和$AD$在直线$AC$的同侧，并与射线$AC$成相同的角。由@def:prf-axiom-protractor(b)，它们是同一条射线。由@def:prf-axiom-ruler，在这条射线上与$A$距离为$s$的点只有一个，所以$B = D$。这是错的，所以$B$和$D$在两侧。现在@thm:pgm-tests(a) 的证明可以照搬：SSS 给出$\triangle ABC \cong \triangle CDA$，相等的内错角给出$AB \parallel DC$和$BC \parallel AD$。
:::

矩形和菱形都具有平行四边形的所有性质。它们各自还具有平行四边形所没有的对角线特性，这一特性可作为判断依据。

::: theorem thm:pgm-rectangle-rhombus (矩形、菱形和正方形的对角线)
设$ABCD$为一个平行四边形。

(a) $ABCD$是矩形，当且仅当它的对角线相等：$AC = BD$。

(b) $ABCD$是菱形，当且仅当它的对角线互相垂直：$AC \perp BD$。

(c) $ABCD$是菱形，当且仅当对角线$AC$平分$\angle A$。

(d) $ABCD$是正方形，当且仅当它的对角线相等且互相垂直。
:::

@fig:pgm-family展示了这三种情形。

::: figure fig:pgm-family {fig=s16-pgm-family width=0.87}
(a) 矩形的对角线相等；(b) 菱形的对角线互相垂直，且每条对角线平分两个角；(c) 正方形的对角线相等且互相垂直。
:::

::: proof
每一小题的前半部分证明性质，后半部分证明判定。

(a) 设$ABCD$是矩形。三角形$DAB$和$CBA$中，由@thm:pgm-properties有$DA = CB$，有直角$\angle DAB = \angle CBA$，还有公共边$AB$。由 SAS 可知它们全等，所以$DB = CA$。现在设$ABCD$是平行四边形，且$AC = BD$。三角形$DAB$和$CBA$有$DA = CB$、$AB = BA$和$DB = CA$，所以由 SSS 可知它们全等，因此$\angle DAB = \angle CBA$。这两个角是平行线$AD$和$BC$的同旁内角，由@thm:pll-parallel-alternate可知它们的和是$180^\circ$。所以每个角都是$90^\circ$。对角相等，所以$\angle C = \angle A = 90^\circ$和$\angle D = \angle B = 90^\circ$，因此$ABCD$是矩形。

(b) 设对角线交于$O$，由@thm:pgm-properties知它是每条对角线的中点。设$ABCD$是菱形。则$BA = BC$，且$O$是$AC$的中点。由@cor:cgr-isosceles-half可知，线段$BO$垂直于$AC$。所以$BD \perp AC$。现在设$ABCD$是平行四边形，且$AC \perp BD$。三角形$AOB$和$COB$有$AO = CO$，在$O$处有直角，还有公共边$OB$。由 SAS，$AB = CB$。对边也相等，所以四条边都相等。

(c) 设$ABCD$是菱形。由 SSS，$\triangle ABC \cong \triangle ADC$，所以$\angle BAC = \angle DAC$，且$AC$平分$\angle A$。现在设$ABCD$是平行四边形，且$\angle BAC = \angle DAC$。由平行线的内错角得$\angle DAC = \angle BCA$和$\angle BAC = \angle DCA$。所以$\angle BCA = \angle DAC = \angle BAC = \angle DCA$。在三角形$ABC$和$ADC$中，有$\angle BAC = \angle DAC$、公共边$AC$和$\angle BCA = \angle DCA$。由 ASA 可知它们全等，所以$AB = AD$。再加上对边相等，四条边都相等。

(d) 正方形既是矩形又是菱形，所以由 (a) 知它的对角线相等，由 (b) 知它们互相垂直。如果一个平行四边形的对角线相等且互相垂直，那么由 (a) 可知它是矩形，由 (b) 可知它是菱形，所以它是正方形。
:::

::: example ex:pgm-carpenter
木匠给一扇门做框。她把两条长边裁成一样长，把两条短边也裁成一样长，再把它们拼起来。这个框是凸的，所以由@thm:pgm-tests(a) 可知它是平行四边形。接着她用卷尺量两条对角线。如果两条对角线相等，那么由@thm:pgm-rectangle-rhombus(a) 可知这个框是矩形，四个角都是直角。量一次就能检查四个角。第一步很重要：这个定理说的是平行四边形，而下面这个易错点会给出一个对角线相等、却不是矩形的框。
:::

## 错误的逆命题

梯形，如 S7 所述，是至少有一组对边平行的四边形。设$ABCD$是梯形，且$AB \parallel DC$。当$AB$两端的角相等时，它就是**等腰梯形**：$\angle A = \angle B$。每个矩形都是等腰梯形。在@exr:pgm-isosceles-trapezoid中你证明了等腰梯形有$AD = BC$和$AC = BD$。

::: pitfall pit:pgm-false-converses (非测试的测试)
下面每一句话听起来都像判定方法，但每一句都是错的。@fig:pgm-false给出了每一句的反例。

1. 对角线相等的四边形是矩形。不是矩形的等腰梯形也有相等的对角线。
2. “有一组对边平行、另一组对边相等的四边形是平行四边形。”同一个等腰梯形有$AB \parallel DC$和$AD = BC$。
3. “对角线互相垂直的四边形是菱形。”一个边长为2、2、4、4的风筝形，它的对角线互相垂直。
4. 一个四边形，若其一条对角线平分两个角，则该四边形是菱形。在同一个筝形中，连接两组相等边顶点的对角线会平分两端的角。

@thm:pgm-rectangle-rhombus的真正检验始于平行四边形。使用前，必须证明该四边形是平行四边形。
:::

::: figure fig:pgm-false {fig=s16-pgm-false width=0.75}
反例。(a) 一个等腰梯形：$AB \parallel DC$、$AD = BC$和$AC = BD$，但它既不是平行四边形，也不是矩形。(b) 一个筝形：它的对角线互相垂直，且$KM$平分$K$和$M$处的角，但它不是菱形。
:::

第 2 句很接近@thm:pgm-tests(d)。那里相等的边就是平行的那组边。如果相等的那组边和平行的那组边不是同一组，这个四边形可能是平行四边形，也可能是等腰梯形。

::: check chk:pgm-special
1. 一个平行四边形的对角线长度为 7 和 7。它是哪种平行四边形？
2. 一个四边形的对角线互相垂直，并且互相平分。它是什么四边形？哪些结论说明了这一点？
3. 一个四边形有四个直角，且有两个相邻的边相等。它是正方形吗？
:::
