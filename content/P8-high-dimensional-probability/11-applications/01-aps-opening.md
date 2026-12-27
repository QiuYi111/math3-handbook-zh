---
title: 关于少量数据的两个问题
---

设$X$是$\mathbb{R}^n$中的一个随机向量，且满足$\mathbb{E} \lvert X \rvert^2 < \infty$，令$\Sigma = \mathbb{E} XX^{\mathsf T}$为其二阶矩矩阵，如@sec:rvd-isotropic所示。若$X$的均值为$0$，则此即协方差矩阵。我们不知道$\Sigma$，但拥有$X$的独立样本$X_1, \ldots, X_N$。自然的估计是样本均值。
$$ \Sigma_N = \frac1N \sum_{i=1}^N X_i X_i^{\mathsf T} , \qquad \mathbb{E} \Sigma_N = \Sigma . $$ {#eq:aps-sample}

我们用$\lVert \Sigma_N - \Sigma \rVert$来衡量误差。对于每个单位向量$x$，数值$\langle \Sigma x, x \rangle$是投影$\langle X, x \rangle$的二阶矩，且
$$ \lVert \Sigma_N - \Sigma \rVert = \max_{\lvert x \rvert = 1} \Big\lvert \frac1N \sum_{i=1}^N \langle X_i, x \rangle^2 - \mathbb{E} \langle X, x \rangle^2 \Big\rvert . $$ {#eq:aps-error}
所以范数是所有方向上的最大误差。$N$必须多大，才能使误差不超过$10$百分比的$\lVert \Sigma \rVert$？它还控制特征值（@cor:man-weyl），并且在存在间隙时也控制特征向量。

::: example ex:aps-frobenius (数据项的微小误差并不足以造成影响。)
设$X$为$\mathbb{R}^n$中的标准高斯向量。$\Sigma_N - I$的每个分量在对角线外的均方为$\frac1N$，在对角线上为$\frac2N$。每个分量在$N = 1{,}000$下都很小。但$n^2$平方的和的均值为$n(n + 1)/N$，最大奇异值的平方至少是该和的$\frac1n$部分。因此$\mathbb{E} \lVert \Sigma_N - I \rVert^2 \ge (n + 1)/N$不会变小，除非$N$远大于$n$。
:::

至少需要$n$个样本的第二个原因是：$\Sigma_N$的秩至多为$N$。若$N < n$成立，则存在一个单位向量$x$，满足$\Sigma_N x = 0$，且误差至少为$\langle \Sigma x, x \rangle$，这至少等于$\Sigma$的最小特征值。

现在第二个问题。设$A$为一个$m \times n$矩阵，具有$m < n$。我们观察到$b = Ax$，并希望得到$x$。例如，$x \in \mathbb{R}^{1000}$有十个非零坐标，且$m = 200$。方程$Az = b$的解是$x + \ker A$上的点，线性代数无法在这些解之间做出选择。假设$x$是$s$-稀疏的，且$s$远小于$n$。我们可以寻找最稀疏的解，但直接搜索需遍历所有大小为$s$的支撑集。凸优化程序
$$ \text{minimize } \lVert z \rVert_1 \quad \text{subject to} \quad Az = b $$ {#eq:aps-program}
计算很简单。一个向量$x$经由@eq:aps-program可实现**精确恢复**，当且仅当$x$是$b = Ax$的唯一解。C6将该程序称为基追踪，并研究给定矩阵$A$的条件。此处$A$是随机的，我们统计它所需的行数。

::: example ex:aps-two-measurements (平面上的一个测量)
设 $n = 2$、$m = 1$ 和 $x = (1, 0)$。对于 $A = (3, 1)$，方程 $Az = 3$ 的解是点 $(1 - \tau, 3\tau)$。此处 $\lVert z \rVert_1 = \lvert 1 - \tau \rvert + 3 \lvert \tau \rvert > 1$ 对于 $\tau \ne 0$，因此 $x$ 被恢复。对于 $A = (1, 3)$，解为 $(1 - 3\tau, \tau)$，且 $z = (0, \frac13)$ 具有较小的范数 $\frac13$。第 $(\alpha, \beta)$ 行在 $\lvert \beta \rvert < \lvert \alpha \rvert$ 成立时恰好恢复 $x$。对于高斯行，这种情况的概率为 $\frac12$。
:::

这两个问题具有相同的形式。随机矩阵的行$A_1, \ldots, A_m$相互独立，我们希望对所有$x$集合中的$\frac1m \lvert Ax \rvert^2 = \frac1m \sum_i \langle A_i, x \rangle^2$给出界限。对于协方差，该集合是球面，我们需要上下界。对于恢复问题，该集合包含那些在$x$处$\lVert \cdot \rVert_1$不增加的方向，我们只需要这些$h$满足$Ah \ne 0$。

::: check chk:aps-opening
1. 设 $X = 0$ 或 $X = 2e_1$，每个的概率为 $\frac12$。$\Sigma$ 和 $X$ 的协方差矩阵是多少？
2. 假设$X$仅取$k$个值。$\Sigma$的秩最多可以是多少？
3. 为何不存在一个$1 \times 2$矩阵$A$能同时通过@eq:aps-program恢复$(1, 0)$和$(0, 1)$？
:::
