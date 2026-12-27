---
title: 直线与平面
---

一艘船从点 $\mathbf{p} = (1, 3)$ 出发，每小时移动 $\mathbf{d} = (2, -1)$。经过 $t$ 小时后，它位于 $\mathbf{p} + t\mathbf{d} = (1 + 2t, 3 - t)$。当 $t$ 为负时，我们看到它在出发前的位置。@fig:line-parametric 标出了 $t = -1, 0, 1, 2, 3$ 时的位置；它们都在一条直线上。

::: figure fig:line-parametric {fig=a1-line-parametric width=0.7}
过 $\mathbf{p} = (1, 3)$、方向为 $\mathbf{d} = (2, -1)$ 的直线。图中的点是 $t = -1, 0, 1, 2, 3$ 时的点 $\mathbf{p} + t\mathbf{d}$。这条直线也是方程 $x + 2y = 7$ 的解集。
:::

::: definition def:line (直线)
设$\mathbf{p}$和$\mathbf{d}$是$\mathbb{R}^n$中的向量，且$\mathbf{d} \neq \mathbf{0}$。过$\mathbf{p}$、方向为$\mathbf{d}$的**直线**是集合
$$ \{\, \mathbf{p} + t\mathbf{d} : t \in \mathbb{R} \,\} . $$
公式$\mathbf{x} = \mathbf{p} + t\mathbf{d}$是直线的[参数方程]{.idx}，参数为$t$。
:::

过原点、方向为 $\mathbf{d}$ 的直线是 $\operatorname{span}(\mathbf{d})$，如 @sec:linear-combinations 所示。其他每条直线都是把过原点的直线平移 $\mathbf{p}$ 得到的。一条直线有很多参数方程：直线上任意一点都可以作为 $\mathbf{p}$，$\mathbf{d}$ 的任意非零倍数都可以作为方向。

船所在直线的中学写法是一个方程。点 $(x, y) = (1 + 2t, 3 - t)$ 对每个 $t$ 都满足 $x + 2y = 1 + 2t + 6 - 2t = 7$。把左边看作点积：$x + 2y = (1, 2) \cdot (x, y)$。向量 $(1, 2)$ 与方向 $(2, -1)$ 正交，因为 $2 - 2 = 0$。所以这个方程说明，这条直线是所有满足 $(1, 2) \cdot \mathbf{x} = 7$ 的点 $\mathbf{x}$ 组成的集合。

## 平面的法式方程

在空间中，这样的一个方程表示一个平面。想象一张桌子和一支垂直立在桌面上的铅笔。桌面上任意一个箭头都与铅笔垂直。因此，点$\mathbf{x}$在通过$\mathbf{p}$的平面上，当且仅当$\mathbf{n} \cdot (\mathbf{x} - \mathbf{p}) = 0$，其中$\mathbf{n}$是铅笔的方向。这就是方程$\mathbf{n} \cdot \mathbf{x} = c$，其中数值$c = \mathbf{n} \cdot \mathbf{p}$。

::: definition def:plane (平面)
设$\mathbf{n}$是$\mathbb{R}^3$中的一个向量，且满足$\mathbf{n} \neq \mathbf{0}$，设$c$为一个实数。方程$\mathbf{n} \cdot \mathbf{x} = c$所表示的**平面**是集合
$$ \{\, \mathbf{x} \in \mathbb{R}^3 : \mathbf{n} \cdot \mathbf{x} = c \,\} . $$
向量$\mathbf{n}$是平面的**法向量**，而$\mathbf{n} \cdot \mathbf{x} = c$是平面的[法方程]{.idx}。
:::

在坐标下，当$\mathbf{n} = (a, b, d)$时，方程变为$ax + by + dz = c$。平面内的两个点$\mathbf{x}$和$\mathbf{y}$满足$\mathbf{n} \cdot (\mathbf{x} - \mathbf{y}) = c - c = 0$：连接平面内任意两点的向量都与$\mathbf{n}$垂直。

::: example ex:plane-three-points (过三点的平面)
求过$P = (3, 0, 0)$、$Q = (0, 2, 0)$和$R = (0, 0, 1)$的平面。箭头$Q - P = (-3, 2, 0)$和$R - P = (-3, 0, 1)$位于该平面内，因此法向量$\mathbf{n} = (a, b, d)$必须满足
$$ -3a + 2b = 0, \qquad -3a + d = 0 . $$
选择$a = 2$；然后选择$b = 3$和$d = 6$，所以$\mathbf{n} = (2, 3, 6)$。数字$c$是$\mathbf{n} \cdot P = 6$。平面是$2x + 3y + 6z = 6$，画在@fig:plane-normal中。检查：$Q$得到$6$，$R$得到$6$。
:::

::: figure fig:plane-normal {fig=a1-plane-normal width=0.65}
过点$P = (3, 0, 0)$、$Q = (0, 2, 0)$和$R = (0, 0, 1)$的平面$2x + 3y + 6z = 6$，其法向量为$\mathbf{n} = (2, 3, 6)$。该法向量与从$P$指向$Q$的箭头以及从$P$指向$R$的箭头均垂直。
:::

平面也有参数形式。在@ex:plane-three-points中，平面上的每个点都可写成$P + s(Q - P) + t(R - P)$，其中$s$和$t$是实数。一般地，过$\mathbf{p}$、方向为$\mathbf{a}$和$\mathbf{b}$（两者互不为倍数）的平面，是点集$\mathbf{p} + s\mathbf{a} + t\mathbf{b}$。要从参数形式得到点法式，需要一个同时与$\mathbf{a}$和$\mathbf{b}$都正交的向量；@sec:cross-product给出了它的公式。

