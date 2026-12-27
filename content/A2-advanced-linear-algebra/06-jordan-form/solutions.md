---
title: 答案与解法
---

## 自我检测

::: answer chk:jor-generalized
$A - 5I = E_{12}$的秩是$1$和$(A - 5I)^2 = 0$。因此$r_0 = 3$，$r_1 = 1$和$r_2 = 0$。特征子空间是$\ker (A - 5I)$，由$e_1$和$e_3$张成的平面。广义特征子空间是$\ker (A - 5I)^2 = F^3$。
:::

::: answer chk:jor-decomposition
$\chi_A = (x - 1)^2 (x - 4)$. $(A - I)^2 = \operatorname{diag}(0, 0, 9)$，所以$G_1$是由$e_1$和$e_2$张成的平面。$A - 4I$在此平面上可逆，并将$e_3$映为零，所以$G_4$是$e_3$的直线。因此$(1, 1, 1) = (1, 1, 0) + (0, 0, 1)$。
:::

::: answer chk:jor-nilpotent
秩序列是$6, 3, 1, 0$。根据@prop:jor-dot-rows，点图的行分别有$6 - 3 = 3$、$3 - 1 = 2$和$1 - 0 = 1$个点。列分别有$3$、$2$和$1$个点，所以链的长度分别为$3$、$2$和$1$。
:::

::: answer chk:jor-existence
$J_2(1) \oplus J_1(1) \oplus J_1(-2) \oplus J_1(-2)$是唯一的，仅块的顺序不同。对于$\lambda = 1$，尺寸之和为$3$，最大值为$2$，因此它们是$2, 1$。对于$\lambda = -2$，尺寸之和为$2$，最大值为$1$，因此它们是$1, 1$。
:::

::: answer chk:jor-uniqueness
是的。对于两个矩阵，$A - I$的秩为$1$和$(A - I)^2 = 0$，因此两个矩阵的秩序列都是$3, 1, 0$。它们都与$J_2(1) \oplus J_1(1)$相似，依据是@thm:jor-similarity。
:::

::: answer chk:jor-computing
由@prop:jor-perturbation可知，每个特征值的绝对值为$(10^{-8})^{1/4} = 10^{-2}$。对$N_4$的改动大小为$10^{-8}$，特征值因此从$0$移动了$10^{-2}$，变化幅度大了百万倍。
:::

::: answer chk:jor-functions
$J_2(\lambda)^{10} = \begin{bmatrix} \lambda^{10} & 10 \lambda^9 \\ 0 & \lambda^{10} \end{bmatrix}$和$e^{t J_2(0)} = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$。该系统不稳定，因为特征值$0$的实部不为负。当$x_2(0) \neq 0$时，解$(x_1(0) + t x_2(0), x_2(0))$无界。
:::

## 练习题

::: solution exr:jor-small
1. $\chi = x^2 - 4x + 4 = (x - 2)^2$和$A \neq 2I$，所以若尔当标准形是$J_2(2)$。由$N = A - 2I = \begin{bmatrix} -1 & 1 \\ -1 & 1 \end{bmatrix}$和$v = e_1$，链为$Nv = (-1, -1)$，$v = (1, 0)$。然后$S = \begin{bmatrix} -1 & 1 \\ -1 & 0 \end{bmatrix}$得出$S^{-1} A S = J_2(2)$。
2. 矩阵已经是$J_1(4) \oplus J_1(4)$了。
3. $\chi = x^2 - 3x + 2 = (x - 1)(x - 2)$有互异的根，因此若尔当标准形为$\operatorname{diag}(1, 2)$。
:::

::: solution exr:jor-three-by-three
1. $A - 2I = E_{12}$的秩为$1$，平方为$0$。秩序列$3, 1, 0$给出$J_2(2) \oplus J_1(2)$。
2. $A - I$的秩是$2$，$(A - I)^2 = E_{13}$的秩是$1$，且$(A - I)^3 = 0$。一个块：$J_3(1)$。
3. 这是$x^3 - 3x^2 + 3x - 1 = (x - 1)^3$的伴随矩阵。$A - I$的前两行线性无关，第三行是第一行乘以$-1$加上第二行乘以$2$。因此$\operatorname{rank}(A - I) = 2$，且有一个块：$J_3(1)$。
:::

::: solution exr:jor-chain-basis
取$v = e_3$。于是有$Nv = (1, 1, 0)$和$N^2 v = (1, 0, 0) \neq 0$。借助$S = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$，$N$把第一列映为$0$，把第二列映为第一列，把第三列映为第二列。即$NS = S J_3(0)$。
:::

::: solution exr:jor-rank-data
1. 秩序列是 $8, 5, 2, 0$。点图的行有 $3$、$3$ 和 $2$ 个点，因此列有 $3$、$3$ 和 $2$ 个点：$J_3(0) \oplus J_3(0) \oplus J_2(0)$。
2. 一类就是为$\lambda = 1$选定$4$的一个划分，并为$\lambda = -1$选定$2$的一个划分。共有$5 \cdot 2 = 10$类。
3. $4$的最大部分为$2$的划分是$2 + 2$和$2 + 1 + 1$。$2$的最大部分为$1$的划分是$1 + 1$。因此共有$2$类。
:::

