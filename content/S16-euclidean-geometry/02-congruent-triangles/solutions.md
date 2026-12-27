---
title: 答案与解法
---

## 自我检测

::: answer chk:cgr-matching
1. $YZ = VW$，和 $\angle W = \angle Z$。
2. 是的，双方都发送$A \to Q$、$B \to R$和$C \to P$；只是我们列出配对的顺序不同。
3. 不对。第二个发送了$C \to Q$、$A \to R$和$B \to P$，这是另一种匹配。
:::

::: answer chk:cgr-sas
1. $\angle PQR$角在$Q$，即两条边相交处。
2. 是的：$\angle B$位于$AB$和$BC$之间，且在$\triangle ABC \cong \triangle XYZ$之中。
3. 不对。$A$处的角并不在边$AB$和$BC$之间，因此这不是SAS。
:::

::: answer chk:cgr-base-angles
1. $\angle Q = \angle R$，底是$QR$。
2. $\angle C = \angle B = 73^\circ$。不需要知道这些长度。
3. 匹配 $A \to A$、$B \to B$、$C \to C$仅得到 $\angle B = \angle B$。我们需要将 $B$ 映射到 $C$ 的匹配。
:::

::: answer chk:cgr-asa
1. $KM$.
2. $B \to Q$和$C \to R$，所以$A \to P$，和$\triangle ABC \cong \triangle PQR$。
3. 在反向射线上，$C'$会与$DE$形成角$180^\circ - \angle EDF$，根据邻补角定理。那么第二行将为假，SAS就不适用。
:::

::: answer chk:cgr-sss
1. $A \to Y$、$B \to Z$和$C \to X$，所以$\triangle ABC \cong \triangle YZX$。
2. 则线段$CG$与直线$AB$相交于点$H$，由平面分离性可知，两个等腰三角形$ACG$和$BCG$存在。
3. 是的，对角线将框架分成两个三角形。根据SSS准则，每个三角形的角都固定，因此框架的角——即这些三角形的角或它们的和——也固定了。
:::

::: answer chk:cgr-using
1. SSS，共用边 $AC$。
2. 不对。$P$处的角并不在$PQ$和$QR$之间。这是SSA，它不是一个判定方法。
3. 第4步：点$E$位于$B$之外，因此是$AB = AE - EB$而非$AE + EB$。图形将$P$置于三角形内部，证明据此从图形中得出。
:::

## 练习题

::: solution exr:cgr-list-parts
（a）$PQ = ST$，$QR = TU$，$RP = US$，$\angle P = \angle S$，$\angle Q = \angle T$和$\angle R = \angle U$。

(b) $\angle R = \angle U$，和 $QR = TU$。

(c) $\triangle RPQ \cong \triangle UST$.
:::

::: solution exr:cgr-find-matching
（a）$K \to X$、$L \to Z$和$M \to Y$。

(b) SAS：$KL = XZ$、$\angle L = \angle Z$和$LM = ZY$，且角在两边之间。所以$\triangle KLM \cong \triangle XZY$。

(c) $\angle X$.
:::

::: solution exr:cgr-which-test
(a) SAS，$\triangle ABC \cong \triangle DEF$。(b) ASA，$\triangle ABC \cong \triangle DEF$。(c) 没有判定方法：$A$处的角不是$AB$和$BC$的夹角。(d) 没有判定方法。(e) SSS，$\triangle ABC \cong \triangle EFD$。(f) 用对应顶点$C \to E$、$A \to D$、$B \to F$得到ASA，所以$\triangle ABC \cong \triangle DFE$。
:::

::: solution exr:cgr-included
(a) $\angle HGI$，即$G$处的角。(b) $HI$。(c) 边$HI$和$IG$相交于$I$。$G$处和$H$处的角都不是夹角。
:::

::: solution exr:cgr-letter-error
（a）数据符合$A \to E$、$B \to F$和$C \to D$，不符合$A \to D$、$B \to E$和$C \to F$。

(b) $\triangle ABC \cong \triangle EFD$.

（c）不对。数据提供了$\angle A = \angle E$。它们并未涉及$\angle A$和$\angle D$。
:::

