---
title: 抛物子群与布雷特分解
---

我们通过将一个较低行加到较高行、将一个较早的列加到较后的列的操作来化简矩阵。最后留下一个置换。本节要弄清这意味着什么。

设$M = Z_K(\mathfrak{a})$和$B = MAN$。对$SL(n, \mathbb{R})$，群$M$由对角元为$\pm1$的对角矩阵组成，而$B$是所有行列式为$1$的上三角矩阵构成的群。

::: definition def:ncss-parabolic (标准抛物子群) {lean="none: the definition uses a base of the restricted root system, which this library has not defined yet"}
设$I$是基$\{\alpha_1, \dots, \alpha_r\}$的子集，设$\Phi_I$是张成空间$I$中的限制根的集合。令
$$ \mathfrak{q}_I = \mathfrak{g}_0 \oplus \bigoplus_{\alpha \in \Phi^+ \cup \Phi_I} \mathfrak{g}_\alpha , \qquad P_I = \{ g \in G : \operatorname{Ad}(g)\mathfrak{q}_I = \mathfrak{q}_I \} . $$ {#eq:ncss-parabolic}
$P_I$是$G$的**标准实抛物子群**，或简称为标准抛物子群。
:::

::: proposition prop:ncss-parabolic (最小的和最大的) {lean="none: the statement uses standard parabolic subgroups, which this library has not defined yet"}
$P_I$是闭子群，其李代数为$\mathfrak{q}_I$。对空集，它是$B = MAN$；对整个基，它是$G$。
:::

::: proof
$P_I$的李代数为$\{X : [X, \mathfrak{q}_I] \subseteq \mathfrak{q}_I\}$。它包含子代数$\mathfrak{q}_I$。它被$\operatorname{ad}\mathfrak{a}$保持，所以如果它更大，它就包含某个$E \ne 0$，它位于$\mathfrak{q}_I$之外的空间$\mathfrak{g}_\beta$中。对$H \in \mathfrak{a}$，若$\beta(H) = 1$，就得到$[E, H] = -E \notin \mathfrak{q}_I$，矛盾。若$I$是整个基，则$\mathfrak{q}_I = \mathfrak{g}$。

设$I$为空。群$M$、$A$、$N$都在$P_I$中，由@lem:ncss-root-spaces知。设$g = kan \in P_I$。则$k \in P_I$。由于$\operatorname{Ad}(k)$与$\theta$交换，它保持$\mathfrak{q}_I \cap \theta\mathfrak{q}_I = \mathfrak{g}_0$和$\mathfrak{g}_0 \cap \mathfrak{p} = \mathfrak{a}$。因此$k \in N_K(\mathfrak{a})$，并且它对$\Phi^+$中的根作置换。因此它保持室$\mathfrak{a}^+$。由@thm:ncss-restricted-system知，它通过$W$的一个元素作用于$\mathfrak{a}$，而保持$\mathfrak{a}^+$的这样的元素只有$1$。因此$k \in M$。
:::

对$SL(n, \mathbb{R})$，集合$I$说明哪些相邻项$t_i, t_{i + 1}$属于同一块。这时$P_I$是由这些块构成的分块上三角矩阵构成的群。这样的子群共有$2^{n - 1}$个。

## 双陪集 {#sec:ncss-double-cosets}

设$\mathbb{F}$为$\mathbb{R}$或$\mathbb{C}$，设$G = SL(n, \mathbb{F})$，并设$B$为$G$中所有上三角矩阵构成的群。对$1, \dots, n$的一个置换$w$，选取矩阵$\dot w \in G$，满足$\dot we_j = \pm e_{w(j)}$。集合$BwB = B\dot wB$与符号的选取无关。$w$的一个*逆序*是一对$i < j$，满足$w(i) > w(j)$，而$\ell(w)$是逆序的个数。对矩阵$g$，设$r_{ij}(g)$为其*左下角*秩，取行$i, \dots, n$和列$1, \dots, j$。对$i = n + 1$和$j = 0$，它都是$0$。

::: theorem thm:ncss-bruhat ($SL(n)$的布雷特分解) {lean="none: the proof is long and is left to a later pass"}
1. $SL(n, \mathbb{F})$是不交并集，由$n!$个置换$w$对应的集合$BwB$组成。
2. 设 $g \in BwB$。则 $w(j) = i$当且仅当
$$ r_{ij}(g) - r_{i + 1, j}(g) - r_{i, j - 1}(g) + r_{i + 1, j - 1}(g) = 1 . $$ {#eq:ncss-corners}
3. 每个$g \in BwB$恰好对群$N_w$中唯一的$b \in B$和唯一的$u$是$u\dot wb$，该群由元素$u_{ik}$与$i < k$满足除非$w^{-1}(i) > w^{-1}(k)$否则为$0$的上三角幂幺矩阵组成。可能非零的元素共有$\ell(w)$个。
:::

这就是**实群的布鲁阿分解**，这里是对作为实李群的$SL(n, \mathbb{F})$。

::: proof
*存在性。* 乘积$gb$，其中$b \in B$，来自$g$；如果进行列缩放，并把某列的倍数加到后面的列上。设$w(1)$为第一列最低非零元素所在的行。将它缩放，使该行第$\pm1$个位置的元素等于$\dot w$，然后从后面的列减去第一列的若干倍，直到该行$w(1)$除此外全为$0$。接着处理第二列。其最低非零元素在另一行$w(2)$。第二列在$w(1)$行有$0$，所以该处的零保持为 0。经过$n$步后，行$w(j)$在列$\dot w$处有$j$的项，其右侧全为零。在列$j$中，$w(j)$行下方全是$0$。因此结果是$u\dot w$，其中$u$的对角元全为 1。元素$u_{ik}$（其中$k = w(j)$）除符号外就是行$i$、列$j$处的元素。它等于$0$，除非$i \le k$且$j \le w^{-1}(i)$。因此$u \in N_w$。缩放的乘积为$1$，因为$\det u\dot w = 1$。因此$g \in N_w\dot wB$。

*这些集合互不相交。* 从左乘$B$的元素，会把某个较高行加上较低行的倍数，并对其缩放。从右乘则对列和较前的列做同样的事。因此两者都保持数$r_{ij}$不变。对$\dot w$，数$r_{ij}$计数的是满足$w(l) \ge i$的$l \le j$。因此，若$w(j) = i$，则@eq:ncss-corners的左边为$1$；否则为$0$。因此$g$决定了$w$。

*唯一性。* 我们有$\dot wE_{jl}\dot w^{-1} = \pm E_{w(j)w(l)}$。因此$N_w = N \cap \dot wN^-\dot w^{-1}$，其中$N^-$是单位下三角矩阵构成的群。特别地，$N_w$是一个群。设$u\dot wb = u'\dot wb'$。则$\dot w^{-1}(u'^{-1}u)\dot w = b'b^{-1}$属于$N^- \cap B = \{1\}$。可能非零的元素$u_{ik}$对应满足$w^{-1}(i) > w^{-1}(k)$的对$i < k$，而这些对的个数恰等于$w$的逆序数。
:::

集合$G/B$是*旗流形*。陪集$gB$对应于旗$V_1 \subset V_2 \subset \dots \subset \mathbb{F}^n$，其中$V_j$是$g$的前$j$列张成的空间。由第1部分和第3部分可知，它是互不相交的*胞腔*$n!$$BwB/B$的并。其中，$w$所属的胞腔是单射多项式映射$\mathbb{F}^{\ell(w)} \to G/B$的像，因此它在$\mathbb{F}$上的维数为$\ell(w)$。

::: example ex:ncss-flags ($\mathbb{R}^3$中的旗)
旗是射影平面中的一个点$p$以及经过它的一条直线$L$。设$(p_0, L_0)$为$e_1, e_2, e_3$的旗。六个胞腔的维数为$0, 1, 1, 2, 2, 3$（@fig:ncss-bruhat）。我们把$w$记作$w(1)w(2)w(3)$。

| $w$ | 维数 | 旗$(p, L)$的位置 |
| --- | --- | --- |
| $123$ | $0$ | $p = p_0$ 和 $L = L_0$ |
| $213$ | $1$ | $p \ne p_0$ 和 $L = L_0$ |
| $132$ | $1$ | $p = p_0$ 和 $L \ne L_0$ |
| $231$ | $2$ | $p \in L_0$、$p \ne p_0$和$L \ne L_0$ |
| $312$ | $2$ | $p \notin L_0$ 和 $p_0 \in L$ |
| $321$ | $3$ | $p \notin L_0$ 和 $p_0 \notin L$ |
:::

::: figure fig:ncss-bruhat {fig=g12-ncss-bruhat width=1.0}
$\mathbb{R}^3$中旗的六个胞腔。黑点和黑线分别是$p_0$和$L_0$。彩色点和彩色直线是该胞腔中的一个旗。
:::

最大的细胞属于反转顺序的$w$，它是开放且密集的，由$g$组成，其左下角的各个顶点具有最大的秩（@exr:ncss-big-cell）。

对于一般的$G$，同一定理对限制根的韦伊群也成立：$G$是集合$B\dot wB$的不相交并，其中$w \in W$，其中$\dot w \in N_K(\mathfrak{a})$的作用为$w$。$w$的胞的维度为$\sum m_\alpha$，在$\alpha \in \Phi^+$上，具有$w^{-1}\alpha \notin \Phi^+$。我们不给出证明[@bruhat1956；@knapp2023]。

::: check chk:ncss-bruhat
1. 对于$n = 2$，用矩阵中的一个元素来刻画两个集合$BwB$。
2. $SL(3, \mathbb{R})$中的哪个$P_I$固定点$p_0$，哪个固定直线$L_0$？
3. 计算$\begin{pmatrix} 1 & 2 & 0 \\ 1 & 2 & -1 \\ 0 & 1 & 1 \end{pmatrix}$的角秩以及它的$w$。
:::
