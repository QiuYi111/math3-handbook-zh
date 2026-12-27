---
title: 友谊定理
---

我们现在回到引言中的聚会。一个至少有两个顶点的图，其中任意两个不同的顶点恰好有一个共同邻居，称为**友谊图**。

::: definition def:srg-windmill (风车图)
对于$m \ge 1$，**风车图**有$m$个叶片，由$m$个共用中心顶点的三角形组成，除此之外没有其他公共顶点。它共有$2m + 1$个顶点。
:::

::: lean def:srg-windmill
:::

每个风车图都是友谊图（@fig:srg-windmill）。同一叶片上的两个顶点，以该叶片的第三个顶点为公共邻居。不同叶片上的两个顶点，以中心为公共邻居。中心与顶点$x$，以$x$所在叶片的另一个顶点为公共邻居。

::: figure fig:srg-windmill {fig=d3-srg-windmill width=0.8}
(a) 有 4 个叶片的风车图。不同叶片上的顶点$x$和$y$只有一个公共邻居，就是中心$w$。(b) 同一个图删去$w$后的样子：其余 8 个顶点构成一个完美匹配。
:::

::: theorem thm:srg-friendship (友谊定理) {lean="none: proved only in the Archive of Mathlib as `Theorems100.friendship_theorem`, which math3-lean does not import; a copy is long"}
每一个有限的友谊图都是风车图。
:::

证明分为两个步骤。第一步是计数论证，第二步使用特征值。

::: proposition prop:srg-friendship-regular (没有中心点的友谊图) {lean="none: proved only in the Archive of Mathlib, which math3-lean does not import; a copy is long"}
设$G$为一个有限的友谊图。则：

1. $G$没有4环；
2. 两个不相邻的顶点具有相同的度数；
3. 如果没有任何一个顶点与其余所有顶点相邻，则$G$是正则图。
:::

::: proof
1. 一个4环的两个对角顶点会有两个共同邻居。
2. 设$u$和$v$不相邻。对$x \in N(u)$，有$x \ne v$，所以$x$和$v$恰有一个公共邻居$\phi(x)$，且$\phi(x) \in N(v)$（@fig:srg-friendship-proof）。于是$\phi(x) \ne u$，因为$u \notin N(v)$。若对$x \ne x'$有$\phi(x) = \phi(x') = y$，则$u$和$y$有两个公共邻居$x$和$x'$，矛盾。所以$\phi$把$N(u)$一一映射到$N(v)$，且$\deg u \le \deg v$。由对称性可知度数相等。
3. 由性质2，补图$\bar G$的每条边两端度数相等。假设$\bar G$不连通，有一个连通分量$X$和其余部分$Y$。在$G$中，$X$的每个顶点都与$Y$的每个顶点相邻。若两边都至少有两个顶点，则$G$含有一个4圈。所以一边只有一个顶点，且它与其余所有顶点相邻。因此，若不存在这样的顶点，则$\bar G$连通，且$G$是正则图。
:::

::: figure fig:srg-friendship-proof {fig=d3-srg-friendship-proof width=0.6}
证明@prop:srg-friendship-regular中的映射$\phi$。顶点$u$和$v$不相邻。$u$的每个邻点$x$都映射到$x$和$v$的公共邻点$\phi(x)$，该点位于其下方。$u$的两个具有相同像的邻点将与$u$构成一个4圈。
:::

::: proof (@thm:srg-friendship的证明)
假设首先有一个顶点$w$与其余所有顶点相邻。令$x \ne w$。顶点$x$和$w$恰好有一个公共邻居，且除$w$外的每一个顶点都是$w$的邻居。因此，顶点$x$除了$w$之外恰好有一个邻居。于是图$G - w$是一个完美匹配，而$G$是一个以$w$为中心的风车图。

现在假设没有任何顶点与其余所有顶点相邻。由@prop:srg-friendship-regular，$G$是$k$-正则图，其中$k$。由于$n \ge 3$，$K_n$中有一个顶点与其余所有顶点相邻，而$K_2$不是友谊图，所以$G$不是完全图。任意两个顶点恰有一个公共邻居，所以$G$是强正则图，参数为$(n, k, 1, 1)$，并且连通。由@eq:srg-relation得$k(k - 2) = n - k - 1$，所以$n = k^2 - k + 1$。对$k \le 2$，这给出$n \le 3$。顶点数不超过3的友谊图只有$K_3$，它有一个顶点与其余所有顶点相邻。所以$k \ge 3$。

这里$a - c = 0$，且$\Delta = 4(k - 1)$。这些参数与会议图的参数不同，会议图满足$a = c - 1$。所以由@thm:srg-integrality，$m = \sqrt{k - 1}$是整数，且$r = m$，$s = -m$。由@eq:srg-multiplicities，$g - f = 2k/(2m) = (m^2 + 1)/m$。这是一个整数，所以$m$整除$m^2 + 1$，从而整除1。因此$m = 1$且$k = 2$，与$k \ge 3$矛盾。所以这种情况不会发生。
:::

`examples/D3/srg`中的函数`Friendship`检验友谊性质。测试用它在所有至多有7个顶点的带标号图上运行，其中有122个通过。其中一个只有一个顶点，因为它没有顶点对，所以通过。其余的是$1 + 15 + 105$个带标号的风车图。5个顶点的风车图有15种标号方式：中心有5种选择，其余4个顶点有3种匹配方式。同样，7个顶点的风车图有$7 \cdot 15 = 105$种。

该定理要求图是有限的。存在无限友谊图不是风车图（@exr:srg-infinite-friendship）。证明的第二步要按重数计算特征值，这要求图是有限的。

::: check chk:srg-friendship
1. 验证2叶风车图的10对顶点中，每一对都恰有一个公共邻居。
2. 一个友谊图有 9 个顶点。它有多少条边？
3. 哪一步证明对图$C_4$不成立，以及为何$C_4$不是友谊图？
:::
