---
title: 幂零算子
---

在每个广义特征子空间$G_\lambda$上，算子$T - \lambda$是幂零的。因此若尔当标准形归结为一个问题：在合适的基下，幂零算子是什么样子？本节中，$N$是$V$上的幂零算子，且$\dim V = n$。它的秩为$r_k = \operatorname{rank} N^k$，其中$r_0 = n$。

::: definition def:jor-chain (若尔当链)
设$u \neq 0$，并设$k \geq 1$是使$N^k u = 0$成立的最小值。向量组
$$ N^{k-1} u, \; N^{k-2} u, \; \dots, \; N u, \; u $$
称为由$u$生成的$N$的**若尔当链**，简称$u$的链。它的长度是$k$。第一个向量$N^{k-1} u$是$N$对应于特征值$0$的特征向量。$V$关于$N$的**链基**是由若干互不相交的链并成的基。
:::

::: lean def:jor-chain
:::

算子$N$把链中每个向量向左移一位，并把第一个向量映到$0$。因此在链基下，$N$的矩阵是块对角矩阵，每条链对应一块。长度为$k$的链对应的块是$k \times k$矩阵，对角线上方紧邻的位置为1，其余为0。它的第$j$列是$e_{j-1}$，因为$N$把链中第$j$个向量映到第$(j-1)$个。这些就是@fig:jor-opening的矩阵。

::: example ex:jor-chains (链基)
取@ex:jor-four中的$N = A - 2I$。向量$e_1$生成链
$$ N^2 e_1 = (1, 0, 1, 2), \qquad N e_1 = (0, -1, 0, -1), \qquad e_1, $$
长度为$3$，因为$N^3 = 0$。特征向量$N^2 e_1$位于由$(1, 0, 1, 0)$和$e_4$张成的平面$\ker N$中。向量$e_4$也在$\ker N$中，且不是$N^2 e_1$的倍数。因此$e_4$生成一条长度为$1$的链。这四个向量构成链基。令$S = [\, N^2 e_1 \mid N e_1 \mid e_1 \mid e_4 \,]$，则
$$ S^{-1} N S = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}. $$
@fig:jor-chain-basis画出两条链。
:::

::: figure fig:jor-chain-basis {fig=a2-jor-chain-basis width=0.85}
@ex:jor-chains的链基。每个箭头表示$N = A - 2I$的一步。$e_1$的链长度为$3$，$e_4$的链长度为$1$。两条链都终止于$\ker N$，最后的箭头指向$0$。
:::

::: lemma lem:jor-chain-independent (链线性无关) {lean="none: this library proves it only inside the chain basis theorem, and it has not stated it alone yet"}
一条链中的向量线性无关。
:::

::: proof
设$\sum_{j=0}^{k-1} a_j N^j u = 0$，并假设有某个$a_j \neq 0$。设$i$是使$a_i \neq 0$成立的最小下标。作用$N^{k-1-i}$。当$j > i$时，每一项变为$a_j N^{k-1-i+j} u = 0$，因为$k - 1 - i + j \geq k$。剩下的是$a_i N^{k-1} u = 0$。但$N^{k-1} u \neq 0$，所以$a_i = 0$，矛盾。
:::

一条链并不总能填满$V$，如@ex:jor-chains所示。该定理表明，总存在若干条链能填满它。

::: theorem thm:jor-nilpotent-structure (链基的存在性)
有限维空间$V \neq \{0\}$上的每个幂零算子$N$都有链基。
:::

::: proof
我们对$n = \dim V$归纳。若$N = 0$，则每个基都是链基，链的长度为$1$。这涵盖$n = 1$。设$N \neq 0$。幂零算子不是单射，因此$W = N(V)$的维数小于$n$。它在$N$下不变，且$N|_W$是幂零的。若$W = \{0\}$，则$N = 0$，因此$W \neq \{0\}$；由归纳假设，$W$有链基，链的长度为$k_1, \dots, k_s$，由$w_1, \dots, w_s$生成。

每个$w_i$都在$N(V)$中，所以对某个$u_i$有$w_i = N u_i$。$u_i$的链是在$w_i$的链末尾加上一个$u_i$，长度为$k_i + 1$。它的第一个向量$N^{k_i} u_i = N^{k_i - 1} w_i$在$\ker N$中。这$s$个首向量是$W$的基的一部分，因此线性无关。把它们扩充为$\ker N$的基，加入向量$z_1, \dots, z_t$，每个向量构成一条长度为$1$的链。

