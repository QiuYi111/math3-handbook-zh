---
title: 练习
---

::: exercise exr:luc-two-by-two {level=1}
设 $A = \begin{pmatrix} 4 & 3 \\ 6 & 3 \end{pmatrix}$。

1. 求$A$的LU分解，不进行主元交换。
2. 用部分主元法，由$P A = L U$求$P$、$L$和$U$。
3. 用第二部分的因子解$A x = b$得$b = (7, 9)$。
:::

::: exercise exr:luc-blocked-cost {level=1}
设 $n = k b$，并计算 @sec:luc-lu 的右向阻塞 LU 分解的浮点运算次数，主导项如下。考虑从一个阶数为 $m$ 的活跃块开始的步骤。该面板有 $m$ 行和 $b$ 列，求解 $U_{12}$ 有 $m - b$ 个右端项，更新是内维为 $b$ 的乘积。

1. 面板的计算总共约需 $\frac{1}{2} n^{2} b$ 次浮点运算，求解部分的计算也大致相同。
2. 证明更新的计算量为$\frac{2}{3} n^{3} - n^{2} b$次浮点运算，忽略$n b^{2}$量级的项。
3. 只有面板在第2层运行。证明第3层之外的浮点运算占比约为$3b/(4n)$，并对$n = 1000$和$b = 64$计算它。
:::

::: exercise exr:luc-schur-three {level=1}
设 $A = \begin{pmatrix} 4 & 2 & 2 \\ 2 & 5 & 1 \\ 2 & 1 & 6 \end{pmatrix}$。

1. 计算$a_{11}$在$A$中的舒尔补。
2. 计算二阶主块$A_{11}$的舒尔补。
3. 验证第1部分中元素$(1, 1)$的舒尔补等于第2部分的值，并用@prop:luc-schur-det以两种方式计算$\det A$。
:::

::: exercise exr:luc-blas-levels {level=1}
计算每种运算的浮点运算次数和移动的数值次数，读一次、写一次。指出其BLAS的级别。

1. 长度为$n$的两个向量的内积$x^{\mathsf T} y$。
2. 阻塞 LU 的更新 $A_{22} \leftarrow A_{22} - L_{21} U_{12}$，包含大小为 $n \times n$ 的 $A_{22}$、大小为 $n \times b$ 的 $L_{21}$ 和大小为 $b \times n$ 的 $U_{12}$。
3. 证明第二部分的比值为$n b/(n + b)$，并代入$n = 1000$和$b = 64$求其值。
:::

::: exercise exr:luc-small-pivot {level=2}
设 $A_\varepsilon = \begin{pmatrix} \varepsilon & 1 \\ 1 & 0 \end{pmatrix}$，其中 $0 < \varepsilon < 1$。

1. 求$A_\varepsilon$的 LDLᵀ 分解，分解不进行行交换，主元按 1 的次序排列。当$\varepsilon \to 0$时，其增长量是多少？
2. 当$\varepsilon < \alpha$时，@def:luc-bunch-kaufman中的哪种情形适用于$A_\varepsilon$？
3. 对$\begin{pmatrix} 0 & 1 & 2 \\ 1 & 0 & 3 \\ 2 & 3 & 0 \end{pmatrix}$执行一步 Bunch-Kaufman 选主元。找出主元，求出 Schur 补，并用它验证$\det A$。
:::

