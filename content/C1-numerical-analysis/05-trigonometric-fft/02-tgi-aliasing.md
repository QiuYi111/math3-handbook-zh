---
title: 混叠与精度
---

在旧电影中，马车的轮子有时看起来在慢慢倒转，因为两幅画面之间轮子几乎转过一根辐条多一点。样本也会出现同样的现象。@fig:tgi-aliasing展示了$\cos x$和$\cos 9x$穿过同样的 8 个点。

::: figure fig:tgi-aliasing {fig=c1-tgi-aliasing width=0.95}
$[0, 2\pi]$上的波$\cos x$（黑色）和$\cos 9x$（强调色）。在 8 个点$x_j = 2\pi j/8$（圆点）处，它们取值相同，因为$e^{9ix_j} = e^{ix_j}$。样本无法区分这两个波。
:::

由$9 = 1 + 8$，我们有$e^{9ix_j} = e^{ix_j} \omega^{8j} = e^{ix_j}$。一般地，频率为$k + mN$的波在$N$个点上的取值与频率为$k$的波相同。因此$\cos 9x$在这 8 个点上的插值函数是$\cos x$：高频波被当成了低频波。这就是**混叠**，它使$\tilde{c}_k$把所有频率模$N$与$k$同余的精确系数都收集起来。

## 混叠公式

