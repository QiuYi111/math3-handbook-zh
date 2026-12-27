---
title: 练习
---

::: exercise exr:ftr-exp-scaled {level=1}
设 $a > 0$。直接计算 $e^{-a|x|}$ 在 $\mathbb{R}$ 上的变换，再利用 @ex:ftr-four 的第2部分与 @prop:ftr-rules 的第3部分求解。验证其在 $\xi = 0$ 处的值为 $\int e^{-a|x|} \, dx$。
:::

::: exercise exr:ftr-gaussian-scaled {level=1}
设 $a > 0$。使用 @thm:ftr-gaussian求 $e^{-\pi a x^2}$ 和 $e^{-x^2/2}$ 在 $\mathbb{R}$上的变换。对于哪些 $a$，$e^{-\pi a x^2}$是其自身的变换？
:::

::: exercise exr:ftr-interval {level=1}
设 $a < b$。直接计算 $\mathbf{1}_{[a, b]}$的变换。然后利用框 $\chi$及 @prop:ftr-rules中的第1部分和第3部分得到它。验证其被 $b - a$有界，并且当 @thm:ftr-riemann-lebesgue所述时趋于 $0$。
:::

::: exercise exr:ftr-modulated {level=1}
设 $a > 0$。求 $e^{-\pi x^2} \cos 2\pi a x$ 的拉普拉斯变换，使用 @prop:ftr-rules 的第2部分。画出 $a = 2$ 的图像，并说明其质量位置。
:::

::: exercise exr:ftr-triangle {level=2}
1. 计算 $\hat \Lambda$ 于 $\Lambda(x) = \max(1 - |x|, 0)$，通过直接积分求解，并与第5.7节结果比较。
2. 证明$\Lambda * \Lambda$的变换为$\big( \frac{\sin \pi \xi}{\pi \xi} \big)^4$，并推导出$\int_{-\infty}^{\infty} \big( \frac{\sin \pi \xi}{\pi \xi} \big)^4 d\xi = \int \Lambda^2 = \frac23$。
:::

::: exercise exr:ftr-derivative-gaussian {level=2}
设 $g(x) = e^{-\pi x^2}$。

1. 用@prop:ftr-derivative的第2部分证明$x g$的变换为$-i \xi \, e^{-\pi \xi^2}$。
2. 证明$x^2 g$的变换为$\big( \frac{1}{2\pi} - \xi^2 \big) e^{-\pi \xi^2}$。
3. 推导出$h(x) = \big( x^2 - \frac{1}{4\pi} \big) g(x)$满足$\hat h = -h$，且$x g$满足$\widehat{xg} = -i \, x g$作为函数。
:::

::: exercise exr:ftr-slow-decay {level=2}
设$0 < a \le 1$和$f_a(x) = x^{a-1} e^{-x}$对于$x > 0$，以$f_a(x) = 0$对应$x \le 0$。

1. 证明$f_a \in L^1(\mathbb{R})$和$\hat f_a(\xi) = \Gamma(a) (1 + 2\pi i \xi)^{-a}$中的主幂项。先在实变量$s > 0$中证明$\int_0^\infty x^{a-1} e^{-sx} \, dx = \Gamma(a) s^{-a}$中的恒等式，再利用恒等式定理推广到$\operatorname{Re} s > 0$。
2. 推导出$|\hat f_a(\xi)|$的阶为$|\xi|^{-a}$，因此$\hat f_a \notin L^1$。已知$p > 0$，找一个可积的$f$，其变换不是$O(|\xi|^{-p})$。
:::

::: exercise exr:ftr-radial-plane {level=2}
设$f(x) = g(|x|)$在$\mathbb{R}^2$上是径向且可积的，且设$J_0(z) = \frac{1}{2\pi} \int_0^{2\pi} e^{-iz\cos\theta} \, d\theta$。

1. 用极坐标证明 $\hat f(\xi) = 2\pi \int_0^\infty g(r) J_0(2\pi |\xi| r) \, r \, dr$。
2. 将第1部分应用于$e^{-\pi |x|^2}$和$e^{-|x|}$，并写出$J_0$中两个积分，它们分别由@thm:ftr-gaussian和@eq:ftr-exp-rn求出。
:::

