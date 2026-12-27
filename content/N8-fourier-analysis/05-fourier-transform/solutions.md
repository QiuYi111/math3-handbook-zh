---
title: 答案与解法
---

## 自我检测

::: answer chk:ftr-examples
1. $\int_0^1 e^{-2\pi i x \xi} \, dx = \frac{1 - e^{-2\pi i \xi}}{2\pi i \xi} = e^{-\pi i \xi} \, \frac{\sin \pi \xi}{\pi \xi}$，在$\xi = 0$处取值为$1$，长度为$[0, 1]$。
2. @prop:res-gaussian-fourier给出$\int e^{-x^2} e^{i\eta x} \, dx = \sqrt\pi \, e^{-\eta^2/4}$。在$\eta = -2\pi\xi$时，变换为$\sqrt\pi \, e^{-\pi^2 \xi^2}$。在$0$处，它为$\sqrt\pi = \int e^{-x^2} \, dx$。
3. 对于奇数 $n$，其因子是 $1 + e^{-2} = 1.1353$。这些点在偶数 $n$时为曲线乘以 $0.8647$，在奇数 $n$时为曲线乘以 $1.1353$，因此交替地位于曲线之下和之上。
:::

::: answer chk:ftr-l1
1. $\mathbf{1}_{[0,1]}(x) = \chi(x - \frac12)$，因此变换为 $e^{-\pi i \xi} \frac{\sin \pi \xi}{\pi \xi}$。
2. $e^{-|x|} \cos 2\pi x = \frac12 (e^{2\pi i x} + e^{-2\pi i x}) e^{-|x|}$的变换为$\frac{1}{1 + 4\pi^2 (\xi - 1)^2} + \frac{1}{1 + 4\pi^2 (\xi + 1)^2}$。
3. 交换矩阵$A$是正交且对称的，因此@prop:ftr-rules的第3部分给出$\hat f(\xi_1, \xi_2) = \hat f(\xi_2, \xi_1)$。
:::

::: answer chk:ftr-convolution
1. 卷积是$\Lambda(x) = \max(1 - |x|, 0)$，即两个区间重叠的长度。其变换是$\big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$。
2. 第2部分用了两次，得到$\hat f\,''(0) = -4\pi^2 \int x^2 f$。由于$\frac{2}{1 + 4\pi^2 \xi^2} = 2 - 8\pi^2 \xi^2 + \cdots$，有$\hat f\,''(0) = -16\pi^2$和$\int x^2 e^{-|x|} \, dx = 4$。
3. 方波不连续，因此它不是$C^1$，也没有可积的导数。它的变换只以$\frac{1}{\pi|\xi|}$的速度衰减。
:::

::: answer chk:ftr-gaussian
1. $e^{-\pi y^2/4}$是$e^{-\pi \delta y^2}$，取$\delta = \frac14$时，它的变换是$2 e^{-4\pi \xi^2}$。平移$1$使它乘以$e^{-2\pi i \xi}$，所以变换是$2 e^{-2\pi i \xi} e^{-4\pi \xi^2}$。
2. $M_2 = \frac{1}{2\pi} M_0 = \frac{1}{2\pi}$和$M_4 = \frac{3}{2\pi} M_2 = \frac{3}{4\pi^2}$。该公式给出$\frac{2!}{1! \cdot 4\pi}$和$\frac{4!}{2! \cdot 16\pi^2}$，数值相同。
3. $A = \operatorname{diag}(1, 4)$与$\sqrt{\det A} = 2$结合，因此变换为$\frac12 e^{-\pi (\xi_1^2 + \xi_2^2/4)}$。
:::

::: answer chk:ftr-schwartz
1. 是：它是多项式乘以高斯函数。否：$\sin(e^{x^2})$的$k$阶导数包含$(2x)^k e^{k x^2} \sin^{(k)}(e^{x^2})$，而当$k = 4 > \pi$时，它与$e^{-\pi x^2}$的乘积无界。
2. $x e^{-\pi x^2}$的最大值出现在$x = (2\pi)^{-1/2}$，其值为$(2\pi)^{-1/2} e^{-1/2} = 0.24197$。
3. 取$\alpha = (1, 0)$和$\beta = (0, 1)$。常数是$\frac{-2\pi i}{2\pi i} = -1$，且$g = \partial_1 (x_2 f) = x_2 \, \partial_1 f$。所以$\xi_1 \, \partial_2 \hat f = -\widehat{x_2 \, \partial_1 f}$。
:::

