---
title: 答案与解法
---

## 自我检测

::: answer chk:uncp-examples
1. 有限个。函数$F$是整函数且不是$0$，因此它的零点没有极限点。这些零点就是非零整数。
2. $\frac2T = 2 \cdot 10^6$赫兹，即$2$兆赫。
3. 不对。$\hat f$的零点会有聚点，因此@prop:uncp-compact-support的第2部分得出$f = 0$。
:::

::: answer chk:uncp-heisenberg
1. $\Delta(f)$被减半，$\Delta(\hat f)$被加倍。乘积保持不变。
2. 两者皆为$\frac{1}{2\sqrt\pi} = 0.2821$，由@prop:uncp-equality与$a = 1$得出。
3. 两个范数的乘积至多为$\frac{1}{20} \lVert f \rVert^2$，且为$\frac{1}{20} < \frac{1}{4\pi}$。
:::

::: answer chk:uncp-oscillator
1. $2\pi(2 \cdot 3 + 1) = 14\pi$.
2. $D C h_0 = C D h_0 + \frac1\pi h_0 = \frac1\pi h_0$，因为 $D h_0 = 0$。
3. 对于$e^{-\pi x^2}$的倍数，由@prop:uncp-oscillator的第3部分可知。
:::

::: answer chk:uncp-hardy
1. 不。这里 $a = b = \frac4\pi$，所以 $ab = \frac{16}{\pi^2} > 1$。
2. 兰兰$\theta = \pi$，因此也适用于$\rho < 1$。
3. 我们在负实轴上失去 $|G| \le K$。证明因此在第二和第三象限失效。
:::

::: answer chk:uncp-paley-wiener
1. $\cos^2 \pi z = \frac12(1 + \cos 2\pi z)$具有类型$2\pi$，且由于其在虚轴上的增长性，不存在更小的类型。
2. 它的扩展$e^{-\pi z^2}$在$e^{\pi y^2}$处具有大小$z = iy$。这比$e^{\alpha y}$对每一个$\alpha$增长得更快。
3. 它不在$L^2(\mathbb{R})$中。它的变换是两个δ函数的和（@prop:tdis-delta-transform），分布版本适用。
:::

::: answer chk:uncp-finite
1. 在一点上非零的函数$j_0$。那么$\hat f(k) = \frac1N f(j_0) e^{-2\pi i j_0 k/N}$永远不是$0$，因此$\hat f$的支撑是整个群。
2. 不，因为$3 \cdot 3 = 9 < 12$。
3. $2 \cdot 10 \cdot m < 1000$的条件允许$m \le 49$。
:::

::: answer chk:uncp-gabor
1. $V_g f(x, \xi)$是$g(t - x)$在$\xi - \nu$处的变换，因此对每一个$x$都有$|V_g f(x, \xi)|^2 = \sqrt2 \, e^{-2\pi (\xi - \nu)^2}$。
2. $|V_g u(x, \xi)| = |V_g f(x - 5, \xi)|$，通过变量代换$t \to t + 5$。
3. 它们不是一组正交基。对于$m = 0$，$\int_0^1 e^{\pi i t} \, dt = \frac{2i}{\pi} \ne 0$，所以$n = 0$和$n = 1$对应的函数不正交。此外，频率是$\frac n2$，而非$n$，因此晶格并非定理中的晶格。
:::

## 解法

::: solution exr:uncp-moved
均值是$\mu(f) = 3$和$\mu(\hat f) = 5$，且两个方差都是$\frac{1}{2\sqrt\pi}$。因此@eq:uncp-heisenberg-spread是一个等式。对于另一种形式，$\lVert xf \rVert^2 = (9 + \frac{1}{4\pi}) \lVert f \rVert^2$和$\lVert \xi \hat f \rVert^2 = (25 + \frac{1}{4\pi}) \lVert f \rVert^2$，因为二阶矩等于方差加上均值的平方。式@eq:uncp-heisenberg的右边是$189.6 \, \lVert f \rVert^2$。
:::

::: solution exr:uncp-box
$\hat f(\xi) = \int_{-1}^1 e^{-2\pi i x \xi} \, dx = \frac{\sin 2\pi \xi}{\pi \xi}$，在$0$处取值为$2$。函数$\sin$的幂级数表明$\frac{\sin 2\pi z}{\pi z}$是整函数。由@prop:uncp-compact-support与$R = 1$可知，其类型为$2\pi$。不存在更小的类型，因为其在$iy$处的值为$\frac{\sinh 2\pi y}{\pi y}$。零点为$\frac k2$，具有$k \in \mathbb{Z}$和$k \ne 0$。
:::

