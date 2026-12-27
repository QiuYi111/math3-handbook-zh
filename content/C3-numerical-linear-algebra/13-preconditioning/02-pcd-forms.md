---
title: 预处理的三种方法
---

C1 为对称正定矩阵$A$定义了预条件子，并证明了：对任意分解$M = C C^{\mathsf T}$，PCG 就是$\hat{A} = C^{-1} A C^{-\mathsf T}$上的 CG（即@prop:itm-pcg，此处回顾）。我们不再证明这一点。我们补充第12章才能看清的内容：PCG 搜索的空间、其残差正交的内积，以及隐藏在其系数中的 Lanczos 矩阵。然后我们离开对称情形，考察当$M$位于左侧、右侧或两侧时，GMRES 最小化的是什么。

## 将PCG视为在另一个内积下的CG

::: proposition prop:pcd-pcg (PCG最小化的是什么)
设$A$和$M$为对称正定矩阵，且$x_k$、$r_k$、$\alpha_k$和$\beta_k$来自PCG递推公式@eq:itm-pcg，其中包含$x_0 = 0$。

1. $x_k$在集合$x \in \mathcal{K}_k(M^{-1} A, M^{-1} b)$上使$\lVert x^{*} - x \rVert_A$最小。
2. 对$i \ne j$，有$r_i^{\mathsf T} M^{-1} r_j = 0$。
3. 数字$\alpha_0, \dots, \alpha_{k - 1}$和$\beta_0, \dots, \beta_{k - 2}$通过@thm:cgm-lanczos-cg的公式给出$\hat{A}$的Lanczos矩阵$J_k$，且$J_k$的特征值位于$[\lambda_{\min}(M^{-1} A), \lambda_{\max}(M^{-1} A)]$。
:::

::: proof
写出$M = C C^{\mathsf T}$、$\hat{x}_k = C^{\mathsf T} x_k$和$\hat{r}_k = C^{-1} r_k$。由@prop:itm-pcg，$\hat{x}_k$是以$\hat{b} = C^{-1} b$为右端项的$\hat{A} y = \hat{b}$的CG迭代结果，而$\alpha_k$、$\beta_k$是它们的系数。

