---
title: 练习
---

::: exercise exr:ltwo-energy-wave {level=1}
设 $f(\theta) = \cos \theta + 2 \sin 3\theta$。求 $f$的系数，并证明 $\lVert f \rVert_2^2 = \frac52$。通过直接积分 $f^2$验证其值。
:::

::: exercise exr:ltwo-abs-sine {level=1}
$|\sin \theta|$的系数为$\frac{2}{\pi(1 - n^2)}$，当$n$为偶数时，为$0$，当$n$为奇数时（@exr:fser-abs-sine）。利用帕塞瓦尔恒等式可得$\sum_{m \ge 1} \frac{1}{(4m^2 - 1)^2} = \frac{\pi^2 - 8}{16}$。
:::

::: exercise exr:ltwo-sobolev-sine {level=1}
证明 $\lVert \sin \rVert_{H^1} = 1$ 与 @def:ltwo-sobolev，再与 @eq:ltwo-sobolev-norm。
:::

::: exercise exr:ltwo-lean {level=2 lean=true}
在 Mathlib 中，`tsum_sq_fourierCoeff`是`f : Lp ℂ 2 haarAddCircle`在`AddCircle T`上的帕塞瓦尔恒等式。为$T = 2\pi$在 Lean 中陈述该恒等式，并通过应用该引理加以证明。说明为何不出现因子$\frac{1}{2\pi}$。
:::

::: exercise exr:ltwo-polarized {level=2}
设 $f, g \in L^2(\mathbb{T})$。

1. 由$4 \langle f, g \rangle = \sum_{k=0}^{3} i^{k} \lVert i^k f + g \rVert_2^2$中的极化恒等式，从@eq:ltwo-parseval推导出@eq:ltwo-polarized。
2. 证明$\widehat{f g}(n) = \sum_m \hat f(m) \hat g(n - m)$，其中级数绝对收敛。
:::

::: exercise exr:ltwo-dirac-lebesgue {level=2}
设$\mu$是定义在$\mathbb{T}$上的有限正测度。证明$\frac{1}{2N+1} \sum_{|n| \le N} |\hat\mu(n)|^2 \to \sum_{a} \mu(\{a\})^2$。将左边写成$\iint D_N(\theta - \varphi) \, d\mu(\theta) \, d\mu(\varphi) / (2N + 1)$，并使用控制收敛定理。推得系数趋于$0$的测度无原子。
:::

::: exercise exr:ltwo-sawtooth-sobolev {level=2}
设$f(\theta) = \theta$在$(-\pi, \pi)$上，以周期$2\pi$延拓。证明$f \in H^s(\mathbb{T})$当且仅当$s < \frac12$，并以两种方法计算$\lVert f \rVert_2^2$。
:::

::: exercise exr:ltwo-poisson-positive {level=2}
设$0 \le r < 1$。证明$c_n = r^{|n|}$是正定序列，其测度为$P_r(\theta) \, d\theta / 2\pi$，并对照@thm:ltwo-herglotz和$\mu(\mathbb{T}) = c_0$验证。
:::

::: exercise exr:ltwo-wiener-inverse {level=2}
设 $f(\theta) = 2 + \cos \theta$ 和 $q = 2 - \sqrt 3$。

1. 把$2 + \cos \theta = \frac{1}{2q} (1 + q e^{i\theta})(1 + q e^{-i\theta})$因式分解，并把$1/f$展开成两个几何级数。证明$\widehat{1/f}(n) = \frac{1}{\sqrt 3} (\sqrt 3 - 2)^{|n|}$。
2. 证明$\sum_n |\widehat{1/f}(n)| = 1$，并通过在$\pi$处计算$1/f$的值来解释这个结果。
:::

::: exercise exr:ltwo-algebra {level=2}
1. 由@exr:ltwo-polarized的第2部分，推出第3.5节中积的系数的卷积公式和范数不等式。
2. 设 $f = \sum_{k \ge 1} k^{-2} e_{2^k}$。证明 $\sum_n |\hat f(n)| < \infty$ 但 $f \notin H^s(\mathbb{T})$ 对每一个 $s > 0$ 成立。
:::

