---
title: 边覆盖与加莱恒等式
---

匹配要求选出许多条没有公共端点的边。对偶问题要求选出尽量少的边，使每个顶点都被某条边接触。加莱在1959年证明，最大匹配同时回答这两个问题 [@gallai1959]。

::: definition def:gmat-edge-cover (边覆盖)
设$G$是一个没有孤立顶点的图。$G$的一个**边覆盖**是边集$L$，使得$G$的每个顶点都是$L$中某条边的端点。边覆盖数$\beta'(G)$是最小的边覆盖的大小。
:::

::: lean def:gmat-edge-cover
:::

有孤立顶点的图没有边覆盖，所以定义排除了这种图。一条边覆盖两个顶点，所以$\beta'(G) \ge n/2$，当且仅当$G$有完美匹配时取等号。四个数$\alpha$、$\beta$、$\nu$和$\beta'$分成两对，一对对应顶点，一对对应边。

::: theorem thm:gmat-gallai-identities (加莱的恒等式) {lean="none: Mathlib has the first identity as `isIndepSet_compl_iff_isVertexCover`, but has no matching number or edge cover number for the second"}
对于每一张具有$n$个顶点的图$G$，
$$ \alpha(G) + \beta(G) = n . $$
如果$G$没有孤立顶点，则也
$$ \nu(G) + \beta'(G) = n . $$
:::

::: proof
一个顶点集合$S$是独立集，当且仅当其补集是一个顶点覆盖：若一条边的两个端点都不在补集中，则这两个端点都在$S$中。因此，最大的独立集与最小的顶点覆盖的大小之和为$n$。

对于第二个恒等式，设$M$为一个最大匹配。$n - 2\nu$个被$M$遗漏的顶点中，每个都有一条边，因为它不是孤立顶点。为每个这样的顶点添加一条这样的边。所得边集覆盖所有顶点，有$\nu + (n - 2\nu) = n - \nu$条边，所以$\beta' \le n - \nu$。

反过来，设$L$是最小边覆盖。如果$L$中有一条边的两个端点都被$L$中的其他边覆盖，我们就可以删去这条边。所以$L$中没有三条边的路径，也没有三角形。子图$(V, L)$的每个连通分量都是星。有$n$个顶点、$\beta'$条边的星森林有$n - \beta'$个连通分量。从每个连通分量取一条边，得到一个有$n - \beta'$条边的匹配。所以$\nu \ge n - \beta'$。
:::

证明本身就是一个算法。由@alg:gmat-blossom得到的最大匹配再多花与$n + m$成正比的时间，就得到最小边覆盖。@fig:gmat-edge-cover展示了这一步。

::: figure fig:gmat-edge-cover {fig=d3-gmat-edge-cover width=0.45}
最大匹配$\{05, 26, 34\}$只遗漏顶点1。添加的边$12$给出有$4 = 7 - 3$条边的边覆盖，而3条边覆盖不了7个顶点。
:::

在二部图中，Kőnig定理把两对结论联系起来。

::: proposition prop:gmat-konig-edge-cover (Kőnig 边覆盖定理) {lean="none: rests on the Gallai identities and Kőnig's theorem for matchings"}
如果$G$是二部图且没有孤立顶点，则$\alpha(G) = \beta'(G)$。
:::

::: proof
由@thm:konig，$\nu(G) = \beta(G)$。由@thm:gmat-gallai-identities，$\alpha = n - \beta = n - \nu = \beta'$。
:::

用文字说：在没有孤立顶点的二部图中，两两不相邻的顶点所成最大集合的大小，等于接触所有顶点的边所成最小集合的大小。对奇圈$C_5$，这两个数不同：$\alpha(C_5) = 2$和$\beta'(C_5) = 3$。一般地，亏值衡量这个差距：由@thm:gmat-tutte-berge，$\beta'(G) = (n + \operatorname{def}(G))/2$。

::: check chk:gmat-gallai-identities
1. 求5个顶点的路径$P_5$的$\alpha$、$\beta$、$\nu$和$\beta'$。
2. 为何最小边覆盖不能包含一个三角形？
3. 求$\beta'(K_{1,k})$，并用@thm:gmat-gallai-identities检验。
:::