对于第一个命题，@thm:cgm-lanczos-cg和@prop:cgm-conjugate-directions说明$\hat{x}_k$在$y \in \mathcal{K}_k(\hat{A}, \hat{b})$上使$\lVert y^{*} - y \rVert_{\hat{A}}$最小。取$y = C^{\mathsf T} x$。则$\lVert y^{*} - y \rVert_{\hat{A}} = \lVert x^{*} - x \rVert_A$，与C1中的证明相同。又
$$ C^{-\mathsf T} \hat{A}^{j} \hat{b} = C^{-\mathsf T} ( C^{-1} A C^{-\mathsf T} )^{j} C^{-1} b = ( M^{-1} A )^{j} M^{-1} b , $$ {#eq:pcd-krylov-map}
所以 $C^{-\mathsf T}$将 $\mathcal{K}_k(\hat{A}, \hat{b})$映射到 $\mathcal{K}_k(M^{-1} A, M^{-1} b)$。

对于第二点，CG的残差是正交的（@thm:cgm-lanczos-cg第一部分说明它们是Lanczos向量的倍数）。所以 $0 = \hat{r}_i^{\mathsf T} \hat{r}_j = r_i^{\mathsf T} C^{-\mathsf T} C^{-1} r_j = r_i^{\mathsf T} M^{-1} r_j$。

对于第三部分，其系数正是CG在$\hat{A}$上的系数，因此@thm:cgm-lanczos-cg可逐字地适用于$\hat{A}$。$J_k = V_k^{\mathsf T} \hat{A} V_k$对正交归一化的$V_k$成立，所以它的特征值介于$\hat{A}$的最小与最大特征值之间。这些就是$M^{-1} A = C^{-\mathsf T} \hat{A} C^{\mathsf T}$的特征值。
:::

第三部分在实际应用中很有用。PCG 永远不会产生 $\hat{A}$，但运行之后三对角矩阵 $J_k$的计算成本为零，其极值特征值可以从内部估计 $\kappa(M^{-1} A)$。Go 语言包通过斯特姆计数实现这一过程，并将 @fig:pcd-kappa-h的值计算到相对误差低于 $2 \times 10^{-3}$。

::: algorithm alg:pcd-pcg (预条件共轭梯度法)
1. $x_0 \leftarrow 0$, $r_0 \leftarrow b$, $z_0 \leftarrow M^{-1} r_0$, $p_0 \leftarrow z_0$
2. 对$k = 0, 1, 2, \dots$进行迭代，直到$\lVert r_k \rVert \le \mathrm{tol} \, \lVert b \rVert$成立
3. | $q \leftarrow A p_k$, $\ \alpha_k \leftarrow r_k^{\mathsf T} z_k / p_k^{\mathsf T} q$
4. | $x_{k + 1} \leftarrow x_k + \alpha_k p_k$, $\ r_{k + 1} \leftarrow r_k - \alpha_k q$
5. | $z_{k + 1} \leftarrow M^{-1} r_{k + 1}$, $\ \beta_k \leftarrow r_{k + 1}^{\mathsf T} z_{k + 1} / r_k^{\mathsf T} z_k$
6. | $p_{k + 1} \leftarrow z_{k + 1} + \beta_k p_k$，并保留$\alpha_k$和$\beta_k$，用于$J_k$
:::

```go file=examples/C3/precond/precond.go region=pcg
n := len(b)
x = make([]float64, n)
r := append([]float64(nil), b...)
z := Minv(r)
p := append([]float64(nil), z...)
rz, nb := dot(r, z), norm(b)
res = []float64{1}
for k := 0; k < maxIter && res[k] > tol; k++ {
    q := A(p)
    a := rz / dot(p, q)
    for i := range x {
        x[i] += a * p[i]
        r[i] -= a * q[i]
    }
    res = append(res, norm(r)/nb)
    z = Minv(r) // the preconditioned residual
    rzNew := dot(r, z)
    bk := rzNew / rz
    for i := range p {
        p[i] = z[i] + bk*p[i]
    }
    rz = rzNew
    alpha, beta = append(alpha, a), append(beta, bk)
}
```

## 左、右与分割

对于非对称的$A$，不存在$\hat{A}$可以保持对称性，而且$M$有三种放置方法。

::: definition def:pcd-split (左预处理、右预处理和分裂预处理)
设$A$和$M = M_1 M_2$可逆。**左预处理**对$M^{-1} A x = M^{-1} b$应用Krylov方法。**右预处理**对$A M^{-1} u = b$应用Krylov方法，并返回$x = M^{-1} u$。**分裂预处理**对$M_1^{-1} A M_2^{-1} u = M_1^{-1} b$应用Krylov方法，并返回$x = M_2^{-1} u$。
:::

左预处理和右预处理分别是分裂形式中$M_2 = I$和$M_1 = I$的情形。PCG 是$M_1 = C$和$M_2 = C^{\mathsf T}$时的分裂形式。这种形式能保持对称的$A$仍然对称（@exr:pcd-split-symmetric）。矩阵$M^{-1} A$、$A M^{-1}$和$M_1^{-1} A M_2^{-1}$彼此相似，因此特征值相同。但对它们使用GMRES，得到的仍然不是同一种方法。

::: proposition prop:pcd-left-right-norms (GMRES 最小化什么)
从$u_0 = 0$出发，对@def:pcd-split的每种形式运行GMRES方法，令$x_k$为第$k$次迭代映射回$x$的结果。在三种形式中，$x_k$均位于$\mathcal{K}_k(M^{-1} A, M^{-1} b)$内。左预处理在该空间上最小化$\lVert M^{-1} (b - A x) \rVert_2$。右预处理最小化$\lVert b - A x \rVert_2$。分裂预处理最小化$\lVert M_1^{-1} (b - A x) \rVert_2$。
:::

::: proof
对$G u = c$进行GMRES迭代，最小化$\lVert c - G u \rVert_2$在$u \in \mathcal{K}_k(G, c)$上的值（@def:itm-gmres）。取分裂形式，即$G = M_1^{-1} A M_2^{-1}$和$c = M_1^{-1} b$，其中包含$x = M_2^{-1} u$。然后
$$ c - G u = M_1^{-1} (b - A x) , \qquad M_2^{-1} G^{j} c = ( M^{-1} A )^{j} M^{-1} b , $$
第二个等号成立，是因为$M_2^{-1} M_1^{-1} = M^{-1}$，并且可以把各因子$M_2^{-1} M_1^{-1} A$重新组合。所以$M_2^{-1}$将$\mathcal{K}_k(G, c)$映射到$\mathcal{K}_k(M^{-1} A, M^{-1} b)$上，所最小化的范数为$\lVert M_1^{-1} (b - A x) \rVert_2$。左形式取$M_1 = M$，右形式取$M_1 = I$。
:::

所以，三种形式在同一个空间中搜索，只在范数上不同。GMRES 通常选用右预处理。它的残差范数是真实残差范数，因此停止准则的含义与字面一致。左预处理的迭代可能在$\lVert M^{-1} r \rVert$很小时停止，而此时$\lVert r \rVert$最多可大出$\lVert M \rVert$。这两种范数最多相差$\kappa(M)$倍；当$M$接近$A$时，这个倍数会很大，所以左预处理的停止准则可能产生误导（@exr:pcd-left-right）。

## 灵活的GMRES

右预处理还有另一用途。在带有右预处理的GMRES方法中，Arnoldi过程在$A M^{-1}$上进行，迭代向量为$x_k = M^{-1} V_k y_k$。Saad注意到，可以存储$z_j = M^{-1} v_j$代替，并让预处理算子随$j$变化[@saad1993]。

::: definition def:pcd-flexible-gmres (灵活的GMRES)
设$M_1, M_2, \dots$可逆。**灵活GMRES**先计算$z_j = M_j^{-1} v_j$，再像 Arnoldi 方法那样把$A z_j$对$v_1, \dots, v_j$正交化。这样得到$A Z_k = V_{k + 1} \tilde{H}_k$，其中$Z_k = [z_1, \dots, z_k]$。它取$x_k = Z_k y_k$，其中$y_k$使$\lVert \beta e_1 - \tilde{H}_k y \rVert_2$最小，且$\beta = \lVert b \rVert_2$。
:::

由于$b - A Z_k y = V_{k + 1} (\beta e_1 - \tilde{H}_k y)$成立，且$V_{k + 1}$是正交归一化的，所以$x_k$在$z_1, \dots, z_k$的张成空间上最小化真实残差。这个张成空间不再是Krylov空间，代价是除了$V_{k + 1}$之外还要存储$Z_k$。

::: algorithm alg:pcd-fgmres (灵活的GMRES)
1. $\gamma_1 \leftarrow \lVert b \rVert$, $v_1 \leftarrow b / \gamma_1$
2. 对于$j = 1, 2, \dots$
3. | $z_j \leftarrow M_j^{-1} v_j$, $\ w \leftarrow A z_j$
4. | 将$w$对$v_1, \dots, v_j$正交化：得到$\tilde{H}_k$的第$j$列，以及$v_{j + 1}$
5. | 对第$j$列应用$G_1, \dots, G_{j - 1}$，然后像@alg:gmr-gmres中那样选择$G_j$
6. | 若 $\lvert \gamma_{j + 1} \rvert \le \mathrm{tol} \cdot \lVert b \rVert$，退出循环
7. 解$R_k y = (g_1, \dots, g_k)^{\mathsf T}$，再令$\ x_k \leftarrow Z_k y$
:::

关键在于，$M_j^{-1}$可以是任意的内层求解器。@fig:pcd-flexible使用一个对流扩散矩阵：$h^2$乘以$-u_{xx} - u_{yy} + 40 (u_x + u_y)$在$31 \times 31$网格上的中心差分矩阵。使用@sec:pcd-incomplete的固定预条件子 ILU(0) 时，GMRES 需要 15 步。内层求解器使用 5 步 ILU(0) 预条件的 GMRES 时，灵活 GMRES 需要 5 个外层步。内层使用 5 步普通 GMRES 时，需要 19 步，仍远低于不使用预条件子时 GMRES 的 68 步。

::: figure fig:pcd-flexible {fig=c3-pcd-flexible width=0.85}
固定预处理子 ILU(0) 的 GMRES（15 步达到$10^{-8}$），以及预处理子为 5 步内嵌 GMRES 的灵活 GMRES：内嵌 GMRES 使用 ILU(0) 时需 5 个外层步，不使用预条件子时需 19 个外层步。矩阵是$31 \times 31$网格上的对流扩散矩阵，$w = 40$。
:::

::: check chk:pcd-forms
1. 在哪个内积下，PCG的残差是正交的？
2. 哪种预处理方式使GMRES最小化真实残差范数？
3. 灵活GMRES存储什么，而带右预处理的GMRES可以重新计算这些量？
:::
