---
title: 把箭头拉长
---

一辆车以每小时50公里的速度向东行驶。一小时内，它完成一次移动$\mathbf{v}$，向东行驶50公里。两小时内，它完成一次移动$\mathbf{v} + \mathbf{v}$，向东行驶100公里：方向相同，长度是原来的两倍。我们写成$2\mathbf{v}$。半小时内，它完成一次向东行驶25公里的移动，我们写成$\tfrac{1}{2}\mathbf{v}$。一辆以每小时50公里的速度向西行驶的车，在一小时内完成移动$-\mathbf{v}$，两小时内完成移动$-2\mathbf{v}$。一个数乘以一个向量会拉长箭头，负数还会使其方向反转。

## 向量的倍数

::: definition def:multiple-of-vector (向量的倍数)
设 $\mathbf{v}$ 是一个向量，$t$ 是一个实数。若 $t = 0$ 或 $\mathbf{v} = \mathbf{0}$，则 $t\mathbf{v} = \mathbf{0}$。否则，$t\mathbf{v}$ 是长度为 $|t| \, \lVert \mathbf{v} \rVert$ 的向量：当 $t > 0$ 时，它与 $\mathbf{v}$ 方向相同；当 $t < 0$ 时，方向相反。
:::

::: lean def:multiple-of-vector
:::

