---
title: 练习
---

::: exercise exr:plch-exp-norms {level=1}
设$a > 0$和$f(x) = e^{-a|x|}$在$\mathbb{R}$上。证明$\lVert f \rVert_2^2 = \frac1a$和$\hat f(\xi) = \frac{2a}{a^2 + 4\pi^2 \xi^2}$。推得$\int_{-\infty}^{\infty} \frac{d\xi}{(a^2 + 4\pi^2 \xi^2)^2} = \frac{1}{4a^3}$。
:::

::: exercise exr:plch-sinc-square {level=1}
设 $a > 0$。求 $\mathbf{1}_{[-a, a]}$的变换，并推导出 $\int_{-\infty}^{\infty} \big( \frac{\sin 2\pi a \xi}{\pi \xi} \big)^2 \, d\xi = 2a$。
:::

::: exercise exr:plch-h3 {level=1}
证明$h_3(x) = 4\sqrt{2\pi} \, (4\pi x^3 - 3x) e^{-\pi x^2}$，并用@prop:ftr-derivative中的导数法则验证$\mathcal{F} h_3 = i h_3$。
:::

::: exercise exr:plch-double {level=2}
证明：对每个$f \in L^2(\mathbb{R}^n)$，对几乎每个$x$，$\mathcal{F}(\mathcal{F} f)(x) = f(-x)$成立。不要使用埃尔米特函数。
:::

::: exercise exr:plch-oscillator {level=2}
证明 $-h_n'' + 4\pi^2 x^2 h_n = 2\pi (2n + 1) h_n$。设 $C$为第6.4节中的算子，$D g = x g + \frac{1}{2\pi} g'$。验证 $D h_n = \frac{2n}{\sqrt{2\pi}} h_{n-1}$，其中右边是 $0$ 对 $n = 0$，并以两种方法计算 $C D + D C$。
:::

::: exercise exr:plch-sinc-cube {level=2}
设 $B = \pi \mathbf{1}_{[-1/(2\pi), 1/(2\pi)]}$。证明 $\hat B(x) = \frac{\sin x}{x}$，计算 $B * B$，并用普朗歇尔定理证明 $\int_{-\infty}^{\infty} \big( \frac{\sin x}{x} \big)^3 \, dx = \frac{3\pi}{4}$。
:::

::: exercise exr:plch-hilbert-cos {level=2}
设$H_\varepsilon$如@prop:plch-principal-value所述。证明对每一个$x$如$\varepsilon \to 0$，有$H_\varepsilon \cos(x) \to \sin x$，尽管$\cos \notin L^2(\mathbb{R})$。
:::

::: exercise exr:plch-hilbert-interval {level=2}
设 $a < b$。证明当 $x \ne a, b$ 时，有 $H \mathbf{1}_{[a, b]}(x) = \frac{1}{\pi} \ln \big| \frac{x - a}{x - b} \big|$，且有 $\int_{-\infty}^{\infty} \frac{1}{\pi^2} \ln^2 \big| \frac{x - a}{x - b} \big| \, dx = b - a$。
:::

::: exercise exr:plch-chirp {level=2}
证明@eq:plch-chirp，并求出$c_p$。说明$c_4 = 1.0676$，且$\lVert \hat f_t \rVert_{4/3} / \lVert f_t \rVert_4 \to \infty$与$t^{1/4}$相似。
:::

::: exercise exr:plch-schwartz-second {level=3}
给出@thm:plch-schwartz的另一个证明。对于$f \in \mathcal{S}(\mathbb{R}^n)$，证明@eq:plch-autocorrelation的自相关函数$A_f$位于$\mathcal{S}(\mathbb{R}^n)$内，并且$\hat A_f = |\hat f|^2$在没有@prop:plch-autocorrelation的情况下成立。然后在$0$处对$A_f$的反演公式进行求值。
:::

::: exercise exr:plch-gauss-proof {level=3}
设 $f \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$ 和 $g = A_f$。证明 $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ 不需要 @thm:plch-schwartz 和 @prop:plch-autocorrelation。

1. 证明$g$连续且可积，且$\hat g = |\hat f|^2$。
2. 设$G_\delta(x) = \delta^{-n/2} e^{-\pi |x|^2 / \delta}$为第五章的高斯核，其中$\hat G_\delta(\xi) = e^{-\pi \delta |\xi|^2}$（@eq:ftr-gauss-kernel）。证明$\int |\hat f|^2 \hat G_\delta = \int g \, G_\delta$。
3. 设 $\delta \to 0$，并得出 $\lVert \hat f \rVert_2 = \lVert f \rVert_2$。
:::

::: exercise exr:plch-generating {level=3}
用生成函数$\sum_{n \ge 0} H_n(y) \frac{t^n}{n!} = e^{2yt - t^2}$证明@prop:plch-hermite-transform。由@eq:plch-rodrigues和泰勒公式推导该恒等式。推导$\sum_n h_n(x) \frac{t^n}{n!}$的闭式表达，进行变换，并比较$t^n$中各项的系数。
:::

