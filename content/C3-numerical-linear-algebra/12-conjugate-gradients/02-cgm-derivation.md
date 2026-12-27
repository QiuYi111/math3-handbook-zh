---
title: 由 Lanczos 方法得到 CG
---

C1 将共轭梯度法介绍为一种比最速下降法更好的方法，A2 用归纳法证明了它的最优性。这里我们从第 10 章的 Lanczos 过程推出这一方法。这个推导解释了短递推是怎么来的，并且顺带给出了一次 CG 运行的 Lanczos 矩阵。

## 能量范数

::: definition def:cgm-energy-norm (能量范数)
设$A$为对称正定矩阵。向量$x$的**能量范数**，又称 **A-范数**，为$\lVert x \rVert_A = (x^{\mathsf T} A x)^{1/2}$。它来自内积$\langle x, y \rangle_A = x^{\mathsf T} A y$。
:::

这个名字来自力学。对于$f(x) = \tfrac12 x^{\mathsf T} A x - b^{\mathsf T} x$，即离散弹性系统的能量，有$2(f(x) - f(x^{*})) = \lVert x - x^{*} \rVert_A^{2}$。所以让$\lVert x - x^{*} \rVert_A$变小，就是让能量变小，而且我们不需要知道$x^{*}$就能做到。

::: definition def:cgm-conjugate (共轭方向)
若$p^{\mathsf T} A q = 0$，则称两个向量$p$和$q$为 **A-共轭**，也就是说，它们在$\langle \cdot , \cdot \rangle_A$中正交。若非零向量$p_0, \dots, p_{k - 1}$两两 A-共轭，则称它们为**共轭方向**。
:::

共轭方向线性无关，就像任何正交向量组一样。沿共轭方向在能量范数下做最小化，可以分解成若干一维问题分别求解。

::: proposition prop:cgm-conjugate-directions (沿共轭方向最小化)
设$p_0, \dots, p_{k - 1}$为共轭方向，$x_0$为向量，且
$$ x_{j + 1} = x_j + \alpha_j p_j , \qquad \alpha_j = \frac{p_j^{\mathsf T} r_j}{p_j^{\mathsf T} A p_j} , \qquad r_j = b - A x_j . $$
则$x_k$在$x_0 + \operatorname{span} \{ p_0, \dots, p_{k - 1} \}$上使$\lVert x^{*} - x \rVert_A$最小。
:::

::: proof
$\lVert x^{*} - x_0 - \sum_j c_j p_j \rVert_A$的最小化问题是$e_0 = x^{*} - x_0$在 A 正交意义下的投影，其中$c_j = p_j^{\mathsf T} A e_0 / p_j^{\mathsf T} A p_j$，这是因为$p_j$在$\langle \cdot , \cdot \rangle_A$中正交。又因为$A e_j = r_j$且$e_j = e_0 - \sum_{i < j} \alpha_i p_i$，由共轭性得$p_j^{\mathsf T} r_j = p_j^{\mathsf T} A e_j = p_j^{\mathsf T} A e_0$。所以对每个$j$都有$\alpha_j = c_j$。
:::

问题是如何以较低代价得到共轭方向。在$\langle \cdot , \cdot \rangle_A$中做 Gram-Schmidt 正交化需要用到之前所有方向。Lanczos 过程表明，用两个向量就够了。

## Galerkin 条件与 Lanczos 过程

