---
title: 答案与解法
---

## 自我检测

::: answer chk:plch-examples
1. $\int e^{-|x|} \, dx = 2$，$\int e^{-2|x|} \, dx = 1$，所以$e^{-|x|}$同时属于这两个空间。函数$\frac{1}{1 + |x|}$不可积，因为$\int_0^R \frac{dx}{1 + x} = \ln(1 + R)$；但$\int \frac{dx}{(1 + |x|)^2} = 2$，所以它属于$L^2$。
2. $\hat s_R(0) = \frac{2}{\pi} \operatorname{Si}(\pi R)$，且它趋于$\frac{2}{\pi} \cdot \frac{\pi}{2} = 1 = \chi(0)$。
3. 距离的平方接近$\frac{1}{\pi^2 R}$（如第6.3节所示），所以距离按$R^{-1/2}$衰减。把$R$乘以$4$后（距离的平方）减半。
:::

::: answer chk:plch-schwartz
1. 这里 $\hat f = f$，两边都等于 $\int e^{-2\pi x^2} \, dx = \frac{1}{\sqrt 2}$。
2. $\check g(x) = \hat g(-x)$，代入$x \mapsto -x$得$\lVert \check g \rVert_2 = \lVert \hat g \rVert_2 = \lVert g \rVert_2$。
3. 取$b = 2\pi$时，$\lVert f \rVert_2^2 = \frac{\sqrt\pi}{2 (2\pi)^{3/2}} = \frac{1}{4\sqrt2 \, \pi}$。由于$\hat f = -i f$，该变换的范数不变。
:::

::: answer chk:plch-extension
1. 给定$\varepsilon > 0$，取$\delta = \varepsilon$。则由$\lVert f - g \rVert < \delta$得$\lVert T f - T g \rVert < \varepsilon$。
2. $f$在$L^1 \cap L^2$内，所以$\mathcal{F} f(\xi) = \int_0^1 e^{-2\pi i x \xi} \, dx = \frac{1 - e^{-2\pi i \xi}}{2\pi i \xi} = e^{-\pi i \xi} \frac{\sin \pi \xi}{\pi \xi}$。
3. 函数$\frac{\sin 2\pi x}{2\pi x} = s(2x)$的变换为$\frac12 \chi(\frac{\xi}{2}) = \frac12 \mathbf{1}_{[-1, 1]}$。两个函数均为实函数，因此积分是$\langle \chi, \frac12 \mathbf{1}_{[-1, 1]} \rangle = \frac12$。
:::

::: answer chk:plch-hermite
1. $H_2 = 2y \cdot 2y - 2 = 4y^2 - 2$，并且$H_3 = 2y (4y^2 - 2) - 4 \cdot 2y = 8y^3 - 12y$。
2. $\lVert h_2 \rVert_2^2 = 2^{3/2} \cdot 2 = 4\sqrt2$.
3. $\mathcal{F} f = -i e_1 + i e_3$，它不是$e_1 + e_3$的倍数，因为$e_1$与$e_3$线性无关。所以$f$不是特征向量。
:::

::: answer chk:plch-convolution
1. $|f g| \le \frac12 (|f|^2 + |g|^2)$，它是可积的。
2. $A_f(x)$是$[0, 2] \cap [-x, 2 - x]$的长度，所以$A_f(x) = \max(2 - |x|, 0)$。
3. 将$y = z + x$代入$A_f(-x) = \int \overline{f(y)} f(y - x) \, dy$。得到$\int \overline{f(z + x)} f(z) \, dz = \overline{A_f(x)}$。
:::

::: answer chk:plch-hilbert
1. $H(H f) = -f$且$\lVert H f \rVert_2 = \lVert f \rVert_2$，由@thm:plch-hilbert-unitary可得。
2. 反射$g \mapsto g(-\cdot)$与$\mathcal{F}$和$\mathcal{F}^{-1}$可交换。因此$\mathcal{F} f$是偶函数；而$m \, \mathcal{F} f$是奇函数，因为$m$是奇函数。故$H f$是奇函数。
3. 这个盒子是有界的，但其希尔伯特变换在$\pm 1$附近是无界的，由@eq:plch-hilbert-box所示。
:::

