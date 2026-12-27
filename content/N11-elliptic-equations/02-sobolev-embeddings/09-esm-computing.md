---
title: 计算常数
---

## 径向函数之比

对于径向函数，索伯列夫不等式中的两个范数都是关于$r$的积分。我们要比较许多函数，其中一些衰减很慢。代换$r = e^s$有两方面作用。第一，被积函数在直线两侧都呈指数衰减。第二，缩放$u(r) \to u(tr)$变成了$s$的平移。因此，在$s$上等步长的规则对所有尺度一视同仁。

::: algorithm alg:esm-radial-quotient (径向函数之比)
输入：径向函数$u(r)$及其导数$u'(r)$，数$n$和$p < n$，步长$\frac1m$和一个界$s_0$。输出：$\lVert u \rVert_{L^{p^*}} / \lVert \nabla u \rVert_{L^p}$。对满足$|i| \le m s_0$的点$r = e^{i/m}$，把$r^n |u(r)|^{p^*}$和$r^n |u'(r)|^p$分别相加。把两个和都乘以$\frac1m$，再乘以单位球的面积$n \omega_n$，然后分别开根。
:::

```go file=examples/N11/embeddings/embeddings.go region=quotient
// RadialQuotient returns the norm of u in L^{p*}(R^n) divided by the norm of
// its gradient in L^p(R^n), for 1 <= p < n. It uses r = e^s and the
// trapezoidal rule in s with the step 1/m on [-span, span].
func RadialQuotient(u Radial, n int, p float64, m int, span float64) float64 {
    d := float64(n)
    q := d * p / (d - p)
    steps := int(span) * m
    var top, bottom float64
    for i := -steps; i <= steps; i++ {
        r := math.Exp(float64(i) / float64(m))
        w := math.Pow(r, d) / float64(m) // r^{n-1} dr = r^n ds
        top += w * math.Pow(math.Abs(u.U(r)), q)
        bottom += w * math.Pow(math.Abs(u.DU(r)), p)
    }
    area := d * BallVolume(n) // the area of the unit sphere
    return math.Pow(area*top, 1/q) / math.Pow(area*bottom, 1/p)
}
```

取$m = 16$和$s_0 = 40$时，程序对满足$n = 3, 4, 5$的极值函数求得$0.42726$、$0.31219$和$0.25983$。这与@eq:esm-best-constant在小数点后九位相符。在$\mathbb{R}^3$中，其他函数给出的值更小：

| 函数 | 商 | 函数 | 商 |
| --- | --- | --- | --- |
| $(1 + r^2)^{-1/2}$ | $0.42726$ | $(1 + r^{3/2})^{-1}$ | $0.42103$ |
| $(1 + r^2)^{-0.45}$ | $0.42599$ | $(1 + r^3)^{-1}$ | $0.37361$ |
| $(1 + r^2)^{-1}$ | $0.40619$ | $e^{-r}$ | $0.39421$ |
| $(1 + r^2)^{-3}$ | $0.37242$ | $e^{-r^2}$ | $0.35003$ |

这个比值不敏感：另外七个函数中有四个与最大值的差距在$10$个百分点以内。该函数及其缩放版本给出的数值相同，误差不超过$10^{-9}$。

## 带走廊的区域的最佳常数

当$p = 2$时，@thm:esm-poincare-wirtinger中的最佳常数是$\lambda^{-1/2}$，其中$\lambda$是所有平均值为$0$的函数中$\int |\nabla u|^2 / \int u^2$的最小值。我们把$U$替换为由边长为$h$的正方形小格组成的集合，并把$u$替换为每格一个值。能量是所有共用一条边的格子对$(u_a - u_b)^2$之和。没有格子对跨越边界，所以边界处不加条件。

::: algorithm alg:esm-dumbbell (由方格组成的区域的最佳常数)
输入：各个格子，以及每个格子的邻居列表。输出：$(Lv)_a = h^{-2} \sum_{b \sim a} (v_a - v_b)$的最小特征值$\lambda > 0$，其中$b$遍历$a$的邻居；还输出一个特征向量。从格子的坐标$x_1$开始。重复以下步骤：减去均值，除以范数，再用共轭梯度法求解$Lw = v$，并要求$w$的均值为$0$。
:::

```go file=examples/N11/embeddings/embeddings.go region=neumann
// FirstNeumann returns the least eigenvalue > 0 of minus the discrete
// Laplacian on c, and its eigenvector v, by steps of inverse iteration on the
// vectors of mean 0. Then 1/sqrt(lambda) is the constant of
// Poincaré-Wirtinger for p = 2.
func (c Cells) FirstNeumann(steps int) (lambda float64, v []float64) {
    v = append([]float64(nil), c.X...)
    center(v) // subtract the mean, then divide by the norm
    w := make([]float64, len(v))
    for k := 0; k < steps; k++ {
        v = c.solve(v) // the Neumann problem, by conjugate gradients
        center(v)
        c.apply(v, w)
        lambda = dot(v, w)
    }
    return lambda, v
}
```

对于宽度为$1$的走廊，区域是边长分别为$3$和$1$的矩形。精确值为$\lambda = \frac{\pi^2}{9} = 1.0966$，取$h = \frac{1}{32}$时，程序的误差小于$10^{-3}$。对于宽度$w = \frac12$，当$h = \frac{1}{32}$、$\frac{1}{64}$和$\frac{1}{128}$时，程序给出$\lambda = 0.6501$、$0.6515$和$0.6521$。所以这个常数约为$1.24$。@ex:esm-dumbbell中的简单函数只给出界$\lambda \le \frac{4w}{2 + w/3} = 0.923$。@exr:esm-compute-dumbbell则继续研究更窄的走廊。

::: check chk:esm-computing
为什么把$u(r)$换成$u(e^{1/m} r)$后（端点处除外），@alg:esm-radial-quotient中的比值不变？
:::
