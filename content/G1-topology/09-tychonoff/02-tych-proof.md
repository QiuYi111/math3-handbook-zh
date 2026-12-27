---
title: 一个使用超滤子的证明
---

证明用超滤子（@thm:fil-compact-ultrafilters）来检验紧致性：一个空间是紧致的，当且仅当它上面的每个超滤子都收敛。对乘积空间，还需要一个事实：在乘积空间中收敛等价于在每个坐标上收敛。设$p_i \colon \prod_j X_j \to X_i$为投影映射，设$p_i(\mathcal{F})$为@eq:fil-image-filter的像滤子。

::: lemma lem:tych-projection (乘积中的收敛性)
$\prod_i X_i$上的一个滤子$\mathcal{F}$收敛于$x$，当且仅当对每个$i$都有$p_i(\mathcal{F}) \to x_i$。
:::

::: proof
每个$p_i$都是连续的，因此$\mathcal{F} \to x$由@thm:fil-closure-filters的第2部分得到$p_i(\mathcal{F}) \to x_i$。对于逆命题，设$N$是$x$的一个邻域。它包含一个以$x$为中心的基本开集$B = \prod_i U_i$，对于$i$在有限集$\{ i_1, \dots, i_n \}$之外的部分有$U_i = X_i$。每个$U_{i_k}$都是$x_{i_k}$的邻域，所以它属于$p_{i_k}(\mathcal{F})$，且$p_{i_k}^{-1}(U_{i_k}) \in \mathcal{F}$。这些$n$集合的交集是$B$，所以$B \in \mathcal{F}$，进而$N \in \mathcal{F}$。因此$\mathcal{F} \to x$。
:::

::: lean lem:tych-projection
:::

基本开集只涉及有限多个坐标，这是证明的关键：滤子对有限交封闭，对无限交不封闭。在盒拓扑下，该引理不成立，定理也不成立（@prop:tych-box）。

## 证明

::: proof (证明@thm:tych-tychonoff)
设$X = \prod_i X_i$，其中每个$X_i$都是紧致的；设$\mathcal{U}$是$X$上的超滤子。对每个$i$，由@prop:fil-image-ultrafilter可知，像$p_i(\mathcal{U})$是$X_i$上的超滤子。空间$X_i$是紧致的，所以由@thm:fil-compact-ultrafilters可知$p_i(\mathcal{U})$收敛。对每个$i$，取$p_i(\mathcal{U})$的一个极限$x_i$，并令$x = (x_i)_{i \in I}$。那么对每个$i$都有$p_i(\mathcal{U}) \to x_i$，所以由@lem:tych-projection可知$\mathcal{U} \to x$。每个超滤子都在$X$上收敛，所以由@thm:fil-compact-ultrafilters可知$X$是紧致的。
:::

@fig:tych-projections展示了三个因子的情形。乘积上的超滤子用它的若干集合画出，这些集合向点$x$收缩。每个投影把这些集合映到像超滤子的集合，这些集合向$x_i$收缩。

::: figure fig:tych-projections {fig=g1-tych-projections width=0.9}
超滤子$\mathcal{U}$画在三个区间的乘积上，表现为一叠方盒。投影把它映成各因子区间上的一叠区间，分别向极限$x_1$、$x_2$和$x_3$收缩。点$x = (x_1, x_2, x_3)$是$\mathcal{U}$的极限。
:::

## 何处涉及选择

证明在两个地方用到选择公理，如@fig:tych-proof-map所示。

1. @thm:fil-compact-ultrafilters的检验：每个超滤子都收敛的空间是紧致的。证明用超滤子引理（@thm:club-ultrafilter-exists）把滤子扩充成超滤子，而F3用Zorn引理证明了超滤子引理。
2. 极限的选取$x_i$。紧空间不一定是Hausdorff空间，所以$p_i(\mathcal{U})$可能有多个极限；证明要同时在每个因子中各选一个。这是为非空集合族选取元素的选择函数。

::: figure fig:tych-proof-map {fig=g1-tych-proof-map width=0.95}
Tychonoff定理的证明步骤。图中标出的两步用到选择公理：检验紧致性时用的超滤子引理，以及每个因子中极限的选取。当各因子都是Hausdorff空间时，极限唯一，第二步不需要选择。
:::

当每个$X_i$都是Hausdorff空间时，由@thm:fil-closure-filters的第3部分可知，每个$p_i(\mathcal{U})$恰有一个极限，所以点$x$无需选择即可定义。此时乘积也是Hausdorff空间。

::: proposition prop:tych-hausdorff-product (豪斯多夫空间的乘积)
hausdorff空间的积是hausdorff空间。
:::

::: proof
设$x \ne y$是$\prod_i X_i$中的两个不同点。那么对某个$i$有$x_i \ne y_i$。在$X_i$中取不相交的开集$U \ni x_i$和$V \ni y_i$。集合$p_i^{-1}(U)$和$p_i^{-1}(V)$是开集，互不相交，且分别包含$x$和$y$。
:::

::: lean prop:tych-hausdorff-product
:::

所以对紧致Hausdorff空间，这个证明只用超滤子引理。这比选择公理弱；第3节将指出，定理的这一情形与超滤子引理等价。

::: check chk:tych-proof
1. 兰兰证明@lem:tych-projection时用到了“基本开集只限制有限多个坐标”这一点，是用在何处？
2. 设每个$X_i$都带平凡拓扑（indiscrete topology）。$p_i(\mathcal{U})$的极限是什么？证明可以选取多少个点$x$？
3. 当每个$X_i$都是Hausdorff空间时，为什么证明中的极限点$x$是唯一的？
:::
