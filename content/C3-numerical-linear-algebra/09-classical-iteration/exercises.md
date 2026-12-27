---
title: 练习
---

::: exercise exr:cit-omega-08 {level=1}
一致有序矩阵的$G_J$具有实特征值，且$\rho_J = 0.8$。

1. 求 $\rho(G_{GS})$、$\omega_{\mathrm{opt}}$ 和 $\rho(G_{\omega_{\mathrm{opt}}})$。
2. 估算Jacobi法、Gauss-Seidel法和最优SOR法达到六位精度所需的步数。
:::

::: exercise exr:cit-m-2x2 {level=1}
1. 证明$A = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$以@thm:cit-m-matrix中三种方式为M矩阵。
2. 对于哪些$a \ge 0$，$\begin{pmatrix} 2 & -a \\ -a & 2 \end{pmatrix}$是M矩阵？
:::

::: exercise exr:cit-richardson-19 {level=1}
对称矩阵$A$的特征值位于$[1, 9]$，且包含1和9。

1. 求最佳Richardson步长、谱半径，以及达到六位精度所需的步数。
2. $\alpha = 0.25$会发生什么？
:::

::: exercise exr:cit-line-numbers {level=1}
对于$m = 15$的模型问题，计算点Jacobi法、点Gauss-Seidel法、行Jacobi法和行Gauss-Seidel法的谱半径，以及各方法达到六位精度所需的步数。
:::

::: exercise exr:cit-gs-square-2x2 {level=2}
设 $A = \begin{pmatrix} 1 & a \\ b & 1 \end{pmatrix}$。

1. 计算 $G_J$ 和 $G_{GS}$，并证明对所有实数 $a, b$，有 $\rho(G_{GS}) = \rho(G_J)^{2}$。
2. 证明任意一个二阶矩阵，若其对角线元素非零，则该矩阵是一致有序的。
:::

::: exercise exr:cit-tridiagonal {level=2}
设$A$为三对角矩阵，主对角线元素非零。证明$J(\alpha) = S G_J S^{-1}$，其中$S = \operatorname{diag}(1, \alpha, \alpha^{2}, \dots, \alpha^{n-1})$，所以$A$是一致有序的。由此推出：若块三对角矩阵的对角块可逆，则它在@exr:cit-block-young的块意义下是一致有序的。
:::

::: exercise exr:cit-property-a {level=2}
1. 证明$m \times m \times m$网格的7点矩阵具有性质A。
2. 正方形网格的9点矩阵还把每个点与它的四个对角相邻点相连。证明它不具有性质A。
:::

::: exercise exr:cit-dominant-m {level=2}
设$A$为一个Z矩阵，且对每一个$i$有$a_{ii} > \sum_{j \ne i} \lvert a_{ij} \rvert$。证明$A$是一个M矩阵，并且雅可比法和高斯-赛德尔法对$A$收敛。
:::

::: exercise exr:cit-chebyshev-omegas {level=2}
设$\sigma > 1$，设$\omega_k$为@def:cit-chebyshev-iteration的参数。

1. 对于$\sigma = 5/4$，计算$\omega_2$、$\omega_3$和$\omega_4$，结果以分数形式表示。
2. 证明$\omega_2 > \omega_3 > \dots$，且极限为$2/(1 + \sqrt{1 - \sigma^{-2}})$。
:::

::: exercise exr:cit-ssor-2x2 {level=2}
设 $A = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$ 和 $\omega = 1$。

1. 计算@prop:cit-ssor-split中的$M$和$N$。
2. 求 $M^{-1} A$ 的特征值以及 SSOR 迭代矩阵的特征值，并与 $\rho(G_{GS})$ 比较。
:::

::: exercise exr:cit-block-young {level=3}
设$A$为块三对角矩阵，其对角块$D_i$可逆，设$D$、$L$和$U$分别为其块对角部分、块下三角部分和块上三角部分。

1. 证明块SOR方法的@thm:cit-young式，其中$G_J = D^{-1}(L + U)$为块雅可比矩阵。
2. 对于以网格行为块的模型问题，取$m = 15$，求行SOR法的$\omega_{\mathrm{opt}}$和$\rho$，并与点SOR法比较。
:::

::: exercise exr:cit-stein-rosenberg-pf {level=3}
在@thm:cit-stein-rosenberg的条件下，证明$\rho(G_J) \ge 1$蕴含$\rho(G_{GS}) \ge \rho(G_J)$。
:::

::: exercise exr:cit-m-real-eigenvalues {level=3}
证明：一个Z矩阵是M矩阵，当且仅当它的每个实特征值都为正。
:::

::: exercise exr:cit-chebyshev-optimal {level=3}
设 $0 < \lambda_{\mathrm{lo}} < \lambda_{\mathrm{hi}}$。证明：在@eq:cit-chebyshev-p中，$p_k$是满足$p(0) = 1$、且使$\lvert p \rvert$在$[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$上的最大值达到最小的唯一一个次数不超过$k$的多项式。
:::

::: exercise exr:cit-ordering-vector {level=4 source=young1954}
扬称，若整数向量 $\gamma$ 满足 $a_{ij} \ne 0$ 且 $i \ne j$ 蕴含 $\lvert \gamma_i - \gamma_j \rvert = 1$，以及 $\gamma_j = \gamma_i - 1$ 在 $j < i$ 时成立，$\gamma_j = \gamma_i + 1$ 在 $j > i$ 时成立，则称其为 $A$ 的排序向量。证明具有排序向量的矩阵是一致有序的。找出一个 L 形区域网格方格的 5 点矩阵在自然顺序下的排序向量，并用程序计算该区域的 $\omega_{\mathrm{opt}}$。
:::

::: exercise exr:cit-strict-comparison {level=4 source=varga2000}
设$A = M_1 - N_1 = M_2 - N_2$为正则分裂，且$A^{-1} > 0$、$N_1 \ne 0$、$N_1 \le N_2$和$N_1 \ne N_2$。证明Varga的严格比较$0 < \rho(M_1^{-1} N_1) < \rho(M_2^{-1} N_2) < 1$。由此推出：对于5点矩阵，行Jacobi法严格快于点Jacobi法。
:::

::: exercise exr:cit-compute-omega {level=2 compute=true}
使用软件包`examples/C3/classical`或自编程序。对于$m = 31$的模型问题，令$b$为全1向量，并取$x_0 = 0$，对$\omega = 1.70, 1.71, \dots, 1.95$运行SOR，直到相对残差不超过$10^{-6}$。哪个$\omega$所需步数最少？与@eq:cit-omega-opt中的$\omega_{\mathrm{opt}}$比较，并解释差异。
:::

::: exercise exr:cit-lean-omega {level=2 lean=true}
在Lean中用Mathlib证明：对每个满足$0 \le \rho < 1$的实数$\rho$，都有$1 \le 2/(1 + \sqrt{1 - \rho^{2}}) < 2$。所以$\omega_{\mathrm{opt}}$落在SOR能够收敛的范围内。
:::

## 谈谈它

- 取$\omega_{\mathrm{opt}}$时，SOR在$31 \times 31$网格上需94步；而共轭梯度法不需要参数，步数也更少。那么，还有理由教授这些经典方法吗？
- 最优的$\omega$取决于$\rho_J$，而后者很少已知。在迭代运行时，你会如何估计它？
- 红黑Gauss-Seidel法与自然顺序法速度相同，但可以并行计算。在多核计算机上，自然顺序的代价体现在哪里？
- 小项目：为模型问题编写多重网格V循环，用两次红黑Gauss-Seidel扫掠作为光滑化器，并统计$m = 15, 31, 63$时的步数。