::: solution exr:cgr-base-angle-values
（a）$\angle C = 52^\circ$和$\angle A = 180^\circ - 104^\circ = 76^\circ$。

（b）$\angle B + \angle C = 140^\circ$和$\angle B = \angle C$，所以每一个都是$70^\circ$。

(c) $\angle A = \angle B = \angle C$，所以每一个都是 $60^\circ$。
:::

::: solution exr:cgr-perp-midpoint
匹配是 $A \to B$，$M \to M$，$P \to P$。

| 命题 | 原因 |
| --- | --- |
| 1. $AM = BM$ | $M$是$AB$的中点 |
| 2. $\angle AMP = \angle BMP = 90^\circ$ | $PM$ 垂直于 $AB$ |
| 3. $MP = MP$ | 同一条线段 |
| 4. $\triangle AMP \cong \triangle BMP$ | 边角边，使用1、2和3 |
| 5. $PA = PB$ | 对应部分的 4 |
:::

::: solution exr:cgr-bisect-other
比较 $\triangle AMD$ 与 $\triangle BMC$，与 $A \to B$，$M \to M$，$D \to C$。我们有 $AM = BM$ 和 $DM = CM$，因为 $M$ 是两条线段的中点。角 $\angle AMD$ 和 $\angle BMC$ 是对顶角，所以它们相等由 @thm:prf-vertical-angles。由 SAS，$\triangle AMD \cong \triangle BMC$。因此 $AD = BC$ 和 $\angle MAD = \angle MBC$。
:::

::: solution exr:cgr-quad-diagonal
（a）这个匹配是 $A \to C$、$B \to D$、$C \to A$。然后给出 $AB = CD$ 和 $BC = DA$，且 $CA = AC$ 是同一线段。由 SSS，$\triangle ABC \cong \triangle CDA$。

(б) 角度$\angle ABC$对应于$\angle CDA$，所以它们相等。

（c）$\angle BAC$对应$\angle DCA$，且$\angle BCA$对应$\angle DAC$。
:::

::: solution exr:cgr-bisector-points
比较 $\triangle ABP$ 与 $\triangle ACP$，与 $A \to A$，$B \to C$，$P \to P$。我们有 $AB = AC$，$\angle BAP = \angle CAP$，因为 $AP$ 平分角，且 $AP = AP$。由边角边（SAS），得 $\triangle ABP \cong \triangle ACP$，所以 $PB = PC$ 和 $\angle ABP = \angle ACP$。
:::

::: solution exr:cgr-medians-isosceles
第一个证明。$AM = \tfrac{1}{2}AB = \tfrac{1}{2}AC = AN$。在$\triangle ABN$和$\triangle ACM$中，结合$A \to A$、$B \to C$、$N \to M$：$AB = AC$，$A$处的角在两个三角形中是同一个角，且$AN = AM$。由边角边（SAS）准则可知，这两个三角形全等，因此$BN = CM$。

第二证法。$MB = \tfrac{1}{2}AB = \tfrac{1}{2}AC = NC$。角$\angle MBC$与角$\angle NCB$是底角$\angle B$与$\angle C$，因此由@thm:cgr-base-angles知它们相等。结合$BC = CB$，SAS得$\triangle MBC \cong \triangle NCB$；结合$M \to N$、$B \to C$、$C \to B$。故得$MC = NB$。
:::

::: solution exr:cgr-base-points
比较$\triangle ABD$与$\triangle ACE$，对应为$A \to A$、$B \to C$、$D \to E$。我们有$AB = AC$和$BD = CE$。点$D$在射线$BC$上，点$E$在射线$CB$上，所以$\angle ABD = \angle ABC$和$\angle ACE = \angle ACB$。由@thm:cgr-base-angles可知，这两个角相等。由SAS可得$\triangle ABD \cong \triangle ACE$，所以$AD = AE$。
:::

::: solution exr:cgr-overlap-columns
（a）对应关系为$A \to A$、$B \to C$、$E \to D$。

| 步骤 | 理由 |
| --- | --- |
| 1. $AB = AC$ | 已知 |
| 2. $\angle BAE = \angle CAD$ | 同一个角：$E$在射线$AC$上，$D$在射线$AB$上 |
| 3. $AE = AD$ | 已知 |
| 4. $\triangle ABE \cong \triangle ACD$ | 由1、2和3，根据边角边（SAS） |
| 5. $BE = CD$ | 由4，对应部分相等 |

