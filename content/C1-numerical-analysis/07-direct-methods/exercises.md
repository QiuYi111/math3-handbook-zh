---
title: 练习
---

::: exercise exr:dls-lu-3x3 {level=1}
设 $A = \begin{pmatrix} 2 & 1 & 1 \\ 4 & 3 & 3 \\ 8 & 7 & 9 \end{pmatrix}$。

1. 用部分主元法计算 $PA = LU$。写出 $P$、$L$ 和 $U$。
2. 验证$L$中每一项的大小至多为1。
3. 利用这些因子求解$Ax = (4, 10, 24)^{\mathsf T}$。
:::

::: exercise exr:dls-forward-cost {level=1}
1. 对$n$阶下三角矩阵$L$，计算前向代换的浮点运算次数。证明该次数为$n^{2}$。
2. 如果$L$对角线上全为1（如消元因子那样），运算次数如何变化？
:::

::: exercise exr:dls-thomas-4 {level=1}
用托马斯算法求解阶数为4的三对角矩阵系统，其行形式为$(-1, 2, -1)$，右端项为$d = (1, 0, 0, 1)^{\mathsf T}$。写出所有的$m_i$、$u_i$和$y_i$，并验证解。
:::

::: exercise exr:dls-growth-given {level=1}
1. 对$\begin{pmatrix} 0.1 & 1 \\ 1 & 1 \end{pmatrix}$，分别计算不选主元和部分选主元消元的增长因子。
2. 对$\begin{pmatrix} 1 & 2 \\ 1 & -2 \end{pmatrix}$，计算部分选主元消元的增长因子。
:::

::: exercise exr:dls-no-pivot-fails {level=2}
1. 证明可逆矩阵$\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$无法分解为$A = LU$，其中$L$为单位下三角矩阵，$U$为上三角矩阵。
2. 对$A_\epsilon = \begin{pmatrix} \epsilon & 1 \\ 1 & 1 \end{pmatrix}$和$b = (1, 2)^{\mathsf T}$，在浮点数下执行不选主元消元，证明只要$\epsilon \le u/4$不超过浮点单位舍入误差的四分之一，计算得到的$x_1$就是0。程序对$\epsilon = u/2$会算出什么？
3. 计算$\kappa_\infty(A_\epsilon)$，并解释为什么这个失败源于算法，而非问题本身。
:::

::: exercise exr:dls-wilkinson-growth {level=2}
1. 写出$W_4$，并手工完成部分选主元消元。验证没有交换任何行，且$U$的最后一列是$(1, 2, 4, 8)^{\mathsf T}$。
2. 证明对于$W_n$，因子$L$在对角线以下处处具有$-1$。
:::

::: exercise exr:dls-dominance-columns {level=2}
设$A$按列严格对角占优。

1. 证明部分选主元在第一步不交换任何行。
2. 证明剩下的块仍按列严格对角占优。对$A^{\mathsf T}$使用@thm:dls-diagonal-dominance，并利用这一事实：$A^{\mathsf T}$剩下的块是$A$剩下块的转置。
3. 由此得出：部分选主元完全不交换任何行。
:::

::: exercise exr:dls-band-pivot {level=2}
1. 用归纳法证明@prop:dls-band-lu的第2部分：在部分选主元下，每个剩余块的第$i$行只在直到第$i + p + q$列的范围内有非零元。
2. 用部分主元法分解$A = \begin{pmatrix} 1 & 1 & 0 \\ 2 & 1 & 1 \\ 0 & 1 & 1 \end{pmatrix}$，并验证$U$具有上带宽$2 = p + q$。
:::

::: exercise exr:dls-triangular-2 {level=2}
对$L = \begin{pmatrix} l_{11} & 0 \\ l_{21} & l_{22} \end{pmatrix}$，写出在标准模型的舍入误差$\delta_i$下，前向代换算出的$\hat{y}_1$和$\hat{y}_2$。借助$(L + \Delta L) \hat{y} = b$显式求出$\Delta L$，并验证$\lvert \Delta L \rvert \le \gamma_2 \lvert L \rvert$。
:::

::: exercise exr:dls-inverse-cost {level=2}
计算$A^{-1}$时，分解$PA = LU$，并解$LUx_j = Pe_j$求$j = 1, \dots, n$。

1. 证明：用$Pe_j$做前向代换只需用到1位置下方各行，且全部$n$次前向代换共约需$\frac{1}{3} n^{3}$次浮点运算。
2. 总成本约为 $2n^{3}$ 次浮点运算，是因式分解成本的三倍。
3. 在$Ax = b$有$k$个右端项时，比较利用因子求解与用$A^{-1}$求解的成本。
:::

::: exercise exr:dls-cholesky-solve {level=3}
设$\hat{L}$是正定矩阵$A$计算得到的Cholesky因子。设$\hat{x}$是用$\hat{L}$做前向代换、再用$\hat{L}^{\mathsf T}$做回代得到的。