::: exercise exr:luc-schur-spd-converse {level=2}
设 $A = \begin{pmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{pmatrix}$ 为对称矩阵，$A_{11}$ 为正定矩阵，且 $S$ 是 $A_{11}$ 的舒尔补。

1. 用块单位下三角矩阵$M$表示$A = M \operatorname{diag}(A_{11}, S) M^{\mathsf T}$。
2. 证明$A$正定当且仅当$S$正定。
3. 把$S$和$A$结论中的“正定”换成“半正定”，证明同样成立。
:::

::: exercise exr:luc-wilkinson-four {level=2}
设$W_4$为来自@thm:luc-wilkinson-matrix的威尔金森矩阵，阶数为4。

1. 用手演算部分选主元消元，并证明增长因子为 8。
2. 进行车式选主元：每次扫描先取绝对值最大的第一个元素，并且只移动到严格更大的元素。前两个主元分别是哪些元素？增长因子是多少？
3. 按相同的并列处理规则进行完全选主元，并比较三个增长因子。
:::

::: exercise exr:luc-alpha {level=2}
1. 证明$\alpha = (1 + \sqrt{17})/8$是$4\alpha^{2} - \alpha - 1 = 0$的正根。
2. 证明当$0 < \alpha < 1$时，该方程等价于$(1 + 1/\alpha)^{2} = 1 + 2/(1 - \alpha)$。
3. 解释这个$\alpha$的选择为什么使@thm:luc-bunch-kaufman-growth的界成为该证明所能给出的最小界。
:::

::: exercise exr:luc-schur-inverse {level=2}
设$A$和$A_{11}$可逆，设$S$是$A_{11}$在$A$中的舒尔补。

1. 证明$S$是可逆的。
2. 证明$(2, 2)$块为$A^{-1}$的$S^{-1}$。
3. 用$A_{11}^{-1}$、$A_{12}$、$A_{21}$和$S^{-1}$表示$A^{-1}$的其他三个块。
:::

::: exercise exr:luc-lean-lu {level=2 lean=true}
在 Lean 中检查@exr:luc-two-by-two中关于$\mathbb{Q}$的因式分解。第一条语句是不选主元的分解，第二条是部分选主元并进行行交换的分解。

```lean
import Mathlib

theorem lu_four_three :
    !![(4 : ℚ), 3; 6, 3] = !![(1 : ℚ), 0; 3 / 2, 1] * !![(4 : ℚ), 3; 0, -3 / 2] := by
  sorry

theorem lu_four_three_pivot :
    !![(0 : ℚ), 1; 1, 0] * !![(4 : ℚ), 3; 6, 3] = !![(1 : ℚ), 0; 2 / 3, 1] * !![(6 : ℚ), 3; 0, 1] := by
  sorry
```
:::

::: exercise exr:luc-refinement-steps {level=2}
使用@thm:luc-mixed-refinement与$c = \eta/(1 - \eta)$和$\beta = \varphi/(1 - \eta) + \psi$。

1. 证明$\lVert e_k \rVert \le c^{k} \lVert e_0 \rVert + \beta (1 - c^{k})/(1 - c)$。
2. 设$\eta = 0.05$、$\lVert e_0 \rVert = 10^{-3}$、$\varphi = 10^{-15}$和$\psi = 10^{-16}$，均相对于$\lVert x \rVert$。求该界的极限，以及使该界低于$10^{-14}$的最小$k$。
3. 在@fig:luc-refinement中，每一步对$\kappa = 10^{6}$的增益因子约为$2 \cdot 10^{-4}$，尽管$u_f \kappa_2(A) \approx 0.06$。说明为什么这个界偏于保守。
:::

::: exercise exr:luc-hager-sign {level=3}
设$B = D C D$，其中$D = \operatorname{diag}(d_1, \dots, d_n)$且$d_i = \pm 1$；当$C$的元素均为正时，写出$d = (d_1, \dots, d_n)$。用精确算术运行@alg:luc-hager。

1. 在顶点$x = e_j$处，该方法对每一个$l$计算$\lvert z_l \rvert = \lVert B e_l \rVert_1$。推知，它在$e_j$处停止当且仅当列$j$具有最大的1-范数；否则，它会移动到该列并在此停止。
2. 假设第一个向量$y = B x$的符号为$\pm d$，其中$x = (1/n, \dots, 1/n)$。证明该方法至多两步后返回$\lVert B \rVert_1$。再证明当$D = I$时该结论也成立。
3. 设 $B = \begin{pmatrix} 3 & -1 \\ -1 & 3 \end{pmatrix}$。证明该方法在第一步停止时有 $\gamma = 2$，而 $\lVert B \rVert_1 = 4$。计算高姆的额外向量 $v = (1, -2)$ 的 $\lVert B v \rVert_1 / \lVert v \rVert_1$。
:::

::: exercise exr:luc-blocked-order {level=3}
考虑@sec:luc-lu的右看分块 LU 分解（每个块内用部分选主元），以及同样带部分选主元的非分块外积形式。假设使用浮点运算，且不使用融合乘加。

1. 证明：当从列$k$到列$e - 1$组成的块被分解后，其中各列的数值与未分块形式在第$k - 1$步之后相同。由此推出两种形式选出的主元相同。
2. 证明：每个元素$(i, j)$在两种形式中接受相同的减法$- l_{it} u_{tj}$，顺序为$t = 1, 2, \dots$，且每次减法作用的数值也相同。
3. 由此得出，两种形式得到的因子逐位相同。如果编译器在一种形式中把乘法和减法融合为一体，而在另一种形式中不融合，会有什么变化？
:::

::: exercise exr:luc-rook-search {level=3}
1. 设$B$为 4 阶上双对角矩阵，其中$b_{ii} = 2i - 1$，$b_{i, i + 1} = 2i$。在第一步按@def:luc-rook进行车式搜索，并把第 1 列的第一遍扫描算作一次扫描。证明它需要 8 次扫描。
2. 证明：某一步中，若活动块的阶为$m$，则该步的搜索最多需要$2m$次扫描。
3. 由此推出，对形如$n$阶的矩阵，车式选主元最多需要大约$\frac{2}{3} n^{3}$次比较。对第 1 题中的矩阵，给出达到$2n$次扫描且在第一步就达到最大扫描次数的$n$。
:::

::: exercise exr:luc-complete-conjecture {level=4 source=higham2002}
对实矩阵的完全选主元，曾猜想$\rho_n \le n$，这个猜想持续了二十多年。

1. Hadamard 矩阵$H$的阶为$n$，其元素为$\pm 1$，且满足$H^{\mathsf T} H = n I$。证明：对$H$做消元时，无论怎样选择行、列交换，只要消元能进行到底（例如采用完全选主元），最后一个主元都是$\pm n$，因此对$H$有$\rho_n \ge n$。检验$n = 2$和$n = 4$两种情况。
2. 阅读[@higham2002]第 9.4 节及其引用的论文[@gould1991]。解释阶为 13、满足$\rho_{13} > 13$的矩阵是如何找到的，以及为什么在浮点运算中得到的结论还需要进一步核验。
3. 把已知反例与 Wilkinson 界$f(n)$中的@eq:luc-complete-bound比较，此时$n = 13$。
:::

::: exercise exr:luc-benoit {level=4 source=benoit1924}
1924 年的笔记[@benoit1924]求解了方程个数少于未知数个数的线性方程组，正如测量工作中的平差问题。

1. 设$A$是$m \times n$矩阵，其中$m < n$，且秩为$m$。证明$A x = b$的最小 2-范数解为$x = A^{\mathsf T} y$，其中$A A^{\mathsf T} y = b$。
2. 证明$A A^{\mathsf T}$是对称正定矩阵，并写出用 Cholesky 方法求解$A A^{\mathsf T} y = b$的步骤。
3. 只算到主项，统计乘法次数：形成$A A^{\mathsf T}$并利用其对称性、对它做 Cholesky 分解，以及忽略对称性的消元。当$m$远小于$n$时，哪种方法的代价占主导？当$m = n$时又如何？
:::

::: exercise exr:luc-growth-compute {level=3 compute=true}
编写一个程序，对元素服从标准正态分布的随机矩阵分别运行部分选主元、车式选主元和完全选主元的 LU 分解。

1. 对于$n = 10, 20, 50, 100, 200, 500$和$1000$，计算每种策略在至少10个矩阵上的平均增长因子，最大$n$的矩阵则可少于10个。
2. 对每种策略，用$\log \rho_n$对$\log n$拟合一条直线，并把斜率与@fig:luc-growth-random以及 Trefethen 和 Schreiber 的速率$n^{2/3}$和$n^{1/2}$比较。
3. 记录车式选主元每步的平均扫描次数，并将其代价与部分选主元比较。
:::

## 谈谈它

- 部分选主元的最坏情况增长因子可达$2^{n - 1}$，但 LAPACK 默认仍使用它。一个最坏情况呈指数增长、而在典型情况下增长很小的方法可以接受吗？请结合@fig:luc-growth-wilkinson和@fig:luc-growth-random讨论。
- 条件估计器给出的值可能与实际相差很大倍数，如@exr:luc-hager-sign所示。库函数是否应当报告一个它无法保证的估计值？
