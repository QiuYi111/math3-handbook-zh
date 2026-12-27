---
title: 分量
---

在平面上建立一个坐标系：一个原点$O$，一条$x$轴和一条与之垂直的$y$轴，并且两条轴上的单位长度相同。现在有两个向量具有特殊地位。设$\mathbf{e}_1$为将每个点沿$x$轴方向移动一个单位的向量。设$\mathbf{e}_2$为将每个点沿$y$轴方向移动一个单位的向量。这两个向量的长度都是1，且不平行。

由第1章的@thm:two-directions，平面中的每个向量$\mathbf{v}$都可以用$\mathbf{e}_1$和$\mathbf{e}_2$唯一地表示为组合：
$$ \mathbf{v} = a\,\mathbf{e}_1 + b\,\mathbf{e}_2. $$ {#eq:coord-split}
这两个数$a$和$b$确定了向量，向量也确定了这两个数。

::: definition def:coord-components (分量)
设 $\mathbf{v} = a\,\mathbf{e}_1 + b\,\mathbf{e}_2$。数 $a$ 和 $b$ 是 $\mathbf{v}$ 的 **分量**：$a$ 是第一个分量，$b$ 是第二个分量。我们写作
$$ \mathbf{v} = \begin{bmatrix} a \\ b \end{bmatrix}. $$
:::

::: lean def:coord-components
:::

这样写出的向量是一列两个数。在一行文字里，竖列太占地方，所以我们还写作$\mathbf{v} = (a, b)$。两种写法表示同一个向量。竖列形式是 A1 Linear Algebra 使用的形式，也是进行长计算时使用的形式。

在网格上读取箭头的组成部分时，需数出步数。从箭头起点到终点：第一个分量是向右的步数，第二个分量是向上的步数。向左或向下走一步算作$-1$。在@fig:coord-components中，向量$\mathbf{v}$向右走4步、向上走3步，因此$\mathbf{v} = 4\mathbf{e}_1 + 3\mathbf{e}_2 = (4, 3)$。

::: figure fig:coord-components {fig=s23-coord-components width=0.9}
分量的三步。 (a) 向量 $\mathbf{v}$ 以及两个单位向量 $\mathbf{e}_1$ 和 $\mathbf{e}_2$。 (b) 四个 $\mathbf{e}_1$ 首尾相接组成 $4\mathbf{e}_1$。 (c) 然后三个 $\mathbf{e}_2$ 组成 $3\mathbf{e}_2$，并且 $4\mathbf{e}_1 + 3\mathbf{e}_2 = \mathbf{v}$。
:::

特别地，$\mathbf{e}_1 = (1, 0)$，$\mathbf{e}_2 = (0, 1)$，零向量是$\mathbf{0} = (0, 0)$。

::: remark rem:coord-ij
许多学校教科书和物理书用$\mathbf{i}$和$\mathbf{j}$表示$\mathbf{e}_1$和$\mathbf{e}_2$。从第6章起，本书用字母$i$表示平方为$-1$的数。名称$\mathbf{e}_1$和$\mathbf{e}_2$也很好用：在空间中有第三个向量$\mathbf{e}_3$，在A1线性代数中，我们需要多少个都可以。
:::

## 相等向量

因为分解@eq:coord-split是唯一的，所以一个向量只有一对分量。这给出了一个不用图的相等向量检验方法。

::: proposition prop:coord-equal (相等向量具有相等的分量。)
设 $\mathbf{u} = (u_1, u_2)$ 和 $\mathbf{v} = (v_1, v_2)$。则 $\mathbf{u} = \mathbf{v}$ 当且仅当 $u_1 = v_1$ 且 $u_2 = v_2$。
:::

::: proof
如果分量相等，则$\mathbf{u} = u_1\mathbf{e}_1 + u_2\mathbf{e}_2 = v_1\mathbf{e}_1 + v_2\mathbf{e}_2 = \mathbf{v}$。如果$\mathbf{u} = \mathbf{v}$，则$u_1\mathbf{e}_1 + u_2\mathbf{e}_2$和$v_1\mathbf{e}_1 + v_2\mathbf{e}_2$是同一个向量的两个分解。由@thm:two-directions中的唯一性，得$u_1 = v_1$和$u_2 = v_2$。
:::

::: lean prop:coord-equal
:::

平面上的一个向量方程等同于两个数值方程。这就是向量节省工作的原因：一个向量方程承载了两个数值方程。

## 用分量表示和与数乘

开头的机器人把订单逐个分量相加。下面的命题说明这总是正确的。

::: proposition prop:coord-rules (分量的法则)
设$\mathbf{u} = (u_1, u_2)$和$\mathbf{v} = (v_1, v_2)$，设$t$为一个数。则
$$ \begin{bmatrix} u_1 \\ u_2 \end{bmatrix} + \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} u_1 + v_1 \\ u_2 + v_2 \end{bmatrix}, \qquad t\begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} t v_1 \\ t v_2 \end{bmatrix}. $$ {#eq:coord-rules}
:::

::: proof
我们使用第一章的加法法则和倍数法则（@thm:addition-rules和@prop:multiple-rules）。它们让我们可以改变项的顺序并合并同类项：
$$ \mathbf{u} + \mathbf{v} = (u_1\mathbf{e}_1 + u_2\mathbf{e}_2) + (v_1\mathbf{e}_1 + v_2\mathbf{e}_2) = (u_1 + v_1)\mathbf{e}_1 + (u_2 + v_2)\mathbf{e}_2. $$
$\mathbf{u} + \mathbf{v}$的组成部分是$u_1 + v_1$和$u_2 + v_2$。同样地，$t\mathbf{v} = t(v_1\mathbf{e}_1 + v_2\mathbf{e}_2) = (t v_1)\mathbf{e}_1 + (t v_2)\mathbf{e}_2$也是如此。
:::

::: lean prop:coord-rules
:::

@fig:coord-sum在网格上展示了第一条法则。$\mathbf{u}$和$\mathbf{v}$向右的步数相加等于$\mathbf{u} + \mathbf{v}$向右的步数，向上的步数也同样相加。

::: figure fig:coord-sum {fig=s23-coord-sum width=0.6}
网格上的和 $(4, 1) + (1, 3) = (5, 4)$。向右的步数相加，$4 + 1 = 5$，向上的步数相加，$1 + 3 = 4$。
:::

由这两个法则可得反向向量和差向量：$-\mathbf{v} = (-1)\mathbf{v} = (-v_1, -v_2)$和$\mathbf{u} - \mathbf{v} = (u_1 - v_1, u_2 - v_2)$。

::: example ex:coord-combination
设 $\mathbf{u} = (2, -1)$ 和 $\mathbf{v} = (-3, 4)$。则
$$ 2\mathbf{u} - 3\mathbf{v} = \begin{bmatrix} 4 \\ -2 \end{bmatrix} - \begin{bmatrix} -9 \\ 12 \end{bmatrix} = \begin{bmatrix} 13 \\ -14 \end{bmatrix}. $$
把向量写成列的形式，并保留括号里的符号。这类加法中的大多数错误都是符号错误。
:::

## 用另外两个向量表示一个向量

在第1章中，@thm:two-directions说两个不平行的向量可以表示平面中的每个向量。它没有说明如何求出这些数。有了分量，我们通过解两个方程来求它们。

::: example ex:coord-decompose
将$\mathbf{w} = (7, 0)$表示为$\mathbf{u} = (1, 2)$和$\mathbf{v} = (3, -1)$的组合。

我们寻找数 $a$ 和 $b$，使 $a\mathbf{u} + b\mathbf{v} = \mathbf{w}$。由 @prop:coord-rules 和 @prop:coord-equal，这个向量方程就是方程组
$$ a + 3b = 7, \qquad 2a - b = 0. $$
第二个方程得到$b = 2a$。然后第一个方程得到$a + 6a = 7$，所以$a = 1$和$b = 2$。验证：$(1, 2) + 2(3, -1) = (1 + 6, 2 - 2) = (7, 0)$。@fig:coord-decompose以网格上的路径表示结果。
:::

::: figure fig:coord-decompose {fig=s23-coord-decompose width=0.6}
向量$\mathbf{w} = (7, 0)$表示为$\mathbf{u} + 2\mathbf{v}$，包含$\mathbf{u} = (1, 2)$和$\mathbf{v} = (3, -1)$：一个箭头为$\mathbf{u}$，接着两个箭头为$\mathbf{v}$，首尾相连。
:::

@ex:coord-decompose中的方程组是二元一次方程组。在A1线性代数中，同样的问题涉及更多向量和更多分量，就会引出消元法。

::: pitfall pit:coord-order (分量的顺序)
向量$(4, 3)$不是向量$(3, 4)$。第一个分量总是与$\mathbf{e}_1$对应，沿$x$轴；第二个分量与$\mathbf{e}_2$对应。读箭头的步骤顺序为：先左右，再上下。
:::

::: check chk:coord-components
1. 从网格点$(1, 5)$到网格点$(4, 2)$，读出箭头的分量。
2. 设 $\mathbf{u} = (3, -2)$ 和 $\mathbf{v} = (-1, 5)$。计算 $\mathbf{u} + 2\mathbf{v}$ 和 $3\mathbf{u} - \mathbf{v}$。
3. 求 $x$ 和 $y$，使 $(x + 1, 4) = (3, 2y)$。
:::
