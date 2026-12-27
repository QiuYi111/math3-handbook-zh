---
title: 基本代数与Brauer群
---

在左Artin环上，每个Morita类都包含一个基本环，其中没有不可分解投射模重复出现。

## 基本环

设$R$是左Artin环。由@thm:jrad-hopkins-levitzki，$R$作为左模有有限长度。由@thm:flen-krull-schmidt和@thm:lmod-summands-idempotents，$R = Re_1 \oplus \dots \oplus Re_m$，其中$e_i$是完备的正交本原幂等元。$Re_i$是主不可分解模（@def:jrad-principal-indecomposable），@thm:flen-krull-schmidt表明它们的同构类及重数不依赖于$e_i$的选取。

::: definition def:mrt-basic-algebra (基本环)
左Artin环$R$称为**基本环**，是指：在分解为$R = Re_1 \oplus \dots \oplus Re_m$为（主不可分解模）时，$Re_i$中没有两个同构。域上的基本代数是指同时是有限维代数的基本环。
:::

::: lean def:mrt-basic-algebra
:::

除环是基本环，此时$m = 1$。除环的乘积$D_1 \times \dots \times D_m$也是：其中$e_i$是$D_i$的单位元，它在$Re_i = D_i$上作用为$1$，对$j \neq i$在$Re_j$上作用为$0$。环$M_2(k)$不是基本环：$M_2(k)E_{11} \cong M_2(k)E_{22}$，因为两者都是列模$k^2$。

::: theorem thm:mrt-basic (Morita类的基本环) {lean="none: the proof rests on the corollary on corner rings, which is not in Lean yet"}
设$R = Re_1 \oplus \dots \oplus Re_m$是左Artin环，$e_i$是完备的正交本原幂等元。选取$i_1, \dots, i_s$，使每个$Re_i$恰好同构于一个$Re_{i_j}$，并令$e = e_{i_1} + \dots + e_{i_s}$。则

1. $e$是满幂等元，且$R \sim eRe$；
2. $eRe$是一个基本环，具有分解$eRe = eRe_{i_1} \oplus \dots \oplus eRe_{i_s}$。
:::

::: proof
1. $e$是幂等元，因为$e_{i_j}$相互正交，且$Re = Re_{i_1} \oplus \dots \oplus Re_{i_s}$。每个$Re_i$与$Re$的一个直接和因子同构，因此$R$是$(Re)^m$的一个直接和因子，而$Re$是生成元。由@prop:mrt-full-idempotent知，$e$是满的，且@cor:mrt-corner给出$R \sim eRe$，其等价关系为$F(M) = eM$。

2. $F(Re) = eRe$是环$eRe$作为其自身的左模。模$Re$是$R$的直接和因子，因而是阿廷模，所以由@thm:mrt-keeps知$eRe$是左阿廷环。$e_{i_j}$位于$eRe$中，彼此正交，且它们的和$e$是$eRe$的单位。所以$eRe = \bigoplus_j (eRe)e_{i_j}$，且$(eRe)e_{i_j} = eRe_{i_j} = F(Re_{i_j})$。由@thm:mrt-keeps知，每个$F(Re_{i_j})$都是不可分解的，因此每个$e_{i_j}$在$eRe$中都是本原的。若$F(Re_{i_j}) \cong F(Re_{i_l})$，则$Re_{i_j} \cong GF(Re_{i_j}) \cong GF(Re_{i_l}) \cong Re_{i_l}$，所以$j = l$。
:::

我们称$eRe$为$R$的基本环。@exr:mrt-basic-unique表明，它在同构意义下与选择无关，且莫里塔等价的左阿廷环具有同构的基本环。

::: example ex:mrt-basic-examples (基本环)
1. 设$R = M_2(k) \times k$。幂等元$(E_{11}, 0)$、$(E_{22}, 0)$、$(0, 1)$是完备且正交的。其中每个$e$都有$eRe \cong k$，因此$\operatorname{End}_R(Re) \cong k$中除$0$和$1$外没有别的幂等元，且$e$是本原的。前两个给出同构的模。取$e = (E_{11}, 1)$，则$eRe = kE_{11} \times k \cong k \times k$。所以$M_2(k) \times k \sim k \times k$，如@ex:mrt-product中所示。
2. $\Lambda = T_2(k)$是基本环：它的主不可分解模$\Lambda E_{11}$和$\Lambda E_{22}$的维数分别为$1$和$2$（@fig:jrad-pims）。
3. 箭头代数$kA_2$与有向图$1 \xrightarrow{a} 2$同构，依据$\Lambda$、$e_1 \mapsto E_{22}$、$e_2 \mapsto E_{11}$、$a \mapsto E_{12}$，因此它是基本的。每一个无有向环的有限有向图的路径代数$kQ$都是基本的。其模$kQe_v$以从$v$出发的路径为基。空间$\operatorname{Hom}(kQe_v, kQe_w) \cong e_vkQe_w$（@prop:mrt-full-idempotent）由从$w$到$v$的路径张成。因此$kQe_v \cong kQe_w$需要双向路径，然后$v = w$。此外$e_vkQe_v = ke_v$，所以$kQe_v$是不可分解的。
:::

