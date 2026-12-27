---
title: 利用FFT求切比雪夫系数
---

第四章用求和式@eq:bap-coeff-sum计算了切比雪夫插值的系数$c_0, \dots, c_n$，耗费$O(n^{2})$次运算。当$n = 10^{4}$时，这个次数对于具有细微细节的函数也会出现，此时需要计算$10^{8}$个余弦项及其乘积。代换$x = \cos \theta$把问题化为本章的三角插值，FFT 随后用$O(n \log n)$次运算完成计算。

## 从区间到圆

设$f$在$[-1, 1]$上连续，并令$F(\theta) = f(\cos \theta)$。则$F$是$2\pi$-周期的偶函数，满足$F(-\theta) = F(\theta)$。如@fig:tgi-chebyshev所示，@def:itp-chebyshev-points的切比雪夫点$x_j = \cos(j\pi/n)$是等间距角$\theta_j = j\pi/n$的像。

::: figure fig:tgi-chebyshev {fig=c1-tgi-chebyshev width=0.85}
映射$x = \cos \theta$。单位圆上半圆上等间距的 9 个角$\theta_j = j\pi/8$投影到$[-1, 1]$上的$x_j = \cos \theta_j$处的切比雪夫点（强调色）。相邻点的间隔在两端为$1 - \cos \frac{\pi}{8} = 0.076$，在中间为$0.38$。
:::

将角扩展到整个圆周：$\theta_j = j\pi/n$，其中$j = 0, \dots, 2n - 1$。这些是@eq:tgi-points的$N = 2n$个等间距点。采样值$g_j = F(\theta_j)$满足$g_{2n - j} = g_j$，因为$\cos(2\pi - \theta) = \cos \theta$。因此，$n + 1$个$f$在切比雪夫点上的取值给出了$2n$个$F$在圆周上的样本。这些样本的三角插值只含余弦项，且$\cos k\theta = T_k(\cos \theta)$。所以它是关于$x = \cos \theta$的$n$次多项式，取值为$f(x_j)$。由第三章的唯一性，它就是切比雪夫插值。换言之，在$[-1, 1]$上的切比雪夫插值就是在圆周上对$F$作三角插值；龙格现象不会发生，原因与等间距点对周期函数有效相同。

## 余弦变换

偶序列的变换是余弦的和。

::: definition def:tgi-dct (离散余弦变换)
实数$y_0, \dots, y_n$的**离散余弦变换**是数列
$$ Y_k = \sum_{j = 0}^{n}{}'' \, y_j \cos \frac{jk\pi}{n}, \qquad k = 0, \dots, n , $$
其中双撇号将$j = 0$和$j = n$处的项减半。
:::

::: lean def:tgi-dct
:::

其他的余弦变换将样本放置在中点$(j + \frac{1}{2})\pi/n$；图片的JPEG格式使用其中一种。

::: proposition prop:tgi-chebyshev-dct (利用一次快速傅里叶变换求切比雪夫系数)
令$g_j = f(\cos(j\pi/n))$对$j = 0, \dots, n$成立，按$g_{2n - j} = g_j$扩充到$j = 0, \dots, 2n - 1$，并令$G$为$g$的长度为$2n$的未归一化变换。则$G_k = 2 Y_k$是实数，其中$Y$是$g_0, \dots, g_n$的离散余弦变换。@eq:bap-coeff-sum的系数为：当$0 < k < n$时，为$c_k = G_k/n$；另有$c_0 = G_0/(2n)$、$c_n = G_n/(2n)$。
:::

::: proof
这里$\omega_{2n}^{-jk} = e^{-ijk\pi/n}$。在求和式$G_k = \sum_{j = 0}^{2n - 1} g_j e^{-ijk\pi/n}$中，对$1 \le j \le n - 1$把$j$处的项与$2n - j$处的项配对。由于$g_{2n - j} = g_j$和$e^{-i(2n - j)k\pi/n} = e^{ijk\pi/n}$，这一对为$2 g_j \cos(jk\pi/n)$。未配对的项是$j = 0$，给出$g_0$；以及$j = n$，给出$g_n \cos k\pi$。所以$G_k = 2 \sum''_{j} g_j \cos(jk\pi/n) = 2 Y_k$。与@eq:bap-coeff-sum比较，后者是$c_k = \frac{2}{n} Y_k$，其中$c_0$和$c_n$减半，即得结论。
:::

::: lean prop:tgi-chebyshev-dct
:::

Go函数构建偶序列，调用FFT并读取实部：

```go file=examples/C1/fourier/fourier.go region=chebyshev-coeffs-fft
g := make([]complex128, 2*n) // g_j = f(cos(j pi/n)), an even sequence of period 2n
for j := 0; j <= n; j++ {
    g[j] = complex(f(math.Cos(float64(j)*math.Pi/float64(n))), 0)
}
for j := n + 1; j < 2*n; j++ {
    g[j] = g[2*n-j]
}
FFT(g)
a := make([]float64, n+1)
for k := 0; k <= n; k++ {
    a[k] = real(g[k]) / float64(n)
}
a[0] /= 2
a[n] /= 2
return a
```

程序包的测试用两种方式检验它。对于$n$次多项式，它返回精确的系数。对于$e^{x}$，取$n = 16$时，所得系数与$2 I_k(1)$（即@sec:bap-series）的差在$10^{-15}$以内。

## 成本

长度为$2n$的 FFT 需要$n \log_2 (2n)$次乘法，而直接求和需要$(n + 1)^{2}$次；当$n = 2^{14}$时，前者约$2.5 \cdot 10^{5}$次，后者$2.7 \cdot 10^{8}$次。对实偶序列作复 FFT 会浪费计算；专门的实变换和余弦变换可节省约 4 倍的工作量；@exr:tgi-dct-half-length实现了其中一种。从$c_k$反求取值$f(x_j)$是同一余弦和式，只需互换$j$和$k$。

反例：在等间距点$x_j = -1 + 2j/n$上取值，得到的是$F$在角$\arccos x_j$上的样值，而这些角不等间距，因此不能用 FFT。这些点上的多项式插值也是第三章所表明不稳定的那种。

::: pitfall pit:tgi-chebyshev-kind
第三章的切比雪夫点包含端点$\pm 1$。一些程序改用$T_{n + 1}$、$\cos((2j + 1)\pi/(2n + 2))$的零点，这些零点对应于中点的角度。它们的系数来自另一种余弦变换，不含半项。将一种类型的点与另一种类型的公式混合使用，会导致系数错误且无任何警告，因此应通过已知系数的多项式来检验程序。
:::

::: check chk:tgi-chebyshev
1. 对于$n = 2$，写出长度为 4 的偶序列$g$，其中$f(x) = x^2$，并计算它的变换。
2. 用@prop:tgi-chebyshev-dct从你的答案中恢复$x^2 = \frac{1}{2} T_0 + \frac{1}{2} T_2$的系数。
3. 为什么偶实序列的变换$G$是实数？
:::
