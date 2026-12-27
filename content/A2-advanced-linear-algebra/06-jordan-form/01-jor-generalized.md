---
title: 广义特征向量
---

剪切$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$有一个特征值$1$，其特征向量仅填满$e_1$这条直线。向量$e_2$不是特征向量，但$(A - I) e_2 = e_1$和$(A - I)^2 e_2 = 0$是。$A - I$的幂会将其消去。这类向量填满了整个空间，当特征向量数量不足时，它们取代了特征向量。在本章中，$T$是定义在维度为$n \geq 1$的向量空间$V$上的算子，其作用域为域$F$，我们记$T - \lambda$表示$T - \lambda I$。

::: definition def:jor-generalized-eigenvector (广义特征向量)
设 $\lambda$在 $F$中。$T$的属于 $\lambda$的**广义特征向量**是向量 $v \neq 0$，满足 $(T - \lambda)^k v = 0$对某个 $k \geq 1$成立。
:::

::: lean def:jor-generalized-eigenvector
:::

::: definition def:jor-generalized-eigenspace (广义特征空间)
**广义特征空间**为$T$对应$\lambda$的
$$ G_\lambda(T) = \{ v \in V : (T - \lambda)^k v = 0 \text{ for some } k \geq 1 \}. $$
:::

::: lean def:jor-generalized-eigenspace
:::

每一个特征向量都是广义特征向量，其满足$k = 1$。因此，特征子空间$E_\lambda = \ker(T - \lambda)$包含于$G_\lambda$。集合$G_\lambda$是一个子空间：它是各个核空间$\ker (T - \lambda)^k$的并集，且这些核空间随着$k$而增大。下一个引理表明它们的增长会停止，因此$G_\lambda$是其中之一。

::: lemma lem:jor-kernel-chain (核子生长并停止)
设$S$是作用于$V$的算子，具有$\dim V = n$。则
$$ \{0\} = \ker S^0 \subseteq \ker S^1 \subseteq \ker S^2 \subseteq \cdots. $$
若$\ker S^k = \ker S^{k+1}$对某些$k$成立，则$\ker S^{k+j} = \ker S^k$对每个$j \geq 0$成立。链路在某个$k \leq n$处终止，因此$\ker S^n = \ker S^{n+1} = \cdots$。
:::

::: proof
若$S^k v = 0$，则$S^{k+1} v = S(S^k v) = 0$。因此核会生长。设$\ker S^k = \ker S^{k+1}$，且设$S^{k+2} v = 0$。则$S^{k+1}(Sv) = 0$，所以$Sv$在$\ker S^{k+1} = \ker S^k$中。于是$S^{k+1} v = S^k(Sv) = 0$，且$\ker S^{k+2} = \ker S^{k+1}$。对$j$进行归纳可得第二个结论。虽然链在增长，但每一步至少增加$1$的维数，且维数最多为$n$。因此链最多增长$n$次，且$\ker S^n = \ker S^{n+1}$成立。
:::

::: lean lem:jor-kernel-chain
:::

所以 $G_\lambda(T) = \ker (T - \lambda)^n$与$n = \dim V$。对于一个计算过程，我们计算秩 $r_k = \operatorname{rank}(A - \lambda I)^k$，直到连续两个相等为止。然后 $\dim \ker (A - \lambda I)^k = n - r_k$。

::: example ex:jor-four (一个4-by-4矩阵的核)
设
$$ A = \begin{bmatrix} 2 & -1 & 0 & 0 \\ -1 & 2 & 1 & 0 \\ 0 & -1 & 2 & 0 \\ -1 & -2 & 1 & 2 \end{bmatrix}, \qquad N = A - 2I = \begin{bmatrix} 0 & -1 & 0 & 0 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 0 \\ -1 & -2 & 1 & 0 \end{bmatrix}. $$
然后
$$ N^2 = \begin{bmatrix} 1 & 0 & -1 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & -1 & 0 \\ 2 & 0 & -2 & 0 \end{bmatrix}, \qquad N^3 = 0. $$
秩为 $r_0 = 4$、$r_1 = 2$、$r_2 = 1$ 和 $r_3 = 0$。所以矩阵 $N^k$ 的核的维数为 $0, 2, 3, 4$ 和 $G_2(A) = \mathbb{Q}^4$。特征子空间 $E_2 = \ker N$ 是由 $(1, 0, 1, 0)$ 和 $e_4$ 张成的平面。向量 $e_1$ 是一个广义特征向量，其对应特征值为 $N e_1 \neq 0$，代数重数为 $N^2 e_1 = (1, 0, 1, 2) \neq 0$，几何重数为 $N^3 e_1 = 0$。特征多项式是 $(x - 2)^4$，最小多项式是 $(x - 2)^3$。我们将在全章中使用该矩阵。
:::

