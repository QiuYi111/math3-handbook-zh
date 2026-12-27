---
title: 单紧致群
---

半单群的根系是若干不可约部分的并。因此分类分两步：先列出单的部分，再把它们的乘积除以有限中心子群。本节列出这个清单。

::: definition def:ccls-simple (单紧致李群)
**单紧致李群**是紧致连通李群，其李代数不是阿贝尔的，并且除了$0$和它本身以外没有其他理想。
:::

::: lean def:ccls-simple
:::

这样的群可以有正规子群。例如，$SU(n)$的中心是$\mathbb{Z}/n$。但它们都只有一个群那么大……咳咳，但它们都很小。

::: proposition prop:ccls-simple (单群及其根系) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
对于一个紧致连通李群 $G \ne \{e\}$，下列条件等价：

1. $G$是单紧致李群；
2. $G$是半单的，且$\Phi$是不可约的；
3. $G$不是阿贝尔群，且每个闭正规子群$N \ne G$都是有限的。

在这种情况下，每一个这样的$N$都在$Z(G)$中。
:::

::: proof
*从 2 到 1。* 如果$\Phi$不可约，那么$\mathfrak{g}_{\mathbb{C}}$是单的（@thm:rsys-simple-irreducible）。$\mathfrak{g}$的一个理想$\mathfrak{a}$给出理想$\mathfrak{a}_{\mathbb{C}}$，所以$\mathfrak{a}$是$0$或$\mathfrak{g}$。

*从 1 到 3。* $N$的李代数是$\mathfrak{g}$的理想（@cor:gsub-quotient-group）。如果它是$\mathfrak{g}$，那么$N$是开的，且$N = G$。如果它是$0$，那么$N$是离散且紧致的，因而是有限的；由@prop:gliea-components可知它是中心的。

*从 3 到 2。* $G$的中心是有限的，所以由@cor:ccls-semisimple可知$G$是半单的。假设$\Phi$不可约。那么$\mathfrak{g}_{\mathbb{C}}$是两个非零理想之和，每个理想由$\Phi$的某个部分对应的$\alpha^\vee$和$\mathfrak{g}_\alpha$张成。由$\sigma\mathfrak{g}_\alpha = \mathfrak{g}_{-\alpha}$可知，它们是两个理想$\mathfrak{a}$和$\mathfrak{b}$的复化，其中$\mathfrak{g} = \mathfrak{a} \oplus \mathfrak{b}$。以$\mathfrak{a}$为李代数的单连通群是紧致的。它在$G$中的像是闭正规子群，既不是有限的，也不是$G$。矛盾。
:::

::: proposition prop:ccls-table (单紧致群表) {lean="none: the proof needs the classification by root data, which this library has not stated yet"}
每个单紧致李群都同构于$\widetilde S/\Gamma$，其中$\widetilde S$恰好是下表中的某一个群，$\Gamma$是$Z(\widetilde S)$的子群。最后一列给出这些商群在同构意义下的个数。

| 类型 | $\widetilde S$ | $\dim$ | $\lvert W\rvert$ | $Z(\widetilde S)$ | 商群 |
|---|---|---|---|---|---|
| $A_n$, $n \ge 1$ | $SU(n + 1)$ | $n(n + 2)$ | $(n + 1)!$ | $\mathbb{Z}/(n + 1)$ | 每个$n + 1$的因数对应一个 |
| $B_n$, $n \ge 2$ | $\mathrm{Spin}(2n + 1)$ | $n(2n + 1)$ | $2^nn!$ | $\mathbb{Z}/2$ | $2$ |
| $C_n$, $n \ge 3$ | $Sp(n)$ | $n(2n + 1)$ | $2^nn!$ | $\mathbb{Z}/2$ | $2$ |
| $D_n$，$n \ge 5$为奇数 | $\mathrm{Spin}(2n)$ | $n(2n - 1)$ | $2^{n-1}n!$ | $\mathbb{Z}/4$ | $3$ |
| $D_n$，$n \ge 4$为偶数 | $\mathrm{Spin}(2n)$ | $n(2n - 1)$ | $2^{n-1}n!$ | $(\mathbb{Z}/2)^2$ | $3$当$n = 4$时，$4$当$n \ge 6$时 |
| $G_2$ | $G_2$ | $14$ | $12$ | $0$ | $1$ |
| $F_4$ | $F_4$ | $52$ | $1152$ | $0$ | $1$ |
| $E_6$ | $E_6$ | $78$ | $51840$ | $\mathbb{Z}/3$ | $2$ |
| $E_7$ | $E_7$ | $133$ | $2903040$ | $\mathbb{Z}/2$ | $2$ |
| $E_8$ | $E_8$ | $248$ | $696729600$ | $0$ | $1$ |

对于例外型，型的名称也表示相应的单连通群。
:::

