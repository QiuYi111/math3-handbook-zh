---
title: 练习
---

::: exercise exr:tsp-five-families {level=1}
下列各族中，哪些是拓扑？

1. 在$\mathbb{R}$上：$\varnothing$、$\mathbb{R}$以及射线$(a, \infty)$。
2. 在$\mathbb{R}$上：$\varnothing$、$\mathbb{R}$以及射线$[a, \infty)$。
3. 在$\mathbb{N}$上：$\varnothing$以及包含$0$的集合。
4. 在$\mathbb{N}$上：$\mathbb{N}$以及有限集。
5. 在$\mathbb{Z}$上：满足以下条件的集合$U$：对每个$n \in U$，都有$-n \in U$。
:::

::: exercise exr:tsp-two-points {level=1}
列出集合 $\{a, b\}$上的所有拓扑。其中哪些是可度量化的？
:::

::: exercise exr:tsp-cofinite-closure {level=1}
给$\mathbb{Z}$赋予余有限拓扑。求偶数集、$\{0, 1, 2\}$和$\mathbb{Z} \setminus \{0\}$的闭包、内部和边界。
:::

::: exercise exr:tsp-order-nat {level=1}
1. 证明$\mathbb{N}$上的序拓扑是离散拓扑。
2. 设$[0, \omega] = \mathbb{N} \cup \{\omega\}$，其中对每个$n \in \mathbb{N}$都有$n < \omega$，并赋予它序拓扑。证明每个$\{n\}$都是开集，$\{\omega\}$不是开集，且$n \to \omega$。
:::

::: exercise exr:tsp-closure-union {level=2}
设$X$是一个拓扑空间。

1. 证明 $\overline{A \cup B} = \overline{A} \cup \overline{B}$ 与 @prop:tsp-closure-limit-points。
2. 证明：对无限族，并集的闭包包含各闭包的并集，并在$\mathbb{R}$中找一个两者不相等的例子。
3. 证明 $\overline{A \cap B} \subseteq \overline{A} \cap \overline{B}$，并找出两个集合不同的例子。
:::

::: exercise exr:tsp-cofinite-sequences {level=2}
给$\mathbb{N}$赋予余有限拓扑。

1. 证明：如果序列中没有任何值出现无穷多次，那么该序列收敛到每一个点。
2. 求序列$0, 1, 0, 2, 0, 3, \dots$的极限。
:::

::: exercise exr:tsp-product-order {level=2}
设$\mathcal{B}$是$X$的一个基，$\mathcal{C}$是$Y$的一个基。

1. 证明：满足$B \in \mathcal{B}$和$C \in \mathcal{C}$的集合$B \times C$在$X \times Y$上构成一个基。
2. 以开区间作为$\mathcal{B}$和$\mathcal{C}$，证明这个基生成$\mathbb{R}^2$的标准拓扑。
:::

::: exercise exr:tsp-sorgenfrey {level=2}
1. 证明 $[a, b)$ 在 $\mathbb{R}_{\ell}$ 中是闭集，因此 $\mathbb{R}_{\ell}$ 是两个不相交的非空开集 $(-\infty, 0)$ 和 $[0, \infty)$ 的并集。
2. 证明$1/n \to 0$在$\mathbb{R}_{\ell}$中成立，并且$-1/n$在$\mathbb{R}_{\ell}$中不收敛。
:::

::: exercise exr:tsp-minimal-basis {level=2}
设$X$为有限空间，$U_x$是它最小的开集。证明$X$的每个基都包含每个$U_x$，因此这些集合$U_x$构成最小的基。
:::

::: exercise exr:tsp-interior-axioms {level=3}
设$i$是$X$的所有子集上的映射，满足$i(X) = X$、$i(A) \subseteq A$、$i(i(A)) = i(A)$和$i(A \cap B) = i(A) \cap i(B)$。证明$X$上恰好有一个拓扑，其内部映射为$i$。
:::

::: exercise exr:tsp-seven {level=3}
设$i$为拓扑空间中的内部映射，$c$为闭包映射。

1. 证明 $icic = ic$ 和 $cici = ci$。
2. 证明：$i$和$c$从集合$A$至多产生七个集合：$A$、$iA$、$cA$、$icA$、$ciA$、$iciA$和$cicA$。
3. 对于集合$A$中的@thm:tsp-fourteen，找出七个集合，并说明它们互不相同。
:::

::: exercise exr:tsp-fourteen-distinct {level=3}
证明集合$A$与@thm:tsp-fourteen在闭包和补集运算下恰好得到14个集合。
:::

::: exercise exr:tsp-kuratowski-paper {level=4 source=kuratowski1922a}
库拉托夫斯基1922年的论文以欧几里得空间中点集的四个性质@def:tsp-kuratowski作为公理。

1. 由这四个性质证明$c$保持包含关系，并且$c(A) \setminus c(B) \subseteq c(A \setminus B)$。
2. 阅读论文中关于十四个集合的部分，并把其中的证明与@thm:tsp-fourteen的证明作比较。
:::

::: exercise exr:tsp-hausdorff-axioms {level=4 source=hausdorff1914}
豪斯多夫给集合$X$中的每个点$x$指定一族集合$U_x$，即它的邻域，并给出三条公理。(A) 每个$U_x$都包含$x$，且$x$至少有一个$U_x$。(B) $x$的两个邻域包含$x$的第三个邻域。(C) 若$y \in U_x$，则存在一个$U_y \subseteq U_x$。

1. 证明所有点的邻域构成$X$上的一个基。
2. 证明：在它们生成的拓扑中，集合$N$是点$x$在@def:tsp-neighbourhood意义下的邻域，当且仅当它包含某个$U_x$。
3. 豪斯多夫的第四公理（D）要求两个点有不相交的邻域。从本章中找出一个不满足该公理的空间。
:::

::: exercise exr:tsp-count-compute {level=2 compute=true}
使用@alg:tsp-count和@alg:tsp-orbit中的程序。

1. 计算$n \le 6$个点上的拓扑个数，并与@fig:tsp-count比较。
2. 计算集合$U_x$互不相同的那些拓扑的个数。证明这些拓扑对应于$n$个点上的偏序。
3. 对每个$n \le 6$，求一个集合在闭包和补集运算下的最大轨道。
4. 在七个点构成的空间中，找一个集合，使其轨道包含14个集合。
:::

::: exercise exr:tsp-lean {level=2 lean=true}
在 Mathlib 中，`IsOpen s`表示集合`s`是开集，`nhds x`是`x`的邻域族，`closure s`是闭包。在 Lean 中证明：一个集合是开集，当且仅当它是其每个点的邻域；并且$\overline{A \cup B} = \overline{A} \cup \overline{B}$。
:::

::: lean exr:tsp-lean
:::
