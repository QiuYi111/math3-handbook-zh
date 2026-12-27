---
title: 一条平行于一边的直线
---

本节证明了相似变换的基本事实，@prop:simf-basic。主要步骤是关于一个三角形和一条直线的事实，其证明使用了面积。欧几里得以相同方式在《原本》第六卷中证明了它。

## 平行截面

@fig:simf-cut展示了一个三角形$ABC$以及一条平行于边$BC$的直线。该直线与边$AB$相交于点$D$，与边$AC$相交于点$E$。

::: figure fig:simf-cut {fig=s12-simf-cut width=0.5}
线段$DE$平行于边$BC$。箭头标出这两条平行线段。这里$D$和$E$位于$A$到$B$以及$A$到$C$的0.6处。
:::

::: theorem thm:simf-parallel-cut (平行截面)
在三角形$ABC$中，设$D$为$A$与$B$之间的点，设$E$为$A$与$C$之间的点。若$DE$平行于$BC$，则
$$
\frac{AD}{AB} = \frac{AE}{AC}.
$$
:::

证明比较了四个三角形的面积。它使用三角形面积的规则 S7：底乘以高再除以二（@prop:cutm-triangle）。具有相同高的两个三角形，其面积之比等于它们底边之比。第一步如@fig:simf-areas所示。

::: figure fig:simf-areas {fig=s12-simf-areas width=0.85}
(a) 三角形$DBE$及它从点$B$到直线$DE$的高。(b) 三角形$DCE$及它从点$C$到直线$DE$的高。这两个三角形的底都是$DE$，高也相等，因为$BC$平行于$DE$。
:::

::: proof
第一步：三角形$DBE$和$DCE$面积相等。它们有相同的底边$DE$。设$H$和$K$分别是点$B$和点$C$到直线$DE$所作垂线的垂足。由@cor:apl-two-perpendiculars可知，线段$BH$和$CK$都垂直于$DE$，所以它们互相平行。线段$HK$就是线段$DE$，它平行于$BC$。所以$BHKC$是平行四边形，由@thm:cng-parallelogram得$BH = CK$。两个高相等。

步骤2. 线段$ED$将三角形$ABE$分成两个三角形$ADE$和$DBE$。线段$DE$将三角形$ACD$分成两个三角形$ADE$和$DCE$。由步骤1可知，三角形$ABE$和$ACD$面积相等。

第三步：三角形$ADE$和$ABE$的底边$AD$和$AB$在同一条直线上，且从$E$到这条直线的高相同。所以
$$
\frac{\text{area of } ADE}{\text{area of } ABE} = \frac{AD}{AB}.
$$
同样地，$ADE$和$ACD$的底边$AE$和$AC$在同一条直线上，且从$D$到这条直线的高相同：
$$
\frac{\text{area of } ADE}{\text{area of } ACD} = \frac{AE}{AC}.
$$
由第二步可知，两个式子的左边相等。所以$AD \div AB = AE \div AC$。
:::

反过来也成立。如果一条直线截两条边所得的比相等，那么它平行于第三边。

::: proposition prop:simf-converse (平行截线的逆定理)
在三角形$ABC$中，设$D$为$A$与$B$之间的点，$E$为$A$与$C$之间的点。若$AD \div AB = AE \div AC$，则$DE$平行于$BC$。
:::

::: proof
由@thm:apl-one-parallel可知，存在一条过$D$且平行于$BC$的直线。该直线在三角形中进入点$D$，无法与$BC$相交，因此从边$AC$离开三角形，于点$E'$离开。由@thm:simf-parallel-cut、$AE' \div AC = AD \div AB$可知，这是$AE \div AC$。所以$AE' = AE$。点$E$和$E'$位于线段$AC$上，且到$A$的距离相等，所以$E' = E$。过$D$的平行线经过点$E$。
:::

## 第三边

平行截线给出两边的比例。第三边具有相同的比例。@fig:simf-third-side展示了证明中的附加线条。

::: figure fig:simf-third-side {fig=s12-simf-third-side width=0.5}
过点$E$且平行于$AB$的直线与$BC$相交于点$F$。四边形$DBFE$是平行四边形，因此$DE = BF$。
:::

::: corollary cor:simf-third-side (第三边)
在@thm:simf-parallel-cut中，
$$
\frac{AD}{AB} = \frac{AE}{AC} = \frac{DE}{BC}.
$$
:::

