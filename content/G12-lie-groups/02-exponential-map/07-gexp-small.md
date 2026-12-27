---
title: 没有小子群
---

圆有很多有限子群，但只有$\{1\}$留在$1$附近。若$z = e^{i\theta}$且$0 < |\theta| < 120^\circ$，就把角加倍，直到它至少达到$120^\circ$。此时它还不到$240^\circ$，所以$z$的幂落在弧$|\theta| < 120^\circ$之外。这个论证在每个李群中都成立。如果$e$的某个邻域除了$\{e\}$以外不含任何子群，就称该拓扑群为**无小子群的群**。

::: proposition prop:gexp-no-small-subgroups (李群没有小子群。) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
每一个李群都是一个没有小子群的群。
:::

::: proof
设$\exp$在$\mathfrak{g}$的开球$B_{2\rho}$上是单射，且是从该球到某个开集上的同胚。令$U = \exp B_\rho$，并设$g = \exp X \in U$且$X \ne 0$。取满足$2^m |X| < \rho$的最大整数$m \ge 0$。则$\rho \le 2^{m + 1} |X| < 2\rho$。所以$g^{2^{m + 1}} = \exp(2^{m + 1} X)$是$B_{2\rho}$中一个位于$B_\rho$之外的点（@fig:gexp-small）的像，从而它不在$U$中。因此$U$内没有包含$g$的子群。
:::

::: figure fig:gexp-small {fig=g12-gexp-small width=0.75}
一个第一类坐标下的邻域 $U = \exp B_\rho$。二倍作用将每个元素（除 $e$ 外）从 $U$ 中移出，并将其映射到 $B_\rho$ 与 $B_{2\rho}$ 之间的环中，其中 $\exp$ 仍为单射。
:::

::: example ex:gexp-small-subgroups (两个有小子群的紧群)
1. 设$G = \prod_{k \ge 1} S^1$，带乘积拓扑，它是一个紧群。$e$的邻域只对有限多个因子提条件。所以它包含由所有满足$z_1 = \dots = z_N = 1$的$(z_k)$组成的子群，其中$N$为某个值。
2. 设$G = \mathbb{Z}_p$为 p 进整数的加法群（@def:cmpl-p-adic-numbers）。球$p^m \mathbb{Z}_p$都是子群，它们构成$0$的邻域基。

所以这两个群都不是李群。对这些小子群取商，得到的是李群：$T^N$和有限群$\mathbb{Z}_p/p^m\mathbb{Z}_p$。
:::

## 希尔伯特第五问题

1900年，希尔伯特问：如果不假设函数可微，李的变换群理论能建立到什么程度[@hilbert1902b]？对于作用在自身上的群，问题就是：哪些拓扑群是李群？

::: theorem thm:gexp-gleason-yamabe (Gleason 与 Yamabe) {lean="none: the proof needs the structure theory of locally compact groups, which Mathlib does not have"}
设$G$是一个局部紧致豪斯多夫拓扑群。

1. 对$e$的每个邻域$U$，存在$G$的开子群$G'$和$G'$的紧正规子群$K \subseteq U$，使得$G'/K$是李群。
2. 如果$G$的拓扑具有可数基且没有小子群，则$G$是李群。
3. 如果$G$是拓扑流形，则$G$是李群。
:::

我们陈述该定理但不加证明。证明见[@tao2014第5章]，本卷后面的证明都不用到它。第2部分由第1部分和@thm:gexp-continuous-smooth推出。取$U$，使它除了$\{e\}$以外不含子群。则$K = \{e\}$，且开子群$G'$是李群。对$g \in G$，由$g$共轭是开子群$G' \cap g^{-1} G' g$到$G'$的连续同态，因此是光滑的。所以把$G'$的坐标图移到陪集$gG'$上，就使$G$成为李群。

两个后续结果用到了这些思想，下面用文字说明。群中的一个有限集合$A$，若满足$e \in A$和$A = A^{-1}$，就称为近似群，如果乘积$ab$中满足$a, b \in A$的元素能被$A$的有界个平移覆盖。布雷亚尔、格林和陶证明，这样的集合在相差有界因子的意义下由有限群和幂零群构成[@breuillardgreentao2012]。他们的证明先取极限得到局部紧群，在其中用到格利森和山边的定理。其次，设一个局部紧群忠实作用在$3$维连通流形上。帕登证明该群是李群[@pardon2013]。对每个维数，这都是希尔伯特-史密斯猜想。一份日期为2026年9月23日的OpenAI预印本声称给出了证明[@openai2026ab]。写作时尚未经过同行评审，本章未使用该结果。

::: check chk:gexp-small
1. 闭弧$|\theta| \le 120^\circ$在$S^1$中所包含的子群，除了$\{1\}$之外还有别的吗？
2. $\mathbb{Q}$具有$\mathbb{R}$拓扑是否是一个没有小子群的群？它是否是局部紧致的？
3. 对$G = \mathbb{Z}_p$及其邻域$U = p^m \mathbb{Z}_p$，求@thm:gexp-gleason-yamabe第1部分中的群$G'$和$K$。
:::
