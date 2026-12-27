---
title: 答案与解法
---

## 自我检测

::: answer chk:tdis-examples
1. 由@eq:tdis-one可知$\varphi(0) = e^{-\pi}$。
2. $\cos 2\pi x = \frac12(e^{2\pi i x} + e^{-2\pi i x})$，所以这个泛函是$\varphi \mapsto \frac12(\varphi(1) + \varphi(-1))$。
3. 由反演，$\hat \varphi$可以是$\mathcal{S}(\mathbb{R})$中的任意函数，例如取一个正值函数，使它在$x \ge 0$时等于$e^{-x/2}$。这样积分就发散了。
:::

::: answer chk:tdis-definition
1. $|\varphi'(2)| \le \sup |\varphi'| \le q_1(\varphi)$，所以$C = N = 1$。
2. 是。函数$\frac{\log|x|}{1 + x^2}$可积，所以@prop:tdis-examples的第1部分在$m = 1$时适用。
3. $e^{-x}$不是，因为没有多项式能控制它当$x \to -\infty$时的增长。$e^{ix^3}$是，因为每一阶导数都是多项式乘以$e^{ix^3}$。
:::

::: answer chk:tdis-operations
1. $(x^2 \delta'')(\varphi) = (x^2 \varphi)''(0) = 2\varphi(0)$，所以 $x^2 \delta'' = 2\delta$。
2. 这里 $B = tI$ 和 $|\det B| = t^n$，所以 $\delta(t \, \cdot)(\varphi) = t^{-n} \varphi(0)$。
3. 当$T = 1$时，它是常数$\int \varphi$。当$T = x$时，它是$\int (x - y) \varphi(y) \, dy = x \int \varphi - \int y \varphi(y) \, dy$。
:::

::: answer chk:tdis-fourier
1. $e^{-2\pi i \xi} - e^{2\pi i \xi} = -2i \sin 2\pi \xi$.
2. $\hat x = \frac{i}{2\pi} \delta'$，且波把它平移了$1$。变换是$\frac{i}{2\pi} \delta_1'$。
3. $f = \frac12(1 + \operatorname{sgn})$ 几乎处处成立，所以 $\hat f = \frac12 \delta + \frac{1}{2\pi i} \operatorname{pv} \frac1\xi$。
:::

::: answer chk:tdis-milestone
1. $\hat{\hat T}(\varphi) = T(\hat{\hat \varphi}) = T(\tilde \varphi) = -T(\varphi)$.
2. 第一步：如果$\varphi \ne 0$有紧支撑，那么$\hat \varphi$没有，因此$T(\hat \varphi)$没有意义。
3. $T = 1 + \delta$有$\hat T = \delta + 1$。
:::

::: answer chk:tdis-comb
1. $e^{-\pi i \xi} \delta_{\mathbb{Z}} = \sum_k (-1)^k \delta_k$.
2. $c_n(\delta_{\mathbb{Z}}) = 1$，所以 $c_n(T) = 2\pi i n$。
3. 不是。根据@prop:tdis-periodic的第1部分，系数应该按多项式增长。
:::

::: answer chk:tdis-sobolev
1. 变换是 $\frac{2}{1 + 4\pi^2 \xi^2}$。其平方衰减如 $|\xi|^{-4}$，因此条件为 $2s - 4 < -1$，即 $s < \frac32$。
2. 不对，它的变换是$\delta$，不是一个函数。
3. 在$H^{s-2}(\mathbb{R}^n)$中，由于$\widehat{\Delta T} = -4\pi^2 |\xi|^2 \hat T$和$|\xi|^4 (1 + |\xi|^2)^{s - 2} \le (1 + |\xi|^2)^s$。
:::

::: answer chk:tdis-fundamental
1. 这个积分是 $\hat E_1(0) = 1$。
2. 是的，因为$\int_0^1 r^{-2} r^3 \, dr$是有限的。
3. $P(\xi) = 4\pi^2 \xi^2 - a^2$在$\pm \frac{a}{2\pi}$处有简单零点。在这些点附近，$1/P$的行为类似于$\frac{1}{\xi \mp a/(2\pi)}$的倍数，而后者不可积。在每个零点处取主值可得到一个解。
:::

## 解法

::: solution exr:tdis-delta-pairs
由@prop:tdis-delta-transform可知，第一项是$\frac12(e^{-2\pi i a \xi} + e^{2\pi i a \xi}) = \cos 2\pi a \xi$，第二项是$-2i \sin 2\pi a \xi$。由@prop:tdis-rules可知，第三项是$2\pi i \xi \, e^{-2\pi i a \xi}$。
:::