::: exercise exr:ftr-multiplication-check {level=2}
将@thm:ftr-multiplication应用于$f(x) = e^{-|x|}$，并把$g = \chi$代入方框中的公式，以证明
$$ \int_{-\infty}^{\infty} e^{-|x|} \, \frac{\sin \pi x}{\pi x} \, dx = \frac{2}{\pi} \arctan \pi . $$
:::

::: exercise exr:ftr-heat {level=2}
设 $f \in \mathcal{S}(\mathbb{R})$。假设 $u(t, x)$ 满足 $\partial_t u = \partial_x^2 u$，其中 $t > 0$，允许在积分号内求导（要求 $u(t, \cdot) \in \mathcal{S}(\mathbb{R})$），且当 $t \to 0$ 时，$u(t, \cdot) \to f$ 在 $L^1$ 中。

1. 证明 $\hat u(t, \xi) = e^{-4\pi^2 t \xi^2} \hat f(\xi)$。
2. 由$K_t(x) = \frac{1}{\sqrt{4\pi t}} e^{-x^2/(4t)}$推导出$u(t, \cdot) = K_t * f$，并将$K_t$与@eq:ftr-gauss-kernel的核$G_\delta$联系起来。
:::

::: exercise exr:ftr-lean {level=2 lean=true}
在 Mathlib 中，`𝓕 f`是`f : ℝ → ℂ`以`𝐞 (-⟪x, ξ⟫)`为核的变换，即$e^{-2\pi i x\xi}$，而`Real.zero_at_infty_fourier`是黎曼-勒贝格引理。在 Lean 中陈述`𝓕 f`沿`cocompact ℝ`趋于`0`，并用该引理证明之，解释为何该引理无需假设`f`可积。
:::

::: exercise exr:ftr-trapezoid {level=2 compute=true}
运行 `Transform` of `examples/N8/ftrans` on $e^{-|x|}$ with $A = 40$ 和 $M = 8000$，所以 $h = 0.01$，在 $\xi = 0, 0.25, \dots, 2.25$处。检查在每一点上的误差是否接近 $\frac{h^2}{6} = 1.6667 \cdot 10^{-5}$。然后证明梯形和在整个 $h\mathbb{Z}$ 上等于 $\frac{h(1 - q^2)}{1 - 2q\cos 2\pi h \xi + q^2}$ 与 $q = e^{-h}$，通过求和两个等比级数。求其在 $\xi = 0$ 处的值 $h \coth \frac{h}{2}$，并展开在 $h$ 中以解释误差 $\frac{h^2}{6}$。
:::

::: exercise exr:ftr-rl-translation {level=3}
给出极限@thm:ftr-riemann-lebesgue的另一种证明。对于$\xi \ne 0$，令$h = \frac{\xi}{2|\xi|^2}$。

1. 证明 $e^{-2\pi i h \cdot \xi} = -1$，并推导出 $\hat f(\xi) = -\int f(x - h) e^{-2\pi i x \cdot \xi} \, dx$。
2. 推导$|\hat f(\xi)| \le \frac12 \lVert f - f(\cdot - h) \rVert_1$，并得出@prop:lsp-translation。
:::

::: exercise exr:ftr-schwartz-bounds {level=3}
设 $n = 1$ 和 $f \in \mathcal{S}(\mathbb{R})$。

1. 证明 $\lVert f \rVert_1 \le \pi \big( \lVert f \rVert_{0,0} + \lVert f \rVert_{2,0} \big)$。
2. 使用@eq:ftr-schwartz-rule来证明$\lVert \hat f \rVert_{1,1} \le \pi \big( \lVert f \rVert_{0,0} + \lVert f \rVert_{1,1} + \lVert f \rVert_{2,0} + \lVert f \rVert_{3,1} \big)$。
3. 计算$f(x) = e^{-\pi x^2}$左右两边的值。
:::

::: exercise exr:ftr-abel-inversion {level=3}
证明 @thm:ftr-inversion 中的第 2 部分，将 $n = 1$ 替换为 $e^{-2\pi t |\xi|}$ 作为高斯因子。令 $P_t(x) = \frac{t}{\pi(t^2 + x^2)}$ 替代 $t > 0$。

