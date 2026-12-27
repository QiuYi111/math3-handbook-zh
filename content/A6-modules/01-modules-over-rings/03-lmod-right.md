---
title: 右模与双模
---

矩阵$M_n(k)$从左侧作用于列向量，从右侧作用于行向量（@fig:lmod-rows-columns）：行向量$u$乘以矩阵$A$得到行向量$uA$，并且$u(AB) = (uA)B$。本节介绍第二种模，以及同时带有两种作用的模。

::: figure fig:lmod-rows-columns {fig=a6-lmod-rows-columns width=0.9}
一个矩阵$A$，两个作用。左作用：$A$从左侧作用于列$v$，$Av$的各分量是$A$的各行乘以$v$。右作用：$A$从右侧作用于行$u$，$uA$的各分量是$u$乘以$A$的各列。先作用$A$，再作用$B$，在列上得到$BAv$，在行上得到$uAB$。
:::

## 右模与反环

::: definition def:lmod-right-module (右模)
设$R$是一个环。$R$上的**右模**是一个阿贝尔群$M$，带有一个乘积$M \times R \to M$，记作$(m, r) \mapsto mr$，使得对所有$r, s \in R$和$m, n \in M$，都有$(m + n)r = mr + nr$、$m(r + s) = mr + ms$、$m(rs) = (mr)s$和$m1 = m$成立。我们用$M_R$表示一个右$R$-模。
:::

::: lean def:lmod-right-module
:::

行空间$k^n$构成右$M_n(k)$-模；环$R$通过右乘成为自身的右模，它的子模就是它的右理想。在矩阵环中，右理想由行构成，正如@sec:lmod-left的左理想由列构成一样。在第$i$行以外全为零的矩阵构成$M_n(k)$的右理想，并且与行空间$k^n$同构。

右模是另一个环上的左模。唯一的困难是乘积的顺序，我们通过把$R$的乘积倒过来解决这个问题。

::: definition def:lmod-opposite-ring (反环)
**相反环** $R^{\mathrm{op}}$ 是环 $R$ 的阿贝尔群 $R$，配备乘法 $r * s = sr$。
:::

::: lean def:lmod-opposite-ring
:::

乘积$*$满足结合律，对加法满足分配律，且$1$是它的单位元，因此$R^{\mathrm{op}}$是一个环。若$R$可交换，则$R^{\mathrm{op}} = R$。

::: proposition prop:lmod-right-is-left (右模是反环上的左模)
设$M$是右$R$-模。则$M$是左$R^{\mathrm{op}}$-模，作用为$r \cdot m = mr$；每个左$R^{\mathrm{op}}$-模都这样得到。
:::

::: proof
只需验证公理3：$(r * s) \cdot m = m(sr) = (ms)r = r \cdot (s \cdot m)$。其余公理在两种形式下相同。反过来，将上述步骤倒推即可。
:::

::: lean prop:lmod-right-is-left
:::

因此，左模的每个定理都有一个对应的右模定理，我们只需证明其中一个。对某些环来说，反环与原来的环没有本质区别。

::: example ex:lmod-opposites (反环)
1. 对于群代数，$g \mapsto g^{-1}$可延拓为同构$k[G] \to k[G]^{\mathrm{op}}$，因为$(gh)^{-1} = h^{-1}g^{-1}$。
2. 对于上三角矩阵$T_2(k)$，映射$A \mapsto JA^{\mathsf{T}}J$（其中$J = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$）是同构$T_2(k) \to T_2(k)^{\mathrm{op}}$。它相当于把矩阵沿副对角线反射（@fig:lmod-opposite）。
3. 对于$M_n(k)$，转置是同构$M_n(k) \to M_n(k)^{\mathrm{op}}$（@exr:lmod-transpose-op）。在此同构下，带有右作用$uA$的行$u$变为带有左作用$A^{\mathsf{T}}u^{\mathsf{T}}$的列$u^{\mathsf{T}}$（@fig:lmod-rows-columns）。
:::

::: figure fig:lmod-opposite {fig=a6-lmod-opposite width=0.9}
环$T_2(k)$及其反环。左图：在基$e_{11}$、$e_{12}$、$e_{22}$上$T_2(k)$的乘积表，行因子在左。右图：$T_2(k)^{\mathrm{op}}$的乘积表，即第一个表的转置。把每个矩阵沿副对角线反射会交换$e_{11}$和$e_{22}$、固定$e_{12}$，并把第一个表变为第二个表。
:::

共轭$q \mapsto \bar q$对四元数也起同样的作用（@exr:lmod-quaternion-op）。有些环不与它的反环同构；对这样的环，左模和右模的表现可能不同。

## 双模

一个群常常同时带有某个环的左作用和另一个环的右作用，而且两者互不干扰。

::: definition def:lmod-bimodule (双模)
设$R$和$S$是环。关于$R$和$S$的**双模**（或称$(R, S)$-双模）是一个阿贝尔群$M$，它既是左$R$-模，又是右$S$-模，且对所有$r \in R$、$m \in M$和$s \in S$都满足$(rm)s = r(ms)$。我们记作${}_R M_S$。
:::

::: lean def:lmod-bimodule
:::

::: example ex:lmod-bimodules (双模)
1. 每个环$R$通过两侧的乘法都是$(R, R)$-双模。结合律就是条件$(rm)s = r(ms)$。它的子双模就是它的双边理想。
2. $k$上的$m \times n$矩阵构成$(M_m(k), M_n(k))$-双模，其中$A X B$表示矩阵乘积。
3. 若$R \subseteq S$是子环，则$S$是$(S, R)$-双模，也是$(R, S)$-双模。例如$\mathbb{H}$是$(\mathbb{H}, \mathbb{C})$-双模，其中$\mathbb{C} = \mathbb{R} + \mathbb{R}i$从右侧作用。子环$\mathbb{C}$不是$(\mathbb{H}, \mathbb{C})$-双模，因为$j \cdot 1 = j$不在$\mathbb{C}$中。
:::

最后一个例子说明了双模的用途。左$\mathbb{H}$-模$\mathbb{H}$通过右作用成为$\mathbb{C}$上的向量空间，基为$1$和$j$，因为每个四元数都形如$z + ju$，其中$z, u \in \mathbb{C}$。四元数$z + wj$（见@sec:lmod-left）是$z + j\bar w$，因为$jz = \bar z j$给出$wj = j\bar w$。用四元数左乘对右作用是$\mathbb{C}$-线性的，这由条件$(rm)s = r(ms)$可知，所以它对应一个$2 \times 2$复矩阵。这就把四元数表示为$2 \times 2$个复矩阵，很像@sec:lmod-left中的情形（@exr:lmod-hamilton），第13章还会再讨论它们。

环的中心$Z(R) = \{z : zr = rz \text{ for all } r \in R\}$（A4，@def:rng-center）是一个交换子环。每个左$R$-模都是$Z(R)$上的模，且由于中心元素与$R$中所有元素都可交换，映射$m \mapsto zm$对每个$z \in Z(R)$都是左$R$-模同态。对于$M_n(k)$，中心是标量矩阵；对于$\mathbb{H}$，中心是$\mathbb{R}$。

::: check chk:lmod-right
1. 证明：第二行为$0$的$2 \times 2$矩阵全体是$M_2(k)$的右理想，但不是左理想。
2. 写出$i * j$在$\mathbb{H}^{\mathrm{op}}$中的乘积。
3. $2 \times 3$矩阵在哪些矩阵环上通过矩阵乘法成为左模？在哪些矩阵环上成为右模？
:::
