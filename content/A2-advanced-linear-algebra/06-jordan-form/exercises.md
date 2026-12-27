---
title: 练习
---

::: exercise exr:jor-small {level=1}
求每个矩阵在$\mathbb{R}$上的若尔当标准形，并为第一个矩阵求一个若尔当基。
$$ \begin{bmatrix} 1 & 1 \\ -1 & 3 \end{bmatrix}, \quad \begin{bmatrix} 4 & 0 \\ 0 & 4 \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 \\ -2 & 3 \end{bmatrix}. $$
:::

::: exercise exr:jor-three-by-three {level=1}
利用$A - \lambda I$的各次幂的秩，求每个矩阵的 Jordan 形。
$$ \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & -3 & 3 \end{bmatrix}. $$
:::

::: exercise exr:jor-chain-basis {level=1}
设 $N = \begin{bmatrix} 0 & 1 & 1 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$。求一个向量 $v$，使其满足 $N^2 v \neq 0$，写出链 $N^2 v, Nv, v$，并验证由这些列向量构成的矩阵 $S$满足 $S^{-1} N S = J_3(0)$。
:::

::: exercise exr:jor-rank-data {level=2}
1. 一个幂零矩阵具有$8 \times 8$，$\operatorname{rank} N = 5$，$\operatorname{rank} N^2 = 2$和$N^3 = 0$。求其块大小及其点图。
2. 有多少个复数$6 \times 6$矩阵的相似类具有$\chi = (x - 1)^4 (x + 1)^2$？
3. 有多少个有$m = (x - 1)^2 (x + 1)$？
:::

::: exercise exr:jor-exp {level=2}
设 $A = \begin{bmatrix} 1 & 1 \\ -1 & 3 \end{bmatrix}$。写出 $A = 2I + N$，用 @thm:jor-exp-block计算 $e^{tA}$，并用 $x(0) = (1, 0)$解 $x' = Ax$。
:::

::: exercise exr:jor-similar-pairs {level=2}
1. $\begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 1 \\ 0 & 0 & 2 \end{bmatrix}$和$\begin{bmatrix} 2 & 1 & 1 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}$相似吗？
2. 证明每一个复平方矩阵$A$都与$A^{\mathsf{T}}$相似。可利用$(A - \lambda I)^k$的秩，或在某一Jordan块中反转Jordan基的顺序。
:::

::: exercise exr:jor-commuting-block {level=2}
设 $J = J_n(\lambda)$。证明满足 $BJ = JB$的矩阵 $B$是 $J$的多项式：即对角线恒定的上三角矩阵。从 $BN = NB$出发，对 $N = J - \lambda I$进行比较。
:::

::: exercise exr:jor-power-limit {level=2}
设 $J = J_2(0.9)$。证明 $J^m \to 0$，且矩阵 $J^m$ 的第 $(1, 2)$ 个元素为 $m (0.9)^{m-1}$。在 $m \geq 1$ 范围内，求该元素的最大值，并找出使该最大值成立的 $m$ 的取值。
:::

::: exercise exr:jor-compute-structure {level=2 compute=true}
设
$$ A = \begin{bmatrix} 0 & 1 & 4 & 2 & -1 & 3 \\ 11 & -4 & 6 & 0 & -4 & 4 \\ 13 & -7 & -1 & -4 & -2 & -2 \\ -13 & 7 & 2 & 5 & 2 & 2 \\ -3 & 2 & 3 & 2 & 0 & 3 \\ -7 & 4 & -1 & 1 & 2 & 0 \end{bmatrix}. $$

1. 求$\chi_A$（它用到`examples/A2/minpoly`的函数`CharPoly`），并求它的有理根。
2. 使用@alg:jor-structure，或函数`Structure`的`examples/A2/jordan`，求矩阵$A$的若尔当标准形。给出秩序列。
3. 从块大小中找出$m_A$，并用`MinPoly`验证它。
:::

::: exercise exr:jor-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，设`N3 : Matrix (Fin 3) (Fin 3) ℚ`为 幂零块 $J_3(0)$，记作`!![0, 1, 0; 0, 0, 1; 0, 0, 0]`。证明`N3 ^ 3 = 0 ∧ N3 ^ 2 ≠ 0`。这说明$J_3(0)$的 nilpotency index 为$3$。
:::

::: lean exr:jor-lean
:::

::: exercise exr:jor-resonance {level=2}
设$A = C_2(0, 1)$，是@def:jor-real-form的实若尔当块，对应特征值$a = 0$和$b = 1$。求$A$的特征值，并证明满足$x' = Ax$且初始条件为$x(0) = e_3$的解无界。与@fig:jor-real-blocks比较。
:::

::: exercise exr:jor-nilpotent-partitions {level=3}
求幂零矩阵$6 \times 6$的相似类数目$N$，其中$N^3 = 0$。对每一类，给出$N$和$N^2$的秩。
:::

::: exercise exr:jor-bounded {level=3}
设$A$为复方阵。证明：$x' = Ax$的每个解在$t \geq 0$上有界，当且仅当每个特征值都满足$\operatorname{Re} \lambda \leq 0$，且满足$\operatorname{Re} \lambda = 0$的每个特征值只对应大小为$1$的块。陈述并证明$u_{k+1} = A u_k$的相同结论。
:::

::: exercise exr:jor-exp-form {level=3}
证明$e^{J_k(\lambda)}$与$J_k(e^{\lambda})$相似。由$A$的若尔当标准形求出$e^A$的若尔当标准形。
:::

::: exercise exr:jor-cyclic {level=3}
设兰兰分解$\chi_T$。证明：$m_T = \chi_T$成立当且仅当$T$的每个特征值只对应一个若尔当块。这成立也当且仅当$T$的每个特征子空间的维数为$1$。
:::

::: exercise exr:jor-square-block {level=3}
1. 证明：对$k \geq 2$，$J_k(0)^2$有两个若尔当块，大小分别为$\lceil k/2 \rceil$和$\lfloor k/2 \rfloor$。考察链$e_k, N e_k, N^2 e_k, \dots$，把它按偶数步和奇数步分开。
2. 证明$J_k(\lambda)^2$与$J_k(\lambda^2)$在$\lambda \neq 0$中相似。
:::

::: exercise exr:jor-sqrt-nilpotent {level=4 source=hornjohnson1991}
证明：幂零矩阵有平方根，当且仅当它的块大小（必要时补零）可以两两配对，使每对中两块的大小之差至多为$1$。使用@exr:jor-square-block。$J_2(0)$、$J_2(0) \oplus J_1(0)$和$J_3(0) \oplus J_1(0)$中，哪些有平方根？
:::

::: exercise exr:jor-dispute {level=4 source=brechenmacher2007}
对于大小为$n$的方阵$A$，令$D_j$为$xI - A$的$j \times j$阶子式之最大公因式的首一多项式，其中$D_0 = 1$。

1. 对于$A = J_k(\lambda)$，证明：当$j < k$时，$D_k = (x - \lambda)^k$和$D_j = 1$成立。
2. 对于$A = J_2(\lambda) \oplus J_1(\lambda)$和$A = \lambda I_3$，求$D_1, D_2, D_3$。
3. 证明：相似矩阵有相同的$D_j$。其次，商式$D_j / D_{j-1}$（韦尔斯特拉斯不变因子）给出了一种不需要特征值的相似判别法。第7章证明该判别法是完备的。
:::
