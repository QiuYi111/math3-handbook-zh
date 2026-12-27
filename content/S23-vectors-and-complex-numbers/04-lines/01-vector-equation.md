---
title: 一个点和一个方向
---

12:00时，@fig:line-opening的船位于点$A$，分量为1和1。每过10分钟，它移动向量$\mathbf{d}$，其分量为2和1。走两步后，它位于$A$加$2\mathbf{d}$处；走两步半后，即12:25时，它位于$A$加$2.5\,\mathbf{d}$处。中午以前，它位于$A$加$\mathbf{d}$的负倍数处。所有实数步数对应的这些位置，构成一条直线。本节就这样描述直线：用一个点和一个方向。

## 直线的向量方程

如同第2章所述，我们固定一个点$O$，即原点；点$P$的位置向量为$\mathbf{p} = \overrightarrow{OP}$。我们用点的小粗体字母表示位置向量：$\mathbf{a}$表示$A$，$\mathbf{b}$表示$B$。正文中，我们将分量为2和1的向量写作$(2, 1)$，与第2章相同。

::: definition def:line-vector-equation (直线的向量方程)
设点$A$的位置向量为$\mathbf{a}$，向量$\mathbf{d}$为非零向量。过点$A$且沿方向$\mathbf{d}$的直线，是位置向量满足以下条件的点的集合：
$$ \mathbf{r} = \mathbf{a} + t\mathbf{d}, \qquad t \text{ a real number}. $$ {#eq:line-vector}
这是一个直线的向量方程。向量 $\mathbf{d}$是这条直线的**方向向量**，数字 $t$是直线的[参数]{.idx sub="of a line"}。
:::

::: lean def:line-vector-equation
:::

这个集合在几何意义上是一条直线。设$B$为点$\overrightarrow{AB} = \mathbf{d}$。由@prop:collinear-points可知，点$P$位于直线$AB$上当且仅当$\overrightarrow{AP} = t\mathbf{d}$对某个数$t$成立。由@eq:difference可知，$\overrightarrow{AP} = \mathbf{p} - \mathbf{a}$。因此，点$P$位于直线$AB$上当且仅当$\mathbf{p} = \mathbf{a} + t\mathbf{d}$。直线上的每一个点都对应唯一的$t$值，因为@prop:collinear-points中的数是唯一的。

@fig:line-vector-form分三步构建直线。先给出一个点和一个方向。每个$t$的值对应一个点，所有值共同构成整条[直线]{.idx sub="向量方程"}。

::: figure fig:line-vector-form {fig=s23-line-vector-form width=0.95}
经过点$A$、方向为$\mathbf{d}$的直线。(a) 一个点$A$和一个方向向量$\mathbf{d}$。(b) 当取值为$t = 2$时，得到位置向量为$\mathbf{a} + 2\mathbf{d}$的点。(c) $t$取遍所有实数，就得到直线上的所有点。
:::

写出$\mathbf{a} = (a_1, a_2)$、$\mathbf{d} = (d_1, d_2)$和$\mathbf{r} = (x, y)$的分量。然后@eq:line-vector说明$(x, y) = (a_1 + t d_1, \; a_2 + t d_2)$，这是两个数值方程：
$$ x = a_1 + t d_1, \qquad y = a_2 + t d_2. $$ {#eq:line-parametric}
这些都是直线的**参数方程**。每一个$t$的值对应直线上的一个点$(x, y)$。

::: example ex:line-ship
用$t$表示12:00之后每10分钟的步数。此时船位于$\mathbf{r} = (1, 1) + t(2, 1)$，其参数方程为$x = 1 + 2t$和$y = 1 + t$。12:25时，$t = 2.5$，船位于$(6, 3.5)$。

船是否经过点$(13, 6)$？由$x = 13$得$1 + 2t = 13$，所以$t = 6$。然后$y = 1 + 6 = 7$，不是$6$。因此点$(13, 6)$不在船的路径上。

求路径的通常方程，消去$t$。第二个方程得$t = y - 1$，代入第一个方程，得$x = 1 + 2(y - 1)$，所以$x - 2y = -1$，即$y = \tfrac{1}{2}x + \tfrac{1}{2}$。斜率$\tfrac{1}{2}$等于$d_2 / d_1$。
:::

@ex:line-ship的最后一步对每条满足$d_1 \ne 0$的直线都适用：其斜率为$d_2 / d_1$。反过来，直线$y = mx + k$经过点$(0, k)$，沿方向$(1, m)$，因此其向量方程为$\mathbf{r} = (0, k) + t(1, m)$。竖直线，如$x = 3$，没有形如$y = mx + k$的方程，但它有向量方程$\mathbf{r} = (3, 0) + t(0, 1)$，写起来毫无困难。这正是向量形式的一个优点。

## 过两点的直线

两个不同的点确定一条直线。从一个点指向另一个点的向量是方向向量。

::: proposition prop:line-two-points (过两点的直线)
设$A$和$B$为两个不同的点，其位置向量分别为$\mathbf{a}$和$\mathbf{b}$。直线$AB$的向量方程为
$$ \mathbf{r} = \mathbf{a} + t(\mathbf{b} - \mathbf{a}). $$ {#eq:line-two-points}
值$t = 0$对应$A$，值$t = 1$对应$B$，值$0 \le t \le 1$对应线段$AB$上的点。值$t = \tfrac{1}{2}$对应$AB$的中点。
:::

::: proof
由@eq:difference，$\mathbf{b} - \mathbf{a} = \overrightarrow{AB}$，这并非$\mathbf{0}$，因为$A \ne B$。所以@eq:line-two-points是经过$A$且沿$\overrightarrow{AB}$的直线，即直线$AB$。对于$t = 0$，我们得到$\mathbf{a}$，对于$t = 1$，我们得到$\mathbf{a} + \mathbf{b} - \mathbf{a} = \mathbf{b}$。对于直线上的点$P$，有$\overrightarrow{AP} = t\overrightarrow{AB}$。当$0 \le t \le 1$时，该箭头从$A$指向$B$，长度为$t \cdot AB \le AB$，因此$P$位于线段$AB$上。反之，线段上的每个点都距离$A$向$B$方向的距离为$t \cdot AB$，对应某个在0到1之间的$t$。对于$t = \tfrac{1}{2}$，我们得到$\mathbf{a} + \tfrac{1}{2}(\mathbf{b} - \mathbf{a}) = \tfrac{1}{2}(\mathbf{a} + \mathbf{b})$，这是由@prop:midpoint-vector得出的中点。
:::

::: lean prop:line-two-points
:::

@fig:line-two-points标出了一些参数的取值。$t$的值大于1时，得到的点位于$B$之外，负值时则位于$A$的另一侧。由于$\mathbf{a} + t(\mathbf{b} - \mathbf{a}) = (1 - t)\mathbf{a} + t\mathbf{b}$，你也可以将这条直线写作$\mathbf{r} = (1 - t)\mathbf{a} + t\mathbf{b}$。

::: figure fig:line-two-points {fig=s23-line-two-points width=0.6}
过$A = (2, 1.5)$和$B = (5, 3.5)$的直线为$\mathbf{r} = \mathbf{a} + t(\mathbf{b} - \mathbf{a})$。加粗的线段$AB$对应$0 \le t \le 1$，它的中点$M$对应$t = \tfrac{1}{2}$。
:::

## 一条直线，多个方程

一条直线包含许多点和许多方向向量，因此它有多个向量方程。下一个命题说明两个向量方程何时描述同一条直线。

::: proposition prop:line-same-line (一条直线的两个方程)
方程$\mathbf{r} = \mathbf{a} + t\mathbf{d}$和$\mathbf{r} = \mathbf{b} + s\mathbf{e}$描述同一条直线，当且仅当$\mathbf{e}$与$\mathbf{d}$平行，且点$B$在第一条直线上。
:::

::: proof
假设这两条直线是同一条。那么点$B$在这条直线上，位置向量为$\mathbf{b} + \mathbf{e}$的点也在这条直线上。所以$\mathbf{b} = \mathbf{a} + t_0\mathbf{d}$，$\mathbf{b} + \mathbf{e} = \mathbf{a} + t_1\mathbf{d}$，其中$t_0$和$t_1$是两个数。两式相减，得$\mathbf{e} = (t_1 - t_0)\mathbf{d}$。由于$\mathbf{e} \ne \mathbf{0}$，这两个向量平行。

反之，假设$\mathbf{e} = k\mathbf{d}$，其中$k \ne 0$，且$\mathbf{b} = \mathbf{a} + t_0\mathbf{d}$。第二条直线上的每个点都有$\mathbf{b} + s\mathbf{e} = \mathbf{a} + (t_0 + sk)\mathbf{d}$，所以它在第一条直线上。第一条直线上的点$\mathbf{a} + t\mathbf{d}$都可写成$\mathbf{b} + s\mathbf{e}$，其中$s = (t - t_0)/k$，所以它在第二条直线上。
:::

::: lean prop:line-same-line
:::

::: pitfall pit:line-many-equations (一条直线有多个向量方程)
方程$\mathbf{r} = (0, 1) + t(2, 1)$和$\mathbf{r} = (4, 3) + s(-4, -2)$看起来不同，但它们描述的是同一条直线（@fig:line-same-line）。这里$(-4, -2) = -2(2, 1)$，且$(4, 3) = (0, 1) + 2(2, 1)$。不要通过比较两个方程中的数字来判断；应使用@prop:line-same-line。参数也不同：$s = 1$给出的点是$(0, 1)$，该点在第一个方程中对应$t = 0$。
:::

::: figure fig:line-same-line {fig=s23-line-same-line width=0.95}
同一条直线的两个向量方程。(a) 过$A$且方向为$\mathbf{d}$，标出$t = -1, 0, 1, 2, 3$。(b) 过$B$且方向为$\mathbf{e} = -2\mathbf{d}$，标出$s = -\tfrac{1}{2}, 0, \tfrac{1}{2}, 1$。满足$s = 1$的点是$A$。
:::

::: pitfall pit:line-parameter-not-distance (该参数不是距离)
参数$t$数的是$\mathbf{d}$的步数，不是长度单位。点$\mathbf{a} + t\mathbf{d}$到点$A$的距离是$|t| \, \lVert \mathbf{d} \rVert$。在@ex:line-ship中，$\lVert \mathbf{d} \rVert = \sqrt{2^2 + 1^2} = \sqrt{5}$。所以从12:00到12:30，船行驶了$3\sqrt{5} \approx 6.7$公里，不是3公里。如果你想让$t$表示长度，就用长度为1的方向向量，即单位向量。
:::

::: check chk:vector-equation
1. 写出经过$(1, -2)$且方向为$(3, 5)$的直线的向量方程。满足$t = -1$的是哪个点？
2. 写出经过$(0, 4)$和$(2, 0)$的直线的参数方程。当$t$取什么值时，得到点$(1, 2)$？
3. $\mathbf{r} = (1, 1) + t(1, -1)$和$\mathbf{r} = (3, -1) + s(-2, 2)$描述的是同一条直线吗？
4. @ex:line-ship中的船从12:00到12:20走了多远？
:::
