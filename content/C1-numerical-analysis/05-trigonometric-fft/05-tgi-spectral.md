---
title: 谱导数
---

卫星每圈绕行中在$N$个等间距时刻报告位置，我们想求它在这些时刻的速度。步长为$h = 2\pi/N$的中心差分$(f_{j + 1} - f_{j - 1})/(2h)$的误差是$h^{2}$阶。即使对$e^{\sin x}$取64个采样点，第三位小数仍然不对。三角插值提供了另一种办法：先对插值函数求导，再在各点求导数值。

## 插值函数的导数

设$N = 2n$为偶数。对@eq:tgi-interpolant逐项求导得
$$ p'(x) = \sum_{k = -n + 1}^{n - 1} ik \, \tilde{c}_k \, e^{ikx} - n \tilde{c}_n \sin nx . $$
在$\sin nx_j = \sin \pi j = 0$处最高项消失。这样用采样值算出各点的值$p'(x_j)$，叫做**谱微分**，结果就是这些采样值的谱导数。

::: proposition prop:tgi-spectral-derivative (谱导数)
设$N = 2n$，并设$h = 2\pi/N$。三角插值函数的导数在各点的值$w_j = p'(x_j)$为
$$ w_j = \sum_{k = 0}^{N - 1} d_k \, \tilde{c}_k \, \omega^{jk}, \qquad d_k = \begin{cases} ik & 0 \le k < n , \\ 0 & k = n , \\ i(k - N) & n < k < N . \end{cases} $$ {#eq:tgi-spectral-transform}
作为矩阵，$w = D f$
$$ D_{jl} = \frac{1}{2} (-1)^{j - l} \cot \frac{(j - l) h}{2} \quad (j \ne l), \qquad D_{jj} = 0 . $$ {#eq:tgi-spectral-matrix}
:::

::: proof
第一个公式是上面的导数，只是把负索引$k < 0$存放在$k + N$处，如@prop:tgi-inverse所示。要得到矩阵，取单位向量$e_l$的采样值。由线性性得$p = \sum_l f_l S(x - x_l)$，其中$S$是$(1, 0, \dots, 0)$的插值多项式。它的系数全是$\tilde{c}_k = 1/N$，所以
$$ S(x) = \frac{1}{N} \Bigl( \sum_{k = -n + 1}^{n - 1} e^{ikx} + \cos nx \Bigr) = \frac{1}{N} \Bigl( \frac{\sin (n - \frac{1}{2}) x}{\sin \frac{x}{2}} + \cos nx \Bigr) = \frac{1}{N} \sin nx \cot \frac{x}{2} , $$
中间的步骤对等比级数求和，最后一步用到了$\sin (n - \frac{1}{2}) x = \sin nx \cos \frac{x}{2} - \cos nx \sin \frac{x}{2}$，于是得$D_{jl} = S'(x_j - x_l)$。当$x = mh$且$m \ne 0$时，由$\sin nx = \sin \pi m = 0$和$\cos nx = (-1)^{m}$，只剩含$\frac{d}{dx} \sin nx$的那一项：$S'(mh) = \frac{1}{N} n (-1)^{m} \cot \frac{mh}{2} = \frac{1}{2} (-1)^{m} \cot \frac{mh}{2}$。当$m = 0$时，$S$为偶数，所以$S'(0) = 0$。
:::

::: lean prop:tgi-spectral-derivative
:::

对于$N = 4$、$h = \pi/2$和@eq:tgi-spectral-matrix，得到行$D_{0,\cdot} = (0, \frac{1}{2}, 0, -\frac{1}{2})$及其循环移位。因此，谱导数为$(f_{j + 1} - f_{j - 1})/2$，而中心差分除以$2h = \pi$。对于$\sin x$，在样本$(0, 1, 0, -1)$下，谱公式给出$(1, 0, -1, 0)$，即$\cos x$的精确值。中心差分给出这些值的$2/\pi$倍。

矩阵是密集的，每行都使用所有样本。应用它需要$N^{2}$次运算，而@eq:tgi-spectral-transform需要两次快速傅里叶变换和$N$次乘法。Go函数使用变换：

```go file=examples/C1/fourier/fourier.go region=spectral-derivative
n := len(v)
F := make([]complex128, n)
for j := range v {
    F[j] = complex(v[j], 0)
}
FFT(F)
for k := 0; k < n; k++ {
    switch {
    case k < n/2:
        F[k] *= complex(0, float64(k)) // multiply c_k by ik
    case k == n/2:
        F[k] = 0 // the halved top term cos(Nx/2) has derivative 0 at the points
    default:
        F[k] *= complex(0, float64(k-n)) // index k stands for k - N
    }
}
IFFT(F)
d := make([]float64, n)
for j := range d {
    d[j] = real(F[j])
}
return d
```

## 准确性

同样的论证给出了@eq:tgi-alias-bound对导数误差的界限，即$2 \sum_{\lvert k \rvert \ge N/2} \lvert k \rvert \lvert c_k \rvert$。若$f$在一条带域内解析，则额外因子$\lvert k \rvert$不会改变几何收敛速度。Go示例程序包打印了$f(x) = e^{\sin x}$两种方法的最大误差：

```text
N    spectral  central
8    4.3e-03   3.4e-01
16   1.8e-07   9.4e-02
32   4.7e-15   2.6e-02
64   1.2e-14   6.5e-03
```

每次把$N$加倍，中心差分的误差除以4，正如$h^{2}$所预测的。谱误差每次加倍大致平方一次，直到在$N = 32$处达到舍入误差的量级。@fig:tgi-spectral显示了整个范围，并加上了4阶差分$(-f_{j + 2} + 8 f_{j + 1} - 8 f_{j - 1} + f_{j - 2})/(12h)$。

::: figure fig:tgi-spectral {fig=c1-tgi-spectral width=0.95}
$e^{\sin x}$的导数在$N$个点上的最大误差$N = 4, 6, \dots, 64$，按 10 的幂为尺度。各曲线分别为 2 阶中心差分（黑色）、4 阶差分（虚线，空心）和谱导数（强调色）。差分误差沿斜率为$-2$和$-4$的直线下降。谱误差下降得更快，在$N = 32$时达到$10^{-14}$。
:::

## 噪声与平滑

$ik$因子在@eq:tgi-spectral-transform中使高频成分变大。如果样本中含有大小为$\varepsilon$的噪声，则导数中的噪声会增长为$\varepsilon N$。反例：向$e^{\sin x}$的样本中加入大小为$10^{-6}$的随机噪声。在$N = 256$情况下，谱导数的误差达到$2.3 \cdot 10^{-4}$，比$N = 64$情况更差，后者仅为$4.1 \cdot 10^{-5}$。更多数据反而导致结果更差。

解决方法是在求导前滤除高频成分：设$\tilde{c}_k = 0$为$\lvert k \rvert > K$。$e^{\sin x}$的系数通过$10^{-15}$接近$k = 16$，并经$K = 16$后，$N = 256$的误差降至$9.8 \cdot 10^{-6}$。$K$的选择在滤除误差与放大噪声之间进行权衡。

::: pitfall pit:tgi-second-derivative
一阶导数时，系数$\tilde{c}_{N/2}$乘以0。二阶导数时，它不能是：$\frac{d^2}{dx^2} \cos nx = -n^{2} \cos nx$和$\cos nx_j = (-1)^{j} \ne 0$。因此，二阶导数将$\tilde{c}_k$乘以$-k^{2}$，对所有$k$成立，在$k = n$处为$-n^{2}$。对一阶导数进行两次运算得到一个不同的矩阵$D^{2}$，该矩阵丢失了最高频率。
:::

::: check chk:tgi-spectral
1. 用@eq:tgi-spectral-transform求$\cos 2x$在$N = 8$个点上的采样值的谱导数。
2. 写出$D$对$N = 4$的第二行。
3. 当噪声大小为$10^{-8}$、N = $N = 1024$时，谱导数中的噪声大约有多大？
:::
