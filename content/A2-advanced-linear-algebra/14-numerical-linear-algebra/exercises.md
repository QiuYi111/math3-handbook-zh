---
title: 练习
---

::: exercise exr:nla-epsilon {level=1}
1. 格式`float32`保留24位二进制数字，格式`bfloat16`保留8位。分别求出这两种格式的$\varepsilon_{\mathrm{mach}}$和$u$，以及由此保证的正确十进制位数。
2. 在`float64`中，$\operatorname{fl}(1 + u)$是什么？出现平局时，使用@rem:num-ieee的规则。
3. $\varepsilon_{\mathrm{mach}}$是满足$\operatorname{fl}(1 + x) > 1$的最小$x > 0$吗？
:::

::: exercise exr:nla-hessenberg-3 {level=1}
设 $A = \begin{bmatrix} 1 & 2 & 1 \\ 3 & 1 & 1 \\ 4 & 0 & 2 \end{bmatrix}$。求关于坐标 2 和 3 的反射 $P$，使它将 $(3, 4)$ 映到 $(-5, 0)$，并计算 $H = Q^{\mathsf T} A Q$，其中 $Q = \operatorname{diag}(1, P)$。验证 $H$ 是上 Hessenberg 矩阵，且其迹等于 $A$ 的迹。
:::

::: exercise exr:nla-wilkinson-matrix {level=1}
用手算对$W_4$中的@prop:nla-growth进行部分主元消元。写出每一步后的矩阵，并求出$U$和$\rho_4$。
:::

::: exercise exr:nla-krylov-dim {level=1}
设 $A = \operatorname{diag}(1, 2, 3)$ 和 $b = (1, 1, 0)$。对$k = 1, 2, 3$求$\mathcal{K}_k(A, b)$。解释为什么维数在 2 处停止，以及为什么共轭梯度法在$Ax = b$上两步就结束。
:::

::: exercise exr:nla-qr-by-hand {level=2}
设$H = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$，其特征值为$3$和$-1$。

1. 对$s = 0$进行一个QR步骤。$(2, 1)$这个元素如何变化？
2. 证明瑞利移位 $s = h_{22} = 1$ 得到 $H' = H$，因此该步骤无作用。
3. 用特征值$s = 3$作为移位做一步。此时$h'_{21}$和$h'_{22}$分别是多少？
:::

::: exercise exr:nla-cg-two-steps {level=2}
用手算共轭梯度法求解$Ax = b$，其中$A = \begin{bmatrix} 4 & 1 \\ 1 & 3 \end{bmatrix}$，$b = (1, 2)$。验证$r_1 \perp r_0$、$p_1^{\mathsf T} A p_0 = 0$和$x_2 = A^{-1} b$。
:::

::: exercise exr:nla-outer-product {level=2}
在`float64`中，令$\varepsilon = 2^{-52}$，$x = y = (1, 1 + \varepsilon)$。逐项计算$\operatorname{fl}(x y^{\mathsf T})$，并说明它为什么秩为2。解释为什么它的每一项的外积计算相对误差很小，但整体并不是向后稳定的。
:::

::: exercise exr:nla-ritz-bounds {level=2}
设$A$为对称矩阵，$\theta^{(k)}_{\max}$是$T_k$经$k$步Lanczos迭代在精确算术下得到的最大特征值。证明$\theta^{(k)}_{\max} \le \theta^{(k + 1)}_{\max} \le \lambda_{\max}(A)$。
:::

::: exercise exr:nla-qr-power {level=2}
设 $H_0 = A$、$H_{k - 1} = Q_k R_k$ 和 $H_k = R_k Q_k$。用数学归纳法证明 $H_k = \bar{Q}_k^{\mathsf T} A \bar{Q}_k$ 和 $A^k = \bar{Q}_k \bar{R}_k$，其中 $\bar{Q}_k = Q_1 \cdots Q_k$ 和 $\bar{R}_k = R_k \cdots R_1$。
:::

::: exercise exr:nla-rsvd-exact {level=2 compute=true}
在`examples/A2/rsvd`中取`Test`，构造一个秩为5的$300 \times 200$矩阵，其奇异值为$1, \frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \frac{1}{16}$。取$\ell = 4, 5, 8$，运行`RangeFinder`，并输出`Error`。解释这三个数。
:::

::: exercise exr:nla-tridiagonal {level=3}
设$A$为实对称矩阵。证明：它的Hessenberg形式仍对称且三对角；一次QR步骤也保持对称且三对角。由此推出，一步需要$O(n)$次运算。
:::

::: exercise exr:nla-shift-exact {level=3}
设$H$为一个未约化的上赫申伯格矩阵，$s$是$H$的特征值。在@thm:nla-qr-step的QR步骤中使用此移位时，有$h'_{n, n - 1} = 0$和$h'_{nn} = s$。
:::

::: exercise exr:nla-lanczos-from-arnoldi {level=3}
由对称矩阵$A$的Arnoldi方法导出@eq:nla-lanczos，并证明$\alpha_j = q_j^{\mathsf T} A q_j$和$\beta_j = \lVert A q_j - \alpha_j q_j - \beta_{j - 1} q_{j - 1} \rVert_2$。
:::

::: exercise exr:nla-cg-chebyshev {level=3}
设$T_k$为具有$T_k(\cos t) = \cos kt$的切比雪夫多项式。使用$p(\lambda) = T_k\bigl((\lambda_{\max} + \lambda_{\min} - 2\lambda)/(\lambda_{\max} - \lambda_{\min})\bigr) / T_k\bigl((\kappa + 1)/(\kappa - 1)\bigr)$证明@eq:nla-cg-bound中的第二个不等式。
:::

::: exercise exr:nla-francis {level=4 source=francis1962}
一个具有复特征值对的实矩阵需要复移位 $s$ 和 $\bar{s}$。证明两次QR迭代结合这些移位后得到一个实矩阵，并且$(H - sI)(H - \bar{s}I)$的第一列仅有三个非零项。然后阅读弗朗西斯如何在实数运算中通过追踪一个小的凸起将它沿赫森伯格矩阵向下推进。
:::

::: exercise exr:nla-wilkinson-analysis {level=4 source=wilkinson1961}
证明消元法计算出的因子满足$\hat{L} \hat{U} = A + \Delta A$，其中$\lvert \Delta A \rvert \le \gamma_n \lvert \hat{L} \rvert \lvert \hat{U} \rvert$，并用到@eq:nla-model和@lem:nla-gamma。然后把你的证明与Wilkinson的分析作比较：正是他的分析让增长因子扮演了重要角色。
:::

## 谈谈它

- 向朋友解释前向误差和后向误差的区别，结合@fig:nla-backward-error以及一台偏了100克的体重秤。
- @fig:nla-growth-factor显示，部分主元法的最坏情况在实际中很少出现。讨论库是否应信赖一种存在如此糟糕最坏情况的方法。
- 小项目：用`examples/A2/qralg`中的`Eigenvalues`在阶数为10到200的矩阵上运行，统计步数，并画出每个特征值对应的步数。
