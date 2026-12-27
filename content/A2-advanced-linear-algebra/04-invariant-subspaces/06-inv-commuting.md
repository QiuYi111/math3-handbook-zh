---
title: 可交换的算子
---

$V$上的两个算子$S$和$T$可交换，当且仅当$ST = TS$。一个算子的多项式彼此可交换；在量子力学中，两个物理量能同时精确测量，当且仅当它们的算子可交换。本节说明：可交换的算子有共同的不变子空间，进而有共同的特征向量和三角化基。

::: proposition prop:inv-commuting-eigenspaces (可交换的算子保持彼此的不变子空间)
设$ST = TS$。则$\ker S$、$\operatorname{im} S$以及$S$的每个特征子空间都在$T$下不变。
:::

::: proof
如果$Su = 0$，那么$S(Tu) = T(Su) = T0 = 0$，所以$Tu$属于$\ker S$。如果$v = Sx$，那么$Tv = TSx = S(Tx)$属于$\operatorname{im} S$。$S$属于特征值$\lambda$的特征子空间是$\ker(S - \lambda I)$，并且$S - \lambda I$与$T$可交换。因此第一部分适用于它。
:::

::: lean prop:inv-commuting-eigenspaces
:::

@fig:inv-commuting-eigenspaces给出了一个例子：一个属于$A$的特征子空间是一个平面，矩阵$B$把它映到自身，其中$AB = BA$。

::: figure fig:inv-commuting-eigenspaces {fig=a2-inv-commuting-eigenspaces width=0.6}
对于特征值$1$，$A = \operatorname{diag}(1, 1, 2)$的特征子空间是$E$，即平面$z = 0$。与$A$可交换的矩阵$B$把$E$中的每个向量$u$映为$E$中的向量$Bu$。这里$B$把该平面旋转$60^\circ$，并把$z$轴拉伸为原来的$\tfrac{3}{2}$倍。
:::

::: proposition prop:inv-common-eigenvector (一个共同特征向量) {lean="none: Mathlib has the joint generalized eigenspaces of commuting operators, but not a common eigenvector of two commuting operators with split characteristic polynomials"}
设$V \neq \{0\}$是$F$上的有限维空间，$S$和$T$是$V$上可交换的算子，且它们的特征多项式在$F$上完全分裂。则$S$和$T$有共同的特征向量。在$\mathbb{C}$上，对任意一对可交换算子都成立。
:::

::: proof
$S$的特征多项式在$F$中有一个根$\lambda$，所以$S$关于$\lambda$的特征子空间$E$不是$\{0\}$。由@prop:inv-commuting-eigenspaces，它在$T$下不变。由@cor:inv-charpoly-factors，$T|_E$的特征多项式整除$T$的特征多项式，因此它完全分裂，所以$T|_E$在$E$中有一个特征向量$v$。于是$Tv = \mu v$，并且$Sv = \lambda v$，因为$v$属于$E$。
:::

::: proposition prop:inv-simultaneous-triangular (同时三角化) {lean="none: the statement uses triangularizable operators, which Mathlib does not have"}
设$S$和$T$是空间$V$上可交换的算子，其中$1 \leq \dim V < \infty$，并且它们的特征多项式在$F$上完全分裂。则$V$的一组基使$S$和$T$都成为上三角矩阵。
:::

::: proof
沿用@thm:inv-triangularization的证明，用@prop:inv-common-eigenvector给出的一个共同特征向量$v_1$。直线$U = \operatorname{span}(v_1)$在两个算子的作用下都不变。商算子可交换，因为$(S/U)(T/U)(v + U) = STv + U = TSv + U = (T/U)(S/U)(v + U)$。由@cor:inv-charpoly-factors，它们的特征多项式完全分裂。因此，通过归纳，$V/U$的一组基$c_2, \dots, c_n$使两个算子都成为三角矩阵。像该证明中那样，把它提升为$v_2, \dots, v_n$的一组基。
:::

对于可对角化的算子，我们还能说得更多。首先，限制到不变子空间后仍可对角化。

