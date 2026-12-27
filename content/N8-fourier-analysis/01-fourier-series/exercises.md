---
title: 练习
---

::: exercise exr:fser-de-moivre {level=1}
写出 $\cos \theta$ 和 $\sin \theta$ 与 $e^{\pm i \theta}$，求出 $\cos^2 \theta$ 和 $\sin^3 \theta$ 的系数。推导出 $\sin^3 \theta = \frac14 (3 \sin \theta - \sin 3\theta)$。
:::

::: exercise exr:fser-pulse {level=1}
设$0 < a < \pi$和$f = \mathbf{1}_{[-a, a]}$在$[-\pi, \pi]$上。

1. 证明 $\hat f(0) = a/\pi$ 和 $\hat f(n) = \sin(n a)/(\pi n)$ 对于 $n \ne 0$ 成立。
2. 方波几乎处处是$2 \cdot \mathbf{1}_{[0, \pi]} - 1$，而$\mathbf{1}_{[0, \pi]}$是脉冲的平移，具有$a = \pi/2$。使用@prop:fser-symmetries来恢复方波的系数。
:::

::: exercise exr:fser-exponential {level=1}
设$a \ne 0$为实数，且$f(\theta) = e^{a \theta}$在$(-\pi, \pi)$上定义，以$2\pi$为周期进行延拓。

1. 证明 $\hat f(n) = (-1)^n \sinh(a\pi) / \big( \pi (a - i n) \big)$。
2. 由@eq:fser-jumps出发，利用$f' = a f$及$f$在$\pi$处的跃变，推导出同一公式。
3. 从第二部分可知，$|\hat f(n)|$的阶为$1/|n|$，而非更小。
:::

::: exercise exr:fser-trig-poly {level=1}
设 $P(\theta) = \sum_{|n| \le N} c_n e^{i n \theta}$。

1. 证明 $\hat P(n) = c_n$ 对于 $|n| \le N$ 和 $\hat P(n) = 0$ 对于 $|n| > N$，并且 $S_M P = P$ 对于 $M \ge N$。
2. 证明：$P$是实值函数当且仅当$c_{-n} = \overline{c_n}$对所有$n$成立。
:::

::: exercise exr:fser-lean {level=1 lean=true}
在 Lean 中使用 Mathlib，长度为 $T$ 的圆是 `AddCircle T`，函数 $e_n$ 是 `fourier n`，而 `fourierCoeff f n` 是质量 $1$ 的测度的系数 @def:fser-fourier-coefficient。对于 $T = 2\pi$，证明 `fourier n` 的系数是 `Pi.single n 1`，即在 $n$ 处为 $1$，其余位置为 $0$。然后证明其在 $m \ne n$ 处的系数是 $0$。这即是 @eq:fser-orthogonality。
:::

::: exercise exr:fser-translate-modulate {level=2}
设 $f \in L^1(\mathbb{T})$。

1. 求$f(\theta + a)$的系数。
2. 证明：对几乎每一个$\theta$，$f(\theta + \pi) = -f(\theta)$成立当且仅当对每一个偶数$n$，$\hat f(n) = 0$成立。以方波为例验证此结论。
3. 求$f(\theta) \cos k\theta$及$f(\theta) \sin k\theta$在$k \in \mathbb{Z}$中的系数。
:::

::: exercise exr:fser-real-even {level=2}
设 $f \in L^1(\mathbb{T})$。证明 $f$在几乎处处为实数，当且仅当 $\hat f(-n) = \overline{\hat f(n)}$对所有 $n$成立。证明 $f$是偶函数，即在几乎每一个 $\theta$上满足 $f(-\theta) = f(\theta)$，当且仅当 $\hat f(-n) = \hat f(n)$对所有 $n$成立。每个陈述中需要 @thm:fser-uniqueness的部分是哪一半？
:::