（b）$D$在$A$与$B$之间，$E$在$A$与$C$之间，所以由尺规公理得$DB = AB - AD = AC - AE = EC$。在$\triangle DBC$和$\triangle ECB$中，对应为$D \to E$、$B \to C$、$C \to B$：由@thm:cgr-base-angles得$DB = EC$、$\angle DBC = \angle ECB$，且$BC = CB$。由SAS可知这两个三角形全等，所以$\angle BDC = \angle CEB$。
:::

::: solution exr:cgr-circular
本章中，SSS（@thm:cgr-sss）的证明在每种情况下都使用了@thm:cgr-base-angles。因此，用SSS来证明底角定理，实际上假设了要证明的结论：这是循环论证。如果一本书以另一种方式证明SSS，或者把SSS当作公理，那么学生的论证就是正确的证明。
:::

::: solution exr:cgr-pond
比较$\triangle ACB$与$\triangle DCE$，对应为$A \to D$、$C \to C$、$B \to E$。我们有$CA = CD$和$CB = CE$。射线$CD$与射线$CA$互为反向射线，射线$CE$与射线$CB$互为反向射线，所以$\angle ACB$和$\angle DCE$是对顶角，由@thm:prf-vertical-angles可知它们相等。由SAS可知两个三角形全等，所以$AB = DE = 46$米。
:::

::: solution exr:cgr-ssa-draw
（a）画出这个角在$A$处的那条边，并以$B$为圆心、6厘米为半径画圆。这个圆与这条边交于两点，所以有两个三角形。它们分别有$AC \approx 9.2$厘米和$AC \approx 3.0$厘米。

（b）只有一个三角形，其中$AC \approx 13.5$厘米。半径为9厘米的圆与这条边所在的直线交于两点，但第二个点在反向射线上，位于$A$的另一侧。在那个位置，$A$处的角是$140^\circ$，而不是$40^\circ$。

（c）不存在三角形。从$B$到这条边所在直线的距离约为5.1厘米，大于4厘米，因此半径为4厘米的圆够不到这条边。
:::

::: solution exr:cgr-bisect-construction
$AB = AC$，因为$B$和$C$在同一个以$A$为圆心的圆上。$BD = CD$，因为两个圆半径相等。$AD = AD$。由SSS得$\triangle ABD \cong \triangle ACD$，对应为$A \to A$、$B \to C$、$D \to D$。所以$\angle BAD = \angle CAD$。因为$D$在角内，所以射线$AD$平分$\angle BAC$。
:::

::: hint exr:cgr-pentagon
比较三角形$ABC$、$BCD$、$CDE$、$DEA$和$EAB$。每个三角形都有一条是五边形的两条边和它们之间的夹角。
:::

::: solution exr:cgr-pentagon
（a）在$\triangle ABC$和$\triangle BCD$中，对应为$A \to B$、$B \to C$、$C \to D$：$AB = BC$、$\angle ABC = \angle BCD$和$BC = CD$。由SAS可知它们全等，所以$AC = BD$。同理得$BD = CE$、$CE = DA$和$DA = EB$。这五条线段就是五条对角线。

（b）三角形$ABC$有$BA = BC$，所以由@thm:cgr-base-angles得$\angle BAC = \angle BCA$。由（a）知，三角形$ACD$有$AC = AD$，所以它是等腰三角形，顶点是$A$。
:::

::: hint exr:cgr-equilateral-outward
比较$\triangle ABQ$与$\triangle APC$。由@cor:cgr-equilateral和三角形内角和定理可知，等边三角形的每个角都是$60^\circ$。证明$\angle BAQ = \angle PAC = \angle BAC + 60^\circ$。
:::

::: solution exr:cgr-equilateral-outward
点$Q$与$B$在直线$AC$的两侧，且$\angle BAC + 60^\circ < 180^\circ$。所以由量角器公理，$C$在角$\angle BAQ$内部，且$\angle BAQ = \angle BAC + \angle CAQ = \angle BAC + 60^\circ$。同理，$\angle PAC = \angle PAB + \angle BAC = 60^\circ + \angle BAC$。所以$\angle BAQ = \angle PAC$。又由等边三角形可知，$AB = AP$和$AQ = AC$。由SAS，对应为$A \to A$、$B \to P$、$Q \to C$，得$\triangle ABQ \cong \triangle APC$。所以$BQ = PC$。
:::

