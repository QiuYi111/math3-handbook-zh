---
title: 练习
---

::: exercise exr:tcon-plane-sets {level=1}
下列$\mathbb{R}^2$的子集哪些是连通的，哪些是路径连通的？

1. 具有至少一个有理坐标的点的集合。
2. 坐标均为有理数的点的集合。
3. 以$(0, 0)$和$(2, 0)$为圆心、半径为$1$的两个开圆盘的并。
4. 在上面同样的并中加上点$(1, 0)$。
:::

::: exercise exr:tcon-q-cantor {level=1}
1. 证明$\mathbb{Q}$的连通分支就是它的各个点，它的拟分支也是它的各个点。
2. 证明康托集的连通分支就是它的各个点。
:::

::: exercise exr:tcon-sorgenfrey {level=1}
证明每个集合$[a, b)$在索恩弗里线中都是既开又闭的，并由此推得该直线是完全不连通的。它是否局部连通？
:::

::: exercise exr:tcon-union-proof {level=2}
证明@thm:tcon-union的第 2 部分。用数学归纳法证明$A_1 \cup \dots \cup A_n$是连通的，并对这些集合应用第 1 部分。
:::

::: exercise exr:tcon-cofinite {level=2}
设$X$为一个无限集，配备余有限拓扑。

1. 证明$X$是连通的，并且$X$的每一个无限子集也是连通的。
2. 与@exr:mcon-countable比较：一个具有两个点的连通度量空间是不可数的。找出一个具有两个点或更多点的可数连通空间。
:::

::: exercise exr:tcon-path-relation {level=2}
证明@def:tcon-path-component中的关系$\simeq$是等价关系。把传递性这一步的路径写成$[0, 1]$上的一个映射，并用@thm:tmap-pasting证明它是连续的。
:::

::: exercise exr:tcon-interval-square {level=2}
1. 证明$[0, 1]$与$[0, 1]^2$不同胚。
2. 证明：圆去掉任意两点后不连通，而@fig:tcon-cut-points中的 θ 曲线去掉某两个点后仍连通。由此推出这两个空间不同胚。
3. 证明圆$S^1$与球面$S^2$不同胚。
:::

::: exercise exr:tcon-sine-local {level=2}
1. 证明在点$(0, 0)$处，拓扑正弦曲线不具有局部连通性。
2. 证明局部连通空间的一个连通成分既是开集又是闭集。
:::

::: exercise exr:tcon-lean {level=2 lean=true}
在 Mathlib 中，集合`s`是连通的会用`IsConnected s`来表示。用 Lean 证明这两个事实。

1. 一个连通集在连续映射下的像仍是连通的。
2. 设对每个`i`，`s i`是`X i`的一个连通子集。则乘积集`Set.univ.pi s`是连通的。
:::

::: lean exr:tcon-lean
:::

::: exercise exr:tcon-products-proof {level=3}
设$(X_i)_{i \in I}$为非空空间，设$X = \prod_i X_i$不为空。

1. 证明$X$连通意味着每一个$X_i$都是连通的。
2. 写出@thm:tcon-products的证明中说明集合$X_F$与$\prod_{i \in F} X_i$同胚的那一步。
3. 证明：当有无穷多个$X_i$至少含两个点时，该证明中的集合$D$不是闭集。
:::

::: exercise exr:tcon-quasi-proof {level=3}
证明@prop:tcon-quasi的第1和第2部分。
:::

::: exercise exr:tcon-local-quotient {level=3}
设$X$是局部连通的，设$q \colon X \to Y$是商映射。

1. 设$W$在$Y$中是开集，且$C$是$W$的一个连通分支。证明$q^{-1}(C)$是开集$q^{-1}(W)$的若干连通分支的并。
2. 推导出$Y$是局部连通的。
:::

::: exercise exr:tcon-cofinite-paths {level=3}
设$X = \mathbb{N}$配备余有限拓扑。证明$X$不是路径连通的。设$\gamma$为路径，且$\gamma(0) \ne \gamma(1)$，并对集合$\gamma^{-1}(n)$应用@exr:mcon-sierpinski。
:::

::: exercise exr:tcon-compact-quasi {level=3}
设$X$为紧致豪斯多夫空间。第六章证明，$X$中两个不相交的闭集可分别包含于两个不相交的开集中。利用这一事实，可证得$X$的每个准连通分支$Q$都是连通的，因而$Q$是连通分支。

1. 假设$Q = A \cup B$，其中$A$与$B$不相交、均为闭集且非空，并取不相交的开集$U \supseteq A$和$V \supseteq B$。
2. 证明关于$Q$中一点的有限多个开闭集的交集为$W \subseteq U \cup V$。
3. 证明$W \cap U$是既开又闭的，并找出矛盾。
:::

::: exercise exr:tcon-sura-bura {level=4 source=engelking1989}
Šura-Bura 引理指出：在紧致豪斯多夫空间$X$中，每个连通分支$C$都是包含它的那些既开又闭的集合的交集。

1. 从@exr:tcon-compact-quasi推导出引理。
2. 设$U$为开集，且$C \subseteq U$成立。证明存在一个既开又闭的集合$W$，且$C \subseteq W \subseteq U$成立。
3. 由此推出：完全不连通的紧致豪斯多夫空间有一组既开又闭的集合构成的基。
:::

::: exercise exr:tcon-lennes {level=4 source=lennes1911}
Lennes 称两个集合分离，是指二者互不包含于对方的闭包中；称一个集合连通，是指它不是两个非空分离集合的并集。

1. 一个子集$A$在空间$X$中按照@def:tcon-connected的意义是连通的，当且仅当它不是两个非空分离集合的并集。
2. 证明两个不相交的闭集是分离的，并且$(0, 1)$与$(1, 2)$是分离的，而$(0, 1]$与$(1, 2)$不是。
:::
