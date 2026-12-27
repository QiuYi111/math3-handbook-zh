---
title: 紧致性的其他形式
---

在度量空间中，N3证明了用覆盖定义的紧致性和用序列定义的紧致性等价（@thm:cpt-sequential-equivalence）。在拓扑空间中，两者不同，另有两种形式介于两者之间。

::: definition def:tcpt-limit-point-compact (极限点紧致空间)
一个拓扑空间$X$称为**极限点紧致的**，如果$X$的每个无限子集在$X$中都有一个极限点。
:::

::: lean def:tcpt-limit-point-compact
:::

::: definition def:tcpt-countably-compact (可数紧致空间)
一个拓扑空间$X$称为**可数紧致的**，如果$X$的每个可数开覆盖都有一个有限子覆盖。
:::

::: lean def:tcpt-countably-compact
:::

一个空间是序列紧致的，如果其中的每个序列都有一个收敛的子序列，如@def:cpt-sequentially-compact所述，收敛按@def:tsp-convergence的意义理解。

::: theorem thm:tcpt-variants (紧致性的形式)
设$X$是一个拓扑空间。

1. 如果$X$是紧致或序列紧致的，那么$X$是可数紧致的。
2. 如果$X$是可数紧致的，则$X$是极限点紧致的。
3. 若$X$是豪斯多夫空间且极限点紧致，则$X$是可数紧致的。
4. 如果$X$是度量空间，则四种形式一致。
:::

::: proof
1. 由定义可知，紧致空间是可数紧致的。设$X$是序列紧致的，并设$U_1, U_2, \dots$是没有有限子覆盖的开覆盖。选取$x_n \notin U_1 \cup \dots \cup U_n$。某个子序列$(x_{n_k})$收敛于点$x$，并且对某个$N$有$x \in U_N$。于是当$k$充分大时，有$x_{n_k} \in U_N$。但对$n_k \ge N$，点$x_{n_k}$不在$U_N$中。
2. 设$A$为一个没有极限点的无穷集。取$A$中的互异点$b_1, b_2, \dots$，并令$B$为这些点的集合。则$B$也无极限点，因此是闭集，且每个$b_n$都有一个开集$V_n$，使得$V_n \cap B = \{ b_n \}$。集合$X \setminus B$与$V_1, V_2, \dots$构成一个可数的开覆盖，且其中任意有限部分都无法覆盖$B$。
3. 设$U_1, U_2, \dots$是没有有限子覆盖的开覆盖，并像之前一样选取$x_n \notin U_1 \cup \dots \cup U_n$。每个点都落在某个$U_N$中，于是它与所有$n \ge N$的$x_n$都不同。因此没有任何点等于无穷多项，点$x_n$组成的集合$A$是无限的。设$x$是$A$的一个极限点，取$N$使得$x \in U_N$。有限集$F = \{ x_1, \dots, x_{N - 1} \} \setminus \{ x \}$是闭集，因为在豪斯多夫空间中点是闭集。所以$U_N \setminus F$是$x$的一个开邻域，并且除$x$外不包含$A$中的任何点。这对$A$的极限点来说是不可能的。
4. 由@thm:cpt-sequential-equivalence及第1、2部分可知，只需证明：极限点紧致的度量空间是序列紧致的。如果序列中某个值出现无穷多次，那么它有一个常值子序列。否则，序列的取值集合是无限的，并且有极限点$x$。每个球$B(x, 1/k)$都包含无穷多项，因此可以选取$n_1 < n_2 < \cdots$，使得$d(x_{n_k}, x) < 1/k$。
:::

::: lean thm:tcpt-variants
:::

@fig:tcpt-variants展示了定理的四种形式及其箭头，并在每条箭头上给出了一个不成立的反例。设$Y = \{ a, b \}$具有平凡拓扑，并设$X = \mathbb{N} \times Y$。$X$的每个非空子集都有极限点：如果集合包含$(n, a)$，那么点$(n, b)$是该集合的极限点；如果集合包含$(n, b)$，那么点$(n, a)$是该集合的极限点。但集合$\{ n \} \times Y$构成一个没有有限子覆盖的可数开覆盖。因此$X$是极限点紧致的，但不是可数紧致的。第3部分表明，这样的例子不可能是豪斯多夫空间。

::: figure fig:tcpt-variants {fig=g1-tcpt-variants width=0.9}
紧致性的四种形式。实线箭头表示由@thm:tcpt-variants得到的蕴含关系。交叉箭头表示不成立，其标签给出了一个不成立的空间。在度量空间中，四种形式一致。
:::

可数序数的空间给出了其他差异。给$[0, \omega_1)$赋予序拓扑，如@ex:tsp-omega-one所示。

::: proposition prop:tcpt-omega-one (可数序数)
空间$[0, \omega_1)$是序列紧致的，但不是紧致的。
:::

::: proof
满足$\alpha < \omega_1$的开集$[0, \alpha)$覆盖$[0, \omega_1)$。它们中的有限个有一个最大的$\alpha$，且漏掉了$\alpha$。所以该空间不是紧致的。

设$(\alpha_n)$是可数序数序列。称指标$n$为峰值，如果对所有的$m > n$都有$\alpha_m < \alpha_n$。如果有无穷多个峰值$n_1 < n_2 < \cdots$，那么$\alpha_{n_1} > \alpha_{n_2} > \cdots$就是一个无限递减的序数序列，但这样的序列不存在。所以，在最后一个峰值之后，每个指标$n$都有一个更晚的指标$m$，使得$\alpha_m \ge \alpha_n$成立，由此得到子序列$\gamma_1 \le \gamma_2 \le \cdots$。它的上确界$\gamma$是可数序数，因为$\omega_1$是正则的（@thm:cof-successor-regular），所以可数多个可数序数组成的集合在$\omega_1$之下有界（@lem:cof-bounded）。如果序列从某个指标起恒定不变，它就收敛。否则，对$\gamma$的每个开集都包含一个区间$(\delta, \gamma]$，使得$\delta < \gamma$。某个$\gamma_k$大于$\delta$，于是之后的所有项都落在$(\delta, \gamma]$中。所以$\gamma_k \to \gamma$。
:::

证明的第一部分用到$\omega_1$是极限序数；第二部分用到$\omega_1$的共尾度是不可数的。@fig:tcpt-omega-one展示了第二部分。由@thm:tcpt-variants的第1部分可知，该空间是可数紧致的。因此，可数紧致性不能推出紧致性；而由第4部分可知，空间$[0, \omega_1)$不是可度量化的。另一种不成立的情形需要更大的空间。第九章证明了每个紧致空间的乘积都是紧致的，而@exr:tcpt-not-sequential利用这一点找到了一个紧致空间，其中有一个没有收敛子序列的序列。

::: figure fig:tcpt-omega-one {fig=g1-tcpt-omega-one width=0.95}
把小于$\omega_1$的序数画在一条直线上。标记表示一个可数序数序列，$\gamma$是它们的上确界。它仍是可数序数，远小于$\omega_1$，并且有一个子序列收敛于它。
:::

::: check chk:tcpt-variants
1. 证明：可数紧致空间的闭子集是可数紧致的。
2. $\mathbb{N}$具有离散拓扑时，它是极限点紧致的吗？具有余有限拓扑时呢？
3. 给$[0, \omega_1]$赋予序拓扑。证明$\omega_1$是$[0, \omega_1)$的极限点，并且没有可数序数序列收敛到$\omega_1$。
:::