::: answer chk:ftr-inversion
1. 两边都等于$\int e^{-2\pi y^2} \, dy = \frac{1}{\sqrt2}$。
2. $\check g(x) = \int e^{-\pi \xi^2} e^{2\pi i (x + 1) \xi} \, d\xi = e^{-\pi (x + 1)^2}$.
3. $f(x) = \frac{1}{\pi (1 + x^2)}$，由@ex:ftr-four的柯西列得出。任何其他的此类$f$几乎处处与之相等，由@cor:ftr-injective可知。
:::

::: answer chk:ftr-table
1. $\frac{1}{a^2 + x^2} = \frac{\pi}{a^2} \, C(\frac{x}{a})$，其中$C(x) = \frac{1}{\pi(1 + x^2)}$。@prop:ftr-rules的第3部分给出变换$\frac{\pi}{a} e^{-2\pi a |\xi|}$。
2. 它是$\int \hat \Lambda(\xi) e^{2\pi i \xi / 2} \, d\xi = \Lambda(\frac12) = \frac12$的实部。
3. 级数的第一项是$\frac{(z/2)^{3/2}}{\Gamma(5/2)}$，其为$\Gamma(\frac52) = \frac{3\sqrt\pi}{4}$。因此在$0$处的变换为$\frac{\pi^{3/2}}{\Gamma(5/2)} = \frac{4\pi}{3}$。
:::

::: answer chk:ftr-link-p3
1. $\varphi(t) = \hat\chi(-\frac{t}{2\pi}) = \frac{\sin(t/2)}{t/2}$.
2. 一条分布定律未必有密度，例如点质量或康托尔分布。@cor:ftr-injective讲的是$L^1$中的函数，因此只涵盖有密度的分布。
3. $\hat f(\xi) = \int_0^\infty e^{-(1 + 2\pi i \xi) x} \, dx = \frac{1}{1 + 2\pi i \xi}$和$\varphi(t) = \frac{1}{1 - it}$。于是$|\varphi(t)| = (1 + t^2)^{-1/2}$，它不可积。它不可积，因为密度在$0$和@prop:chf-density处跃变会使它连续。
:::

## 解法

::: solution exr:ftr-exp-scaled
直接地，$\int e^{-a|x|} e^{-2\pi i x \xi} \, dx = 2 \operatorname{Re} \int_0^\infty e^{-(a + 2\pi i \xi) x} \, dx = 2 \operatorname{Re} \frac{1}{a + 2\pi i \xi} = \frac{2a}{a^2 + 4\pi^2 \xi^2}$。由@prop:ftr-rules的第3部分结合$\delta = a$，变换为$\frac1a \cdot \frac{2}{1 + 4\pi^2 \xi^2 / a^2}$，是同一个函数。在$\xi = 0$处，其值为$\frac2a = \int e^{-a|x|} \, dx$。
:::

::: solution exr:ftr-gaussian-scaled
由@thm:ftr-gaussian的第2部分结合$\delta = a$得到$a^{-1/2} e^{-\pi \xi^2 / a}$。取$a = \frac{1}{2\pi}$，则$e^{-x^2/2}$的变换为$\sqrt{2\pi} \, e^{-2\pi^2 \xi^2}$。该变换恰好等于函数，当且仅当$a^{-1/2} = 1$且$\frac1a = a$，即$a = 1$。
:::

::: solution exr:ftr-interval
$\int_a^b e^{-2\pi i x \xi} \, dx = \frac{e^{-2\pi i a \xi} - e^{-2\pi i b \xi}}{2\pi i \xi} = e^{-\pi i (a + b) \xi} \, \frac{\sin \pi (b - a) \xi}{\pi \xi}$。取$c = \frac{a + b}{2}$和$\ell = b - a$，在两端点之间得到$\mathbf{1}_{[a,b]}(x) = \chi(\frac{x - c}{\ell})$。由@prop:ftr-rules的第3部分和第1部分得到$\ell \, \hat\chi(\ell \xi) \, e^{-2\pi i c \xi}$，是同一个函数。由于$|\sin t| \le |t|$，其模不超过$\ell$，也不超过$\frac{1}{\pi |\xi|}$，而后者趋于$0$。
:::