::: solution exr:jor-exp
$N = A - 2I = \begin{bmatrix} -1 & 1 \\ -1 & 1 \end{bmatrix}$有$N^2 = 0$，且$2I$与$N$可交换。因此$e^{tA} = e^{2t}(I + tN) = e^{2t} \begin{bmatrix} 1 - t & t \\ -t & 1 + t \end{bmatrix}$。解为第一列：$x(t) = e^{2t} (1 - t, -t)$。
:::

::: solution exr:jor-similar-pairs
1. 不对。第一个是$J_3(2)$。第二个，$A - 2I$的秩是$1$，因此它有两个块：$J_2(2) \oplus J_1(2)$。
2. $\chi_{A^{\mathsf{T}}} = \chi_A$，且$(A^{\mathsf{T}} - \lambda I)^k = ((A - \lambda I)^k)^{\mathsf{T}}$与$(A - \lambda I)^k$的秩相同。由@thm:jor-similarity可知，$A^{\mathsf{T}}$与$A$相似。在单个块中，反向排列的基$e_k, \dots, e_1$把$J_k(\lambda)$变为$J_k(\lambda)^{\mathsf{T}}$。
:::

::: solution exr:jor-commuting-block
$BJ = JB$当且仅当$BN = NB$。由于$N e_j = e_{j-1}$，$NB$的元素$(i, j)$是$b_{i+1, j}$，而$BN$的元素是$b_{i, j-1}$，其中$b_{n+1, j} = 0$且$b_{i, 0} = 0$。因此$b_{i+1, j} = b_{i, j-1}$：$B$沿每条对角线为常数。对$j = 1$，这给出$b_{i+1, 1} = 0$，所以主对角线以下的对角线为$0$。于是$B = c_0 I + c_1 N + \dots + c_{n-1} N^{n-1}$，它是$N = J - \lambda I$的多项式，因而是$J$的多项式。$J$的每个多项式都与$J$可交换。
:::

::: solution exr:jor-power-limit
由@prop:jor-power、$J^m = \begin{bmatrix} 0.9^m & m (0.9)^{m-1} \\ 0 & 0.9^m \end{bmatrix}$和$m (0.9)^{m-1} \to 0$可得$J^m \to 0$。令$a_m = m (0.9)^{m-1}$。于是$a_{m+1} / a_m = 0.9 (m + 1)/m$，它取$1$当且仅当$m \leq 9$。因此$a_m$增大到$m = 9$，$a_{10} = a_9$，然后$a_m$下降。最大值是$a_9 = a_{10} = 9 (0.9)^8 \approx 3.87$。
:::

::: solution exr:jor-compute-structure
1. $\chi_A = x^6 - 6x^4 + 4x^3 + 9x^2 - 12x + 4 = (x - 1)^4 (x + 2)^2$。有理根是$1$和$-2$。
2. 对于$\lambda = 1$，秩序列是$6, 4, 3, 2, 2$，因此有$2$个块，其中$1$个大小至少为$2$，$1$个大小至少为$3$：尺寸为$3, 1$。对于$\lambda = -2$，其秩序列为$6, 5, 4, 4$：一个大小为$2$的块。若尔当标准形为$J_3(1) \oplus J_1(1) \oplus J_2(-2)$。
3. $m_A = (x - 1)^3 (x + 2)^2 = x^5 + x^4 - 5x^3 - x^2 + 8x - 4$.
:::

::: solution exr:jor-lean
分别证明两部分。对于$N^3 = 0$，逐个比较矩阵的元素。对于$N^2 \neq 0$，假设$N^2 = 0$，读取元素$(0, 2)$，其值为$1$：

```lean
open Matrix

def N3 : Matrix (Fin 3) (Fin 3) ℚ := !![0, 1, 0; 0, 0, 1; 0, 0, 0]

example : N3 ^ 3 = 0 ∧ N3 ^ 2 ≠ 0 := by
  refine ⟨?_, ?_⟩
  · ext i j
    fin_cases i <;> fin_cases j <;> simp [N3, pow_succ, Matrix.mul_apply, Fin.sum_univ_three]
  · intro h
    have := congrFun (congrFun h 0) 2
    simp [N3, pow_succ, Matrix.mul_apply, Fin.sum_univ_three] at this
```

兰兰从$0$开始数行和列，所以元素$(0, 2)$是书中的元素$(1, 3)$。
:::

::: solution exr:jor-resonance
由@thm:jor-real可知，$C_2(0, 1)$的特征值是$i$和$-i$，每个特征值对应一个大小为$2$的若尔当块。在$\mathbb{R}^2$中写$x = (u, w)$，其中$u, w$，并设$R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$。该方程组为$w' = R w$和$u' = Ru + w$。取$w(0) = e_1$和$u(0) = 0$时，解为$w(t) = (\cos t, \sin t)$和$u(t) = t (\cos t, \sin t)$。因此$|u(t)| = t$，这无界。在@fig:jor-real-blocks中，含$a < 0$的因子$e^{at}$抑制了这种增长。当$a = 0$时，螺旋无限增长。
:::

