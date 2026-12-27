---
title: 使用快速变换进行计算
---

## 无时间步长的求解器

设 $g$ 和 $h$ 在直线上具有周期 $\ell$。变换则是一组波数 $k = \frac{2\pi j}{\ell}$ 的系数。我们每个方程都乘以已知因子：$e^{-k^2 t}$ 用于热传导，$\cos kt$ 和 $\frac{\sin kt}{k}$ 用于波动，$\cos \omega t$ 和 $\frac{\sin \omega t}{\omega}$ 与 $\omega = \sqrt{k^2 + \mu^2}$ 用于 Klein-Gordon 方程。

::: algorithm alg:pfs-spectral (周期性求解器)
已知$g$和$h$在周期$\ell$的$N$个等间距点上的值，以及$N$为$2$的幂、时间$t$，还有方程的两个因子$\alpha(k, t)$和$\beta(k, t)$。求出$u(\cdot, t)$在这些点上的值。

1. $c \leftarrow$$g$的快速变换，$d \leftarrow$$h$的快速变换。
2. 对每个带波数$k$的索引：$c_k \leftarrow \alpha(k, t) \, c_k + \beta(k, t) \, d_k$。
3. 求$c$的逆快速变换。
:::

```go file=examples/N9/fourier/fourier.go region=spectral
// Solve returns the samples of u at the time t for the samples g and h
// of the data over one period.
func Solve(g, h []complex128, period, t float64, f Factors) []complex128 {
    c, d := pde.Forward(g), pde.Forward(h)
    for j := range c {
        k := 2 * math.Pi * pde.Freq(j, len(c), period)
        a, b := f(k, t)
        c[j] = complex(a, 0)*c[j] + complex(b, 0)*d[j]
    }
    return pde.Backward(c)
}

// KleinGordon returns the factors of u_tt = u_xx - mu^2 u, mu > 0.
func KleinGordon(mu float64) Factors {
    return func(k, t float64) (float64, float64) {
        w := math.Hypot(k, mu)
        return math.Cos(w * t), math.Sin(w*t) / w
    }
}
```

该程序采用 N8 中的快速变换（@alg:fpde-heat）。

*时间上是精确的。* 设$g$和$h$是三角多项式，且满足$|j| < \frac N2$。离散变换能无误差地求出它们的系数，因为$N$个波在网格上正交。因此，网格点上的结果是精确解（舍去舍入误差），对每个$t$都成立。它没有时间步长，也没有@sec:pwv-leapfrog中的库朗数。在我们用$N = 64$和$t = 7.3$做的测试中，三个方程的最大误差都低于$10^{-12}$。在第二个用$N = 256$的测试中，我们从输出计算 Klein-Gordon 方程的能量，所用的差商以$t$为步长。结果与精确值的差不超过$10^{-6}$。

*抽样带来的误差。* 满足$|j| \ge \frac N2$的系数被计入另一个索引。对光滑数据来说，这个误差小于$\frac1N$的任何次幂，所以适度的$N$就够用了。

*周期带来的误差。* 对整条直线上的数据，我们选$\ell$足够大，使$g$和$h$在$[-\frac\ell2, \frac\ell2]$之外都很小。这样算出的函数就几乎是周期数据$\sum_j g(x + j\ell)$的解。由线性性，它等于$\sum_j u(x + j\ell, t)$，即$u$及其平移副本之和。对热方程，当$g = e^{-x^2}$时，我们从@eq:pht-gaussian-solution知道$u = (1 + 4t)^{-1/2} e^{-x^2/(1 + 4t)}$。误差在两端$x = \pm\frac\ell2$最大，因为那里最近的副本和$u$本身一样大：
$$ \text{error} \approx \frac{1}{\sqrt{1 + 4t}} \, e^{-\ell^2/(4(1 + 4t))} . $$ {#eq:pfs-period-error}
当$t = 1$和$\ell = 16$时，这是$1.2 \cdot 10^{-6}$。对波而言，副本要在有限时间之后才到达。如果数据在$|x| > a$上为$0$，那么只要$|t| \le \ell - a - b$，在$|x| \le b$处的误差就是$0$。

::: check chk:pfs-computing
1. 给出$u_t + cu_x = 0$的因子$\alpha$和$\beta$。为什么必须为它修改程序？
2. 数据在$|x| > 1$处为零，而我们要求$|x| \le 3$上的波在$t = 20$范围内。周期取多大足够？
3. 为什么@alg:pfs-spectral不需要像$\tau \le \delta$那样的条件？
:::
