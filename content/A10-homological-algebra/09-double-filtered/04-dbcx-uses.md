---
title: 变成简短的引理
---

## 正合行与正合列

::: corollary cor:dbcx-exact (半平面中的正合直线) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
设$C$为一个双复形。

1. 若对所有$q < q_0$都有$C^{p,q} = 0$，且所有列都正合，则$\operatorname{Tot}^{\oplus}(C)$无环。
2. 若对所有$p < p_0$都有$C^{p,q} = 0$，且所有行都正合，则$\operatorname{Tot}^{\oplus}(C)$无环。
3. 如果所有对角线都是有限的，且所有行或所有列都是精确的，则$\operatorname{Tot}(C)$是无环的。
:::

::: proof
在每种情形下，两个序列中的一个收敛，并有$E_1 = 0$。所以$E_\infty = 0$，极限是$0$。
:::

这包含了@thm:chcx-acyclic-rows，其中需要两个界。若态射$C \to C'$在每一列上都是拟同构，则它在${}^{I}E_1$上是同构。因此，若两个复形在$q < q_0$上均为$0$，则由@prop:dbcx-comparison可知它在$\operatorname{Tot}^{\oplus}$上也是拟同构。

*五项引理。* 在@thm:chcx-five的图中，设$a_2$和$a_4$是同构，$a_1$是满射，$a_5$是单射。把它看成一个双复形：把$A_i$放在第$0$行，把$B_i$放在第$1$行，把$d_{II} = a_i$放在第$i$列。这些行在列$2$、$3$和$4$处正合。所以${}^{II}E_1$只在网格的第$1$和第$5$列、总次数$1$、$2$、$5$和$6$处非零。因此$H^3(\operatorname{Tot}) = H^4(\operatorname{Tot}) = 0$。

第一个序列在$(i, 0)$处有$\ker a_i$，在$(i, 1)$处有$\operatorname{coker} a_i$，只有$\ker a_1$、$\ker a_3$、$\operatorname{coker} a_3$和$\operatorname{coker} a_5$可以非零（@fig:dbcx-five）。在$(3, 0)$处接触到$\ker a_3$的微分来自$(1, 1)$，其中$\operatorname{coker} a_1 = 0$。在$(3, 1)$处接触到$\operatorname{coker} a_3$的微分去到$(5, 0)$，其中$\ker a_5 = 0$。所以两者都保留到$E_\infty$，处在总次数$3$和$4$。它们是$0$，且$a_3$是同构。

::: figure fig:dbcx-five {fig=a10-dbcx-five width=0.95}
两行上的五项引理。核位于第$0$行，余核位于第$1$行。按假设，填满的位置是$0$。第$3$列中两种可能的$d_2$都起始或终止于一个为$0$的位置。
:::

*$\operatorname{Tor}$的平衡。* 设$P \to M$和$Q \to N$是平坦分解，并设$C_{p,q} = P_p \otimes_R Q_q$。第$p$列在行$0$处有同调$P_p \otimes_R N$，其余处为$0$，因为$P_p$是平坦的。所以第一个序列只有一行$E^2_{p,0} = H_p(P \otimes_R N)$。由对称性，第二个序列只有一行$H_p(M \otimes_R Q)$。两者都是$H_p(\operatorname{Tot}(C))$。这就是@thm:exto-tor-balance。

## 每一次数都有一个分解

我们常常把复形的每一项换成一个分解。这不会改变上同调。

::: proposition prop:dbcx-resolution-each (每一次数都有一个分解) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
设$M$是复形，$C$是双复形，并把$M$看作只有一行$0$的双复形。

1. 设$C^{p,q} = 0$对所有$q < 0$成立，并设$\eta\colon M \to C$是双复形之间的态射，使得对每个$p$，$0 \to M^p \to C^{p,0} \to C^{p,1} \to \cdots$都正合。则$\eta\colon M \to \operatorname{Tot}^{\oplus}(C)$是拟同构。
2. 设$C^{p,q} = 0$对所有$q > 0$成立，设$M$和$C$的各行都有一个共同的上界$p_0$，并设$\varepsilon\colon C \to M$是双复形之间的态射，使得对每个$p$，$\cdots \to C^{p,-1} \to C^{p,0} \to M^p \to 0$都正合。则$\varepsilon\colon \operatorname{Tot}^{\oplus}(C) \to M$是拟同构。
:::

@exr:dbcx-resolution-each要求证明。两种情形下，${}^{I}E_1$都只有第$0$行，且这一行是$M$。第一部分中，复形$M$可以无界。第二部分中需要这个界（习题的第b部分）。

::: example ex:dbcx-res-each (整数上的一个复形)
设$M$在次数$0$和$1$处是$\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$。每一项在第$-1$和第$0$行都有分解$\mathbb{Z} \xrightarrow{4} \mathbb{Z}$。在两行中都取$d_I = 2$，得到一个双复形$C$，且$\operatorname{Tot}(C)$为
$$ \mathbb{Z} \xrightarrow{\ (4,\, 2)\ } \mathbb{Z}^2 \xrightarrow{\ (u, v) \mapsto 2u - 4v\ } \mathbb{Z} $$
在次数$-1$、$0$和$1$中，有$u \in C^{0,0}$和$v \in C^{1,-1}$。第二个映射的核由$(2, 1)$生成。所以$H^0 = \mathbb{Z}/2$和$H^1 = \mathbb{Z}/2$，这正是$M$的上同调。
:::

::: check chk:dbcx-uses
1. 在五项引理中，假设$a_1$不再是满射。哪个结论仍然成立？
2. 为什么@cor:dbcx-exact的任何一部分都不适用于@exr:chcx-two-totals中的双复形？
3. 设某个第一象限双复形的所有行都在$p = 0$以外处正合。$H^n(\operatorname{Tot}(C))$是什么？
:::