::: hint exr:jor-nilpotent-partitions
这些类是将$6$分成各部分都不超过$3$的划分，由@cor:jor-nilpotent-classes可得。共有$7$个。对于大小$k_i$、$\operatorname{rank} N = 6 - (\text{number of blocks})$和$\operatorname{rank} N^2 = \sum_i \max(k_i - 2, 0)$。各对如下：$3 + 3$：$(4, 2)$。$3 + 2 + 1$：$(3, 1)$。$3 + 1 + 1 + 1$：$(2, 1)$。$2 + 2 + 2$：$(3, 0)$。$2 + 2 + 1 + 1$：$(2, 0)$。$2 + 1 + 1 + 1 + 1$：$(1, 0)$。$1 + \dots + 1$：$(0, 0)$。
:::

::: hint exr:jor-bounded
写$A = SJS^{-1}$。则$e^{tA} = S e^{tJ} S^{-1}$，每个解有界当且仅当$e^{tA}$有界。由@thm:jor-exp-block可知，$e^{t J_k(\lambda)}$的元素对$j < k$为$t^j e^{\lambda t} / j!$。对$t \geq 0$，每个元素有界当且仅当$\operatorname{Re} \lambda < 0$，或者$\operatorname{Re} \lambda = 0$且$k = 1$。对于迭代，使用@prop:jor-power：条件是$|\lambda| \leq 1$，当$|\lambda| = 1$时块的大小为$1$。
:::

::: hint exr:jor-exp-form
$e^{J_k(\lambda)} = e^{\lambda} e^{N}$，且$e^N - I = N U$，其中$U = I + N/2! + N^2/3! + \dots$可逆并与$N$可交换。因此$(e^N - I)^j$的秩$k - j$与$N^j$的秩相同，且$e^{J_k(\lambda)} - e^{\lambda} I$具有单个块的秩序列。对$A = S J S^{-1}$，$e^A = S e^J S^{-1}$与块$J_{k_i}(e^{\lambda_i})$之和相似。$A$的两个特征值可能有相同的指数，此时它们的块属于$e^A$的同一个特征值。
:::

::: hint exr:jor-cyclic
由@thm:jor-existence可知，$x - \lambda$在$m_T$中的指数是$\lambda$的最大块，而在$\chi_T$中则是$\lambda$的块大小之和。两者相等当且仅当只有一个块。$\lambda$的块数为$\dim \ker(T - \lambda)$。
:::

::: hint exr:jor-square-block
1. $N^2 e_j = e_{j-2}$。向量$e_1, e_3, e_5, \dots$构成$N^2$的一条链，$e_2, e_4, \dots$构成另一条。它们分别有$\lceil k/2 \rceil$和$\lfloor k/2 \rfloor$个向量。2.$J^2 - \lambda^2 I = N (2\lambda I + N)$，且$2\lambda I + N$可逆并与$N$可交换。因此$J^2 - \lambda^2 I$的秩序列就是$N$的秩序列。
:::

::: hint exr:jor-sqrt-nilpotent
若$B^2 = N$，其中$N$幂零，则$B$幂零。设$B$的块大小为$k_i$。由@exr:jor-square-block可知，$B^2$的块为$\lceil k_i/2 \rceil$和$\lfloor k_i/2 \rfloor$，两者相差至多$1$。反之，大小对$a$与$a$或$a + 1$与$a$是$J_{2a}(0)$或$J_{2a+1}(0)$的平方。$J_2(0)$没有平方根。$J_2(0) \oplus J_1(0)$是$J_3(0)$的平方。$J_3(0) \oplus J_1(0)$没有平方根。Horn 和 Johnson 给出了这一判别准则及更多内容[@hornjohnson1991，第6.4节]。
:::

::: hint exr:jor-dispute
1. $xI - J_k(\lambda)$是上三角矩阵，其行列式为$(x - \lambda)^k$。删去第一列和最后一行：所得子式是三角的，对角线上是$-1$，所以$D_{k-1} = 1$，且$D_j$整除$D_{j+1}$。2. 对$J_2(\lambda) \oplus J_1(\lambda)$：$D_1 = 1$，$D_2 = x - \lambda$，$D_3 = (x - \lambda)^3$。对$\lambda I_3$：$D_j = (x - \lambda)^j$。3. $P M Q$的子式是$P$、$M$和$Q$的子式之积的和（Cauchy–Binet 公式）。所以$D_j(M)$整除$D_j(PMQ)$；反过来，把$P^{-1}$和$Q^{-1}$取逆也成立。这个判别法是 1874 年 Jordan 与 Kronecker 之争的根源 [@brechenmacher2007]。
:::
