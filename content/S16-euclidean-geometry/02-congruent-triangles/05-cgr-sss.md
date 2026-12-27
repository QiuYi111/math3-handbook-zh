---
title: SSS判定
---

现在我们来讨论杆件的问题。三根杆件固定三角形的三条边。三条边是否也决定了三个角？

::: theorem thm:cgr-sss (边边边)
设$ABC$和$DEF$为三角形，
$$ AB = DE, \qquad BC = EF, \qquad CA = FD. $$
然后 $\triangle ABC \cong \triangle DEF$。
:::

这一次没有给出角，所以不能直接用SAS或ASA。思路是：在直线$AB$的另一侧（与$C$相对的一侧），在边$AB$上作$DEF$的一个副本，如图@fig:cgr-sss。这样，副本和$ABC$组成两个等腰三角形，底角定理就给出了SAS需要的角。

::: figure fig:cgr-sss {fig=s16-cgr-sss width=1.0}
SSS的证明。三角形$ABG$是三角形$DEF$在直线$AB$另一侧的副本，所以$AG = AC$和$BG = BC$。线段$CG$与直线$AB$相交于点$H$。(a) 点$H$在点$A$和点$B$之间。(b) 点$H$就是点$A$。(c) 点$H$在点$A$之外。
:::

::: proof
**第一步：作图。** 取直线 $AB$ 不包含 $C$ 的一侧。根据量角器公理，@def:prf-axiom-protractor，可从 $A$ 出发在这侧作一条射线，使其与射线 $AB$ 成 $\angle EDF$ 角。根据直尺公理，@def:prf-axiom-ruler，该射线上有某点 $G$，满足 $AG = DF$。现在 $AB = DE$、$\angle BAG = \angle EDF$ 和 $AG = DF$，因此 SAS 得到 $\triangle ABG \cong \triangle DEF$。特别地，$BG = EF$。结合已知条件，可得
$$ AG = DF = AC \qquad \text{and} \qquad BG = EF = BC. $$

**第二步：点 $H$。** 点 $C$ 和点 $G$ 位于直线 $AB$ 的两侧，因此由平面分离公理，@def:prf-axiom-plane，线段 $CG$ 与这条直线相交于点 $H$。我们证明 $\angle ACB = \angle AGB$。共有五种情况：$H$ 在 $A$ 和 $B$ 之间；$H$ 与 $A$ 是同一点；$H$ 在 $A$ 之外；$H$ 与 $B$ 是同一点；$H$ 在 $B$ 之外。后两种情况，分别是把第二种和第三种情况中的字母 $A$ 与 $B$ 互换得到的。@fig:cgr-sss 展示了前三种情况。

**情形 (a)：$H$ 在 $A$ 和 $B$ 之间。** 三角形 $ACG$ 中 $AC = AG$，所以其底角相等：由 @thm:cgr-base-angles 得 $\angle ACG = \angle AGC$。同样，三角形 $BCG$ 给出 $\angle BCG = \angle BGC$。点 $H$ 在角 $\angle ACB$ 的内部，也在 $\angle AGB$ 的内部。所以由量角器公理的角的加法，
$$ \angle ACB = \angle ACG + \angle GCB = \angle AGC + \angle CGB = \angle AGB. $$

**情形 (b)：$H$是$A$。** 那么$C$、$A$和$G$共线，且$A$位于线段$CG$上。三角形$BCG$有$BC = BG$，因此其底角相等。角$\angle BCG$等于角$\angle BCA$，且$\angle BGC$等于$\angle BGA$，所以$\angle ACB = \angle AGB$。

**情形 (c)：$H$ 在 $A$ 之外。** 现在 $A$ 在 $H$ 和 $B$ 之间，且 $A$ 在角 $\angle BCG$ 的内部，也在 $\angle BGC$ 的内部。两个等腰三角形给出 $\angle BCG = \angle BGC$ 和 $\angle ACG = \angle AGC$，与情形 (a) 中一样。这一次我们相减：
$$ \angle ACB = \angle BCG - \angle ACG = \angle BGC - \angle AGC = \angle AGB. $$

**第 3 步：收尾。** 在每种情况下，$CA = GA$，$\angle ACB = \angle AGB$，且 $CB = GB$。所以由 SAS 得 $\triangle CAB \cong \triangle GAB$，即 $\triangle ABC \cong \triangle ABG$。结合第 1 步中的 $\triangle ABG \cong \triangle DEF$ 和 @rem:cgr-rules 的规则 3，得到 $\triangle ABC \cong \triangle DEF$。
:::

这回答了本章开头的问题。三根杆的长度决定了三角形的全部六个部分，包括它的角。所以只要杆的长度不变，由杆构成的三角形就不会改变形状。四根杆不能确定一个四边形：正方形和菱形可以具有相同的四条边，如 @fig:cgr-opening 所示。

SSS 让我们再次审视等腰三角形。从顶点到底边中点的线段，把等腰三角形分成两个全等的三角形。

::: corollary cor:cgr-isosceles-half (从顶点到底边中点的线段)
设$ABC$为一个三角形，其中$AB = AC$，设$M$为$BC$的中点。则$AM$平分角$\angle BAC$，且$AM$垂直于$BC$。
:::

::: proof
| 命题 | 理由 |
| --- | --- |
| 1. $AB = AC$ | 已知 |
| 2. $BM = CM$ | $M$ 是 $BC$ 的中点 |
| 3. $AM = AM$ | 同一条线段 |
| 4. $\triangle ABM \cong \triangle ACM$ | 由 SSS，@thm:cgr-sss，依据 1、2 和 3 |
| 5. $\angle BAM = \angle CAM$ | 第 4 步的对应部分 |
| 6. $\angle AMB = \angle AMC$ | 第 4 步的对应部分 |
| 7. $\angle AMB + \angle AMC = 180^\circ$ | $B$、$M$、$C$ 在同一条直线上：组成邻补角，@def:prf-axiom-protractor |
| 8. $\angle AMB = \angle AMC = 90^\circ$ | 由 6 和 7 |

第5行说明$AM$平分$\angle BAC$，第8行说明$AM$垂直于$BC$。
:::

::: check chk:cgr-sss
1. 三角形$ABC$和$XYZ$有$AB = YZ$、$BC = ZX$和$CA = XY$。SSS法则给出的全等关系是：
2. 在 SSS 的证明中，为什么要在直线 $AB$ 的与 $C$ 相反的一侧作出全等的复制图形？
3. 由四根杆组成的四边形框架，再沿一条对角线加一根杆。这个框架是刚性的吗？用 SSS 说明。
:::
