---
title: 练习
---

::: exercise exr:arn-ritz-2x2 {level=1}
设 $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ 和 $v = e_1$。

1. 手动执行@alg:arn-lanczos两步，求出$\alpha_1$、$\beta_1$、$v_2$、$\alpha_2$和$\beta_2$。
2. 用@eq:arn-residual求一步的Ritz值及其残差。@prop:arn-residual表明哪些特征值落在这个距离之内？
3. 求 $T_2$ 的瑞茨值。
:::

::: exercise exr:arn-arnoldi-cost {level=1}
一个$1000 \times 1000$网格的5点矩阵有$n = 10^{6}$个未知量，约有$5 n$个非零元素，因此一次乘积约需$10 n$次浮点运算。

1. 求300步Arnoldi迭代中乘积的浮点运算次数、Gram-Schmidt的浮点运算次数，以及所需存储量（以兆字节计）。
2. 当只要求特征值时，求无重正交化的300步Lanczos迭代的浮点运算次数和存储量。
3. 使用$m = 30$的重启方法需要多少存储空间？
:::

::: exercise exr:arn-breakdown {level=2}
证明@prop:arn-breakdown。首先证明$h_{j + 1, j} = 0$当且仅当$A v_j \in \mathcal{K}_j(A, v)$，然后证明这一点成立当且仅当$A^{j} v$是$v, A v, \dots, A^{j - 1} v$的线性组合。
:::

::: exercise exr:arn-field-of-values {level=2}
复$n \times n$矩阵$A$的数值域是$W(A) = \{ x^{*} A x : x \in \mathbb{C}^{n}, \lVert x \rVert = 1 \}$。

1. 证明Arnoldi过程的每一个Ritz值都位于$W(A)$中。
2. 设 $A = \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix}$ 和 $v = (1, 1)^{\mathsf T}$。求一个 Arnoldi 步的 Ritz 值和残差 $h_{21}$。
3. 证明$W(A)$是以1为圆心、2为半径的闭圆盘，并将其与Ritz值和特征值进行比较。
:::

::: exercise exr:arn-ritz-interlace {level=2}
利用@cor:man-interlacing证明@prop:arn-ritz-interlace。当$\beta_k > 0$时，为什么这些不等式是严格的？
:::

::: exercise exr:arn-gauss-degree {level=2}
1. 设$\pi_k$为$T_k$的特征多项式。证明：对于$p = \pi_k^{2}$，@eq:arn-gauss式的左边等于$(\beta_1 \cdots \beta_k)^{2}$，右边等于0。因此，$k$步Lanczos的高斯求积公式对$2 k$次多项式不精确，除非$\beta_k = 0$。
2. 检查$A = \operatorname{diag}(1, 2, 3)$、$v_1 = (1, 1, 1)^{\mathsf T} / \sqrt{3}$和$k = 1$。
:::

::: exercise exr:arn-kaniel-paige-vector {level=3}
在@thm:arn-kaniel-paige的设定下，令$y = p(A) v_1$为证明中的多项式$p$。

1. 证明$\tan \angle(y, u_1) \le \tan \phi_1 / C_{k - 1}(1 + 2 \gamma)$。因此，$\mathcal{K}_k(A, v_1)$中包含一个与$u_1$如此接近的向量。
2. 对$A = \operatorname{diag}(1, \dots, 100)$、$v_1$（各分量相等）和$k = 30$计算这一界。
3. 证明$\lambda_1 - y^{\mathsf T} A y / y^{\mathsf T} y \le (\lambda_1 - \lambda_n) \tan^{2} \angle(y, u_1)$，并恢复@eq:arn-kaniel-paige。
:::

::: exercise exr:arn-restart-exact-shift {level=3}
在@def:arn-implicit-restart的设定下，设$H_m$有互不相同的特征值，且位移$\mu_1, \dots, \mu_p$是其中的$p$个。在精确算术下，使用@thm:nla-qr-step中的QR步骤。

1. 证明带有精确位移$\mu$的QR步骤得到的矩阵其最后一行是$\mu e_m^{\mathsf T}$。
2. 推导出经过$p$步后，$h^{+}_{k + 1, k} = 0$，因此$f_k^{+} = q_{mk} f_m$。
3. 推出$H_k^{+}$的特征值是$H_m$中不是位移的$k$个特征值。
:::

::: exercise exr:arn-paige-identity {level=3}
设$T$为一个对称三对角$k \times k$矩阵，其对角线元素为$\alpha_j$，邻接元素为$\beta_j$，设$R$为严格上三角矩阵。

1. 证明$X = T R - R T$是上三角矩阵，其对角线元素为$x_{jj} = \beta_{j - 1} r_{j - 1, j} - \beta_j r_{j, j + 1}$，其中索引超出$1, \dots, k$的项为0。
2. 证明 $T R^{\mathsf T} - R^{\mathsf T} T = -X^{\mathsf T}$。
3. 证明对$T$的每个特征向量$s$，都有$s^{\mathsf T} X s = 0$。
:::

::: exercise exr:arn-lanczos-paper {level=4 source=lanczos1950}
Lanczos称他的方法为最小迭代法，并针对非对称矩阵给出了两个来自$A$和$A^{\mathsf T}$的向量序列。阅读他的论文。用本章的符号写出双向递推关系。证明它生成的三对角矩阵一般情况下不是对称的，并解释为何它可能在找到不变子空间之前就终止于$w_j^{\mathsf T} \tilde{w}_j = 0$。在$2 \times 2$的一个例子上运行你的程序，观察这种现象。
:::

::: exercise exr:arn-compute-laplacian {level=2 compute=true}
使用包 `examples/C3/krylov` 或自己的程序。设 $A$ 为 $30 \times 30$ 网格的 5 点矩阵，对角线元素为 4，初始向量为随机值。

1. 使用@prop:itm-laplacian-eigen列出$A$的十个最大的不同特征值。
2. 分别在不重正交化和完全重正交化的情况下运行$k = 80, 100, 120, 150$步Lanczos迭代。对每个$k$，统计有多少个特征值（共统计十个）对应的Ritz值在$10^{-8}$之内。
3. 在$k = 200$时，统计两种模式下两个最大特征值各自的$10^{-8}$范围内有多少个Ritz值。哪些重复值是幽灵值？
:::

::: exercise exr:arn-lean-det {level=2 lean=true}
在 Lean 中使用 Mathlib，证明 $\det(T - \theta I) = 0$对于 $T = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$和 $\theta \in \{1, 3\}$成立。这些是两个 Lanczos 步骤在 @exr:arn-ritz-2x2中的 Ritz 值。
:::

## 讨论

- 二十多年来，Lanczos过程被认为不可靠，因为它的向量会失去正交性。Paige证明，这种正交性损失正是收敛的信号。一种方法的缺陷何时反而会成为信息的来源？
- 幽灵特征值和真正的二重特征值在Ritz值上看起来一样。有Lanczos向量时和没有Lanczos向量时，你分别如何判断看到的是哪一种？
