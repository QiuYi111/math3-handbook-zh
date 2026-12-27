---
title: 其他证明与选择公理的代价
---

Tychonoff定理有多种证明，每一种都用到选择公理。本节给出第二种证明（用子基），然后说明为什么任何证明都绕不开选择。

## Alexander 子基引理

检验紧致性需要考察所有开覆盖。J. W. Alexander在1939年证明，只用子基中的集合构成的覆盖就已足够[@alexander1939]。

::: theorem thm:tych-alexander (Alexander 子基引理)
设$\mathcal{S}$是$X$的拓扑的一个子基（@def:tsp-subbasis）。如果$X$的每个由$\mathcal{S}$中集合构成的覆盖都有有限子覆盖，那么$X$是紧致的。
:::

证明用到Zorn引理（@thm:cho-zorn）。假设$X$不是紧致的。在没有有限子覆盖的$X$的开覆盖中，Zorn引理给出一个极大的覆盖$\mathcal{C}$。$\mathcal{C}$中属于$\mathcal{S}$的集合不能覆盖$X$；它们遗漏的一个点可导出$\mathcal{C}$的一个有限子覆盖。详见@exr:tych-alexander-proof。

乘积拓扑有一个子基，由各集合$p_i^{-1}(U)$组成，其中$U$是$X_i$中的开集。用这个子基，引理给出@thm:tych-tychonoff的第二种证明。

::: proof (@thm:tych-tychonoff的第二种证明)
设$\mathcal{C}$是由子基集合构成的$\prod_i X_i$的一个覆盖。对每个$i$，令$\mathcal{C}_i$为满足$p_i^{-1}(U) \in \mathcal{C}$的开集$U \subseteq X_i$构成的族。假设没有$\mathcal{C}_i$覆盖$X_i$。那么对每个$i$，取一点$x_i \in X_i$，它不属于$\mathcal{C}_i$中的任何集合。点$x = (x_i)$不属于$\mathcal{C}$中的任何集合，这与覆盖矛盾。所以某个$\mathcal{C}_i$覆盖$X_i$。由于$X_i$紧致，$\mathcal{C}_i$中有限个成员$U_1, \dots, U_n$覆盖$X_i$，于是$p_i^{-1}(U_1), \dots, p_i^{-1}(U_n)$覆盖整个乘积。由@thm:tych-alexander可知乘积是紧致的。
:::

::: lean thm:tych-alexander
:::

这里选择公理又用了两次：一次在Zorn引理中，一次在选取点$x_i$时。

第三种证明用网。每个网都有泛子网（@exr:fil-universal-subnet），而一个空间是紧致的，当且仅当其中的每个泛网都收敛。映射下泛网的像仍是泛网，所以它在每个紧致因子上的投影都收敛。由@lem:tych-projection和@thm:fil-nets-filters的第1部分可知，该泛网在乘积中收敛。这就是用网的语言写出的超滤子证明。

## Tychonoff 定理推出选择公理

1950年，J. L. Kelley证明了该定理无法不用选择公理来证明[@kelley1950]。我们在ZF中工作，即F3的公理去掉选择公理。

::: theorem thm:tych-kelley (凯利定理)
假设紧空间的每个乘积都是紧致的。那么每个非空集合族$(X_i)_{i \in I}$都有选择函数。
:::

::: proof
固定一点$\infty$，它不属于任何$X_i$。令$Y_i = X_i \cup \{ \infty \}$，并规定$Y_i$的开集为$\emptyset$、$\{ \infty \}$以及补集有限的集合。这些集合构成一个拓扑。空间$Y_i$是紧致的：在任一开覆盖中，包含点$X_i$的成员有有限补集，再加有限个成员就能把它覆盖。集合$X_i$是闭集，因为它的补集$\{ \infty \}$是开集。

乘积$Y = \prod_i Y_i$无需选择就非空，因为它包含坐标为全$\infty$的点。由假设，$Y$是紧致的。集合$F_i = p_i^{-1}(X_i)$在$Y$中都是闭集。它们具有有限交性质：对指标$i_1, \dots, i_n$，只需对$k = 1, \dots, n$选取$x_k \in X_{i_k}$，这只需有限次选择。坐标$x_k$取在$i_k$处、其余坐标取$\infty$的点属于$F_{i_1} \cap \dots \cap F_{i_n}$。由@thm:tcpt-fip可知，所有$F_i$的交集非空。其中一点$y$对每个$i$都有$y_i \in X_i$，所以$i \mapsto y_i$是选择函数。
:::

@fig:tych-kelley画出了这个证明中的各个空间。每个闭集$F_i$包含这样的点：其坐标$i$是真正作出的选择；这些闭集的交集包含选择函数。

::: figure fig:tych-kelley {fig=g1-tych-kelley width=0.85}
Kelley的空间$Y_i = X_i \cup \{ \infty \}$对应四个指标，每个集合$X_i$画在自己的一行。虚线路径取$X_1$和$X_2$中的点，其他各行取点$\infty$，所以它落在$F_1 \cap F_2$中。实线路径在每一行$X_i$各取一点：它落在所有集合$F_i$中，因此是选择函数。
:::

空间$Y_i$不是Hausdorff空间，因为当$X_i$是无穷集时，任何包含$X_i$中一点的开集都与另一个这样的开集相交。这并非偶然。在ZF中，Tychonoff定理对紧致Hausdorff空间的情形与超滤子引理等价，而超滤子引理推不出选择公理。这两个事实我们不证明。下表列出本章各命题的代价。

| 命题 | 在ZF公理系统中需要的原理 |
| --- | --- |
| 有限个紧空间的乘积是紧致的 | 无 |
| 紧致Hausdorff空间的乘积是紧致的 | 超滤子引理，且与该引理等价 |
| 紧空间的乘积是紧致的 | 选择公理，且与之等价 |
| 有限离散空间的乘积（如$\{ 0, 1 \}^J$）是紧致的 | 超滤子引理 |

::: check chk:tych-choice
1. 在第二种证明中，点$x_i$是怎样选出的？为什么需要选择？
2. 在凯利的证明中，点$x_k$的选择为何不需要选择公理？
3. 证明Kelley空间$Y_i$的闭集是$\emptyset$、$Y_i$、$X_i$以及有限集，从而$Y_i$中每个点都是闭集。
:::
