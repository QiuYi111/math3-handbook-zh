---
title: 若尔当型的存在性
---

$N = T - \lambda$的一条链是列表$v_1, \dots, v_k$，满足$N v_1 = 0$，并且对$j \geq 2$有$N v_j = v_{j-1}$。用$T$来表示，就是
$$ T v_1 = \lambda v_1, \qquad T v_j = \lambda v_j + v_{j-1} \quad (2 \leq j \leq k). $$
因此，在这条链张成的空间上，$T$的矩阵对角线元素为$\lambda$，对角线正上方的元素为 1。这些矩阵就是构成若尔当标准形的各部分。

::: definition def:jor-block (若尔当块)
设$\lambda$属于$F$，且$k \geq 1$。**若尔当块**$J_k(\lambda)$是$k \times k$矩阵：对角线上的每个元素为$\lambda$，位置$(i, i+1)$上的元素为$1$，其余位置为$0$：
$$ J_k(\lambda) = \begin{bmatrix} \lambda & 1 & & \\ & \lambda & \ddots & \\ & & \ddots & 1 \\ & & & \lambda \end{bmatrix} = \lambda I_k + N_k. $$
这里$N_k = J_k(0)$是幂零移位算子，具有$N_k e_1 = 0$和$N_k e_j = e_{j-1}$。
:::

::: lean def:jor-block
:::

对于$k = 1$，该块是$1 \times 1$矩阵$[\lambda]$。块$J_k(\lambda)$有一个特征值$\lambda$，其特征多项式和最小多项式均为$(x - \lambda)^k$，其特征空间是$e_1$的直线。因此，具有$k \geq 2$的块不可对角化。

::: definition def:jor-form (若尔当矩阵，若尔当型)
一个**若尔当矩阵**是一个分块对角矩阵
$$ J = \begin{bmatrix} J_{k_1}(\lambda_1) & & \\ & \ddots & \\ & & J_{k_s}(\lambda_s) \end{bmatrix} = J_{k_1}(\lambda_1) \oplus \cdots \oplus J_{k_s}(\lambda_s), $$
其中$\lambda_i$不必互不相同。算子$T$的一个**Jordan 形**，是一个 Jordan 矩阵；它也是$T$在$V$的某个基下的矩阵。这样的基称为$T$的一个 Jordan 基。方阵$A$的一个 Jordan 形，是与$A$相似的 Jordan 矩阵。
:::

::: lean def:jor-form
:::

@fig:jor-block-shape展示了这种形状。对角线以外只有对角线正上方的元素可能非零，并且每到两个块的分界处就停下。

::: figure fig:jor-block-shape {fig=a2-jor-block-shape width=0.65}
若尔当矩阵$J_3(2) \oplus J_1(2) \oplus J_2(-1) \oplus J_1(-1)$。对角线上是特征值。每个阴影方块是一个块，块内对角线正上方的元素是$1$。其余所有元素都是$0$。
:::

::: theorem thm:jor-existence (Jordan 形的存在性)
设$T$是有限维空间$V \neq \{0\}$上关于$F$的算子，且$\chi_T$在$F$上可分。则$T$有若尔当标准形。在$T$的每一个若尔当标准形中：

1. 对角线上的元素是$T$的特征值，每个$\lambda$出现的次数等于其代数重数；
2. 具有特征值$\lambda$的块的数量是$\lambda$的几何重数；
3. 具有特征值$\lambda$的最大块的大小是$m_T$中$x - \lambda$的指数。
:::

::: proof
由@thm:jor-decomposition，$V = G_{\lambda_1} \oplus \dots \oplus G_{\lambda_k}$，且每个$G_{\lambda_i}$都是不变的。在$G_{\lambda_i}$上，算子$N_i = T - \lambda_i$是幂零的（@prop:jor-generalized-invariant），所以$G_{\lambda_i}$对$N_i$有链基（@thm:jor-nilpotent-structure）。在这个基下，$N_i$的矩阵是一些移位矩阵$N_{k}$的直和，所以$T|_{G_{\lambda_i}} = \lambda_i + N_i$的矩阵是一些块$J_k(\lambda_i)$的直和。这些基的并是$V$的一个基，在这个基下$T$的矩阵是若尔当矩阵。

