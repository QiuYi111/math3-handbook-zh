---
title: 唯一性与相似性
---

若尔当基的选法很多，但其中的块不会变。$T - \lambda$的各次幂的秩可以确定这些块的数量。对$F$中的每个$\lambda$和每个$k \geq 0$，写出
$$ r_k(\lambda) = \operatorname{rank} (T - \lambda)^k, \qquad r_0(\lambda) = n. $$
这些数只依赖于$T$，与基的选择无关。

::: theorem thm:jor-uniqueness (Jordan 形的唯一性)
设$J$为$T$的若尔当标准形，设$\lambda$在$F$中，且$k \geq 1$。特征值为$\lambda$且尺寸至少为$k$的$J$的块的个数是
$$ r_{k-1}(\lambda) - r_k(\lambda), $$
大小恰好为$k$的块的个数是$r_{k-1}(\lambda) - 2 r_k(\lambda) + r_{k+1}(\lambda)$。因此，$T$的两个若尔当标准形具有相同的块，只是块的排列顺序不同。
:::

::: proof
矩阵$(J - \lambda I)^k$是分块对角矩阵，其分块为$J_{k_j}(\mu_j - \lambda)^k$。它的秩等于各分块秩之和。若$\mu_j \neq \lambda$，则该分块可逆，且对每个$k$，其秩为$k_j$。若$\mu_j = \lambda$，则该分块为$N_{k_j}^k$，它将$e_i$映为$e_{i-k}$（当$i > k$时）和$0$（当$i \leq k$时）。因此它的秩为$\max(k_j - k, 0)$。在差$r_{k-1}(\lambda) - r_k(\lambda)$中，可逆分块相互抵消。满足$\mu_j = \lambda$的分块贡献$\max(k_j - k + 1, 0) - \max(k_j - k, 0)$，若$k_j \geq k$则该项为$1$，否则为$0$。这就证明了第一个公式。第二个公式是把第一个公式应用于$k$再减去应用于$k + 1$的情形。
:::

::: lean thm:jor-uniqueness
:::

对于幂零的$N$，该定理再次说明了@prop:jor-dot-rows的内容：点图的第$k$行有$r_{k-1} - r_k$个点。秩的序列$r_0(\lambda), r_1(\lambda), \dots$递减，并在$n - a_\lambda$处停止，此时$a_\lambda$是特征值$\lambda$的代数重数。它的差也递减，因为大小至少为$k$的块的个数随$k$增大而减少。

::: example ex:jor-uniqueness (开篇的矩阵)
对于章首的$N_1$和$N_2$，各次幂的秩分别为$4, 2, 0$和$4, 1, 0$。对于$N_1$，点图各行的点数分别为$2$和$2$，所以$N_1 = J_2(0) \oplus J_2(0)$。对于$N_2$，点图各行的点数分别为$3$和$1$，所以$N_2 = J_2(0) \oplus J_1(0) \oplus J_1(0)$。这两个矩阵有不同的若尔当标准形。
:::

相似矩阵具有相同的秩，因此它们具有相同的若尔当标准形。反之亦然，因为一个矩阵与其自身的若尔当标准形相似。这回答了开头提出的相似性问题。

::: theorem thm:jor-similarity (相似性检验) {lean="none: the proof needs the Jordan form of both matrices and a bridge from ranks of matrices to ranks of operators, and it is long"}
设$A$和$B$是$F$上的$n \times n$矩阵，它们的特征多项式在$F$上都分解为一次因子的乘积。下列条件等价。

1. $A$和$B$相似。
2. $A$和$B$具有相同的若尔当标准形，只是块的顺序可能不同。
3. $\chi_A = \chi_B$，并且对$\chi_A$的每个根$\lambda$和从$1$到$n$的每个$k$，都有$\operatorname{rank} (A - \lambda I)^k = \operatorname{rank} (B - \lambda I)^k$。
:::

::: proof
若$B = P^{-1} A P$，则$(B - \lambda I)^k = P^{-1} (A - \lambda I)^k P$，所以秩相同，特征多项式也相同。这就得到 1 ⇒ 3。已知 3，@thm:jor-uniqueness从相同的秩得到相同的块，而$\chi_A$的根就是全部特征值。这就得到 3 ⇒ 2。已知 2，$A$和$B$都相似于同一个若尔当矩阵$J$，所以它们彼此相似。这就得到 2 ⇒ 1。
:::

