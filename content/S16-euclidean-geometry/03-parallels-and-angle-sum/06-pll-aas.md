---
title: AAS判别法，以及一种不成立的判别法
---

第二章给出了判断全等三角形的三种方法：边角边（@def:cgr-axiom-sas）、角边角（@thm:cgr-asa）和边边边（@thm:cgr-sss）。在角边角中，已知的边位于两个已知角之间。如果这条边不在两个已知角之间会怎样呢？

::: theorem thm:pll-aas (AAS判别法)
设$ABC$和$DEF$为三角形，具有$\angle A = \angle D$、$\angle B = \angle E$和$BC = EF$。则$\triangle ABC \cong \triangle DEF$。
:::

::: proof
| 命题 | 原因 |
| --- | --- |
| 1. $\angle A = \angle D$ 和 $\angle B = \angle E$ | 已知 |
| 2. $\angle C = \angle F$ | 1 和 @cor:pll-angle-facts(c) |
| 3. $BC = EF$ | 已知 |
| 4. $\triangle ABC \cong \triangle DEF$ | $\angle B = \angle E$、$BC = EF$、$\angle C = \angle F$以及ASA，@thm:cgr-asa |
:::

边$BC$位于$B$和$C$两个角之间，因此一旦知道第三个角，就可以应用ASA准则。顶点的顺序始终重要：相等的边$BC$与角$A$相对，边$EF$与对应的角$D$相对。

该证明使用了角的和，因此依据公理6。AAS在中立几何中也成立，但此时证明必须避免使用角的和。@exr:pll-aas-neutral给出了一个基于外角不等式的证明。

::: example ex:pll-equal-altitudes
在等腰三角形$ABC$中，已知$AB = AC$。从$B$向直线$AC$作垂线，落在$D$；从$C$向直线$AB$作垂线，落在$E$。我们证明：当$D$和$E$在这两条边上时，$BD = CE$成立。比较三角形$BDC$和$CEB$。它们都有直角$\angle BDC = \angle CEB$。它们的角$\angle DCB$和$\angle EBC$是等腰三角形的底角，由@thm:cgr-base-angles可知它们相等。边$BC$是公共边，而且在两个三角形中都对着直角。由AAS，对应$B \leftrightarrow C$、$D \leftrightarrow E$、$C \leftrightarrow B$，得$\triangle BDC \cong \triangle CEB$，所以$BD = CE$。
:::

::: example ex:pll-aas-bridge
两条平行线$\ell$和$m$被两条线段$AC$和$BD$所截，其中$A$、$B$在$\ell$上，$C$、$D$在$m$上。两条线段相交于$M$，且$AB = CD$。我们证明$M$是这两条线段的中点。由@thm:pll-parallel-alternate可知，$\angle BAM = \angle DCM$，它们是截线$AC$的一对内错角。由@thm:prf-vertical-angles可知，$\angle AMB = \angle CMD$。已知的边$AB$和$CD$分别对着这两个对顶角。由AAS，$\triangle AMB \cong \triangle CMD$，所以$AM = CM$和$BM = DM$。
:::

现在来看不成立的那种判别法。已知两边和其中一边的对角，不能确定一个三角形。

::: pitfall pit:pll-ssa (SSA不是判别法)
有两个三角形，它们有两边相等，还有一个相等的角，但这个角不在两边之间，它们不一定全等。在@fig:pll-ssa中，三角形$ABC$和$ABC'$有公共边$AB$，在$A$处有公共角，还有$BC = BC'$。但$AC \ne AC'$，所以它们不全等。以$B$为圆心的圆与从$A$出发的射线交于两点，每个点都给出一个三角形。把“SSA”写成理由的证明是错的。第四章将说明，当已知角是直角时，这个判别法确实成立。
:::

::: figure fig:pll-ssa {fig=s16-pll-ssa width=0.57}
三角形$ABC$和$ABC'$有相同的边$AB$，在$A$和$BC = BC'$处有相同的角，但它们不全等。
:::

AAA也不是判别法。三个角都相同的两个三角形，大小可以不同，把S12中的图形放大就能看到。这样的三角形叫做相似三角形，第六章将证明相似三角形的判别法。

目前为止，我们已学过的三角形全等判定方法如下。

| 测试 | 已知 | 状态 |
| --- | --- | --- |
| SAS | 两边及夹角 | 第五公理 |
| ASA | 两个角及它们之间的边 | @thm:cgr-asa |
| SSS | 三条边 | @thm:cgr-sss |
| AAS | 两个角和一个不在它们之间的边 | @thm:pll-aas |
| SSA | 两边及其中一边的对角 | 不是判定方法 |
| AAA | 三个角 | 不是测试 |

::: check chk:pll-aas
1. 两个三角形有$\angle A = \angle D = 40^\circ$、$\angle C = \angle F = 75^\circ$和$AB = DE$。它们全等吗？依据哪个判定定理？
2. 一个三角形有$AB = 7$、$BC = 5$和$\angle A = 30^\circ$。这些数据能否确定这个三角形？使用@fig:pll-ssa。
3. 为什么AAA不能作为全等三角形的判定方法？
:::