::: solution exr:uncp-evens
偶数构成子群，具有$d = 2$，因此由@prop:uncp-subgroups及$\hat f \ne 0$可知，恰好是$4$的倍数，即$\{0, 4\}$。乘积为$4 \cdot 2 = 8$。对于$\{0, 1\}$，$\hat f(k) = \frac18 (1 + e^{-2\pi i k/8})$是$0$仅当$k = 4$。乘积为$2 \cdot 7 = 14$。
:::

::: solution exr:uncp-triangle
$\lVert f \rVert^2 = 2 \int_0^1 (1 - x)^2 \, dx = \frac23$和$\lVert xf \rVert^2 = 2 \int_0^1 x^2 (1 - x)^2 \, dx = \frac{1}{15}$。这里$\hat f(\xi) = \big(\frac{\sin \pi\xi}{\pi\xi}\big)^2$，所以$\xi\hat f \in L^2(\mathbb{R})$和@lem:uncp-derivative成立。导数在$(-1, 1)$上为$\pm 1$，所以$\lVert f' \rVert^2 = 2$。两者均为$0$，因为$f$是偶函数。所以
$$ \Delta(f) \Delta(\hat f) = \frac32 \cdot \frac{1}{\sqrt{15}} \cdot \frac{\sqrt2}{2\pi} = \frac{1}{4\pi} \cdot 3 \sqrt{\frac{2}{15}} = \frac{1}{4\pi} \sqrt{\frac65} . $$
:::

::: solution exr:uncp-hermite-spread
由@eq:uncp-ladder、$x h_n = \frac12 (C + D) h_n$和$h_n' = \pi (D - C) h_n$。由$\lVert h_n \rVert^2 = 2^{n - 1/2} n!$可知$\lVert h_{n+1} \rVert^2 = 2(n + 1) \lVert h_n \rVert^2$。所以
$$ \lVert C h_n \rVert^2 = \frac{1}{2\pi} \lVert h_{n+1} \rVert^2 = \frac{n + 1}{\pi} \lVert h_n \rVert^2 , \qquad \lVert D h_n \rVert^2 = \frac{4n^2}{2\pi} \lVert h_{n-1} \rVert^2 = \frac n\pi \lVert h_n \rVert^2 . $$
$C h_n$与$D h_n$互相垂直，因为它们是$h_{n+1}$和$h_{n-1}$的倍数。所以$\lVert x h_n \rVert^2 = \frac{2n + 1}{4\pi} \lVert h_n \rVert^2$与$\lVert h_n' \rVert^2 = \pi (2n + 1) \lVert h_n \rVert^2$，得到$\lVert \xi \hat h_n \rVert^2 = \frac{2n+1}{4\pi} \lVert h_n \rVert^2$。均值为$0$，因为$|h_n|$与$|\hat h_n|$是偶数。
:::

::: solution exr:uncp-type
1. 用@eq:uncp-type代入$F$和$G$，并结合$\frac\varepsilon2$相乘。对于$F'$，在以$z$为中心、半径为$1$的圆周上应用柯西估计（@thm:cif-estimates）得$|F'(z)| \le K_\varepsilon e^{(\sigma + \varepsilon)(|z| + 1)}$。
2. $F(z) = \big( \frac{\sin \pi z}{\pi z} \big)^n$具有类型$n\pi$，由第1部分可知，且它位于$L^2(\mathbb{R})$中。因此$M = \frac n2$成立，依据@thm:uncp-paley-wiener。更小的$M$将导致类型小于$n\pi$。但$F(iy) = \big( \frac{\sinh \pi y}{\pi y} \big)^n$的增长速度类似于$e^{n \pi y}$除以$y$的幂。
:::

::: solution exr:uncp-dimension
如同@eq:uncp-parts，在$x_j$中分部积分得到每个$j$的$\lVert f \rVert_2^2 \le 2 \lVert x_j f \rVert_2 \lVert \partial_j f \rVert_2$。将$n$个不等式相加，并对和使用柯西-施瓦茨不等式：
$$ n \lVert f \rVert_2^2 \le 2 \Big( \sum_j \lVert x_j f \rVert_2^2 \Big)^{1/2} \Big( \sum_j \lVert \partial_j f \rVert_2^2 \Big)^{1/2} = 2 \, \lVert |x| f \rVert_2 \cdot 2\pi \, \lVert |\xi| \hat f \rVert_2 . $$
对于$f = e^{-\pi |x|^2}$，$\lVert x_j f \rVert_2^2 = \frac{1}{4\pi} \lVert f \rVert_2^2$，因此右边声明中的两个范数都是$\sqrt{\frac{n}{4\pi}} \, \lVert f \rVert_2$。
:::

