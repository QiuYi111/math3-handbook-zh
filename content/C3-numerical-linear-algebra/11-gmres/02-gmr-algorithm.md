---
title: 算法
---

C1中定义了以$x_0 = 0$为起点的GMRES（@def:itm-gmres）。若起点为一般的$x_0$，残差为$r_0 = b - A x_0$，则GMRES的第$k$步在$x_k \in x_0 + \mathcal{K}_k(A, r_0)$satisfying... 中取使$\lVert r_k \rVert = \lVert b - A x_k \rVert$最小的向量。本章中$A$是实$n \times n$非奇异矩阵，范数为2-范数。

## 小规模最小二乘问题

从$v_1 = r_0 / \beta$出发运行Arnoldi过程（@alg:arn-arnoldi），其中$\beta = \lVert r_0 \rVert$。$x_0 + \mathcal{K}_k$中的向量都可写成$x = x_0 + V_k y$，其中$y \in \mathbb{R}^k$。由Arnoldi关系$A V_k = V_{k + 1} \tilde{H}_k$（@thm:arn-arnoldi-relation）和$r_0 = \beta V_{k + 1} e_1$可得
$$ b - A x = r_0 - A V_k y = V_{k + 1} \bigl( \beta e_1 - \tilde{H}_k y \bigr) . $$ {#eq:gmr-residual}
$V_{k + 1}$的列是正交归一的，因此$\lVert b - A x \rVert = \lVert \beta e_1 - \tilde{H}_k y \rVert$。规模为$n$的问题变为一个规模为$(k + 1) \times k$的最小二乘问题。

GMRES用Givens旋转求解这个问题。设$G_j$是坐标$j$和$j + 1$所在平面内的旋转，余弦为$c_j$，正弦为$s_j$，
$$ \begin{pmatrix} c_j & s_j \\ -s_j & c_j \end{pmatrix} , \qquad c_j^2 + s_j^2 = 1 . $$
在步骤$k$中，前几步的旋转$G_1, \dots, G_{k - 1}$作用于$\tilde{H}_k$的新列上。然后选择$G_k$，使其第$h_{k + 1, k}$个元素为零。相同的旋转也作用于$\beta e_1$。令$\gamma_1 = \beta$。@fig:gmr-givens展示了$k = 4$的模式。

::: figure fig:gmr-givens {fig=c3-gmr-givens width=0.85}
第4步的旋转。阴影项非零。$G_1, G_2, G_3$在之前步骤中选定，并作用于新的最后一列。$G_4$作用于第4行和第5行（虚线），并使$h_{5, 4}$归零。右端的最后一个项是$\gamma_5$，$\lvert \gamma_5 \rvert$是残差范数。
:::

::: proposition prop:gmr-givens-residual (旋转的残差)
设 $Q_k = G_k \cdots G_1$。则 $Q_k \tilde{H}_k = \begin{pmatrix} R_k \\ 0 \end{pmatrix}$，其中 $R_k$为上三角矩阵，且 $Q_k \beta e_1 = (g_1, \dots, g_k, \gamma_{k + 1})^{\mathsf T}$，其中
$$ g_k = c_k \gamma_k , \qquad \gamma_{k + 1} = -s_k \gamma_k . $$
若$R_k$是非奇异的，则GMRES向量为$x_k = x_0 + V_k R_k^{-1} (g_1, \dots, g_k)^{\mathsf T}$且
$$ \lVert r_k \rVert = \lvert \gamma_{k + 1} \rvert = \beta \, \lvert s_1 s_2 \cdots s_k \rvert . $$ {#eq:gmr-sines}
:::

::: proof
由对$k$的归纳可知，旋转$G_1, \dots, G_{k - 1}$使前$k - 1$列成为上三角的。它们不触及第$k + 1$行，所以新的一列在该行有元素$h_{k + 1, k}$，在第$k$行有某个元素$\rho$。取$c_k = \rho / \sqrt{\rho^2 + h_{k + 1, k}^2}$和$s_k = h_{k + 1, k} / \sqrt{\rho^2 + h_{k + 1, k}^2}$，旋转$G_k$把第$k + 1$行的这个元素变为零。向量$Q_{k - 1} \beta e_1$在第$k$行有元素$\gamma_k$，在第$k + 1$行有元素零，所以$G_k$把它们变为$c_k \gamma_k$和$-s_k \gamma_k$。

由于$Q_k$正交，$\lVert \beta e_1 - \tilde{H}_k y \rVert^2 = \lVert g - R_k y \rVert^2 + \gamma_{k + 1}^2$，其中$g = (g_1, \dots, g_k)^{\mathsf T}$。当$y = R_k^{-1} g$时第一项为零，且$\gamma_{k + 1}$不依赖$y$。由$\gamma_{k + 1} = -s_k \gamma_k$可用归纳法得到乘积公式。
:::

所以 GMRES 每走一步后，不用形成$x_k$就能知道$\lVert r_k \rVert$，而$x_k$只在最后形成一次。每一步都要与$A$做一次矩阵-向量乘积，用修正格拉姆-施密特法约需$4 n k$次运算，旋转约需$O(k)$次运算。经过$k$步后，除乘积外的工作量约为$2 n k^2$，存储量是$k + 1$个长度为$n$的向量。

::: algorithm alg:gmr-gmres (用旋转的 GMRES)
1. $r_0 \leftarrow b - A x_0$, $\gamma_1 \leftarrow \lVert r_0 \rVert$, $v_1 \leftarrow r_0 / \gamma_1$
2. 对于$k = 1, 2, \dots$
3. | 一步 Arnoldi 过程@alg:arn-arnoldi：计算$\tilde{H}_k$的第$k$列，得到$v_{k + 1}$
4. | 对第$k$列依次左乘$G_1, \dots, G_{k - 1}$，再选择$G_k$使$h_{k + 1, k}$为零
5. | $g_k \leftarrow c_k \gamma_k$, $\ \gamma_{k + 1} \leftarrow -s_k \gamma_k$
6. | 若$\lvert \gamma_{k + 1} \rvert \le \mathrm{tol} \cdot \lVert b \rVert$或$h_{k + 1, k} = 0$，则跳出循环
7. 用回代法解$R_k y = (g_1, \dots, g_k)^{\mathsf T}$，再令$x_k \leftarrow x_0 + V_k y$
:::

兰兰的`GMRES`函数`examples/C3/gmres`遵循这些步骤。Arnoldi过程在$h_{k + 1, k} = 0$时停止。对于GMRES而言，这是一个良好的终止事件。

::: proposition prop:gmr-breakdown (分解可得解)
若$h_{k + 1, k} = 0$，则$x_k$是$A x = b$的解。
:::

::: proof
于是$A V_k = V_k H_k$。若$H_k y = 0$，则$A V_k y = 0$，所以$y = 0$，因为$A$可逆且$V_k$的列向量标准正交。因此$H_k$可逆。$G_1, \dots, G_{k - 1}$作用于前$k$行，使$H_k$成为最后一个对角元为$\rho$的上三角矩阵，所以由@eq:gmr-sines得$\rho \ne 0$，从而$s_k = 0$，$\lVert r_k \rVert = 0$。
:::

在浮点运算中，真实残差$b - A x_k$可能与$\lvert \gamma_{k + 1} \rvert$不同，因此程序会在最后检查一次，多进行一个乘积运算。@sec:gmr-bicg说明两者保持接近的程度。

::: check chk:gmr-algorithm
1. 为什么$\lVert b - A x \rVert = \lVert \beta e_1 - \tilde{H}_k y \rVert$等于$x = x_0 + V_k y$？
2. $\lvert s_k \rvert = 1$对第$k$步的残差意味着什么？
3. 为什么$h_{k + 1, k} = 0$能给出精确解？
:::
