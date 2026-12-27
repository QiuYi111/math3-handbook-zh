---
title: 相似三角形与AA判别法
---

在S12第6章中，从一个点出发的放大使图形保持相同形状但大小不同，这样的两个图形称为相似。本书第2章通过顶点对应来定义全等三角形，而不涉及平面的移动。我们对相似三角形也采用同样的方法。

::: definition def:smr-similar (相似三角形)
两个三角形$ABC$和$DEF$相似，对应关系是$A \to D$、$B \to E$、$C \to F$，如果对应角相等，
$$ \angle A = \angle D, \quad \angle B = \angle E, \quad \angle C = \angle F , $$
并且对应边成同一比值：
$$ \frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA} = k . $$
$k$是$DEF$与$ABC$的**相似比**。我们写作$\triangle ABC \sim \triangle DEF$，字母按对应顺序排列。
:::

在@fig:smr-similar中，$DEF$与$ABC$的相似比是$\tfrac{2}{3}$，$ABC$与$DEF$的相似比是$\tfrac{3}{2}$。相似比为$k = 1$时，对应边相等，因此相似三角形若具有$k = 1$则全等。这些比例也可以写成一条链，即$AB : BC : CA = DE : EF : FD$：两个三角形的边成相同比例。

::: figure fig:smr-similar {fig=s16-smr-similar width=0.75}
三角形$ABC$和$DEF$相似，对应角为$A \to D$、$B \to E$、$C \to F$。相等的标记表示对应角，$DEF$的每条边是$ABC$对应边的$\tfrac{2}{3}$。
:::

至于全等三角形，字母的顺序表示对应关系。$\triangle ABC \sim \triangle DEF$和$\triangle ABC \sim \triangle EDF$表达的是不同的意思。

::: pitfall pit:smr-matching (配对先进行)
两个三角形的边长分别是 4、6、8 和 9、12、6。按列表顺序，它们的比值不是 $9/4$、$12/6$ 和 $6/8$。先给每组边长排序：4、6、8 和 6、9、12。比值 $6/4$、$9/6$ 和 $12/8$ 都是 $1.5$，所以最短边对应最短边，其余边依此类推。在图中，先根据相等的角找出对应的顶点，再写出比值。一个角所对的边，对应另一个相等的角所对的边。
:::

## 平行截线

第一部分已经给我们提供了一对相似三角形。

::: lemma lem:smr-parallel-similar (平行切割形成相似三角形)
设$ABC$为一个三角形，$D$在边$AB$上，$E$在边$AC$上。若$DE$平行于$BC$，则$\triangle ADE \sim \triangle ABC$成立，相似比为$AD / AB$，是$ADE$与$ABC$的相似比。
:::

::: proof
$A$处的角是两个三角形的公共角。角$\angle ADE$和角$\angle ABC$是平行线$DE$与$BC$被直线$AB$所截得的同位角，所以根据@thm:pll-parallel-alternate，并由对顶角（@thm:prf-vertical-angles），它们相等。同样，$\angle AED = \angle ACB$。三边成同一比例：由@thm:smr-intercept，$AE / AC = AD / AB$；由@cor:smr-intercept-third，$DE / BC = AD / AB$。
:::

## AA 判定法

根据定义证明两个三角形相似，需要检查三个角和三个比值。像全等三角形一样，条件可以更少。第一种判定法只需要两个角，不需要任何边。

::: theorem thm:smr-aa (AA 判定法)
如果一个三角形的两个角等于另一个三角形的两个角，$\angle A = \angle D$和$\angle B = \angle E$，则$\triangle ABC \sim \triangle DEF$。
:::

::: proof
由@cor:pll-angle-facts(c)，第三个角也相等，即$\angle C = \angle F$。所以我们只需检查边的比值。

