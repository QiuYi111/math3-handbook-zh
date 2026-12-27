---
title: 计算谱测度
---

向量 \(x\) 的谱测度由其矩确定：$m_k = \langle x, A^k x \rangle = \int \lambda^k \, d\mu_x$，因为多项式在$C(\sigma(A))$中稠密。只需乘积$A v$的矩。对$-\Delta$和$\delta_0$，这些矩都是整数。

::: algorithm alg:spbd-moments (谱测度的矩)
1. 一种计算$A v$的方法，一个向量$x$和一个数$k$
2. 设 $v = x$
3. 对于$j = 0, \dots, k$：设$m_j = \langle x, v \rangle$和$v = A v$
4. 返回 $m_0, \dots, m_k$
:::

```go file=examples/N12/spectralmeasure/spectralmeasure.go region=moments
for j := 0; j <= k; j++ {
    m[j] = u[l] // <delta_0, A^j delta_0>
    for i := 1; i < 2*l; i++ {
        v[i] = 2*u[i] - u[i-1] - u[i+1] // (A u)(n) = 2u(n) - u(n-1) - u(n+1)
    }
    u, v = v, u
}
```

向量$A^j \delta_0$被支持在$[-j, j]$中，因此一个包含$2k + 3$个元素的窗口是精确的，且其元素最多为$4^j$，所以64位整数对$k \le 30$是精确的。输出是$1, 2, 6, 20, 70, 252, \dots$，即中心二项式数$\binom{2k}{k}$。为了理解这一点，将$A = 2 - S - S^{-1} = -S^{-1} (1 - S)^2$以移位$S$的形式写出。则$A^k = (-1)^k S^{-k} (1 - S)^{2k}$，而$S^0$的系数是$(-1)^k$倍于$S^k$在$(1 - S)^{2k}$中的系数$(-1)^k \binom{2k}{k}$。所以
$$ \int_0^4 \lambda^k \, \frac{d\lambda}{\pi \sqrt{\lambda (4 - \lambda)}} = \binom{2k}{k} . $$ {#eq:spbd-central-binomial}
这些测试验证了$k \le 30$。不过矩法恢复测度效果很差：从测度到其矩的映射病态，Hankel矩阵$(m_{i+j})$的条件数指数增长。Lanczos过程改用标准正交向量。

## Lanczos过程

对$x, A x, A^2 x, \dots$作Gram-Schmidt正交化，得到标准正交向量$q_1, q_2, \dots$，其前$j$个张成Krylov子空间$\operatorname{span} \{x, \dots, A^{j-1} x\}$。由于$A$自伴，对$i + 1 < j$有$\langle q_i, A q_j \rangle = \langle A q_i, q_j \rangle = 0$，因为$A q_i$属于$q_1, \dots, q_{i+1}$的张成空间。所以$A q_j$只是$q_{j-1}, q_j, q_{j+1}$的组合：
$$ A q_j = \beta_{j-1} q_{j-1} + \alpha_j q_j + \beta_j q_{j+1} , $$ {#eq:spbd-three-term}
其中$\alpha_j = \langle q_j, A q_j \rangle$为实数且$\beta_j > 0$。用$Q_N = (q_1, \dots, q_N)$和三对角Jacobi矩阵$J_N$（对角线上为$\alpha_1, \dots, \alpha_N$，两侧为$\beta_1, \dots, \beta_{N-1}$），上式可写为
$$ A Q_N = Q_N J_N + \beta_N q_{N+1} e_N^T . $$ {#eq:spbd-lanczos-matrix}
$q_j$ 是 $\mathcal{H}_x$ 在 @sec:spbd-multiplication 中的循环子空间的一个正交归一基，且在此基下，$A$ 限制在 $\mathcal{H}_x$ 上构成无限雅可比矩阵。

::: algorithm alg:spbd-lanczos (带完全重正交化的Lanczos过程)
1. 输入：一种计算$A v$的方法，一个向量$x \ne 0$，以及步数$N$
2. 设 $q_1 = x / \lVert x \rVert$
3. 对$j = 1, \dots, N$：设$w = A q_j$和$\alpha_j = \langle q_j, w \rangle$；从$w$中减去它在$q_1, \dots, q_j$方向上的分量，重复两次；若$j < N$，则设$\beta_j = \lVert w \rVert$，若$\beta_j = 0$则终止并出现分解，并设$q_{j+1} = w / \beta_j$
4. 返回 $\alpha_1, \dots, \alpha_N$ 和 $\beta_1, \dots, \beta_{N-1}$
:::

```go file=examples/N12/spectralmeasure/spectralmeasure.go region=lanczos
for j := 0; j < n; j++ {
    q = append(q, append([]float64(nil), v...))
    a(v, w) // w = A q_j
    alpha = append(alpha, dot(v, w))
    // subtract from w its components along q_1, ..., q_j, twice (full Gram-Schmidt);
    // in exact arithmetic this leaves A q_j - alpha_j q_j - beta_{j-1} q_{j-1}
    for pass := 0; pass < 2; pass++ {
        for _, p := range q {
            c := dot(p, w)
            for i := range w {
                w[i] -= c * p[i]
            }
        }
    }
    if j == n-1 {
        break
    }
    b := norm(w)
    if b < 1e-13*math.Max(1, math.Abs(alpha[j])) {
        return alpha, beta, ErrBreakdown
    }
    beta = append(beta, b)
    for i := range v {
        v[i] = w[i] / b
    }
}
```

在精确算术中，只需减去$q_{j-1}$和$q_j$。在浮点运算中，$q_j$会失去正交性，已收敛的特征值的副本会出现在$J_N$中。把所有先前的向量重复减两次，需要$O(N^2)$次内积，并使它们在舍入误差内保持正交。出现分解意味着$\mathcal{H}_x$的维数为$j$，因此$\mu_x$有$j$个原子。

::: proposition prop:spbd-gauss-quadrature (Lanczos 过程得到高斯法则)
设$\lVert x \rVert = 1$，并设$N$步过程运行不出分解。则
$$ \langle x, p(A) x \rangle = \langle e_1, p(J_N) e_1 \rangle = \sum_{k=1}^{N} w_k \, p(\theta_k) $$ {#eq:spbd-gauss}
对每个次数不超过$2N - 1$的多项式$p$。这里，$\theta_k$是$J_N$的特征值，$w_k = |v_k(1)|^2$是其单位特征向量$v_k$第一个分量的平方。
:::

::: proof
设$r_N = A q_N - \alpha_N q_N - \beta_{N-1} q_{N-1}$。则$A Q_N = Q_N J_N + r_N e_N^T$，且$r_N$与$q_1, \dots, q_N$正交。若$r_N \ne 0$，它就是$\beta_N q_{N+1}$。若$r_N = 0$，Krylov 子空间在$A$下不变，下面的论证照原样成立。首先，$A^j x = Q_N J_N^j e_1$对$j \le N - 1$成立。这对$j = 0$成立，因为$x = q_1$。若它对$j \le N - 2$成立，则$A^{j+1} x = Q_N J_N^{j+1} e_1 + r_N e_N^T J_N^j e_1$，且$e_N^T J_N^j e_1 = 0$，因为$J_N^j$中没有距对角线超过$j$个位置的元素。对$j = N - 1$作同样的计算，得到$A^N x = Q_N J_N^N e_1 + c \, r_N$，其中$c$是某个数。现在令$a \le N - 1$和$b \le N$。由于$Q_N^* Q_N = I$，且$r_N$与$Q_N$的值域正交，
$$ \langle x, A^{a+b} x \rangle = \langle A^a x, A^b x \rangle = \langle Q_N J_N^a e_1, Q_N J_N^b e_1 \rangle = \langle e_1, J_N^{a+b} e_1 \rangle . $$
所有不超过$2N - 1$的次数都是这样的$a + b$。式@eq:spbd-gauss的第二个等号是$J_N = \sum_k \theta_k v_k v_k^T$。
:::

所以节点$\theta_k$和权重$w_k$是$\mu_x$的高斯法则，按 Golub 和 Welsch 提出的方法 [@golub1969] 由$J_N$算出。该法则是$N$个原子的离散测度，其前$2N$个矩与$\mu_x$相同，是谱测度的有限版本。

::: example ex:spbd-lanczos-laplacian
对于$-\Delta$和$\delta_0$，$q_1 = \delta_0$和$A q_1 = 2 \delta_0 - (\delta_1 + \delta_{-1})$，因此$\alpha_1 = 2$、$\beta_1 = \sqrt 2$和$q_2 = -(\delta_1 + \delta_{-1}) / \sqrt 2$。继续下去，对$j \ge 2$有$q_j = (-1)^{j-1} (\delta_{j-1} + \delta_{1-j}) / \sqrt 2$、$\alpha_j = 2$和$\beta_j = 1$。$J_N$的特征值是节点$2 - 2 \cos \frac{(2k - 1)\pi}{2N}$，权重为$\frac1N$，即反正弦律的高斯-切比雪夫法则（@fig:spbd-quadrature）。测试在$N = 5, 10, 20$时以$10^{-12}$的精度检验这些节点和权重，并在$k < 2N$时检验该法则给出的$\binom{2k}{k}$的相对误差为$10^{-12}$。
:::

::: figure fig:spbd-quadrature {fig=n12-spbd-quadrature width=0.95}
Lanczos 过程对$-\Delta$和$\delta_0$经过$N = 5$、$10$和$20$步后的高斯节点，位于反正弦密度下方的三行中。每个节点带有权重$\frac1N$，并且节点像密度那样向$0$和$4$聚集。
:::

::: pitfall
权重$w_k$不是$\mu_x$赋给任何集合的质量。该法则与$\mu_x$的矩匹配到$2N - 1$次，而不是匹配其分布函数的值。对反正弦律，该法则的函数$\lambda \mapsto \mu_x((-\infty, \lambda])$是一个阶梯函数，台阶高度为$\frac1N$，只在$O(\frac1N)$的误差内接近真实函数。
:::

::: check chk:spbd-computing
1. 求$A = \operatorname{diag}(1, 2, 3)$和$x = (1, 1, 1) / \sqrt 3$的$\alpha_1$和$\beta_1$。
2. Lanczos 过程对$A = \operatorname{diag}(1, 1, 2)$和$x = (1, 1, 1)$经过多少步出现分解？
:::