@fig:mrt-basic以有向图表示这些环：每个主不可分解模（至同构）对应一个顶点。

::: figure fig:mrt-basic {fig=a6-mrt-basic width=0.95}
三个莫里塔等价类及其基本环。左图：$M_2(k) \times k$有三个主不可分解模，其中两个同构，它的基本环$k \times k$有两个顶点。中图：$T_2(k)$和$kA_2$都是基本环，各有两个顶点和一条箭头。右图：$M_3(k)$属于$k$的等价类，只有一个顶点。
:::

::: algorithm alg:mrt-basic (积矩阵环的基本环) {lean="none: the proof that the method is correct rests on the basic ring of a Morita class, which is not in Lean yet"}
输入：素数$p$和大小$n_1, \dots, n_r$。输出：@thm:mrt-basic中对应$R = M_{n_1}(\mathbb{F}_p) \times \dots \times M_{n_r}(\mathbb{F}_p)$的幂等元$e$，以及$R$、$ReR$和$eRe$的维数。

1. 把$R$写成大小为$n_1 + \dots + n_r$的块对角矩阵，以各块的矩阵单位为基
2. 让$e$在每个区块的第一项有$1$，其余位置有$0$。
3. 验证$e^2 = e$以及$e$是否位于基的张成空间中。
4. 由基元素的乘积$aeb$计算$\dim ReR$，并验证它等于$\dim R$
5. 由$eae$中的乘积计算$eRe$，并验证其可交换性；返回$e$以及三个维度
:::

`examples/A6/morita`中的函数`BasicAlgebra`执行第3至5步。第4步是@prop:mrt-full-idempotent。第5步适用于$\mathbb{F}_p$上矩阵环的乘积，其基本环是$\mathbb{F}_p^r$。它排除不可交换的基本环，例如$T_2(\mathbb{F}_p)$且$e = 1$的情形。@exr:mrt-compute-basic使用了它。

## Brauer等价是莫里塔等价

::: proposition prop:mrt-brauer (Brauer等价与莫里塔等价) {lean="none: the proof rests on the Morita theorem, which is not in Lean yet"}
域$k$上的中心单代数$A$和$B$是Brauer等价的，当且仅当它们在$k$上莫里塔等价。
:::

::: proof
若$M_m(A) \cong M_n(B)$作为$k$-代数成立，则由@thm:mrt-matrix知$A \sim M_m(A) \cong M_n(B) \sim B$在$k$上成立，其函子是$k$-线性的。反之，设$F$是$k$-线性的等价。由@thm:artw-wedderburn知，$A \cong M_r(D)$和$B \cong M_s(D')$是$k$-代数，其中$D$和$D'$是除环。由@thm:mrt-keeps知，简单$A$-模$V = D^r$变为简单$B$-模$FV$，且由@thm:artw-matrix-simple知$FV \cong D'^s$是唯一的。由于$F$是完全忠实的且$k$-线性，它给出一个$k$-代数同构$\operatorname{End}_A(V) \to \operatorname{End}_B(FV)$。由@thm:artw-matrix-simple知，它们作为$k$-代数是$D^{\mathrm{op}}$和$D'^{\mathrm{op}}$，所以$D \cong D'$在$k$上成立。于是$M_s(A) \cong M_{rs}(D) \cong M_{rs}(D') \cong M_r(B)$作为$k$-代数成立，且由@def:csa-brauer-equivalence知$A$和$B$是Brauer等价的。
:::

“在$k$上”这一条件是不可缺少的。设$k = \mathbb{Q}(\sqrt 2)$、$D = (-1, \sqrt 2)_k$和$D' = (-1, -\sqrt 2)_k$。满足$i \mapsto i$和$j \mapsto j$的$k$的自同构$\sqrt 2 \mapsto -\sqrt 2$是环同构$D \to D'$，因此作为环有$D \sim D'$。以$\sqrt 2 > 0$把$k$嵌入$\mathbb{R}$。于是$D \otimes_k \mathbb{R}$有零因子$j - 2^{1/4}$，因为$j^2 = \sqrt 2$，而且在$j \mapsto 2^{-1/4}j$下$D' \otimes_k \mathbb{R} \cong (-1, -1)_{\mathbb{R}} = \mathbb{H}$。一个$k$-代数同构$D \cong D'$会给出$D \otimes_k \mathbb{R} \cong \mathbb{H}$，而它没有零因子。所以$D$和$D'$不是Brauer等价的。@fig:mrt-brauer展示了$\mathbb{R}$上单代数的莫里塔等价类。

::: figure fig:mrt-brauer {fig=a6-mrt-brauer width=0.9}
$\mathbb{R}$上简单的有限维代数分属三个莫里塔等价类，各列$M_n(\mathbb{R})$、$M_n(\mathbb{C})$和$M_n(\mathbb{H})$对应$n = 1, 2, 3$。$\mathbb{R}$和$\mathbb{H}$这两列在$\mathbb{R}$上是中心的，对应$\operatorname{Br}(\mathbb{R})$中的两个类。
:::

::: check chk:mrt-basic
1. $M_4(\mathbb{H})$的基环是什么？
2. $k \times k$是否是基本环？
3. $M_2(\mathbb{H})$和$\mathbb{H}$是Brauer等价的吗？
:::
