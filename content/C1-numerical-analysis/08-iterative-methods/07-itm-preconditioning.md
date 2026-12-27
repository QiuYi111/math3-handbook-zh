---
title: 预处理
---

共轭梯度法大约需要$\sqrt{\kappa}$步，而模型问题有$\kappa \approx 0.4/h^{2}$。如果$M \approx A$很接近，并且$M^{-1}$易于应用，那么$M^{-1} A x = M^{-1} b$有相同的解，而矩阵接近单位矩阵。选择$M = A$后只需一步，但这一步要解一个以$A$为系数矩阵的方程组；选择$M = I$则没有任何改变。好的预条件子介于两者之间，在大规模计算中，它们比 Krylov 方法的选择更重要。

## 预条件共轭梯度法

::: definition def:itm-preconditioner (预条件子)
设$A$为对称正定矩阵。$A$的**预条件子**是一个对称正定矩阵$M$，使得系统$Mz = r$易于求解，且$M^{-1} A$的特征值集中在少数几个值附近，或其最大值与最小值的比$\kappa(M^{-1} A) = \lambda_{\max}(M^{-1} A) / \lambda_{\min}(M^{-1} A)$很小。
:::

::: lean def:itm-preconditioner
:::

例：如果矩阵的对角元素跨越多个数量级，那么取对角部分$M = D$就是好的预条件子，即 [Jacobi 预条件子]{.idx}。反例：高斯-赛德尔法的下三角部分$M = D - L$易于求逆，也接近$A$，但它不对称，所以按定义不是预条件子。它的对称版本是先做一次前向扫描、再做一次后向扫描（SSOR），可得到对称正定的$M$，用于$0 < \omega < 2$。

矩阵$M^{-1} A$不对称，所以不能直接对它用共轭梯度法。对$M = C C^{\mathsf T}$做分解，例如用 Cholesky 分解，然后改用对称矩阵$\hat{A} = C^{-1} A C^{-\mathsf T}$。它与$M^{-1} A = C^{-\mathsf T} \bigl( C^{-1} A C^{-\mathsf T} \bigr) C^{\mathsf T}$相似，所以特征值相同。系统$\hat{A} y = C^{-1} b$的解为$y = C^{\mathsf T} x^{*}$。关键的一点是，永远不需要用到$C$。

