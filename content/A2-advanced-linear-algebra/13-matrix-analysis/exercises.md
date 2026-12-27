---
title: 练习
---

::: exercise exr:man-norms-compute {level=1}
设$x = (1, -2, 2)$，$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$。

1. 求$\lVert x \rVert_1$、$\lVert x \rVert_2$和$\lVert x \rVert_\infty$，并验证@eq:man-norm-compare。
2. 求$\lVert A \rVert_1$、$\lVert A \rVert_2$、$\lVert A \rVert_\infty$和$\lVert A \rVert_F$。
3. 求$\rho(A)$，并与四种范数作比较。
:::

::: exercise exr:man-gershgorin-compute {level=1}
设$A = \begin{bmatrix} 4 & 2 & 0 \\ 0.1 & 1 & 0.1 \\ 0 & 0.2 & 0.5 \end{bmatrix}$。

1. 画出行圆盘和列圆盘。每个行圆盘包含多少个特征值？
2. 说明为什么只包含一个特征值的圆盘所包含的特征值是实数。
3. 求$S^{-1} A S$在$S = \operatorname{diag}(10, 1, 1)$时的圆盘。它们能说明最大特征值的什么信息？
:::

::: exercise exr:man-cond-compute {level=1}
设$A = \begin{bmatrix} 7 & 10 \\ 5 & 7 \end{bmatrix}$。

1. 求$A^{-1}$和$\kappa_\infty(A)$。
2. 分别对$b = (1, 0.7)$和$b = (1.01, 0.69)$求解$Ax = b$。
3. 将解在最大范数下的相对变化与界$\kappa_\infty(A) \lVert e \rVert_\infty / \lVert b \rVert_\infty$作比较。
:::

::: exercise exr:man-interlacing-check {level=1}
设$A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix}$。

1. 求$A$的特征值、其前$2 \times 2$主子矩阵的特征值，以及其前$1 \times 1$主子矩阵的特征值。
2. 检验@cor:man-interlacing中的不等式。
3. 改为删去第2行和第2列。再次检验这些不等式。
:::

::: exercise exr:man-irreducible-check {level=1}
画出这三个矩阵的图。哪些是不可约的？哪些是原始的？对于原始的那个，求使$A^m > 0$成立的最小$m$，并用@cor:man-collatz-wielandt估计它的佩龙根。
$$ \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix}, \qquad \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix} $$
:::

::: exercise exr:man-two-state-rate {level=1}
设$P = \begin{bmatrix} 1 - a & b \\ a & 1 - b \end{bmatrix}$，其中$0 < a, b \le 1$。

1. 求$P$的特征值和稳态$q$。
2. 证明对每个概率向量$x$，都有$P^k x - q = (1 - a - b)^k (x - q)$。
3. 对哪些$a$和$b$，$P$是原始的？当$a = b = 1$时会发生什么？
:::

::: exercise exr:man-one-norm {level=2}
证明$\lVert A \rVert_1$是$|a_{ij}|$的最大列和。然后证明$\lVert A^* \rVert_1 = \lVert A \rVert_\infty$。
:::

::: exercise exr:man-frobenius {level=2}
设$A$是一个$m \times n$矩阵，秩为$r$。

1. 利用奇异值证明$\lVert A \rVert_2 \le \lVert A \rVert_F \le \sqrt{r} \, \lVert A \rVert_2$。
2. 证明$\lVert AB \rVert_F \le \lVert A \rVert_2 \lVert B \rVert_F$。
3. 证明当$n \ge 2$时，$\lVert \cdot \rVert_F$不是算子范数。
:::

::: exercise exr:man-normal-powers {level=2}
设$A$是正规矩阵。

1. 证明$\lVert A \rVert_2 = \rho(A)$，然后证明对所有$k \ge 1$有$\lVert A^k \rVert_2 = \rho(A)^k$。
2. 对$k = 1$和$k = 2$两种情况，求$A = \begin{bmatrix} 0.9 & 2 \\ 0 & 0.8 \end{bmatrix}$的$\lVert A^k \rVert_2$，并解释为什么这个$A$不满足第1部分。
:::

::: exercise exr:man-iteration {level=2}
设$A = D + R$，其中$D$是$A$的对角线部分。雅可比方法用$x_{k+1} = D^{-1}(b - R x_k)$求解$Ax = b$。

1. 证明该方法具有形式$x_{k+1} = B x_k + c$的@sec:man-spectral-radius，其中$B = -D^{-1} R$。
2. 若$A$是严格对角占优的，证明$\lVert B \rVert_\infty < 1$成立，从而该方法从任意初值出发都收敛。
3. 从$x_0 = 0$出发，对$A = \begin{bmatrix} 4 & 1 \\ 1 & 3 \end{bmatrix}$和$b = (5, 4)$计算三步。
:::

::: exercise exr:man-diag-dominant {level=2}
设$A$是埃尔米特且严格对角占优的，对每个$i$有$a_{ii} > 0$。利用@thm:man-gershgorin证明$A$是正定的。逆命题成立吗？
:::

