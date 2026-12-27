---
title: 射影模与 Cartan 矩阵
---

A6 遇到了 Artin 环的主不可分解模（@def:jrad-principal-indecomposable），并说对$k[G]$来说，它们就是本理论中的射影模。这里我们使用它们。

## 主不可分解模

由@prop:jrad-pim-simple，每个$S_j$都是一个主不可分解模$P_j = k[G]e$的顶$P_j/JP_j$，且在相差同构的意义下唯一。由于$k[G]/J \cong \bigoplus_j S_j^{n_j}$，其中$n_j = \dim S_j$（@cor:artw-closed），提升的幂等元给出
$$ k[G] \cong P_1^{n_1} \oplus \dots \oplus P_l^{n_l} . $$
每个$P_j$都是$k[G]$的直和项，所以它是射影的。取维数，得到$|G| = \sum_j n_j\dim P_j$。

::: definition def:modr-cartan (Cartan 矩阵) {lean="none: the definition counts the composition factors of the projective indecomposable modules, and Mathlib has no such counts for representations, so it is left to a later pass"}
设$c_{ij}$为$S_i$作为$P_j$的组分因子出现的次数。群代数的**Cartan 矩阵**$k[G]$是$l \times l$矩阵$C = (c_{ij})$。它的元素是 Cartan 不变量。
:::

所以$\dim P_j = \sum_i c_{ij}n_i$，并且$c_{jj} \ge 1$。

::: theorem thm:modr-cdc (Brauer 互反律) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
$C = D^{\mathsf T}D$。特别地，$C$是对称的。
:::

我们仅在$p \nmid |G|$时证明它。则$k[G]$是半单的，所以$J = 0$和$P_j = S_j$。因此$C = I$，且由@cor:modr-coprime得$D^{\mathsf T}D = I$。一般情形将每个$P_j$提升为$R$上的格子，并从两个角度计数[@serre1977, 第三部分]。@exr:modr-reciprocity概述了这一过程。

## 例子

对于$C_p$，唯一的不可约主模是$k[G] = J_p$，具有$p$个平凡因子。因此$C = (p)$。矩阵$D$是一列由$p$个$1$构成的条目，且$D^{\mathsf T}D = (p)$。

对$p = 2$处的$S_3$，@sec:modr-indecomposable发现$k[G] = P_1 \oplus V_0^2$，其中$P_1$的维数为$2$，且有两个平凡因子。因此$P_{V_0} = V_0$，且$C = \operatorname{diag}(2, 1)$。

对于$p = 3$处的$S_3$，令$s = (1\,2)$。则$e = -(1 + s)$是幂等元，因为$(1 + s)^2 = 2(1 + s)$。模$k[G]e$以$ge$为基，其中$g$属于$\langle s \rangle$的一组陪集代表。因此它是@sec:modr-opening的置换模$k^3$。它的子模构成一条链，因子为$1$、$\operatorname{sgn}$和$1$，所以它是不可分解的，顶层为$1$。因此$P_1 = k^3$，且$P_{\operatorname{sgn}} = P_1 \otimes \operatorname{sgn}$。这给出
$$ C_{S_3, 3} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}, \qquad \det C = 3 , $$
而$D^{\mathsf T}D$对@prop:modr-small的矩阵$D_{S_3, 3}$也一样。

对$p = 2$处的$S_4$，由@thm:modr-cdc和$D_{S_4, 2}$得到@fig:modr-cartan的矩阵：
$$ C_{S_4, 2} = \begin{pmatrix} 4 & 2 \\ 2 & 3 \end{pmatrix}, \qquad \det C = 8 . $$
于是$\dim P_1 = 4 + 2 \cdot 2 = 8$，$\dim P_{V_0} = 2 + 3 \cdot 2 = 8$，从而$1 \cdot 8 + 2 \cdot 8 = 24$。对$p = 3$处的$S_4$，$\det C = 3$，每个$P_j$的维数为$3$，所以$\sum_j n_j \dim P_j = 3(1 + 1 + 3 + 3) = 24$。

::: figure fig:modr-cartan {fig=a8-modr-cartan width=0.9}
$S_4$在$p = 2$处的乘积$D^{\mathsf T}D$。元素$4$数的是第一列中为$1$的那四行，元素$2$数的是两列中都为$1$的行。
:::

在每个例子中，$\det C$是$p$的幂。该软件包在$S_5$处求出$\det C = 16$和$9$，在$p = 2$和$3$处。

::: check chk:modr-cartan
1. 求$C$在$C_2 \times C_2$中的$p = 2$。
2. 用$C_{S_3, 2}$求出$\dim P_1$和$\dim P_{V_0}$，并验证$|G| = \sum_j n_j\dim P_j$。
3. 由$D_{S_4, 3}$求$p = 3$处$S_4$的$C$。
:::