::: proposition prop:itm-pcg (预条件共轭梯度法) {lean="none: the proof is long: an induction on the steps that compares the two runs of the method"}
设$A$和$M$为对称正定矩阵。从$x_0 = 0$、$r_0 = b$、$z_0 = M^{-1} r_0$、$p_0 = z_0$出发，对$k = 0, 1, \dots$进行计算
$$ \begin{gathered} \alpha_k = \frac{r_k^{\mathsf T} z_k}{p_k^{\mathsf T} A p_k} , \quad x_{k + 1} = x_k + \alpha_k p_k , \quad r_{k + 1} = r_k - \alpha_k A p_k , \\[4pt] z_{k + 1} = M^{-1} r_{k + 1} , \quad \beta_k = \frac{r_{k + 1}^{\mathsf T} z_{k + 1}}{r_k^{\mathsf T} z_k} , \quad p_{k + 1} = z_{k + 1} + \beta_k p_k . \end{gathered} $$ {#eq:itm-pcg}
对每一种分解$M = C C^{\mathsf T}$，向量$C^{\mathsf T} x_k$是以$\hat{A} y = C^{-1} b$为系数矩阵的共轭梯度法迭代向量。因此，在$\hat{\kappa} = \kappa(M^{-1} A)$下，
$$ \lVert x^{*} - x_k \rVert_A \le 2 \left( \frac{\sqrt{\hat{\kappa}} - 1}{\sqrt{\hat{\kappa}} + 1} \right)^{k} \lVert x^{*} \rVert_A . $$
:::

::: proof
放入$\hat{x}_k = C^{\mathsf T} x_k$、$\hat{r}_k = C^{-1} r_k$和$\hat{p}_k = C^{\mathsf T} p_k$。然后$z_k = M^{-1} r_k = C^{-\mathsf T} \hat{r}_k$，所以
$$ \hat{r}_k^{\mathsf T} \hat{r}_k = r_k^{\mathsf T} C^{-\mathsf T} C^{-1} r_k = r_k^{\mathsf T} z_k , \qquad \hat{p}_k^{\mathsf T} \hat{A} \hat{p}_k = p_k^{\mathsf T} C C^{-1} A C^{-\mathsf T} C^{\mathsf T} p_k = p_k^{\mathsf T} A p_k . $$
所以$\alpha_k$和$\beta_k$就是@eq:nla-cg中并列的两个数值（针对$\hat{A}$）。把@eq:itm-pcg中的更新式分别左乘$C^{\mathsf T}$或$C^{-1}$，得到$\hat{x}_{k + 1} = \hat{x}_k + \alpha_k \hat{p}_k$、$\hat{r}_{k + 1} = \hat{r}_k - \alpha_k \hat{A} \hat{p}_k$和$\hat{p}_{k + 1} = C^{\mathsf T} z_{k + 1} + \beta_k \hat{p}_k = \hat{r}_{k + 1} + \beta_k \hat{p}_k$。开始时$\hat{x}_0 = 0$，且$\hat{p}_0 = C^{\mathsf T} C^{-\mathsf T} C^{-1} b = \hat{r}_0 = C^{-1} b$。因此，在$\hat{A} y = C^{-1} b$下，带帽向量满足@eq:nla-cg。误差为$y - \hat{x}_k = C^{\mathsf T}(x^{*} - x_k)$，且$\lVert C^{\mathsf T} v \rVert_{\hat{A}}^{2} = v^{\mathsf T} C \, C^{-1} A C^{-\mathsf T} C^{\mathsf T} v = \lVert v \rVert_A^{2}$。现在把@thm:itm-cg-chebyshev应用到$\hat{A}$上，它的条件数为$\hat{\kappa}$。
:::

Go 代码与共轭梯度法只有两处不同：一是求解时用$M$，二是用$r^{\mathsf T} z$代替$r^{\mathsf T} r$。预条件子以一个算子的形式传入，该算子把$r$映射为$z = M^{-1} r$：

```go file=examples/C1/iterative/iterative.go region=pcg
for k := 1; k <= maxSteps && res[k-1] > tol; k++ {
    A(p, ap)
    alpha := rz / dot(p, ap)
    for i := range x {
        x[i] += alpha * p[i]
        r[i] -= alpha * ap[i]
    }
    Minv(r, z) // the preconditioned residual z = M^{-1} r
    rzNew := dot(r, z)
    beta := rzNew / rz
    for i := range p {
        p[i] = z[i] + beta*p[i]
    }
    rz = rzNew
    res = append(res, norm(r)/nb)
}
```

一步的代价等于共轭梯度法一步的代价，再加上一次对$M$的求解。本章其余内容都适用：@cor:itm-cg-distinct以及关于特征值聚集的论证，现在针对的是$M^{-1} A$的特征值。

::: pitfall pit:itm-jacobi-constant
雅可比预处理对模型问题无效。其对角线为$(4/h^{2}) I$，是单位矩阵的倍数，共轭梯度法在$A$和$cA$中产生相同的迭代序列。Go程序证实，两者在$m = 16$上均需28步。仅当对角线变化时，对角缩放才有帮助，例如当微分方程的系数在不同材料间跳跃时。
:::

## 不完全 Cholesky 分解

Cholesky 分解能精确地给出$A = L L^{\mathsf T}$，但分解出的因子会把带状区域填满（第 7 章）。【不完全 Cholesky 分解】只保留$L$中位于固定模式下的元素，其余元素全部舍去。最简单的选择叫 IC(0)，它采用$A$下三角部分本身的模式：$L$只在$A$非零的位置才可能非零，并且$L L^{\mathsf T}$在这个模式上与$A$一致。这样，$M = L L^{\mathsf T}$占用的存储不比$A$多；用$M$求解只需一次前向代入和一次后向代入，每次约需$5n$次浮点运算。

对按$h^{2}$缩放后的模型问题，该因子的对角线元素为$d_k$，左邻和下邻元素分别为$-1/d_{k - 1}$和$-1/d_{k - m}$。$L L^{\mathsf T}$中位置$(k, k)$的元素必须为 4，由此得到递推式
$$ d_k^{2} = 4 - \frac{1}{d_{k - 1}^{2}} - \frac{1}{d_{k - m}^{2}} , $$
当邻近点位于边界时，会省略某一项。数值从$d = 2$开始，逐渐减小至$\sqrt{2 + \sqrt{2}} \approx 1.848$，即$d^{2} = 4 - 2/d^{2}$的正根，因此所有主元保持为正。梅耶林克与范德沃斯特于1977年证明，对于每一个M矩阵（这一类包含离散拉普拉斯算子[@meijerink1977]），IC(0)存在，且其正$d_k^{2}$。对于一般的对称正定矩阵，主元可能变为负值，方法因而可能失效。

@fig:itm-preconditioning显示了在模型问题上，使用和不使用 IC(0) 时共轭梯度法的步数。前者为 17、29、52 和 100 步，$m = 16, 32, 64, 128$时为 28、59、119 和 239 步。两者都与$h^{-1}$成正比：IC(0) 不改变$\kappa(M^{-1} A)$的阶，它仍约为$h^{-2}$，但减小了常数因子。

::: figure fig:itm-preconditioning {fig=c1-itm-preconditioning width=0.75}
在模型问题上，使用和不使用预条件子时，把残差减少$10^{8}$所需的共轭梯度步数随$h$的变化（对数坐标），不使用预条件子为黑色，使用 IC(0) 为强调色。两条线的斜率都约为$-1$。预条件子使步数节省 1.6 到 2.4 倍。
:::

一个IC(0)步相对于$16n$约需$26n$个浮点运算，因此工作量节省约为$1.5$，用于$m = 128$。更好的预处理技术可以保留更多填充或修改对角线，例如改进的不完全Cholesky方法，这使得$\hat{\kappa}$的规模为$h^{-1}$[@saad2003]。[多网格]{.idx}预处理技术使其与$h$无关。

@fig:itm-work把本章内容汇总在一起。它显示了在模型问题上把残差减少$10^{8}$所需的工作量$W$（单位为浮点运算）随$n = m^{2}$的变化。Jacobi、Gauss-Seidel 和带状 Cholesky 分解的工作量按$n^{2}$增长。最优 SOR、共轭梯度法和 IC(0) 按$n^{3/2}$增长。当$n = 16{,}384$时，快速迭代法的工作量约为 Cholesky 分解的四分之一，而且这一差距随$n$增大而扩大。

::: figure fig:itm-work {fig=c1-itm-work width=0.85}
在模型问题上把残差减少$10^{8}$所需的工作量$W$（单位为浮点运算）随$n = m^{2}$的变化（对数坐标），其中$m = 16, 32, 64, 128$。SOR、共轭梯度法和 IC(0) 的步数是实测的；Jacobi 和 Gauss-Seidel 的步数由谱半径预测。每步的代价为$6n$次浮点运算（Jacobi、Gauss-Seidel）、$8n$次（SOR）、$16n$次（共轭梯度法）或$26n$次（IC(0)）。带状 Cholesky 分解约需$n m^{2} + 4nm$次浮点运算。
:::

## 非对称系统

共轭梯度法需要一个对称正定矩阵，因此@prop:itm-pcg的证明也需要对称正定矩阵。微分方程中的对流项会使矩阵变得非对称。对于这类系统，最常用的方法是GMRES。

::: definition def:itm-gmres (GMRES（广义极小残差法）)
设$A$可逆。广义最小残差法（**GMRES**）选取向量$x_k$，它是 Krylov 子空间$\mathcal{K}_k(A, b)$中使残差$\lVert b - A x_k \rVert_2$最小的向量。
:::

::: lean def:itm-gmres
:::

GMRES 用 A2 卷中的 Arnoldi 过程@prop:nla-arnoldi为$\mathcal{K}_k(A, b)$构建标准正交基，然后求解一个小型最小二乘问题@saad1986。与共轭梯度法一样，它在精确算术下最多经过$n$步就结束，并且对$p \in \mathcal{P}_k$，它的残差满足$\min \lVert p(A) b \rVert_2$。与共轭梯度法不同，它没有短递推：第$k$步需要全部$k$个基向量，所以计算量和存储量都随$k$增长。实际使用时，通常每隔固定步数就重新启动它，而重新启动后的方法可能会停滞。

例：对正规矩阵$A$，GMRES 的残差满足$\lVert r_k \rVert_2 \le \min_{p \in \mathcal{P}_k} \max_i \lvert p(\lambda_i) \rvert \, \lVert b \rVert_2$。反例：对远离正规的矩阵，这一界一般不成立，而且特征值不能决定 GMRES 收敛的快慢@greenbaum1997。

::: check chk:itm-preconditioning
1. 为什么$M = A$能让预条件共轭梯度法一步结束？它为何毫无用处？
2. 对$\operatorname{diag}(1, 10, 100, 1000)$应用 Jacobi 预条件子时，$\hat{\kappa}$是多少？
3. 对于$n = 10^{6}$，经过 50 步后 GMRES 需要多少存储空间？
:::