这个判别法完全不需要基。它只需要特征值和一些秩，而在$\mathbb{Q}$上两者都能精确计算。$k > a_\lambda$的秩不增加信息，因为到那时序列已经不变了。

::: algorithm alg:jor-structure (由秩确定若尔当结构)
1. 对每个特征值 $\lambda$
2. | 计算$r_0 = n$、$r_1 = \operatorname{rank}(A - \lambda I)$、$r_2, \dots$，直到连续两项相等
3. | 对$k = 1, 2, \dots$，有$r_{k-1} - r_k$个大小至少为$k$的块$J_\cdot(\lambda)$
4. | 所以恰有$(r_{k-1} - r_k) - (r_k - r_{k+1})$个大小为$k$的块
5. 如果所有$\lambda$的大小之和小于$n$，则$\chi_A$在该域上不分裂，停止
6. 返回这些块
:::

兰兰将`examples/A2/jordan`在$\mathbb{Q}$上运行，并利用`examples/A2/minpoly`得到精确的秩。核心步骤是由秩序列数出各块的大小。

```go file=examples/A2/jordan/jordan.go region=structure
// atLeast[k] = r_{k-1} - r_k is the number of blocks of size at least k (k >= 1).
atLeast := make([]int, len(r)+1)
for k := 1; k < len(r); k++ {
    atLeast[k] = r[k-1] - r[k]
}
var sizes []int
for k := len(r) - 1; k >= 1; k-- {
    for range atLeast[k] - atLeast[k+1] { // blocks of size exactly k
        sizes = append(sizes, k)
    }
}
```

::: example ex:jor-rank-data (由秩求若尔当标准形)
一个$7 \times 7$矩阵$A$有$\chi_A = (x - 1)^5 (x + 3)^2$。对于$\lambda = 1$，$(A - I)^k$的秩为$7, 4, 3, 2, 2$。对于$\lambda = -3$，$(A + 3I)^k$的秩为$7, 6, 5, 5$。对于$\lambda = 1$，差值$3, 1, 1$表明：有 3 个大小至少为$1$的块，1 个大小至少为$2$的块，1 个大小至少为$3$的块。所以这些块是$J_3(1)$、$J_1(1)$和$J_1(1)$，且$3 + 1 + 1 = 5$。对于$\lambda = -3$，差值$1, 1$给出一个块$J_2(-3)$。所以
$$ A \sim J_3(1) \oplus J_1(1) \oplus J_1(1) \oplus J_2(-3), \qquad m_A = (x - 1)^3 (x + 3)^2. $$
:::

对于幂零矩阵，该定理数出相似类的个数。一个幂零$n \times n$矩阵只有一个特征值$0$，它的各块大小$k_1 \geq k_2 \geq \dots$之和为$n$：这是$n$的一个划分。每个划分都作为某个若尔当矩阵的各块大小出现，不同的划分给出互不相似的矩阵。

::: corollary cor:jor-nilpotent-classes (幂零矩阵的相似类与划分) {lean="none: Mathlib has the partitions of n, but not their link with the similarity classes of nilpotent matrices"}
域$F$上幂零$n \times n$矩阵的相似类与$n$的划分一一对应。相似类的个数是$p(n)$，即$n$的划分数，它不依赖于$F$。
:::

对于$n = 4$，有$p(4) = 5$个相似类，即@fig:jor-opening中的五个矩阵。对于$n = 1, \dots, 7$，个数依次为$1, 2, 3, 5, 7, 11, 15$。点图使第二种对应关系一目了然：各列给出块的大小，各行给出$r_{k-1} - r_k$的个数。每个$n$的划分恰好是唯一一个点图的行长度列表，所以幂零矩阵的秩数据是给它所属的相似类命名的另一种方式。

::: pitfall pit:jor-charmin (特征多项式和最小多项式并不足够。)
对于$n \leq 3$，多项式$\chi_A$和$m_A$决定了若尔当标准形，从而决定了相似性。对于$n = 4$则不然：$N_1$和$N_2$两者相同。原因是$\chi_A$给出了每个$\lambda$的各块大小之和，而$m_A$给出了最大块的大小。对于$n \leq 3$，这两个数唯一确定了块大小的划分；对于$4 = 2 + 2 = 2 + 1 + 1$，则不能。
:::

::: check chk:jor-uniqueness
$\begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$和$\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$相似吗？使用$A - I$的秩来判断。
:::
