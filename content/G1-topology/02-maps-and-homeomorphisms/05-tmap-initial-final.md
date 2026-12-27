---
title: 初始拓扑与最终拓扑
---

通常，集合$X$还没有拓扑，而有一些映射$f_i \colon X \to Y_i$映入空间。要使所有$f_i$都连续，对$Y_i$中的每个开集$V$，集合$f_i^{-1}(V)$都必须是开集。给$X$加上离散拓扑就能做到，而且这是最细的拓扑。有用的选择是最粗的拓扑。

::: definition def:tmap-initial (初始拓扑)
设$X$为一个集合，设对$i \in I$中的每个取值，$f_i \colon X \to Y_i$是映入拓扑空间的映射。$X$上的**初始拓扑**是由子基$f_i^{-1}(V)$生成的拓扑，其中$i \in I$，且$V$在$Y_i$中为开集。
:::

::: lean def:tmap-initial
:::

在这个拓扑下，每个$f_i$都连续。如果$X$上的一个拓扑使所有$f_i$都连续，那么这个拓扑包含该子基，因而也包含由它生成的拓扑（@prop:tsp-subbasis-generates）。所以初始拓扑是$X$上使所有$f_i$都连续的最粗拓扑。它同样可以用来检验映入$X$的映射的连续性，如@fig:tmap-initial-final(a)所示。

::: theorem thm:tmap-initial-universal (映射到初始拓扑)
让$X$具有映射$f_i \colon X \to Y_i$的初始拓扑。一个映射$g \colon Z \to X$连续当且仅当每个复合映射$f_i \circ g$连续。
:::

::: lean thm:tmap-initial-universal
:::

@exr:tmap-initial-proof用子基判别法证明了这个定理，并表明初始拓扑是$X$上具有这一性质的唯一拓扑。反向情形考虑的是映入一个集合的映射。

::: definition def:tmap-final (最终拓扑)
设$Y$是一个集合，对$i \in I$，设$g_i \colon X_i \to Y$是从拓扑空间出发的映射。$Y$上的**终拓扑**以如下集合为其开集：若集合$V \subseteq Y$满足对每个$i$，$g_i^{-1}(V)$在$X_i$中都是开集。
:::

::: lean def:tmap-final
:::

这些集合构成一个拓扑，因为原像保持并集和有限交集，并且$g_i^{-1}(\varnothing) = \varnothing$和$g_i^{-1}(Y) = X_i$。每个$g_i$都连续。如果对于$Y$上的一个拓扑$\mathcal{T}$，所有$g_i$都连续，那么每个满足$V \in \mathcal{T}$的集合的预像都是开集，因而它在最终拓扑中是开集。所以最终拓扑是$Y$上使所有$g_i$都连续的最细拓扑。

::: theorem thm:tmap-final-universal (从最终拓扑出发的映射)
设$Y$具有映射$g_i \colon X_i \to Y$的最终拓扑。映射$h \colon Y \to Z$连续，当且仅当每个复合映射$h \circ g_i$都连续。
:::

::: proof
若$h$连续，则由@prop:tmap-composition，每个$h \circ g_i$都连续。反之，设每个$h \circ g_i$都连续，并设$W$是$Z$中的开集。那么对每个$i$，$g_i^{-1}(h^{-1}(W)) = (h \circ g_i)^{-1}(W)$在$X_i$中都是开集。由终拓扑的定义，$h^{-1}(W)$在$Y$中是开集。
:::

::: lean thm:tmap-final-universal
:::

::: figure fig:tmap-initial-final {fig=g1-tmap-initial-final width=0.85}
(a) $X$具有映射族$f_i$的初拓扑，并且当每个虚线复合映射$f_i \circ g$都连续时，$g$连续。(b) $Y$具有映射族$g_i$的终拓扑，并且当每个虚线复合映射$h \circ g_i$都连续时，$h$连续。
:::

第三章就是这样构造新空间的。对于$A \subseteq X$，包含映射$A \to X$的初始拓扑的开集是$U \cap A$，即@sec:tmap-building的子空间拓扑。空间$X_i$的积空间带有由到各个因子的投影所确定的初始拓扑。$X$按等价关系得到的商空间带有由把每个点送到其等价类的映射所确定的最终拓扑。

::: check chk:tmap-initial-final
1. 设$f \colon X \to \mathbb{R}$是定义在集合$X$上的一个映射。描述$f$的初始拓扑中的开集。
2. 设映射$f \colon \mathbb{R} \to \{ 0, 1 \}$在$f(x) = 0$处取值为$x < 0$，在$x \ge 0$处取值为$f(x) = 1$。求$f$在$\{ 0, 1 \}$上的最终拓扑。
3. 在$X$上，空映射族的初始拓扑是什么？空映射族的最终拓扑又是什么？
:::
