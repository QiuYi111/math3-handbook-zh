---
title: 练习
---

::: exercise exr:det-two-by-two {level=1}
计算每个行列式。

1. $\begin{vmatrix} 3 & 5 \\ 1 & 2 \end{vmatrix}$
2. $\begin{vmatrix} 4 & 6 \\ 6 & 9 \end{vmatrix}$
3. $\begin{vmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{vmatrix}$
4. $\begin{vmatrix} a & b \\ ka & kb \end{vmatrix}$

四个矩阵中哪些是可逆的？第三个矩阵对平面做了什么？为什么它的行列式等于你求出的数？
:::

::: exercise exr:det-three-by-three {level=1}
用两种方法计算 $A = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 1 & 4 \\ 0 & 2 & 1 \end{bmatrix}$ 和 $B = \begin{bmatrix} 2 & 0 & 1 \\ 1 & 3 & 2 \\ 1 & 1 & 1 \end{bmatrix}$ 的行列式：按 @eq:det-three 计算，以及用消元法计算。找出 $B$ 的行向量的一个组合，使其等于零向量。
:::

::: exercise exr:triangle-area {level=1}
1. 求顶点为$(0, 0)$、$(4, 1)$和$(1, 3)$的三角形的面积。
2. 求顶点为 $(1, 2)$、$(3, 5)$ 和 $(5, 8)$ 的三角形的面积。这个答案说明这三个点有什么关系？
3. 求顶点为$(0, 0, 0)$、$(1, 0, 0)$、$(0, 2, 0)$和$(1, 1, 3)$的四面体的体积。使用@pit:triangle-half。
:::

::: exercise exr:row-operations-effect {level=1}
一个 $3 \times 3$ 矩阵 $A$ 有行 $\mathbf{r}_1$、$\mathbf{r}_2$、$\mathbf{r}_3$，且 $\det A = 4$。求以这些行组成的矩阵的行列式：

1. $\mathbf{r}_2$, $\mathbf{r}_1$, $\mathbf{r}_3$;
2. $\mathbf{r}_1$, $3\mathbf{r}_2$, $\mathbf{r}_3$;
3. $\mathbf{r}_1$, $\mathbf{r}_2 + 5\mathbf{r}_1$, $\mathbf{r}_3$;
4. $2\mathbf{r}_3$, $\mathbf{r}_1$, $\mathbf{r}_2$.
:::

::: exercise exr:det-from-pivots {level=1}
用消元法计算，并指出主元和行交换。

1. $\begin{bmatrix} 1 & 1 & 1 & 1 \\ 1 & 2 & 2 & 2 \\ 1 & 2 & 3 & 3 \\ 1 & 2 & 3 & 4 \end{bmatrix}$
2. $\begin{bmatrix} 0 & 1 & 2 \\ 3 & 4 & 5 \\ 6 & 7 & 9 \end{bmatrix}$
:::

::: exercise exr:singular-parameter {level=1}
对于哪些数$t$，$\begin{bmatrix} 1 & t & 0 \\ t & 1 & t \\ 0 & t & 1 \end{bmatrix}$是奇异的？
:::

::: exercise exr:block-triangular {level=2 lean=true}
设$A$为$p \times p$，$D$为$q \times q$，且$B$为$p \times q$。证明
$$ \det \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \det A \det D . $$
将块矩阵写作$\begin{bmatrix} I & 0 \\ 0 & D \end{bmatrix} \begin{bmatrix} A & B \\ 0 & I \end{bmatrix}$，并求出每个因子的行列式。
:::

::: exercise exr:tridiagonal {level=2}
1. 将 $\det K_n$ 沿第一行展开两次，证明 $\det K_n = 2\det K_{n-1} - \det K_{n-2}$。利用 $\det K_1 = 2$ 和 $\det K_2 = 3$，再求一次 $\det K_n$。
2. 设 $F_n$ 是 $n \times n$ 矩阵：对角线上为 1，紧挨对角线上方为 1，紧挨对角线下方为 $-1$，其余为 0。证明 $\det F_n = \det F_{n-1} + \det F_{n-2}$，并求 $\det F_1, \dots, \det F_7$。这些是什么数？
:::

::: exercise exr:cramer-two {level=2}
1. 用克莱姆法则求解$3x - 2y = 1$、$4x + y = 6$。
2. 当 $ad - bc \neq 0$ 时，用克莱姆法则求解 $ax + by = e$、$cx + dy = f$。
3. 用克莱姆法则求解$x + y + z = 6$、$x - y + 2z = 5$、$2x + y - z = 1$。
:::

::: exercise exr:scalar-multiple {level=2 lean=true}
根据三条规则，证明对 $n \times n$ 矩阵 $A$ 有 $\det(cA) = c^n \det A$。由此推出：当 $n$ 为奇数时有 $\det(-A) = -\det A$。当 $n = 2$ 时，找出一个满足 $\det(-A) = \det A \neq 0$ 的矩阵。
:::

::: exercise exr:inverse-adjugate {level=2}
1. 对 $A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix}$，求 $\operatorname{adj} A$ 和 $A^{-1}$，并验证 $A A^{-1} = I$。
2. 证明：对可逆的 $n \times n$ 矩阵，有 $\det(\operatorname{adj} A) = (\det A)^{n-1}$。
:::