现在设$J = J_{k_1}(\mu_1) \oplus \dots \oplus J_{k_s}(\mu_s)$为$T$的任意一个若尔当标准形。它是上三角矩阵，所以$\chi_T = \chi_J = \prod_j (x - \mu_j)^{k_j}$，第一部分得证。对于第二部分，$J - \lambda I$是分块对角矩阵，其中的块为$J_{k_j}(\mu_j - \lambda)$。满足$\mu_j \neq \lambda$的块可逆；满足$\mu_j = \lambda$的块是移位矩阵$N_{k_j}$，它的核的维数为$1$。所以$\dim \ker (J - \lambda I)$就是特征值为$\lambda$的块的个数。对于第三部分，多项式$p$使$J$为零，当且仅当它使每个块都为零。$J_k(\mu)$的最小多项式是$(x - \mu)^k$，所以$p$使$J$为零，当且仅当每个$(x - \mu_j)^{k_j}$都整除$p$。具有这一性质的最低次首一多项式$p$，对每个$\lambda$，其指数等于特征值为$\lambda$的最大块的阶数。
:::

::: lean thm:jor-existence
:::

::: example ex:jor-existence (两个若尔当标准形)
对于$A$中的@ex:jor-four，@ex:jor-chains的链基是一个若尔当基。取$S = [\, s_1 \mid s_2 \mid s_3 \mid s_4 \,]$，其中$s_1 = (1, 0, 1, 2)$，$s_2 = (0, -1, 0, -1)$，$s_3 = e_1$，$s_4 = e_4$，
$$ S^{-1} A S = J_3(2) \oplus J_1(2) = \begin{bmatrix} 2 & 1 & 0 & 0 \\ 0 & 2 & 1 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 2 \end{bmatrix}. $$
特征值$2$的代数重数为$4$，几何重数为$2$（两个块），在$m_A$中的指数为$3$（最大块）。对于$B$中的@ex:jor-three，$B - 3I$的链$(1, 0, 1), e_2$和特征向量$e_3$给出$J_2(3) \oplus J_1(2)$。
:::

该定理可从若尔当标准形直接读出$\chi_T$和$m_T$。它也再次给出第5章的对角化判别法：$T$可对角化，当且仅当每个块的大小为$1$，即$m_T$没有重根（@thm:minp-diagonalizable）。在$\mathbb{C}$上，每个特征多项式都分解为一次因子的乘积，于是就得到大多数书上陈述的形式。

::: corollary cor:jor-complex (每一个复矩阵都有一个若尔当标准形。)
每个复方阵$A$都相似于一个若尔当矩阵：存在可逆的复矩阵$S$和若尔当矩阵$J$，使得$A = S J S^{-1}$。
:::

::: lean cor:jor-complex
:::

若尔当基远不唯一。在@ex:jor-chains中，我们可以把$e_1$换成$e_1 + e_4$，或换成$2 e_1$，就得到另一条长度为$3$的链。块的排列顺序也可以任意改变。第6.5节证明，这些块本身不会改变：除去顺序，它们只由$T$决定。

::: pitfall pit:jor-ones-position (1 在对角线上方还是下方)
本书把$J_k(\lambda)$中的 1 放在对角线上方，有些书把它们放在对角线下方。两种约定相差一个基的倒序：如果$P$把$e_1, \dots, e_k$的顺序颠倒，那么$P^{-1} J_k(\lambda) P$中的 1 就在对角线下方。按一种约定成立的定理，经过这个基变换后在另一种约定下仍然成立。
:::

::: check chk:jor-existence
写出一个满足$\chi = (x - 1)^3 (x + 2)^2$、$m = (x - 1)^2 (x + 2)$的若尔当矩阵。它在块的排列顺序之外是否唯一？
:::