在$\mathbb{R}^3$中，包含$x$$y$$z$的一个方程描述了一个平面，即使某个字母缺失。$\mathbb{R}^3$中的方程$x + 2y = 7$是法向量为$(1, 2, 0)$的平面：它垂直立于@fig:line-parametric的直线之上，$z$可以取任意值。

## 点到平面的距离

点$\mathbf{q} = (1, 1, 1)$到平面$2x + 3y + 6z = 6$的距离是多少？平面上的最近点是从$\mathbf{q}$向平面所作垂线的垂足，因此我们从$\mathbf{q}$沿法向量走，直到到达平面。在@fig:point-plane-distance中，距离也等于$\mathbf{q} - \mathbf{p}$在法向量上的投影长度，其中$\mathbf{p}$是平面上的点。

::: proposition prop:point-plane-distance (点到平面的距离)
设$H$为$\mathbb{R}^3$中的平面$\mathbf{n} \cdot \mathbf{x} = c$，且满足$\mathbf{n} \neq \mathbf{0}$，设$\mathbf{q}$为$\mathbb{R}^3$中的一个向量。定义
$$ \mathbf{f} = \mathbf{q} - \frac{\mathbf{n} \cdot \mathbf{q} - c}{\lVert \mathbf{n} \rVert^2} \, \mathbf{n} . $$
然后 $\mathbf{f}$ 在 $H$ 内，对于 $H$ 中的每一个点 $\mathbf{x}$，
$$ \lVert \mathbf{q} - \mathbf{x} \rVert \geq \lVert \mathbf{q} - \mathbf{f} \rVert = \frac{|\mathbf{n} \cdot \mathbf{q} - c|}{\lVert \mathbf{n} \rVert} . $$
:::

::: proof
取$s = (\mathbf{n} \cdot \mathbf{q} - c) / \lVert \mathbf{n} \rVert^2$，使得$\mathbf{f} = \mathbf{q} - s\mathbf{n}$。于是$\mathbf{n} \cdot \mathbf{f} = \mathbf{n} \cdot \mathbf{q} - s\, \mathbf{n} \cdot \mathbf{n} = \mathbf{n} \cdot \mathbf{q} - (\mathbf{n} \cdot \mathbf{q} - c) = c$，所以$\mathbf{f}$在$H$中。设$\mathbf{x}$在$H$中。则$\mathbf{n} \cdot (\mathbf{f} - \mathbf{x}) = c - c = 0$，所以$\mathbf{q} - \mathbf{f} = s\mathbf{n}$垂直于$\mathbf{f} - \mathbf{x}$。由@prop:pythagoras可知：
$$ \lVert \mathbf{q} - \mathbf{x} \rVert^2 = \lVert \mathbf{q} - \mathbf{f} \rVert^2 + \lVert \mathbf{f} - \mathbf{x} \rVert^2 \geq \lVert \mathbf{q} - \mathbf{f} \rVert^2 . $$
最后，$\lVert \mathbf{q} - \mathbf{f} \rVert = |s| \, \lVert \mathbf{n} \rVert = |\mathbf{n} \cdot \mathbf{q} - c| / \lVert \mathbf{n} \rVert$除以@prop:length-rules。
:::

数字$|\mathbf{n} \cdot \mathbf{q} - c| / \lVert \mathbf{n} \rVert$是点到平面的[距离]{.idx}，而$\mathbf{f}$是[垂足]{.idx}。证明表明：$\mathbf{f}$是唯一的最近点；不等式仅在$\mathbf{f} - \mathbf{x} = \mathbf{0}$时取等号。

::: example ex:point-plane-distance (一段距离)
对于$\mathbf{q} = (1, 1, 1)$和平面$2x + 3y + 6z = 6$：$\mathbf{n} \cdot \mathbf{q} = 11$和$\lVert \mathbf{n} \rVert = \sqrt{4 + 9 + 36} = 7$，因此距离为$|11 - 6| / 7 = \tfrac57$。垂足是
$$ \mathbf{f} = (1, 1, 1) - \tfrac{5}{49}(2, 3, 6) = \left( \tfrac{39}{49}, \tfrac{34}{49}, \tfrac{19}{49} \right) , $$
事实上$2 \cdot 39 + 3 \cdot 34 + 6 \cdot 19 = 294 = 6 \cdot 49$。原点到同一平面的距离是$|0 - 6| / 7 = \tfrac67$。
:::

::: figure fig:point-plane-distance {fig=a1-point-plane-distance width=0.65}
从$\mathbf{q} = (1, 1, 1)$到平面$2x + 3y + 6z = 6$的距离是$\tfrac57$。从$\mathbf{q}$到垂足的线段平行于$\mathbf{n}$。它等于$\mathbf{q} - \mathbf{p}$在$\mathbf{n}$上的投影长度，其中$\mathbf{p} = P$是平面上的点。
:::

::: lean prop:point-plane-distance
:::

::: pitfall
法方程中的数值不是平面内一点的坐标。平面$2x + 3y + 6z = 6$不包含$(2, 3, 6)$：这个向量给出$4 + 9 + 36 = 49$。系数给出了一个方向，即法向量。
:::

::: pitfall
不要忘记除以$\lVert \mathbf{n} \rVert$。当你将方程乘以2时，数值$|\mathbf{n} \cdot \mathbf{q} - c|$会发生变化，但距离不会改变。
:::

::: check chk:lines-and-planes
1. 求过$(1, 0, 2)$和$(3, 1, 0)$的直线的一个参数方程。
2. 点$(1, 1, 1)$在平面$x - 2y + z = 0$上吗？给出该平面的一个法向量。
3. 求原点到平面$x + 2y + 2z = 9$的距离。
:::
