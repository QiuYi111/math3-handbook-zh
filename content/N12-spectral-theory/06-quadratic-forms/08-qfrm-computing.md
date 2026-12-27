---
title: 用形式计算
---

由@thm:qfrm-representation的第1部分，$9.6397238440$等于$\inf \{ q_U(u) : u \in Q_U, \ \lVert u \rVert = 1 \}$。$Q_U$中简单函数的下确界是一个上界，无需描述$D(-\Delta_U)$。

## 线性元

设$U$为 L 形区域，且$\ell = 1/m$。直线$x = j \ell$和$y = k \ell$把$U$切成正方形，从左下到右上的对角线再把它们切成三角形。设$V_\ell$为$\mathbb{R}^2$上的连续函数，在每个三角形上是线性的，且在$U$外为$0$，其基函数为帽子函数$\varphi_p$，在一个内网格点$p$处取$1$，在其余内网格点处取$0$。

每个$u \in V_\ell$都属于$Q_U$。在三角形$T$上，$u$的梯度是常向量$g_T$；对$\psi \in C_c^\infty(\mathbb{R}^2)$，由散度定理得
$$ \int u \, \partial_i \psi = \sum_T \Big( \int_{\partial T} u \psi \nu_i \, dS - \int_T g_{T,i} \psi \Big) . $$
两条内边上的项相互抵消，且$u = 0$在$\partial U$上成立。所以$u$的弱梯度在$T$上为$g_T$（$u \in H^1(\mathbb{R}^2)$），且由@lem:qfrm-lattice的第2部分有$u \in Q_U$。对$u = \sum_p x_p \varphi_p$，
$$ q_U(u) = x^T K x , \quad \lVert u \rVert^2 = x^T M x , \qquad K_{pq} = \int \nabla \varphi_p \cdot \nabla \varphi_q , \quad M_{pq} = \int \varphi_p \varphi_q . $$
在顶点为$(0, 0)$、$(\ell, 0)$、$(\ell, \ell)$的三角形上，帽函数$1 - x/\ell$、$(x - y)/\ell$、$y/\ell$的梯度分别为$(-1, 0)/\ell$、$(1, -1)/\ell$、$(0, 1)/\ell$，面积为$\ell^2/2$。对该网格点周围的六个三角形求和，得到五点格式：
$$ (K x)_p = 4 x_p - x_E - x_W - x_N - x_S , \qquad (M x)_p = \frac{\ell^2}{2} x_p + \frac{\ell^2}{12} (x_E + x_W + x_N + x_S + x_{NE} + x_{SW}) , $$
其中$E$、$W$、$N$、$S$是$p$的四个邻居，$NE$、$SW$位于对角线上，$x = 0$在$\partial U$上。质量矩阵由$\int_T \varphi_p \varphi_q = \frac{|T|}{12} (1 + \delta_{pq})$得到。

## 递减的上界

$K x = \lambda M x$的最小特征值$\lambda_\ell$是$x^T K x / x^T M x$的最小值，所以
$$ \lambda_\ell = \min_{u \in V_\ell, \, u \ne 0} \frac{q_U(u)}{\lVert u \rVert^2} \ge \lambda_1 , $$
因为$V_\ell \subset Q_U$。将$\ell$减半，每个三角形分成四个，所以$V_\ell \subset V_{\ell/2}$，$\lambda_{\ell/2} \le \lambda_\ell$。这些界收敛到$\lambda_1$：对$\psi \in C_c^\infty(U)$，取函数$I_\ell \psi \in V_\ell$在网格点上的值等于$\psi$，则$\lVert \nabla (\psi - I_\ell \psi) \rVert_\infty \le C \ell \lVert D^2 \psi \rVert_\infty$，所以$\limsup \lambda_\ell \le q_U(\psi) / \lVert \psi \rVert^2$，并且$C_c^\infty(U)$是形式的核。第9章对第$k$个特征值也作了同样的处理。