::: solution exr:ftr-modulated
$\cos 2\pi a x = \frac12 (e^{2\pi i a x} + e^{-2\pi i a x})$，因此变换为$\frac12 \big( e^{-\pi (\xi - a)^2} + e^{-\pi (\xi + a)^2} \big)$。当$a = 2$时，它有两个高度接近$\frac12$的峰，中心在$\pm 2$，在$0$附近的质量很小。频率为$a$的振荡把变换的质量移到$\pm a$。
:::

::: solution exr:ftr-triangle
1. $\Lambda$是偶函数，因此$\hat \Lambda(\xi) = 2 \int_0^1 (1 - x) \cos kx \, dx$结合$k = 2\pi\xi$。分部积分得到$\int_0^1 (1 - x) \cos kx \, dx = \frac{1 - \cos k}{k^2}$。所以$\hat\Lambda(\xi) = \frac{2 (1 - \cos 2\pi\xi)}{4\pi^2 \xi^2} = \frac{\sin^2 \pi \xi}{\pi^2 \xi^2}$，如第5.7节所述。
2. 由@thm:ftr-convolution可知，$\Lambda * \Lambda$的变换为$\hat\Lambda^2$，且该变换可积。$\Lambda * \Lambda$是连续的，因此@thm:ftr-inversion的第2部分在$0$处给出$\int \hat\Lambda^2 = (\Lambda * \Lambda)(0) = \int \Lambda(y) \Lambda(-y) \, dy = 2 \int_0^1 (1 - x)^2 \, dx = \frac23$。
:::

::: solution exr:ftr-derivative-gaussian
1. 由@prop:ftr-derivative的第2部分得到$\hat g\,' = \widehat{-2\pi i x g}$。由于$\hat g\,'(\xi) = -2\pi \xi e^{-\pi\xi^2}$，$\widehat{xg}(\xi) = \frac{-2\pi\xi}{-2\pi i} e^{-\pi\xi^2} = -i\xi e^{-\pi\xi^2}$。
2. 两次应用第2部分，得$\hat g\,'' = \widehat{(-2\pi i x)^2 g} = -4\pi^2 \widehat{x^2 g}$。由于$\hat g\,''(\xi) = (4\pi^2 \xi^2 - 2\pi) e^{-\pi\xi^2}$，$\widehat{x^2 g}(\xi) = (\frac{1}{2\pi} - \xi^2) e^{-\pi\xi^2}$。
3. $\hat h(\xi) = (\frac{1}{2\pi} - \xi^2 - \frac{1}{4\pi}) e^{-\pi\xi^2} = -(\xi^2 - \frac{1}{4\pi}) e^{-\pi\xi^2} = -h(\xi)$。第1部分说明，$\widehat{xg}$是函数$\xi \mapsto \xi g(\xi)$的$-i$倍。它们是第6章的特征值$-1$和$-i$。
:::

::: solution exr:ftr-slow-decay
1. 在$0$附近，$x^{a-1}$可积，因为$a > 0$；而$e^{-x}$使尾部可积。对实数$s > 0$，代换$y = sx$给出$\int_0^\infty x^{a-1} e^{-sx} \, dx = \Gamma(a) s^{-a}$。两边在$\operatorname{Re} s > 0$上全纯：左边可由积分号下求导得到，因为它在$\operatorname{Re} s \ge \sigma > 0$上被$x^{a-1}(1 + x) e^{-\sigma x}$控制。由恒等定理，两边在该区域相等。令$s = 1 + 2\pi i \xi$。
2. $|\hat f_a(\xi)| = \Gamma(a) (1 + 4\pi^2 \xi^2)^{-a/2}$，其增长类似$\Gamma(a) (2\pi |\xi|)^{-a}$。当$a \le 1$时，它不可积。给定$p > 0$，取$a = \min(p, 1)/2$中的$f_a$，其变换不是$O(|\xi|^{-p})$。
:::

::: solution exr:ftr-radial-plane
1. 由@prop:ftr-radial，可取$\xi = (\rho, 0)$满足$\rho = |\xi|$。在极坐标$x = (r \cos\theta, r\sin\theta)$、$\hat f(\xi) = \int_0^\infty g(r) \big( \int_0^{2\pi} e^{-2\pi i \rho r \cos\theta} \, d\theta \big) r \, dr = 2\pi \int_0^\infty g(r) J_0(2\pi\rho r) \, r \, dr$下，由@thm:cvar-polar和@thm:fub-fubini。
2. 高斯给出$\int_0^\infty e^{-\pi r^2} J_0(2\pi\rho r) \, r \, dr = \frac{1}{2\pi} e^{-\pi\rho^2}$。对于$e^{-|x|}$，@eq:ftr-exp-rn在$n = 2$时取$\frac{2\pi}{(1 + 4\pi^2\rho^2)^{3/2}}$，所以$\int_0^\infty e^{-r} J_0(2\pi\rho r) \, r \, dr = (1 + 4\pi^2\rho^2)^{-3/2}$。
:::