::: exercise exr:ltwo-bernoulli-parseval {level=2}
对@prop:ltwo-bernoulli中的$g_k$应用帕塞瓦尔恒等式，证明$\int_0^1 B_k(x)^2 \, dx = \frac{2 (k!)^2 \zeta(2k)}{(2\pi)^{2k}}$。用直接积分验证$k = 1$和$k = 2$。
:::

::: exercise exr:ltwo-basel-compute {level=2 compute=true}
对$N = 10, 100, 1000$和$10^6$运行`examples/N8/parseval`中的`BaselTail`，检查$N (\frac{\pi^2}{6} - \sum_{n \le N} n^{-2})$是否接近$1 - \frac{1}{2N}$。用裂项相消证明第3.7节的界$\frac{1}{N+1}$和$\frac{1}{N}$，并解释为什么在$N = 10^6$时，浮点求和不先加小项就会丢失有效数字。
:::

::: exercise exr:ltwo-abel-proof {level=3}
用阿贝尔平均给出@thm:ltwo-parseval-fejer的第二个证明。利用@cor:fejr-dirichlet-problem的第2部分证明$\lVert A_r f - f \rVert_2 \to 0$，计算$\lVert A_r f \rVert_2^2 = \sum r^{2|n|} |\hat f(n)|^2$，并令$r \to 1$，由单调收敛定理得出结论。
:::

::: exercise exr:ltwo-sobolev-holder {level=3}
设$\frac12 < s < \frac32$和$f \in H^s(\mathbb{T})$。证明$f$是$s - \frac12$阶霍尔德函数。利用$|e^{inh} - 1| \le \min(|n| h, 2)$，在$|n| = 1/h$处把级数分成两段，并对每一段应用柯西-施瓦茨不等式。
:::

::: exercise exr:ltwo-zygmund {level=3}
设$f$在$[-\pi, \pi]$上有界变差，且是某个阶$\alpha > 0$的霍尔德函数。证明$\sum |\hat f(n)| < \infty$。在@thm:ltwo-bernstein的证明中，用$\sup |g_h|$乘$\frac{1}{2\pi} \int |g_h|$来控制$\lVert g_h \rVert_2^2$，并证明$\int_{-\pi}^{\pi} |g_h| \le 2h$乘以$f$的变差。
:::

::: exercise exr:ltwo-herglotz-abel {level=3}
设$c$是正定的，且$0 \le r < 1$。证明
$$ q_r(\theta) = \sum_{n \in \mathbb{Z}} r^{|n|} c_n e^{in\theta} = (1 - r^2) \sum_{j, k \ge 0} c_{j-k} \, r^{j+k} e^{i(j-k)\theta} \ge 0 , $$
用 $q_r$代替 $p_N$，以给出 @thm:ltwo-herglotz的第二个证明。
:::

::: exercise exr:ltwo-bernstein-modulus {level=4}
@thm:ltwo-bernstein的证明可以用连续模$\omega_f$（@def:mcont-modulus）代替霍尔德界。证明$\sum_{j \ge 0} 2^{j/2} \omega_f(2^{-j}) < \infty$蕴含$\sum |\hat f(n)| < \infty$。推出@thm:ltwo-bernstein，并证明对于小的$\delta$，$\omega_f(\delta) \le \delta^{1/2} |\log \delta|^{-2}$也足够。
:::

::: exercise exr:ltwo-herglotz-harmonic {level=4 source=herglotz1911}
赫尔格洛茨针对幂级数给出了他的定理。设$F$在单位圆盘上全纯，且$\operatorname{Re} F > 0$。

1. 设$c_0 = \operatorname{Re} F(0)$、$c_n = F^{(n)}(0) / (2 \cdot n!)$，且对$n \ge 1$有$c_{-n} = \overline{c_n}$。证明$r^{|n|} c_n$是$\theta \mapsto \operatorname{Re} F(r e^{i\theta})$的系数，并推出$c$是正定的。
2. 推出：对有限正测度$\mu$，有$F(z) = i \operatorname{Im} F(0) + \int_{\mathbb{T}} \frac{e^{i\theta} + z}{e^{i\theta} - z} \, d\mu(\theta)$。
3. 推出：圆盘上的正调和函数是某个正测度的泊松积分。
:::
