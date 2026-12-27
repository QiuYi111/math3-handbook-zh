---
title: 超越度量空间的巴拿赫定理
---

@def:baire-space的条件仅使用开集和稠密集。因此它在每个拓扑空间中都有意义，从现在起，若每个可数个稠密开集的交集仍是稠密的，则称该拓扑空间为Baire空间。由@cor:cplt-baire可知，每个完全可度量的空间都是Baire空间。第二类空间没有度量。

::: lemma lem:cplt-lch-closures (小的紧闭包)
设$X$为局部紧致豪斯多夫空间，设$W$是$X$中的开集，且$x \in W$。则存在一个开集$V$，使得$x \in V$，$\overline{V}$为紧集且$\overline{V} \subseteq W$。
:::

::: proof
一点紧化$X^*$是一个紧的豪斯多夫空间（@thm:tcpt-one-point），因此由@thm:sax-compact-normal知它是正规的，其点都是闭集。集合$W$在$X^*$中是开集。所以存在$X^*$中的一个开集$V$，满足$x \in V$且其在$X^*$中的闭包包含于$W$；我们可以取$V \subseteq W$，因此$V$在$X$中是开集。它在$X^*$中的闭包是紧空间的一个闭子集，故是紧的，并且位于$X$内。因此它也是$V$在$X$中的闭包。
:::

::: lean lem:cplt-lch-closures
:::

::: theorem thm:cplt-baire-lch (局部紧空间的贝尔定理)
每个局部紧致的豪斯多夫空间都是贝尔空间。
:::

::: proof
设$U_1, U_2, \dots$是$X$中的稠密开集，并设$W$是一个非空开集。我们找到$W$中属于$\bigcap_n U_n$的一个点。集合$W \cap U_1$是开集且非空，因为$U_1$是稠密的。由@lem:cplt-lch-closures可知，存在一个非空开集$V_1$，使得$\overline{V_1}$是紧的且$\overline{V_1} \subseteq W \cap U_1$。给定$V_n$，集合$V_n \cap U_{n + 1}$是开集且非空，我们选取一个非空开集$V_{n + 1}$，使得$\overline{V_{n + 1}} \subseteq V_n \cap U_{n + 1}$（@fig:cplt-baire-lch）。闭集$\overline{V_n}$都是非空的，并且一个包含下一个，它们都位于紧集$\overline{V_1}$中。其中有限个的交集是最小的那个，因而非空。因此由@thm:tcpt-fip可知，它们有一个公共点$p$。于是$p \in \overline{V_1} \subseteq W$，且对每个$n$都有$p \in \overline{V_{n + 1}} \subseteq U_{n + 1}$，并且$p \in U_1$。
:::

::: lean thm:cplt-baire-lch
:::

::: figure fig:cplt-baire-lch {fig=g1-cplt-baire-lch width=0.75}
@thm:cplt-baire-lch的证明。每个开集$V_{n + 1}$的闭包是紧的，并且包含在$V_n \cap U_{n + 1}$中，而稠密开集$U_{n + 1}$避开了图中画出的曲线。这里用紧性代替完备性：嵌套的闭包有公共点$p$。
:::

证明与@thm:baire-category的证明相同，只是用紧性代替了完备性。这两类空间是不同的。紧的豪斯多夫空间$[0, \omega_1]$和$[0, 1]^{\mathbb{R}}$都是贝尔空间，但都不可度量化；而波兰空间$\mathcal{N}$不是局部紧的（@chk:cplt-polish）。下面是在没有度量的空间中应用该定理的一例。

::: proposition prop:cplt-countable-lch (可数的局部紧空间)
非空的、可数的、局部紧的豪斯多夫空间有孤立点。可数的、局部紧的豪斯多夫拓扑群是离散的。
:::

::: proof
设$X = \{ x_1, x_2, \dots \}$。每个点都是闭集，因为$X$是豪斯多夫空间。如果没有孤立点，那么每个集合$X \setminus \{ x_n \}$都是开集且稠密，而它们的交集为空。这与@thm:cplt-baire-lch矛盾。对于群$G$，存在某个$\{ g \}$是开集。对每个$h \in G$，映射$x \mapsto h g^{-1} x$是$G$上的同胚，它把$g$映为$h$，所以$\{ h \}$是开集。
:::

::: lean prop:cplt-countable-lch
:::

所以，没有孤立点的$\mathbb{Q}$不是局部紧空间；赋予子空间拓扑的群$\mathbb{Q}/\mathbb{Z}$也不是局部紧空间。空间$\mathbb{Q}$同样不是贝尔空间：上面的证明原样适用于它。

::: check chk:cplt-baire
1. 这个空间$[0, \omega_1)$是博雷尔空间吗？（每个区间$[0, \alpha]$带有$\alpha < \omega_1$都是紧致且开的。）
2. 在@thm:cplt-baire-lch的证明中，哪里用到了集合$U_n$是开集这一条件？
3. 一个可数的紧致豪斯多夫空间，其中恰好有一个点不是孤立点。
:::
