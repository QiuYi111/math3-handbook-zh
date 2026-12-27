---
title: 按比例分割线段
---

一张地图显示了从镇$A = (2, 1)$到镇$B = (11, 7)$的笔直道路。一个休息站位于从$A$到$B$路程的三分之一处。它在何处？在第一章中，我们用向量（@prop:midpoint-vector）找到了线段的中点。同样的方法可以找到线段上的任意一点。

## 直线上的点

设$P$为直线$AB$上的一个点。由@prop:collinear-points知，存在数$t$，使得$\overrightarrow{AP} = t\,\overrightarrow{AB}$。用位置向量表示，$\mathbf{p} - \mathbf{a} = t(\mathbf{b} - \mathbf{a})$，因此
$$ \mathbf{p} = \mathbf{a} + t(\mathbf{b} - \mathbf{a}) = (1 - t)\,\mathbf{a} + t\,\mathbf{b}. $$ {#eq:coord-point-on-line}

::: proposition prop:coord-segment (线段上的点)
设$A \ne B$为位置向量分别为$\mathbf{a}$和$\mathbf{b}$的点。直线$AB$上的点的位置向量为$(1 - t)\mathbf{a} + t\mathbf{b}$，对应每一个数$t$。点位于线段$AB$上当且仅当$0 \le t \le 1$，此时$AP = t \cdot AB$。
:::

::: proof
第一句是@eq:coord-point-on-line，正反两个方向都成立。第二句：当$t \ge 0$时，$\overrightarrow{AP} = t\overrightarrow{AB}$从$A$指向$B$，并且由@eq:length-of-multiple可知$AP = |t| \cdot AB$。因此，当且仅当$t \ge 0$且$t \cdot AB \le AB$时，$P$位于$A$与$B$之间，即$0 \le t \le 1$。
:::

::: lean prop:coord-segment
:::

数字$t$就像时钟。在$t = 0$时，点位于$A$；在$t = 1$时，它位于$B$；在$t = \tfrac{1}{2}$时，它位于中点。对于$t > 1$，点已越过$B$；对于$t < 0$，它位于$A$（@fig:coord-tline）的另一侧。第四章利用这一思想来描述整条直线。

::: figure fig:coord-tline {fig=s23-coord-tline width=0.75}
直线$AB$上的点为$(1 - t)\mathbf{a} + t\mathbf{b}$，其中$t = -\tfrac{1}{2}, 0, \tfrac{1}{2}, 1, \tfrac{3}{2}$。线段$AB$上的点满足$0 \le t \le 1$。
:::

对于开头的休息站，$t = \tfrac{1}{3}$，因此
$$ \mathbf{p} = \tfrac{2}{3}(2, 1) + \tfrac{1}{3}(11, 7) = \left(\tfrac{4 + 11}{3}, \ \tfrac{2 + 7}{3}\right) = (5, 3). $$

## 分点公式

当$AP : PB = m : n$时，称点$P$把线段$AB$按比$m : n$[分割线段]{.idx}，其中$m$和$n$为正数。此时，$AP$占整条线段的分数为$\frac{m}{m + n}$。

::: theorem thm:coord-section (分点公式)
设$P$把线段$AB$按比$m : n$分割。则
$$ \mathbf{p} = \frac{n\,\mathbf{a} + m\,\mathbf{b}}{m + n}. $$ {#eq:coord-section}
:::

::: proof
由于$AP : PB = m : n$和$AP + PB = AB$，我们得到$AP = \frac{m}{m + n} AB$。所以@prop:coord-segment给出$t = \frac{m}{m + n}$和$1 - t = \frac{n}{m + n}$，将它们代入$(1 - t)\mathbf{a} + t\mathbf{b}$。
:::

::: lean thm:coord-section
:::

看@eq:coord-section中的权重。点$\mathbf{a}$获得权重$n$，属于远端部分$PB$。因此，点$P$更靠近较大权重的一端。@fig:coord-ratio展示了情况$m : n = 2 : 1$。

::: figure fig:coord-ratio {fig=s23-coord-ratio width=0.7}
点$P$位于$AP : PB = 2 : 1$处，对应$A = (1, 1)$和$B = (7, 4)$。线段被分成三等份，$P$位于第二份的末端：$\mathbf{p} = \tfrac{1}{3}\mathbf{a} + \tfrac{2}{3}\mathbf{b} = (5, 3)$。
:::

::: pitfall pit:coord-ratio-order (权重互换位置)
对于$AP : PB = 2 : 1$，点位于$\frac{1}{3}\mathbf{a} + \frac{2}{3}\mathbf{b}$，靠近$B$。公式$\frac{2\mathbf{a} + \mathbf{b}}{3}$给出一个靠近$A$的点，具有$AP : PB = 1 : 2$。用长度进行检验：这里$AP$是较长部分，因此$P$必须远离$A$，而靠近$B$。
:::

## 坐标中的质心

第一章中，@thm:medians-meet表明三角形的三条中线交于点$G$，且
$$ \mathbf{g} = \tfrac{1}{3}(\mathbf{a} + \mathbf{b} + \mathbf{c}). $$
在坐标中，[重心]{.idx}是三个顶点逐坐标取平均。

::: example ex:coord-centroid
设$A = (0, 0)$，$B = (6, 1)$，$C = (3, 5)$。则$G = \left(\frac{0 + 6 + 3}{3}, \frac{0 + 1 + 5}{3}\right) = (3, 2)$。

用一条中线检验。线段$BC$的中点是$M = (4.5, 3)$。中线$AM$上满足$AG : GM = 2 : 1$的点，由@eq:coord-section得
$$ \tfrac{1}{3}(0, 0) + \tfrac{2}{3}(4.5, 3) = (3, 2). $$
@fig:coord-centroid展示了三条中线。
:::

::: figure fig:coord-centroid {fig=s23-coord-centroid width=0.6}
具有$A = (0, 0)$、$B = (6, 1)$和$C = (3, 5)$的三角形，其三条中线以及重心$G = (3, 2)$，即顶点的平均值。
:::

::: example ex:coord-diagonals
用坐标证明：平行四边形的两条对角线互相平分。

设$ABCD$为一个平行四边形。则$\overrightarrow{AB} = \overrightarrow{DC}$，所以$\mathbf{b} - \mathbf{a} = \mathbf{c} - \mathbf{d}$，且$\mathbf{a} + \mathbf{c} = \mathbf{b} + \mathbf{d}$。两边同除以2：得$\tfrac{1}{2}(\mathbf{a} + \mathbf{c}) = \tfrac{1}{2}(\mathbf{b} + \mathbf{d})$。左边是$AC$的中点，右边是$BD$的中点。因此两条对角线有相同的中点。
:::

@ex:coord-diagonals的证明从未使用坐标数值。它适用于位置向量，对每一个平行四边形都成立。这通常是这样的模式：将事实写成位置向量的方程，进行计算，然后将结果解读为几何事实。

::: check chk:coord-dividing
1. 求从$(-2, 5)$到$(4, -1)$的线段的中点。
2. 求线段从$A = (0, 3)$到$B = (8, -1)$上满足$AP : PB = 3 : 1$的点$P$。
3. 求顶点为$(1, 2)$、$(5, -1)$和$(-3, 8)$的三角形的重心。
4. 对于哪个$t$，点$(1 - t)\mathbf{a} + t\mathbf{b}$是$AB$的中点？
:::