::: solution exr:uncp-recovery
1. 这里 $2nm = 2 \cdot 2 \cdot 2 = 8 < 12$，因此第11.6节的论证适用。
2. 取$f_1 = \mathbf{1}_{\{0, 3\}}$和$f_2 = -\mathbf{1}_{\{6, 9\}}$。它们的差是子群$\{0, 3, 6, 9\}$的指示量，其变换的支撑集为$\{0, 4, 8\}$。因此当$m = 3$处出现缺失值，且$2nm = 12$成立时，信号无法确定。
:::

::: solution exr:uncp-window
如同@ex:uncp-chirp，现在是$z = a - ic$。这里$|z| = \sqrt{a^2 + c^2}$和$\operatorname{Re} \frac1z = \frac{a}{a^2 + c^2}$，所以
$$ |V_g f(x, \xi)|^2 = \sqrt{\frac{2a}{a^2 + c^2}} \; \exp\!\Big( {-\frac{2\pi a (\xi - cx)^2}{a^2 + c^2}} \Big) . $$
带宽的宽度的平方与$\frac{a^2 + c^2}{a} = a + \frac{c^2}{a}$成正比。这在$a = c$时最小。快速啁啾需要短的窗口。
:::

::: solution exr:uncp-heisenberg-hermite
设 $\lambda_n = 2\pi(2n + 1)$。由于 $\langle e_n, A f \rangle = \langle A e_n, f \rangle = \lambda_n \langle e_n, f \rangle$，基 $(e_n)$ 的帕塞瓦尔恒等式给出
$$ \langle f, A f \rangle = \sum_{n \ge m} \lambda_n |\langle e_n, f \rangle|^2 \ge \lambda_m \sum_{n \ge m} |\langle e_n, f \rangle|^2 = \lambda_m \lVert f \rVert^2 . $$
除以$4\pi^2$，并使用@eq:uncp-energy。当所有带有$n > m$的系数为$0$时，等式成立，即对于$h_m$的倍数而言。对于$m = 0$以及第11.3节中的缩放，这在施瓦茨函数上成立为@thm:uncp-heisenberg。
:::

::: solution exr:uncp-donoho-equality
设 $S = \operatorname{supp} f$ 和 $T = \operatorname{supp} \hat f$。翻译并调整 $f$，使得 $0 \in S$ 和 $0 \in T$ 成立。@eq:uncp-donoho-stark 中的等式迫使证明中的两个界限相等，所以
$$ \max |f| = |T| \max |\hat f| , \qquad \max |\hat f| = \tfrac1N |S| \max |f| . $$
第二个等式在某个$k$处成立，因此所有项$|f(j)|$、$j \in S$相等，即$\max |f|$。对每个$j \in S$，则有$|\sum_{k \in T} \hat f(k) e^{2\pi i jk/N}| = |T| \max |\hat f|$。因此，该和式的每一项在每个$j \in S$下都相等。当$j = 0$时，这说明$\hat f$在$T$上是常数$c$。当$j \in S$时，与$k = 0$比较得$e^{2\pi i jk/N} = 1$对所有$k \in T$成立。所以$f(j) = c|T|$对$j \in S$成立，且$f$是$\mathbf{1}_S$的倍数。

设$H = \{0, d, \dots, N - d\}$是由$S$生成的子群。对每个$k \in T$，$dk$被$N$整除，因此$|T| \le d$。由$|S| \le |H| = \frac Nd$和$|S| |T| = N$可得$S = H$。
:::

::: solution exr:uncp-benedicks
设$P = \{f \ne 0\}$和$Q = \{\hat f \ne 0\}$。第一部分中，将$f(x)$替换为$f(sx)$，并用一个大的$s$。$P$的度量除以$s$，而$Q$的度量保持有限。

第二部分，$\int_0^1 \sum_k \mathbf{1}_Q(\xi + k) \, d\xi = m(Q) < \infty$。因此对于几乎每一个$\xi$，只有有限个$k$满足$\hat f(\xi + k) \ne 0$。固定这样的$\xi$。函数$f(x) e^{-2\pi i x \xi}$的变换为$\hat f(\cdot + \xi)$。由@prop:psum-periodization-coefficients可知，其周期化函数$p$在$[0, 1]$上可积，且傅里叶系数为$\hat f(\xi + k)$。所以$p$几乎处处是三角多项式，由傅里叶系数的唯一性可知。满足$x \in [0, 1)$有$x + k \in P$对于某个$k$的集合测度至多为$m(P) < 1$，且在该集合外有$p = 0$。一个非$0$的三角多项式在$[0, 1)$中仅有有限个零点。所以$p = 0$，且对所有$k$有$\hat f(\xi + k) = 0$。这适用于几乎每一个$\xi$，因此$\hat f = 0$和$f = 0$几乎处处成立（@cor:ftr-injective）。
:::

