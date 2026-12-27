---
title: 链接：拓扑空间
---

第 1.3 节到 1.6 节顺便介绍了一些关于拓扑的术语。熟悉 G1 的读者可以把谱放到那本书的各类空间中来理解。除了 $T_0$ 之外，谱空间在大多数分离性质上和分析中的度量空间不同。后面的章节不依赖本节。

## 拓扑空间中的谱 {#sec:prsp-link-g1-spaces link=G1}

G1 以开集定义拓扑空间（@def:tsp-topology），闭集为其补集（@def:tsp-closed）。我们对闭集的三条规则，取补集后即为相同的公理，我们的闭包是@def:tsp-closure。集合$D(f)$在@def:tsp-basis的意义下构成一个基，依据是@eq:prsp-basic-meet。环态射通过@prop:prsp-functorial给出谱之间的连续映射。

G1 把每个开覆盖都有有限子覆盖的空间称为紧空间，不要求任何分离公理（@def:tcpt-compact）。在这个意义下，@prop:prsp-quasi-compact 表明 $\operatorname{Spec} A$ 是紧的。代数书常常说“拟紧”，因为 Bourbaki 把“紧”一词保留给 Hausdorff 空间。

分离公理说明了谱空间与度量空间之间的差距有多大。

- $\operatorname{Spec} A$是一个$T_0$空间（@def:sax-t0）。如果$\mathfrak{p} \ne \mathfrak{q}$，其中一个不在另一个内部，设为$\mathfrak{p} \not\subseteq \mathfrak{q}$。则$\mathfrak{q} \notin V(\mathfrak{p})$，所以开集$\operatorname{Spec} A \setminus V(\mathfrak{p})$包含$\mathfrak{q}$而不包含$\mathfrak{p}$。
- $\operatorname{Spec} A$是一个$T_1$空间（@def:sax-t1）当且仅当每个点都是闭集，即每个素理想都是极大理想，等价于$\dim A \le 0$。所以$\operatorname{Spec}\mathbb{Z}$不是$T_1$。
- $\operatorname{Spec} A$是Hausdorff空间（@def:tcpt-hausdorff）当且仅当每个素理想都是极大理想[@atiyahmacdonald1969, 第3章, 练习11]。在Hausdorff空间中，每个不可约子集都只是一个点，因为其中任意两个点都有不相交的开邻域。所以$\operatorname{Spec}\mathbb{Z}$是不可约且无限的，显然不是Hausdorff空间。

由 @prop:tcon-clopen 可知，$X$ 是连通空间（@def:tcon-connected）当且仅当 $\emptyset$ 和 $X$ 是它仅有的既开又闭的集合。这正是 @prop:prsp-idempotents 的条件。不可约空间是连通的，因为把它分成两个不相交的非空闭集，等于把它表示成两个不同于 $X$ 的闭集之并。反之不成立：两条坐标轴构成一个连通空间，但它不可约。

G1 没有“不可约空间”这个词，因为 Hausdorff 的不可约空间只有一个点。无限集上的余有限拓扑是不可约的，它就是 $\operatorname{Spec}\mathbb{C}[x]$ 的闭点所成的拓扑。$\mathbb{Z}_{(p)}$ 在 @exr:prsp-localization-image 中的谱是 Sierpiński 空间。

哪些空间是谱空间？谱空间是拟紧的 $T_0$ 空间。它的拟紧开集构成一个基，并且在有限交下封闭；每个不可约闭集都有一个一般点。Hochster 把具有这些性质的空间称为谱空间。1969 年，他证明了这些性质也是充分的 [@hochster1969]：一个拓扑空间同胚于某个环 $A$ 的谱 $\operatorname{Spec} A$，当且仅当它是谱空间。我们不加证明地叙述这一点。@exr:prsp-hochster 要求证明其中较容易的方向。所以每个有限的 $T_0$ 空间都是谱空间。