::: answer chk:plch-lp
1. 对于$p = 1$、$p' = \infty$，它说$\lVert \hat f \rVert_\infty \le \lVert f \rVert_1$。对于$p = 2$，它说$\lVert \mathcal{F} f \rVert_2 \le \lVert f \rVert_2$，这由普朗歇尔定理提升为等式。
2. 利用$q = 2$和$p = 1$，$\lVert \hat f_\lambda \rVert_2 / \lVert f_\lambda \rVert_1 = \lambda^{1/2} \lVert \hat f \rVert_2 / \lVert f \rVert_1$，其在高斯情况下随着$\lambda \to \infty$趋于无界。
3. 对于$p = \frac43$，指数$\frac14 - \frac{1}{2p} = -\frac18$为负数。比值在$|t|$中递减，其在$t = 0$处的值为高斯比$0.936687$。
:::

## 解法

::: solution exr:plch-exp-norms
$\lVert f \rVert_2^2 = 2 \int_0^\infty e^{-2ax} \, dx = \frac1a$。接下来，$\hat f(\xi) = 2 \operatorname{Re} \int_0^\infty e^{-(a + 2\pi i \xi) x} \, dx = 2 \operatorname{Re} \frac{1}{a + 2\pi i \xi} = \frac{2a}{a^2 + 4\pi^2 \xi^2}$。因为$f \in L^1 \cap L^2$，由@thm:plch-plancherel的第2部分得到$4a^2 \int \frac{d\xi}{(a^2 + 4\pi^2 \xi^2)^2} = \frac1a$，而该积分为$\frac{1}{4a^3}$。
:::

::: solution exr:plch-sinc-square
$\int_{-a}^{a} e^{-2\pi i x \xi} \, dx = \frac{e^{2\pi i a \xi} - e^{-2\pi i a \xi}}{2\pi i \xi} = \frac{\sin 2\pi a \xi}{\pi \xi}$。指示函数属于$L^1 \cap L^2$，且$\lVert \mathbf{1}_{[-a, a]} \rVert_2^2 = 2a$，普朗歇尔定理给出了该积分。
:::

::: solution exr:plch-h3
由$y = \sqrt{2\pi} x$、$H_3(y) = 8y^3 - 12y = 4\sqrt{2\pi} \, (4\pi x^3 - 3x)$。令$g = e^{-\pi x^2}$，则$\hat g = g$。$x^k g$的变换为$(\frac{i}{2\pi})^k g^{(k)}$。此处$g' = -2\pi \xi g$和$g''' = (12\pi^2 \xi - 8\pi^3 \xi^3) g$，所以$x g$和$x^3 g$的变换分别为$-i \xi g$和$i (\xi^3 - \frac{3\xi}{2\pi}) g$。因此$\mathcal{F} h_3 = 4\sqrt{2\pi} \, i \, (4\pi \xi^3 - 6\xi + 3\xi) g = i h_3$。
:::

::: solution exr:plch-double
对于$f \in \mathcal{S}(\mathbb{R}^n)$，$\mathcal{F}(\hat f)(x) = \int \hat f(\xi) e^{2\pi i (-x) \cdot \xi} \, d\xi = f(-x)$由@thm:ftr-inversion得出。映射$f \mapsto \mathcal{F} \mathcal{F} f$和$f \mapsto f(-\cdot)$是$L^2(\mathbb{R}^n)$的等距变换，因此它们是连续的。它们在稠密集$\mathcal{S}(\mathbb{R}^n)$上一致，所以在$L^2(\mathbb{R}^n)$上也一致。
:::

::: solution exr:plch-oscillator
在变量$y = \sqrt{2\pi} x$、$C = \frac{1}{\sqrt{2\pi}} (y - \frac{d}{dy})$和$D = \frac{1}{\sqrt{2\pi}} (y + \frac{d}{dy})$中。@prop:plch-hermite-transform的证明给出$C h_n = \frac{1}{\sqrt{2\pi}} h_{n+1}$和$D h_n = \frac{1}{\sqrt{2\pi}} H_n'(y) e^{-y^2/2} = \frac{2n}{\sqrt{2\pi}} h_{n-1}$。因此得到$C D h_n = \frac{n}{\pi} h_n$和$D C h_n = \frac{n + 1}{\pi} h_n$，所以$(C D + D C) h_n = \frac{2n + 1}{\pi} h_n$。另一方面，$\frac{d}{dx}(x g) = x g' + g$给出$C D + D C = 2x^2 - \frac{1}{2\pi^2} \frac{d^2}{dx^2}$。乘以$2\pi^2$即得结论。
:::

