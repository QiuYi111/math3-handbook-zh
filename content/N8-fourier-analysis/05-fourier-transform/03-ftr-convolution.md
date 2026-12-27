---
title: 卷积、导数与衰减
---

对$f, g \in L^1(\mathbb{R}^n)$，卷积$(f * g)(x) = \int_{\mathbb{R}^n} f(x - y) \, g(y) \, dy$对几乎所有$x$绝对收敛，且$\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$（@def:fub-convolution，@prop:fub-convolution-l1）。在圆周上，卷积变成系数的乘积（@thm:fser-convolution）。在$\mathbb{R}^n$上，证明是同样的交换积分，但没有因子出现。

::: theorem thm:ftr-convolution (卷积定理)
设$f, g \in L^1(\mathbb{R}^n)$。则对每个$\xi \in \mathbb{R}^n$，有$\widehat{f * g}(\xi) = \hat f(\xi) \, \hat g(\xi)$。
:::

::: proof
函数$(x, y) \mapsto f(x - y) g(y) e^{-2\pi i x \cdot \xi}$在$\mathbb{R}^n \times \mathbb{R}^n$上可积，因为由 Tonelli 定理（@thm:fub-tonelli），其模的积分等于$\lVert f \rVert_1 \lVert g \rVert_1$。由@thm:fub-fubini，可以先对$x$积分。写出$e^{-2\pi i x \cdot \xi} = e^{-2\pi i (x - y) \cdot \xi} e^{-2\pi i y \cdot \xi}$，并作代换$x = z + y$，
$$ \widehat{f * g}(\xi) = \int_{\mathbb{R}^n} g(y) \, e^{-2\pi i y \cdot \xi} \Big( \int_{\mathbb{R}^n} f(z) \, e^{-2\pi i z \cdot \xi} \, dz \Big) dy = \hat f(\xi) \, \hat g(\xi) . $$
:::

::: lean thm:ftr-convolution
:::

卷积在$L^1(\mathbb{R}^n)$中没有单位元。若对所有$f$都有$f * u = f$，则$\hat f \hat u = \hat f$；取$f(x) = e^{-\pi |x|^2}$，其变换没有零点，这就迫使$\hat u = 1$。这与@thm:ftr-riemann-lebesgue矛盾。第5.6节用一族高斯函数代替单位元，正如第2章用好核代替单位元。

对$x$求导变成乘$2\pi i \xi_j$，而乘法乘$x_j$变成对$\xi$求导。用$\partial_j$表示$\frac{\partial}{\partial x_j}$。

::: proposition prop:ftr-derivative (导数与矩) {lean="none: this library has it only in one variable, not in every dimension"}
设$f \in L^1(\mathbb{R}^n)$，且$1 \le j \le n$。

1. 如果$f$是$C^1$的，且$\partial_j f \in L^1(\mathbb{R}^n)$，那么$\widehat{\partial_j f}(\xi) = 2\pi i \xi_j \, \hat f(\xi)$。
2. 若$x_j f \in L^1(\mathbb{R}^n)$，则$\hat f$在$\xi_j$上有连续的偏导数，且$\frac{\partial \hat f}{\partial \xi_j}(\xi) = \widehat{g}(\xi)$，其中$g(x) = -2\pi i x_j f(x)$。
:::

