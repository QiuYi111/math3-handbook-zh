---
title: 角度与量角器
---

在S7中，你用直尺量角器以度为单位测量角，刻度从0到180。第四个公理使量角器成为几何学的一条规则，正如公理2使直尺成为一条规则一样。首先我们定义一个角。

::: definition def:prf-angle (角及其内部)
设$A$、$O$和$B$为三个不共线的点。角$\angle AOB$是由两条射线$OA$和$OB$构成的图形。点$O$是其顶点，这两条射线是它的边。若$D$与$B$在直线$OA$的同侧，且与$A$在直线$OB$的同侧，则点$D$在$\angle AOB$的内部。
:::

本书中的角始终小于平角：它的两边不在同一条直线上。内部是两臂之间的区域，如@fig:prf-angle(a)所示。我们用$\angle AOB$既表示角，也表示其度数，例如$\angle AOB = 62^\circ$。

::: figure fig:prf-angle {fig=s16-prf-angle width=0.95}
（a）$\angle AOB$的内部已涂色；$D$在其中，所以$\angle AOD + \angle DOB = \angle AOB$。（b）射线$OA$和$OB$互为反向射线，所以$\angle AOC$和$\angle COB$构成一个邻补角，且$x + y = 180^\circ$。
:::

::: definition def:prf-axiom-protractor (公理4：量角器)
(a) 每个角$\angle AOB$对应一个介于 0 到 180 之间的数，表示它的度数。

（b）设$OA$是直线$\ell$上的一条射线，并选定$\ell$的一侧。对于每个满足$0 < x < 180$的数$x$，恰有一条射线$OB$，使$B$在所选定的一侧，且$\angle AOB = x^\circ$。

如果$D$在$\angle AOB$的内部，则$\angle AOD + \angle DOB = \angle AOB$。

（d）若$OA$和$OB$是反向射线，且$C$不在直线$AB$上，则$\angle AOC + \angle COB = 180^\circ$。
:::

第（b）部分是量角器本身：将量角器沿$OA$放置，在直线的一侧，刻度上的每一个数字对应一条射线。第（c）部分是角的加法。第（d）部分是直线上的两个角之和等于$180^\circ$；我们给这一组角起一个名字。

::: definition def:prf-linear-pair (邻补角)
若$OA$和$OB$是反向射线，且$C$不在直线$AB$上，则两个角$\angle AOC$和$\angle COB$构成一个**邻补角**。
:::

由公理4(d)，一个邻补角的两个角之和为$180^\circ$。如同S7所述，$90^\circ$的角是直角；两条直线相交且其中一个交角是直角，则它们互相垂直。下一个定义是为@sec:prf-first-theorems的第一个定理做准备。

::: definition def:prf-vertical (对顶角)
设两条直线相交于点$O$。若一个角的两条边分别是另一个角的两条边的反向延长线，则$O$处的这两个角叫做*对顶角*。
:::

在@fig:prf-vertical（下一节）中，角1的边$OA$与角3的边$OB$互为反向延长线，$OC$与$OD$也互为反向延长线，所以角1和角3是对顶角。这是S12第一章用过的名称。许多书称它们为竖直角。

::: example ex:prf-linear-pair-algebra (由邻补角列出的方程)
角$\angle AOC = (3x + 10)^\circ$和角$\angle COB = (2x - 5)^\circ$构成邻补角。求这两个角。

由公理4(d)，$(3x + 10) + (2x - 5) = 180$，所以$5x + 5 = 180$，进而$x = 35$。这两个角是$3 \cdot 35 + 10 = 115^\circ$和$2 \cdot 35 - 5 = 65^\circ$。检验：$115 + 65 = 180$。
:::

::: example ex:prf-angle-addition (角的和)
在@fig:prf-angle(a)中，$\angle AOB = 62^\circ$，且点$D$在$\angle AOD = 30^\circ$的内部。由公理4(c)，$\angle DOB = 62^\circ - 30^\circ = 32^\circ$。如果已知的是$\angle AOD = 70^\circ$，那么点$D$不可能在$\angle AOB$的内部：由公理4(c)，角$\angle DOB$将是$62^\circ - 70^\circ < 0$，而公理4(a)不允许这样。
:::

::: check chk:prf-angles
1. 当$O$位于$A$和$B$之间时，由射线$OA$和$OB$组成的图形在本书中算角吗？
2. 邻补角中的一个角是$47^\circ$。求另一个角。
3. 点$D$在$\angle AOB$的内部，且$\angle AOD = 2\angle DOB$，$\angle AOB = 81^\circ$。求$\angle DOB$。
4. 两条直线相交于点$O$。它们形成多少对对顶角？
:::