::: exercise exr:fser-abs-sine {level=2}
1. 证明$|\sin \theta|$的傅里叶系数满足$\hat f(0) = 2/\pi$，并且当$n \ne 0$为偶数时$\hat f(n) = -2/\big( \pi (n^2 - 1) \big)$成立，当$n$为奇数时$\hat f(n) = 0$成立。
2. 证明对所有$\theta$，$|\sin \theta| = \frac{2}{\pi} - \frac{4}{\pi} \sum_{m \ge 1} \frac{\cos 2m\theta}{4m^2 - 1}$成立，而且该级数一致收敛。
3. 由此推出$\sum_{m \ge 1} 1/(4m^2 - 1) = \frac12$，并用裂项相消法检验。
:::

::: exercise exr:fser-sawtooth-leibniz {level=2}
第二章证明锯齿波级数在每一个$\theta \in (-\pi, \pi)$处收敛到$\theta$。这假定。

1. 为什么@thm:fser-absolute-convergence不能给出它？
2. 令$\theta = \pi/2$，推出莱布尼茨级数$1 - \frac13 + \frac15 - \frac17 + \dots = \frac{\pi}{4}$。
:::

::: exercise exr:fser-sine-cubes {level=2}
1. 将@eq:fser-cosine-series从$0$积分到$x$，并说明可以逐项积分，以此证明当$0 \le x \le 2\pi$时结论成立。
$$ \sum_{k = 1}^{\infty} \frac{\sin k x}{k^3} = \frac{\pi^2 x}{6} - \frac{\pi x^2}{4} + \frac{x^3}{12} . $$
2. 在$x = \pi$处检验该公式。
3. 令$x = \pi/2$，并证明$1 - \frac{1}{3^3} + \frac{1}{5^3} - \frac{1}{7^3} + \dots = \frac{\pi^3}{32} \approx 0.9689$。
:::

::: exercise exr:fser-poisson-convolution {level=2}
设$0 \le r, s < 1$。证明每一点处都有$P_r * P_s = P_{rs}$。推出当$g \in L^1(\mathbb{T})$时$P_s * (P_r * g) = P_{rs} * g$成立。
:::

::: exercise exr:fser-dft-square {level=2 compute=true}
将@alg:fser-coefficients应用于方波，其中$M$为偶函数，跳跃点处取值为$0$。

1. 证明：当$n$为偶数时$c_n = 0$，当$n$为奇数时$c_n = -\frac{2i}{M} \cot \frac{\pi n}{M}$，而$\hat f(n) = -\frac{2i}{\pi n}$。利用几何级数求和。
2. 利用$\cot x = \frac1x - \frac{x}{3} + O(x^3)$证明误差约为$2\pi n / (3 M^2)$。
3. 运行 Go 包中$M = 1024$和$|n| \le 50$的测试。求出最大误差及其所在的位置$n$，并与第2部分比较。
:::

::: exercise exr:fser-riemann-lebesgue-translation {level=3}
本题给出@thm:fser-riemann-lebesgue的另一个证明。设$f \in L^1(\mathbb{T})$和$n \ne 0$。

1. 利用@prop:fser-symmetries证明$2 \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} \big( f(\theta) - f(\theta - \pi/n) \big) e^{-i n \theta} \, d\theta$。
2. 由此推出$|\hat f(n)| \le \frac12 \lVert f - f(\cdot - \pi/n) \rVert_1$，并用@lem:fser-translation完成证明。
3. 设$f$满足$|f(\theta) - f(\varphi)| \le C |\theta - \varphi|^\alpha$，其中$0 < \alpha \le 1$。推出$|\hat f(n)| \le \frac{C}{2} (\pi / |n|)^\alpha$。
:::

::: exercise exr:fser-convolution-proof {level=3}
证明@thm:fser-convolution的第3部分和第4部分。

1. 作代换$\varphi \mapsto \theta - \varphi$，证明$f * g = g * f$。
2. 利用富比尼定理和该定理的第1部分，证明$(f * g) * k = f * (g * k)$几乎处处成立。
3. 设$g \in L^\infty(\mathbb{T})$。证明积分@eq:fser-convolution在每一个$\theta$处收敛，证明$|(f * g)(\theta) - (f * g)(\theta')| \le \lVert f(\cdot + (\theta - \theta')) - f \rVert_1 \lVert g \rVert_\infty$和$\lVert f * g \rVert_\infty \le \lVert f \rVert_1 \lVert g \rVert_\infty$成立，并证明$f * g$连续，然后由此推出@lem:fser-translation成立。
4. 对$g \in L^p(\mathbb{T})$，证明$\lVert f * g \rVert_p \le \lVert f \rVert_1 \lVert g \rVert_p$。仿照@prop:lsp-young-convolution的证明，对测度$|f(\varphi)| \, d\varphi / 2\pi$使用赫尔德不等式。
:::

