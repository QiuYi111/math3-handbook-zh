---
title: CG 用于最小二乘问题
---

设$A$是实$m \times n$矩阵，且列满秩，$x_{\mathrm{LS}}$是$\min_x \lVert b - A x \rVert$的解。正规方程$A^{\mathsf T} A x = A^{\mathsf T} b$的系数矩阵是对称正定矩阵，所以可用共轭梯度法（CG）求解。对于大型稀疏$A$，我们从不显式构造$A^{\mathsf T} A$，而是乘以$A$和$A^{\mathsf T}$。

## CGNR 和 CGNE

::: definition def:cgm-cgnr (CGNR（共轭梯度法求解正规方程）)
**CGNR**，也称**CGLS**，是把@alg:cgm-cg应用于$A^{\mathsf T} A x = A^{\mathsf T} b$，从$x_0 = 0$出发，其中每个乘积$A^{\mathsf T} A p$都按$A^{\mathsf T} (A p)$计算，并且更新残差$r_k = b - A x_k$，而不是更新$A^{\mathsf T} r_k$。
:::

由@eq:cgm-pythagoras可知，$x_k$在$\mathcal{K}_k(A^{\mathsf T} A, A^{\mathsf T} b)$上最小化$\lVert x - x_{\mathrm{LS}} \rVert_{A^{\mathsf T} A} = \lVert A (x - x_{\mathrm{LS}}) \rVert$。由于$b - A x_{\mathrm{LS}}$与$A$的像空间正交，
$$ \lVert b - A x \rVert^{2} = \lVert b - A x_{\mathrm{LS}} \rVert^{2} + \lVert A (x - x_{\mathrm{LS}}) \rVert^{2} , $$ {#eq:cgm-ls-pythagoras}
所以CGNR在该空间上最小化残差范数。CGNE把共轭梯度法应用于$A A^{\mathsf T} y = b$，并令$x = A^{\mathsf T} y$，适用于$A$行满秩的相容方程组；它最小化的是误差$\lVert x - x^{*} \rVert$。

::: algorithm alg:cgm-cgls (CGLS（共轭梯度法求解最小二乘问题）)
1. $x_0 \leftarrow 0$, $r_0 \leftarrow b$, $s_0 \leftarrow A^{\mathsf T} b$, $p_0 \leftarrow s_0$
2. 其中$k = 0, 1, 2, \dots$
3. | $q \leftarrow A p_k$, $\ \alpha_k \leftarrow \lVert s_k \rVert^{2} / \lVert q \rVert^{2}$
4. | $x_{k + 1} \leftarrow x_k + \alpha_k p_k$, $\ r_{k + 1} \leftarrow r_k - \alpha_k q$, $\ s_{k + 1} \leftarrow A^{\mathsf T} r_{k + 1}$
5. | $\beta_k \leftarrow \lVert s_{k + 1} \rVert^{2} / \lVert s_k \rVert^{2}$, $\ p_{k + 1} \leftarrow s_{k + 1} + \beta_k p_k$
:::

代价是条件数。

::: proposition prop:cgm-cgnr-rate (CGNR的收敛速率)
设 $\kappa = \kappa(A) = \sigma_{\max}(A)/\sigma_{\min}(A)$。则 CGNR 满足
$$ \lVert A (x_k - x_{\mathrm{LS}}) \rVert \le 2 \Bigl( \frac{\kappa - 1}{\kappa + 1} \Bigr)^{k} \lVert A x_{\mathrm{LS}} \rVert . $$
:::

::: proof
$A^{\mathsf T} A$的特征值是$A$的奇异值的平方，所以$\kappa(A^{\mathsf T} A) = \kappa^{2}$，并且$\sqrt{\kappa(A^{\mathsf T} A)} = \kappa$。对@cor:cgm-kappa-bound取$e_0 = x_{\mathrm{LS}}$应用。
:::

所以CGNR的收敛速率与$\kappa(A)^{2}$的CG相同，它大约需要$\kappa(A)$步；而对于条件数同为$\kappa$的对称正定矩阵，CG只需$\sqrt{\kappa}$步。

## LSQR（最小二乘QR法）

C. C. Paige 和 M. A. Saunders 依据 Golub 和 Kahan 的双对角化方法，在其 Lanczos 形式下构造了一种方法，得到相同的迭代点[@paige1982]。第5章通过反射把$A$化为双对角形式（@thm:svdc-golub-kahan）。这里的双对角矩阵是通过与$A$和$A^{\mathsf T}$相乘逐列构造的。Paige 和 Saunders 用$\alpha_j$和$\beta_j$表示它的元素；在本章中，这两个字母已用于CG，所以我们改用$\mu_j$和$\nu_j$。

令$\nu_1 u_1 = b$，$\mu_1 v_1 = A^{\mathsf T} u_1$，并对$j \ge 1$
$$ \nu_{j + 1} u_{j + 1} = A v_j - \mu_j u_j , \qquad \mu_{j + 1} v_{j + 1} = A^{\mathsf T} u_{j + 1} - \nu_{j + 1} v_j , $$ {#eq:cgm-gkl}
其中选取每个$\mu_j, \nu_j > 0$，以使其所对应的向量成为单位向量。在精确算术中，$u_j$是正交归一的，$v_j$也是正交归一的，并且
$$ A V_k = U_{k + 1} B_k , $$ {#eq:cgm-gkl-relation}
其中$B_k$是下双对角矩阵，大小为$(k + 1) \times k$，对角线元素为$\mu_1, \dots, \mu_k$，其下方元素为$\nu_2, \dots, \nu_{k + 1}$（@exr:cgm-lsqr-cgls）。

::: definition def:cgm-lsqr (LSQR（最小二乘QR法）)
**LSQR** 使用 $x_k = V_k y_k$，其中 $y_k$最小化 $\lVert \nu_1 e_1 - B_k y \rVert$。它通过在每一步更新的Givens旋转来求解这个小问题，与第11章中GMRES的方法相同。
:::

由@eq:cgm-gkl-relation和$b = \nu_1 U_{k + 1} e_1$得$\lVert b - A V_k y \rVert = \lVert \nu_1 e_1 - B_k y \rVert$。因此 LSQR 在$V_k$的张成空间上最小化残差。

::: theorem thm:cgm-lsqr-cgls (LSQR 和 CGLS 一致)
设$A$具有满列秩，且两个过程均不会在步骤$k$之前终止。在精确算术中，LSQR与CGLS的第$k$次迭代相等：两者都是$\lVert b - A x \rVert$在$\mathcal{K}_k(A^{\mathsf T} A, A^{\mathsf T} b)$上的唯一最小化解。
:::

::: proof
对于CGLS，这是@eq:cgm-ls-pythagoras。对于LSQR，$v_1$是$A^{\mathsf T} b$的倍数，而@eq:cgm-gkl给出$A^{\mathsf T} A v_j = \mu_{j + 1} \nu_{j + 1} v_{j + 1} + (\mu_j^{2} + \nu_{j + 1}^{2}) v_j + \mu_j \nu_j v_{j - 1}$，这是一个三阶递推关系。因此，$v_j$是$A^{\mathsf T} A$从$A^{\mathsf T} b$出发的Lanczos向量，且$V_k$张成$\mathcal{K}_k(A^{\mathsf T} A, A^{\mathsf T} b)$。LSQR在相同空间上最小化$\lVert b - A x \rVert$。该最小值是唯一的，因为$x \mapsto A x$是一一对应的，且残差平方范数关于$A x$是严格凸函数。
:::

旋转只需每步几个数字。

::: algorithm alg:cgm-lsqr (LSQR（最小二乘QR法）)
1. $\nu_1 u_1 \leftarrow b$, $\ \mu_1 v_1 \leftarrow A^{\mathsf T} u_1$, $\ x \leftarrow 0$, $\ w \leftarrow v_1$, $\ \bar\rho \leftarrow \mu_1$, $\ \bar\varphi \leftarrow \nu_1$
2. 对所有$k = 1, 2, \dots$
3. | 求 $u_{k + 1}, \nu_{k + 1}, v_{k + 1}, \mu_{k + 1}$ 由 @eq:cgm-gkl
4. | $\rho \leftarrow (\bar\rho^{2} + \nu_{k + 1}^{2})^{1/2}$, $\ c \leftarrow \bar\rho/\rho$, $\ s \leftarrow \nu_{k + 1}/\rho$
5. | $\varphi \leftarrow c \bar\varphi$, $\ \bar\varphi \leftarrow s \bar\varphi$, $\ \bar\rho \leftarrow -c \mu_{k + 1}$
6. | $x \leftarrow x + (\varphi/\rho) w$, $\ w \leftarrow v_{k + 1} - (s \mu_{k + 1}/\rho) w$
:::

```go file=examples/C3/cg/cg.go region=lsqr
for k := 0; k < maxIter; k++ {
    Av := A(v) // the next pair of Golub-Kahan vectors
    for i := range u {
        u[i] = Av[i] - alpha*u[i]
    }
    beta = norm(u)
    if beta > 0 {
        for i := range u {
            u[i] /= beta
        }
    }
    Atu := At(u)
    for i := range v {
        v[i] = Atu[i] - beta*v[i]
    }
    alpha = norm(v)
    if alpha > 0 {
        for i := range v {
            v[i] /= alpha
        }
    }
    rho := math.Hypot(rhoBar, beta) // the rotation that removes beta
    c, s := rhoBar/rho, beta/rho
    theta := s * alpha
    rhoBar = -c * alpha
    phi := c * phiBar
    phiBar = s * phiBar
    axpy(phi/rho, w, x)
    for i := range w {
        w[i] = v[i] - theta/rho*w[i]
    }
    xs = append(xs, append([]float64(nil), x...))
    if alpha == 0 || beta == 0 {
        break
    }
}
```

在浮点运算中，这些方法有所不同。@fig:cgm-lsqr分别用 LSQR、CGLS 以及在显式构造的矩阵$A^{\mathsf T} A$上运行 CG 来求解$100 \times 50$问题（对其有$\kappa(A) = 1000$）。三种方法在第60步之前的结果相差不超过6%。误差降到$10^{-6}$以下所需步数：LSQR 为第259步，CGLS 为第300步，显式构造$A^{\mathsf T} A$时为第314步。到第400步时，误差分别为$8.6 \cdot 10^{-14}$、$2.7 \cdot 10^{-12}$和$1.8 \cdot 10^{-11}$。显式构造$A^{\mathsf T} A$会引入舍入误差，而原问题$A$没有这些误差；由于 LSQR 的正交步骤，它的误差损失最少。

::: figure fig:cgm-lsqr {fig=c3-cgm-lsqr width=0.85}
相对误差$\lVert x_k - x_{\mathrm{LS}} \rVert / \lVert x_{\mathrm{LS}} \rVert$随迭代步数的变化，分别对应 LSQR、CGLS（虚线）和显式构造$A^{\mathsf T} A$后运行的 CG，所用为奇异值$10^{-3j/49}$的$100 \times 50$矩阵。三条曲线到第60步为止一致，之后分离。
:::

::: check chk:cgm-normal
1. CGNR 为何最小化残差范数而非仅 $\lVert A (x - x_{\mathrm{LS}}) \rVert$？
2. 对于$\kappa(A) = 10$和$\varepsilon = 10^{-6}$，@prop:cgm-steps给出 CGNR 需要多少步？
3. 为什么$B_k^{\mathsf T} B_k$是三对角矩阵？
:::
