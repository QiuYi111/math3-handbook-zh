---
title: 具有两个Krylov空间的方法
---

由 @thm:gmr-faber-manteuffel 可知，对一般矩阵使用短递推的方法无法最小化误差的范数。本节的方法放弃最小化目标。它们用 $A^{\mathsf T}$ 构造第二个 Krylov 子空间，以保持三项递推。

## Lanczos 双正交化

设 $v_1$ 和 $w_1$ 满足 $w_1^{\mathsf T} v_1 \ne 0$。**Lanczos 双正交化**构造 $v_j \in \mathcal{K}_j(A, v_1)$ 和 $w_j \in \mathcal{K}_j(A^{\mathsf T}, w_1)$，使得当 $i \ne j$ 时 $w_i^{\mathsf T} v_j = 0$。每个新的 $v_{j + 1}$ 是 $A v_j$ 减去 $v_j$ 和 $v_{j - 1}$ 的倍数，每个 $w_{j + 1}$ 是 $A^{\mathsf T} w_j$ 减去 $w_j$ 和 $w_{j - 1}$ 的倍数。较早的项消失：当 $i < j - 1$ 时，$w_i^{\mathsf T} A v_j = (A^{\mathsf T} w_i)^{\mathsf T} v_j = 0$，因为 $A^{\mathsf T} w_i$ 是 $w_1, \dots, w_{i + 1}$ 的线性组合。如同 Arnoldi 关系（@thm:arn-arnoldi-relation），
$$ A V_k = V_{k + 1} \tilde{T}_k , $$ {#eq:gmr-two-sided}
其中 $\tilde{T}_k$ 是三对角矩阵，但现在不对称。$V_k$ 的列不相互正交。当 $w_{j + 1}^{\mathsf T} v_{j + 1} = 0$ 时过程中断，而两个向量都不为 0。前瞻版本可以跨过大多数这类中断 [@freund1991]。

## BiCG（双共轭梯度法）

::: definition def:gmr-bicg (BiCG（双共轭梯度法）)
设 $\tilde{r}_0$ 满足 $\tilde{r}_0^{\mathsf T} r_0 \ne 0$。**双共轭梯度法**（BiCG）取 $x_k \in x_0 + \mathcal{K}_k(A, r_0)$，使得 $r_k \perp \mathcal{K}_k(A^{\mathsf T}, \tilde{r}_0)$。
:::

当 $A$ 对称正定且 $\tilde{r}_0 = r_0$ 时，这就是共轭梯度法。一般情况下，它取 $x_k = x_0 + V_k y$，其中 $T_k y = \beta e_1$，这是 FOM 的类似方法。共轭梯度法的耦合递推也同样适用 [@fletcher1976]。

::: algorithm alg:gmr-bicg (BiCG（双共轭梯度法）)
1. $r_0 \leftarrow b - A x_0$；选择$\tilde{r}_0$，常常$\tilde{r}_0 = r_0$；$\ p_0 \leftarrow r_0$，$\tilde{p}_0 \leftarrow \tilde{r}_0$
2. 对于$k = 0, 1, \dots$
3. | $\alpha_k \leftarrow \tilde{r}_k^{\mathsf T} r_k / \tilde{p}_k^{\mathsf T} A p_k$
4. | $x_{k + 1} \leftarrow x_k + \alpha_k p_k$, $\ r_{k + 1} \leftarrow r_k - \alpha_k A p_k$, $\ \tilde{r}_{k + 1} \leftarrow \tilde{r}_k - \alpha_k A^{\mathsf T} \tilde{p}_k$
5. | $\beta_k \leftarrow \tilde{r}_{k + 1}^{\mathsf T} r_{k + 1} / \tilde{r}_k^{\mathsf T} r_k$
6. | $p_{k + 1} \leftarrow r_{k + 1} + \beta_k p_k$, $\ \tilde{p}_{k + 1} \leftarrow \tilde{r}_{k + 1} + \beta_k \tilde{p}_k$
:::

一步需要一次与 $A$ 的矩阵向量乘积、一次与 $A^{\mathsf T}$ 的矩阵向量乘积，以及约 $14 n$ 次运算。BiCG 可能以两种方式失败：$\tilde{r}_k^{\mathsf T} r_k = 0$，即双正交化中断；或 $\tilde{p}_k^{\mathsf T} A p_k = 0$，此时 $T_{k + 1}$ 奇异，Galerkin 迭代点 $x_{k + 1}$ 不存在。在这样的点附近，残差可能增大多倍。

## QMR、CGS 和 BiCGSTAB

QMR，即 Freund 和 Nachtigal 提出的**准最小残差法**，像 GMRES 处理 Arnoldi 关系那样处理 @eq:gmr-two-sided [@freund1991]。它取 $x_k = x_0 + V_k y_k$，其中 $y_k$ 使准残差 $\lVert \beta e_1 - \tilde{T}_k y \rVert$ 最小。所用旋转和更新与 MINRES 相同，因此递推是短的。若 $v_j$ 的范数为 1，则 $\lVert V_{k + 1} \rVert \le \sqrt{k + 1}$，所以
$$ \lVert r_k \rVert \le \sqrt{k + 1} \, \min_y \lVert \beta e_1 - \tilde{T}_k y \rVert . $$
准残差不增大，实际残差在实践中的变化是平滑的。

::: algorithm alg:gmr-qmr (不带前瞻的 QMR)
1. $\gamma_1 \leftarrow \lVert r_0 \rVert$, $v_1 \leftarrow r_0 / \gamma_1$, $w_1 \leftarrow v_1$, $d_0 = d_{-1} \leftarrow 0$
2. 对于$k = 1, 2, \dots$
3. | 若 $w_k^{\mathsf T} v_k = 0$，停止：中断
4. | 双正交化的一步：形成 $\tilde{T}_k$ 的第 $k$ 列，并计算范数为 1 的 $v_{k + 1}$、$w_{k + 1}$
5. | @alg:gmr-minres 的第 4 到第 6 行，用 $\tilde{T}_k$ 的第 $k$ 列代替 $(\beta_{k - 1}, \alpha_k, \beta_k)$
:::

一步需要一次与 $A$ 的矩阵向量乘积和一次与 $A^{\mathsf T}$ 的矩阵向量乘积。Go 函数 `QMR` 执行这些步骤，并返回准残差 $\lvert \gamma_{k + 1} \rvert$。

BiCG 需要 $A^{\mathsf T}$，而它可能无法获得。它的残差是 $\varphi_k(A) r_0$，其中 $\varphi_k \in \mathcal{P}_k^0$，其系数只用内积 $\tilde{r}_0^{\mathsf T} q(A) r_0$，这里 $q$ 是两个 BiCG 多项式的乘积。Sonneveld 的 CGS 直接计算 $\varphi_k(A)^2 r_0$，每步需要两次与 $A$ 的矩阵向量乘积 [@sonneveld1989]。它通常比 BiCG 收敛快一倍，但也会把残差的波动平方。Van der Vorst 的 **BiCGSTAB** 改用 $r_k = \psi_k(A) \varphi_k(A) r_0$，其中 $\psi_k(z) = (1 - \omega_1 z) \cdots (1 - \omega_k z)$，每个 $\omega_j$ 都使自己那一步的残差最小 [@vandervorst1992]。

::: algorithm alg:gmr-bicgstab (BiCGSTAB（稳定化的双共轭梯度法）)
1. $r_0 \leftarrow b - A x_0$, $\hat{r} \leftarrow r_0$, $p_0 \leftarrow r_0$
2. 对于$k = 0, 1, \dots$
3. | $v \leftarrow A p_k$, $\ \alpha \leftarrow \hat{r}^{\mathsf T} r_k / \hat{r}^{\mathsf T} v$, $\ s \leftarrow r_k - \alpha v$
4. | $t \leftarrow A s$, $\ \omega \leftarrow t^{\mathsf T} s / t^{\mathsf T} t$
5. | $x_{k + 1} \leftarrow x_k + \alpha p_k + \omega s$, $\ r_{k + 1} \leftarrow s - \omega t$
6. | $\beta \leftarrow (\hat{r}^{\mathsf T} r_{k + 1} / \hat{r}^{\mathsf T} r_k)(\alpha / \omega)$, $\ p_{k + 1} \leftarrow r_{k + 1} + \beta (p_k - \omega v)$
:::

@fig:gmr-bicg 在一个问题上比较了四种方法。要把残差降低 $10^{-6}$，GMRES 需要 46 次矩阵向量乘积，BiCGSTAB 需要 76 次，QMR 需要 104 次，BiCG 需要 106 次。BiCG 的残差先升到 $300 \lVert b \rVert$ 以上，再下降，QMR 则平滑地呈现同样的趋势。GMRES 用的矩阵向量乘积最少，但它的存储量和计算量随 $k$ 增长。

::: figure fig:gmr-bicg {fig=c3-gmr-bicg width=0.85}
BiCG、QMR、BiCGSTAB 和全 GMRES 用于 $20 \times 20$ 网格、参数 $w = 20$ 的对流扩散矩阵，横轴为与 $A$ 或 $A^{\mathsf T}$ 的矩阵向量乘积次数。对于 QMR，曲线表示真实残差。
:::

## 如何选择

- 对称正定：共轭梯度法。
- 对称不定：MINRES。
- 非对称矩阵，收敛速度快或存储空间充足：GMRES，最稳妥的选择。
- 非对称、收敛慢、存储空间小：GMRES($m$)、BiCGSTAB 或 QMR。它们中没有一种在所有问题上都最优。Nachtigal、Reddy 和 Trefethen 对 GMRES、CGN 和 CGS 证明了这一点 [@nachtigal1992]。

预处理比在这些方法之间作选择更重要（C1，@sec:itm-preconditioning）。

## GMRES 在浮点运算中

使用修正 Gram-Schmidt 时，Arnoldi 向量会像 Lanczos 向量一样失去正交性（@sec:arn-finite）。对 GMRES 来说这没有坏处。设 $\varepsilon_{\mathrm{mach}}$ 为机器精度。

::: theorem thm:gmr-mgs-stable (帕吉、罗佐尔尼克和斯特拉科什)
设$A$是非奇异的，且$\varepsilon_{\mathrm{mach}} \, \kappa(A) \, n^{c}$足够小，使得对某个适度常数$c$成立。在浮点运算中，使用修改的Gram-Schmidt方法的GMRES算法，在某一步$k \le n$处计算出一个$x_k$，其范数意义上的反向误差为
$$ \frac{\lVert b - A x_k \rVert}{\lVert b \rVert + \lVert A \rVert \lVert x_k \rVert} \le \pi(n) \, \varepsilon_{\mathrm{mach}} , $$
其中$\pi(n)$是关于$n$的低次多项式。
:::

所以 MGS-GMRES 是向后稳定的 [@paige2006]。只有当向后误差达到舍入误差的水平时，正交性才会丧失。在此之前，真实残差遵循$\lvert \gamma_{k + 1} \rvert$。在此之后，$\lvert \gamma_{k + 1} \rvert$持续下降，但真实残差仍保持在$\varepsilon_{\mathrm{mach}} \lVert A \rVert \lVert x \rVert$的水平。

::: check chk:gmr-bicg
1. 为什么包含$w_i$、$i < j - 1$的项在双正交化过程中会消失？
2. 说出 BiCG 的两种中断。
3. BiCGSTAB 为何不需要与$A^{\mathsf T}$相乘？
:::
