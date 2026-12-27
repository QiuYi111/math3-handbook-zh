---
title: 抽样定理
---

麦克风产生一个时间函数，计算机存储一组数字。在什么情况下，这组数字能确定该函数？一个人听到的频率大约不超过$20000$赫兹。这一点已足够：如果一个函数的频率有界，那么它由在足够接近的点上的取值所决定。

## 带限函数

本节中$f \in L^2(\mathbb{R})$，其傅里叶变换记为$\hat f$，即$\mathcal{F} f$（@def:plch-transform-l2）。由@thm:plch-plancherel得$\lVert \hat f \rVert_2 = \lVert f \rVert_2$，并且当$f \in L^1 \cap L^2$时，$\hat f$与积分一致。

::: definition def:psum-band-limited (带限函数)
设$W > 0$。函数$f \in L^2(\mathbb{R})$称为在$[-\frac W2, \frac W2]$上**带限**，如果对几乎所有满足$|\xi| > \frac W2$的$\xi$，都有$\hat f(\xi) = 0$。$f$的**奈奎斯特速率**是具有这一性质的最小$W \ge 0$。
:::

::: lean def:psum-band-limited
:::

奈奎斯特速率是$f$中最高频率的两倍，表示单位时间内的采样次数。我们用同一个词来描述有限个波的和$\cos 2\pi\nu x$和$\sin 2\pi\nu x$。这样的和不在$L^2(\mathbb{R})$中，但可以读出它的频率，其奈奎斯特速率是最大频率的两倍。