::: solution exr:plch-sinc-cube
$\hat B(x) = \pi \int_{-1/(2\pi)}^{1/(2\pi)} e^{-2\pi i x \xi} \, d\xi = \frac{\sin x}{x}$卷积$B * B$是三角形$\pi^2 \max(\frac1\pi - |\xi|, 0)$，其变换为$(\frac{\sin x}{x})^2$由@thm:ftr-convolution给出。所有函数均为实函数，因此帕尔查贝尔定理成立。
$$ \int \Big( \frac{\sin x}{x} \Big)^3 dx = \langle \mathcal{F}(B * B), \mathcal{F} B \rangle = \langle B * B, B \rangle = \pi^3 \int_{-1/(2\pi)}^{1/(2\pi)} \Big( \frac1\pi - |\xi| \Big) d\xi = \pi^3 \cdot \frac{3}{4\pi^2} = \frac{3\pi}{4} . $$
:::

::: solution exr:plch-hilbert-cos
展开$\cos(x - y) = \cos x \cos y + \sin x \sin y$。含有$\frac{\cos y}{y}$的项是奇函数，在对称区间上的积分为$0$。因此$H_\varepsilon \cos(x) = \frac{2}{\pi} \sin x \int_\varepsilon^{1/\varepsilon} \frac{\sin y}{y} \, dy$，由狄利克雷积分可知其趋近于$\sin x$。
:::

::: solution exr:plch-hilbert-interval
设$c = \frac{a + b}{2}$和$r = \frac{b - a}{2}$，所以$\mathbf{1}_{[a, b]}(x) = \mathbf{1}_{[-1, 1]}(\frac{x - c}{r})$。乘子$-i \operatorname{sgn}(\xi)$在$\xi \mapsto r \xi$下以$r > 0$为尺度不变，因此$H$与该缩放及平移均相容。由@eq:plch-hilbert-box，
$$ H \mathbf{1}_{[a, b]}(x) = \frac{1}{\pi} \ln \Big| \frac{(x - c)/r + 1}{(x - c)/r - 1} \Big| = \frac{1}{\pi} \ln \Big| \frac{x - a}{x - b} \Big| . $$
这个函数是实函数，且@thm:plch-hilbert-unitary给出$\lVert H \mathbf{1}_{[a, b]} \rVert_2^2 = b - a$。
:::

::: solution exr:plch-chirp
$\lVert f_t \rVert_p^p = \int e^{-p\pi x^2} \, dx = p^{-1/2}$，所以$\lVert f_t \rVert_p = p^{-1/(2p)}$。由$q = p'$，
$$ \lVert \hat f_t \rVert_q^q = (1 + t^2)^{-q/4} \int e^{-q\pi \xi^2 / (1 + t^2)} \, d\xi = (1 + t^2)^{-q/4} \Big( \frac{1 + t^2}{q} \Big)^{1/2} , $$
所以 $\lVert \hat f_t \rVert_q = q^{-1/(2q)} (1 + t^2)^{-1/4 + 1/(2q)}$。由于 $\frac{1}{2q} = \frac12 - \frac{1}{2p}$，指数是 $\frac14 - \frac{1}{2p}$，且 $c_p = p^{1/(2p)} p'^{-1/(2p')}$。对于 $p = 4$，$c_4 = 4^{1/8} (\frac43)^{-3/8} = 1.0676$，其比值是 $c_4 (1 + t^2)^{1/8}$，数量级为 $t^{1/4}$。
:::

::: hint exr:plch-schwartz-second
$A_f = f^* * f$，其中$f^*(x) = \overline{f(-x)}$，两个施瓦茨函数的卷积仍是施瓦茨函数。$f^*$的变换是$\overline{\hat f}$。反演给出$A_f(0) = \int |\hat f|^2$，以及$A_f(0) = \lVert f \rVert_2^2$。极化可得内积。
:::

::: hint exr:plch-gauss-proof
$|A_f| \le |f^*| * |f|$是可积的，且由@prop:lsp-translation可知$A_f$是连续的。乘法公式（@thm:ftr-multiplication）将高斯函数移到另一边。核函数$\delta^{-n/2} e^{-\pi |x|^2 / \delta}$构成一个近似单位，因此右边趋近于$A_f(0) = \lVert f \rVert_2^2$。由单调收敛定理，左边递增至$\int |\hat f|^2$。
:::

