---
title: 理想 $(x^2, xy)$
---

设$k$为一个域，$I = (x^2, xy)$属于$k[x, y]$。两个生成元都是$x$的倍数，且$x^2 \in I$，所以$\operatorname{rad}(I) = (x)$，而$V(I)$是直线$x = 0$。但$I \neq (x)$：$I$中每个元素的每一项次数都至少为$2$，所以$x \notin I$。@ex:prsp-embedded留下了未解决的问题。对这条直线之外，$I$满足什么？

## 两块

答案是两个理想的交集：
$$ (x^2, xy) = (x) \cap (x^2, y) . $$ {#eq:pdec-opening}
两个生成元都位于$(x)$和$(x^2, y)$中，因此得到一个包含关系。对于另一个包含关系，设$f \in (x) \cap (x^2, y)$，并写出$f = xg$。当我们将$y = 0$代入时，$(x^2, y)$中的每一个元素都变成$x^2$的倍数。所以$x \, g(x, 0)$是$x^2$的倍数，且$g(x, 0)$是$x$的倍数。于是$g \in (x, y)$，且$f = xg \in (x^2, xy)$。

第一部分$(x)$是素理想：它是直线的理想。第二部分$(x^2, y)$是初级理想，其根理想为$(x, y)$，由A4得@def:noeth-primary。其商环$k[x, y]/(x^2, y) \cong k[x]/(x^2)$具有基$1, x$。多项式$f$属于$(x^2, y)$当且仅当$f(0, 0) = 0$且$\partial f / \partial x (0, 0) = 0$。因此，第二部分是原点处的一个点，它记住了沿$x$轴方向的一阶导数。

合起来看，@eq:pdec-opening说明$f \in I$当且仅当$f$在直线$x = 0$上恒为零，并且它横穿直线的导数在原点为零。这个额外的点作为集合并不改变直线，只是增加了一个一阶条件。几何学家称之为*嵌入点*（@fig:pdec-opening）。

## 另一种分解方式

这些部分并不唯一。对于每一个$a \in k$，
$$ (x^2, xy) = (x) \cap (x^2, y + ax) . $$ {#eq:pdec-opening-a}
为此，令$y' = y + ax$。则$k[x, y] = k[x, y']$，且$xy' = xy + ax^2$，所以$(x^2, xy') = (x^2, xy)$。对@eq:pdec-opening的论证中，用$y'$代替$y$，可得@eq:pdec-opening-a。理想$(x^2, y + ax)$再叺度是准素的，其根为$(x, y)$。现在这个加粗点记住了沿方向$(1, -a)$的导数，也就是沿直线$y + ax = 0$（@fig:pdec-two-decompositions）。

每个不与直线重合的方向都行，且只有这些方向行。直线自身的方向$(0, 1)$给出$(x, y^2)$，而$(x) \cap (x, y^2) = (x)$失去了这个条件。A4，@exr:noeth-two-decompositions又给出一个选择，$(x) \cap (x, y)^2$，其中该点同时记住两个导数。

::: figure fig:pdec-two-decompositions {fig=a7-pdec-two-decompositions width=0.95}
$(x^2, xy)$的两种分解。左图$(x) \cap (x^2, y)$：原点处的加粗点指向$x$轴方向。右图$(x) \cap (x^2, y + x)$：它指向直线$y = -x$的方向。直线$x = 0$在两者中相同。
:::

## 什么保持不变

A4，@thm:noeth-lasker-noether证明了诺特环的每个真理想都是有限个准素理想的交。我们的例子说明这种分解能告诉我们什么，不能告诉我们什么。在以上每个分解中：

1. 有两部分，其根分别为$(x)$和$(x, y)$；
2. 根为$(x)$的部分就是$(x)$本身；
3. 根为$(x, y)$的部分在不同分解之间会变化。

本章证明前两个性质的一般形式（对诺特环理想的极小分解），并解释第三个性质。@sec:pdec-first-uniqueness固定了根，@sec:pdec-associated在$A/I$中找到它们。@sec:pdec-embedded表明极小素理想处的分量是唯一的，其余分量则未必。

::: check chk:pdec-opening
1. 证明 $x^2 y^5 \in (x) \cap (x^2, y)$，并将其写成 $(x^2, xy)$。
2. 证明 $x \notin (x) \cap (x^2, y + 3x)$。
3. $(x^2, xy) = (x) \cap (x^2, y^2)$？
:::