::: solution exr:ftr-multiplication-check
@eq:ftr-multiplication的左边是$\int_{-1/2}^{1/2} \frac{2}{1 + 4\pi^2 y^2} \, dy$。结合$u = 2\pi y$，它等于$\frac{2}{\pi} \int_0^\pi \frac{du}{1 + u^2} = \frac2\pi \arctan \pi$。右边是$\int e^{-|x|} \hat\chi(x) \, dx$，即命题中的积分。
:::

::: solution exr:ftr-heat
1. 作$x$变换，固定$t$。由@eq:ftr-decay，$\widehat{\partial_x^2 u} = -4\pi^2 \xi^2 \hat u$，故$\partial_t \hat u(t, \xi) = -4\pi^2 \xi^2 \hat u(t, \xi)$对每个$\xi$成立。由于$\hat u(t, \xi) \to \hat f(\xi)$当$t \to 0$时成立，解为$\hat u(t, \xi) = e^{-4\pi^2 t\xi^2} \hat f(\xi)$。
2. $K_t = G_\delta$在$\delta = 4\pi t$时成立，所以由@eq:ftr-gauss-kernel得$\hat K_t(\xi) = e^{-4\pi^2 t \xi^2}$。由@thm:ftr-convolution，$K_t * f$的变换为$\hat u(t, \cdot)$，而@cor:ftr-injective给出$u(t, \cdot) = K_t * f$。时间为$t$时的热流是@eq:ftr-gauss-means的高斯平均，其中$\delta = 4\pi t$。
:::

::: solution exr:ftr-lean
Mathlib 中的积分是博chner 积分，对于不可积的函数，它是$0$。如果$f$不可积，则对于任何$\xi$，$x \mapsto e^{-2\pi i x \xi} f(x)$也不可积，因为两者具有相同的模。所以`𝓕 f = 0`，且极限立即成立。第三个例子通过`Real.fourierIntegral_convergent_iff`证明了这一点，该结论说明被积函数可积当且仅当`f`可积。第二个例子是界$|\hat f(\xi)| \le \lVert f \rVert_1$。

