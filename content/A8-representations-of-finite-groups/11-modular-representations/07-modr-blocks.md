---
title: 块
---

矩阵$C_{S_3, 2} = \operatorname{diag}(2, 1)$分成两个块，而$C_{S_4, 2}$不然。这种分裂来自$k[G]$的中心。

## k[G] 的块

中心幂等元$f \ne 0$称为本原的，如果它不是两个非零正交中心幂等元之和。由于$Z(k[G])$是有限维的，$1 = f_1 + \dots + f_s$，其中$f_i$是两两正交的本原中心幂等元。它们唯一：对任一本原中心幂等元$f$，每个$ff_i$是$0$或$f$，同时又是$0$或$f_i$，所以$f$是某个$f_i$。

::: definition def:modr-block (块)
群代数$k[G]$关于$f_i$的**块**是双边理想$B_i = k[G]f_i$。于是作为环有$k[G] = B_1 \times \dots \times B_s$。
:::

::: lean def:modr-block
:::

模$M$是$f_1M \oplus \dots \oplus f_sM$，所以不可分解模落在一个块中：某个$f_i$在它上面作用为$1$，其余的作用为$0$。于是$f_i$在其所有合成因子上作用为$1$。所以每个$P_j$及其合成因子都在同一个块中，且$C$是块对角的。

这些块也分裂$\operatorname{Irr}(G)$。设$\rho$的矩阵属于$\mathrm{GL}_d(R)$。类和$z_K$作用为标量$\omega_\chi(z_K)$（@def:chor-central-character），且$\rho(z_K)$的元素属于$R$，所以$\omega_\chi(z_K) \in R$。$z_K$的约化是$k[G]$中的类和，它作用在$k^d$上为$\theta(\omega_\chi(z_K))$。由@prop:chor-class-sums的证明，类和张成$Z(k[G])$。所以中心在$k^d$上按标量作用，且恰有一个$f_i$作用为$1$。因此$\bar\chi$的所有合成因子都在同一个块中，这就是$\chi$所在的块。

对$p = 2$处的$S_3$，有两个块：$\{1, \operatorname{sgn}\}$和$\{\chi_2\}$。对$p = 3$处的$S_3$和$p = 2$处的$S_4$，只有一个块，因为$C$不是块对角的。对$p = 3$处的$S_4$，@fig:modr-blocks显示有三个：$\{1, \operatorname{sgn}, \chi_2\}$、$\{\chi_3\}$和$\{\chi_3'\}$。

::: figure fig:modr-blocks {fig=a8-modr-blocks width=0.9}
$S_4$的不可约特征标，按$p = 2$和$p = 3$分块，每块下方列出该块的单模。
:::

## 缺陷为零

::: theorem thm:modr-defect-zero (缺陷为零的块) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
设$|G| = p^am$且$p \nmid m$，又设$\chi \in \operatorname{Irr}(G)$且$p^a \mid \chi(1)$。则$\chi$是其块中唯一的不可约特征。它的约化$\bar\chi$是单模，也是投射模，并且是该块唯一的单模。
:::

::: proof
设$n = \chi(1)$，并设$e = e_\chi$为@thm:chor-central-idempotents。由@thm:bpq-degree-divides得$n/|G| = 1/b$，其中$b \mid m$，所以$p \nmid b$。值$\overline{\chi(g)} = \chi(g^{-1})$属于$\mathbb{Z}[\zeta]$，所以$e \in R[G]$。设$\rho$的矩阵属于$\mathrm{GL}_n(R)$。对$X \in M_n(R)$，令
$$ a_X = \frac{n}{|G|}\sum_{g \in G}\operatorname{tr}\bigl(\rho(g^{-1})X\bigr)\,g \in R[G] . $$
由@thm:chor-fourier-inversion得$\rho(a_X) = X$，而$a_X$在其余不可约表示上作用为$0$，所以$a_Xe = a_X$。于是$\rho$把$R[G]e$映到$M_n(R)$上，且它在$\mathbb{C}[G]e$上是单射，所以也是单射。由于$e$是中心幂等元，$R[G] = R[G]e \times R[G](1 - e)$。对系数应用$\theta$。它在$R[G]e$上的核是$\mathfrak{p}R[G]e$，所以$F[G]\bar e \cong M_n(F)$。于是$k[G] = k[G]\bar e \times k[G](1 - \bar e)$，其中$k[G]\bar e \cong M_n(k)$。它的中心是$k\bar e$，所以$\bar e$是本原的。因此$k[G]\bar e$是一个只有一个单模的块，该单模的维数为$n$，且是投射的，因为它是$k[G]$的直和项。在$\bar\chi$上，$\bar e$作用为$\theta(\rho(e)) = I$，所以$\bar\chi$就是这个单模。对$\psi \ne \chi$，$e$作用在$\psi$上为$0$，所以$\bar e$作用在$\bar\psi$上为$0$。
:::

我们说这样的块缺陷为零。例子有：在$p = 2$和$\chi_3$处的$S_3$的$\chi_2$，以及$p = 3$处的$S_4$的$\chi_3'$。对阶为$2^3 \cdot 3 \cdot 5$的$S_5$，@fig:modr-defect给出各次数：没有一个被$8$整除，次数$6$被$3$整除，两个次数$5$都被$5$整除。

::: figure fig:modr-defect {fig=a8-modr-defect width=0.9}
$S_5$的七个次数$1, 1, 4, 4, 5, 5, 6$，并列出各素数的完整幂$8$、$3$和$5$。对$p$，如果完整幂整除该次数，就作标记。
:::

## 理论的后续方向

每个块都有一个缺陷群，这是一个$p$-子群，用来衡量它与缺陷零的距离。Green对应将$G$的不可约模与一个顶点$Q$，即一个$p$-子群，对应到$N_G(Q)$的不可约模。Brauer的主要定理将缺陷群为$Q$的$G$的块与$N_G(Q)$的块对应起来[@alperin1986]。这些工具导致了A15有限群论（@fig:modr-map）。

::: figure fig:modr-map {fig=a8-modr-map width=0.9}
从本章到Green对应与Brauer主要定理，再到A15 Finite Group Theory。
:::

::: check chk:modr-blocks
1. $k[C_p]$有多少个块？
2. $A_4$的哪些特征标在$p = 3$处缺陷为零？
3. 当$p$整除$|G|$时，为什么平凡特征标不可能缺陷为零？
:::