::: exercise exr:sign-of-permutation {level=2}
1. 求排列 $3, 1, 4, 2$ 和排列 $2, 3, 4, 5, 1$ 的符号。
2. 计算排列 $n, n - 1, \dots, 2, 1$ 的逆序数。当 $n$ 取哪些值时，它是偶数？
3. 设 $P_\sigma$ 是以 $\mathbf{e}_{\sigma(1)}^{\mathsf T}, \dots, \mathbf{e}_{\sigma(n)}^{\mathsf T}$ 为行的置换矩阵。说明为什么 $\det P_\sigma = \operatorname{sgn} \sigma$。证明：当 $\rho(i) = \tau(\sigma(i))$ 时，有 $P_\sigma P_\tau = P_\rho$，并推出 $\operatorname{sgn} \rho = \operatorname{sgn} \sigma \operatorname{sgn} \tau$。
:::

::: exercise exr:vandermonde {level=3 lean=true}
数 $x_1, \dots, x_n$ 的[范德蒙德矩阵]{.idx}以 $(1, x_i, x_i^2, \dots, x_i^{n-1})$ 为行。证明它的行列式为
$$ \prod_{1 \le i < j \le n} (x_j - x_i) . $$
推导出：对于 $n$ 个不同的数 $x_i$ 和任意值 $y_i$，恰好存在一个次数不超过 $n - 1$ 的多项式，使得对每个 $i$ 都有 $p(x_i) = y_i$。
:::

::: exercise exr:skew-symmetric-odd {level=3 lean=true}
若实方阵满足 $A^{\mathsf T} = -A$，就称为反对称矩阵。证明奇数阶的反对称矩阵有 $\det A = 0$。举一个例子，说明这对 2 阶矩阵不成立。
:::

::: exercise exr:det-not-linear {level=3}
1. 证明对于$2 \times 2$矩阵
$$ \det(A + B) = \det A + \det B + a_{11}b_{22} + a_{22}b_{11} - a_{12}b_{21} - a_{21}b_{12} . $$
2. 找出两个 $2 \times 2$ 奇异矩阵，它们的和是可逆的。所以奇异矩阵对加法不封闭，尽管奇异矩阵的每个倍数仍是奇异矩阵。
3. 证明：不存在定义在 $2 \times 2$ 矩阵上的函数 $f$，对所有 $A$ 和 $B$ 都满足 $f(A + B) = f(A) + f(B)$ 并且与 $\det$ 在所有矩阵上都一致。
:::

