---
title: 答案与解法
---

## 自己检查

::: answer chk:fser-examples
1. $2 \cos \theta = e^{i\theta} + e^{-i\theta}$和$\sin 2\theta = (e^{2i\theta} - e^{-2i\theta})/(2i)$。因此$c_0 = 3$、$c_1 = c_{-1} = 1$、$c_2 = -1/(2i) = i/2$、$c_{-2} = -i/2$和$c_n = 0$对$|n| > 2$成立。
2. 每一项$\sin n\pi$都是$0$，所以和为$0$。周期的锯齿波在$\theta = \pi$处从$\pi$跳到$-\pi$，而级数在此取两侧的平均值。$\pi$这个值属于闭区间$[-\pi, \pi]$，但不属于圆周上的函数本身。
3. 由@eq:fser-orthogonality，$u$的平均值就是系数$c_0 e^{0} = c_0$，它与$t$无关。写成方程就是：$\frac{d}{dt} \int u \, d\theta = \int u_{\theta\theta} \, d\theta = u_\theta(\pi, t) - u_\theta(-\pi, t) = 0$，其中用到了周期性。
:::

::: answer chk:fser-circle
1. $\theta^2$与$|\sin \theta|$在$\pm\pi$处取值相等，所以它们可以延拓。$e^\theta$满足$e^{-\pi} \ne e^{\pi}$。$\cos(\theta/2)$在两端都取$0$，所以能延拓成连续函数，并在$\pi$处有一个角点。
2. 方波几乎处处满足$|f| = 1$，所以三个范数都是$1$。对$|\theta|$：$\lVert f \rVert_1 = \frac{1}{2\pi} \cdot \pi^2 = \frac{\pi}{2}$，$\lVert f \rVert_2^2 = \frac{1}{2\pi} \cdot \frac{2\pi^3}{3} = \frac{\pi^2}{3}$，所以$\lVert f \rVert_2 = \pi/\sqrt3$，且$\lVert f \rVert_\infty = \pi$。
3. $f(\cdot - a)$与$f$只在两条长为$a$的弧上不同，分别在$0$和$\pi$附近，而且在那里$|f(\theta - a) - f(\theta)| = 2$。所以$\lVert f(\cdot - a) - f \rVert_1 = \frac{1}{2\pi} \cdot 2a \cdot 2 = 2a/\pi$，它趋于$0$。
:::

::: answer chk:fser-coefficients
1. 由$\cos \theta = (e_1 + e_{-1})/2$，根据调制法则得$\hat g(n) = \frac12 \big( \hat f(n - 1) + \hat f(n + 1) \big)$。
2. $\hat f(0) = \frac{1}{2\pi} \int_0^{2\pi} \theta \, d\theta = \pi$。对$n \ne 0$，分部积分得$\int_0^{2\pi} \theta e^{-i n \theta} \, d\theta = 2\pi / (-i n)$，所以$\hat f(n) = i/n$。锯齿波由 A2 中的$(\pi - f)/2$给出，其系数为$0$和$-i/(2n)$，如@ex:cip-sawtooth所示。
3. $\theta^2$是实值的，所以$\hat f(-n) = \overline{\hat f(n)}$；它又是偶函数，所以由反射法则得$\hat f(-n) = \hat f(n)$。两者合起来，系数都是实数，且$\hat f(-n) = \hat f(n)$。当$n \ne 0$时，它们是$2(-1)^n/n^2$。
:::

::: answer chk:fser-decay
1. $f(\pm\pi) = 0$成立；$f'(\theta) = \pi^2 - 3\theta^2$满足$f'(\pm\pi) = -2\pi^2$，所以$f$在$\mathbb{T}$（圆周）上是$C^1$类函数。$f'$在$\mathbb{T}$（圆周）上连续且分段$C^1$类，其中$f'' = -6\theta$，即$-6$乘锯齿波。由@prop:fser-decay取$k = 2$，得$\hat f(n) = \widehat{f''}(n) / (i n)^2 = -6 (-1)^n i / (n \cdot (-n^2)) = 6 (-1)^n i / n^3$。
2. 不对。对$f \in C^2(\mathbb{T})$，由@prop:fser-decay取$k = 2$得$\sum n^4 |\hat f(n)|^2 < \infty$。但$n^4 / (1 + n^2)^2 \to 1$，所以该级数对$1/(1 + n^2)$发散。仅凭上界@eq:fser-decay无法判定。
3. $|\theta|$从$\pi$降到$0$再升到$\pi$，所以$V = 2\pi$，上界为$2/|n|$。真正的系数在奇数$n$时大小为$2/(\pi n^2)$，在偶数$n \ne 0$时为$0$。该上界阶数不对，因为三角波没有跳跃。
:::

