---
title: 曼特尔定理
---

没有三角形的图仍可能有很多条边：完全二部图$K_{a,b}$甚至没有任何奇圈，它有$ab$条边。本节证明，不含三角形的图都比不上最好的$K_{a,b}$。

## 极值数

::: definition def:tur-extremal-number (极值数)
设$H$为一个图。图$G$是$H$-自由的，当且仅当$G$的任意子图都不与$H$同构。**极值数**$\operatorname{ex}(n, H)$是具有$n$个顶点的$H$-自由图的最大边数。具有$n$个顶点和$\operatorname{ex}(n, H)$条边的$H$-自由图是$H$的极值图。
:::

::: lean def:tur-extremal-number
:::

这里“子图”并不表示“导出子图”。一个图包含$C_4$，当且仅当它有四个顶点$a, b, c, d$，以及边$ab$、$bc$、$cd$、$da$，无论$ac$和$bd$是否也是边。每个有$n$个顶点的图最多有$\binom{n}{2}$条边，因此$\operatorname{ex}(n, H) \le \binom{n}{2}$，当且仅当$H$的顶点数超过$n$时取等号。

## 三个证明

::: theorem thm:tur-mantel (曼特尔定理)
一个有$n$个顶点且不含三角形的图最多有$\lfloor n^2/4 \rfloor$条边。唯一一个不含三角形且有$\lfloor n^2/4 \rfloor$条边的图是$K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$。所以$\operatorname{ex}(n, K_3) = \lfloor n^2/4 \rfloor$。
:::

::: lean thm:tur-mantel
:::

第一个证明考察一条边的两个端点。如果$uv$是不含三角形图的一条边，那么没有顶点同时与$u$和$v$相邻，如@fig:tur-mantel所示。因此，邻域$N(u)$和$N(v)$不相交，于是$\deg u + \deg v \le n$。

::: figure fig:tur-mantel {fig=d3-tur-mantel width=0.62}
$uv$是不含三角形图的一条边。$u$和$v$的邻域是不相交的顶点集，所以$\deg u + \deg v \le n$。这里$\deg u + \deg v = 4 + 5 = 9$，$n = 10$。
:::

::: proof
**第一种证明，对 $n$ 归纳。** 当 $n \le 2$ 时，这个上界成立。设 $n \ge 3$，$G$ 是不含三角形的图。若 $G$ 没有边，则无需再证。否则取一条边 $uv$。图 $G - u - v$ 不含三角形，有 $n - 2$ 个顶点，所以至多有 $(n-2)^2/4$ 条边。$u$ 或 $v$ 的边共有 $\deg u + \deg v - 1 \le n - 1$ 条。所以
$$ e(G) \le \frac{(n-2)^2}{4} + n - 1 = \frac{n^2}{4} . $$
因为$e(G)$是整数，所以$e(G) \le \lfloor n^2/4 \rfloor$。

**第二个证明，用最大独立集。** 设$A$是$G$的一个独立集，大小$\alpha$为最大，设$B$是其余$n - \alpha$个顶点的集合。对每个顶点$v$，集合$N(v)$是独立集，因为$N(v)$内部若有边，就会与$v$围成一个三角形。因此$\deg v \le \alpha$。$A$内部没有边，所以每条边都至少有一个端点在$B$中，于是
$$ e(G) \le \sum_{v \in B} \deg v \le (n - \alpha)\, \alpha \le \frac{n^2}{4} . $$ {#eq:tur-mantel-chain}
最后一步是 $(n - 2\alpha)^2 \ge 0$。

现在令 $e(G) = \lfloor n^2/4 \rfloor$，然后 $(n - \alpha) \alpha = \lfloor n^2/4 \rfloor$，因此 $\alpha$ 是 $\lfloor n/2 \rfloor$ 或 $\lceil n/2 \rceil$。@eq:tur-mantel-chain 的第一个不等式是等式，因此没有一条边的两个端点都在 $B$ 中。第二个不等式是等式，因此 $B$ 的每个顶点的度数为 $\alpha$，并且与所有 $A$ 相邻。所以 $G$ 是一个完全二部图，其两部分分别为 $A$ 和 $B$。
:::

第三个证明计算每条边两端的边数。每个顶点$v$是$\deg v$条边的端点，所以
$$ \sum_{uv \in E} (\deg u + \deg v) = \sum_{v} (\deg v)^2 . $$ {#eq:tur-square-sum}
由向量$(\deg v)_v$和$(1, \dots, 1)$的柯西-施瓦茨不等式，以及握手引理（@thm:handshake），
$$ \sum_v (\deg v)^2 \ge \frac{1}{n} \Big( \sum_v \deg v \Big)^2 = \frac{4 e(G)^2}{n} . $$ {#eq:tur-cs-degrees}
在不含三角形的图中，@eq:tur-square-sum左边每一项至多为$n$，因此有$4e(G)^2/n \le n \, e(G)$和$e(G) \le n^2/4$。当图中含有三角形时，同样的计数会得到更大的结果。

## 界上的三角形

::: proposition prop:tur-triangle-count (许多边会产生许多三角形) {lean="none: a long counting argument over the edges"}
一个有 $n$ 个顶点和 $m$ 条边的图 $G$ 至少有 $\dfrac{m (4m - n^2)}{3n}$ 个三角形。
:::

::: proof
对于一条边$uv$，集合$N(u)$和$N(v)$位于一个$n$个顶点的集合中，因此它们至少有$\deg u + \deg v - n$个公共顶点。每个公共邻居$w$构成三角形$uvw$。对所有边求和。每个三角形因其三条边各被计数一次，所以由@eq:tur-square-sum和@eq:tur-cs-degrees可知，三角形的数量$T$满足
$$ 3T \ge \sum_{uv \in E} (\deg u + \deg v - n) = \sum_v (\deg v)^2 - mn \ge \frac{4m^2}{n} - mn . $$
:::

当$n$和$m = n^2/4 + 1$时，这个下界保证超过$n/3$个三角形。所以比 Mantel 界多一条边，就会迫使出现很多三角形，而不是一个。准确的结果是$n/2$：Rademacher 证明了有$\lfloor n^2/4 \rfloor + 1$条边的图至少有$\lfloor n/2 \rfloor$个三角形，而$K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$再多一条边说明这个结果是紧的（@exr:tur-triangle-count）。

::: check chk:tur-mantel
1. 求 $\operatorname{ex}(5, K_3)$ 及极值图。
2. 第二个证明中，在哪里用到了 $G$ 不含三角形？
3. 一个图有 6 个顶点和 10 条边。证明它至少有 3 个三角形。
:::
