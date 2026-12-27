---
title: 秩-零度定理
---

一个线性映射可能会丢失信息，也可能覆盖不到目标空间的一部分。核衡量丢失了多少，像衡量映射能到达哪些地方。当定义域是有限维时，这两者的大小由一个等式联系起来。这是关于线性映射最常用的定理。

::: definition def:rank-of-map (线性映射的秩)
设$T \colon V \to W$为线性映射，且$\operatorname{im} T$的维数有限。**线性映射的秩**（记为$T$）是其像的维数，即$\operatorname{rank} T = \dim \operatorname{im} T$。
:::

::: definition def:nullity (零化度)
设$T \colon V \to W$为线性映射，且$\ker T$的维数有限。$T$的**零化度**是其核的维数，即$\dim \ker T$。
:::

对于由矩阵$A$给出的映射，像是列空间，由@alg:pivot-columns-basis可知，其维数是主元列的个数。因此，该映射的秩等于矩阵@def:rank的秩，记号$\operatorname{rank} A$在两种意义下含义相同。核就是零空间；由第2章的@thm:rank-nullity可知，它的维数是特殊解的个数$n - r$。

## 定理

在第2章中，我们对矩阵做过计数：$r$个主元列，$n - r$个自由列，所以$r + (n - r) = n$。对每个线性映射也有同样的计数，证明时用基代替主元。