::: algorithm alg:qfrm-fem-eigen (用有限元求第一个特征值)
1. 输入：网格宽度$\ell = 1/m$，容差$\tau$
2. 标出$U$内的网格点；向量定义在这些点上，在其他点上为$0$
3. 设$x = (1, \dots, 1)$和$\lambda = \infty$
4. 重复：缩放$x$使$x^T M x = 1$，并令$\rho = x^T K x$
5. 若$|\lambda - \rho| < \tau \rho$，返回$\rho$和$x$；否则设置$\lambda = \rho$
6. 用共轭梯度法从$x / \lambda$出发解$K y = M x$，并令$x = y$
:::

这是以$K^{-1} M$为算子的反迭代，其最大特征值是$1 / \lambda_\ell$；共轭梯度法只需计算差分格式的矩阵乘法。由于$K^{-1}$和$M$的元素都$\ge 0$，佩龙-弗罗贝尼乌斯定理给出第一个特征向量$e \ge 0$，满足$e \ne 0$。于是对$x = (1, \dots, 1)$，有$e^T M x > 0$，所以$e$不与初始向量在$M$意义下正交。每一步把特征向量的误差缩小为原来的$\lambda_\ell / \lambda_{2,\ell}$倍，对L形区域约为$9.64 / 15.20$。

```go file=examples/N12/forms/forms.go region=inverse
for it := 0; it < 500; it++ {
    g.Mass(x, mx)
    s := math.Sqrt(dot(x, mx))
    for i := range x {
        x[i] /= s
        mx[i] /= s
    }
    g.Stiff(x, kx)
    rq := dot(x, kx) // x^T M x = 1
    if math.Abs(lambda-rq) < tol*rq {
        return rq, x
    }
    lambda = rq
    // solve K y = M x, starting from x / lambda
    y := make([]float64, n)
    for i := range y {
        y[i] = x[i] / lambda
    }
    g.CG(mx, y, 1e-10)
    x = y
}
```

## 角点使收敛变慢

表格给出`examples/N12/forms`在L形区域和单位正方形上的结果，第一个特征值为$2\pi^2 \approx 19.73921$（@ex:qfrm-box）。收敛阶为$\log_2 \big( (\lambda_{4\ell} - \lambda_{2\ell}) / (\lambda_{2\ell} - \lambda_\ell) \big)$，不需要精确值。

| $\ell$ | L形：$\lambda_\ell$ | 误差 | 收敛阶 | 正方形：$\lambda_\ell$ | 误差 | 收敛阶 |
| --- | --- | --- | --- | --- | --- | --- |
| $1/8$ | $9.91655$ | $0.27683$ | | $20.50555$ | $0.76634$ | |
| $1/16$ | $9.72837$ | $0.08865$ | | $19.92979$ | $0.19058$ | |
| $1/32$ | $9.66982$ | $0.03009$ | $1.68$ | $19.78679$ | $0.04758$ | $2.01$ |
| $1/64$ | $9.65042$ | $0.01069$ | $1.59$ | $19.75110$ | $0.01189$ | $2.00$ |
| $1/128$ | $9.64366$ | $0.00393$ | $1.52$ | $19.74218$ | $0.00297$ | $2.00$ |

在正方形上，误差按$\ell^2$衰减。在L形区域上，收敛阶趋于角点的阶$\frac43$（@fig:qfrm-fem）。特征值的误差约为特征函数到$V_\ell$的能量距离的平方。在角点附近，边长为$\ell$的三角形上的线性函数与$r^{2/3} \sin \frac{2\theta}3$的能量距离为$\ell^{2/3}$。

::: figure fig:qfrm-fem {fig=n12-qfrm-fem width=0.95}
(a) L形区域上宽度为 $\ell = \frac14$ 的网格，其内部包含 $33$ 个网格点，位于 $U$ 内。 (b) L形区域和单位正方形上，误差 $\lambda_\ell - \lambda_1$ 对 $\ell$ 的对数坐标图，斜率为 $\frac43$ 和 $2$。
:::

::: check chk:qfrm-computing
1. 为什么表中所有$\lambda_\ell$都大于精确值，而且每列向下递减？
2. 计算网格中一个三角形的刚度矩阵，并验证对角线两端的帽函数不耦合。
:::