1. 证明$\hat P_t(\xi) = e^{-2\pi t |\xi|}$，且$P_t$是良好的核函数作为$t \to 0$。
2. 证明$\int \hat f(\xi) e^{-2\pi t|\xi|} e^{2\pi i x \xi} \, d\xi = (P_t * f)(x)$，并依照@thm:ftr-inversion的证明完成。
:::

::: exercise exr:ftr-gaussian-ode {level=3}
证明@thm:ftr-gaussian的第一部分，不使用围道。设$g(x) = e^{-\pi x^2}$。

1. 证明$g' = -2\pi x g$，并利用@prop:ftr-derivative的两部分得到$\hat g\,' = -2\pi \xi \, \hat g$。
2. 推导$\hat g(\xi) = \hat g(0) e^{-\pi \xi^2}$，由@thm:gaussian-integral求得$\hat g(0)$。
3. 由@thm:fub-fubini和@prop:ftr-rules的第3部分推导出@thm:ftr-gaussian的第2部分。
:::

::: exercise exr:ftr-fourier-integral {level=4 source=fourier1822}
在《分析理论》第九章中，傅里叶写道，将一个偶函数$F$表示在直线上
$$ \frac{\pi}{2} F(x) = \int_0^\infty \cos qx \Big( \int_0^\infty F(\alpha) \cos q\alpha \, d\alpha \Big) dq . $$
在第346条中，他通过将外层积分替换为一个步长很小的和（见$q$）来求得结果，这与@eq:ftr-riemann-sum中的方法类似。

1. 证明当$F$为偶数且$F, \hat F \in L^1$成立时，该公式是@thm:ftr-inversion的第2部分。
2. 用傅里叶的方法，将 $F$ 拆分为其偶部和奇部，写出 $F$ 既非偶函数也非奇函数的通用形式。
3. 阅读傅里叶关于求和与积分之间的论述，指出其中未加证明地使用了哪一种极限交换。证明该公式在方框$\chi$的每一点处以@prop:ftr-dirichlet-integral所定义的广义意义成立。
:::

::: exercise exr:ftr-schwartz-book {level=4 source=schwartz1950}
在斯瓦茨《分布理论》第二卷第七章中，他通过要求对所有 $\alpha$ 和 $\beta$，$x^\alpha \partial^\beta f(x) \to 0$ 等于 $|x| \to \infty$ 来定义 $\mathcal{S}$。

1. 这给出了与@def:ftr-schwartz相同的空间以及相同的序列收敛性。
2. 证明：若$f_k \to f$在$\mathcal{S}(\mathbb{R}^n)$中，则对$1 \le p \le \infty$，$f_k \to f$在$L^p(\mathbb{R}^n)$中。由@prop:ftr-schwartz-dense，$\mathcal{S}(\mathbb{R}^n)$是$L^p$的稠密子空间（对$p < \infty$），且收敛性更强。
3. 兰兰先证明变换把$\mathcal{S}$映射到自身，再对分布作变换。解释为何对温和分布$\hat T(\varphi) = T(\hat\varphi)$作变换时，@thm:ftr-schwartz-invariant和@thm:ftr-multiplication都需要。
:::

## 谈谈它

- 函数在直线上的变换，这里被定义为傅里叶系数在周期不断变长时的极限。解释给同学听：为什么对$n$的求和变成对$\xi$的积分，以及什么起着$\frac{1}{L}$的作用。
- 一个狭窄的函数具有一个宽广的变换，一个平滑的函数具有一个快速衰减的变换。用 @fig:ftr-dilation 和 @fig:ftr-smoothness 来用语言解释这两种现象，不使用公式。
- 卷积定理将一个困难的运算转化为乘积。讨论为何高斯函数——其自身就是变换的结果——在逆变换的证明中是平滑核的自然选择。
- 盒子的变换不可积，但盒子在每一点都被恢复。讨论“恢复”在@thm:ftr-inversion和@prop:ftr-dirichlet-integral中分别意味着什么。
- 项目：编写一个程序，根据函数的采样值，利用@alg:ftr-quadrature计算其变换，并用@alg:ftr-inverse进行反变换。尝试使用矩形函数、三角函数和$e^{-|x|}$，展示往返过程中的误差如何依赖于$h$、$A$和$R$。