::: exercise exr:fser-bv-proof {level=3}
设$f$在$[-\pi, \pi]$上有有界变差$W$，且满足$f(-\pi) = f(\pi)$，从而它的周期延拓是圆周上的函数，没有额外的跳跃。

1. 用循环求和分部公式$\sum_{k = 1}^{K} f_k (E_k - E_{k-1}) = \sum_{k = 1}^{K} (f_k - f_{k+1}) E_k$重复@prop:fser-bounded-variation的证明，其中$f_{K+1} = f_1$。推出$|\hat f(n)| \le W / (2\pi |n|)$。
2. 证明方波当$f(0) = f(\pm\pi) = 0$时，对每个奇数$n$都取等号。
3. 设$g$在$[-\pi, \pi]$上有有界变差$V$，对两端不加条件。将$g(\pi)$换成$g(-\pi)$，并由第1部分推出@eq:fser-bv。
:::

::: exercise exr:fser-odd-fourth {level=3}
1. 设$g$是@prop:fser-cosine-series中的函数。计算$\lVert g \rVert_2^2$，并利用帕塞瓦尔恒等式证明$\sum_{n \ge 1} 1/n^4 = \pi^4/90$。与@exr:hilb-basel-four比较。
2. 由此推出$\sum_{k \text{ odd}} 1/k^4 = \pi^4/96$。
3. 用帕塞瓦尔恒等式检验三角波的第2部分。
:::

::: exercise exr:fser-heat-ring {level=4 source=fourier1822}
设$f \in L^1(\mathbb{T})$，并对每个$t > 0$设$u(\theta, t) = \sum_{n \in \mathbb{Z}} \hat f(n) e^{-n^2 t} e^{i n \theta}$。

1. 证明：对每个$t_0 > 0$，该级数及其各阶导数的级数在$\theta$和$t$中都在$\mathbb{T} \times [t_0, \infty)$上一致收敛。推出：$u$是@eq:fser-heat的解。
2. 证明$|u(\theta, t) - \hat f(0)| \le 2 \lVert f \rVert_1 e^{-t} / (1 - e^{-t})$，因此温度趋于它的平均值。
3. 傅里叶的第一条级数是当$|y| < \frac{\pi}{2}$时$\cos y - \frac13 \cos 3y + \frac15 \cos 5y - \dots = \frac{\pi}{4}$。证明左边等于$\frac{\pi}{4}$乘以平移了$\frac{\pi}{2}$的方波级数，并求出它在$[-\pi, \pi]$上表示的函数。
:::

::: exercise exr:fser-riemann-lemma {level=4 source=riemann1867}
黎曼引理的这种形式使用分割，而不是用$L^1$中的近似。设$f$在$[-\pi, \pi]$和$n \ge 1$上黎曼可积。

1. 将$[-\pi, \pi]$分成$n$个长度为$2\pi/n$的区间$I_j$，设$m_j$和$M_j$分别是$f$在$I_j$上的下确界和上确界。证明$\int_{I_j} \cos n \theta \, d\theta = 0$，并推出
$$ \Big| \int_{-\pi}^{\pi} f(\theta) \cos n\theta \, d\theta \Big| \le \sum_{j = 1}^{n} (M_j - m_j) \frac{2\pi}{n} . $$
2. 推出$\int f(\theta) \cos n\theta \, d\theta \to 0$，对$\sin n\theta$也有同样的结论。
3. 为什么这个论证对$f(\theta) = |\theta|^{-1/2}$不成立？@thm:fser-riemann-lebesgue的证明如何涵盖这种情况？
:::
