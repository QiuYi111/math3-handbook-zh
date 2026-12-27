---
title: 到直线的最近路径
---

你站在田野中的一个点$P$，一条笔直的道路$\ell$从旁边经过。通往道路的最短路径是哪条？每个人都会垂直于道路行走。本节证明这种选择是正确的，并利用这一结果来定义点到直线的距离。然后它证明了一个直角三角形的全等判定定理，这在本章的后续内容中是必需的。

对于点$P$和直线$\ell$，过$P$且垂直于$\ell$的直线恰好只有一条：当$P$不在$\ell$上时，由@thm:pll-perpendicular-exists可知；当它在上时，由@thm:prf-perpendicular-unique可知。

::: definition def:iso-foot (垂足)
设$P$为不在直线$\ell$上的一个点。过$P$作$\ell$的垂线，交$\ell$于一点$F$，这是从$P$到$\ell$的**垂足**。若$P$在$\ell$上，则其垂足就是$P$本身。
:::

在@fig:iso-shortest中，$F$是从$P$所作垂线的垂足，$Q$是$\ell$上的另一点。

::: figure fig:iso-shortest {fig=s16-iso-shortest width=0.55}
$F$是$P$向$\ell$所作垂线的垂足。对于$\ell$上的任意另一点$Q$，三角形$PFQ$在$F$处有一个直角，因此$PQ > PF$。
:::

::: theorem thm:iso-shortest (垂线段是最短的线段。)
设$P$为不在直线$\ell$上的一个点，设$F$为从$P$向$\ell$所作垂线的垂足。则对$\ell$上的任意一点$Q \ne F$，都有$PQ > PF$。
:::

::: proof
设$Q \ne F$为$\ell$上的一个点，如图@fig:iso-shortest所示。点$P$、$F$和$Q$不共线，因为直线$PF$仅在$F$处与$\ell$相交（@thm:prf-lines-meet-once）。在$\triangle PFQ$中，$F$处的角是直角，因此$PQ$是斜边，且由@cor:iso-longest-side得$PQ > PF$。
:::

在所有从$P$到$\ell$上一点的线段中，线段$PF$是最短的，且是唯一的最短线段。这为一个定义提供了依据。

::: definition def:iso-distance-to-line (点到直线的距离)
点$P$到直线$\ell$的**距离**是线段$PF$的长度，其中$F$是从$P$到$\ell$的垂足。我们也称它为点$P$到直线$\ell$的距离。当点$P$在直线$\ell$上时，这个距离为0。
:::

::: example ex:iso-road (道路与田野)
房屋$P$到一条笔直公路的距离是 120 米，沿垂线$PF$量得。从$P$到公路上距$F$处 50 米的点$Q$的小路，由@thm:iso-shortest可知长于 120 米。由勾股定理（S12），它长$\sqrt{120^2 + 50^2} = 130$米。第 7 章将从我们的公理出发证明勾股定理；这里只需知道它更长。
:::

::: pitfall pit:iso-slanted-distance (沿倾斜线段测量)
一点到一条直线的距离，沿垂线测量。一个学生沿斜线段$PQ$测量$P$到$\ell$的距离，得到的数值比实际值大@thm:iso-shortest。同样，两条平行线之间的距离，沿公垂线测量。三角形的高，是从顶点向对边所在直线作垂线段的长度，而不是沿边测量。
:::

## 斜边相等的直角三角形

两条边和其中一个不是它们夹角的角，不能总能确定一个三角形：SSA 不是全等的判定方法（@pit:cgr-ssa）。但有一个重要的例外。当这个角是直角时，它的对边是斜边，这些条件就能确定三角形。

::: theorem thm:iso-rhs (直角、斜边、边)
设$ABC$和$DEF$为直角三角形，直角分别位于$C$和$F$。若$AB = DE$和$AC = DF$，则$\triangle ABC \cong \triangle DEF$成立，且满足$A \leftrightarrow D$、$B \leftrightarrow E$、$C \leftrightarrow F$。
:::

这个判定叫做 RHS：直角、斜边、一条直角边。@fig:iso-rhs展示了证明中的作图。

::: figure fig:iso-rhs {fig=s16-iso-rhs width=0.85}
(a) 直角三角形$ABC$。(b) 直角三角形$DEF$，其中$DE = AB$和$DF = AC$。设点$G$在$FE$的反向射线上，且$FG = CB$，则$\triangle DFG$是$\triangle ACB$的复制，且$\triangle DEG$是等腰三角形。
:::

::: proof
在$FE$的反向射线上取点$G$，使$FG = CB$（公理 2），如图@fig:iso-rhs所示。角$\angle DFE$和角$\angle DFG$构成一组邻补角，且$\angle DFE = 90^\circ$，所以$\angle DFG = 90^\circ$。

| 命题 | 原因 |
| --- | --- |
| 1. $DF = AC$, $\angle DFG = \angle ACB$, $FG = CB$ | 已知，两个角都是直角，且选择 $G$ |
| 2. $\triangle DFG \cong \triangle ACB$ | 1，以及SAS（@def:cgr-axiom-sas） |
| 3. $DG = AB = DE$ | 2，以及数据 $AB = DE$ |
| 4. $\angle G = \angle E$ | 3，以及@thm:cgr-base-angles在$\triangle DEG$中 |
| 5. $\triangle DFG \cong \triangle DFE$ | 4，点$F$处的直角，以及$DG = DE$：AAS（@thm:pll-aas） |
| 6. $\triangle ABC \cong \triangle DEF$ | 2 和 5，带有 $A \leftrightarrow D$、$C \leftrightarrow F$、$B \leftrightarrow G \leftrightarrow E$ |
:::

第五行使用了第三章的AAS准则：两个角，$\angle G$和直角，以及直角所对的边$DG$。当第七章证明了勾股定理后，RHS的第二种证明方法是：第三边分别是$\sqrt{AB^2 - AC^2}$和$\sqrt{DE^2 - DF^2}$，因此它们相等，从而由SSS可得全等。

::: example ex:iso-rhs-use (一个点到各点的距离相等)
直线$\ell$上的两点$F$和$G$到不在其上的点$P$的距离相等：$PF = PG$。设$H$为从$P$向$\ell$所作垂线的垂足。则$\triangle PHF$与$\triangle PHG$在$H$处有直角，斜边$PF = PG$相等，且共用边$PH$。由@thm:iso-rhs可知二者全等，故$HF = HG$。垂足是$FG$的中点。
:::

::: check chk:iso-shortest
1. 一点$P$到一条直线$\ell$的距离是5厘米。从$P$到直线$\ell$上的某点的线段可以是4厘米长吗？从$P$到$\ell$可以有两条不同长度为5厘米的线段吗？
2. 两个直角三角形的斜边都是 13 厘米，且每条三角形都有一个 5 厘米的直角边。它们全等吗？请说明判定方法。
3. 两个直角三角形的直角边分别为 5 厘米和 12 厘米，以及 12 厘米和 5 厘米。它们是否全等？请说明判定方法。
:::