::: solution exr:tdis-square
$(x - 1)^2 = x^2 - 2x + 1$的变换为$-\frac{1}{4\pi^2} \delta'' - \frac{i}{\pi} \delta' + \delta$。高斯$\varphi$是其自身的变换，具有$\varphi(0) = 1$、$\varphi'(0) = 0$和$\varphi''(0) = -2\pi$。因此，该变换给出$\frac{1}{2\pi} + 1 = 1.159155$。直接可得$\int (x - 1)^2 e^{-\pi x^2} \, dx = \frac{1}{2\pi} - 0 + 1$。
:::

::: solution exr:tdis-sign
分部积分得到$\int_0^\infty x \varphi' = -\int_0^\infty \varphi$和$\int_{-\infty}^0 (-x) \varphi' = \int_{-\infty}^0 \varphi$。因此$|x|'(\varphi) = -\int |x| \varphi' = \int_0^\infty \varphi - \int_{-\infty}^0 \varphi = \operatorname{sgn}(\varphi)$。由@eq:tdis-sign-derivative得$|x|'' = \operatorname{sgn}' = 2\delta$。该方程的变换为$(2\pi i \xi)^2 U = 2$，我们除以$-4\pi^2$。
:::

::: solution exr:tdis-not-tempered
1. 函数$\sin(e^x)$有界，所以它是缓增的，它的导数也是缓增的。在$C_c^\infty(\mathbb{R})$上，这个导数是函数$e^x \cos(e^x)$。
2. 由@eq:tdis-weight得$k^5 |\varphi(k)| \le C_4 \, k^5 (1 + k^2)^{-4} q_8(\varphi)$，所以对$k$的求和收敛。对于第二个，取支集在$(-\frac12, \frac12)$内的$\psi \in C_c^\infty(\mathbb{R})$，并满足$\psi(0) = 1$。函数$\varphi_k(x) = e^{-k/2} \psi(x - k)$在$\mathcal{S}(\mathbb{R})$中趋于$0$，如第8.2节所述。在$\varphi_k$处的值为$e^k e^{-k/2} = e^{k/2}$，它趋于$\infty$。
:::

::: solution exr:tdis-cos
因为$\cos 2\pi a x = \frac12(e^{2\pi i a x} + e^{-2\pi i a x})$，第一个变换是$\frac12(\delta_a + \delta_{-a})$。接着，$\cos^2 2\pi a x = \frac12 + \frac12 \cos 4\pi a x$给出$\frac12 \delta + \frac14(\delta_{2a} + \delta_{-2a})$。由@prop:tdis-rules的第2部分，第三个是$\frac{1}{2\pi i} \big( \operatorname{pv} \frac{1}{\xi - a} + \operatorname{pv} \frac{1}{\xi + a} \big)$，其中各项是$\operatorname{pv} \frac1\xi$分别平移$a$和$-a$得到的。
:::

::: solution exr:tdis-pv
由Fubini定理得$m_{\varepsilon, R}(\xi) = \int_{\varepsilon \le |x| \le R} \frac{e^{-2\pi i x \xi}}{x} \, dx$。偶部相互抵消，结合$u = 2\pi x |\xi|$
$$ m_{\varepsilon, R}(\xi) = -2i \operatorname{sgn}(\xi) \int_{2\pi \varepsilon |\xi|}^{2\pi R |\xi|} \frac{\sin u}{u} \, du . $$
由狄利克雷积分，当$\varepsilon \to 0$且$R \to \infty$时，它趋于$-2i \operatorname{sgn}(\xi) \cdot \frac\pi2$。积分$\int_0^t \frac{\sin u}{u} \, du$在$t$上有界，因此$m_{\varepsilon, R}$被同一个常数控制。由控制收敛定理得$\operatorname{pv} \frac1x(\hat \varphi) = -\pi i \int \operatorname{sgn}(\xi) \varphi(\xi) \, d\xi$。
:::

::: solution exr:tdis-delta-h
$\delta^{(m)}$的变换是$(2\pi i \xi)^m$。$(1 + \xi^2)^s \xi^{2m}$的积分恰好当$2s + 2m < -1$时有限，即$s < -m - \frac12$。$\operatorname{pv} \frac1x$的变换当$\xi \ne 0$时绝对值是$\pi$，所以条件是$s < -\frac12$，与$\delta$一样。如果$\operatorname{sgn}$属于$H^s(\mathbb{R})$，那么$\frac{1}{\pi i} \operatorname{pv} \frac1\xi$将是一个函数$g$，在$[-1, 1]$上平方可积。支集在$0$之外的检验函数表明$g(\xi) = \frac{1}{\pi i \xi}$几乎处处成立，而这个函数在$0$附近不是平方可积的。
:::