```lean
import Mathlib

open Filter MeasureTheory
open scoped Topology FourierTransform RealInnerProductSpace

example (f : ℝ → ℂ) : Tendsto (𝓕 f) (cocompact ℝ) (𝓝 0) :=
  Real.zero_at_infty_fourier f

example (f : ℝ → ℂ) (ξ : ℝ) : ‖𝓕 f ξ‖ ≤ ∫ x, ‖f x‖ :=
  Real.norm_fourier_le_integral_norm f ξ

example (f : ℝ → ℂ) (hf : ¬ Integrable f) : 𝓕 f = 0 := by
  ext ξ
  rw [Real.fourier_eq, Pi.zero_apply]
  exact integral_undef fun h => hf ((Real.fourierIntegral_convergent_iff ξ).1 h)
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: solution exr:ftr-trapezoid
包中的测试`TestTrapezoidError`检查十个点上的误差为$\frac{h^2}{6} = 1.6667 \cdot 10^{-5}$，误差在$2 \cdot 10^{-8}$以内；它还检查$[-40, 40]$上的和与闭式解一致到$10^{-12}$。令$w = q e^{-i\theta}$，其中$\theta = 2\pi h \xi$。对$h\mathbb{Z}$求和得$h \big( 1 + \frac{w}{1 - w} + \frac{\overline w}{1 - \overline w} \big) = h \, \frac{1 - |w|^2}{|1 - w|^2} = \frac{h(1 - q^2)}{1 - 2q\cos\theta + q^2}$。在$\xi = 0$处，其值为$h \frac{1 + q}{1 - q} = h \coth \frac h2$，测试给出的数值为$2.0000167$。由$\coth y = \frac1y + \frac y3 + O(y^3)$得$h \coth \frac h2 = 2 + \frac{h^2}{6} + O(h^4)$。在其他$\xi$处，固定$\xi$，将闭式解在$h$中展开：误差为$\frac{h^2}{6} + O(h^4)$。第7章说明该误差是$\sum_{k \ne 0} \hat f(\xi + \frac kh) \approx \sum_{k \ne 0} \frac{h^2}{2\pi^2 k^2} = \frac{h^2}{6}$。
:::

::: hint exr:ftr-rl-translation
代入$x \mapsto x - h$得$\hat f(\xi) = e^{2\pi i h \cdot \xi} \int f(x - h) e^{-2\pi i x \cdot \xi} \, dx$。取$\hat f(\xi)$的两个公式之平均值。由于$|\xi| \to \infty$，得$|h| = \frac{1}{2|\xi|} \to 0$。
:::

::: hint exr:ftr-schwartz-bounds
第一部分，$\int |f| \le \int \frac{dx}{1 + x^2} \cdot \sup (1 + x^2)|f|$。第二部分，@eq:ftr-schwartz-rule，其中$\alpha = \beta = 1$的模为$1$和$g = (xf)' = f + x f'$；将第一部分应用于$g$。第三部分，$\hat f = f$，和$\lVert f \rVert_{1,1} = 2\pi \sup x^2 e^{-\pi x^2} = \frac2e$。右边是$\pi \big( 1 + \frac2e + \frac{1}{\pi e} + \frac{8}{\pi e^2} \big)$。
:::

::: hint exr:ftr-abel-inversion
$P_t(x) = \frac1t C(\frac xt)$与 Cauchy 密度$C$配合，所以由@prop:ftr-rules的第3部分和 Cauchy 行得$\hat P_t$。对第2部分，对$g(\xi) = e^{2\pi i x \xi} e^{-2\pi t|\xi|}$应用@thm:ftr-multiplication；由@ex:ftr-four的第2部分和@prop:ftr-rules的第3部分，其变换为$P_t(y - x)$。尾项$\int_{|x| > \eta} P_t = 1 - \frac2\pi \arctan \frac\eta t$趋于$0$。
:::

::: hint exr:ftr-gaussian-ode
由@prop:ftr-derivative的第2部分，$\hat g\,'$是$-2\pi i x g = i g'$的变换，由第1部分它等于$i \cdot 2\pi i \xi \hat g = -2\pi \xi \hat g$。于是$(e^{\pi\xi^2} \hat g)' = 0$，且$\hat g(0) = \int e^{-\pi x^2} \, dx = 1$。对第3部分，$e^{-\pi|x|^2}$是单变量函数的乘积，富比尼定理把它的变换拆成乘积。
:::

::: hint exr:ftr-fourier-integral
对于偶函数$F$，$\hat F(\xi) = 2 \int_0^\infty F(\alpha) \cos 2\pi \xi \alpha \, d\alpha$和$F(x) = 2 \int_0^\infty \hat F(\xi) \cos 2\pi x \xi \, d\xi$；取$q = 2\pi\xi$。奇部给出正弦公式，将两者相加得$\pi F(x) = \int_0^\infty dq \int F(\alpha) \cos q(x - \alpha) \, d\alpha$。傅里叶将$q$上的积分视为在点$q = k \, dq$上的求和，得到周期为$\frac{2\pi}{dq}$的余弦级数，由该级数的系数求出$Q$，并令$dq \to 0$。这交换了极限与无穷级数。对于矩形脉冲，@prop:ftr-dirichlet-integral在每一点上给出极限值，跳跃处的值为$\frac12$。
:::

::: hint exr:ftr-schwartz-book
第一部分：若每个$x^\alpha \partial^\beta f$有界，则由$|x|^2 = \sum_j x_j^2$得$|x^\alpha \partial^\beta f(x)| \le |x|^{-2} \sum_j \lVert f \rVert_{\alpha + 2e_j, \beta}$，这给出衰减；再把半范数与带权重$(1 + |x|^2)^N$的项比较。第二部分：$\lVert g \rVert_p^p \le \lVert g \rVert_\infty^{p-1} \lVert g \rVert_1$，且$\lVert g \rVert_1 \le C \sup (1 + |x|^2)^n |g(x)|$至多是$g = f_k - f$的有限个半范数之和。第三部分：$T(\hat\varphi)$必须有定义，这要求$\hat\varphi \in \mathcal{S}$；而当$T$是对$f \in L^1$的积分时，@thm:ftr-multiplication说明它等于$\hat f$。
:::