若$DE = AB$，则由 ASA（@thm:cgr-asa）可知两三角形全等，并且相似，相似比为$k = 1$。否则，$DE$和$AB$中有一条较短。我们可以给这两个三角形另取名字，使$DE < AB$。这是允许的，因为相似比为$k$时定义成立，恰好等价于反向相似比为$1/k$时定义成立。

由尺规公理，边$AB$上存在一点$B'$，使$AB' = DE$（@fig:smr-aa）。像@thm:smr-intercept-converse的证明中那样，作过$B'$且平行于$BC$的直线，交边$AC$于点$C'$。角$\angle AB'C'$和角$\angle ABC$是这两条平行线被直线所截得的同位角，所以$\angle AB'C' = \angle B = \angle E$。现在，三角形$AB'C'$和$DEF$有$AB' = DE$，$A$处的角等于$D$处的角，$B'$处的角等于$E$处的角。由 ASA，$\triangle AB'C' \cong \triangle DEF$，所以$AC' = DF$，$B'C' = EF$。

由@lem:smr-parallel-similar，$\triangle AB'C' \sim \triangle ABC$，相似比为$k = AB'/AB$，即
$$ \frac{AB'}{AB} = \frac{B'C'}{BC} = \frac{AC'}{AC} . $$
将$AB'$、$B'C'$和$AC'$替换为相等的长度$DE$、$EF$和$DF$。这得到$DE / AB = EF / BC = DF / AC$，结合相等的角，得到$\triangle ABC \sim \triangle DEF$。
:::

::: figure fig:smr-aa {fig=s16-smr-aa width=0.75}
AA 的证明。边$AB$上的点$B'$使$AB' = DE$，且$B'C'$平行于$BC$。三角形$AB'C'$是三角形$DEF$在三角形$ABC$内的一个副本。
:::

证明的思路是：把较小的三角形放在较大的三角形里面，让它们共用一个顶点，并让一边与对应边重合。接下来用平行截线完成证明。第4节用同样的思路证明 SAS 和 SSS。

::: example ex:smr-aa-lengths
在三角形$ABC$和$DEF$中，$A$处的角等于$D$处的角，$B$处的角等于$E$处的角。边长按厘米计，分别为$AB = 6$、$BC = 5$、$DE = 9$和$DF = 10.5$。由@thm:smr-aa，$\triangle ABC \sim \triangle DEF$，相似比为$k = DE / AB = 9/6 = 1.5$，是$DEF$与$ABC$的比。所以$EF = 1.5 \cdot 5 = 7.5$厘米，$AC = DF / 1.5 = 7$厘米。我们不需要知道角的具体大小，只需要知道它们相等。
:::

::: example ex:smr-altitude
设$ABC$是三角形，在$C$处有一个直角。设$CH$为从$C$到$AB$的高。三角形$ACH$和$ABC$各有一个直角，分别在$H$和$C$处，并且共用$A$处的角。由@thm:smr-aa，$\triangle ACH \sim \triangle ABC$，对应关系为$A \to A$、$C \to B$、$H \to C$。所以$AC / AB = AH / AC$，即
$$ AC^2 = AH \cdot AB . $$
同样，$\triangle BCH \sim \triangle BAC$，所以$BC^2 = BH \cdot AB$。若$AB = 10$且$AH = 3.6$，则$AC^2 = 36$且$AC = 6$。第七章把这两个方程相加，就得到勾股定理。
:::

::: check chk:smr-similar
1. $\triangle PQR \sim \triangle XYZ$，相似比为 3，是$XYZ$与$PQR$的比。哪个角等于$\angle Q$？若$QR = 5$，$YZ$是多少？
2. 一个三角形的角是$40^\circ$和$75^\circ$。另一个三角形的角是$75^\circ$和$65^\circ$。它们相似吗？如果相似，请对应顶点。
3. 两个等边三角形是否总是相似？两个等腰三角形是否总是相似？
4. 在证明@thm:smr-aa时，我们使用哪种三角形全等判定方法？适用于哪些三角形？
:::