::: solution exr:tdis-division
1. 设$\chi \in C_c^\infty(\mathbb{R})$满足$\chi(0) = 1$，并设$\varphi \in \mathcal{S}(\mathbb{R})$。函数$\rho = \varphi - \varphi(0) \chi$在$0$处为零，所以$\rho = x\theta$，其中$\theta(x) = \int_0^1 \rho'(tx) \, dt$。则$\theta$是光滑的，对$|x| \ge 1$是$\rho(x)/x$，所以$\theta \in \mathcal{S}(\mathbb{R})$。于是$T(\rho) = (xT)(\theta) = 0$，并且$T(\varphi) = \varphi(0) \, T(\chi)$。
2. 因为$x \operatorname{pv} \frac1x = 1$，第1部分给出$T = \operatorname{pv} \frac1x + c \, \delta$。主值是奇函数，而$\delta$是偶函数，所以只有$c = 0$得到奇函数$T$。
3. 设$U$是$\operatorname{sgn}$的变换。则$2\pi i \xi \, U = 2$，所以$\pi i U$是第2部分的解。它是奇函数，因为$\operatorname{sgn}$是奇函数。所以$\pi i U = \operatorname{pv} \frac1\xi$。
:::

::: solution exr:tdis-chirp
设 $\varphi \in \mathcal{S}(\mathbb{R})$。对于 $z > 0$、@thm:ftr-gaussian，以及乘法公式可得
$$ \int e^{-\pi z x^2} \, \hat \varphi(x) \, dx = z^{-1/2} \int e^{-\pi \xi^2 / z} \, \varphi(\xi) \, d\xi . $$
由积分号下求导，两边在$\operatorname{Re} z > 0$上全纯。因此由恒等定理（@thm:cif-identity），它们在那里一致。设$z = \varepsilon - i$且$\varepsilon \to 0$。两个指数函数的绝对值都不超过$1$，所以可以用控制收敛。因为$1/z \to i$且$z^{-1/2} \to e^{i\pi/4}$，极限是$\int e^{i\pi x^2} \hat \varphi = e^{i\pi/4} \int e^{-i\pi \xi^2} \varphi$。
:::

::: hint exr:tdis-isomorphism
取偶光滑化函数$\rho_{1/j}$，并按@lem:tdis-dense取满足$\chi$的$f_j(x) = \chi(x/j) \, (T * \rho_{1/j})(x)$。则由@prop:tdis-convolution-smooth得$f_j(\varphi) = T\big( \rho_{1/j} * (\chi(\cdot/j) \varphi) \big)$。中值定理给出$q_N(\rho_{1/j} * \theta - \theta) \le \frac{C}{j} q_{N+1}(\theta)$。对于第2部分，两个弱*连续映射如果在$f_j$上一致，就在$T$处也一致。
:::

::: hint exr:tdis-l2-restriction
如果该界成立，那么因为$\mathcal{S}(\mathbb{R}^n)$稠密，$T$延拓为$L^2(\mathbb{R}^n)$上的连续泛函。Riesz-Fréchet定理（@thm:hilb-riesz-frechet）给出$T(\varphi) = \langle y, \varphi \rangle$，所以该函数是$\overline{y}$。再由@thm:plch-schwartz得$|\hat T(\varphi)| \le C \lVert \hat \varphi \rVert_2 = C \lVert \varphi \rVert_2$。逆变换满足同样的界，所以$T$和$\hat T$的最小常数相等。$L^2(\mathbb{R}^n)$到自身的线性等距是酉算子，由极化恒等式可知。
:::

::: hint exr:tdis-comb
如果$\varphi \in C_c^\infty(\mathbb{R})$在每个整数处为零，那么$\varphi = (e^{2\pi i x} - 1) \theta$，其中$\theta \in C_c^\infty(\mathbb{R})$，所以$T(\varphi) = 0$。取支撑在$(-1, 1)$内且满足$\chi(0) = 1$的$\chi \in C_c^\infty(\mathbb{R})$，比较$\varphi$和$\sum_k \varphi(k) \chi(\cdot - k)$。这给出$T(\varphi) = T(\chi) \sum_k \varphi(k)$，并且@lem:tdis-dense延拓到$\mathcal{S}(\mathbb{R})$。在第2部分，这些规则交换了两个性质。高斯函数是它自己的变换，并且在$\mathbb{Z}$上的和为正，所以$c = 1$。
:::