对$A$从$v_1 = b / \lVert b \rVert$出发运行 Lanczos 过程（@def:arn-lanczos）。本章中$T_k$表示切比雪夫多项式，所以我们用$J_k$表示 Lanczos 矩阵，它的对角元为$\delta_1, \dots, \delta_k$，紧邻对角线的元素为$\eta_1, \dots, \eta_{k - 1}$。字母$\alpha$和$\beta$留作 CG 的系数。Lanczos 关系@eq:arn-lanczos-relation写为
$$ A V_k = V_k J_k + \eta_k v_{k + 1} e_k^{\mathsf T} . $$ {#eq:cgm-lanczos}
$J_k = V_k^{\mathsf T} A V_k$是正定的，因为$y^{\mathsf T} J_k y = \lVert V_k y \rVert_A^{2}$。

Galerkin 条件要求$x_k \in \mathcal{K}_k(A, b)$，其中残差$r_k = b - A x_k$与$\mathcal{K}_k(A, b)$正交。取$x_k = V_k y_k$时，这就是$V_k^{\mathsf T} (b - A V_k y_k) = 0$，即
$$ J_k y_k = \lVert b \rVert e_1 , \qquad r_k = - \eta_k (e_k^{\mathsf T} y_k) \, v_{k + 1} . $$ {#eq:cgm-galerkin}
这里$e_1$和$e_k$是单位向量，不是误差向量。第二个公式由@eq:cgm-lanczos和$b = \lVert b \rVert V_k e_1$得到。所以每个残差都是某个 Lanczos 向量的倍数，且各残差相互正交。

Galerkin 向量是最优的。令$d \in \mathcal{K}_k$。则$x^{*} - (x_k + d) = e_k - d$，且$d^{\mathsf T} A e_k = d^{\mathsf T} r_k = 0$，所以
$$ \lVert e_k - d \rVert_A^{2} = \lVert e_k \rVert_A^{2} + \lVert d \rVert_A^{2} . $$ {#eq:cgm-pythagoras}
$\lVert x^{*} - x \rVert_A$在$x \in \mathcal{K}_k$上的最小值在$d = 0$处取得，且只在该处取得。这就是@thm:nla-cg-optimal，这里由 Galerkin 条件再次证明了它。

## 由$L D L^{\mathsf T}$得到短递推

每一步都重新求解$J_k y_k = \lVert b \rVert e_1$需要用到整个$V_k$。$J_k$的因式分解可以避免这一点。

::: theorem thm:cgm-lanczos-cg (由 Lanczos 方法得到 CG)
设$A$为对称正定矩阵，$b \ne 0$，并让从$b / \lVert b \rVert$出发的 Lanczos 过程不停顿地运行$k$步。设$x_j$是由@eq:cgm-galerkin对$j \le k$和$x_0 = 0$得到的 Galerkin 向量。

1. $x_j$和$r_j = b - A x_j$就是@alg:cgm-cg中的量，即 Hestenes 和 Stiefel 的方法，并且$r_j = (-1)^j \lVert r_j \rVert v_{j + 1}$。
2. $J_k$的元素为$\delta_1 = 1/\alpha_0$，以及对$1 \le j < k$的$\delta_{j + 1} = 1/\alpha_j + \beta_{j - 1}/\alpha_{j - 1}$和$\eta_j = \sqrt{\beta_{j - 1}}/\alpha_{j - 1}$。
:::

::: proof
我们证明第一部分；第二部分是@exr:cgm-lanczos-cg。由于$J_k$正定，有$J_k = L_k D_k L_k^{\mathsf T}$，其中$L_k$为单位下双对角矩阵，$D_k$为对角元为正的对角矩阵。$J_k$的前$(k - 1) \times (k - 1)$阶子块为$J_{k - 1}$，所以$L_{k - 1}$和$D_{k - 1}$分别是$L_k$和$D_k$的前主子块。

设$P_k = V_k L_k^{-\mathsf T}$的列为$\tilde p_1, \dots, \tilde p_k$。则$P_k^{\mathsf T} A P_k = L_k^{-1} J_k L_k^{-\mathsf T} = D_k$，所以$\tilde p_j$是共轭方向。$V_k = P_k L_k^{\mathsf T}$的第$k$列为$\tilde p_k = v_k - l_{k - 1} \tilde p_{k - 1}$，其中$l_{k - 1}$是$L_k$中第$k - 1$列对角线下的元素。所以$P_{k - 1}$是$P_k$的第一部分。

接下来，有$x_k = V_k J_k^{-1} \lVert b \rVert e_1 = P_k z_k$，其中$z_k = D_k^{-1} L_k^{-1} \lVert b \rVert e_1$。由于$L_k$是下三角矩阵，$z_k$的前$k - 1$个分量为$z_{k - 1}$。因此对$z_k$的最后一个分量$\zeta_k$有$x_k = x_{k - 1} + \zeta_k \tilde p_k$。

由@eq:cgm-galerkin可知，$v_k$是$r_{k - 1}$的倍数，且$\tilde p_k = v_k - l_{k - 1} \tilde p_{k - 1}$。将$\tilde p_k$缩放为$p_{k - 1}$，使$r_{k - 1}$的系数为 1。于是存在某个数$\beta_{k - 2}$使$p_{k - 1} = r_{k - 1} + \beta_{k - 2} p_{k - 2}$成立，存在某个$\alpha_{k - 1}$使$x_k = x_{k - 1} + \alpha_{k - 1} p_{k - 1}$成立，且$r_k = r_{k - 1} - \alpha_{k - 1} A p_{k - 1}$。

这两个数由正交性得到。由$r_k^{\mathsf T} r_{k - 1} = 0$得$\alpha_{k - 1} = \lVert r_{k - 1} \rVert^{2} / r_{k - 1}^{\mathsf T} A p_{k - 1}$，由共轭性得$r_{k - 1}^{\mathsf T} A p_{k - 1} = p_{k - 1}^{\mathsf T} A p_{k - 1}$。由$p_k^{\mathsf T} A p_{k - 1} = 0$和$A p_{k - 1} = (r_{k - 1} - r_k)/\alpha_{k - 1}$得$\beta_{k - 1} = \lVert r_k \rVert^{2} / \lVert r_{k - 1} \rVert^{2}$。这些就是@alg:cgm-cg中的公式。残差的符号属于@exr:cgm-lanczos-cg的一部分。
:::

::: algorithm alg:cgm-cg (共轭梯度法)
1. $x_0 \leftarrow 0$, $r_0 \leftarrow b$, $p_0 \leftarrow b$
2. 对$k = 0, 1, 2, \dots$重复，直到$\lVert r_k \rVert \le \mathrm{tol} \, \lVert b \rVert$
3. | $q \leftarrow A p_k$, $\ \alpha_k \leftarrow \lVert r_k \rVert^{2} / p_k^{\mathsf T} q$
4. | $x_{k + 1} \leftarrow x_k + \alpha_k p_k$, $\ r_{k + 1} \leftarrow r_k - \alpha_k q$
5. | $\beta_k \leftarrow \lVert r_{k + 1} \rVert^{2} / \lVert r_k \rVert^{2}$, $\ p_{k + 1} \leftarrow r_{k + 1} + \beta_k p_k$
:::

每一步需要一次与$A$的乘法、两个内积和三次更新，除乘法外约需$10 n$次浮点运算。它存储四个向量。Go 函数`CG`保存$\alpha_k$和$\lVert r_k \rVert^{2}$，@sec:cgm-finite需要这两个量。

```go file=examples/C3/cg/cg.go region=cg
for k := 0; k < maxIter && rr[k] > stop; k++ {
    if iterates != nil {
        iterates(k, x)
    }
    q := A(p)
    a := rr[k] / dot(p, q)
    axpy(a, p, x)
    axpy(-a, q, r)
    alpha = append(alpha, a)
    rr = append(rr, dot(r, r))
    beta := rr[k+1] / rr[k]
    for i := range p {
        p[i] = r[i] + beta*p[i]
    }
}
```

Hestenes 和 Stiefel 用新的残差 [@hestenes1952] 构造每一个共轭方向。@fig:cgm-conjugate展示了共轭性在平面中带来的差别。

::: figure fig:cgm-conjugate {fig=c3-cgm-conjugate width=0.85}
$f(x) = \tfrac12 x^{\mathsf T} A x$的等值线对应$A = R \operatorname{diag}(1, 8) R^{\mathsf T}$，其中$R$是旋转$30$度的旋转矩阵，所以$\kappa = 8$。从最坏的起点出发，最速下降法走之字形，每步把能量范数缩小$7/9$倍，所以达到$10^{-3}$需要 28 步，即@fig:itm-zigzag中的之字形路径。CG 沿两个共轭方向两步就到达最小值。
:::

::: check chk:cgm-derivation
1. 为什么$J_k$是正定的？这对 Galerkin 向量为什么重要？
2. 证明在@alg:cgm-cg中有$p_k^{\mathsf T} r_k = \lVert r_k \rVert^{2}$。
3. 在平面中，为什么无论从哪里出发，CG 都在两步后结束？
:::
