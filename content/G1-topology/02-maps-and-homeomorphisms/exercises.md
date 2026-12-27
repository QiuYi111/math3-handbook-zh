---
title: 练习
---

::: exercise exr:tmap-finite-maps {level=1}
设 $X = \{ a, b, c \}$，其开集为 $\varnothing$、$\{ a \}$、$\{ a, b \}$ 和 $X$。

1. 判断下列映射$X \to X$中哪些是连续的：$f$交换$a$和$b$，并固定$c$；$g$把$a, b, c$映到$a, a, b$；$h$把$a, b, c$映到$a, c, c$。
2. 证明恒等映射是唯一的同胚$X \to X$。
:::

::: exercise exr:tmap-intervals {level=1}
1. 证明$t \mapsto a + (b - a) t$是从$[0, 1]$到$[a, b]$上的同胚，其中$a < b$。
2. 证明$t \mapsto t/(1 - t)$是从$[0, 1)$到$[0, \infty)$的同胚。
:::

::: exercise exr:tmap-identity {level=1}
在$\mathbb{R}$上取余有限拓扑、余可数拓扑、通常拓扑和离散拓扑。对于哪些有序对，恒等映射是连续的？使用@ex:tmap-sierpinski之后的说明。
:::

::: exercise exr:tmap-sierpinski {level=1}
设$S$为@ex:tmap-sierpinski的谢尔宾斯基空间。证明映射$f \colon X \to S$连续当且仅当$f^{-1}(1)$是开集。推得$U \mapsto$（在$U$上取值$1$，在$U$外取值$0$）是从$X$的开集到连续映射$X \to S$的双射。
:::

::: exercise exr:tmap-pasting-proof {level=2}
1. 证明@thm:tmap-pasting对于由闭集$A_1, \dots, A_k$构成的$X$的有限覆盖成立。
2. 对$X$的任意一个由开集$U_i$构成的覆盖证明它。利用这些开集。
:::

::: exercise exr:tmap-graph-closed {level=2}
如果$Y$中任意两个不同的点都位于不相交的开集中，就称$Y$为豪斯多夫空间；第五章研究这类空间。给$X \times Y$赋予以集合$U \times V$为基的拓扑，其中$U$在$X$中为开集，$V$在$Y$中为开集。

1. 设$Y$是豪斯多夫空间，$f \colon X \to Y$是连续函数。证明图形$\{ (x, f(x)) : x \in X \}$在$X \times Y$中是闭集。
2. 设$S$为谢尔宾斯基空间。证明在$S \times S$中，$S$上的恒等映射的图形不是闭集。
:::

::: exercise exr:tmap-closure-image {level=2}
证明：对于一个映射$f \colon X \to Y$，以下条件等价：$f$是连续的；$f(\overline{A}) \subseteq \overline{f(A)}$对每个$A \subseteq X$成立；$\overline{f^{-1}(B)} \subseteq f^{-1}(\overline{B})$对每个$B \subseteq Y$成立。
:::

::: exercise exr:tmap-open-closed-examples {level=2}
判断每个映射是否为开映射，以及是否为闭映射。

1. 从$\mathbb{R}$到$\mathbb{R}$的映射$x \mapsto x^2$。
2. 从$\mathbb{R}$到$S^1$的映射$x \mapsto (\cos x, \sin x)$。
3. 从$\mathbb{R}^2$到$\mathbb{R}$的映射$(x, y) \mapsto x + y$。
:::

::: exercise exr:tmap-subbasis-order {level=2}
1. 设$f, g \colon X \to \mathbb{R}$连续。利用@prop:tmap-subbasis-test可知$\max(f, g)$和$\min(f, g)$连续。
2. 称$f \colon X \to \mathbb{R}$为下半连续，当且仅当每个集合$\{ f > a \}$都是开集。证明：任意一族连续函数的上确界，若在每一点处有限，则是下半连续，但它不一定连续。
:::

::: exercise exr:tmap-lean {level=2 lean=true}
在 Mathlib 中，`Continuous f`说明拓扑空间之间的映射 `f : X → Y` 是连续的，`IsClosed s`说明 `s` 是闭集。用 Lean 证明：$f$ 连续当且仅当每个闭集的原像是闭集，并且两个连续映射的复合仍是连续的。
:::

::: lean exr:tmap-lean
:::

::: exercise exr:tmap-initial-proof {level=3}
1. 证明 @thm:tmap-initial-universal。
2. 设$\mathcal{T}'$是定义在$X$上的一个拓扑，使得对每个空间$Z$，映射$g \colon Z \to (X, \mathcal{T}')$连续当且仅当每个$f_i \circ g$连续。证明$\mathcal{T}'$是初始拓扑。利用$X$的恒等映射。
:::

::: exercise exr:tmap-cofinite {level=3}
设$\mathbb{R}_f$为$\mathbb{R}$配备余有限拓扑。

1. 证明一个映射$\mathbb{R}_f \to \mathbb{R}_f$连续当且仅当它为常值映射，或其每一纤维$f^{-1}(y)$都是有限的。由此可得，每一个多项式映射都是连续的。
2. 证明从$\mathbb{R}_f$到$\mathbb{R}$的每一个连续映射在通常拓扑下都是常值函数。
:::

::: exercise exr:tmap-interval-not-homeomorphic {level=3}
利用一个子集$\mathbb{R}$是连通的当且仅当它是区间（@thm:mcon-intervals），且同胚保持连通集。

1. 证明$(0, 1)$和$[0, 1)$不互为同胚。从每一个图形中去掉一个点。
2. 证明$[0, 1)$与$[0, 1]$不互为同胚。
3. 证明$\mathbb{R}$与$\mathbb{R}^2$不互为同胚。
:::

::: exercise exr:tmap-embedding-criterion {level=3}
设$f \colon X \to Y$是单射且连续的。

1. 证明当$f$是开集或闭集时，它是嵌入映射。
2. 设$r \colon Y \to X$在$r \circ f = \mathrm{id}_X$上连续。证明$f$是嵌入映射，且$f$一般不是开集。
:::

::: exercise exr:tmap-frechet {level=4 source=frechet1906}
在他的论文中，弗雷歇研究了某些序列具有极限的集合。他提出了两条规则：一个常数序列 $x, x, \dots$ 的极限是 $x$，且每一个收敛于极限 $x$ 的子列也收敛于极限 $x$。他将这类集合称为类（L）。若一个集合 $A$ 包含其所有点构成的序列的极限，则称该集合为闭集。

1. 证明闭集的补集构成一个拓扑。
2. 证明一个保持极限的类（L）之间的映射，在这些拓扑下是连续的。
3. 承担$\mathbb{R}$可数补拓扑的极限。证明第1部分中的拓扑是离散的，而不是可数补拓扑。
:::