::: hint exr:cgr-two-isosceles
首先用边边边（SSS）证明$AD$平分$\angle BAC$。然后设$M$为线段$AD$与直线$BC$的交点，并比较$\triangle ABM$与$\triangle ACM$。
:::

::: solution exr:cgr-two-isosceles
在$\triangle ABD$和$\triangle ACD$中，有$AB = AC$、$DB = DC$和$AD = AD$。由SSS可知$\triangle ABD \cong \triangle ACD$，所以$\angle BAD = \angle CAD$。

点$A$和点$D$在直线$BC$的两侧，所以由@def:prf-axiom-plane，线段$AD$与这条直线相交于点$M$。直线$AD$不经过$B$或$C$，所以$M$不是它们中的任何一个。由于$M$在射线$AD$上，所以$\angle BAM = \angle CAM$。由$AB = AC$和$AM = AM$，根据SAS可得$\triangle ABM \cong \triangle ACM$。因此$BM = CM$且$\angle AMB = \angle AMC$。

$M$在直线$BC$上，且$BM = CM$和$B \ne C$。由尺规公理，$M$对应的数在$B$和$C$对应的数的正中间，所以$M$是$BC$的中点。然后$\angle AMB$和$\angle AMC$组成一个邻补角对，它们的和是$180^\circ$。它们相等，所以每个都是$90^\circ$。
:::

::: hint exr:cgr-hilbert
把这个公理用两次，一次交换字母$B$和$C$。对于第三条边，在射线$EF$上取点$G$，使$EG = BC$，再照搬ASA的证明。
:::

::: solution exr:cgr-hilbert
设 $AB = DE$、$AC = DF$ 和 $\angle A = \angle D$。公理给出 $\angle B = \angle E$。应用于三角形 $ACB$ 和 $DFE$，其中具有 $AC = DF$、$AB = DE$ 和 $\angle A = \angle D$，得 $\angle C = \angle F$。

还需证明$BC = EF$。由尺规公理，射线$EF$上存在一点$G$，满足$EG = BC$。将该公理应用于三角形$BAC$和$EDG$：$BA = ED$、$BC = EG$、$\angle ABC = \angle DEF = \angle DEG$，因为$G$在射线$EF$上。所以$\angle BAC = \angle EDG$。则$\angle EDG = \angle EDF$。点$G$和$F$位于从$E$出发的同一射线上，因此它们位于直线$DE$的同侧，由@lem:prf-ray-one-side可知。由量角器公理，射线$DG$和$DF$是同一条射线。所以$G$在直线$DF$和$EF$上，而这两条直线仅交于$F$，由@thm:prf-lines-meet-once可知。所以$G = F$，且$EF = EG = BC$。六个部分均相等。
:::

::: hint exr:cgr-quadrilateral-test
（b）用距离公式求出每条边的长度。（c）想一想点$D$可以位于直线$AC$的哪一侧。
:::

::: solution exr:cgr-quadrilateral-test
（a）一个边长为1厘米的正方形，以及一个边长为1厘米、有一个角为$60^\circ$的菱形。

（b）$AB = \sqrt{5}$和$BC = \sqrt{13}$都包含在内。$CD = CD' = \sqrt{4.25}$和$DA = D'A = \sqrt{4.25}$，以及$AC = 4$。但$BD = \sqrt{1 + 6.25} = \sqrt{7.25} \approx 2.69$和$BD' = \sqrt{1 + 2.25} = \sqrt{3.25} \approx 1.80$不包含。第一个四边形是凸的，第二个是箭头形。

（c）由SSS可知，三角形$ABC$由$AB$、$BC$和$CA$决定，三角形$ACD$由$AC$、$CD$和$DA$决定。但这两个三角形可以沿$AC$以两种方式连接：一种是$D$位于直线$AC$的另一侧相对于$B$，另一种是位于同一侧。这两种方式得到$D$及其镜像$D'$。
:::