::: hint exr:tdis-sobolev-embedding
第1部分，设$h = |x - y|$。由Cauchy-Schwarz不等式，得$|f(x) - f(y)|^2 \le \lVert f \rVert_{H^s}^2 \int |\xi|^{-n - 2\sigma} \min(4, 4\pi^2 h^2 |\xi|^2) \, d\xi$。在$|\xi| = \frac1h$处把积分拆开；每一部分都是常数乘以$h^{2\sigma}$。第2部分，$\int_2^\infty \frac{dr}{r \log^2 r}$有限而$\int_2^\infty \frac{dr}{r \log r}$不有限。如果$|T| \le M$，那么$\int \hat T(\xi) e^{-\pi \delta |\xi|^2} \, d\xi = \int T(x) \, \delta^{-n/2} e^{-\pi |x|^2/\delta} \, dx \le M$。设$\delta \to 0$，并使用$\hat T \ge 0$。
:::

::: hint exr:tdis-liouville
该方程说明$|\xi|^2 \hat T = 0$。所以对每个支集在$0$之外的$\varphi \in C_c^\infty(\mathbb{R}^n)$，有$\hat T(\varphi) = 0$，因为$\varphi / |\xi|^2$是检验函数。由@prop:lcvx-point-support，支集为$\{0\}$的分布是有限和$\sum_\alpha c_\alpha \partial^\alpha \delta$。用@prop:tdis-delta-transform逆变换回去。有界函数是缓增的，有界多项式是常数。
:::

::: hint exr:tdis-schwartz-structure
1. 对于$x \ge 0$，把$(1 + x)^N \varphi^{(j)}(x)$写成它在$[x, \infty)$上导数的积分的相反数，对$x \le 0$也这样做。
2. 映射$\varphi \mapsto \big( (1 + |x|)^N \varphi^{(j)} \big)_{j \le N + 1}$将$\mathcal{S}(\mathbb{R})$单射地映到$N + 2$个$L^1(\mathbb{R})$的和中。在其像集$T$上是一个有界泛函。利用Hahn-Banach定理（@thm:hahn-complex）进行延拓，并使用$(L^1)' = L^\infty$（@thm:refl-l1-dual）。
3. $g_j$的一个原函数是连续的，并且按多项式增长。取$g_j$的$N + 2 - j$个原函数，然后把结果相加。
:::

::: hint exr:tdis-bochner
用$|e^{-iu} - 1 + iu| \le \frac{u^2}{2}$控制$|x| \le 1$。于是被积函数在该处至多为$\frac{\xi^2}{2} |f(x)|$，在$|x| > 1$处至多为$\frac{|f(x)|}{4\pi^2 x^2}$。由控制收敛定理得到连续性。对$f_R = f \, \mathbf{1}_{[-R, R]}$，我们可以在积分号下求导两次，而$\ell$关于$\xi$的次数至多为$1$。所以$E_R'' = \hat f_R$。令$\mathcal{S}'(\mathbb{R})$中的$R \to \infty$。对于$f = 1$、$E'' = \delta$和$E(\xi) = \frac12 |\xi|$，它们与一个次数为$1$的多项式只差一个多项式。
:::

::: solution exr:tdis-delta-compute
由@eq:tdis-comb-series可知，极限为$\sum_k b(k) = b(0) = 1$。该包的检验发现了误差$3.1 \cdot 10^{-3}$、$6.8 \cdot 10^{-4}$、$3.0 \cdot 10^{-5}$和$4.0 \cdot 10^{-7}$。配对为$\sum_{|k| \le N} \hat b(k)$，因此误差为$\sum_{|k| > N} \hat b(k)$。由于$b \in \mathcal{S}(\mathbb{R})$，$\hat b$比$\frac{1}{|k|}$的任何幂衰减得都快，这个尾项也是如此。
:::

::: solution exr:tdis-lean
这是$\hat \delta = 1$，即@prop:tdis-delta-transform的第1部分，适用于$a = 0$的情形。常值函数$1$表现为它所定义的测度。

```lean
import Mathlib.Analysis.Distribution.TemperedDistribution

open MeasureTheory FourierTransform TemperedDistribution

example : 𝓕 (delta (0 : ℝ)) =
    (volume : Measure ℝ).toTemperedDistribution :=
  fourier_delta_zero
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
