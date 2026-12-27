---
title: 阿廷-韦德伯恩定理
---

## 半单环是矩阵环的直积。

一个半单环有有限多个简单模（@cor:ssm-ring-finite）。每一个都对应一个矩阵环，该环是这些环的乘积。

::: theorem thm:artw-artin-wedderburn (阿廷-韦德伯恩定理)
设$R$为半单环，则
$$ R \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r) $$ {#eq:artw-product}
对于除环$D_1, \dots, D_r$和整数$n_i \geq 1$。这里$r$是至多同构的简单左$R$-模的个数，而配对$(n_i, D_i)$在顺序和$D_i$的同构意义下是唯一的。反之，每一个这样的乘积都是半单环。
:::

::: lean thm:artw-artin-wedderburn
:::

这是**阿廷-韦德伯恩定理**。在@fig:artw-blocks的图中，$R$中的元素是一个块对角矩阵，且第$i$个块的元素属于$D_i$。

::: figure fig:artw-blocks {fig=a6-artw-blocks width=0.75}
环$M_2(D_1) \times D_2 \times M_3(D_3)$作为块对角的$6 \times 6$矩阵。块外的位置是$0$。第$i$块的单位元是中心幂等元$e_i$，且$e_1 + e_2 + e_3 = 1$。
:::

::: proof
设$S_1, \dots, S_r$是互不同构的单左$R$-模。由@cor:ssm-ring-finite，${}_R R$是单左理想的有限直和，每个$S_i$都出现。按类型分组：${}_R R \cong S_1^{n_1} \oplus \dots \oplus S_r^{n_r}$，其中各$n_i \geq 1$。设$E_i = \operatorname{End}_R(S_i)$；由@thm:ssm-schur，它是除环。由@thm:lmod-end-of-r和@thm:ssm-end-isotypic，
$$ R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R) \cong M_{n_1}(E_1) \times \dots \times M_{n_r}(E_r) . $$
取反环，并在每个因子中用转置，如同@thm:artw-wedderburn的证明中那样。这给出@eq:artw-product，其中$D_i = E_i^{\mathrm{op}}$。反过来，@prop:ssm-matrix-ring。

唯一性。设$R = R_1 \times \dots \times R_s$，其中$R_j = M_{m_j}(D'_j)$，并设$e_j$为$R_j$的单位元。$e_j$是中心幂等元，且$e_1 + \dots + e_s = 1$。设$S$是单$R$-模。则$S = e_1 S \oplus \dots \oplus e_s S$，且每个$e_j S$都是子模，因为$e_j$在中心。所以恰有一个$e_j S$非零，且$R$通过$R_j$作用于$S$。由@thm:artw-matrix-simple，$S \cong D_j'^{m_j}$，其中$R_j$作用于各列。不同$j$的模不同构，因为$e_j$在它们上分别作用为$1$和$0$。所以$s = r$，重新排序后得$S_j \cong D_j'^{m_j}$。于是$\operatorname{End}_R(S_j) \cong D_j'^{\mathrm{op}}$，故$D'_j \cong D_j$。因子$R_j$是它的$m_j$个列之和，每列同构于$S_j$，而其他因子不含$S_j$的副本。所以$m_j$是$S_j$在${}_R R$中的重数$n_j$，由@prop:ssm-multiplicity知它唯一。
:::

证明说明了如何读取乘积。因子个数$r$是简单模的个数。规模$n_i$是$S_i$在${}_R R$中的重数，而$D_i$是$\operatorname{End}_R(S_i)$的反环。另一方面，$M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r)$的简单模是列空间$D_i^{n_i}$，其中因子$i$在起作用，其他因子则作为$0$在起作用。

例如，$\mathbb{Q} \times M_2(\mathbb{Q})$有两个简单模，$\mathbb{Q}$和$\mathbb{Q}^2$。环$\mathbb{Q}(i) \times \mathbb{Q}(i)$也有两个简单模。它们作为阿贝尔群都是$\mathbb{Q}(i)$，但作为模不同构，因为$(1, 0)$在其中一个上作用为$1$，而在另一个上作用为$0$。

