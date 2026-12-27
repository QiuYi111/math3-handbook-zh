---
title: 时间与频率
---

旋律的变换包含所有音符，却不显示每个音符在什么时候响起。为了看到这一点，我们让窗口沿时间轴滑动，通过窗口观察信号。

::: definition def:uncp-stft (短时傅里叶变换)
设$f, g \in L^2(\mathbb{R})$。信号$f$用窗函数$g$的**短时傅里叶变换**是定义在$\mathbb{R}^2$上的函数
$$ V_g f(x, \xi) = \int_{\mathbb{R}} f(t) \, \overline{g(t - x)} \, e^{-2\pi i t \xi} \, dt . $$ {#eq:uncp-stft}
:::

::: lean def:uncp-stft
:::

被积函数是两个$L^2(\mathbb{R})$中函数的乘积，所以积分收敛。取$g_{x, \xi}(t) = e^{2\pi i \xi t} g(t - x)$，得到$V_g f(x, \xi) = \langle g_{x, \xi}, f \rangle$。函数$g_{x, \xi}$是*时频原子*。如果$g$的均值为$\mu(g) = \mu(\hat g) = 0$，那么$g_{x, \xi}$的均值为$x$，其变换的均值为$\xi$，并且两者的展宽为$g$。函数$|V_g f|^2$是$f$的*谱图*。本节中，除非另有说明，取$g(t) = 2^{1/4} e^{-\pi t^2}$。它的范数为$1$；由@prop:uncp-equality知，它的展宽乘积最小。

::: proposition prop:uncp-stft-inversion (能量与反演) {lean="none: Mathlib has no short-time Fourier transform and no inversion for it"}
1. 设 $f, g \in L^2(\mathbb{R})$。则 $\iint |V_g f(x, \xi)|^2 \, d\xi \, dx = \lVert f \rVert^2 \lVert g \rVert^2$。
2. 设 $f, g \in \mathcal{S}(\mathbb{R})$与$\lVert g \rVert = 1$。则对任意 $t \in \mathbb{R}$
$$ f(t) = \int_{\mathbb{R}} \Big( \int_{\mathbb{R}} V_g f(x, \xi) \, g(t - x) \, e^{2\pi i t \xi} \, d\xi \Big) \, dx . $$ {#eq:uncp-stft-inversion}
:::

::: proof
固定$x$时，$\xi \mapsto V_g f(x, \xi)$是$k_x(t) = f(t) \overline{g(t - x)}$的变换。由托内利定理（@thm:fub-tonelli）得$\iint |f(t)|^2 |g(t - x)|^2 \, dx \, dt = \lVert f \rVert^2 \lVert g \rVert^2$。所以对几乎每个$x$都有$k_x \in L^1 \cap L^2$，再由$t$中的普朗歇尔定理得到第一部分。第二部分中，$k_x \in \mathcal{S}(\mathbb{R})$。由@thm:ftr-inversion知，内层积分等于$g(t - x) \, k_x(t) = f(t) \, |g(t - x)|^2$，它关于$x$的积分等于$f(t)$。
:::

::: example ex:uncp-chirp (一个啁啾信号的谱图)
设$c > 0$，且$f(t) = e^{i\pi c t^2}$。相位$\pi c t^2$的导数是$2\pi c t$，所以在时刻$t$，函数以频率$ct$振荡。它不在$L^2(\mathbb{R})$中，但对高斯窗，积分@eq:uncp-stft收敛。取$s = t - x$，
$$ |V_g f(x, \xi)| = 2^{1/4} \Big| \int_{\mathbb{R}} e^{-\pi (1 - ic) s^2} e^{-2\pi i s (\xi - cx)} \, ds \Big| . $$
$e^{-\pi z s^2}$的变换是$z^{-1/2} e^{-\pi \xi^2 / z}$，其中$\operatorname{Re} z > 0$（@exr:tdis-chirp）。取$z = 1 - ic$时，有$|z| = \sqrt{1 + c^2}$和$\operatorname{Re} \frac1z = \frac{1}{1 + c^2}$，因此
$$ |V_g f(x, \xi)|^2 = \sqrt{\frac{2}{1 + c^2}} \; \exp\!\Big( {-\frac{2\pi (\xi - cx)^2}{1 + c^2}} \Big) . $$ {#eq:uncp-chirp}
时频谱在直线$\xi = cx$上最大，时刻$x$的频率为@fig:uncp-spectrogram。
:::

::: figure fig:uncp-spectrogram {fig=n8-uncp-spectrogram width=0.95}
左图：取$c = 2$时啁啾信号的实部$\cos 2\pi t^2$。右图：它的谱图，画有直线$\xi = 2x$。各条带分别标出$|V_g f|^2$至少达到最大值$0.6325$的$\frac34$、$\frac12$、$\frac14$和$\frac1{16}$的位置。
:::

::: algorithm alg:uncp-stft (高斯窗的谱图)
1. 输入：$\mathbb{R}$上的$f$，一个点$(x, \xi)$，窗的半长$T$和一个数$N$
2. 设定$h = \frac{2T}{N}$和$s_j = -T + jh$用于$j = 0, \dots, N$；设定$V = 0$
3. 对每一个$j$，加上$h \, f(x + s_j) \, 2^{1/4} e^{-\pi s_j^2} e^{-2\pi i (x + s_j) \xi}$到$V$
4. 返回 $|V|^2$
:::

```go file=examples/N8/uncertainty/uncertainty.go region=stft
h := 2 * t / float64(n)
var v complex128
for j := 0; j <= n; j++ {
    s := -t + float64(j)*h
    g := math.Pow(2, 0.25) * math.Exp(-math.Pi*s*s)
    v += complex(h*g, 0) * f(x+s) * cmplx.Exp(complex(0, -2*math.Pi*(x+s)*xi))
}
return real(v)*real(v) + imag(v)*imag(v)
```

对取$c = 2$、$T = 6$和$N = 1200$的啾啾信号，程序在$(1, 2)$处返回$0.6325$，在$(1, 3)$处返回$0.1800$，与@eq:uncp-chirp一致。

窗口越长，频率分辨越清晰，但时间分辨越差。由@thm:uncp-heisenberg，半边长为$\Delta(g)$和$\Delta(\hat g)$的原子的盒形区域，面积至少为$\frac1\pi$。所以没有窗口能同时分辨时间和频率。

## 加博尔格点

1946年，加博尔提出把信号写成格点上原子之和，其中$g_{m, n}(t) = e^{2\pi i n t} g(t - m)$，$m, n \in \mathbb{Z}$，高斯函数为$g$[@gabor1946]。每个面积为$1$的格子对应一个原子（@fig:uncp-gabor）。自然要问：能否找到由这种原子构成的标准正交基。对矩形窗$g = \mathbf{1}_{[0, 1)}$，这些原子确实构成这样的基：它们就是区间$[m, m + 1)$上的傅里叶基。但是$\Delta(\hat g) = \infty$。

::: figure fig:uncp-gabor {fig=n8-uncp-gabor width=0.95}
左：高斯窗的原子$g_{0,0}$和$g_{2,3}$的实部。右：加博尔的格点。每个方框的中心在$(m, n)$，边长为$\Delta(g) = \Delta(\hat g) = 0.2821$，左边两个原子已填色。
:::

巴利安-洛定理说明，这并非偶然。若函数$e^{2\pi i n t} g(t - m)$、$m, n \in \mathbb{Z}$构成$L^2(\mathbb{R})$的正交归一基，则$\lVert tg \rVert \, \lVert \xi \hat g \rVert = \infty$。因此，窗在时域或频域上具有无限散布。我们只陈述，不给证明。巴利安[@balian1981]和洛[@low1985]各自独立发现了这一定理。他们的证明有漏洞，后来才被补上；[@benedetto1994]给出了一个证明。特别地，该格点上的高斯原子不构成正交归一基。

::: check chk:uncp-gabor
1. 设 $f(t) = e^{2\pi i \nu t}$。求高斯窗的 $|V_g f(x, \xi)|^2$。
2. 设 $u(t) = f(t - 5)$。$|V_g u|$与$|V_g f|$有何关系？
3. 对于取方框窗$g = \mathbf{1}_{[0, 1)}$的函数$e^{2\pi i nt/2} g(t - m)$，巴利安-洛定理的哪个假设不成立？
:::
