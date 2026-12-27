---
title: 答案与解法
---

## 自我检查

::: answer chk:ltwo-examples
1. 系数在$3$处为$1$，在$-1$处为$2$，其余处为$0$，所以能量为$1 + 4 = 5$。
2. $n = 1$和$n = -1$各自有$|\hat f(n)|^2 = \frac{4}{\pi^2}$，而这一对一共占两倍于此的量。
3. 方波在$0$和$\pi$处跳跃，所以不连续，@prop:fser-derivative不适用。它的导数几乎处处为$0$，能量为$0$，而$\sum n^2 |\hat f(n)|^2 = \sum_{n \text{ odd}} \frac{4}{\pi^2}$发散。
:::

::: answer chk:ltwo-completeness
1. 由@eq:ltwo-projection，有$\lVert f - S_N f \rVert_2^2 = \sum_{|n| > N} |\hat f(n)|^2$；当$N$增大时，和失去的项变多。
2. $|\theta|$的系数是实数，且关于$n$为偶；$\operatorname{sign} \theta$的系数当$n$为奇数时为$-\frac{2i}{\pi n}$，关于$n$为奇。$\sum \overline{\hat f(n)} \hat g(n)$中的$n$项和$-n$项相互抵消，平均值为$0$。被积函数是奇函数，所以积分为$0$。
3. 该证明使用了$\frac{1}{2\pi} \int |F_N| = 1$，它由$F_N \ge 0$推出。$|D_N|$的平均值是勒贝格常数，它趋于无穷。
:::

::: answer chk:ltwo-riesz-fischer
1. 不。帕塞瓦尔恒等式会给出$\lVert f \rVert_2^2 = \sum_n 1 = \infty$。
2. $\sum_{n \ne 0} \frac{1}{n^2} = \frac{\pi^2}{3}$是有限的，所以@thm:ltwo-riesz-fischer得出$f$。函数$f(-\theta)$的系数为$\hat f(-n) = \hat f(n)$，因此由唯一性可知$f(-\theta) = f(\theta)$几乎处处成立，且$f$是偶函数。函数$\overline{f(-\theta)}$的系数为$\overline{\hat f(n)} = \hat f(n)$，所以$f(\theta) = \overline{f(-\theta)}$几乎处处成立。结合偶性可得$f(\theta) = \overline{f(\theta)}$，因此$f$是实数。
3. 部分和$\sum_{|n| \le N} c_n e_n$在$L^2(\mathbb{T})$中构成一个柯西序列。完备性给出一个极限，该极限是函数$f$。
:::

::: answer chk:ltwo-sobolev
1. $\lVert e_n \rVert_{H^s} = (1 + n^2)^{s/2}$由于$\lVert e_n \rVert_2 = 1$和$\lVert e_n \rVert_{H^1} = (1 + n^2)^{1/2}$无界，不存在常数$C$成立。
2. 三角波位于$H^s$内，范围为$s < \frac32$，因此任何$s$具备$\frac12 < s < \frac32$均可适用，例如$s = 1$。
3. $\lVert \cos \rVert_2^2 = \lVert \cos' \rVert_2^2 = \lVert \cos'' \rVert_2^2 = \frac12$，所以 @eq:ltwo-sobolev-norm 得到 $\frac12 (1 + 2 + 1) = 2$。由 @def:ltwo-sobolev，得 $(1 + 1)^2 (\frac14 + \frac14) = 2$。因此 $\lVert \cos \rVert_{H^2} = \sqrt 2$。
:::

::: answer chk:ltwo-absolute
1. $e_1$在$1$处的系数为$1$，$1 + e_{-1}$在$0$和$-1$处有$1$。卷积在$n = 1$和$n = 0$处给出$1$。直接地，$e_1 (1 + e_{-1}) = e_1 + 1$。
2. @thm:ltwo-bernstein与$\alpha = 1$相加得$\sum |\hat f(n)| < \infty$。该公式给出$\sum |\hat f(n)| = \frac{\pi}{2} + \frac{4}{\pi} \cdot \frac{\pi^2}{8} = \pi$，即$f(\pi)$，因为$\hat f(n) (-1)^n = |\hat f(n)|$成立于$n \ne 0$。
3. 方波出现跳跃，因此它在任何阶上都不满足霍尔德条件。其系数不可求和，因为$\sum_{n \text{ odd}} \frac{2}{\pi |n|} = \infty$。
:::

::: answer chk:ltwo-measures
1. $\hat\delta_\pi(n) = e^{-in\pi} = (-1)^n$是正定的，依据@thm:ltwo-herglotz，或直接地，因为该形式等于$|\sum_j (-1)^j z_j|^2$。
2. 形式为$\sum_{j,k} c_{j-k} z_j \overline{z_k} = 3 \cdot 1 + 4 \cdot (1 \cdot (-1)) = -1$：三个对角项和四个含$|j - k| = 1$的项。因此$c$不是正定的，也不是某个正测度的系数序列。
3. $\delta_0$，由唯一性（@prop:ltwo-measure-unique）。
:::