有限环说明该定理的约束力有多强。设$R$是有限半单环。每个$D_i$都是有限除环，因此由1905年的韦德伯恩定理（@exr:rng-wedderburn）可知它是域$\mathbb{F}_{q_i}$。于是$R \cong \prod M_{n_i}(\mathbb{F}_{q_i})$且$|R| = \prod q_i^{n_i^2}$。对于$|R| = 16$，记$q_i = 2^{f_i}$，于是$\sum f_i n_i^2 = 4$。含有$n_i = 2$的因子需要$f_i = 1$，并耗尽这个和。所以恰好有六个含$16$个元素的半单环：
$$ M_2(\mathbb{F}_2) , \quad \mathbb{F}_{16} , \quad \mathbb{F}_8 \times \mathbb{F}_2 , \quad \mathbb{F}_4 \times \mathbb{F}_4 , \quad \mathbb{F}_4 \times \mathbb{F}_2^2 , \quad \mathbb{F}_2^4 . $$
只有第一个不可交换。像$\mathbb{Z}/16$或$\mathbb{F}_2[C_4]$这样的环也有$16$个元素，但它们不在列表中。它们可交换，且含有非零幂零元（$4$和$1 + x$），而列表中的每个可交换环都是域的乘积。

半单环是左阿廷的，也是右阿廷的，因为每个因子$M_{n_i}(D_i)$都是。一个单环是半单的，当且仅当它是左阿廷的：一个方向是@lem:artw-minimal-semisimple，另一个方向是本段的第一句话。于是$r = 1$且@thm:artw-artin-wedderburn是@thm:artw-wedderburn。

## 半单代数

设$k$为一个域。一个在$k$上有限维且是半单环的$k$-代数$R$称为**半单代数**。在@thm:artw-artin-wedderburn中，环$E_i = \operatorname{End}_R(S_i)$通过$k \subseteq R$的作用包含$k$。又有$E_i \subseteq \operatorname{End}_k(S_i)$，而$S_i$在$k$上有限维，所以每个$D_i$都是$k$上的有限维除环。同构@eq:artw-product是$k$-线性的，再计算维数可得
$$ \dim_k R = \sum_{i=1}^{r} n_i^2 \dim_k D_i . $$ {#eq:artw-dimension}

::: corollary cor:artw-closed (代数闭域上的半单代数)
设$k$是代数闭的，且$R$是半单$k$-代数。则$R \cong M_{n_1}(k) \times \dots \times M_{n_r}(k)$，且$\dim_k R = n_1^2 + \dots + n_r^2$。
:::

::: proof
设$D$是$k$上的有限维除环，且$k$在$D$的中心中。对$d \in D$，环$k[d]$可交换，没有零因子，且在$k$上有限维。因此它是$k$上的有限扩张域，且等于$k$。于是$d \in k$且$D = k$成立。对每个$D_i$应用这一点，并使用@eq:artw-dimension。
:::

::: lean cor:artw-closed
:::

在$\mathbb{R}$之上，情况更丰富。由弗罗贝尼乌斯定理[@frobenius1878]，$\mathbb{R}$上的有限维除环是$\mathbb{R}$、$\mathbb{C}$和$\mathbb{H}$。因此一个半单$\mathbb{R}$-代数是形如$M_n(\mathbb{R})$、$M_n(\mathbb{C})$和$M_n(\mathbb{H})$的环的乘积。@sec:artw-group-algebras表明这三种类型都出现在群代数中。

::: check chk:artw-artin-wedderburn
1. 列出$\mathbb{C} \times M_3(\mathbb{C}) \times M_3(\mathbb{C})$的简单模，以及在$\mathbb{C}$上的维数。
2. 一个半单$\mathbb{C}$-代数的维数是$5$。它可能是什么？
3. 哪些半单环恰好有一个简单模（至同构）？
:::