::: proof
第一部分。取$j = 1$，把$x = (t, x')$中的$t \in \mathbb{R}$写出。由@thm:fub-fubini，对几乎所有$x'$，$f(\cdot, x')$和$\partial_1 f(\cdot, x')$都在$\mathbb{R}$上可积。对这样的$x'$，当$t \to \pm \infty$时，$f(t, x') = f(0, x') + \int_0^t \partial_1 f(s, x') \, ds$有极限，且该极限为$0$，因为$f(\cdot, x')$可积。在$[-R, R]$上分部积分，取$R \to \infty$，得
$$ \int_{\mathbb{R}} \partial_1 f(t, x') \, e^{-2\pi i t \xi_1} \, dt = 2\pi i \xi_1 \int_{\mathbb{R}} f(t, x') \, e^{-2\pi i t \xi_1} \, dt . $$
乘以$e^{-2\pi i x' \cdot \xi'}$，并对$x'$积分。

第二部分。$f(x) e^{-2\pi i x \cdot \xi}$关于$\xi_j$的导数是$-2\pi i x_j f(x) e^{-2\pi i x \cdot \xi}$，其模为$2\pi |x_j f(x)|$，这是一个与$\xi$无关的可积界。由@thm:mct-parameter-derivative，可以在积分号下求导。导数是$\hat g$，由@thm:ftr-riemann-lebesgue知它连续。
:::

重复这两部分就得到多重指标法则。对$\alpha = (\alpha_1, \dots, \alpha_n)$，记$x^\alpha = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$、$\partial^\alpha = \partial_1^{\alpha_1} \cdots \partial_n^{\alpha_n}$和$|\alpha| = \alpha_1 + \dots + \alpha_n$。若$f$属于$C^k$，且对$|\alpha| \le k$有$\partial^\alpha f \in L^1$，则
$$ \widehat{\partial^\alpha f}(\xi) = (2\pi i \xi)^\alpha \hat f(\xi) , \qquad |\xi^\alpha| \, |\hat f(\xi)| \le (2\pi)^{-|\alpha|} \lVert \partial^\alpha f \rVert_1 . $$ {#eq:ftr-decay}
对$\alpha = 0$与$\alpha$求和，并结合$|\alpha| = k$，得到$|\hat f(\xi)| \le C (1 + |\xi|)^{-k}$。将其应用于$\partial^\alpha f$，则@thm:ftr-riemann-lebesgue将其细化为$|\xi|^k \hat f(\xi) \to 0$。若$x^\alpha f \in L^1$对$|\alpha| \le k$成立，则$\hat f$为$C^k$。这便是第1.4节的词典（@prop:fser-decay）：$f$的光滑性带来$\hat f$的衰减，而$f$的衰减则带来$\hat f$的光滑性。

第5.1节的各对函数展示了两方面。函数$e^{-|x|}$在$0$处不可导，但它是可积函数$-\operatorname{sign}(x) e^{-|x|}$的积分。用同样的分部积分，第一部分对这类函数成立，所以$|\xi \hat f(\xi)|$有界。它的变换按$\xi^{-2}$衰减，比上述界多一个幂次。原因是导数在$0$处跳跃了$-2$，而一次跳跃带来因子$\frac{1}{\xi}$，就像对指示函数那样。@fig:ftr-smoothness在数轴上把它与高斯函数作比较。高斯函数的所有导数都可积，其变换比任意幂都快地衰减。反过来，$e^{-|x|}$衰减快，所以它的变换光滑。指示函数的变换$\frac{\sin \pi \xi}{\pi \xi}$甚至解析，因为指示函数有紧支集。

::: figure fig:ftr-smoothness {fig=n8-ftr-smoothness width=0.95}
(a) $e^{-|x|}$在 $0$ 处有拐角，而 $e^{-\pi x^2}$ 是光滑的。(b) 图示为它们的变换 $\frac{2}{1 + 4\pi^2 \xi^2}$（实线）和 $e^{-\pi \xi^2}$（虚线），定义在 $[0, 3]$ 上，采用对数坐标。在 $\xi = 3$ 处，前者为 $0.0056$，数量级为 $\xi^{-2}$，后者为 $5.3 \cdot 10^{-13}$，位于图框之下。
:::

通过 @thm:ftr-convolution，常系数微分方程转化为代数问题。例如，$u - u'' = f$ 在 $\mathbb{R}$ 上变为 $(1 + 4\pi^2 \xi^2) \hat u = \hat f$，因此得到 $\hat u = \frac12 \cdot \frac{2}{1 + 4\pi^2 \xi^2} \hat f$。根据 @ex:ftr-four 的第2部分，这即是 $\frac12 e^{-|x|} * f$ 的变换。一旦第5.6节证明了该变换是一一对应的，那么对于 $f$ 连续且可积的情况，$u = \frac12 e^{-|x|} * f$ 是唯一满足 $C^2$ 的解，且 $u$、$u'$ 和 $u''$ 均可积。第8章在 $\mathbb{R}^3$ 中发现了相同的核，即 $\frac{e^{-|x|}}{4\pi |x|}$。

::: check chk:ftr-convolution
1. 计算 $\mathbf{1}_{[-1/2, 1/2]} * \mathbf{1}_{[-1/2, 1/2]}$，并用 @thm:ftr-convolution求其变换。
2. 利用@prop:ftr-derivative的第2部分，由$\frac{2}{1 + 4\pi^2 \xi^2}$在$0$处的二阶导数计算$\int x^2 e^{-|x|} \, dx$。
3. 为什么@eq:ftr-decay不适用于$\mathbf{1}_{[-1/2, 1/2]}$与$k = 1$？
:::
