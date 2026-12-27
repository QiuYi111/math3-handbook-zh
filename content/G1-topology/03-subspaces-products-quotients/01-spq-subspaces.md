---
title: 子空间
---

N3给出度量空间每个子集$Y$自己的开集，并证明它们正是全空间的开集$V$与$Y \cap V$的交（迹）（@prop:mtop-relatively-open）。迹的形式不用度量，所以在每个拓扑空间中都能用。

::: definition def:spq-subspace (子空间)
设$X$是拓扑空间，且$A \subseteq X$。$A$上的**子空间拓扑**是满足$U \cap A$的开集族，其中$U$在$X$中开。在这个拓扑下，$A$是$X$的子空间。
:::

::: lean def:spq-subspace
:::

这些集合构成$A$上的一个拓扑。集合$\varnothing \cap A$和$X \cap A$分别是$\varnothing$和$A$。对于并集和有限交集，
$$ \bigcup_i (U_i \cap A) = \Big( \bigcup_i U_i \Big) \cap A , \qquad (U_1 \cap A) \cap (U_2 \cap A) = (U_1 \cap U_2) \cap A . $$
拓扑依赖于父空间$X$。在$Y = [0, 1]$中，集合$[0, \tfrac12)$是开的，因为它是$(-\tfrac12, \tfrac12)$的迹，但它在$\mathbb{R}$中不是开的（@fig:spq-subspace）。当$X$是度量空间时，子空间拓扑的开集就是N3中的相对开集，所以$\mathbb{R}^n$的每个子集都保留它在其中原有的拓扑。

::: figure fig:spq-subspace {fig=g1-spq-subspace width=0.95}
(a) 平面的开圆盘$D$与直线$A$的交是开区间，它在$A$中是开的。(b) 在$\mathbb{R}$的子空间$Y = [0, 1]$中，集合$[0, \tfrac12)$是开的，因为它是$(-\tfrac12, \tfrac12)$的迹。
:::

$A$的闭集形如$F \cap A$，其中$F$在$X$中闭，因为$A \setminus (U \cap A) = (X \setminus U) \cap A$。闭包的表现相同。对$B \subseteq A$，记$\overline{B}$为它在$X$中的闭包。集合$\overline{B} \cap A$在$A$中闭，并且包含$B$。一个在$A$中闭且包含$B$的集合形如$F \cap A$，其中$F$在$X$中闭且$B \subseteq F$，因此$\overline{B} \subseteq F$。所以$B$在$A$中的闭包是$\overline{B} \cap A$。若$\mathcal{B}$是$X$的一个基，则所有形如$B \cap A$的集合（其中$B \in \mathcal{B}$）构成$A$的一个基，因为$U \cap A$是所有形如$B \cap A$的集合（其中$B \subseteq U$）的并。

有些子空间没有新的开集。若$A$在$X$中开，则集合$U \cap A$是$X$中两个开集的交，所以$A$的开集正是$X$中位于$A$内的开集。同样，若$A$在$X$中闭，则$A$的闭集正是$X$中位于$A$内的闭集。

包含映射$\iota \colon A \to X$是连续的，因为$\iota^{-1}(U) = U \cap A$。子空间拓扑是$\iota$的初始拓扑（@def:tmap-initial），即$A$上使$\iota$连续的最粗拓扑。因此@thm:tmap-initial-universal给出它的普遍性质。

::: theorem thm:spq-subspace-universal (映射到一个子空间)
设$A$是$X$的子空间，包含映射为$\iota \colon A \to X$。映射$g \colon Z \to A$连续，当且仅当$\iota \circ g \colon Z \to X$连续。
:::

::: lean thm:spq-subspace-universal
:::

该定理给出两条我们常用的规则。若$f \colon X \to Y$连续且$A \subseteq X$，则限制$f|_A = f \circ \iota$连续。若$f(X) \subseteq B \subseteq Y$，则$f$把值域缩小为$B$后仍连续，因为它与$B$的包含映射的复合是$f$。例如，$x \mapsto (\cos x, \sin x)$是从$\mathbb{R}$到平面子空间$S^1$的连续映射，因为它的两个坐标都连续。

子空间拓扑是$A$上唯一具有该普遍性质的拓扑。若$A$上的拓扑$\mathcal{T}$具有该性质，把它用于$(A, \mathcal{T})$的恒等映射：则$\iota$对$\mathcal{T}$连续，所以$\mathcal{T}$比子空间拓扑细。再把它用于从$A$到赋予子空间拓扑的$(A, \mathcal{T})$的恒等映射：该映射连续，所以$\mathcal{T}$更粗。

嵌入现在很容易描述。由@def:tmap-embedding，单射$f \colon X \to Y$是嵌入，当且仅当$f \colon X \to f(X)$是同胚到子空间$f(X)$上。这恰好说明$X$的拓扑是$f$的初始拓扑：$X$的开集是那些满足$V$在$Y$中开的集合$f^{-1}(V)$。映射$x \mapsto (x, 0)$把$\mathbb{R}$嵌入平面，每个连续映射$\mathbb{R} \to \mathbb{R}$的图像都是$\mathbb{R}$的一个副本。映射$w$（从@ex:tmap-wrap出发）是单射且连续的，但集合$[0, \tfrac14)$在$[0, 1)$中是开的，对平面上任何开集$V$都不是$w^{-1}(V)$。

::: check chk:spq-subspaces
1. 求$A = \{ 0 \} \cup \{ 1/n : n \ge 1 \}$作为$\mathbb{R}$的子集的子空间拓扑。哪些点是开点？
2. 设$X$具有平凡拓扑。子空间$A$的拓扑是什么？
3. 设$A = (0, 2) \cap \mathbb{Q}$是$\mathbb{R}$的子空间。集合$(0, 1] \cap \mathbb{Q}$在$A$中是开的吗？它在$A$中是闭的吗？
:::
