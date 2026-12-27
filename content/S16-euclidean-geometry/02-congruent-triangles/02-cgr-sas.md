---
title: 公理 SAS
---

三角形的两条边在顶点处相交，它们在此处形成一个角。在三角形$ABC$中，边$AB$和$AC$在$A$处相交，角$\angle BAC$位于它们之间。我们称它为边$AB$和$AC$的**夹角**。角$\angle B$不包含在边$AB$和$AC$之间：它只位于边$AB$的一个端点上。

假设你知道三角形的两条边以及它们之间的夹角。画出这个角，在它的两边上标出这两条边的长度。这两个标记点就是另外两个顶点，它们之间的线段就是第三条边。因此，似乎两条边及其夹角可以唯一确定一个三角形。我们的第一个公理正是如此，我们将其作为公理接受。

::: definition def:cgr-axiom-sas (公理5：边角边)
设$ABC$和$DEF$为三角形，
$$ AB = DE, \qquad \angle A = \angle D, \qquad AC = DF. $$
然后 $\triangle ABC \cong \triangle DEF$。
:::

SAS 这个名称列出了三角形中各部分的顺序：一条边、该边端点处的角、以及下一条边。@fig:cgr-sas展示了这些标记。

::: figure fig:cgr-sas {fig=s16-cgr-sas width=0.83}
SAS的数据：$AB = DE$（一个刻度），$AC = DF$（两个刻度），以及在$A$和$D$处的夹角相等。公理指出，这两个三角形全等，因此也相等：$BC = EF$、$\angle B = \angle E$和$\angle C = \angle F$。
:::

## 为何是公理？

欧几里得证明了边角边全等定理。他的证明是《几何原本》第一卷的第四命题，将一个三角形$ABC$放在另一个三角形$DEF$上，使$A$与$D$重合，且$AB$与$DE$在同一直线上，然后指出其余部分必然吻合@heath1908。这种方法称为“叠加”。它移动一个三角形，并假设三角形在移动过程中保持其边长和角度不变。欧几里得的五条公设中没有说明这样的移动存在，第一章的四个公理中也没有提及这一点。

事实上，公理1到公理4无法证明SAS。下面的说明给出一个满足公理1到公理4但SAS不成立的世界。因此我们必须在公理列表中加入SAS，或一个关于移动的公理。从希尔伯特@hilbert1902以来，大多数现代体系选择采用SAS或其部分内容。

::: remark rem:cgr-taxicab
在坐标平面上，测量从$(x_1, y_1)$到$(x_2, y_2)$的出租车距离为$|x_1 - x_2| + |y_1 - y_2|$，即沿街道网格行驶的距离。保持直线和通常的角度度量。可以验证公理1至公理4仍然成立。现在取$A = (0, 0)$、$B = (2, 0)$、$C = (0, 2)$和$D = (0, 0)$、$E = (1, 1)$、$F = (-1, 1)$。在出租车距离下，$AB = 2 = DE$和$AC = 2 = DF$相等，且在$A$和$D$处的角度均为直角。但$BC = 2 + 2 = 4$，而$EF = 2 + 0 = 2$。因此SAS在这个世界中不成立。
:::

## SAS 的首次应用

公理是证明的工具。这里用它进行第一个证明，格式如@def:prf-two-column所示。请看@fig:cgr-bisect。

::: figure fig:cgr-bisect {fig=s16-cgr-bisect width=0.45}
线段$AB$和$CD$有相同的中点$M$。三角形$AMC$和$BMD$由SAS准则全等。
:::

::: example ex:cgr-bisect
两条线段$AB$和$CD$相交于点$M$，该点是两条线段的中点，如图@fig:cgr-bisect所示。我们证明$AC = BD$。

首先我们选择配对。在$M$处相等的两边，$AM$与$BM$配对，$CM$与$DM$配对。因此$A \to B$、$M \to M$和$C \to D$，我们比较$\triangle AMC$与$\triangle BMD$。

| 命题 | 原因 |
| --- | --- |
| 1. $AM = BM$ | $M$是$AB$的中点 |
| 2. $\angle AMC = \angle BMD$ | 对顶角相等，@thm:prf-vertical-angles |
| 3. $CM = DM$ | $M$是$CD$的中点 |
| 4. $\triangle AMC \cong \triangle BMD$ | 由SAS，@def:cgr-axiom-sas，结合1、2、3 |
| 5. $AC = BD$ | 第4步的全等三角形的对应部分 |

相同的全等关系也直接得出$\angle MAC = \angle MBD$和$\angle MCA = \angle MDB$。
:::

看第2行。角$\angle AMC$位于第1行和第3行中的边$AM$和$CM$之间，所以它是夹角，符合SAS的要求。使用SAS之前，要检查这个角是否夹在两条边之间，并且就在这两条边相交的顶点处。@sec:cgr-using展示了不满足这一条件时可能出现的问题。

::: check chk:cgr-sas
1. 在三角形$PQR$中，哪一角位于边$PQ$和边$QR$之间？
2. 在三角形$ABC$和$XYZ$中，已知$AB = XY$、$BC = YZ$和$\angle B = \angle Y$。SAS能否判定全等？如果能，请按字母顺序写出全等关系。
3. 在同样的两个三角形中，已知$AB = XY$、$BC = YZ$和$\angle A = \angle X$。SAS能否判定全等？
:::