::: exercise exr:plch-conjugate {level=3}
对于$f \in L^2(\mathbb{T})$，设$\tilde f \in L^2(\mathbb{T})$的系数为$-i \operatorname{sgn}(n) \hat f(n)$。

1. 证明 $\lVert \tilde f \rVert_2^2 = \lVert f \rVert_2^2 - |\hat f(0)|^2$ 和 $\tilde{\tilde f} = -f + \hat f(0)$。
2. 证明当$f$为实数时，$\tilde f$为实数，且$f + i \tilde f$无负频率。
3. 求 $\tilde f$，其中为 $f(\theta) = \frac{1 - r^2}{1 - 2r \cos \theta + r^2}$、$0 \le r < 1$。
:::

::: exercise exr:plch-projections {level=3}
对于$k = 0, 1, 2, 3$，设$P_k = \frac14 \sum_{j=0}^{3} i^{jk} \mathcal{F}^j$在$L^2(\mathbb{R}^n)$上。仅使用$\mathcal{F}$是酉算子且满足$\mathcal{F}^4 = I$。证明$P_k$是正交投影，满足$P_j P_k = 0$对$j \ne k$和$P_0 + P_1 + P_2 + P_3 = I$，且$\mathcal{F} P_k = (-i)^k P_k$。推得$P_k$的像空间是$(-i)^k$的特征子空间。
:::

::: exercise exr:plch-plancherel-1910 {level=4 source=plancherel1910}
兰兰通过积分的导数定义了变换$f \in L^2(\mathbb{R})$。证明对于几乎每一个$\xi$，
$$ \mathcal{F} f(\xi) = \frac{d}{d\xi} \int_{-\infty}^{\infty} f(x) \, \frac{e^{-2\pi i x \xi} - 1}{-2\pi i x} \, dx . $$
:::

::: exercise exr:plch-wiener {level=4 source=wiener1933}
兰兰以$L^2(\mathbb{R})$为基础，从埃尔米特函数构建了变换。设$e_n = h_n / \lVert h_n \rVert_2$，并定义$W f = \sum_n (-i)^n \langle e_n, f \rangle e_n$。

1. 使用@thm:plch-hermite-basis和@thm:hilb-parseval证明$W$是酉矩阵且$W^4 = I$。
2. 设$a$为实数且$g(x) = e^{-\pi (x - a)^2}$。将$g$按@exr:plch-generating的生成函数展开，并证明$W g = \hat g$。
3. 设 $f \in L^1(\mathbb{R}) \cap L^2(\mathbb{R})$。证明对任意 $n$，有 $\int \hat f \, h_n = \int (W f) \, h_n$。推得 $W f = \hat f$，因而得出 @thm:plch-plancherel的第2部分对 $n = 1$ 成立。
:::

::: exercise exr:plch-hermite-compute {level=2 compute=true}
使用`Hermite`中的`examples/N8/plancherel`来计算$e_0, \dots, e_{19}$在$[-10, 10]$上的步长为$0.001$的值。

1. 用梯形法则计算内积矩阵$\langle e_j, e_k \rangle$，并求其与单位矩阵的最大距离。
2. 用 `Transform` 计算 $\mathcal{F} e_5$，代入 $\xi \in [-3, 3]$，并与 $-i e_5$ 比较。
3. 部分1中的求和结果远超梯形法则的阶数$h^2$，其准确性源于更高级的数值积分方法或更精细的误差控制机制。
:::

::: exercise exr:plch-lean {level=2 lean=true}
在 Mathlib 中，`MeasureTheory.Lp.norm_fourier_eq`指出傅里叶变换在$L^2$上保持范数。用 Lean 语言表述：对任意`f : Lp (α := ℝ) ℂ 2`，都有$\lVert \mathcal{F} f \rVert = \lVert f \rVert$，并利用该引理加以证明。这属于@thm:plch-plancherel的哪一部分？
:::

## 谈谈它

- 积分$\int f(x) e^{-2\pi i x \xi} \, dx$在$f \in L^2$成立时对每一个$\xi$都可能发散，却仍可定义$\mathcal{F} f$。请向同学解释，在何种意义上$\mathcal{F} f$是$f$的变换。
- 这个变换有四个特征值 $1, -i, -1, i$。讨论 $\mathcal{F}^2$ 对一个函数的作用，以及为什么 $\mathcal{F}^4 = I$ 成立。
- 希尔伯特变换保持$L^2$范数，但将有界矩形函数变为无界函数。讨论它在哪些范数下保持可控性。
- 项目：计算$e^{-\pi (1 - i t) x^2}$的截断形式在几个$t$下的变换，并将$|\hat f_t|$与$|f_t|$绘制成图。