::: exercise exr:integer-inverse {level=3}
设 $A$ 是元素为整数的方阵。证明：$A^{-1}$ 存在且元素都是整数，当且仅当 $\det A = 1$ 或 $\det A = -1$。
:::

::: exercise exr:dodgson-condensation {level=4 compute=true source=dodgson1867}
1866 年，查尔斯·道奇森提出了一种只用 $2 \times 2$ 阶行列式来计算行列式的方法。从 $n \times n$ 矩阵 $A$ 出发，构造一个 $(n - 1) \times (n - 1)$ 矩阵，其元素是相邻元素构成的 $2 \times 2$ 行列式，即 $a_{ij}a_{i+1,j+1} - a_{i,j+1}a_{i+1,j}$。此后每一步，都取上一个矩阵相邻元素构成的 $2 \times 2$ 行列式，再除以该块的中间元素在两个步骤之前的矩阵中对应位置的元素。经过 $n - 1$ 步后，只剩一个数，它就是 $\det A$。

1. 手工用这个方法计算 $\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{bmatrix}$ 的行列式，并用消元法检查结果。
2. 编写一个程序实现这个方法，对满足 $n \le 8$ 的随机 $n \times n$ 整数矩阵，将结果与消元法比较。
3. 该方法在除以0时失效。找出一个$3 \times 3$可逆矩阵，使得此情况发生，并说明如何通过改变行的顺序来避免它。

该方法基于恒等式$\det A \cdot \det A_{\mathrm{c}} = \det A_{11} \det A_{nn} - \det A_{1n} \det A_{n1}$，其中$A_{\mathrm{c}}$是$A$去掉第一行、最后一行及第一列、最后一列后的部分，$A_{ij}$是$A$去掉第$i$行和第$j$列后的部分。
:::

::: exercise exr:lindstrom-gessel-viennot {level=4 source=gessel1985}
一条格点路径从整数坐标点出发，经过$(1, 0)$和$(0, 1)$两种步骤，到达另一个整数坐标点。设$e(P, Q)$为从$P$到$Q$的格点路径数。

1. 证明当$Q - P = (a, b)$且$a, b \ge 0$时，$e(P, Q) = \binom{a + b}{a}$成立。
2. 设 $P_1 = (0, 1)$, $P_2 = (1, 0)$, $Q_1 = (2, 3)$ 和 $Q_2 = (3, 2)$。计算 $\det \begin{bmatrix} e(P_1, Q_1) & e(P_1, Q_2) \\ e(P_2, Q_1) & e(P_2, Q_2) \end{bmatrix}$。
3. 证明这个行列式等于这样一些路径对的数量：一条从$P_1$到$Q_1$，另一条从$P_2$到$Q_2$，且两条路径没有公共点。把两条路径在第一个公共点之后的部分互换。这样，相交的路径对（一条从$P_1$到$Q_1$，另一条从$P_2$到$Q_2$）就与从$P_1$到$Q_2$和从$P_2$到$Q_1$的所有路径对一一对应。

同样的结论也适用于$n$个起点和$n$个终点、行列式为$n \times n$的情形，但这些端点的位置要满足一定条件。林德斯特伦于1973年发现了它[@lindstrom1973]，格塞尔和维诺特用它来计算路径族。
:::

## 说一说

- 向朋友解释为什么平面上的一个映射会把所有面积按同一倍数变化。画一个网格，再选一个矩阵，画出网格的像，数一数一个圆在变换前后各包含多少个方格。
- 与同伴讨论计算一个$3 \times 3$行列式的三种方法：消元法、六项法则和按余子式展开。当你手动计算时，你最信任哪一种？哪种更适合编程？
- 借助镜子解释为什么行列式的符号很有用。镜子会把时钟变成什么样？行列式为负的映射会把三角形三条边的顺序变成什么样？
- 小项目：在你的电脑上，对@sec:cofactors的余子式法计时，取$n = 5, 6, \dots, 11$，再根据测得的时间预测$n = 20$需要多长时间。