这时，实数称为**标量**，因为它改变箭头的伸缩大小。向量 $t\mathbf{v}$ 是向量 $\mathbf{v}$ 的标量倍数。@fig:multiples 展示了一个向量的一些倍数。根据定义，长度满足
$$ \lVert t\mathbf{v} \rVert = |t| \, \lVert \mathbf{v} \rVert, $$ {#eq:length-of-multiple}
此式在所有情况下成立，包括当$t = 0$或$\mathbf{v} = \mathbf{0}$时。

::: figure fig:multiples {fig=s23-multiples width=0.5}
一个向量的倍数$\mathbf{v}$，均从虚线上的一点出发绘制。正标量保持$\mathbf{v}$的方向，负标量使其反向，长度乘以$|t|$。
:::

两个倍数与你已知的内容相连。倍数$2\mathbf{v}$是$\mathbf{v} + \mathbf{v}$：两个长度为$\mathbf{v}$的箭头首尾相接，位于同一直线上，指向相同方向，合起来长度是原来的两倍。倍数$(-1)\mathbf{v}$的长度是$\mathbf{v}$，但方向相反，因此它是@def:opposite-vector的反向向量$-\mathbf{v}$。

长度为 1 的 $\mathbf{v}$ 的倍数很有用：若 $\mathbf{v} \ne \mathbf{0}$，则 $\frac{1}{\lVert \mathbf{v} \rVert}\mathbf{v}$ 与 $\mathbf{v}$ 方向相同，长度为 $\frac{1}{\lVert \mathbf{v} \rVert} \lVert \mathbf{v} \rVert = 1$。长度为 1 的向量称为单位向量。单位向量只用来表示方向。

::: definition def:parallel-vectors (平行向量)
如果两个非零向量 $\mathbf{u}$ 和 $\mathbf{v}$ 满足：存在某个实数 $t$，使 $\mathbf{v} = t\mathbf{u}$，就称它们是**平行**的。
:::

::: lean def:parallel-vectors
:::

数 $t$ 不等于 $0$，因为 $\mathbf{v} \ne \mathbf{0}$，所以也有 $\mathbf{u} = \frac{1}{t}\mathbf{v}$。两个平行向量的箭头位于两条平行线上，或位于同一条直线上。我们不把零向量说成与任何向量平行；有些书说零向量与所有向量都平行。

## 倍数的运算法则

下面的法则让你可以像用数计算一样，用倍数来计算。

::: proposition prop:multiple-rules (倍数的运算法则)
设$\mathbf{u}$和$\mathbf{v}$为向量，设$s$和$t$为实数。则

(a) $(s + t)\mathbf{v} = s\mathbf{v} + t\mathbf{v}$;

(b) $s(t\mathbf{v}) = (st)\mathbf{v}$;

(c) $t(\mathbf{u} + \mathbf{v}) = t\mathbf{u} + t\mathbf{v}$;

（d）$1\mathbf{v} = \mathbf{v}$、$(-1)\mathbf{v} = -\mathbf{v}$和$0\mathbf{v} = \mathbf{0}$。
:::

::: proof
计划：在（a）和（b）中，所有向量都是$\mathbf{v}$的倍数，因此它们位于同一条直线上，而数轴将它们转化为数的和与积。对于（c），我们使用相似三角形。

第（d）部分根据定义和上面的说明成立。对于（a）和（b），设 $\mathbf{v} \ne \mathbf{0}$（若 $\mathbf{v} = \mathbf{0}$，则两边都是 $\mathbf{0}$）。从点 $O$ 画出 $\mathbf{v}$，在这条箭头所在的直线上画一条数轴，让 $O$ 在 $0$ 处，箭头终点在 $1$ 处，单位长度为 $\lVert \mathbf{v} \rVert$。根据定义，$t\mathbf{v}$ 把 $O$ 移到点 $t$，把直线上的每个点 $x$ 移到 $x + t$。于是 $s\mathbf{v} + t\mathbf{v}$ 先把 $O$ 移到 $s$，再移到 $s + t$，这与 $(s + t)\mathbf{v}$ 的作用相同。这就证明了（a）。在（b）中，$t\mathbf{v}$ 是从 $0$ 到 $t$ 的箭头；把它伸长 $s$ 倍，就得到从 $0$ 到 $st$ 的箭头，即 $(st)\mathbf{v}$。

对于（c），首先令$t > 0$。画出$\mathbf{u} = \overrightarrow{OA}$和$\mathbf{v} = \overrightarrow{AB}$，使得$\mathbf{u} + \mathbf{v} = \overrightarrow{OB}$。设$A'$和$B'$为满足$\overrightarrow{OA'} = t\mathbf{u}$和$\overrightarrow{OB'} = t\overrightarrow{OB}$的点。若$O$，则$A$和$B$不在同一直线上，三角形$OAB$和$OA'B'$在$O$处有相同的角，且在$O$处的边成$t$的比例。因此它们相似，$A'B'$平行于$AB$，方向相同，长度是$t$倍。这说明$\overrightarrow{A'B'} = t\mathbf{v}$，因而$t\mathbf{u} + t\mathbf{v} = \overrightarrow{OA'} + \overrightarrow{A'B'} = \overrightarrow{OB'} = t(\mathbf{u} + \mathbf{v})$。若$O$，则$A$、$B$共线，可在其上使用如（a）中的数轴：从$O$出发的$t$倍伸缩会使所有数值乘以$t$，且$t(a + b) = ta + tb$。对于$t = 0$，两边都是$\mathbf{0}$。对于$t < 0$，将$t = -r$写成$r > 0$。由（b）和（d）可知，对任一向量$\mathbf{w}$都有$t\mathbf{w} = -(r\mathbf{w})$，所以$t(\mathbf{u} + \mathbf{v}) = -(r\mathbf{u} + r\mathbf{v})$。向量$-(r\mathbf{u}) - (r\mathbf{v})$加上$r\mathbf{u} + r\mathbf{v}$得到$\mathbf{0}$，因此它是$-(r\mathbf{u} + r\mathbf{v})$的相反向量，且等于$t\mathbf{u} + t\mathbf{v}$。
:::

::: lean prop:multiple-rules
:::

有了这些法则和加法法则，你就可以像解未知数的方程那样，解含未知向量的方程。

::: example ex:solve-for-vector
求向量$\mathbf{x}$，满足$3(\mathbf{x} - \mathbf{u}) = \mathbf{x} + \mathbf{v}$。利用 (c) 展开左边：$3\mathbf{x} - 3\mathbf{u} = \mathbf{x} + \mathbf{v}$。两边加上$3\mathbf{u} - \mathbf{x}$：$2\mathbf{x} = 3\mathbf{u} + \mathbf{v}$。乘以$\tfrac{1}{2}$，并利用 (b)：$\mathbf{x} = \tfrac{3}{2}\mathbf{u} + \tfrac{1}{2}\mathbf{v}$。检验：$3(\tfrac{1}{2}\mathbf{u} + \tfrac{1}{2}\mathbf{v}) = \tfrac{3}{2}\mathbf{u} + \tfrac{3}{2}\mathbf{v}$，$\mathbf{x} + \mathbf{v} = \tfrac{3}{2}\mathbf{u} + \tfrac{3}{2}\mathbf{v}$也成立。
:::

## 同一直线上的点

倍数能描述直线上的点。@fig:collinear 说明了这一点：从 $A$ 出发沿直线 $AB$ 的箭头是 $\overrightarrow{AB}$ 的倍数；而从 $A$ 指向直线外一点的箭头不是。

::: proposition prop:collinear-points (直线上的点)
设$A$和$B$是不同的点。点$C$在直线$AB$上当且仅当$\overrightarrow{AC} = t\overrightarrow{AB}$对某个实数$t$成立。此时实数$t$是唯一的。
:::

::: proof
在直线 $AB$ 上画数轴，使 $A$ 对应 $0$，$B$ 对应 $1$；那么 $\overrightarrow{AB}$ 就是从 $0$ 到 $1$ 的箭头。如果 $C$ 在这条直线上，设它对应的数为 $t$。从 $0$ 到 $t$ 的箭头长为 $|t|$ 个单位，即 $|t| \, \lVert \overrightarrow{AB} \rVert$；当 $t > 0$ 时，它与 $\overrightarrow{AB}$ 方向相同，当 $t < 0$ 时方向相反。所以 $\overrightarrow{AC} = t\overrightarrow{AB}$。反过来，若 $\overrightarrow{AC} = t\overrightarrow{AB}$，则从 $A$ 出发的箭头 $t\overrightarrow{AB}$ 终点落在数轴上的点 $t$ 处，由 @prop:arrow-from-any-point 可知该终点就是 $C$。所以 $C$ 在直线上。数 $t$ 是唯一的，因为不同的数对应直线上不同的点。
:::

::: lean prop:collinear-points
:::

::: figure fig:collinear {fig=s23-collinear width=0.6}
直线 $AB$ 上的点：$\overrightarrow{AC} = 2.5\,\overrightarrow{AB}$ 和 $\overrightarrow{AD} = -\overrightarrow{AB}$。点 $P$ 不在直线上，$\overrightarrow{AP}$ 不是 $\overrightarrow{AB}$ 的倍数。
:::

数字$t$告诉你$C$的位置。对于$0 < t < 1$，点$C$在$A$和$B$之间；对于$t > 1$，它在$B$之外；对于$t < 0$，它在$A$的另一侧。

::: example ex:three-points-on-a-line
设 $\overrightarrow{AB} = \mathbf{u} + 2\mathbf{v}$ 和 $\overrightarrow{AC} = 3\mathbf{u} + 6\mathbf{v}$。根据倍数法则，$3\mathbf{u} + 6\mathbf{v} = 3(\mathbf{u} + 2\mathbf{v})$，所以 $\overrightarrow{AC} = 3\overrightarrow{AB}$，且 $A$ 与 $B$、$C$ 在同一条直线上。由于 $t = 3 > 1$，点 $B$ 在 $A$ 和 $C$ 之间。由 $\overrightarrow{BC} = \overrightarrow{AC} - \overrightarrow{AB} = 2\overrightarrow{AB}$ 得 $BC = 2AB$，所以 $B$ 把 $AC$ 按比例 $1 : 2$ 分成两段。
:::

::: pitfall pit:parallel-both-ways (平行也包括方向相反)
平行向量可以指向相反方向：$\mathbf{v}$ 和 $-3\mathbf{v}$ 平行。要检验两个向量是否平行，只需找一个数 $t$ 使 $\mathbf{v} = t\mathbf{u}$ 成立；$t$ 的正负号无关紧要。相等的向量一定平行，但平行向量只有在 $t = 1$ 时才相等。
:::

::: pitfall pit:length-of-multiple (负倍数的长度)
$t\mathbf{v}$的长度是$|t| \, \lVert \mathbf{v} \rVert$，不是$t \lVert \mathbf{v} \rVert$。如果$\lVert \mathbf{v} \rVert = 3$，则$\lVert -2\mathbf{v} \rVert = 6$，不是$-6$。长度永远不会为负；负号表示方向。
:::

::: check chk:stretching-arrows
1. 设 $\lVert \mathbf{v} \rVert = 2$。求 $\lVert -3\mathbf{v} \rVert$ 和 $\lVert \tfrac{1}{4}\mathbf{v} \rVert$。
2. $2\mathbf{u} - 6\mathbf{v}$ 和 $-\mathbf{u} + 3\mathbf{v}$ 平行吗（其中 $\mathbf{u}$ 与 $\mathbf{v}$ 不平行）？
3. 化简 $2(\mathbf{u} + 3\mathbf{v}) - 3(\mathbf{u} - \mathbf{v})$。
4. $\overrightarrow{AC} = -2\overrightarrow{AB}$.$C$在哪里？
:::