我们声称，较长的链与$z_l$构成$V$的一个基。它们的个数是
$$ \sum_{i=1}^{s} (k_i + 1) + t = \dim W + (s + t) = \dim N(V) + \dim \ker N = n, $$
由秩-零化度定理。因此只需证明它们线性无关。设
$$ \sum_{i=1}^{s} \sum_{j=0}^{k_i} a_{ij} N^j u_i + \sum_{l=1}^{t} c_l z_l = 0. $$
应用$N$。含有$j = k_i$和$z_l$的项移至$0$，剩下的部分是$\sum_i \sum_{j < k_i} a_{ij} N^j w_i = 0$。这些是$W$的链基向量，因此$a_{ij} = 0$对$j < k_i$成立。剩下的部分是$\sum_i a_{i k_i} N^{k_i} u_i + \sum_l c_l z_l = 0$，它是$\ker N$一组基的线性组合。所以所有系数都是$0$。
:::

::: lean thm:jor-nilpotent-structure
:::

这个证明就是一个算法，但有一种更快的方法不求任何基就能知道链的长度。将这些链按列排成点，最长的在最前，顶部对齐。把每条链的第一个向量（特征向量）放在最上行。然后$N$把每个点向上移一行，并把最上行的点映到$0$。

::: definition def:jor-dot-diagram (点图) {lean="none: the dot diagram is a picture of the lengths of the chains, and this library gives these lengths as numbers, not as a diagram"}
设$N$有链基，各链长度为$k_1 \geq k_2 \geq \dots \geq k_s$。该链基的**点图**有$s$列点，顶部对齐，第$i$列有$k_i$个点。
:::

点图的各列给出了$n$的一个分拆$k_1 \geq \dots \geq k_s$。各行给出$n$的另一个分拆，即共轭分拆：第$j$行的点数等于长度至少为$j$的链的条数。下一条命题从秩读出各行。

::: proposition prop:jor-dot-rows (点图的行) {lean="none: the statement uses the rows of the dot diagram as sets of vectors, which this library does not have"}
设$N$为幂零算子，其秩为$r_k = \operatorname{rank} N^k$。在$N$的每个链基对应的点图中：

1. 第$1$到$k$行的点构成$\ker N^k$的一个基；
2. 第$k$行有$r_{k-1} - r_k$个点；
3. 长度恰好为$k$的链的个数是$r_{k-1} - 2 r_k + r_{k+1}$。
:::

::: proof
算子$N^k$把每个点向上移$k$行，并且当点会移出顶行时，把它送到$0$。所以$N^k$把第$1$行到第$k$行的点送到第$0$行，并把其他点送到图中不同的点。第$k$行以下的点映为不同的基向量，因此它们线性无关，所以$N^k$的秩等于第$k$行以下的点数。因此，第$1$行到第$k$行的点共有$n - r_k = \dim \ker N^k$个，并且它们都在$\ker N^k$中。这证明了第1部分。第$k$行有$(n - r_k) - (n - r_{k-1}) = r_{k-1} - r_k$个点，这就是第2部分。一条链的长度恰好为$k$，当且仅当它在第$k$行有一个点，而在第$k + 1$行没有点，这就得到第3部分。
:::

点图与链基的选取无关：$N$的每个链基中，各种长度的链的条数都相同。@fig:jor-dot-diagram画出了一个幂零算子，它作用在维数为$7$的空间上，链长分别为$4$、$2$和$1$。

::: figure fig:jor-dot-diagram {fig=a2-jor-dot-diagram width=0.8}
幂零算子$N$的点图，其链长分别为$4$、$2$和$1$，所以$n = 7$。各次幂的秩为$r_0, \dots, r_4 = 7, 4, 2, 1, 0$。第$k$行有$r_{k-1} - r_k$个点：$3, 2, 1, 1$。各列给出分拆$4 + 2 + 1$，各行给出共轭分拆$3 + 2 + 1 + 1$。
:::

对于$N = A - 2I$中的@ex:jor-four，秩$4, 2, 1, 0$对应的各行分别有$2$、$1$、$1$个点。图中有一列$3$个点，还有一列$1$个点，如@ex:jor-chains所示。最长链的长度等于行数，即满足$N^k = 0$的最小$k$。所以$m_N = x^{k_1}$。链的条数等于顶行的长度，即$\dim \ker N$。

::: check chk:jor-nilpotent
一个幂零的$6 \times 6$矩阵$N$满足$\operatorname{rank} N = 3$、$\operatorname{rank} N^2 = 1$和$N^3 = 0$。画出它的点图，并写出各条链的长度。
:::