::: hint exr:plch-generating
对$t \mapsto e^{-(y - t)^2}$在$t = 0$处用泰勒公式，并结合@eq:plch-rodrigues，得到生成函数。然后由$\sum_n h_n(x) \frac{t^n}{n!} = e^{t^2} e^{-\pi (x - a)^2}$和$a = \sqrt{2/\pi} \, t$。其变换为$e^{t^2 - \pi \xi^2 - 2\pi i a \xi}$，这正是$\xi$中把$t$换成$-it$后的同一个级数。由控制收敛定理，可以逐项求该级数的变换。
:::

::: hint exr:plch-conjugate
使用第3章的帕塞瓦尔恒等式（@thm:ltwo-parseval-fejer）。$\tilde{\tilde f}$的系数为$(-i \operatorname{sgn} n)^2 \hat f(n)$。一个实$f$具有$\hat f(-n) = \overline{\hat f(n)}$，且该性质得以保持。第3部分中的函数具有系数$r^{|n|}$，并满足$\tilde f(\theta) = \frac{2r \sin \theta}{1 - 2r \cos \theta + r^2}$。
:::

::: hint exr:plch-projections
和 $\sum_{k=0}^{3} i^{jk}$是 $4$，如果 $4$整除 $j$，否则是 $0$。这得到 $\sum_k P_k = I$，结合 $\mathcal{F}^a \mathcal{F}^b = \mathcal{F}^{a + b}$和 $\mathcal{F}^4 = I$，得到 $P_j P_k = 0$，适用于 $j \ne k$和 $P_k^2 = P_k$。由于 $(\mathcal{F}^j)^* = \mathcal{F}^{4 - j}$，因此 $P_k^* = P_k$。如果 $\mathcal{F} f = (-i)^k f$，则 $P_k f = f$。
:::

::: hint exr:plch-plancherel-1910
核是$\int_0^\xi e^{-2\pi i x \eta} \, d\eta$，即$\mathbf{1}_{[0, \xi]}$在$\xi > 0$时的变换，以及$-\mathbf{1}_{[\xi, 0]}$在$\xi < 0$时的变换。对于$u, v \in L^2$，普朗歇尔定理与@eq:plch-rules给出$\int (\mathcal{F} u) v = \int u (\mathcal{F} v)$。因此，该积分等于$\int_0^\xi \mathcal{F} f(\eta) \, d\eta$；由勒贝格微分定理，其导数几乎处处为$\mathcal{F} f(\xi)$。
:::

::: hint exr:plch-wiener
第2部分中，$g = e^{-\pi a^2 / 2} \sum_n h_n \frac{t^n}{n!}$ 与 $t = \sqrt{\pi/2} \, a$，一个在 $L^2$ 中收敛的级数，以及 @exr:plch-generating 的提示得到 $W g = \hat g$。第3部分中，乘法公式（@thm:ftr-multiplication）与 @prop:plch-hermite-transform 得到 $\int \hat f \, h_n = \int f \, \hat h_n = (-i)^n \int f \, h_n$，而这等于 $\int (W f) \, h_n$。因此，$\hat f - W f$ 是一个有界函数与一个属于 $L^2$ 的函数之和，并且对每一个 $h_n$ 都积分得到 $0$。@thm:plch-hermite-basis 的证明只需 $\int |u(x)| e^{-\pi x^2 + 2\pi |x \xi|} \, dx < \infty$，而该式对这样的 $u$ 成立。因此，$\hat f = W f$ 几乎处处成立。
:::

::: solution exr:plch-hermite-compute
包装的测试发现，矩阵的每一项与单位矩阵的差异小于$10^{-14}$，且$\mathcal{F} e_5$在每一点处与$-i e_5$的差异小于$10^{-14}$。根据欧拉-麦克劳林公式，梯形法则的误差是积分函数在$\pm 10$处奇数阶导数的若干项之和。对于埃尔米特函数而言，这些导数远低于舍入误差，因此该法则在舍入误差范围内是精确的。
:::

::: solution exr:plch-lean
这是@thm:plch-plancherel的第一部分，变换保持$L^2$的范数。符号`𝓕`源自`open FourierTransform`。

```lean
import Mathlib.Analysis.Fourier.LpSpace

open MeasureTheory FourierTransform

example (f : Lp (α := ℝ) ℂ 2) : ‖𝓕 f‖ = ‖f‖ :=
  MeasureTheory.Lp.norm_fourier_eq f
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