1. 证明 $\gamma_a + \gamma_b + \gamma_a \gamma_b \le \gamma_{a + b}$ 和 $\gamma_a + \gamma_b \le \gamma_{a + b}$。
2. 证明$(A + \Delta A) \hat{x} = b$成立，其中$\lvert \Delta A \rvert \le \gamma_{3n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$。
3. 如@thm:dls-cholesky-stable中那样，用$\sqrt{a_{ii} a_{jj}}$推出$\lvert \Delta a_{ij} \rvert$的界。
:::

::: exercise exr:dls-cholesky-positive {level=3}
设$A$为对称正定矩阵。

1. 证明$a_{11} > 0$且剩余块$a'_{ij} = a_{ij} - a_{i1} a_{1j} / a_{11}$再次是对称正定的。
2. 证明$a'_{ii} \le a_{ii}$；并证明对任意正定矩阵都有$\lvert a_{ij} \rvert \le \sqrt{a_{ii} a_{jj}}$。
3. 由此得出：在精确算术下，不选主元消元的主元都为正，可以一直算到底，并且$\rho_n \le 1$。
:::

::: exercise exr:dls-arrow-fill {level=3}
设$A$为阶数为$n$的箭头矩阵，其对角线及第一行和第一列上非零，且假设无抵消发生。

1. 证明不选主元消元会填满$A$中所有的零，因此填入的非零元共有$(n - 1)(n - 2)$个。
2. 证明：如果颠倒未知数和方程的次序，就不会产生填入元。
3. 比较这两种因式分解的成本。
4. 使用@prop:dls-graph-elimination来解释星形图$A$上的两个结果。
:::

::: exercise exr:dls-lauchli {level=3}
设$A$是@sec:dls-least-squares中的Läuchli矩阵，其中$\epsilon > 0$。

1. 求$A^{\mathsf T} A$的特征值，并证明$\kappa_2(A) = \sqrt{2 + \epsilon^{2}}/\epsilon$。
2. 证明 $Ax = b$与$b = (2, \epsilon, \epsilon)^{\mathsf T}$的精确解为$x = (1, 1)^{\mathsf T}$，且残差为零。
3. 证明计算出的$A^{\mathsf T} A$在$\epsilon \le 2^{-27}$情况下是奇异的，且对于$\epsilon = 10^{-6}$，正规方程只能期望得到约4位正确数字。
:::

::: exercise exr:dls-complete-growth {level=4 source=wilkinson1961}
阅读威尔金森关于完全主元法增长界推导的过程。该推导将主元$p_k$表示为剩余块的行列式，并对每个块应用哈达玛不等式。重现此论证，推导出@sec:dls-pivoting的界，并计算其在$n = 10$、$100$和$1{,}000$时的值。解释为何该界对于每一个$c > 0$都比$2^{cn}$的增长更缓慢。
:::

::: exercise exr:dls-mixed-refinement {level=4 source=higham2002}
阅读 Higham《数值线性代数》第12章中关于混合精度迭代修正的分析。编写一个 Go 程序，用单精度分解$A$（`float32`），用双精度计算残差，并用单精度分解因子求解校正量。在阶数为 100 的矩阵上，分别取$\kappa_2(A) = 10^{2}, 10^{4}, 10^{6}$和$10^{8}$测试该程序，并将观察到的收敛极限和收敛速度与@thm:dls-refinement进行比较。
:::

::: exercise exr:dls-compute-growth {level=2 compute=true}
使用`linsys`包中的函数`Growth`，测量随机矩阵在部分选主元时的增长因子，这些矩阵的元素是独立的标准正态随机数。

1. 对阶数$n = 10, 50, 100, 200$和$500$各取 20 个矩阵，对每个$n$打印增长因子的平均值和最大值。
2. 在对数尺度下，用最小二乘法将$\rho_n \approx c n^{\alpha}$拟合到这些均值上，并比较$\alpha$与@fig:dls-growth。
3. 将$n = 500$时观测到的最大增长因子与上界$2^{499}$进行比较。
:::

## 讨论

- 一位朋友说：“我的程序每次求解后都检查$\lVert b - A\hat{x} \rVert$，它总是很小，所以解是对的。”你会怎么回答？又会在程序里加些什么？
- 部分主元法具有增长界$2^{n - 1}$，这对$n = 100$而言毫无作用，然而每种库都采用它。这是良好的工程实践还是侥幸？什么会说服你持何种观点？
- 求解最小二乘问题时，什么时候你会选正规方程而不用 Householder QR？你会先检查什么？
- 小项目：为$m \times m$网格上的五点拉普拉斯算子编写一个稀疏 Cholesky 程序。程序只存储下三角部分，通过图上的消元找出$L$的稀疏模式，再数值计算$L$。对$m = 20, 40$和$80$两种情况，比较自然顺序、最小度顺序以及把网格中间一行最后编号的顺序的填充量和运行时间。