带限函数是光滑的，至多在零测集上修改。由柯西-施瓦茨不等式$\int |\hat f| \le \sqrt W \, \lVert \hat f \rVert_2$，所以$\hat f$可积。由@thm:plch-plancherel可知，逆变换此时由积分给出，并且
$$ f(x) = \int_{-W/2}^{W/2} \hat f(\xi) \, e^{2\pi i x\xi} \, d\xi $$ {#eq:psum-band-inverse}
对几乎每一个$x$成立。右边在$x$上是连续的，我们总是将$f$取为这个连续函数。那么它在单个点上的值是有意义的，且
$$ |f(x)| \le \sqrt W \, \lVert f \rVert_2 \qquad (x \in \mathbb{R}) . $$ {#eq:psum-band-sup}
除了$0$之外，没有函数既是带限函数又在有界区间外恒为零。积分@eq:psum-band-inverse定义了一个关于$x \in \mathbb{C}$的整函数，它不能在区间（@thm:cif-identity）上恒为零。

## 定理

写作
$$ \operatorname{sinc}(u) = \frac{\sin \pi u}{\pi u}, \qquad \operatorname{sinc}(0) = 1 . $$
它在$1$处为$0$，在其他每个整数处为$0$。由@ex:ftr-four和@thm:plch-plancherel可知，$\operatorname{sinc}$在$L^2(\mathbb{R})$中的变换为$\mathbf{1}_{[-1/2, 1/2]}$。

::: theorem thm:psum-sampling (采样定理) {lean="none: Mathlib has no band-limited functions and no sampling theorem"}
设$f \in L^2(\mathbb{R})$在$[-\frac W2, \frac W2]$内带限且连续。则
$$ f(x) = \sum_{n \in \mathbb{Z}} f\Big( \frac nW \Big) \operatorname{sinc}(Wx - n) \qquad (x \in \mathbb{R}) . $$ {#eq:psum-sampling}
该级数在每一点$x$绝对收敛，其在$|n| \le N$上的部分和一致收敛于$f$，在$\mathbb{R}$上和在$L^2(\mathbb{R})$中都一致收敛。此外
$$ \sum_{n \in \mathbb{Z}} \Big| f\Big( \frac nW \Big) \Big|^2 = W \int_{-\infty}^{\infty} |f(x)|^2 \, dx . $$ {#eq:psum-sampling-energy}
:::

::: proof
设 $B = [-\frac W2, \frac W2]$，并设 $e_n(\xi) = e^{-2\pi i n\xi/W}$ 对 $n \in \mathbb{Z}$ 成立。由 @thm:hilb-trig-complete 及尺度变换，函数 $W^{-1/2} e_n$ 在 $L^2(B)$ 中构成完备正交集。由 @eq:psum-band-inverse，
$$ \int_B \hat f(\xi) \, \overline{e_n(\xi)} \, d\xi = \int_B \hat f(\xi) e^{2\pi i n\xi/W} \, d\xi = f\Big( \frac nW \Big) . $$
$\hat f$在$B$上的傅里叶级数是
$$ \hat f = \frac1W \sum_{n \in \mathbb{Z}} f\Big( \frac nW \Big) e_n \quad \text{in } L^2(B) , $$ {#eq:psum-band-series}
由帕塞瓦尔恒等式（@thm:hilb-parseval）得$\lVert \hat f \rVert_2^2 = \frac1W \sum_n |f(\frac nW)|^2$。结合$\lVert \hat f \rVert_2 = \lVert f \rVert_2$，这就是@eq:psum-sampling-energy。

$\frac1W e_n \mathbf{1}_B$的反变换是$\frac1W \int_B e^{2\pi i (x - n/W) \xi} \, d\xi = \operatorname{sinc}(Wx - n)$。设$f_N$为@eq:psum-sampling在$|n| \le N$上的部分和。则$\hat f_N$是@eq:psum-band-series在$B$上的部分和，且在$B$之外为$0$。所以$f - f_N$在$B$上带限且连续，且$\lVert f - f_N \rVert_2 = \lVert \hat f - \hat f_N \rVert_2 \to 0$。由@eq:psum-band-sup得$\sup_x |f(x) - f_N(x)| \le \sqrt W \, \lVert f - f_N \rVert_2 \to 0$。

为证绝对收敛，固定$x$。数$\operatorname{sinc}(Wx - n)$是$\frac{1}{W}\int_B e^{2\pi i x\xi} e_n(\xi) \, d\xi$，即$B$上模为$1$的函数的一个系数。帕塞瓦尔恒等式给出
$$ \sum_{n \in \mathbb{Z}} \operatorname{sinc}(Wx - n)^2 = 1 . $$ {#eq:psum-sinc-squares}
利用@eq:psum-sampling-energy和柯西-施瓦茨不等式，得$\sum_n |f(\frac nW) \operatorname{sinc}(Wx - n)| < \infty$。
:::

恒等式@eq:psum-sampling是**采样定理**。它说明每单位时间$W$个样本就足够了。在@fig:psum-sampling中，每一项都是$\operatorname{sinc}$的一个复制品，被缩放以适应一个样本，并且在所有其他样本点处都为$0$。

::: figure fig:psum-sampling {fig=n8-psum-sampling width=0.9}
函数$f$（实线），在$[-\frac12, \frac12]$上带限，因此$W = 1$，并标出它在整数处的采样值。它非零的采样值只有$f(-1) = 0.5$、$f(0) = 1$、$f(1) = -0.6$和$f(2) = 0.8$。虚线：当$n = 0, 1, 2$时，$f(n) \operatorname{sinc}(x - n)$的各项。
:::

## 有限样本下的计算

实际计算时，求和截断为$|n| \le N$。由@eq:psum-sinc-squares和柯西-施瓦茨不等式，每个$x$处的误差满足
$$ |f(x) - f_N(x)| \le \Big( \sum_{|n| > N} \Big| f\Big( \frac nW \Big) \Big|^2 \Big)^{1/2} . $$ {#eq:psum-truncation}

::: algorithm alg:psum-sampling (由样本重建)
1. 输入：$W$，样本$a_n = f(\frac nW)$，其中$|n| \le N$，以及点$x$。
2. 计算 $u = Wx$。如果 $u$是满足 $|u| \le N$的整数，则返回 $a_u$。
3. 对$|n| \le N$把所有数$a_n \operatorname{sinc}(u - n)$相加。
4. 输出：上述和，误差至多为@eq:psum-truncation。
:::

```go file=examples/N8/poisson/poisson.go region=sampling
N := len(a) / 2
u := W * x
if u == math.Trunc(u) && math.Abs(u) <= float64(N) {
    return a[int(u)+N]
}
s := 0.0
for n := -N; n <= N; n++ {
    s += a[n+N] * Sinc(u-float64(n))
}
return s
```

::: example ex:psum-sampling
设$f(x) = \frac12 \operatorname{sinc}(\frac x2)^2$。三角形函数$\Lambda$和$\operatorname{sinc}^2$互为傅里叶变换，因此$\hat f(\xi) = \Lambda(2\xi)$。当$|\xi| > \frac12$时这是$0$，且$W = 1$。采样值为$f(0) = \frac12$，当$n$为奇数时为$f(n) = \frac{2}{\pi^2 n^2}$，当$n$为其他偶数时为$0$。在$x = \frac12$处，各项$n = 0, 1, -1$给出$0.318310 + 0.129006 - 0.043002 = 0.404314$，而$f(\frac12) = \frac{4}{\pi^2} = 0.405285$。误差为$0.00097$，上界@eq:psum-truncation的值为$0.0347$。当$N = 9$时，误差为$1.1 \cdot 10^{-5}$。
:::

@fig:psum-truncation表明，样本增多时误差减小得很慢。如果$W$大于奈奎斯特速率，频谱中的间隙允许使用比$\operatorname{sinc}$衰减更快的核（@exr:psum-oversampling）。

::: figure fig:psum-truncation {fig=n8-psum-truncation width=0.85}
最大误差$|f(x) - f_N(x)|$在步长为$0.05$的网格上（点）与上界@eq:psum-truncation（线）关于$N$的对比，采用对数坐标，且$W = 1$。上面一组：$f(x) = \operatorname{sinc}(x - \frac12)$，其采样值按$\frac1n$的速度下降。下面一组：$f(x) = \frac12 \operatorname{sinc}(\frac x2)^2$，其采样值按$\frac{1}{n^2}$的速度下降。上界分别按$N^{-1/2}$和$N^{-3/2}$的速度下降。
:::

## 采样过慢

当$f$不是带限的，或$W$太小时，泊松求和公式说明了采样中包含的内容。

::: corollary cor:psum-aliasing (频率的折叠) {lean="none: Mathlib has Poisson summation for Schwartz functions but not under the decay hypotheses of the book"}
设$f$满足@thm:psum-poisson的假设，并设$W > 0$。那么对每个实数$\xi$，
$$ \sum_{k \in \mathbb{Z}} \hat f(\xi + kW) = \frac1W \sum_{n \in \mathbb{Z}} f\Big( \frac nW \Big) e^{-2\pi i n\xi/W} . $$ {#eq:psum-folding}
采样级数$Sf(x) = \sum_n f(\frac nW) \operatorname{sinc}(Wx - n)$满足
$$ |f(x) - Sf(x)| \le 2 \int_{|\xi| > W/2} |\hat f(\xi)| \, d\xi \qquad (x \in \mathbb{R}) . $$ {#eq:psum-aliasing-bound}
:::

::: proof
固定$\xi$，令$g(x) = \frac1W f(\frac xW) e^{-2\pi i \xi x/W}$。由@prop:ftr-rules，$\hat g(\eta) = \hat f(W\eta + \xi)$。这两个函数都满足形如@eq:psum-decay的界，所以@eq:psum-poisson-zero对$g$成立。这即是@eq:psum-folding。

@eq:psum-folding中的两个级数在$\xi \in B = [-\frac W2, \frac W2]$上一致收敛。乘以$e^{2\pi i x\xi}$，并在$B$上积分。右边得到$Sf(x)$，由最后证明中$\operatorname{sinc}$的积分公式可得。左边得到
$$ Sf(x) = \sum_{k \in \mathbb{Z}} \int_B \hat f(\xi + kW) e^{2\pi i x\xi} \, d\xi . $$
由@thm:ftr-inversion，$f(x) = \int \hat f(\eta) e^{2\pi i x\eta} \, d\eta$。将该线段分成区间$B + kW$，并代入$\eta = \xi + kW$：
$$ f(x) - Sf(x) = \sum_{k \ne 0} \int_B \hat f(\xi + kW) \big( e^{2\pi i k W x} - 1 \big) e^{2\pi i x\xi} \, d\xi . $$
$k = 0$项消失了，括号内的因子模长至多为$2$。
:::

以速率$W$采样时，采样点无法区分频率$\xi$和$\xi + kW$。它们只能确定所有这些频率上$\hat f$之和，而级数$Sf$把整个和都放在$[-\frac W2, \frac W2]$中的那个频率上。高频被折叠回频带，看起来像低频。@fig:psum-aliasing显示了两个正弦波。

::: figure fig:psum-aliasing {fig=n8-psum-aliasing width=0.9}
波形$\sin 2\pi x$（实线）和$\sin 10\pi x$（虚线），频率分别为$1$和$5$，每单位时间采样$W = 4$次。由于$5 = 1 + W$，两波形在每一个采样点$\frac n4$处都一致。
:::

奈奎斯特速率无法降低。如果$W' < W$，选择$\varepsilon > 0$与$W' + 2\varepsilon < W$，并取一个带限于$[-\varepsilon, \varepsilon]$的函数$g \ne 0$。则$f(x) = g(x) \sin(\pi W' x)$带限于$[-\frac W2, \frac W2]$。其所有采样值$f(\frac{n}{W'})$都是$0$，且$f \ne 0$。

带边需谨慎对待。波 $\sin(\pi W x)$ 的频率为 $\frac W2$，其在点 $\frac nW$ 处的所有采样值均为 $0$。这并不违背 @thm:psum-sampling，因为正弦函数不属于 $L^2(\mathbb{R})$。对于波的叠加，其速率必须严格大于最高频率的两倍（@exr:psum-sine-own）。

::: check chk:psum-sampling
1. 一个信号的频率最高为$3400$赫兹。@thm:psum-sampling要求每秒多少个样本？
2. 频率为$7$的波，每秒采样$10$次。$[-5, 5]$中哪个频率产生相同的样本？
3. 设 $f(x) = \operatorname{sinc}(x)^2$。求其奈奎斯特速率，并用 @eq:psum-sampling-energy 计算 $\int \operatorname{sinc}(x)^4 \, dx$。
:::
