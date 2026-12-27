---
title: 点与位置向量
---

一个点有位置，而向量没有位置（@pit:vector-has-no-place）。不过，原点$O$让它们可以配对。每个点$A$恰好有一个向量将它从$O$移到$A$，即向量$\overrightarrow{OA}$；每个向量也恰好把$O$移到一个点。

::: definition def:coord-position-vector (位置向量)
设$O$为原点。点$A$的**位置向量**是向量$\overrightarrow{OA}$。我们用该点对应的小写粗体字母来命名它：$\mathbf{a} = \overrightarrow{OA}$、$\mathbf{b} = \overrightarrow{OB}$等。
:::

::: lean def:coord-position-vector
:::

下一个命题说明了点与向量为何具有相同的数对。

::: proposition prop:coord-position (位置向量的分量)
如果点$A$的坐标是$(a_1, a_2)$，那么它的位置向量是$\mathbf{a} = (a_1, a_2)$。
:::

::: proof
设点$A_1$为$x$轴上的点$(a_1, 0)$。从$O$到$A_1$是沿$x$轴移动了$a_1$个单位，因此$\overrightarrow{OA_1} = a_1\mathbf{e}_1$。从$A_1$到$A$是沿$y$轴方向移动了$a_2$个单位，因此$\overrightarrow{A_1A} = a_2\mathbf{e}_2$。由三角形法则，$\mathbf{a} = \overrightarrow{OA_1} + \overrightarrow{A_1A} = a_1\mathbf{e}_1 + a_2\mathbf{e}_2$。
:::

::: lean prop:coord-position
:::

现在我们可以找出任意两点之间的向量。