::: answer chk:fser-riemann-lebesgue
1. $\hat f(0) = \frac14$，且对$n \ne 0$，$\hat f(n) = \frac{1}{2\pi} \int_0^{\pi/2} e^{-i n \theta} \, d\theta = \frac{1 - e^{-i n \pi/2}}{2\pi i n}$。其大小不超过$1/(\pi |n|)$，而它趋于$0$。
2. 是的：$\int_{-\pi}^{\pi} |\theta|^{-1/2} \, d\theta = 4\sqrt\pi$，所以$\lVert f \rVert_1 = 2/\sqrt\pi$。该引理给出$\hat f(n) \to 0$，尽管$f$无界，上界@eq:fser-decay不适用。
3. 不对。该引理对每个$f \in L^1(\mathbb{T})$都给出$\hat f(n) \to 0$。
:::

::: answer chk:fser-convolution
1. $e_m * f = \hat f(m) e_m$。方波满足$\hat f(2) = 0$和$\hat f(1) = 2/(\pi i)$，所以$e_2 * f = 0$且$e_1 * f = \frac{2}{\pi i} e_1$。
2. 由@eq:fser-orthogonality，$S_M f$是系数为$\hat f(n)$（当$|n| \le M$时）和$0$（其余情形）的三角多项式。$S_N$只保留$|n| \le N$的那些系数。剩余部分就是$|n| \le \min(N, M)$时的$\hat f(n)$，即$S_{\min(N, M)} f$。
3. $\widehat{f * f}(n) = \hat f(n)^2$，当$n$为奇数时它等于$(2/(\pi i n))^2 = -4/(\pi^2 n^2)$，当$n$为偶数时等于$0$，其中$n = 0$也包括在内。三角波在$0$处取$\pi/2$，在奇数$n$处取$-2/(\pi n^2)$。因此$f * f$与$\frac{2}{\pi} |\theta| - 1$有相同的系数。两者都连续（由@thm:fser-convolution的第 4 部分，对$f * f$而言），所以由@thm:fser-uniqueness得$f * f = \frac{2}{\pi} |\theta| - 1$处处成立。在$\theta = 0$处，两边都是$-1$。
:::

::: answer chk:fser-partial-sums
1. 在$x = \pi$处，$\sum (-1)^k / k^2 = -\pi^2/12$。所以$\sum (-1)^{k+1} / k^2 = \pi^2/12$。
2. 从值来看：对奇数$n$，$|\hat f(n)| = 2/(\pi |n|)$；而$\sum_{k \text{ odd}} 1/k$发散。从跳跃来看：如果系数可和，那么由@thm:fser-absolute-convergence，$f$会几乎处处等于一个连续函数。而一个在$(-\pi, 0)$上取$-1$、在$(0, \pi)$上取$1$的函数不是连续函数。
3. $\theta^2$的$2(-1)^n/n^2$可和。$|\sin \theta|$在偶数$n$处的$-2/(\pi(n^2 - 1))$也可和（@exr:fser-abs-sine）。锯齿波的$(-1)^n i/n$不可和，而且它有跳跃。
:::

## 习题

::: solution exr:fser-de-moivre
利用$\cos \theta = (e^{i\theta} + e^{-i\theta})/2$和$\sin \theta = (e^{i\theta} - e^{-i\theta})/(2i)$，得$\cos^2 \theta = \frac14 e^{2i\theta} + \frac12 + \frac14 e^{-2i\theta}$，其中$\pm 2$处的系数是$\frac14$，$0$处的系数是$\frac12$。立方后，
$$ \sin^3 \theta = \frac{e^{3i\theta} - 3 e^{i\theta} + 3 e^{-i\theta} - e^{-3i\theta}}{(2i)^3} , $$
并得$1/(2i)^3 = i/8$。系数是$c_3 = i/8$、$c_1 = -3i/8$、$c_{-1} = 3i/8$和$c_{-3} = -i/8$。函数$\frac34 \sin \theta - \frac14 \sin 3\theta$在$1$处为$\frac34 \cdot \frac{1}{2i} = -\frac{3i}{8}$，在$3$处为$-\frac14 \cdot \frac{1}{2i} = \frac{i}{8}$，在$-1$和$-3$处则取其共轭值。这两个三角多项式系数相同，所以相等。
:::