::: proof
过点$E$且平行于$AB$的直线不能与边$AB$相交，所以它从边$BC$上的点$F$穿出三角形。在三角形$CAB$中运用@thm:simf-parallel-cut，其中直线$EF$平行于$AB$：
$$
\frac{CF}{CB} = \frac{CE}{CA}.
$$
然后 $BF \div BC = 1 - CF \div CB = 1 - CE \div CA = AE \div AC$。在 $DBFE$中，边 $DB$平行于 $FE$，且 $DE$平行于 $BF$。所以 $DBFE$是平行四边形，且 $DE = BF$由 @thm:cng-parallelogram得出。所以 $DE \div BC = BF \div BC = AE \div AC$。
:::

所以，从$A$出发、相似比为$k = AD \div AB$的放大变换，把三角形$ABC$变成三角形$ADE$。$ADE$的每条边都是$ABC$对应边的$k$倍。

::: example ex:simf-cut-numbers (求缺失的长度)
在三角形$ABC$中，线段$DE$平行于$BC$，点$D$在$AB$上，点$E$在$AC$上。此外，$AD = 3$厘米，$DB = 2$厘米，$AC = 10$厘米和$BC = 8$厘米。求$AE$和$DE$。

第一步：$AB = 3 + 2 = 5$厘米，所以$AD \div AB = 3 \div 5 = 0.6$。

步骤2. 由@thm:simf-parallel-cut得，$AE = 0.6 \times 10 = 6$厘米。

步骤3. 由@cor:simf-third-side得，$DE = 0.6 \times 8 = 4.8$厘米。
:::

## 基本事实的证明

现在我们分三步证明@prop:simf-basic。设放大变换的中心为$O$，相似比为$k$。当$k = 1$时，所有点都不动，因此设$k$不等于 1。

第一步：长度与平行线。设点$A$和$B$分别变为点$A'$和$B'$。先设点$O$、$A$和$B$不在同一条直线上，且$k$大于 1。那么点$A$在$O$和$A'$之间，点$B$在$O$和$B'$之间，并且
$$
\frac{OA}{OA'} = \frac{OB}{OB'} = \frac{1}{k}.
$$
在三角形$OA'B'$中，由@prop:simf-converse可知$AB$平行于$A'B'$，由@cor:simf-third-side得$AB \div A'B' = 1 \div k$。所以$A'B' = k \times AB$。当$k$小于 1 时，点$A'$和$B'$在$O$和$A$之间，$B$，在三角形$OAB$中同样的步骤可得$A'B' \div AB = k$。

如果点$O$、点$A$和点$B$在同一条直线上，那么点$A'$和点$B'$也在这条直线上。当点$A$和点$B$在从点$O$引出的同一条射线上，且$A$更近时，$A'B' = OB' - OA' = k \times OB - k \times OA = k \times AB$。当它们分别在两条方向相反的射线上时，$A'B' = OA' + OB' = k \times AB$。

第二步：网格法则。我们证明@prop:simf-origin。设$P = (x, y)$。如果点$P$在$x$轴上，那么点$P'$在该轴的同一半轴上，它到$O$的距离是原来的$k$倍，所以$P' = (kx, 0)$。点在$y$轴上的情形同理。否则设$X = (x, 0)$，使$XP$竖直。放大变换把$X$变到$X' = (kx, 0)$。由第一步可知，$X'P'$平行于$XP$，所以它也竖直，且$X'P' = k \times XP$。点$P'$在射线$OP$上，且与点$P$在$x$轴的同一侧。所以$P' = (kx, ky)$。

第二步只用了第一步。所以从现在起，我们可以使用@prop:simf-origin、@prop:simf-any-centre和@prop:simf-two-centres。

第三步：线段与角。由@prop:simf-two-centres可知，以$O$为中心的放大变换，相当于先以$A$为中心、用相同的$k$作放大变换，再平移。以$A$为中心的放大变换，把线段$AB$上的每一点$X$变到射线$AB$上距$A$为$k \times AX$的点。所以它把线段$AB$变到线段$AB_1$，且$AB_1 = k \times AB$。由@thm:mov-line可知，平移把这条线段变到另一条线段。所以线段$AB$的像是线段$A'B'$。

对角$ABC$，同样以$B$为中心。以$B$为中心的放大变换把射线$BA$变到它自身，把射线$BC$变到它自身，所以角$ABC$保持不变。由@prop:mov-basic可知，平移保持每个角不变。所以以$O$为中心的放大变换保持角$ABC$不变。这就完成了证明。

::: check chk:simf-parallel-cut
1. 在三角形$ABC$中，$DE$平行于$BC$，$D$在$AB$上，$E$在$AC$上。此外，$AD = 2$、$AB = 6$和$AC = 9$。求$AE$。
2. 在同一个三角形中，$BC = 12$。求$DE$。
3. 为什么证明@thm:simf-parallel-cut时三角形$DBE$和三角形$DCE$的面积相同？
:::
