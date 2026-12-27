---
title: 埃尔米特矩阵的特征值
---

对埃尔米特矩阵，上一节的结论可以做到更精确。由@thm:cip-self-adjoint-real，特征值是实数，所以可以排序，并记作$\lambda_1(A) \ge \lambda_2(A) \ge \dots \ge \lambda_n(A)$。所用工具是 A1 中的瑞利商，这里改用复内积：
$$ R_A(x) = \frac{\langle x, Ax \rangle}{\langle x, x \rangle}, \qquad x \ne 0 . $$
由@thm:spec-complex，$A$有一组标准正交的特征向量$u_1, \dots, u_n$，满足$A u_i = \lambda_i u_i$。写$x = \sum_i c_i u_i$。则
$$ R_A(x) = \frac{\sum_i \lambda_i |c_i|^2}{\sum_i |c_i|^2} , $$ {#eq:man-rayleigh-average}
这是特征值的加权平均。由此得到$\lambda_n \le R_A(x) \le \lambda_1$，与@thm:rayleigh中一样。下面的定理用同样的方法找出每个$\lambda_k$。

::: theorem thm:man-courant-fischer (柯朗和菲舍尔) {lean="none: Mathlib has the largest and the smallest eigenvalue as extremes of the Rayleigh quotient, but not the min-max formula for each eigenvalue"}
设$A$为$n \times n$埃尔米特矩阵，且$1 \le k \le n$。则
$$ \lambda_k(A) = \max_{\dim S = k} \; \min_{x \in S, \, x \ne 0} R_A(x) = \min_{\dim S = n - k + 1} \; \max_{x \in S, \, x \ne 0} R_A(x) , $$ {#eq:man-courant-fischer}
其中$S$取遍$\mathbb{C}^n$中所有给定维数的子空间。
:::

::: proof
设$S$的维数为$k$，设$T$是$u_k, \dots, u_n$的张成空间，其维数为$n - k + 1$。由于$k + (n - k + 1) > n$，两个子空间有一个公共向量$x \ne 0$。对于这个$x$，只有$\lambda_k, \dots, \lambda_n$在@eq:man-rayleigh-average中有权重，因此$R_A(x) \le \lambda_k$。所以每个$S$的最小值至多为$\lambda_k$。对于$S$，它是$u_1, \dots, u_k$的张成空间，每个$x \in S$都有$R_A(x) \ge \lambda_k$，因此最大值为$\lambda_k$。第二种形式的推导方式相同，或由第一种形式在$-A$时得出，因为$\lambda_k(-A) = -\lambda_{n - k + 1}(A)$。
:::

该定理不借助特征向量就刻画了$\lambda_k$，因此可以比较不同矩阵的特征值。第一个结果是 H. Weyl 在 1912 年给出的不等式[@weyl1912]。

::: corollary cor:man-weyl (韦伊) {lean="none: the proof needs the Courant-Fischer formula, which Mathlib does not have"}
设$A$和$E$为$n \times n$埃尔米特矩阵。对每个$k$，
$$ \lambda_k(A) + \lambda_n(E) \le \lambda_k(A + E) \le \lambda_k(A) + \lambda_1(E) . $$
所以 $|\lambda_k(A + E) - \lambda_k(A)| \le \lVert E \rVert_2$。
:::

::: proof
对每个$x \ne 0$，都有$R_{A + E}(x) = R_A(x) + R_E(x)$，且$\lambda_n(E) \le R_E(x) \le \lambda_1(E)$。把这些界代入@eq:man-courant-fischer的第一种形式。对最后一条结论，由于$E$是正规矩阵，$\lVert E \rVert_2$是$|\lambda_i(E)|$的最大值。
:::

所以埃尔米特矩阵的特征值移动量至多等于变化量，而且第$k$个特征值移动到第$k$个特征值的位置。这是鲍尔-菲克定理的埃尔米特形式，并且特征值一一对应。A1 在@lem:weyl-singular中证明了奇异值的类似不等式，@exr:man-weyl-general给出了特征值的一般形式。

第二个结果比较$A$与它的一个主子矩阵。主子矩阵是删去某些行及同样的列后剩下的矩阵。

::: corollary cor:man-interlacing (柯西交错定理) {lean="none: the proof needs the Courant-Fischer formula, which Mathlib does not have"}
设$A$为$n \times n$埃尔米特矩阵，设$B$为删去第$i$行和第$i$列后剩下的$(n - 1) \times (n - 1)$矩阵。则
$$ \lambda_1(A) \ge \lambda_1(B) \ge \lambda_2(A) \ge \lambda_2(B) \ge \dots \ge \lambda_{n - 1}(B) \ge \lambda_n(A) . $$
:::

::: proof
设$W$是$x \in \mathbb{C}^n$中的子空间，且满足$x_i = 0$。删除此类$x$的第$i$项，得到$y \in \mathbb{C}^{n - 1}$。则$R_B(y) = R_A(x)$。因此$\lambda_k(B)$是@eq:man-courant-fischer在$W$的所有维数为$k$的子空间上的最大-最小值。对所有维数为$k$的子空间取最大值，结果至少为$\lambda_k(B) \le \lambda_k(A)$。$\lambda_k(B)$的最小-最大形式取$W$中维数为$(n - 1) - k + 1 = n - k$的子空间。在$\mathbb{C}^n$的所有维数为$n - k$的子空间上，最小-最大值为$\lambda_{k + 1}(A)$，故$\lambda_k(B) \ge \lambda_{k + 1}(A)$。
:::

不断应用该推论。领先子矩阵的特征值$A_1, A_2, \dots, A_n = A$则形成模式@fig:man-interlacing，其中每一行填补上一行的空缺。第14章的兰茨科斯方法在运行过程中会观察到这种模式。

::: figure fig:man-interlacing {fig=a2-man-interlacing width=0.95}
对称$5 \times 5$矩阵$A$的前$k \times k$阶主子矩阵$A_k$的特征值，每一行对应一个$k$。每个$A_{k-1}$的特征值都介于$A_k$的两个相邻特征值之间（虚线）。最大特征值从$a_{11} = 2$增大到$5.79$，最小特征值从$2$下降到$-0.69$。
:::

::: check chk:man-min-max
1. 一个赫米特$3 \times 3$矩阵的特征值为$5$、$2$和$-1$。关于$2 \times 2$阶主子矩阵的特征值，你能说什么？
2. 实对称$E$的每个元素绝对值至多为$0.01$，且$E$是$10 \times 10$。当给对称$A$加上$E$时，估计每个特征值的变化。
3. 证明赫米特$A$的每个对角元素都满足$a_{ii} \le \lambda_1(A)$。
:::