::: solution exr:uncp-bernstein
若$\hat f = 0$在$[-M, M]$之外，则$|\xi^k \hat f| \le M^k |\hat f|$几乎处处成立，且可得上界。反之，对于$\delta > 0$，
$$ \int_{|\xi| \ge M + \delta} |\hat f(\xi)|^2 \, d\xi \le \frac{\lVert \xi^k \hat f \rVert^2}{(M + \delta)^{2k}} \le \Big( \frac{M}{M + \delta} \Big)^{2k} \lVert f \rVert^2 \to 0 \qquad (k \to \infty) . $$
所以对$\hat f = 0$几乎处处成立，对每一个$|\xi| \ge M + \delta$，对$\delta > 0$。反复应用@lem:uncp-derivative，我们看到该条件说明$f$在$L^2(\mathbb{R})$内具有所有阶的导数，且$\lVert f^{(k)} \rVert \le (2\pi M)^k \lVert f \rVert$。
:::

::: solution exr:uncp-half-plane
设$\varepsilon > 0$和$G(z) = F(z) e^{i(\tau + \varepsilon) z}$位于上半平面。在$\mathbb{R}$上，有$|G| \le 1$。在$iy$处，$y \ge 0$，@eq:uncp-type给出$|G(iy)| \le K_\varepsilon e^{(\tau + \varepsilon) y} e^{-(\tau + \varepsilon) y} = K_\varepsilon$。另外$|G(z)| \le K_\varepsilon e^{(\tau + \varepsilon)|z|}$，且$1 < 2$。因此@prop:uncp-phragmen-lindelof结合$\theta = \frac\pi2$表明$G$在第一象限有界，同样地也在第二象限有界。现在将其应用于上半平面，其中$\theta = \pi$和$\rho = 0$。它得出$|G| \le 1$，所以$|F(x + iy)| \le e^{(\tau + \varepsilon) y}$对$y \ge 0$成立。设$\varepsilon \to 0$。对于$y < 0$，使用$\overline{F(\bar z)}$。
:::

::: hint exr:uncp-hardy-polynomial
如同@eq:uncp-hardy-entire，$|F(\xi + i\eta)| \le K' (1 + |\eta|)^m e^{\pi \eta^2}$。在第一象限中$|z + i| \ge \frac{1 + |z|}{\sqrt2}$。在其中对$e^{\pi z^2} F(z) (z + i)^{-m}$应用@thm:uncp-hardy的论证，并对其他象限中的类似商式做同样处理。因此$e^{\pi z^2} F(z)$是多项式增长的整函数，即次数至多为$m$的多项式（@prop:cif-polynomial-growth）。然后做逆变换。
:::

::: hint exr:uncp-half-line
若在$(-\infty, 0)$上$\hat f = 0$，取$F(z) = \int_0^\infty \hat f(\xi) e^{2\pi i z \xi} \, d\xi$，并对每条直线$\operatorname{Im} z = y$应用普朗歇尔定理。反之，设$F_y(x) = F(x + iy)$。沿由$y$和$y'$为边的矩形对$F(z) e^{-2\pi i z \xi}$积分。由于$|F|^2$在其间带域上可积，沿一列矩形，竖直边趋于$0$。由此对几乎每个$\xi$有$\hat F_{y'}(\xi) = e^{-2\pi (y' - y)\xi} \hat F_y(\xi)$。令$y \to 0$，再令$y' \to \infty$。$\lVert F_{y'} \rVert$的界说明了$\hat f$在$(-\infty, 0)$上的什么性质？
:::

::: solution exr:uncp-compute
取$R = 20$和$N = 10^5$时，乘积为$0.0795775$、$0.1125395$、$0.087173$和$0.238732$。与界的比值为$1$、$\sqrt2$、$\sqrt{6/5} = 1.0954$和$3$。最后一个是@exr:uncp-hermite-spread在$n = 1$时的情形。
:::

::: solution exr:uncp-lean
Mathlib 中这项写作`fourier_gaussian_pi`。条件`0 < b.re`使函数可积，$b^{1/2}$是主平方根。

```lean
import Mathlib.Analysis.SpecialFunctions.Gaussian.FourierTransform

open Complex Real FourierTransform

example {b : ℂ} (hb : 0 < b.re) :
    (𝓕 fun x : ℝ => cexp (-π * b * x ^ 2)) =
      fun ξ : ℝ => 1 / b ^ (1 / 2 : ℂ) * cexp (-π / b * ξ ^ 2) :=
  fourier_gaussian_pi hb
```
:::