::: theorem thm:coord-arrow (头减尾)
设点$A$和$B$的位置向量分别为$\mathbf{a}$和$\mathbf{b}$。则
$$ \overrightarrow{AB} = \mathbf{b} - \mathbf{a}. $$ {#eq:coord-arrow}
在坐标中：如果$A = (a_1, a_2)$和$B = (b_1, b_2)$，则$\overrightarrow{AB} = (b_1 - a_1, b_2 - a_2)$。
:::

::: proof
由三角形法则，$\overrightarrow{OA} + \overrightarrow{AB} = \overrightarrow{OB}$，即$\mathbf{a} + \overrightarrow{AB} = \mathbf{b}$。将$-\mathbf{a}$加到等式两边。坐标形式由@prop:coord-position和@prop:coord-rules得出。
:::

::: lean thm:coord-arrow
:::

这就是“终点减起点”的规则，也称“头减尾”。它与第一章中的@eq:difference是同一个规则，其中$O$是公共点。@fig:coord-position画出了它。

::: figure fig:coord-position {fig=s23-coord-position width=0.6}
点$A = (1, 3)$和$B = (5, 4)$及其位置向量$\mathbf{a}$和$\mathbf{b}$。从$A$指向$B$的箭头是$\mathbf{b} - \mathbf{a} = (4, 1)$，因为$\mathbf{a} + (\mathbf{b} - \mathbf{a}) = \mathbf{b}$。
:::

::: example ex:coord-fourth-vertex
点$A = (1, 1)$、$B = (5, 2)$和$C = (6, 5)$是平行四边形$ABCD$的三个顶点。求$D$。

在平行四边形$ABCD$中，边$AB$和边$DC$相等且方向相同，因此$\overrightarrow{DC} = \overrightarrow{AB}$。由@eq:coord-arrow，得$\mathbf{c} - \mathbf{d} = \mathbf{b} - \mathbf{a}$，所以
$$ \mathbf{d} = \mathbf{a} + \mathbf{c} - \mathbf{b} = (1 + 6 - 5, \ 1 + 5 - 2) = (2, 4). $$
验证：$\overrightarrow{AD} = (1, 3)$和$\overrightarrow{BC} = (1, 3)$，这正是平行四边形所需的条件。
:::

## 一个点和一个数值相同的向量

这对$(3, 1)$可以表示坐标为3和1的点。它也可以表示向量$3\mathbf{e}_1 + \mathbf{e}_2$。这些是不同的对象。向量$(3, 1)$在平面内的每个点都有一条箭头，其中仅有一条箭头从$O$出发，指向点$(3, 1)$（@fig:coord-same-vector）。

::: figure fig:coord-same-vector {fig=s23-coord-same-vector width=0.65}
一个向量的四个箭头 $(3, 1)$。只有从 $O$ 出发的箭头终点在点 $(3, 1)$；它是该点的位置向量。从 $(1, 2)$ 出发的箭头终点在 $(4, 3)$。
:::

::: pitfall pit:coord-point-or-vector (点和一个向量可以有相同的坐标数。)
向量$(3, 1)$并不“位于”点$(3, 1)$处。如果$A = (1, 2)$且$\overrightarrow{AB} = (3, 1)$，那么$B$是点$(4, 3)$，不是点$(3, 1)$。要从一个点得到向量，应使用位置向量。要求箭头的终点，就把它的向量加到起点的位置向量上：$\mathbf{b} = \mathbf{a} + \overrightarrow{AB}$。
:::

因此，我们可以把一个向量加到一个点上，办法是把它加到该点的位置向量上；也可以把两个点相减，办法是用@eq:coord-arrow。两个点相加没有意义：结果取决于我们把$O$放在哪里。两个位置向量之和$\mathbf{a} + \mathbf{b}$是一个向量，但移动原点时，它所对应的点也会移动。

::: pitfall pit:coord-head-tail (头减尾的顺序)
$\overrightarrow{AB} = \mathbf{b} - \mathbf{a}$，即终点减起点。按顺序$\mathbf{a} - \mathbf{b}$得到$\overrightarrow{BA}$，即反向向量。用一个小图验证：从$A = (0, 0)$到$B = (2, 0)$的向量必须指向右方，$(2, 0) - (0, 0) = (2, 0)$确实如此。
:::

## 分量形式下的平行向量

第一章中，当一个向量是另一个向量的倍数时，这两个向量是平行的（@def:parallel-vectors）。在使用分量时，有一个无需猜测倍数的检验方法。

::: proposition prop:coord-parallel (平行向量的检验方法)
设$\mathbf{u} = (u_1, u_2)$和$\mathbf{v} = (v_1, v_2)$是不等于$\mathbf{0}$的向量，那么$\mathbf{u}$和$\mathbf{v}$平行当且仅当
$$ u_1 v_2 - u_2 v_1 = 0. $$ {#eq:coord-parallel}
:::

::: proof
如果$\mathbf{v} = t\mathbf{u}$，那么$v_1 = t u_1$和$v_2 = t u_2$，所以$u_1 v_2 - u_2 v_1 = t u_1 u_2 - t u_2 u_1 = 0$。

现在令 $u_1 v_2 = u_2 v_1$。由于 $\mathbf{u} \ne \mathbf{0}$，$u_1$ 和 $u_2$ 中有一个不为 0。设 $u_1 \ne 0$，并令 $t = v_1 / u_1$。则 $v_1 = t u_1$，且 $v_2 = u_2 v_1 / u_1 = t u_2$。所以 $\mathbf{v} = t\mathbf{u}$。情形 $u_2 \ne 0$ 与各分量角色互换相同。
:::

::: lean prop:coord-parallel
:::

数字$u_1 v_2 - u_2 v_1$在A1线性代数中重新出现，作为两个向量的行列式。@exr:coord-area表明它表示一个面积。

::: example ex:coord-collinear
点$A = (-1, 2)$、$B = (2, 3)$和$C = (8, 5)$共线吗？

根据第一章@prop:collinear-points，我们检验$\overrightarrow{AB}$与$\overrightarrow{AC}$是否平行。我们有$\overrightarrow{AB} = (3, 1)$和$\overrightarrow{AC} = (9, 3)$，且$3 \cdot 3 - 1 \cdot 9 = 0$。所以这些点共线。事实上$\overrightarrow{AC} = 3\overrightarrow{AB}$。
:::

::: check chk:coord-position
1. 求$\overrightarrow{PQ}$，其中$P = (2, -1)$，$Q = (-3, 4)$。
2. $(2, 5)$的箭头从$(1, -1)$开始。它结束于何处？
3. $(4, -6)$和$(-6, 9)$平行吗？
:::
