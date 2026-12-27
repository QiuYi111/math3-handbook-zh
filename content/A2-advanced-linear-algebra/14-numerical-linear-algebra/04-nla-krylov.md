---
title: Krylov方法
---

科学与工程中的矩阵往往又大又稀疏：$n$是$10^6$，每行只有少数几个非零元素。于是$Av$只需$n$的几倍次运算，而稠密分解需要$n^3$次运算，而且会把矩阵填满。Krylov 方法只通过乘积$Av$来使用$A$，并在这些乘积产生的向量张成的空间中寻找解。

::: definition def:nla-krylov-subspace (Krylov 子空间)
设$A$为一个$n \times n$矩阵，且$b \neq 0$。阶数为$k$的**Krylov子空间**是
$$ \mathcal{K}_k(A, b) = \operatorname{span} \{ b, Ab, A^2 b, \dots, A^{k - 1} b \} . $$
:::

::: lean def:nla-krylov-subspace
:::

向量$A^j b$会像幂法那样转向主特征向量，因此它们是不好的基。Arnoldi 方法[@arnoldi1951]改用 Gram-Schmidt 过程构造正交归一基：$q_1 = b / \lVert b \rVert_2$，对$j = 1, 2, \dots$依次取$w = A q_j$，对$i \le j$取$h_{ij} = q_i^{\mathsf T} w$，再取$w \leftarrow w - \sum_{i \le j} h_{ij} q_i$、$h_{j + 1, j} = \lVert w \rVert_2$和$q_{j + 1} = w / h_{j + 1, j}$。

