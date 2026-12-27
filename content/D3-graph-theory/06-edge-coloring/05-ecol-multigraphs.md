---
title: 多重图
---

在多重图中，两个顶点可能有多个边相连。我们不允许自环，因为自环无法获得与自身不同的颜色。边着色定义如前：共享一个端点的边必须有不同的颜色，平行边共享两个端点。下界$\chi'(G) \ge \Delta(G)$仍然成立，且柯尼格定理也成立，其证明仅依赖于每个顶点的颜色。维津定理不成立。

## 香农三角形

@fig:ecol-shannon展示了三个顶点，每对顶点之间有两条平行边。每个顶点的度为4，且任意两条边有一个公共端点。因此，六条边需要不同的颜色，且$\chi' = 6 = 3\Delta/2$。

::: figure fig:ecol-shannon {fig=d3-ecol-shannon width=0.36}
Shannon 三角形与 $\Delta = 4$。六条边中的任意两条共用一个端点，因此染色需要六种颜色，这里编号为 1 到 6。
:::

一般来说，最大度为$\Delta$的香农三角形有$\lfloor \Delta/2 \rfloor$、$\lfloor \Delta/2 \rfloor$和$\lceil \Delta/2 \rceil$条边连接三对顶点。它的度数至多为$\Delta$，它有$\lfloor 3\Delta/2 \rfloor$条边，这些边两两共用一个端点。C. E. 香农在1949年证明，任何多重图都不需要更多颜色[@shannon1949]。他的问题来自电气网络导线的着色。

::: theorem thm:ecol-shannon (香农定理) {lean="none: Mathlib has no edge colorings of multigraphs; the proof is long"}
每个没有自环的多重图$G$都有$\chi'(G) \le \lfloor 3\Delta(G)/2 \rfloor$。
:::

::: proof
设$\Delta = \Delta(G)$和$k = \lfloor 3\Delta/2 \rfloor$。对边数进行归纳。设$e = uv$是一条边。由归纳假设，$G - e$有一个使用$k$种颜色的边着色；它的最大度至多为$\Delta$。记$F(x)$为该着色中在$x$处可用的颜色集合。顶点$u$和$v$至多有$\Delta - 1$条已着色的边，其他每个顶点至多有$\Delta$条已着色的边。所以
$$ |F(u)| \ge k - \Delta + 1, \quad |F(v)| \ge k - \Delta + 1, \quad |F(x)| \ge k - \Delta \text{ for all } x . $$ {#eq:ecol-shannon-free}
如果一种颜色在$u$和$v$处都可用，就把它给$e$。所以假设$F(u) \cap F(v) = \emptyset$。选取$\alpha \in F(u)$和$\beta \in F(v)$。颜色$\beta$在$u$处不可用，所以$u$有一条颜色为$\beta$的边$uw$。于是$w \ne v$，因为$\beta$在$v$处可用。

首先，$F(w) \cap F(u) = \emptyset$。否则，给$uw$染上一种在$u$和$w$处都可用的颜色$\gamma$。于是$\beta$在$u$和$v$处都可用，$e$染上$\beta$。

其次，$F(w) \cap F(v) = \emptyset$。假设$\gamma$在$w$和$v$处都可用。根据第一个结论，颜色$\alpha$在$w$处不可用，所以从$w$出发的$\alpha\gamma$-路径$P$存在。它的两个端点是$w$和另一个顶点。如果$u$不是$P$的端点，那么$u$不在$P$上，因为$\alpha$在$u$处可用。在$P$上交换$\alpha$和$\gamma$。于是$\alpha$在$w$处可用，并且在$u$处仍然可用。给$uw$染上颜色$\alpha$。现在$\beta$在$u$处可用，并且在$v$处仍然可用，因为$P$没有颜色为$\beta$的边。给$e$染上颜色$\beta$。如果$u$是$P$的另一个端点，那么$v$不在$P$上，因为$v$不是端点，且$\gamma$在$v$处可用。所以从$v$出发的$\alpha\gamma$-路径是另一条路径，它不终止于$u$。在这条路径上交换$\alpha$和$\gamma$。于是$\alpha$在$u$和$v$处都可用，$e$染上$\alpha$。

所以$F(u)$、$F(v)$和$F(w)$是$k$种颜色的不相交子集，且由@eq:ecol-shannon-free
$$ 3k - 3\Delta + 2 \le |F(u)| + |F(v)| + |F(w)| \le k . $$
于是得到$2k \le 3\Delta - 2$。但是$k = \lfloor 3\Delta/2 \rfloor \ge (3\Delta - 1)/2$，所以$2k \ge 3\Delta - 1$。这个矛盾说明上述情况中必有一种成立，因此$e$能染上一种颜色。
:::

## 多重图的维津上界

多重图的[重数]{.idx}$\mu(G)$是连接两个顶点的边数的最大值。维津在1964年的同一篇论文中证明了第二个上界[@vizing1964]。它的证明像@sec:ecol-vizing中那样使用扇形，但要小心平行边。

::: theorem thm:ecol-vizing-multigraph (多重图的维津定理) {lean="none: Mathlib has no edge colorings of multigraphs; the proof is long"}
每个没有自环的多重图$G$都有$\chi'(G) \le \Delta(G) + \mu(G)$。
:::

对于简单图，$\mu = 1$，这个上界就是@thm:ecol-vizing。当$\Delta$为偶数时，香农三角形有$\mu = \Delta/2$，两个上界都给出$3\Delta/2$，这是精确值。这两个上界互不优越：当$\mu$小时，维津上界更好；当$\mu$大时，香农上界更好。两者都是最优的。

::: check chk:ecol-multigraphs
1. 画出$\Delta = 5$的香农三角形，并用七种颜色给它着色。
2. 一个多重图有$\Delta = 6$和$\mu = 2$。两个上界中哪个更好？
3. 为什么柯尼格的证明@thm:ecol-konig对二部多重图也成立，而@def:ecol-fan中的扇形要求是简单图？
:::
