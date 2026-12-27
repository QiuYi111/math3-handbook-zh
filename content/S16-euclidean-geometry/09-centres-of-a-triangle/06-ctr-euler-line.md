---
title: 欧拉线
---

现在我们知道三角形有四个中心：外心$O$、内心$I$、重心$G$和垂心$H$。仔细画一个三角形，标出$O$、$G$和$H$。它们看起来在一条直线上，$G$在另外两点之间（@fig:ctr-euler）。莱昂哈德·欧拉在1760年代通过大量的计算发现了这一点[@euler1767]。用相似三角形来证明，过程很短。

::: theorem thm:ctr-euler-line (欧拉线)
设$ABC$为一个非等边三角形。则其外心$O$、重心$G$和垂心$H$是同一直线上的三个不同点，$G$位于$O$与$H$之间。
$$ GH = 2\,OG . $$
对于等边三角形，$O = G = H$。
:::

::: figure fig:ctr-euler {fig=s16-ctr-euler width=0.64}
中线$AD$经过$G$，且$AG = 2\,GD$。直线$OG$上的点$H$满足$GH = 2\,OG$，它在从$A$引出的高上，因为阴影三角形$GAH$和$GDO$相似，且$AH \parallel DO$。
:::

::: proof
等边情形为 @ex:ctr-isosceles-centres。现在设 $ABC$为一个非等边三角形，令 $D$、$E$、$F$分别为 $BC$、$CA$、$AB$的中点。

首先，$O \ne G$。假设 $O = G$。点 $G$ 在 $A$ 和 $D$ 之间，所以 $G \ne D$，且直线 $OD$ 是直线 $AD$。直线 $OD$ 是线段 $BC$ 的垂直平分线，所以 $AD \perp BC$。则三角形 $ADB$ 和 $ADC$ 全等，依据边角边（SAS），其中 $BD = DC$，公共边为 $AD$，且在 $D$ 处为直角。所以 $AB = AC$。同样地，$BA = BC$，且该三角形是等边三角形，这是错误的。

根据尺规公理，射线$GO$的反向射线上存在一点$H'$，满足$GH' = 2\,OG$。因此，$G$在$O$与$H'$之间。我们证明$H'$位于从$A$引出的高线上。

先假设$O$不在直线$AD$上。则$O \ne D$，且$H' \ne A$，否则直线$OG$就是直线$AD$。在三角形$GAH'$和$GDO$中，$G$处的角是对顶角，所以相等。由@thm:ctr-centroid知$GA = 2\,GD$，由$H'$的选取知$GH' = 2\,GO$。由相似三角形的判定SAS（@thm:smr-sas），$\triangle GDO \sim \triangle GAH'$，相似比为2。所以$\angle GAH' = \angle GDO$。点$H'$和$O$在直线$AD$的两侧，因为线段$OH'$与它在$G$处相交。所以在直线$AD$截直线$AH'$和$DO$时，它们是相等的内错角，从而$AH' \parallel DO$（@thm:pll-alternate-parallel）。直线$DO$垂直于$BC$，所以$AH'$也垂直于$BC$（@cor:pll-perp-to-parallel）。因此$H'$在从$A$引出的高上。

假设接下来$O$在直线$AD$上。如果$O \ne D$，则直线$AD$就是直线$OD$，它垂直于$BC$，所以直线$AD$是点$A$的高线。点$H'$位于直线$OG$上，即直线$AD$。如果$O = D$，则$G$在$D$与$H'$之间，且满足$GH' = 2\,GD = GA$。点$A$也在从$G$出发、与$GD$相反方向的射线上，距离为$GA$，因此$H' = A$。在两种情况下，点$H'$都在点$A$的高线上。

同样的论证，利用从$B$和$C$引出的中线，说明$H'$位于从$B$和$C$引出的高线上。因此$H'$位于三条高线上，且$H' = H$由@thm:ctr-orthocentre得证。于是$O$、$G$、$H$共线，$G$在$O$与$H$之间，且$GH = 2\,OG$。
:::

::: definition def:ctr-euler-line (欧拉线)
经过三角形外心、重心和垂心的直线（三角形非等边时）称为该三角形的**欧拉线**。
:::

::: example ex:ctr-euler-right (直角三角形的欧拉线)
设$ABC$在$C$处有直角。则$H = C$（@sec:ctr-orthocentre），且$O$是$AB$的中点$M$（@prop:ctr-right-triangle）。欧拉线是中线$CM$，$G$是$CM$上满足$CG = 2\,GM$的点。对于顶点为$C = (0, 0)$、$B = (6, 0)$和$A = (0, 9)$的三角形，得到$H = (0, 0)$、$O = (3, 4.5)$和$G = (2, 3)$。从$H$到$G$，坐标各增加2和3；从$G$到$O$，坐标各增加1和1.5，正好是一半，方向相同。所以$G$在线段$HO$上，且$GH = 2\,OG$。
:::

内心通常不在欧拉线上。如果$AB = AC$，它就在其上（@exr:ctr-incentre-euler）。如果三条边各不相同，则不在其上；我们不证明这一点。

## 九点圆

欧拉线上还有一个中心。标出三条边的中点$D$、$E$、$F$，三条高的垂足，以及线段$AH$、$BH$和$CH$的中点。这是九个点，它们在同一个圆上（@fig:ctr-nine-point）。

::: figure fig:ctr-nine-point {fig=s16-ctr-nine-point width=0.64}
三条边的中点、高的垂足以及$AH$、$BH$和$CH$的中点共圆。它的圆心$N$是$OH$的中点。
:::

::: remark rem:ctr-nine-point (九点圆)
对于每一个三角形，上述九个点共圆，这个圆称为**九点圆**。它的圆心$N$是$OH$的中点，在欧拉线上；它的半径是$\tfrac{1}{2} R$，是外接圆半径的一半。@exr:ctr-nine-point将用中点定理带你把证明走一遍。1822年，卡尔·费尔巴哈证明了一个更进一步的事实：九点圆与内切圆相切[@oconnor2010fe]。
:::

::: check chk:ctr-euler-line
1. 在三角形的欧拉线上，$OG = 3$厘米。求$GH$和$OH$。
2. 在证明@thm:ctr-euler-line时，我们使用哪种相似三角形的判定方法？哪一对边的比值是 2？
3. 为何证明单独处理$O$位于直线$AD$的情况？
4. $O$、$G$和$H$在等边三角形中位于何处？
:::