::: proposition prop:nla-arnoldi (阿诺德关系) {lean="none: this library has only the last claim on the eigenvalues, not the Arnoldi relation itself"}
若 Arnoldi 方法运行$k$步，并且对所有$j < k$都有$h_{j + 1, j} \neq 0$，则$q_1, \dots, q_k$是$\mathcal{K}_k(A, b)$的正交归一基。令$Q_k = [q_1 \cdots q_k]$，并记$k \times k$上赫森伯格矩阵$H_k = (h_{ij})$，则
$$ A Q_k = Q_k H_k + h_{k + 1, k} \, q_{k + 1} e_k^{\mathsf T} , \qquad H_k = Q_k^{\mathsf T} A Q_k . $$ {#eq:nla-arnoldi}
若$h_{k + 1, k} = 0$，则$\mathcal{K}_k(A, b)$在$A$下不变，且$H_k$的每一个特征值都是$A$的特征值。
:::

::: proof
向量组由Gram-Schmidt构造法保证是正交归一的。若$q_j \in \mathcal{K}_j$，则$A q_j \in \mathcal{K}_{j + 1}$，因此由归纳法得$q_{j + 1} \in \mathcal{K}_{j + 1}$，且$k$个正交归一向量构成$\mathcal{K}_k$的基。矩阵@eq:nla-arnoldi的第$j$列是该方法的直线$h_{j + 1, j} q_{j + 1} = A q_j - \sum_{i \le j} h_{ij} q_i$。将@eq:nla-arnoldi左乘以$Q_k^{\mathsf T}$，并利用$Q_k^{\mathsf T} q_{k + 1} = 0$得到$H_k = Q_k^{\mathsf T} A Q_k$。若$h_{k + 1, k} = 0$，则$A Q_k = Q_k H_k$，所以$\mathcal{K}_k$保持不变，而$H_k y = \theta y$给出$A (Q_k y) = \theta Q_k y$。
:::

$H_k$的特征值称为瑞茨值。它们近似$A$的特征值，最先近似的是谱边缘的特征值。

## Lanczos 方法

若$A$对称，则$H_k = Q_k^{\mathsf T} A Q_k$既对称又是上赫森伯格矩阵，因此是三对角矩阵。令$\alpha_j = h_{jj}$，$\beta_j = h_{j + 1, j}$。于是 Arnoldi 方法中的求和只剩两项，且
$$ \beta_j q_{j + 1} = A q_j - \alpha_j q_j - \beta_{j - 1} q_{j - 1} . $$ {#eq:nla-lanczos}
这个三项递推关系就是 C. Lanczos [@lanczos1950]的方法（@exr:nla-lanczos-from-arnoldi）。每一步只需一次乘积$Aq_j$和两个先前的向量。在浮点运算中，随着瑞茨值收敛，$q_j$会失去正交性，并出现已收敛值的重复副本。当`reorth`被设置时，下面的代码会把每个新向量再对之前所有向量正交化一次，代价更高，但能保持基的正交归一性。

```go file=examples/A2/lanczos/lanczos.go region=lanczos
for j := 0; j < k; j++ {
    w := make([]float64, n)
    for i := range a {
        w[i] = dot(a[i], q)
    }
    size := math.Sqrt(dot(w, w))
    al := dot(w, q)
    for i := range w {
        w[i] -= al*q[i] + b*prev[i]
    }
    if reorth {
        for _, u := range basis {
            d := dot(w, u)
            for i := range w {
                w[i] -= d * u[i]
            }
        }
    }
    alpha = append(alpha, al)
    b = math.Sqrt(dot(w, w))
    if j == k-1 || b <= 1e-12*size { // beta is 0 up to rounding
        break
    }
    beta = append(beta, b)
    prev = q
    q = make([]float64, n)
    for i := range q {
        q[i] = w[i] / b
    }
    basis = append(basis, q)
}
```

三对角矩阵$T_k$是$T_{k + 1}$的左上角子块，因此由@cor:man-interlacing可知其特征值交错。最大的Ritz值随$k$增大趋近于$\lambda_{\max}$，最小的则趋近于$\lambda_{\min}$（@exr:nla-ritz-bounds）。@fig:nla-ritz-values显示极值最先趋于稳定。

::: figure fig:nla-ritz-values {fig=a2-nla-ritz-values width=0.95}
对$k = 1, \dots, 20$而言，$k$步Lanczos迭代得到的Ritz值。矩阵是一个102阶对角矩阵：100个特征值均匀分布在$[0, 2]$上，另有两个特征值位于$2.5$和$3$（右侧的刻度标记）。位于$3$和$2.5$处的Ritz值与真实特征值在$k = 20$时精确到十位有效数字一致，而位于$[0, 2]$内部的Ritz值仍在变化。
:::

## 共轭梯度法

设$A$是对称正定矩阵，且$x = A^{-1} b$。A-范数$\lVert v \rVert_A = (v^{\mathsf T} A v)^{1/2}$是一个范数，因为$A$是正定的。M. Hestenes 和 E. Stiefel 提出的**共轭梯度法**[@hestenes1952]从$x_0 = 0$、$r_0 = p_0 = b$出发，对$k = 0, 1, \dots$，当$r_k \neq 0$时计算
$$ \alpha_k = \frac{r_k^{\mathsf T} r_k}{p_k^{\mathsf T} A p_k} , \quad x_{k + 1} = x_k + \alpha_k p_k , \quad r_{k + 1} = r_k - \alpha_k A p_k , \quad \beta_k = \frac{r_{k + 1}^{\mathsf T} r_{k + 1}}{r_k^{\mathsf T} r_k} , \quad p_{k + 1} = r_{k + 1} + \beta_k p_k . $$ {#eq:nla-cg}
在 Go 代码中，该循环每步需要一次与$A$的乘积和两次内积：

```go file=examples/A2/cg/cg.go region=cg
for k := 1; k <= maxSteps && math.Sqrt(rr) > stop; k++ {
    for i := range a {
        ap[i] = dot(a[i], p)
    }
    alpha := rr / dot(p, ap) // the step that minimizes the A-norm of the error along p
    for i := range x {
        x[i] += alpha * p[i]
        r[i] -= alpha * ap[i]
    }
    rrNew := dot(r, r)
    beta := rrNew / rr // makes the next direction A-orthogonal to p
    for i := range p {
        p[i] = r[i] + beta*p[i]
    }
    rr = rrNew
    res = append(res, math.Sqrt(rr))
    if visit != nil {
        visit(k, x)
    }
}
```

::: theorem thm:nla-cg-optimal (共轭梯度法最小化误差。) {lean="none: the proof needs the orthogonality of the residuals of conjugate gradients by an induction on the steps, and it is long"}
若$r_0, \dots, r_{k - 1} \neq 0$，则$x_k$是$\mathcal{K}_k(A, b)$中唯一使$\lVert x - y \rVert_A$在$y \in \mathcal{K}_k(A, b)$上取最小值的向量。残差$r_0, \dots, r_k$相互正交，因此对某个$k \le n$有$r_k = 0$，进而得$x_k = x$。
:::

::: proof
我们对$k$作归纳：(a) $\mathcal{K}_k = \operatorname{span}\{p_0, \dots, p_{k - 1}\} = \operatorname{span}\{r_0, \dots, r_{k - 1}\}$和$x_k \in \mathcal{K}_k$；(b) $r_k^{\mathsf T} r_j = 0$对$j < k$成立；(c) $p_k^{\mathsf T} A p_j = 0$对$j < k$成立。(a) 由@eq:nla-cg得出，因为$r_k = r_{k - 1} - \alpha_{k - 1} A p_{k - 1}$和$p_k = r_k + \beta_{k - 1} p_{k - 1}$。又由 (b) 得$p_k^{\mathsf T} r_k = r_k^{\mathsf T} r_k > 0$，所以有$p_k \neq 0$，且$\alpha_k$存在。

对 (b)，$r_k^{\mathsf T} r_j = r_{k - 1}^{\mathsf T} r_j - \alpha_{k - 1} p_{k - 1}^{\mathsf T} A r_j$。若$j < k - 1$，则两项均为 0：第一项由归纳假设得，第二项由 (c) 可得，因为$r_j$属于$p_j$和$p_{j - 1}$的张成空间。若$j = k - 1$，则由 (c) 得$p_{k - 1}^{\mathsf T} A r_{k - 1} = p_{k - 1}^{\mathsf T} A p_{k - 1}$，且$\alpha_{k - 1}$的选取使该差值为 0。对 (c)，$p_k^{\mathsf T} A p_j = r_k^{\mathsf T} A p_j + \beta_{k - 1} p_{k - 1}^{\mathsf T} A p_j$。若$j < k - 1$，则由 (b)，$A p_j = (r_j - r_{j + 1}) / \alpha_j$与$r_k$正交，且第二项由归纳假设为 0。若$j = k - 1$，则第一项为$-r_k^{\mathsf T} r_k / \alpha_{k - 1}$，第二项为$+r_k^{\mathsf T} r_k / \alpha_{k - 1}$。

现在设$e_k = x - x_k$。则$A e_k = b - A x_k = r_k$，由 (a) 和 (b)，它与$\mathcal{K}_k$正交。对$y \in \mathcal{K}_k$，式$\lVert x - y \rVert_A^2 = \lVert e_k + (x_k - y) \rVert_A^2$中的交叉项为$2 (x_k - y)^{\mathsf T} r_k = 0$。因此有$\lVert x - y \rVert_A^2 = \lVert e_k \rVert_A^2 + \lVert x_k - y \rVert_A^2$，它在$y = x_k$处取最小值。$\mathbb{R}^n$中至多有$n$个向量相互正交，所以存在某个$r_k$满足$k \le n$等于 0。
:::

该定理把方法的速度转化为一个关于多项式的问题。向量$y \in \mathcal{K}_k$是次数小于$k$的多项式$q$作用下的$q(A) b$，于是$x - y = p(A) x$，其中$p(t) = 1 - t q(t)$。将$x$按$A$的正交特征向量展开，得到$\lVert p(A) x \rVert_A \le \max_i \lvert p(\lambda_i) \rvert \, \lVert x \rVert_A$。切比雪夫多项式使$[\lambda_{\min}, \lambda_{\max}]$上的最大值很小（@exr:nla-cg-chebyshev），取$\kappa = \lambda_{\max} / \lambda_{\min}$时得到
$$ \lVert x - x_k \rVert_A \le \min_{p(0) = 1, \ \deg p \le k} \ \max_i \lvert p(\lambda_i) \rvert \, \lVert x \rVert_A \le 2 \left( \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \right)^{k} \lVert x \rVert_A . $$ {#eq:nla-cg-bound}

所以大约每$\sqrt{\kappa}$步增加一位有效数字，而最速下降法大约每$\kappa$步增加一位。只有$m$个不同特征值的矩阵至多需要$m$步，因为存在一个次数为$m$的$p$，它在所有这些特征值处都为零。@fig:nla-cg-convergence将此界与实际误差作了比较。实际中，用一个预条件子$M$求解$M^{-1} A x = M^{-1} b$，使$\kappa$较小；这是 C3 的内容。

::: figure fig:nla-cg-convergence {fig=a2-nla-cg-convergence width=0.95}
共轭梯度法相对于步数$k$的 A-范数误差。矩阵是300阶对角矩阵，特征值均匀分布在$[1, \kappa]$上，分别取$\kappa = 10$和$\kappa = 1000$。虚线表示界限@eq:nla-cg-bound。对$\kappa = 1000$，误差在后面的步骤中下降得比界限快，因为该界限只用到谱的两端。
:::

::: check chk:nla-krylov
1. 对$4 \times 4$移位矩阵$A$求$\mathcal{K}_3(A, e_1)$，其中$A e_j = e_{j + 1}$，$A e_4 = 0$。
2. 当$A$是对称矩阵时，为何 Arnoldi 方法的 Hessenberg 矩阵是三对角的？
3. 由@eq:nla-cg-bound，当$\kappa = 10^4$时，大约需要多少步共轭梯度法能使精度增加 10 位？
:::