@fig:jor-kernel-chain绘制核的尺寸与$k$的关系。每条曲线先上升然后趋于平缓。步长逐渐变小，这一点在第6.3节中得到证明并被使用。

::: figure fig:jor-kernel-chain {fig=a2-jor-kernel-chain width=0.75}
$\ker (A - \lambda I)^k$与$k$的维数。对于$4 \times 4$矩阵@ex:jor-four和$\lambda = 2$，其值为$0, 2, 3, 4, 4$。对于$3 \times 3$矩阵@ex:jor-three和$\lambda = 3$，其值为$0, 1, 2, 2$。每条曲线在广义特征空间的维数处停止，且其步长不再增长。
:::

::: proposition prop:jor-generalized-invariant (广义特征空间)
设$\lambda$在$F$中，且设$G = G_\lambda(T)$。

1. $G$在$T$下不变。
2. 在$G$上，算子$T - \lambda$是幂零的。
3. 对于$\mu \neq \lambda$，$T - \mu$在$G$上的限制是可逆的。
4. $G \neq \{0\}$当且仅当$\lambda$是$T$的特征值。
:::

::: proof
1. $G = \ker (T - \lambda)^n$是$T$中一个多项式的核，因此它是不变的（@cor:minp-kernel-invariant）。
2. $(T - \lambda)^n$是$0$在$G$上的。
3. 设$v$在$G$中具有$(T - \mu) v = 0$。则$(T - \lambda) v = (\mu - \lambda) v$，所以$0 = (T - \lambda)^n v = (\mu - \lambda)^n v$。由于$\mu \neq \lambda$，故$v = 0$。因此$T - \mu$在有限维不变子空间$G$上是单射的，并且在此子空间上可逆。
4. 若$\lambda$是特征值，则其特征向量位于$G$中。反之，设$v \neq 0$在$G$中，且设$k \geq 1$为满足$(T - \lambda)^k v = 0$的最小值。则$w = (T - \lambda)^{k-1} v \neq 0$与$(T - \lambda) w = 0$，所以$w$是特征向量。
:::

::: lean prop:jor-generalized-invariant
:::

第三部分指出，属于$\lambda$的广义特征向量不是属于任何其他$\mu$的广义特征向量。不同特征值的广义特征空间仅在$0$处相交。

::: example ex:jor-three (两个广义特征空间)
设
$$ B = \begin{bmatrix} 3 & 1 & 0 \\ 0 & 3 & 0 \\ 1 & 1 & 2 \end{bmatrix}, \qquad \chi_B = (x - 3)^2 (x - 2). $$
对于$\lambda = 3$：
$$ B - 3I = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 1 & 1 & -1 \end{bmatrix}, \qquad (B - 3I)^2 = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ -1 & 0 & 1 \end{bmatrix}. $$
特征子空间 $E_3$是直线 $(1, 0, 1)$，而 $G_3 = \ker (B - 3I)^2$是平面 $z = x$，由 $(1, 0, 1)$和 $e_2$张成。向量 $e_2$是一个广义特征向量：$(B - 3I) e_2 = (1, 0, 1)$。对于 $\lambda = 2$，$G_2 = E_2$是直线 $e_3$，因为 $(B - 2I) e_3 = 0$，且 $2$的重数为 $1$。平面与直线共同张成 $\mathbb{R}^3$（下一节中的 @fig:jor-generalized-spaces）。
:::

@ex:jor-three的特征子空间$E_3$的维数为$1$，小于$\chi_B$的根$3$的重数$2$。广义特征子空间$G_3$的维数为$2$。下一节证明这总是成立：$G_\lambda$的维数是$\lambda$的代数重数。

::: check chk:jor-generalized
求$\begin{bmatrix} 5 & 1 & 0 \\ 0 & 5 & 0 \\ 0 & 0 & 5 \end{bmatrix}$对应$\lambda = 5$的特征子空间和广义特征子空间，以及$A - 5I$的各次幂的秩$r_0, r_1, r_2$。
:::