::: answer chk:ltwo-sums
1. $\zeta(6) = (-1)^{4} \frac{2^5 \pi^6}{6!} \cdot \frac{1}{42} = \frac{32 \pi^6}{720 \cdot 42} = \frac{\pi^6}{945}$.
2. 对于$k = 1$，级数$\sum \frac{1}{|n|}$发散，且$g_1$在$0$处跃变。级数$g_1$在$0$处的对称部分和为$0$，因为项$\pm n$相互抵消。这是$g_1(0+) = B_1(0) = -\frac12$与$g_1(0-) = B_1(1) = \frac12$的平均值，符合@thm:fejr-jordan的预测。
3. 左边是$B_2(\frac12) = -\frac{1}{12}$，右边是$\frac{1}{2\pi^2} \sum_{n \ne 0} \frac{(-1)^n}{n^2} = \frac{1}{\pi^2} \sum_{n \ge 1} \frac{(-1)^n}{n^2}$。所以$\sum_{n \ge 1} \frac{(-1)^n}{n^2} = -\frac{\pi^2}{12}$。
:::

## 解法

::: solution exr:ltwo-energy-wave
$\cos \theta = \frac12 (e_1 + e_{-1})$和$2 \sin 3\theta = -i e_3 + i e_{-3}$。能量是$\frac14 + \frac14 + 1 + 1 = \frac52$。直接地，$\frac{1}{2\pi} \int \cos^2 = \frac12$，$\frac{1}{2\pi} \int 4 \sin^2 3\theta = 2$，且由正交性消去交叉项$\frac{1}{2\pi} \int 4 \cos \theta \sin 3\theta = 0$。
:::

::: solution exr:ltwo-abs-sine
$\frac{1}{2\pi} \int \sin^2 = \frac12$的平均值携带$\frac{4}{\pi^2}$，而配对$n = \pm 2m$携带$\frac{8}{\pi^2 (4m^2 - 1)^2}$。因此$\frac12 = \frac{4}{\pi^2} + \frac{8}{\pi^2} \sum_{m \ge 1} \frac{1}{(4m^2 - 1)^2}$，总和为$\frac{\pi^2}{8} (\frac12 - \frac{4}{\pi^2}) = \frac{\pi^2 - 8}{16}$。
:::

::: solution exr:ltwo-sobolev-sine
$\hat{\sin}(\pm 1) = \mp \frac{i}{2}$，所以 $\lVert \sin \rVert_{H^1}^2 = 2 \cdot 2 \cdot \frac14 = 1$。有了 @eq:ltwo-sobolev-norm，$\lVert \sin \rVert_2^2 + \lVert \cos \rVert_2^2 = \frac12 + \frac12 = 1$。
:::

::: solution exr:ltwo-lean
该引理对每一个$T$成立，并以`Fact (0 < T)`作为实例，由文件为$T = 2\pi$提供。测度`haarAddCircle`是概率测度，因此积分已等于$|f|^2$的均值，无需出现因子$\frac{1}{2\pi}$。在区间上，`tsum_sq_fourierCoeffOn`含有因子$(b - a)^{-1}$。