::: proof
由@prop:ccls-simple和@thm:ccls-classification可知，单连通单群对应于不可约根系，这些就是@thm:dynk-root-systems中的类型。群$SU(n + 1)$和$Sp(n)$是单连通的（@thm:gsub-pi1-classical），而$\mathrm{Spin}(m)$依定义是单连通的。它们的根系在@prop:mtor-classical中。维数等于秩加上$|\Phi|$，例外型的维数在@thm:dynk-classification中给出。韦伊群的阶见@prop:wgrp-classical和@sec:wgrp-orders。中心见@prop:ccls-centers。

*商群的个数。* 两个商群 $\widetilde S/\Gamma$ 和 $\widetilde S/\Gamma'$ 是同构的，当且仅当 $\widetilde S$ 的一个自同构将 $\Gamma$ 映到 $\Gamma'$（@cor:lcor-equivalence）。内自同构保持中心不变。循环群对每个阶的因数都有一个子群，且每个自同构都保持该子群不变。这解决了除 $D_n$ 外的所有类型，其中阶为偶数的 $n$。此时中心有五个子群，其中三个子群的阶为 $2$。中心是 $\operatorname{Hom}(P/\mathbb{Z}\Phi, U(1))$（@thm:ccls-center）。因此，阶为 $2$ 的子群属于非零类 $P/\mathbb{Z}\Phi$ 上的平凡类，且自同构以相同方式作用于它。$P/\mathbb{Z}\Phi$ 的非零类为 $\mathbf{e}_1$、$\mathbf{s}$ 和 $\mathbf{s} + \mathbf{e}_1$，由 @prop:ccls-centers 的证明得出。根据 @cor:ccls-automorphisms，外自同构来自戴森图的对称性。

对于$n \ge 6$，图只有一个非平凡对称，它交换两个短端。这是最后一个坐标变号。它固定$\mathbf{e}_1$的类，交换另外两个类。因此有四个子群类。对于$n = 4$，图有三条相等的臂，端点处的基本权重是$\mathbf{e}_1$、$\mathbf{s}$和$\mathbf{s} - \mathbf{e}_4$。一个阶为$3$的对称置换它们，因而也置换三个非零类。因此有三个子群类。
:::

维数见@fig:ccls-table。

::: figure fig:ccls-table {fig=g12-ccls-table width=1.0}
秩不超过$8$的单类型，按秩和维数排列，维数采用对数刻度。四个经典族落在曲线$n(n + 2)$、$n(2n + 1)$和$n(2n - 1)$上。类型$B_n$和$C_n$的维数相同。五个例外型用方块标出。
:::

$n$的界限避免了重复条目。低秩时，有@thm:lcor-low-rank中的同构：$\mathrm{Spin}(3) \cong SU(2) = Sp(1)$、$\mathrm{Spin}(4) \cong SU(2) \times SU(2)$、$\mathrm{Spin}(5) \cong Sp(2)$和$\mathrm{Spin}(6) \cong SU(4)$。因此$B_2 = C_2$和$D_3 = A_3$，而$SO(4)$不是单的。

::: example ex:ccls-so8 ($\mathfrak{so}(8)$的三个群)
$\mathrm{Spin}(8)$的中心有五个子群，但只有三个群：$\mathrm{Spin}(8)$、$SO(8)$和$PSO(8) = SO(8)/\{\pm I\}$。$\mathrm{Spin}(8)$对三个阶为$2$的子群的商群都同构于$SO(8)$。对于$\mathfrak{so}(12)$则不然。在那里，对属于$\mathbf{s}$的阶为$2$的子群取商群，得到一个第四类群。它被称为半自旋群，且不与$SO(12)$同构。
:::

现在一般的紧致连通群是某个积的商群。

::: corollary cor:ccls-product (所有紧致连通群) {lean="none: the proof needs the classification by root data, which this library has not stated yet"}
每个紧致连通李群都同构于$(A \times S_1 \times \dots \times S_m)/\Gamma$，其中$A$是环面，有些群$S_j$取自表中，$\Gamma$是有限中心子群。
:::

::: proof
设$\Phi_1, \dots, \Phi_m$是$\Phi$的不可约部分，设$S_j$是以$\Phi_j$为根系的单连通群。各$S_j$的乘积是以$\Phi$为根系的单连通群。因此由@cor:ccls-isomorphic可知，它同构于@thm:ccls-structure中的群$\widetilde S$，因为单连通群的数据由$\Phi$决定。
:::

::: check chk:ccls-table
1. 有多少个单偶紧致群具有李代数$\mathfrak{su}(12)$？
2. 哪些类型具有维度$78$？比较它们的商数。
3. $SO(4)$是一个简单的紧致李群吗？$SO(3)$是一个吗？
4. 为什么表格中没有$B_1$和$D_2$这一行？
:::
