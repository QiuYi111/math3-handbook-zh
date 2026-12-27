---
title: 连通空间
---

N3用开集定义了度量空间的分离（@def:mcon-separation）。该定义不使用距离，因此也适用于任意拓扑空间。

::: definition def:tcon-connected (连通空间)
设$X$是一个拓扑空间。$X$的一个分离是两个不相交的非空开集构成的对$(U, V)$，满足$U \cup V = X$。如果空间$X$没有分离，就称它是**连通的**。$X$的子集若作为子空间是连通的，就称它是连通的。
:::

::: lean def:tcon-connected
:::

对度量空间来说，这等同于@def:mcon-connected，因为两个定义所用的开集相同。由@def:spq-subspace，$X$的子集$A$不连通，当且仅当存在$X$中的开集$U$和$V$，它们都与$A$相交，且满足$A \subseteq U \cup V$和$A \cap U \cap V = \varnothing$。@fig:tcon-separation展示了这样的一对开集。集合$U$和$V$可以在$A$之外相交。

::: figure fig:tcon-separation {fig=g1-tcon-separation width=0.8}
一个平面子集$A$被分为两部分，由开集$U$和$V$分离。集合$U$和$V$相交，但不在$A$处相交。
:::

::: proposition prop:tcon-clopen (用既开又闭集和映射刻画连通性)
对于一个拓扑空间$X$，下列条件等价。

1. 空间$X$是连通的。
2. $X$中既开又闭的子集只有$\varnothing$和$X$。
3. 每一个从$X$到离散空间$\{ 0, 1 \}$的连续映射都是常值的。
:::

::: proof
如果$(U, V)$是分离，那么$U$是开集，并且作为$V$的补集也是闭集。反之，如果$U$既开又闭，且满足$U \ne \varnothing, X$，那么$(U, X \setminus U)$是分离。因此1和2等价。连续映射$g \colon X \to \{ 0, 1 \}$给出既开又闭的集合$g^{-1}(0)$，而既开又闭的集合$U$给出一个连续映射，它在$U$上取$0$，在$U$外取$1$。因此2和3等价。
:::

::: lean prop:tcon-clopen
:::

我们把既开又闭的集合称为开闭集。下面是一些例子：

- 非离散空间是连通的，因为它只有两个开集：$\varnothing$和$X$。Sierpiński空间$\{ 0, 1 \}$也是连通的，它的开集为$\varnothing$、$\{ 1 \}$和$\{ 0, 1 \}$，因为$\{ 1 \}$不是闭集。
- 具有两个或更多点的离散空间不是连通的，因为每个点都是既开又闭的。
- Sorgenfrey直线不连通：集合$[0, \infty)$是基本集$[a, b)$的并，其补集$(-\infty, 0)$也是。
- $\mathbb{R}$的一个子集在通常拓扑下是连通的，当且仅当它是区间（@thm:mcon-intervals）。

N3中关于像、并和闭包的证明用到了到$\{ 0, 1 \}$的映射和闭包，因此这些证明在这里也成立。下面是我们要用的形式。

::: theorem thm:tcon-image (连续像)
设$f \colon X \to Y$连续，且$A \subseteq X$连通，则$f(A)$连通。
:::

::: proof
设$g \colon f(A) \to \{ 0, 1 \}$是连续的，则$g \circ f$在$A$上连续，因而是常值的；又因为$f(A)$中的每一点都可写成$f(a)$，所以$g$也是常值的。
:::

::: lean thm:tcon-image
:::

连通性是拓扑性质：与一个连通空间同胚的空间是连通的。连通空间的商空间也是连通的，因为它是商映射的像。第三章中的圆、环面和射影平面因此都是连通的。

::: theorem thm:tcon-union (连通集合的并集)
1. 设$(A_i)_{i \in I}$是$X$中的连通子集，且有公共点$p$。则$\bigcup_i A_i$是连通的。
2. 设$A_1, A_2, \dots$是$X$的连通子集，且对每个$n$满足$A_n \cap A_{n+1} \ne \varnothing$。则$\bigcup_n A_n$是连通的。
:::

::: proof
第一部分中，设$g$是从$B = \bigcup_i A_i$到$\{ 0, 1 \}$的连续映射。在每一个$A_i$上，它的值恒为$g(p)$，因此它在$B$上是常数。第二部分是@exr:tcon-union-proof。
:::

::: lean thm:tcon-union
:::

@fig:tcon-chain展示了两个部分。在第二部分中，集合不必有公共点。

::: figure fig:tcon-chain {fig=g1-tcon-chain width=0.95}
(a) 有公共点$p$的连通集。(b) 一串连通集，其中每个集合都与下一个相交。在两种情况下，并集都是连通的。
:::

::: theorem thm:tcon-closure (闭包)
设$A$是$X$的一个连通子集，且$A \subseteq B \subseteq \overline{A}$。则$B$是连通的。
:::

::: proof
设$g \colon B \to \{ 0, 1 \}$是连续的。假设$g$在$A$上取值为$0$，而在$B$上不是常值的。集合$W = g^{-1}(1)$在$B$中是开集，所以$W = B \cap U$，其中$U$是$X$中的开集。点$b \in W$属于$\overline{A}$，因此$b$附近的相应开集$U$与$A$相交。但$A \cap U$中的点使得$g$的值为$1$，矛盾。因此$g$在$B$上是常值的。
:::

::: lean thm:tcon-closure
:::

N3中的证明用了序列。这里我们用开集，因为拓扑空间中序列未必能刻画闭包。

::: check chk:tcon-connected
1. 集合$\{ 0, 1 \}$在开集为$\varnothing$、$\{ 0 \}$、$\{ 1 \}$、$\{ 0, 1 \}$时是否连通？在开集为$\varnothing$、$\{ 0 \}$、$\{ 0, 1 \}$时是否连通？
2. 设$X$连通，且$f \colon X \to \mathbb{R}$连续。证明$f(X)$是区间。
3. 证明图八的两个圆周的并集是连通的。
:::