```lean
import Mathlib.Analysis.Fourier.AddCircle

open scoped Real
open MeasureTheory AddCircle

instance : Fact (0 < 2 * π) := ⟨Real.two_pi_pos⟩

example (f : Lp ℂ 2 (haarAddCircle (T := 2 * π))) :
    ∑' n : ℤ, ‖fourierCoeff f n‖ ^ 2 = ∫ t : AddCircle (2 * π), ‖f t‖ ^ 2 ∂haarAddCircle :=
  tsum_sq_fourierCoeff f

example : IsProbabilityMeasure (haarAddCircle (T := 2 * π)) := inferInstance

example (f : ℝ → ℂ) (hf : MemLp f 2 (volume.restrict (Set.Ioc (-π) π))) :
    ∑' n : ℤ, ‖fourierCoeffOn (by linarith [Real.pi_pos] : -π < π) f n‖ ^ 2
      = (π - -π)⁻¹ • ∫ x in -π..π, ‖f x‖ ^ 2 :=
  tsum_sq_fourierCoeffOn _ hf
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: solution exr:ltwo-polarized
1. 将@eq:ltwo-parseval应用于$i^k f + g$，其系数为$i^k \hat f(n) + \hat g(n)$。对于复数$a, b$，相同的恒等式$4 \overline{a} b = \sum_k i^k |i^k a + b|^2$成立。对$n$求和得$4 \langle f, g \rangle = 4 \sum_n \overline{\hat f(n)} \hat g(n)$。
2. $fg \in L^1$ 由柯西-施瓦茨不等式得出。设 $u = \overline{f} e_n$，则 $\hat u(m) = \overline{\hat f(n - m)}$，且由第1部分得 $\widehat{fg}(n) = \langle u, g \rangle = \sum_m \hat f(n - m) \hat g(m)$。该级数由序列的柯西-施瓦茨不等式绝对收敛。
:::

::: solution exr:ltwo-dirac-lebesgue
$|\hat\mu(n)|^2 = \iint e^{-in(\theta - \varphi)} \, d\mu(\theta) \, d\mu(\varphi)$ 由菲比尼定理得出。对 $|n| \le N$ 求和，在积分下得到 $D_N(\theta - \varphi)$，因为 $D_N$ 是偶函数。函数 $D_N(t)/(2N + 1)$ 被 $1$ 有界，并在 $t \in 2\pi\mathbb{Z}$ 处趋于 $1$，而在其他地方趋于 $0$，因为 $|D_N(t)| \le 1/|\sin(t/2)|$。测度 $\mu \times \mu$ 是有限的，因此由控制收敛定理得到极限 $(\mu \times \mu)(\{\theta = \varphi\})$。由菲比尼定理，这等于 $\int \mu(\{\varphi\}) \, d\mu(\varphi) = \sum_a \mu(\{a\})^2$，即对可数多个原子的求和。若 $\hat\mu(n) \to 0$，则均值趋于 $0$，因此不存在原子。
:::

::: solution exr:ltwo-sawtooth-sobolev
$\hat f(n) = \frac{(-1)^n i}{n}$对于$n \ne 0$和$\hat f(0) = 0$。所以$\lVert f \rVert_{H^s}^2 = 2 \sum_{n \ge 1} (1 + n^2)^s n^{-2}$，其项的阶为$n^{2s - 2}$。它在$2s - 2 < -1$处恰好收敛，即$s < \frac12$。直接地，$\frac{1}{2\pi} \int_{-\pi}^{\pi} \theta^2 \, d\theta = \frac{\pi^2}{3}$，且由帕塞瓦尔公式得$\lVert f \rVert_2^2 = 2 \zeta(2) = \frac{\pi^2}{3}$。
:::

::: solution exr:ltwo-poisson-positive
由@prop:fejr-poisson-good的第一部分可知，$P_r$的系数为$r^{|n|}$，且级数绝对收敛。测度$d\mu = P_r(\theta) \, d\theta / 2\pi$为正，因为$P_r(\theta) = \frac{1 - r^2}{1 - 2r \cos \theta + r^2} > 0$且$\hat\mu(n) = \hat P_r(n) = r^{|n|}$。由@thm:ltwo-herglotz的简单方向可知，该序列是正定的。其总质量为$\hat P_r(0) = 1 = c_0$。
:::

::: solution exr:ltwo-wiener-inverse
1. $(1 + q e^{i\theta})(1 + q e^{-i\theta}) = 1 + q^2 + 2q \cos \theta$，以及 $\frac{1 + q^2}{2q} = 2$因为 $q^2 - 4q + 1 = 0$。由于 $0 < q < 1$，$\frac{1}{1 + q e^{\pm i\theta}} = \sum_{j \ge 0} (-q)^j e^{\pm ij\theta}$。对于 $n \ge 0$，乘积中 $e^{in\theta}$的系数是 $2q \sum_{k \ge 0} (-q)^{n+k} (-q)^k = \frac{2q}{1 - q^2} (-q)^n$。因为 $\frac{1}{q} = 2 + \sqrt 3$，所以 $\frac{2q}{1 - q^2} = \frac{2}{1/q - q} = \frac{1}{\sqrt 3}$。情况 $n < 0$由对称性得出。
2. $\sum_n |\widehat{1/f}(n)| = \frac{1}{\sqrt 3} \frac{1 + q}{1 - q} = \frac{1}{\sqrt 3} \cdot \frac{3 - \sqrt 3}{\sqrt 3 - 1} = 1$。在$\theta = \pi$处，各项为$\widehat{1/f}(n) (-1)^n = |\widehat{1/f}(n)|$，并且该级数收敛到$\frac{1}{2 + \cos \pi} = 1$。
:::

::: solution exr:ltwo-algebra
1. 由@thm:fser-absolute-convergence可知，$f$和$g$几乎处处等于连续函数，因此它们属于$L^2(\mathbb{T})$。@exr:ltwo-polarized的第2部分给出$\widehat{fg}(n) = \sum_m \hat f(m) \hat g(n - m)$。对$n$取绝对值后求和，并交换非负项求和的次序，得到$\sum_n |\widehat{fg}(n)| \le \sum_m |\hat f(m)| \sum_k |\hat g(k)|$。
2. $\sum_n |\hat f(n)| = \sum_k k^{-2} < \infty$。但对$s > 0$有$\lVert f \rVert_{H^s}^2 = \sum_k (1 + 4^k)^s k^{-4} \ge \sum_k 4^{ks} k^{-4} = \infty$。
:::

::: solution exr:ltwo-bernoulli-parseval
$\lVert g_k \rVert_2^2 = \int_0^1 B_k^2$，且$\sum_{n \ne 0} \frac{(k!)^2}{(2\pi n)^{2k}} = \frac{2 (k!)^2 \zeta(2k)}{(2\pi)^{2k}}$。当$k = 1$时，$\int_0^1 (x - \frac12)^2 \, dx = \frac{1}{12}$，且$\frac{2 \zeta(2)}{4\pi^2} = \frac{1}{12}$。当$k = 2$时，写成$B_2^2 = (x^2 - x)^2 + \frac13 (x^2 - x) + \frac{1}{36}$。由于$\int_0^1 (x^2 - x)^2 \, dx = \frac{1}{30}$和$\int_0^1 (x^2 - x) \, dx = -\frac16$，该积分为$\frac{1}{30} - \frac{1}{18} + \frac{1}{36} = \frac{1}{180}$。该公式给出$\frac{8 \zeta(4)}{16 \pi^4} = \frac{1}{180}$。
:::

::: solution exr:ltwo-basel-compute
对程序包进行测试，得到$N (\frac{\pi^2}{6} - s_N) = 0.95166$、$0.99502$、$0.9995$和$0.9999995$，依次对应$N = 10, 100, 1000, 10^6$，这些值都接近$1 - \frac{1}{2N}$。对于上下界，$\frac{1}{n^2}$介于$\frac{1}{n(n+1)} = \frac1n - \frac{1}{n+1}$和$\frac{1}{n(n-1)} = \frac{1}{n-1} - \frac1n$之间；对$n > N$求和后， telescopes成$\frac{1}{N+1}$和$\frac{1}{N}$。在接近$1.64$的数值附近，float64 求和的每次加法误差约为$10^{-16}$。如果先加大项，每个小项在与接近$1.64$的和值相加时都会被舍入；$10^6$次这样的舍入可累计达到$10^{-10}$，对于大小为$10^{-6}$的尾部，这会产生相对误差$10^{-4}$。如果先加小项，它们在大的累计和面前就不会被丢失。
:::

::: hint exr:ltwo-abel-proof
$A_r f = P_r * f$，且@cor:fejr-dirichlet-problem给出$A_r f \to f$在$L^2$中的形式。对于$r < 1$，系数$r^{|n|} \hat f(n)$是可和的，因此$A_r f$的能量可以从一致收敛的级数中逐项计算。和$\sum r^{2|n|} |\hat f(n)|^2$递增至$\sum |\hat f(n)|^2$。
:::

::: hint exr:ltwo-sobolev-holder
由$A^2 = \lVert f \rVert_{H^s}^2$知，低部分至多为$h A (\sum_{|n| \le 1/h} n^2 (1 + n^2)^{-s})^{1/2}$，量级为$h \cdot h^{s - 3/2}$，因为$2 - 2s > -1$。高部分至多为$2A (\sum_{|n| > 1/h} n^{-2s})^{1/2}$，量级为$h^{s - 1/2}$。
:::

::: hint exr:ltwo-zygmund
块界变为 $\sum_{n \in B_j} |\hat f(n)|^2 \le C' h^{1 + \alpha}$ 与 $h = \pi/2^{j+2}$。Cauchy-Schwarz 步骤则得到一个阶为 $2^{j/2} \cdot 2^{-j(1+\alpha)/2} = 2^{-j\alpha/2}$ 的块和，形成一个几何级数。
:::

::: hint exr:ltwo-herglotz-abel
对于$n = j - k \ge 0$，具有$j - k = n$的配对贡献$\sum_{k \ge 0} r^{n + 2k} = \frac{r^n}{1 - r^2}$。正性来自形式$z_j = r^j e^{ij\theta}$$j \le N$，即$N \to \infty$。然后$\frac{1}{2\pi} \int f q_r$定义了具有$\Lambda_r e_{-n} = r^{|n|} c_n$的正泛函，其余证明不变。
:::

::: hint exr:ltwo-bernstein-modulus
证明的块界变为$\sum_{n \in B_j} |\hat f(n)|^2 \le \frac12 \omega_f(\pi / 2^{j+1})^2$，和$\omega_f(\pi \delta) \le 4 \omega_f(\delta)$。
:::

::: hint exr:ltwo-herglotz-harmonic
第2部分，将$\frac{e^{i\theta} + z}{e^{i\theta} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-in\theta}$展开，并逐项对$\mu$积分。第3部分，单位圆盘上的正调和函数是某个全纯函数的实部，而核的实部就是泊松核。
:::
