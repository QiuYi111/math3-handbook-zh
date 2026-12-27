---
title: 练习
---

::: exercise exr:cplt-which-gdelta {level=1}
下列$\mathbb{R}$的子集哪些是$G_\delta$集？哪些是完全可度量的？

1. $[0, 1)$.
2. $\mathbb{Z}$.
3. $\{ 1/n : n \ge 1 \}$.
4. $\mathbb{Q} \cap [0, 1]$.
:::

::: exercise exr:cplt-sqrt2 {level=1}
求$\sqrt{2} - 1$的前三个部分商，以及@thm:cplt-nn-irrationals中满足$\Phi(x) = \sqrt{2} - 1$的点$x \in \mathcal{N}$。
:::

::: exercise exr:cplt-discrete-uniformity {level=1}
设$X$是一个集合，其上赋予由所有包含$\Delta_X$的集合组成的均匀结构。$X$上的哪些滤子是柯西滤子？$X$是完备的吗？
:::

::: exercise exr:cplt-interval-metric {level=2}
设$U = (0, 1)$是$\mathbb{R}$中的集合。写出@thm:cplt-open-subset的度量$\rho$，并计算$\rho(2^{-n}, 2^{-n - 1})$。证明序列$2^{-n}$在$\rho$下不是柯西序列。
:::

::: exercise exr:cplt-closed-polish {level=2}
证明：波兰空间的闭子集和开子集都是波兰空间。证明：没有孤立点的非空波兰空间是不可数的。
:::

::: exercise exr:cplt-product-polish {level=2}
设$X_1, X_2, \dots$是波兰空间。证明：当每个$d_n$都完备时，@thm:metz-countable-product的度量$D$是完备的，并且$\prod_n X_n$是波兰空间。
:::

::: exercise exr:cplt-open-baire {level=2}
证明：贝尔空间的开子空间是贝尔空间。贝尔空间的闭子空间总是贝尔空间吗？考虑$\mathbb{R}^2$的子空间$(\mathbb{Q} \times \{ 0 \}) \cup (\mathbb{R} \times (0, 1))$中的$\mathbb{Q} \times \{ 0 \}$。
:::

::: exercise exr:cplt-lean {level=2 lean=true}
在 Lean 与 Mathlib 中，证明：在贝尔空间中，可数个稠密开集的交集是稠密的；并且波兰空间的$G_\delta$子集是波兰空间。打印证明所使用的公理。
:::

::: lean exr:cplt-lean
:::

::: exercise exr:cplt-uniform-topology {level=3}
设$X$是均匀空间。如果对某个周围$U$有$U[x] \subseteq N$，就称$N$为$x$的邻域。

1. 证明：是自身每个点的邻域的集合$O$构成一个拓扑。
2. 证明：对每个周围$U$，点$x$都在$U[x]$的内部。（取$V$，使$V \circ V \subseteq U$。）
3. 由此推出：在此拓扑中，点$x$的邻域正是上面定义的集合。
:::

::: exercise exr:cplt-nn-sigma-compact {level=3}
1. 证明：$K \subseteq \mathcal{N}$是紧致的，当且仅当它是闭集，并且存在$b \in \mathcal{N}$，使对所有$x \in K$和所有$n$都有$x_n \le b_n$。
2. 证明$\mathcal{N}$不是可数个紧集的并集。（证明紧集的内部为空，并利用@cor:cplt-baire。）
:::

::: exercise exr:cplt-irrationals-nn {level=3}
证明$\mathbb{P}$同胚于$\mathbb{Z} \times (\mathbb{P} \cap (0, 1))$，也同胚于$\mathcal{N}$。提示：$x \mapsto (\lfloor x \rfloor, x - \lfloor x \rfloor)$。
:::

::: exercise exr:cplt-cantor-nn {level=3}
设$C = \{ 0, 1 \}^{\mathbb{N}}$，并设$C_\infty$是其子集，由含无穷多个项等于$1$的序列组成。证明$C_\infty$是$C$的$G_\delta$集，且把$x \in \mathcal{N}$映到序列$0^{x_0} 1 \, 0^{x_1} 1 \, 0^{x_2} 1 \dots$的映射是从$\mathcal{N}$到$C_\infty$的同胚。这里$0^k$是$k$个零组成的块。
:::

::: exercise exr:cplt-alexandroff-paper {level=4 source=alexandroff1924cr}
亚历山大罗夫1924年的笔记证明了@thm:cplt-alexandrov对可分空间成立，豪斯多夫同年发表的论文去掉了这一条件[@hausdorff1924]。用本章的语言表述笔记中的结果。证明@thm:cplt-alexandrov时用到了可分性吗？证明该结果对$F_\sigma$集不成立：给出一个波兰空间的$F_\sigma$子集，它不是完全可度量的。
:::

::: exercise exr:cplt-weil-paper {level=4 source=weil1937}
魏伊的书对均匀空间证明了一些结果，以前作者只用度量证明过这些结果。证明其中两个：完备均匀空间的闭子集是完备的；拓扑为豪斯多夫拓扑的均匀空间中，完备子集是闭集。
:::

::: exercise exr:cplt-baire-thesis {level=4 source=baire1899}
贝尔的论文表明：区间上连续函数的逐点极限，在稠密集的点处连续。对贝尔空间$X$证明这一点。设$f_n \colon X \to \mathbb{R}$是连续函数，且对每个$x$都有$f_n(x) \to f(x)$。

1. 对于$\varepsilon > 0$和$N$，证明$F_N = \{ x : |f_m(x) - f_n(x)| \le \varepsilon \text{ for all } m, n \ge N \}$是闭集，并且集合$F_N$覆盖$X$。
2. 证明：集合$F_N$的内部的并$O_\varepsilon$是稠密开集，并且$O_\varepsilon$的每个点都有一个邻域，使得$f$在该邻域上的变化不超过$3 \varepsilon$。
3. 推出$f$在$\bigcap_k O_{1/k}$的每一点都连续。
:::
