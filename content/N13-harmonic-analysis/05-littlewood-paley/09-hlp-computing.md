---
title: 计算
---

## 采样函数的片段

让程序知道函数的周期$1$的值$f(\frac in)$、$0 \le i < n = 2^m$。我们使用符号@eq:hlp-circle-pieces。

::: algorithm alg:hlp-pieces (快速傅里叶变换的分块方法)
输入：函数在$0 \le i < n = 2^m$处的值$f(\frac in)$。

1. 计算值的离散傅里叶变换$c_k$，除以$n$。均值是$c_0$。
2. 对$0 \le j < m$，将$c_k$乘以$\hat\psi(2^{-j} k)$，其中$|k| \le \frac n2$，$c_{-k} = c_{n-k}$。
3. 反变换得到$\Delta_j f(\frac in)$。
:::

```go file=examples/N13/pieces/pieces.go region=pieces
FFT(c, false)
mean = real(c[0])
for scale := 1; scale < n; scale *= 2 { // scale = 2^j
    d := make([]complex128, n)
    for k := 1; k < 2*scale && k <= n/2; k++ {
        s := complex(Symbol(float64(k)/float64(scale)), 0)
        d[k], d[n-k] = s*c[k], s*c[n-k]
    }
    FFT(d, true)
    p = append(p, realParts(d))
}
```

由@eq:hlp-telescope，$m$个符号之和为$\hat\Phi(2^{1-m} k) - \hat\Phi(2k)$。对$1 \le |k| \le \frac n2 = 2^{m-1}$，这等于$1$。因此均值与各分块恰好加起来等于样本值，只有舍入误差。检验发现，对$n = 2^{14}$误差至多为$10^{-12}$。$m + 1$次变换的计算量为$O(n \log^2 n)$。

若$f$的傅里叶系数绝对可和，则$c_k$是$k, k \pm n, k \pm 2n, \dots$处真实系数之和。对像$|x|^\gamma$这样有奇点的函数，系数的大小为$|k|^{-1-\gamma}$。因此每个$c_k$的误差约为$n^{-1-\gamma}$，$\Delta_j f$的误差至多约为$2^j n^{-1-\gamma}$。与分块的大小相比，这是
$$ \frac{2^j \, n^{-1-\gamma}}{2^{-j\gamma}} = \Big( \frac{2^j}{n} \Big)^{1+\gamma} . $$ {#eq:hlp-aliasing}
误差在最后几个八度的频带上较大，在其余频带上较小。

## 斜率的指数

由@thm:hlp-holder可知，若函数$0 < \gamma < 1$有界，则当点$(j, \log_2 \lVert \Delta_j f \rVert_\infty)$始终位于斜率为$-\gamma$的直线下方时，该函数属于$C^{0,\gamma}$。因此我们拟合一条直线。

::: algorithm alg:hlp-exponent (霍尔德指数)
输入：数$y_j = \max_i |\Delta_j f(\frac in)|$，以及一个范围$a \le j \le b$。

1. 用最小二乘法拟合经过点 $(j, \log_2 y_j)$、$a \le j \le b$的直线。
2. 指数等于斜率的相反数。残差为$e_j$，$N$个数$j$的均值为$\bar j$，其标准误差为$\sum e_j^2 \big/ \big( (N - 2) \sum (j - \bar j)^2 \big)$的平方根。
:::

该范围去掉了最先的几块（它们看到整个周期），也去掉了最后几块（@eq:hlp-aliasing）。

::: example ex:hlp-exponents (四个指数)
拥有$n = 2^{16}$个点以及范围$3 \le j \le 10$时，该程序能够找到

| 函数 | 指数 | 标准误差 | 精确值 |
|---|---|---|---|
| $\lvert \sin \pi x \rvert^{1/2}$ | $0.4984$ | $0.0006$ | $\frac12$ |
| $\lvert \sin \pi x \rvert$ | $1.0005$ | $0.0003$ | $1$ |
| $\operatorname{sgn} \sin 2\pi x$ | $-0.0001$ | $0.0002$ | $0$ |
| $\sum_{j=1}^{15} 2^{-j/2} \cos(2\pi 2^j x)$ | $0.5000$ | $0.0000$ | $\frac12$ |

在最后一行，每一块都是这个和中的一项，拟合是精确的。第一个和最后一个函数有相同的指数。但第一个函数除整数点外是光滑的，而最后一个函数的分块在每一点附近都一样大。
:::

标准误差只衡量这些点有多接近一条直线：第一行中真实误差大于两个标准误差。对$j \le 14$，相同的拟合在那里给出$0.4537$，因为对最后几块@eq:hlp-aliasing并不小。有限个样本永远不能证明函数属于$C^{0,\gamma}$。

::: check chk:hlp-computing
1. 若$f$为常数，样本的哪些分块不为$0$？若$f(\frac in) = (-1)^i$，哪些分块不为$0$？
2. @eq:hlp-aliasing对于$\gamma = \frac12$、$n = 2^{16}$和$j = 10$分别有多大？
3. 对$\lvert \sin \pi x \rvert^{3/2}$，程序求出接近$\frac32$的指数。该函数属于$C^{0,3/2}$吗？
:::