::: solution exr:fser-pulse
1. $\hat f(0) = \frac{1}{2\pi} \cdot 2a = a/\pi$。对$n \ne 0$，
$$ \hat f(n) = \frac{1}{2\pi} \int_{-a}^{a} e^{-i n \theta} \, d\theta = \frac{1}{2\pi} \cdot \frac{e^{-i n a} - e^{i n a}}{-i n} = \frac{\sin n a}{\pi n} . $$
2. $\mathbf{1}_{[0, \pi]}(\theta) = p(\theta - \pi/2)$，其中$p$是脉冲，参数为$a = \pi/2$。由平移法则，它的系数在$0$处为$\frac12$，对$n \ne 0$则为$e^{-i n \pi/2} \sin(n\pi/2)/(\pi n)$。方波$2 \cdot \mathbf{1}_{[0, \pi]} - 1$当$0$时取$2 \cdot \frac12 - 1 = 0$，当$n \ne 0$时取$2 e^{-i n \pi/2} \sin(n\pi/2)/(\pi n)$。当$n$为偶数时这是$0$。当$n = 2m + 1$为奇数时，$e^{-i n \pi/2} = (-i)^n = (-1)^m (-i)$且$\sin(n\pi/2) = (-1)^m$，所以乘积为$-i$。系数为$-2i/(\pi n) = 2/(\pi i n)$，与@ex:fser-three-waves一致。
:::

::: solution exr:fser-exponential
1. 因为$e^{\pm i n \pi} = (-1)^n$，
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{(a - i n)\theta} \, d\theta = \frac{1}{2\pi} \cdot \frac{(-1)^n (e^{a\pi} - e^{-a\pi})}{a - i n} = \frac{(-1)^n \sinh(a\pi)}{\pi (a - i n)} . $$
2. $f$在$[-\pi, \pi]$上是$C^1$函数，只在$t_1 = \pi$处有一个跳跃，且$J = f(-\pi^+) - f(\pi^-) = e^{-a\pi} - e^{a\pi} = -2 \sinh(a\pi)$。由于$f' = a f$，@eq:fser-jumps中的积分是$2\pi a \hat f(n)$。所以对$n \ne 0$，
$$ 2\pi \hat f(n) = \frac{1}{i n} \big( -2 \sinh(a\pi) (-1)^n + 2\pi a \hat f(n) \big) . $$
乘以$i n$并整理，得$2\pi \hat f(n) (i n - a) = -2 (-1)^n \sinh(a\pi)$，这就是第 1 部分。当$n = 0$时，第 1 部分是直接积分。
3. 在第 2 部分中，积分项$2\pi a \hat f(n)$趋于$0$，所以$|n \hat f(n)| \to |J|/(2\pi) = \sinh(|a|\pi)/\pi \ne 0$。跳跃迫使阶为$1/|n|$。第 1 部分也表明了这一点：$|\hat f(n)| = \sinh(|a|\pi) / (\pi \sqrt{a^2 + n^2})$。
:::

::: solution exr:fser-trig-poly
1. 由@eq:fser-orthogonality可知，$\hat P(n) = \sum_{|m| \le N} c_m \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i m \theta} e^{-i n \theta} \, d\theta$；当$|n| \le N$时它为$c_n$，否则为$0$。对于$M \ge N$，有$S_M P = \sum_{|n| \le M} \hat P(n) e_n = \sum_{|n| \le N} c_n e_n = P$。
2. $\overline{P} = \sum \overline{c_n} e_{-n} = \sum \overline{c_{-n}} e_n$. 根据第1部分，两个三角多项式相等当且仅当它们的系数相同。所以 $P = \overline{P}$当且仅当 $c_n = \overline{c_{-n}}$对所有 $n$成立。
:::

::: solution exr:fser-lean
`fourierCoeff_fourier` 表述了每个时期的第一个断言，$T > 0$ 随之提供一个实例 `Fact (0 < T)`。通过这一导入，Lean 未能找到 $T = 2\pi$ 的相应实例，因此该文件从 `Real.two_pi_pos` 提供了它。第二个断言通过 `Pi.single_eq_of_ne` 在 $m \ne n$ 上求值 `Pi.single n 1`。

