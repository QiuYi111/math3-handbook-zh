---
title: 再次讨论初等因子与若尔当标准形
---

当$d$有互素因子时，伴随块$C(d)$可以进一步分解。这种分解利用$d$分解为不可约多项式（@prop:minp-unique-factorization）。它给出第二种标准形；当$\chi_A$分裂时，就得到若尔当标准形。

::: proposition prop:rcf-companion-split (伴随矩阵按互素因子分解) {lean="none: Mathlib has no companion matrix of a polynomial"}
设$p = q_1^{e_1} \cdots q_r^{e_r}$，其中$q_1, \dots, q_r$是互异的首一不可约多项式。则
$$ C(p) \sim C(q_1^{e_1}) \oplus \dots \oplus C(q_r^{e_r}). $$
:::

::: proof
设$R$为右边部分。由@lem:rcf-companion-smith知，$xI - R$等价于一个对角矩阵，其对角元素为$q_1^{e_1}, \dots, q_r^{e_r}$和1。对角矩阵的每个$n - 1$阶非零子式都是除一个以外的所有对角元素之积。去掉$q_j^{e_j}$后得到的乘积不能被$q_j$整除。因此，没有不可约多项式能整除所有这些子式，故$D_{n-1} = 1$。于是对$j < n$有$D_j = 1$，且$D_n = p$。所以$R$只有一个不变因子$p$，与$C(p)$相同，而@thm:rcf-similarity得出$C(p) \sim R$。
:::

将此方法应用于有理标准形的每一个块。

::: definition def:rcf-elementary-divisors (初等因子)
设$A$的不变因子为$d_1, \dots, d_s$。将每个$d_i$表示为互异的首一不可约多项式$q$的幂的乘积$q^e$，且满足$e \geq 1$。对每一对$(i, q)$，列出这些幂，得到的列表即为$A$的**初等因子**。
:::

::: lean def:rcf-elementary-divisors
:::

::: theorem thm:rcf-elementary-form (初等因子形式) {lean="none: Mathlib has no companion matrix of a polynomial and no elementary divisors of a matrix"}
每一$A$都与它的初等因子的伴随矩阵$C(q^e)$的直和相似。两个矩阵相似当且仅当它们有相同的初等因子列表。
:::

::: proof
第一个命题是@thm:rcf-rational-form，每个块上都有@prop:rcf-companion-split。对于第二个命题，不变因子通过定义给出初等因子。反之，初等因子的列表也给出不变因子。对每个$q$，将其幂按顺序排列，$e_1 \geq e_2 \geq \dots$。然后$d_s$是$q^{e_1}$的乘积，$d_{s-1}$是$q^{e_2}$的乘积，依此类推，直到$q^0 = 1$，其中$q$的列表结束。这成立是因为$d_{s-1} \mid d_s$迫使$d_{s-1}$中的每个指数不超过$d_s$中的指数。因此，具有相同初等因子的两个矩阵具有相同的不变因子，且@thm:rcf-similarity适用。
:::

@fig:rcf-elementary-grid展示了梯子@fig:rcf-divisibility-ladder的双向路径。行是不变因子，列是不可约多项式，每个单元格中包含一个指数。

::: figure fig:rcf-elementary-grid {fig=a2-rcf-elementary-grid width=0.8}
$x - 1$与$x^2 + 1$在@fig:rcf-divisibility-ladder的不变因子$d_1, d_2, d_3$中的指数。每个非零格对应一个初等因子：$x - 1$、$x - 1$、$(x - 1)^2$、$x^2 + 1$和$x^2 + 1$。每一列自下而上升高。按行读回即得$d_i$。
:::

## 再次讨论若尔当标准型

当$q = x - \lambda$时，块$C((x - \lambda)^k)$与第六章的若尔当块相似。

::: lemma lem:rcf-jordan-block (一个若尔当块是一个伴随矩阵) {lean="none: Mathlib has no companion matrix of a polynomial"}
$J_k(\lambda) \sim C\big((x - \lambda)^k\big)$.
:::

::: proof
在$xI - J_k(\lambda)$中，删除第一列和最后一行。剩下的部分对角线为$-1$，其上方全为零，因此该余子式是$(-1)^{k-1}$，且$D_{k-1} = 1$。行列式为$(x - \lambda)^k$。所以$J_k(\lambda)$有一个不变因子$(x - \lambda)^k$，如同伴矩阵（@lem:rcf-companion-smith），且@thm:rcf-similarity成立。
:::

::: corollary cor:rcf-jordan-again (由初等因式得到的若尔当标准形) {lean="none: the proof needs the elementary divisor form, which Mathlib does not have"}
若$\chi_A$在$F$上分裂，则$A$的每个初等因子都是$(x - \lambda)^k$的一个特征值$\lambda$的。
$$ A \sim \bigoplus J_k(\lambda), $$
每个初等因子对应一个块 $(x - \lambda)^k$。约当标准形在块的顺序上是唯一的。
:::

::: proof
若$\chi_A$分裂，则$\chi_A = d_1 \cdots d_s$的唯一首一不可约因式为$x - \lambda$。将每个块$C((x - \lambda)^k)$中的@thm:rcf-elementary-form替换为$J_k(\lambda)$，并带有@lem:rcf-jordan-block。这些块恢复出初等因式，而它们是相似变换下的不变量，因此该形式是唯一的。
:::

这是第六章的定理，附有新的证明。第六章在每个广义特征空间内构建了向量链。本章在$F[x]$上计算了史密斯标准形，然后进行分解。@fig:rcf-two-paths描绘了两条路径。第二条路径也给出了两组不变因子之间的对应关系。块的数量$J_\cdot(\lambda)$等于$x - \lambda$能整除的不变因子的个数。对于$\lambda$，最大的块的大小等于$x - \lambda$在$d_s = m_A$中的指数。

::: figure fig:rcf-two-paths {fig=a2-rcf-two-paths width=0.9}
从矩阵 $A$ 出���，经过分解 $\chi_A$，到达它的若尔当标准形，有两条路径。第6章的路径（左）经过广义特征空间和 $(A - \lambda I)^k$ 的秩。本章的路径（右）经过 $xI - A$ 的史密斯标准形、不变因子和初等因子。
:::

::: example ex:rcf-elementary-jordan (从不变因子到若尔当标准形)
设$A$的不变因子为$x - 1$、$(x - 1)(x + 2)$和$(x - 1)^2 (x + 2)^2$。其初等因子为$x - 1$、$x - 1$、$(x - 1)^2$、$x + 2$和$(x + 2)^2$。所以
$$ A \sim J_1(1) \oplus J_1(1) \oplus J_2(1) \oplus J_1(-2) \oplus J_2(-2). $$
在$\mathbb{Q}$上，有理标准型包含三个块$C(x - 1)$、$C(x^2 + x - 2)$和$C\big((x - 1)^2 (x + 2)^2\big)$，尺寸分别为$1$、$2$和$4$。
:::

::: pitfall pit:rcf-elementary-field (初等因数依赖于数域)
不变因子与域无关（第7.7节），而初等因子则依赖于域。旋转$C(x^2 + 1)$在$\mathbb{R}$上的初等因子为$x^2 + 1$，两个初等因子$x - i$和$x + i$在$\mathbb{C}$上。
:::

::: check chk:rcf-elementary-divisors
一个在$\mathbb{Q}$上的矩阵有初等因式$x$、$x^2$、$x^2$、$x - 1$和$x^2 - 2$。求其不变因子及其大小。它在$\mathbb{R}$上的若尔当标准形是什么？
:::