::: exercise exr:man-row-sums {level=2}
设$A \ge 0$不可约。

1. 若$A$的所有行和都等于$c$，证明佩龙根为$c$，并求佩龙向量。
2. 对不可约随机矩阵$P$，用$A^{\mathsf T}$的第1部分求$\rho(P)$。
3. 不借助特征多项式，求$\begin{bmatrix} 1 & 2 & 1 \\ 3 & 0 & 1 \\ 0 & 2 & 2 \end{bmatrix}$的佩龙根。
:::

::: exercise exr:man-steady-exists {level=2}
设$P$是一个不可约随机矩阵。

1. 利用@thm:man-perron-frobenius证明$P$恰有一个稳态，且它是正的。
2. 求4状态环上普通游走的稳态，并证明$P^k e_1$不收敛。
:::

::: exercise exr:man-hilbert-digits {level=2 compute=true}
使用`examples/A2/cond`中的`Cond1Estimate`和`Hilbert`。

1. 对$n = 4$、$8$和$12$估计$\kappa_1(H_n)$。
2. 用`Factor`和`Solve`求解$H_n y = H_n (1, \dots, 1)$，并求最大误差$|y_i - 1|$。
3. 将误差与$\kappa_1(H_n) u$比较，其中$u \approx 1.1 \times 10^{-16}$。$y$有几位正确数字？
:::

::: exercise exr:man-weyl-general {level=3}
设$A$和$B$是$n \times n$埃尔米特矩阵。证明当$i + j - 1 \le n$时，$\lambda_{i + j - 1}(A + B) \le \lambda_i(A) + \lambda_j(B)$成立。说明@cor:man-weyl是$j = 1$的情形。
:::

::: exercise exr:man-jordan-split {level=3}
设$A = J_n(0) + \varepsilon E$，其中$E$在$(n, 1)$处元素为$1$，其余位置为$0$，如@prop:jor-perturbation中所述。

1. 找出满足$A = V \Lambda V^{-1}$的$V$，并证明当$\varepsilon \to 0$时，$\kappa_2(V)$按$|\varepsilon|^{-(n-1)/n}$的增速增长。
2. 把@prop:man-bauer-fike应用于$A$及变化$-\varepsilon E$，得到$J_n(0)$。将该界与特征值的真实变化作比较。
:::

::: exercise exr:man-periodic {level=3}
设$A \ge 0$不可约，佩龙根为$r$，设$\lambda = r e^{i\theta}$是一个特征值。证明：当$\mu$是特征值时，$e^{i\theta} \mu$也是特征值，且重数相同。由此推出：模为$r$的特征值是某个阶为$h$的单位根的$r$倍。
:::

::: exercise exr:man-huang {level=4 source=huang2019}
2019年，H. Huang 用交错方法证明了计算机科学中的敏感度猜想。设$A_1 = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$，$A_n = \begin{bmatrix} A_{n-1} & I \\ I & -A_{n-1} \end{bmatrix}$。

1. 证明$A_n^2 = nI$，并证明$A_n$的特征值为$\sqrt{n}$和$-\sqrt{n}$，各出现$2^{n-1}$次。
2. 证明$A_n$中非零项，即$\pm 1$，位于$\{0, 1\}^n$个顶点的立方图的边上。
3. 使用@cor:man-interlacing证明每个阶数为$2^{n-1} + 1$的主子矩阵具有$\lambda_1 \ge \sqrt{n}$。
4. 可得：立方体的任意一组$2^{n-1} + 1$个顶点中，必有一个顶点在该集合中有至少$\sqrt{n}$个邻点。
:::

::: exercise exr:man-hoffman-wielandt {level=4 source=hoffman1953}
兰兰和赫尔曼·维兰特证明：对正规矩阵$A$和$B$，若其特征值分别为$\lambda_i$和$\mu_i$，则$\mu_i$存在一种排列顺序，使得
$$ \sum_i |\lambda_i - \mu_{\pi(i)}|^2 \le \lVert A - B \rVert_F^2 . $$
阅读他们的证明，该证明使用了双随机矩阵。然后证明，对于厄米特矩阵$A$和$B$，将两个列表按从大到小的顺序排列是一个良好的选择，并将结果与@cor:man-weyl进行比较。
:::

## 讨论

- 和朋友解释一下，为什么残差小并不意味着误差小，可以结合@fig:man-error-bound和@exr:man-cond-compute中的数值来说明。
- @thm:man-gelfand指出$\rho(A) < 1$导致$A^k \to 0$，但@fig:man-gelfand显示增长先发生。讨论这两个事实对运行20步迭代的工程师意味着什么。
- 网页链接矩阵的佩龙向量用来给搜索引擎中的网页排序。讨论：为什么引擎在计算这个向量之前，要先在链接矩阵上加一个小正矩阵？
- 小项目：在纸上画出一个$3 \times 3$矩阵的格尔施戈林圆盘，然后用`examples/A2/gershgorin`逐步改变一个元素，观察两个圆盘合并成一个组。