::: theorem thm:rank-nullity-maps (秩-零度定理)
设$V$为有限维向量空间，$T \colon V \to W$为线性映射。则$T$的像是有限维的，且
$$ \dim V = \dim \ker T + \dim \operatorname{im} T . $$ {#eq:rank-nullity-maps}
:::

::: proof
核是$V$的子空间，所以由@prop:subspace-dimension可知它有基$\mathbf{k}_1, \dots, \mathbf{k}_q$，且$q = \dim \ker T$。由@thm:basis-exists可将这个线性无关组扩充为$V$的基$\mathbf{k}_1, \dots, \mathbf{k}_q, \mathbf{v}_1, \dots, \mathbf{v}_r$，所以$\dim V = q + r$。我们证明$T\mathbf{v}_1, \dots, T\mathbf{v}_r$是$\operatorname{im} T$的一组基。于是$\dim \operatorname{im} T = r$，定理得证。

它们张成像空间。每个$\mathbf{v}$在$V$中是$\sum a_i\mathbf{k}_i + \sum b_j\mathbf{v}_j$，所以由@eq:linear-combination-map$T\mathbf{v} = \sum a_i\,T\mathbf{k}_i + \sum b_j\,T\mathbf{v}_j = \sum b_j\,T\mathbf{v}_j$，因为$T\mathbf{k}_i = \mathbf{0}$。

它们线性无关。假设$\sum b_j\,T\mathbf{v}_j = \mathbf{0}$。那么$T(\sum b_j\mathbf{v}_j) = \mathbf{0}$，所以$\sum b_j\mathbf{v}_j$在核中，且它是$\sum a_i\mathbf{k}_i$的线性组合。这给出$\sum a_i\mathbf{k}_i - \sum b_j\mathbf{v}_j = \mathbf{0}$。由$\mathbf{k}_i$和$\mathbf{v}_j$组成的列表是一组基，所以所有$a_i$和所有$b_j$都为 0。
:::

证明显示了比计数更多的内容。完成核空间一组基的向量$\mathbf{v}_1, \dots, \mathbf{v}_r$在$T$作用下变为像空间的一组基。因此$T$舍弃了核的$q$方向，保留了其他$r$方向，且无损失。

换句话说：定义域的维数等于零化度加秩。$V$的每一维要么在核中丢失，要么在像中保留。目标空间$W$不参与计数，甚至可以无限维。

::: example ex:rank-nullity (计算维数)
1. 导数$D \colon \mathcal{P}_3 \to \mathcal{P}_3$的核是常数，像是$\mathcal{P}_2$：$4 = 1 + 3$。
2. 迹$\mathbb{R}^{2 \times 2} \to \mathbb{R}$不是零映射，所以它的像是$\mathbb{R}$，维数为1。它的核的维数为$4 - 1 = 3$，这与@ex:kernel-image的三个自由元素$a$、$b$、$c$相符。
3. $\mathbb{R}^{3 \times 3}$上的映射$A \mapsto A - A^{\mathsf T}$以对称矩阵为核，核的维数是6。所以像的维数是$9 - 6 = 3$。像位于满足$A^{\mathsf T} = -A$的矩阵构成的空间中，这个空间也有维数3，所以像就是这个空间。
:::

最后一个例子展示了定理的典型用法：我们先找核，这通常很容易；再由定理得到像的维数，而这通常更难看出。@fig:rank-nullity按导数幂次的变化，展示了这两个数如何逐步变化。

::: figure fig:rank-nullity {fig=a1-rank-nullity width=0.75}
导数幂次$D^k$在$\mathcal{P}_3$上的秩与零化度，其中$k = 0, \dots, 4$。$D^k$的核是$\mathcal{P}_{k-1}$，即次数小于$k$的多项式，像是$\mathcal{P}_{3-k}$。每根条的长度为$\dim \mathcal{P}_3 = 4$：随着$k$增大，零化度每一步都从秩那里接过一个维数。
:::

## 计数排除了什么

秩-零度定理在我们考察映射之前就排除了许多可能性。$T$的像是一个$W$的子空间，因此其维数最多为$\dim W$。核是$\{\mathbf{0}\}$当且仅当它的维数为0。

::: corollary cor:dimension-bounds (维数界)
设$V$和$W$都是有限维的，$T \colon V \to W$为线性映射。若$T$是单射，则$\dim V \le \dim W$。若$T$是满射，则$\dim V \ge \dim W$。
:::

::: proof
若$T$是单射，由@prop:kernel-injective可知核为$\{\mathbf{0}\}$，所以由@prop:subspace-dimension得$\dim V = \dim \operatorname{im} T \le \dim W$。若$T$是满射，则像是$W$，所以$\dim V = \dim \ker T + \dim W \ge \dim W$。
:::

所以，线性映射不可能把$\mathbb{R}^3$无损失地映到$\mathbb{R}^2$中，也不可能由$\mathbb{R}^2$填满$\mathbb{R}^3$。对于矩阵，第一个说法就是第2章的@cor:more-unknowns：一个$m \times n$矩阵，若$n > m$，则它的核不只是$\{\mathbf{0}\}$，所以$A\mathbf{x} = \mathbf{0}$有$\mathbf{0}$以外的解。第二个说法是：未知数多于方程组的方程组$A\mathbf{x} = \mathbf{b}$，对某些$\mathbf{b}$无解。

当两边的维数相等时，这两个性质就合二为一。

::: corollary cor:injective-iff-surjective (单射即满射)
设$V$和$W$都是有限维的，且维数同为$n$，$T \colon V \to W$为线性映射。则$T$是单射当且仅当它是满射。特别地，这对有限维空间上的每个算子都成立。
:::

::: proof
由@prop:kernel-injective可知，$T$是单射当且仅当$\dim \ker T = 0$。由@eq:rank-nullity-maps可知，这等价于$\dim \operatorname{im} T = n$。由@prop:subspace-dimension可知，$W$中维数为$n = \dim W$的子空间就是整个$W$，所以这也等价于$T$是满射。
:::

对于方阵，这意味着：$A\mathbf{x} = \mathbf{b}$对每个$\mathbf{b}$都有解，当且仅当$A\mathbf{x} = \mathbf{0}$只有解$\mathbf{0}$。对所有右侧都有解，与解唯一，是同一个性质。@thm:invertible-matrix把这一点与其他等价的可逆条件列在一起。

::: example ex:interpolation-map (插值)
设$a_0, a_1, \dots, a_n$是$n + 1$个不同的数，令$E \colon \mathcal{P}_n \to \mathbb{R}^{n+1}$将$p$映到它在这些点处的值$(p(a_0), \dots, p(a_n))$。每个分量都是求值，所以$E$是线性的。若$Ep = \mathbf{0}$，则$p$有$n + 1$个根；而次数不超过$n$的多项式若有超过$n$个根，就一定是零多项式。所以$E$是单射。两个空间的维数都是$n + 1$，因此由@cor:injective-iff-surjective可知$E$也是满射。所以，对任意给定的值$b_0, \dots, b_n$，都恰好有一个次数不超过$n$的多项式，在每个$i$处取值$p(a_i) = b_i$。
:::

我们并没有构造这个多项式。容易证明的唯一性，顺带给出了存在性。这种模式经常出现：对于有限维空间上的算子，若能证明$T\mathbf{v} = \mathbf{0}$可推出$\mathbf{v} = \mathbf{0}$，就说明每个方程$T\mathbf{v} = \mathbf{w}$都有解。

::: pitfall pit:infinite-dimension
@cor:injective-iff-surjective需要有限维。在所有序列构成的空间上，右移$R$是单射但不是满射，因为任何序列的像，第一项都是零。左移$L$是满射但不是单射，因为$L(1, 0, 0, \dots) = \mathbf{0}$。所有多项式构成的空间$\mathcal{P}$上的积分$J$是单射但不是满射。
:::

::: pitfall pit:rank-nullity-target
秩-零度定理数的是定义域的维数，而不是目标空间的维数。对于$T \colon \mathbb{R}^2 \to \mathbb{R}^5$，秩最多为2，并且$\dim \ker T + \dim \operatorname{im} T = 2$，而不是5。
:::

在本书的Lean库中，第二章关于矩阵的秩-零度定理是定理`Math3.A1.rank_add_finrank_ker`，本节关于线性映射的定理来自Mathlib的`LinearMap.finrank_range_add_finrank_ker`。这两个Lean定理都在其文档字符串中提及了对方。

::: lean thm:rank-nullity-maps
:::

::: check chk:rank-nullity
1. 一个线性映射$T \colon \mathbb{R}^5 \to \mathbb{R}^3$是满射的。它的核的维数是多少？
2. 一个从$\mathcal{P}_4$到$\mathbb{R}^{2 \times 2}$的线性映射可以是单射的吗？
3. 求映射$p \mapsto p(1)$从$\mathcal{P}_3$到$\mathbb{R}$的秩和零度。
:::