```lean
import Mathlib.Analysis.Fourier.AddCircle

open scoped Real

instance : Fact (0 < 2 * π) := ⟨Real.two_pi_pos⟩

example (n : ℤ) :
    fourierCoeff (T := 2 * π) (fourier n) = Pi.single n 1 :=
  fourierCoeff_fourier n

example (n m : ℤ) (h : m ≠ n) :
    fourierCoeff (T := 2 * π) (fourier n) m = 0 := by
  rw [fourierCoeff_fourier]
  exact Pi.single_eq_of_ne h 1
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: solution exr:fser-translate-modulate
1. $f(\theta + a) = f(\theta - (-a))$，所以它的系数是 $e^{i n a} \hat f(n)$。
2. 由第1部分可知，$g(\theta) = f(\theta + \pi)$的系数为$\hat g(n) = (-1)^n \hat f(n)$。若$g = -f$几乎处处成立，则$(-1)^n \hat f(n) = -\hat f(n)$，所以对所有偶数$n$都有$\hat f(n) = 0$。反之，若对所有偶数$n$都有$\hat f(n) = 0$，则对所有$n$都有$\hat g(n) = -\hat f(n)$，由@thm:fser-uniqueness可知$g = -f$几乎处处成立。对于方波，在$\theta \in (-\pi, 0)$上有$\operatorname{sign}(\theta + \pi) = 1 = -\operatorname{sign} \theta$，在$(0, \pi)$上同样成立。它的偶数系数为$0$。
3. $\cos k\theta = (e_k + e_{-k})/2$和$\sin k\theta = (e_k - e_{-k})/(2i)$。根据调制规则，$f \cos k\theta$具有$\frac12 \big( \hat f(n - k) + \hat f(n + k) \big)$，$f \sin k\theta$具有$\frac{1}{2i} \big( \hat f(n - k) - \hat f(n + k) \big)$。
:::

::: solution exr:fser-real-even
如果$f$几乎处处为实数，则$f = \overline{f}$，且共轭规则给出$\hat f(n) = \overline{\hat f(-n)}$。反之，若对所有$n$都有$\hat f(-n) = \overline{\hat f(n)}$，则$\overline{f}$的系数为$\overline{\hat f(-n)} = \hat f(n)$。因此$f - \overline{f}$的所有系数均为$0$，且$f = \overline{f}$几乎处处成立，由@thm:fser-uniqueness可知。

如果$f$是偶的，则反射法则给出$\hat f(n) = \hat f(-n)$。反之，若$\hat f(-n) = \hat f(n)$，则$g(\theta) = f(-\theta)$的系数满足$\hat g(n) = \hat f(-n) = \hat f(n)$，由@thm:fser-uniqueness可知$g = f$几乎处处成立。在这两个命题中，“若”的部分需要唯一性；“仅有”的部分是变量替换。
:::

::: solution exr:fser-abs-sine
1. $f$是偶的，所以$\hat f(n) = \frac{1}{\pi} \int_0^\pi \sin\theta \cos n\theta \, d\theta$，且$\sin \theta \cos n\theta = \frac12 \big( \sin(1 + n)\theta + \sin(1 - n)\theta \big)$。当$k \ne 0$时，$\int_0^\pi \sin k\theta \, d\theta = (1 - (-1)^k)/k$。对偶数$n$，两个$1 \pm n$都是奇数，并且
$$ \hat f(n) = \frac{1}{\pi} \Big( \frac{1}{1 + n} + \frac{1}{1 - n} \Big) = \frac{2}{\pi (1 - n^2)} = -\frac{2}{\pi (n^2 - 1)} . $$
当$n = 0$时，它为$2/\pi$。对奇数$n$，两个$1 \pm n$都是偶数，每个积分都是$0$；当$n = \pm 1$时，其中一个是$\int_0^\pi \sin 0 = 0$。
2. $f$在$\mathbb{T}$上连续，且$\sum_{n \text{ even}} 2/(\pi |n^2 - 1|) < \infty$。由@thm:fser-absolute-convergence可知，$S_N f \to f$一致成立。在$n = \pm 2m$处的项合并为$2 \hat f(2m) \cos 2m\theta = -\frac{4}{\pi} \frac{\cos 2m\theta}{4m^2 - 1}$。
3. 当$\theta = 0$时，有$0 = \frac{2}{\pi} - \frac{4}{\pi} \sum_{m \ge 1} \frac{1}{4m^2 - 1}$，所以和为$\frac12$。由裂项相消得$\frac{1}{4m^2 - 1} = \frac12 \big( \frac{1}{2m - 1} - \frac{1}{2m + 1} \big)$，而部分和$\frac12 \big( 1 - \frac{1}{2M + 1} \big)$趋于$\frac12$。
:::

::: solution exr:fser-sawtooth-leibniz
1. 系数$(-1)^n i/n$具有$\sum 1/|n| = \infty$。事实上，没有任何定理能保证一致收敛：部分和是连续的，而$\mathbb{T}$上的锯齿函数在$\pi$处有跳跃。
2. 当$\theta = \pi/2$时，项$\sin(n\pi/2)$对偶数$n$为$0$，对$n = 2m + 1$为$(-1)^m$，其中$(-1)^{n+1} = 1$。因此，$2 \sum (-1)^{n+1} \sin(n\pi/2)/n$的部分和是$1 - \frac13 + \frac15 - \dots$的部分和的两倍，它们趋于$\pi/2$。莱布尼茨级数的和为$\pi/4$。
:::

::: solution exr:fser-sine-cubes
1. 级数@eq:fser-cosine-series在$[0, 2\pi]$上一致收敛，依据是M判别法，用$\sum 1/k^2$作控制项。由@thm:uniform-limit-integral可知，我们可以在$[0, x]$上逐项积分，且$\int_0^x \cos k t \, dt = \sin(k x)/k$成立。右边的积分结果为$\frac{\pi^2 x}{6} - \frac{\pi x^2}{4} + \frac{x^3}{12}$。
2. 在$x = \pi$处，左边是$0$，右边是$\pi^3 \big( \frac16 - \frac14 + \frac{1}{12} \big) = 0$。
3. 当$x = \pi/2$时，$\sin(k\pi/2)$对偶数$k$为$0$，对$k = 2m + 1$为$(-1)^m$。右边为$\frac{\pi^3}{12} - \frac{\pi^3}{16} + \frac{\pi^3}{96} = \frac{(8 - 6 + 1)\pi^3}{96} = \frac{\pi^3}{32} \approx 0.9689$。
:::

::: solution exr:fser-poisson-convolution
由@thm:fser-convolution的第2部分和@prop:fser-poisson-coefficients得$\widehat{P_r * P_s}(n) = r^{|n|} s^{|n|} = (rs)^{|n|} = \hat P_{rs}(n)$。所以由@thm:fser-uniqueness可知$P_r * P_s = P_{rs}$几乎处处成立。两边都是连续的：$P_{rs}$由它的闭式表达式可知，$P_r * P_s$由第4部分可知，因为$P_s$有界。两个连续函数若在某一点不同，则必在某个开弧上不同，而该开弧具有正测度。因此它们处处相等。

对$g \in L^1(\mathbb{T})$，$P_s * (P_r * g)$和$P_{rs} * g$的系数都是$s^{|n|} r^{|n|} \hat g(n) = (rs)^{|n|} \hat g(n)$。由@thm:fser-uniqueness可知它们几乎处处相等；两者都连续，所以处处相等，这用到了第4部分以及第3部分，第3部分使有界因子可以放在第二个位置。
:::

::: solution exr:fser-dft-square
1. 取$\theta_j = 2\pi j/M$，则当$j = 0$和$j = M/2$时，样本为$0$；当$1 \le j < M/2$时为$1$，当$M/2 < j < M$时为$-1$。令$z = e^{-2\pi i n/M}$，则$z^{M/2} = (-1)^n$。将第二个范围平移$M/2$，
$$ c_n = \frac{1}{M} \big( 1 - (-1)^n \big) \sum_{j = 1}^{M/2 - 1} z^j . $$
这对偶数$n$是$0$。对奇数$n$，$z \ne 1$且$z^{M/2} = -1$，所以几何和为$(z - z^{M/2})/(1 - z) = (1 + z)/(1 - z)$。取$z = e^{-i\alpha}$和$\alpha = 2\pi n/M$，
$$ \frac{1 + z}{1 - z} = \frac{e^{i\alpha/2} + e^{-i\alpha/2}}{e^{i\alpha/2} - e^{-i\alpha/2}} = -i \cot \frac{\alpha}{2} , $$
所以 $c_n = -\frac{2i}{M} \cot \frac{\pi n}{M}$。方波具有 $\hat f(n) = 2/(\pi i n) = -2i/(\pi n)$。
2. 取$x = \pi n/M$，则$\frac{2}{M} \cot x = \frac{2}{\pi n} - \frac{2\pi n}{3 M^2} + O(n^3/M^4)$。因此$c_n - \hat f(n) = \frac{2\pi i n}{3 M^2} + O(n^3/M^4)$，其大小约为$2\pi |n| / (3 M^2)$。
3. 测试在$n = \pm 49$处找到最大误差$9.8 \cdot 10^{-5}$，这是奇数$|n| \le 50$中的最大者。第2部分给出$2\pi \cdot 49 / (3 \cdot 1024^2) \approx 9.79 \cdot 10^{-5}$。误差随$n$线性增长，这是梯形法则在跳跃点处的偏差。
:::

::: solution exr:fser-riemann-lebesgue-translation
1. 由平移规则，$g(\theta) = f(\theta - \pi/n)$的系数为$\hat g(n) = e^{-i n \pi/n} \hat f(n) = -\hat f(n)$。所以$\hat f(n) - \hat g(n) = 2 \hat f(n)$，而左边是$f - g$在$n$处的系数，即所示积分。
2. 对$f - g$应用@eq:fser-coefficient-bound，得$2 |\hat f(n)| \le \lVert f - f(\cdot - \pi/n) \rVert_1$。当$|n| \to \infty$时，$\pi/n \to 0$，且@lem:fser-translation中取$p = 1$使右边趋于$0$。
3. 对每个$\theta$，$|f(\theta) - f(\theta - \pi/n)| \le C (\pi/|n|)^\alpha$。所以$\lVert f - f(\cdot - \pi/n) \rVert_1 \le C (\pi/|n|)^\alpha$，由第2部分得$|\hat f(n)| \le \frac{C}{2} (\pi/|n|)^\alpha$。
:::

::: solution exr:fser-convolution-proof
1. 固定$\theta$，使@eq:fser-convolution绝对收敛，并令$\psi = \theta - \varphi$。新区间$[\theta - \pi, \theta + \pi]$的长度为$2\pi$，所以由@eq:fser-shift，
$$ (f * g)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\psi) \, g(\theta - \psi) \, d\psi = (g * f)(\theta) . $$
2. 由托内利定理及@eq:fser-shift，
$$ \frac{1}{(2\pi)^3} \int \int \int |f(\theta - \varphi - \psi)| \, |g(\psi)| \, |k(\varphi)| \, d\psi \, d\varphi \, d\theta = \lVert f \rVert_1 \lVert g \rVert_1 \lVert k \rVert_1 < \infty . $$
对于几乎每一个$\theta$，函数$(\psi, \varphi) \mapsto f(\theta - \varphi - \psi) g(\psi) k(\varphi)$是可积的。对于这样的$\theta$，定理的第一部分得出$f * g \in L^1(\mathbb{T})$，
$$ \big( (f * g) * k \big)(\theta) = \frac{1}{(2\pi)^2} \int \int f(\theta - \varphi - \psi) g(\psi) k(\varphi) \, d\psi \, d\varphi . $$
在内层积分中令$\chi = \psi + \varphi$，并用@eq:fser-shift。然后用 Fubini 定理交换积分次序：
$$ \frac{1}{(2\pi)^2} \int f(\theta - \chi) \int g(\chi - \varphi) k(\varphi) \, d\varphi \, d\chi = \frac{1}{2\pi} \int f(\theta - \chi) (g * k)(\chi) \, d\chi = \big( f * (g * k) \big)(\theta) . $$
3. 对每一个$\theta$，几乎对每一个$\varphi$有$|f(\theta - \varphi) g(\varphi)| \le \lVert g \rVert_\infty |f(\theta - \varphi)|$，且$\frac{1}{2\pi} \int |f(\theta - \varphi)| \, d\varphi = \lVert f \rVert_1$由@eq:fser-shift给出。因此积分收敛，且$|(f * g)(\theta)| \le \lVert f \rVert_1 \lVert g \rVert_\infty$。接下来，
$$ |(f * g)(\theta) - (f * g)(\theta')| \le \frac{\lVert g \rVert_\infty}{2\pi} \int_{-\pi}^{\pi} |f(\theta - \varphi) - f(\theta' - \varphi)| \, d\varphi . $$
令$u = \theta' - \varphi$，被积函数为$|f(u + (\theta - \theta')) - f(u)|$，所以右边是$\lVert f(\cdot + (\theta - \theta')) - f \rVert_1 \lVert g \rVert_\infty$。当$\theta' \to \theta$时，由@lem:fser-translation可知它趋于$0$。
4. 当$p = 1$时这是第1部分，当$p = \infty$时这是第3部分。设$1 < p < \infty$，设$\mu$为测度$|f(\varphi)| \, d\varphi / 2\pi$的测度，其质量为$\lVert f \rVert_1$。由定理的第三部分 $|(f * g)(\theta)| \le \int |g(\theta - \varphi)| \, d\mu(\varphi)$，以及取$1$和$|g(\theta - \cdot)|$的 Hölder 不等式，
$$ |(f * g)(\theta)|^p \le \lVert f \rVert_1^{p - 1} \int |g(\theta - \varphi)|^p \, d\mu(\varphi) . $$
对$\theta$积分，权为$d\theta/2\pi$，并利用 Tonelli 定理和@eq:fser-shift：$\lVert f * g \rVert_p^p \le \lVert f \rVert_1^{p - 1} \lVert g \rVert_p^p \lVert f \rVert_1$。
:::

::: solution exr:fser-bv-proof
1. 如证明中那样，取$R = \sum_{k = 1}^{K} f_k (E_k - E_{k-1})$，其中$E_0 = E_K$。然后
$$ R = \sum_{k = 1}^{K} f_k E_k - \sum_{k = 0}^{K - 1} f_{k+1} E_k = \sum_{k = 1}^{K} f_k E_k - \sum_{k = 1}^{K} f_{k+1} E_k , $$
因为项$f_1 E_0$等于$f_{K+1} E_K$。所以$|R| \le \frac{1}{|n|} \sum_{k = 1}^{K} |f_k - f_{k+1}|$。最后一项是$|f(\pi) - f(\theta_1)| = |f(-\pi) - f(\theta_1)|$，所以求和是对划分$-\pi < \theta_1 < \dots < \theta_K = \pi$遍及进行的，并且至多为$W$。证明中的黎曼和估计不变，且$2\pi |\hat f(n)| \le W/|n|$。
2. 当$f(0) = f(\pm\pi) = 0$时，全变差为$1 + 2 + 1 = 4$：在$-\pi$处从$0$到$-1$，经过$0$从$-1$到$1$，在$\pi$处从$1$到$0$。所以$W/(2\pi |n|) = 2/(\pi |n|)$，当$n$为奇数时它等于$|\hat f(n)|$。
3. 设$\tilde g = g$在$[-\pi, \pi)$上成立，且$\tilde g(\pi) = g(-\pi)$。它与$g$的系数相同。在$\tilde g$关于$[-\pi, \pi]$的划分的变分和中，只有最后一项改变，改变量至多为$|g(\pi) - g(-\pi)| \le V$。因此$\tilde g$的变分满足$W \le 2V$，第一部分给出$|\hat g(n)| \le 2V/(2\pi |n|) = V/(\pi |n|)$。
:::

::: solution exr:fser-odd-fourth
1. 令$u = x - \pi$，则$g = \frac{u^2}{4} - \frac{\pi^2}{12}$在$|u| \le \pi$上成立。于是
$$ \int_{-\pi}^{\pi} \Big( \frac{u^4}{16} - \frac{\pi^2 u^2}{24} + \frac{\pi^4}{144} \Big) du = 2\pi^5 \Big( \frac{1}{80} - \frac{1}{72} + \frac{1}{144} \Big) = \frac{2\pi^5}{180} , $$
所以$\lVert g \rVert_2^2 = \pi^4/180$。系数在$0$处为$0$，在其余各处为$1/(2n^2)$，由@thm:hilb-parseval得到$\pi^4/180 = \sum_{n \ne 0} \frac{1}{4 n^4} = \frac12 \sum_{n \ge 1} \frac{1}{n^4}$。所以$\sum 1/n^4 = \pi^4/90$，这就是@exr:hilb-basel-four的值。
2. 偶数项得到$\sum 1/(2m)^4 = \frac{1}{16} \cdot \frac{\pi^4}{90}$，所以奇数项得到$\frac{15}{16} \cdot \frac{\pi^4}{90} = \frac{\pi^4}{96}$。
3. $\lVert |\theta| \rVert_2^2 = \pi^2/3$（@chk:fser-circle）系数在$\pi/2$处为$0$，在奇数$k$处为$-2/(\pi k^2)$。由帕塞瓦尔等式得$\frac{\pi^2}{3} = \frac{\pi^2}{4} + 2 \sum_{k \text{ odd}, k > 0} \frac{4}{\pi^2 k^4}$，所以$\sum_{k \text{ odd}} 1/k^4 = \frac{\pi^2}{12} \cdot \frac{\pi^2}{8} = \frac{\pi^4}{96}$。
:::

::: solution exr:fser-heat-ring
1. 在$\theta$方向求$j$阶导数、在$t$方向求$l$阶导数，会把项$n$乘以$(i n)^j (-n^2)^l$。当$t \ge t_0$时，由@eq:fser-coefficient-bound，其大小至多为$\lVert f \rVert_1 |n|^{j + 2l} e^{-n^2 t_0}$。这些界是可求和的，因为对某个常数$C_m$，$|n|^{m} e^{-n^2 t_0} \le C_m e^{-|n| t_0}$成立。由 M 判别法，所有这些级数一致收敛；对实部和虚部分别用@thm:uniform-limit-derivative，可知它们是$u$的导数。每一项都满足@eq:fser-heat，所以$u$也满足。
2. $|u(\theta, t) - \hat f(0)| \le \sum_{n \ne 0} \lVert f \rVert_1 e^{-n^2 t} \le 2 \lVert f \rVert_1 \sum_{n \ge 1} e^{-n t} = 2 \lVert f \rVert_1 \frac{e^{-t}}{1 - e^{-t}}$，因为$n^2 \ge n$。当$t \to \infty$时，它趋于$0$。
3. 由@eq:fser-three-waves，$\operatorname{sign}(y + \frac{\pi}{2}) \sim \frac{4}{\pi} \sum_{k \text{ odd}} \frac{\sin(k y + k\pi/2)}{k}$。当$k = 2m + 1$为奇数时，$\sin(k y + k\pi/2) = (-1)^m \cos k y$。所以傅里叶级数的左边等于$\frac{\pi}{4}$乘以$h(y) = \operatorname{sign}(y + \frac{\pi}{2})$的级数，后者以周期$2\pi$延拓。在$[-\pi, \pi]$上，当$|y| < \frac{\pi}{2}$时$h = 1$，当$\frac{\pi}{2} < |y| \le \pi$时$h = -1$。该级数在$|y| < \frac{\pi}{2}$上表示$\frac{\pi}{4}$，在$\frac{\pi}{2} < |y| \le \pi$上表示$-\frac{\pi}{4}$，在$y = \pm\frac{\pi}{2}$处等于$0$。
:::

::: solution exr:fser-riemann-lemma
1. $I_j$的长度为$2\pi/n$，是$\cos n\theta$的一个完整周期，所以$\int_{I_j} \cos n\theta \, d\theta = 0$。于是
$$ \Big| \int_{I_j} f(\theta) \cos n\theta \, d\theta \Big| = \Big| \int_{I_j} \big( f(\theta) - m_j \big) \cos n\theta \, d\theta \Big| \le \int_{I_j} (f - m_j) \le (M_j - m_j) \frac{2\pi}{n} . $$
对$j$求和。
2. 设$\varepsilon > 0$，$B = \sup |f|$，由@thm:riemann-criterion取划分$P$，它有$k$个点且满足$U(f, P) - L(f, P) < \varepsilon$。内部不含$P$中点的区间$I_j$都落在$P$的某个区间之内。在这样的$I_j$上，振幅$M_j - m_j$不超过围绕它的$P$区间的振幅。因此这些$I_j$对第一部分的和的贡献至多为$\varepsilon$。至多有$k$个区间$I_j$内部含$P$中的点，它们的贡献至多为$k \cdot 2B \cdot 2\pi/n$。所以当$n$充分大时，总和小于$2\varepsilon$。同样的论证适用于$\sin n\theta$，它在$I_j$上的积分也是$0$。
3. $|\theta|^{-1/2}$在$0$附近无界，所以在$0$处的区间上$M_j = \infty$，第一部分的上界为无穷大。该函数不是黎曼可积的，只是广义可积。@thm:fser-riemann-lebesgue的证明只需要$f \in L^1(\mathbb{T})$：它用阶梯函数在$L^1$中逼近$f$，而$|\hat f(n) - \hat g(n)| \le \lVert f - g \rVert_1$控制其余部分。
:::
