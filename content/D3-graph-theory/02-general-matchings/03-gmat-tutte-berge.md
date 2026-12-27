---
title: Tutte-Berge 公式
---

@prop:gmat-deficiency-parity的界限是精确的。将图论中的图特定理应用于更大的图，可得到$\nu(G)$的公式，而达到该公式的集合证明了匹配是最大匹配。

## 公式

::: theorem thm:gmat-tutte-berge (Tutte-Berge 公式) {lean="none: Mathlib has Tutte's theorem only for perfect matchings; the form with the deficiency is a long proof"}
对于每一张具有$n$个顶点的图$G$，
$$ \nu(G) = \frac{n - \operatorname{def}(G)}{2} = \min_{S \subseteq V(G)} \frac{n + \lvert S \rvert - \operatorname{odd}(G - S)}{2} . $$ {#eq:gmat-tutte-berge}
:::

::: proof
两个右边由$\operatorname{def}(G)$的定义相等，且@prop:gmat-deficiency-parity推出$\nu(G) \le (n - \operatorname{def}(G))/2$。对于逆命题，设$d = \operatorname{def}(G)$。设$G'$为$G$，并添加$d$个新顶点，每个新顶点与所有其他顶点（包括旧顶点和新顶点）相邻。则$G'$满足@thm:gmat-tutte（@exr:gmat-tutte-berge-from-tutte）中的条件，因此存在一个完美匹配$M'$。$M'$在新顶点上的边至多有$d$条。其余边构成$G$的一个匹配，至少包含$(n + d)/2 - d = (n - d)/2$条边。
:::

**Tutte-兰兰公式** @eq:gmat-tutte-berge包含图论中的图论定理：$G$有完美匹配当且仅当 $\nu(G) = n/2$，即当 $\operatorname{def}(G) = 0$。它的另一用途是作为证明证书。一个匹配与一个集合 $S$在公式中取相同值时，彼此证明是最优的。

## 障碍物

::: definition def:gmat-barrier (屏障)
一个图的**屏障**是顶点的一个集合$G$，具有$S$。$\operatorname{odd}(G - S) - \lvert S \rvert = \operatorname{def}(G)$
:::

::: lean def:gmat-barrier
:::

一个图可以有多个屏障。如果$G$有一个完美匹配，空集就是一个屏障。对于奇数环来说，空集也是一个屏障，因为它留下一个奇数连通分量和$\nu = (n - 1)/2$。@fig:gmat-barrier展示了一个包含三个顶点的屏障。

::: figure fig:gmat-barrier {fig=d3-gmat-barrier width=0.75}
空集 $S = \{s_1, s_2, s_3\}$ 是一个障碍。图 $G - S$ 有奇数分量 $u_1$、$u_2$、$u_3$、$abc$ 和 $def$，以及偶数分量 $gh$，因此 $\operatorname{def}(G) = 5 - 3 = 2$ 和 $\nu(G) = (14 - 2)/2 = 6$。
:::

::: corollary cor:gmat-barrier-maximum (障碍与最大匹配) {lean="none: rests on the Tutte-Berge formula"}
1. 设$M$为$G$的一个匹配，$S$为顶点集，且满足$2\lvert M \rvert = n - \operatorname{odd}(G - S) + \lvert S \rvert$。则$M$是最大匹配，$S$是一个屏障。
2. 设 $S$ 为一个屏障，$M$ 为一个最大匹配。则 $M$ 将 $S$ 的每个顶点匹配到 $G - S$ 的一个奇数分量上，且 $S$ 的不同顶点对应不同的分量。在 $G - S$ 的每个奇数分量 $K$ 中，恰好有一个顶点未与 $K$ 的顶点匹配。$G - S$ 的每个偶数分量都被 $M$ 内部的边覆盖。
:::

::: proof
第一部分中，由@prop:gmat-deficiency-parity，对每个匹配$M'$都有$2\lvert M' \rvert \le n - \operatorname{def}_G(S) = 2\lvert M \rvert$，所以$M$是最大匹配。再由@thm:gmat-tutte-berge得$\operatorname{def}(G) = n - 2\lvert M \rvert = \operatorname{def}_G(S)$。

第二部分参照@prop:gmat-deficiency-parity的证明。设$k$为$S$中这样的顶点数：$M$把它们匹配到不同的奇数分量中。每个其他奇数分量都含有一个自由顶点，因此$M$至少留下$\operatorname{odd}(G - S) - k$个自由顶点。它恰好留下$\operatorname{def}(G) = \operatorname{odd}(G - S) - \lvert S \rvert$个自由顶点，所以$k = \lvert S \rvert$。于是，这些自由顶点正好是每个没有$S$中伙伴的奇数分量中的一个顶点。因此，在每个奇数分量中，恰有一个顶点是自由的或被匹配到$S$，其余顶点都在该分量内部匹配。所有$S$都被用上，所以偶数分量的顶点都在各自内部匹配。
:::

::: example
在@fig:gmat-barrier中，匹配$\{s_1 u_1, s_2 u_2, s_3 u_3, bc, de, gh\}$有六条边，留下$a$和$f$未匹配。配合$S$，它满足推论的第一部分，所以它是最大匹配。如第二部分所说，$S$进入三个不同的奇数分量，每个三角形都在内部留下一个未匹配的顶点，而$gh$在内部匹配。
:::

@prop:gmat-hall-from-tutte从 Tutte 定理推导出了 Hall 定理。对二部图，@sec:gmat-gallai-edmonds中的屏障也给出 Kőnig 定理（@thm:konig），并可从中读出顶点覆盖（@exr:gmat-dulmage-mendelsohn）。

::: check chk:gmat-tutte-berge
1. 求星形图$K_{1,k}$的$\nu$和一个屏障$k \ge 2$。
2. 在@fig:gmat-barrier的图中找出一个最大匹配，使$u_1$未被匹配。
3. 设$S$为$G$的一个屏障，$M$为最大匹配。证明$M$覆盖$S$的每个顶点。
:::