::: lemma lem:inv-restriction-diagonalizable (可对角化算子的限制) {lean="none: Mathlib has the restriction of a semisimple operator, but no diagonalizable operators in the sense of a basis of eigenvectors"}
设$T$在有限维$V$上可对角化，且$U$在$T$下不变。则$T|_U$可对角化。
:::

::: proof
设$\mu_1, \dots, \mu_r$是$T$的互异特征值，对应的特征子空间为$E_1, \dots, E_r$，于是由@ex:inv-eigenspace-sum得$V = E_1 \oplus \dots \oplus E_r$。取$u$属于$U$，并写成$u = x_1 + \dots + x_r$，其中$x_l$属于$E_l$。固定$i$，把所有$l \neq i$对应的算子$T - \mu_l I$乘起来。当$l \neq i$时，这个乘积把$x_l$映为$0$；它把$x_i$映为$c_i x_i$，其中$c_i$接着是$\mu_i - \mu_l$在所有$l \neq i$上的乘积。因此$u$的像是$c_i x_i$。由@prop:inv-sum-intersection知，子空间$U$在每个$T - \mu_l I$下不变，因此在它们的乘积下也不变，所以$c_i x_i$属于$U$。由于$c_i \neq 0$，故$x_i$属于$U$。于是$U = (U \cap E_1) + \dots + (U \cap E_r)$，且由@thm:inv-direct-sum-many的判定2知这个和是直和。每个$U \cap E_l$的一组基由特征向量组成，把这些基合在一起，就得到$U$的一组由$T|_U$的特征向量组成的基。
:::

::: theorem thm:inv-simultaneous-diagonal (同时对角化) {lean="none: Mathlib has no diagonalizable operators in the sense of a basis of eigenvectors, so no common basis of eigenvectors of two of them"}
设$S$和$T$是有限维空间$V$上的可对角化算子。$V$的一组基由$S$和$T$的公共特征向量组成，当且仅当$ST = TS$。
:::

::: proof
如果一组基使两个矩阵都是对角矩阵，那么这两个矩阵可交换，所以$ST = TS$。现在设$ST = TS$，并设$V = E_1 \oplus \dots \oplus E_r$是按$S$的特征子空间作的分解。由@prop:inv-commuting-eigenspaces，每个$E_l$都在$T$下不变。由@lem:inv-restriction-diagonalizable，$E_l$有一组由$T$的特征向量组成的基。它们中的每一个也是$S$的特征向量，因为它属于$E_l$。由@thm:inv-direct-sum-many的判定5，把这些基合在一起，就得到$V$的一组基。
:::

::: example ex:inv-commuting-pair (一对可交换的矩阵)
设 $S = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ 和 $T = \begin{bmatrix} a & b \\ b & a \end{bmatrix}$。两个乘积 $ST$ 和 $TS$ 均为 $\begin{bmatrix} b & a \\ a & b \end{bmatrix}$。矩阵 $S$ 的特征向量 $(1, 1)$ 和 $(1, -1)$，对应的特征值分别为 $1$ 和 $-1$，也是矩阵 $T$ 的特征向量，对应的特征值分别为 $a + b$ 和 $a - b$。
:::

::: pitfall pit:inv-not-every-eigenvector (一个公共特征向量，但不是每个特征向量)
若$ST = TS$，$S$的一个特征向量未必是$T$的特征向量。恒等算子$I$与每个$T$都可交换，且每个非零向量都是$I$的特征向量。这些命题只给出一个公共特征向量，或一组公共基，不能给出更多。@thm:inv-simultaneous-diagonal的证明必须在$S$的每个特征子空间内小心选取基。
:::

这些结果推广到任意两两可交换的算子族（@exr:inv-common-eigenvector-family）。第9章引入内积，并使公共基成为标准正交基。

::: check chk:inv-commuting
哪些$2 \times 2$矩阵$T$与$S = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$可交换？使用@prop:inv-commuting-eigenspaces。
:::
