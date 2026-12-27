---
title: 三条轴
---

看房间的一个角落，两面墙与地面相交。从这个角落出发有三条边：两条在地面上，一条向上延伸。房间中的每一个点都可通过沿这三条边移动来到达：沿第一条边移动若干米，沿第二条边移动若干米，再向上移动若干米。因此，三个数值可以确定空间中的一个点，就像两个数值可以确定平面上的一个点一样。

## 点与方框

选取一点$O$，即原点，以及三条通过$O$且两两垂直的直线。这些分别是$x$轴、$y$轴和$z$轴。在每条轴上标出一个单位长度和一个正方向。设$\mathbf{e}_1$、$\mathbf{e}_2$和$\mathbf{e}_3$为沿三条轴正方向、长度为1的向量。许多书籍用$\mathbf{i}$、$\mathbf{j}$和$\mathbf{k}$表示它们；我们仍用字母$i$表示第六章中的复数。

三条轴可以以两种方式排列，它们是彼此的镜像（@fig:space-axes）。

::: definition def:right-handed-system (右手坐标系)
满足以下条件时，三条轴构成**右手系**：从$\mathbf{e}_3$的末端看，把$\mathbf{e}_1$转到$\mathbf{e}_2$的四分之一圈是逆时针方向。
:::

::: lean def:right-handed-system
:::

用手也有一个规则：把右手的手指从$\mathbf{e}_1$弯向$\mathbf{e}_2$。在右手系中，大拇指指向$\mathbf{e}_3$。本书始终采用右手系，$z$轴向上，$x$轴指向读者，如@fig:space-axes(a)所示。

::: figure fig:space-axes {fig=s23-space-axes width=0.75}
（a）右手系：从上方看，从$\mathbf{e}_1$转到$\mathbf{e}_2$是逆时针方向。（b）左手系：把名称$x$和$y$对调，转向为顺时针方向。
:::

一个点$P$的坐标是$(x, y, z)$，当我们从$O$出发，沿$\mathbf{e}_1$方向移动$x$单位，再沿$\mathbf{e}_2$方向移动$y$单位，最后沿$\mathbf{e}_3$方向移动$z$单位时得到该点。因此，它的位置向量是
$$ \mathbf{p} = \overrightarrow{OP} = x\mathbf{e}_1 + y\mathbf{e}_2 + z\mathbf{e}_3 = \begin{bmatrix} x \\ y \\ z \end{bmatrix}. $$ {#eq:space-components}
这三个数是$\mathbf{p}$的分量。在文中我们写作$(x, y, z)$，如同在平面中一样。

::: example ex:space-point-box
要到达$P = (3, 4, 2)$，先沿$x$轴走3个单位，再平行于$y$轴走4个单位，然后向上走2个单位（@fig:space-box）。三次移动分别是$3\mathbf{e}_1$、$4\mathbf{e}_2$和$2\mathbf{e}_3$，它们的和是$\mathbf{p}$。以$O$和$P$为相对顶点、棱沿坐标轴的长方体，三条棱长分别为3、4和2。画出这个长方体，就能看出$P$在哪里；而平面上单独一个点做不到这一点。{.idx sub="through a point"}
:::

::: figure fig:space-box {fig=s23-space-box width=0.95}
点$P = (3, 4, 2)$分三步到达。（a）沿$x$轴走3个单位。（b）再平行于$y$轴走4个单位。（c）再向上走2个单位；以$O$和$P$为相对顶点的长方体显示了这三个数。
:::

满足$z = 0$的点，即以$xy$平面为底的坐标盒子的底面（@fig:space-box）。同样，满足$x = 0$的点构成$yz$平面，满足$y = 0$的点构成$xz$平面。坐标为负的点位于相应平面的另一侧。

和与倍数按分量运算，如同在平面中：$(1, 2, 3) + (4, 0, -1) = (5, 2, 2)$和$3(1, 2, 3) = (3, 6, 9)$。第二章的证明只需增加一条第三行即可适用。从$A$到$B$的向量仍然是$\overrightarrow{AB} = \mathbf{b} - \mathbf{a}$。

## 空间中的长度

::: theorem thm:space-length (空间中的长度)
向量$\mathbf{v} = (x, y, z)$的长度是
$$ \lVert \mathbf{v} \rVert = \sqrt{x^2 + y^2 + z^2}. $$ {#eq:space-length}
点$A = (a_1, a_2, a_3)$与点$B = (b_1, b_2, b_3)$之间的距离是$\sqrt{(b_1 - a_1)^2 + (b_2 - a_2)^2 + (b_3 - a_3)^2}$。
:::

::: proof
计划：我们两次使用勾股定理，一次在地板上，一次在竖立的墙上（@fig:space-diagonal）。

设$P = (x, y, z)$，因此$\overrightarrow{OP} = \mathbf{v}$，再设$Q = (x, y, 0)$是位于$P$正下方或正上方的地面上的点。在$xy$平面中，由第二章的长度公式得$OQ^2 = x^2 + y^2$。线段$QP$平行于$z$轴，长度为$|z|$。它垂直于地面，因此也垂直于$OQ$，三角形$OQP$在$Q$处为直角。由勾股定理得$OP^2 = OQ^2 + QP^2 = x^2 + y^2 + z^2$。对于距离，将这一结果用于$\overrightarrow{AB} = \mathbf{b} - \mathbf{a}$。
:::

::: lean thm:space-length
:::

上方的框中给出了该定理的表述，这是证明助手 Lean 在本书库中的写法。你无需依靠它继续阅读。

::: figure fig:space-diagonal {fig=s23-space-diagonal width=0.85}
两次使用勾股定理，用于$P = (3, 4, 2)$。(a) 在地面上，$OQ = \sqrt{3^2 + 4^2} = 5$。(b) 三角形$OQP$竖立起来，直角在$Q$处，所以$OP = \sqrt{5^2 + 2^2} = \sqrt{29}$。
:::

::: example ex:space-string
把原点放在房间的一个角上，房间对应@fig:space-opening，$x$轴沿进深方向长 3 米，$y$轴沿宽度方向长 6 米，$z$轴向上高 2 米。绳子从$P = (3, 0, 0)$连到$Q = (0, 6, 2)$。于是$\overrightarrow{PQ} = (-3, 6, 2)$，由@thm:space-length得绳子长$\sqrt{9 + 36 + 4} = \sqrt{49} = 7$米。
:::

::: pitfall pit:space-left-handed (不要交换两个坐标轴)
如果你把$x$轴和$y$轴的位置对调来画，就会得到一个左手系，如@fig:space-axes(b) 所示。在这两个坐标系中，长度和点积的结果都相同。但 A1 Linear Algebra 中的叉积只有在右手系中才符合右手规则。计算之前，请先用右手检查你的画图。
:::

::: check chk:three-axes
1. 描述以$O$和$(2, 5, 1)$为相对顶点的长方体。它的哪个顶点在$y$轴上？
2. 求$(2, -3, 6)$的长度，以及$(1, 0, 2)$与$(3, 4, 6)$之间的距离。
3. 这个坐标系中，$x$轴向上，$y$轴指向读者，$z$轴向右，它是右手系吗？
:::
