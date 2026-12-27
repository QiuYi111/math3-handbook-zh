---
title: 无爪图
---

彼得森定理要求图是正则的。萨姆纳找到了另一种条件：禁止出现某种诱导子图。

## 爪

*爪*是星形图 $K_{1,3}$：中心点 $s$ 连着三个邻居 $a$、$b$ 和 $c$，没有其他边。它有四个顶点，没有完美匹配，是具有这一性质的最小连通图。

::: definition def:fctr-claw-free (无爪图)
一个图$G$是**无爪图**，当且仅当它的任意诱导子图$G$都不是爪图。等价地，图$G$中的任意顶点都没有三个两两不相邻的邻居。
:::

::: lean def:fctr-claw-free
:::

@fig:fctr-claw展示了一个爪子和一个无爪图。无爪图的诱导子图仍是无爪的，因为该子图中的诱导爪也是原图$G$中的诱导爪。

::: figure fig:fctr-claw {fig=d3-fctr-claw width=0.6}
左图是爪图 $K_{1,3}$。右图是一个加了四条弦 $02$、$24$、$46$ 和 $60$ 的八元环。对每个顶点，它的邻点至多分为两对，每对中的两个顶点都相邻，所以这个图不含诱导爪图。粗线标出的边组成一个完美匹配。
:::

## 萨默斯定理

::: theorem thm:fctr-sumner (萨姆纳，拉斯韦尔尼亚斯) {lean="none: Mathlib has no claw-free graphs; the proof is long"}
每一个顶点数为偶数的连通无爪图都有一个完美匹配。
:::

::: proof
假设 $G$ 没有完美匹配。由 Tutte 定理（@thm:gmat-tutte），存在集合 $S$ 使 $\operatorname{odd}(G - S) > \lvert S \rvert$。取一个这样的、大小最小的 $S$。由于 $G$ 连通且顶点数为偶数，$\operatorname{odd}(G - \emptyset) = 0$，所以 $S \ne \emptyset$。由于 $n$ 是偶数，由 @prop:gmat-deficiency-parity 得 $\operatorname{odd}(G - S) \equiv \lvert S \rvert \pmod 2$，所以 $\operatorname{odd}(G - S) \ge \lvert S \rvert + 2$。

取 $s \in S$，令 $S' = S - s$。设 $s$ 在 $a$ 个 $G - S$ 的奇分支中有邻点。在 $G - S'$ 中，顶点 $s$ 把这些分支以及它连到的偶分支合并成一个分支。$G - S$ 的其他分支不变。所以 $G - S'$ 至少有 $\operatorname{odd}(G - S) - a$ 个奇分支；当 $a$ 是偶数时还要再多一个，因为这时新分支的顶点数是奇数。由 $S$ 的选取，$\operatorname{odd}(G - S') \le \lvert S' \rvert = \lvert S \rvert - 1$。所以
$$ \lvert S \rvert + 2 - a \le \operatorname{odd}(G - S') \le \lvert S \rvert - 1 , $$
且 $a \ge 3$。所以 $s$ 在 $G - S$ 的三个不同分支中各有邻点 $x$、$y$ 和 $z$。它们两两不相邻，所以 $s, x, y, z$ 构成一个爪，矛盾。
:::

证明还表明：最小的违反条件集合 $S$ 中的每个顶点都是某个爪的中心。在 D1 的 @fig:tutte-odd 中，中心 $s$ 连到三个奇分支，所以它是某个爪的中心。

这两个条件都是必需的。两个不相交的三角形构成一个无爪图，它有六个顶点，但没有完美匹配。爪本身是连通的，有四个顶点。

## 折线图

图$H$的线图以$H$的边为顶点。当两条边在$H$中有一个公共端点时，它们在线图中相邻。线图是无爪图。设$H$的边$e = uv$在线图中有三个邻点。每个邻点都包含$u$或$v$，因此其中两个包含相同的端点，这两个点在图中相邻。

所以萨姆纳定理适用于线图。线图的完美匹配把 $H$ 的边两两配对，每对有一个公共端点，也就是一条长为 2 的路径。@exr:fctr-paths-two 用这一点，把偶数条边的连通图的边分成若干条长为 2 的路径。

::: check chk:fctr-claw-free
1. $K_{2,3}$ 是否无爪？@fig:fctr-euler-split 的八面体是否无爪？
2. 在 @thm:fctr-sumner 的证明中，为什么当 $a$ 是偶数时，新分支的顶点数是奇数？
3. 证明彼得森图不是无爪图，尽管它有一个完美匹配。
:::