::: theorem thm:tgi-aliasing (混叠公式) {lean="none: Mathlib has Fourier series, but not their link with the discrete coefficients of the samples"}
设$f(x) = \sum_{k \in \mathbb{Z}} c_k e^{ikx}$，其中$\sum_k \lvert c_k \rvert < \infty$；并设$\tilde{c}_k$为$N$个点上的样本由@eq:tgi-coefficients给出的离散系数。则
$$ \tilde{c}_k = \sum_{m \in \mathbb{Z}} c_{k + mN} . $$ {#eq:tgi-aliasing}
$f$的三角插值函数$p$满足
$$ \lVert f - p \rVert_\infty \le 2 \sum_{\lvert k \rvert \ge N/2} \lvert c_k \rvert . $$ {#eq:tgi-alias-bound}
:::

::: proof
该级数绝对收敛，因此可以改变求和顺序：
$$ \tilde{c}_k = \frac{1}{N} \sum_{j = 0}^{N - 1} \sum_{l \in \mathbb{Z}} c_l \, \omega^{jl} \omega^{-jk} = \sum_{l \in \mathbb{Z}} c_l \, \frac{1}{N} \sum_{j = 0}^{N - 1} \omega^{j(l - k)} . $$
内层和是等比和。当$l \equiv k \pmod N$时它是$N$，否则是$(\omega^{N(l - k)} - 1)/(\omega^{l - k} - 1) = 0$。由此得到@eq:tgi-aliasing。

为了证明这个界，把$f - p$写成波$e^{ilx}$的级数，并逐个追踪精确系数$c_l$。先看奇数$N = 2n + 1$。如果$\lvert l \rvert \le n$，那么$c_l$在$f$中以波$e^{ilx}$出现，在$\tilde{c}_l$中以同样的波出现，两者相消。如果$\lvert l \rvert > n$，那么$c_l$在$f$中出现一次，在$p$中出现一次，处在$k \equiv l$的$\tilde{c}_k$中。每个波的模为 1，所以这些项给$\lvert f(x) - p(x) \rvert$至多增加$2 \lvert c_l \rvert$。对偶数$N = 2n$，$\lvert l \rvert < n$和$\lvert l \rvert > n$的论证相同。满足$l \equiv n \pmod N$的系数在$\tilde{c}_n$中出现，而$p$含有$\tilde{c}_n \cos nx = \tilde{c}_n \cdot \frac{1}{2}(e^{inx} + e^{-inx})$，其模至多为$\lvert \tilde{c}_n \rvert$。所以$c_l$同样至多增加$2 \lvert c_l \rvert$。所有有贡献的指标都满足$\lvert l \rvert \ge N/2$。
:::

因此，插值函数的效果可与傅里叶级数的尾部相比，尽管它只需要样本，不需要积分。

@fig:tgi-coefficients展示了三个函数的离散系数（$N = 64$）。函数越光滑，系数下降越快。

::: figure fig:tgi-coefficients {fig=c1-tgi-coefficients width=0.95}
$\lvert \tilde{c}_k \rvert$是$N = 64$在$k = 0, \dots, 32$上的离散系数，纵轴以 10 的幂为单位：$e^{\sin x}$（黑色）、$1/(2 - \cos x)$（强调色）和$\lvert \sin x \rvert$（空心圆，仅偶数$k$）。$e^{\sin x}$的系数在$k = 14$附近达到接近$10^{-16}$（虚线）的舍入水平；$1/(2 - \cos x)$的系数每步缩小为原来的$2 - \sqrt{3} = 0.268$倍；$\lvert \sin x \rvert$的系数按$k^{-2}$下降。
:::

对于$1/(2 - \cos x)$，精确系数为$c_k = (2 - \sqrt{3})^{\lvert k \rvert}/\sqrt{3}$；对于$\lvert \sin x \rvert$，当$k$为偶数时，系数为$2/(\pi (1 - k^2))$。离散系数与它们之差是@eq:tgi-aliasing中的折叠尾部。

## 几何收敛

@fig:tgi-coefficients中的收敛速度取决于函数在实轴附近保持解析的范围。函数$1/(2 - \cos z)$的最近极点在$\cos z = 2$处，即位于$z = \pm i a$，其中$a = \log(2 + \sqrt{3}) = 1.317$。其系数按$e^{-a \lvert k \rvert} = (2 - \sqrt{3})^{\lvert k \rvert}$衰减。

::: theorem thm:tgi-geometric (几何收敛) {lean="none: the proof moves the path of the Fourier integral into the strip of analyticity, which Mathlib does not have for Fourier coefficients"}
设$f$是在$\mathbb{R}$上以$2\pi$为周期的函数，并且它可延拓为在带状区域$\lvert \operatorname{Im} z \rvert < a$内解析的函数，且在该区域内$\lvert f(z) \rvert \le M$。则
$$ \lvert c_k \rvert \le M e^{-a \lvert k \rvert} \qquad (k \in \mathbb{Z}) , $$
并且在$N$个点上的三角插值函数满足
$$ \lVert f - p \rVert_\infty \le \frac{4M \, e^{-aN/2}}{1 - e^{-a}} . $$ {#eq:tgi-geometric}
:::

::: proof
$c_k$的界来自依据柯西定理，把@eq:cip-fourier-coefficient中的积分路径从实区间$[0, 2\pi]$移到带状区域内的一条平行线上；@exr:tgi-strip给出了详细推导。有了这个界，@eq:tgi-alias-bound就可应用，两个尾部$k \ge N/2$和$k \le -N/2$给出$\lVert f - p \rVert_\infty \le 4M \sum_{l \ge 0} e^{-a(N/2 + l)}$，也就是@eq:tgi-geometric。
:::

因此，对于周期解析函数，误差按$e^{-aN/2}$下降，每增加一对点就乘以一个固定因子。@fig:tgi-convergence把它与有折点的函数作了比较。

::: figure fig:tgi-convergence {fig=c1-tgi-convergence width=0.95}
三角插值在$N$个点上的最大误差，$N = 4, 6, \dots, 64$，纵轴以 10 的幂为单位。对于$1/(2 - \cos x)$（强调色），它沿着虚线$(2 - \sqrt{3})^{N/2} = e^{-aN/2}$下降，直到接近$10^{-15}$的舍入水平，约在$N = 52$处达到。对于$\lvert \sin x \rvert$（黑色），在$0$和$\pi$处有折点，误差只按$1/N$下降。
:::

$\lvert \sin x \rvert$的折点使$c_k$按$k^{-2}$下降，所以@eq:tgi-alias-bound中的尾部大小是$1/N$。

## 周期函数的梯形法则

零阶离散系数是采样值的平均，且$2\pi \tilde{c}_0$是$\int_0^{2\pi} f \, dx = 2\pi c_0$的梯形法则。对于周期函数，两个端点重合为同一个点，每个点的权重都是$h = 2\pi/N$。取$k = 0$的混叠公式可直接给出其误差。

::: proposition prop:tgi-trapezoid-periodic (周期函数的梯形法则) {lean="none: the proof needs the aliasing formula, which this library has not stated yet"}
设$T_N = \frac{2\pi}{N} \sum_{j = 0}^{N - 1} f(x_j)$。在@thm:tgi-aliasing的假设下，
$$ T_N - \int_0^{2\pi} f(x) \, dx = 2\pi \sum_{m \ne 0} c_{mN} . $$
在@thm:tgi-geometric的假设下，$\bigl\lvert T_N - \int_0^{2\pi} f \, dx \bigr\rvert \le 4\pi M/(e^{aN} - 1)$。
:::

::: proof
$T_N = 2\pi \tilde{c}_0 = 2\pi \sum_m c_{mN}$除以@eq:tgi-aliasing，且项$m = 0$是积分。在$\lvert c_{mN} \rvert \le M e^{-a \lvert m \rvert N}$的情况下，误差最多为$4\pi M \sum_{m \ge 1} e^{-amN} = 4\pi M/(e^{aN} - 1)$。
:::

与@thm:trapezoidal-error比较，它在区间上给出$O(h^2)$。对于$\int_0^{2\pi} dx/(2 - \cos x) = 2\pi/\sqrt{3}$，取$N = 4, 8, 16$时的误差分别为$3.8 \cdot 10^{-2}$、$1.9 \cdot 10^{-4}$和$5.1 \cdot 10^{-9}$，而在$N = 32$处只剩舍入误差。区间上的$h^2$项来自端点的导数，对周期函数而言，该项会抵消。Trefethen 和 Weideman [@trefethen2014] 综述了这方面的内容及其多种应用，第6章将结合欧拉-麦克劳林公式再次讨论。

::: pitfall pit:tgi-not-periodic
这种几何衰减速率要求函数及其导数都是周期的。如果$f$在$[0, 2\pi]$上光滑但$f(0) \ne f(2\pi)$，它的周期延拓在端点处有跳跃，系数仅以$1/k$的速率衰减，对每个$N$，插值函数在跳跃附近都会超调。这时就改用@sec:tgi-chebyshev中的切比雪夫点。
:::

::: check chk:tgi-aliasing
1. 在$N = 8$个点上，$\{-20, \dots, 20\}$中的哪些频率是$k = 3$的混叠频率？
2. 使用@eq:tgi-aliasing求$\cos 9x$在8个点上的离散系数。
3. 对于$e^{\sin x}$，取$N = 8$时梯形法则的误差为$1.3 \cdot 10^{-6}$。如果系数按$1/(2^{k} k!)$衰减，那么$N = 12$时误差大约有多大？
:::
