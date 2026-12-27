---
title: 答案与解法
---

## 自我检测

::: answer chk:mct-escape
1. 每一个$x$仅在$[n, 2n]$中属于$\frac{x}{2} \le n \le x$，因此$f_n(x) = 0$适用于$n > x$和$\int \lim_n f_n = 0$。但$\int f_n = n \to \infty$。最小的信封是$\sup_n f_n = \mathbf{1}_{[1, \infty)}$，因为每一个$x \ge 1$都在$[n, 2n]$中属于$n = \lfloor x \rfloor$。
2. 不对。对每一个$n$，$\sup_{(0, 1]} |t_n - 0| = n$，它并不趋近于$0$。
3. $\int f_n = n^2 \cdot \frac1n = n \to \infty$，而$f_n \to 0$在每一点成立。质量在上升，就像尖峰那样，而且无界增长。
:::

::: answer chk:mct-monotone
1. 当且仅当$x < n^{-3}$时，$x^{-1/3} > n$。因此积分是$n \cdot n^{-3} + \int_{n^{-3}}^1 x^{-1/3} \, dx = n^{-2} + \frac32 (1 - n^{-2}) = \frac32 - \frac{1}{2n^2}$，极限是$\frac32 = \int_0^1 x^{-1/3} \, dx$。
2. 它给出$\psi_k \le \psi_{k + 1}$：最大$\psi_k$的每一项$\varphi_{n, k}$至多等于$\psi_{k + 1}$的对应项$\varphi_{n, k + 1}$。若无此条件，则$\psi_k$未必增加，且@thm:lint-simple-increasing不成立。
3. $\nu([\frac12, 3]) = \int_{[1/2, 3]} 2 \cdot \mathbf{1}_{[0, 1]} \, dm = 2 \cdot \frac12 = 1$，并且由@eq:mct-density得$\int x \, d\nu = \int_0^1 2x \, dx = 1$。
:::

::: answer chk:mct-fatou
1. $\liminf_n f_n = \min(\mathbf{1}_{[0, 1]}, 2 \cdot \mathbf{1}_{[0, 1/2]}) = \mathbf{1}_{[0, 1/2]}$，积分为$\frac12$。对每个$\int f_n = 1$。因此@eq:mct-fatou化为$\frac12 \le 1$。
2. $g_k = \inf_{n \ge k} f_n$是可测函数序列的下确界，而@thm:mfn-limits使其成为可测函数。$f_n$的极限不一定存在，但下确界始终存在。
3. 设$f_n = n^2 \mathbf{1}_{(0, 1/n)}$在$\mathbb{R}$上。当$x \le 0$时，对每个$f_n(x) = 0$；当$x > 0$时，一旦$\frac1n \le x$，$f_n(x) = 0$。其积分为$n$。
:::

::: answer chk:mct-dominated
1. 由于$2nx \le 1 + n^2 x^2$，这些函数至多为$\frac12$，在$[0, 1]$上具可积包络。对于$x > 0$，它们趋近于$0$。因此极限是$0$。验证：积分是$\frac{\ln(1 + n^2)}{2n} \to 0$。
2. 若$\int 2g = \infty$，不等式为$\infty \le \infty - \limsup_n \int |f_n - f|$，它没有任何信息，且$\infty - \infty$没有意义。
3. 是的：$m([0, 1]) = 1$，$|x^n| \le 1$，且对$x < 1$有$x^n \to 0$，因此几乎处处成立。$\int_0^1 x^n \, dx = \frac{1}{n + 1}$的极限是$0$。
:::

::: answer chk:mct-parameter
1. $\partial_t e^{tx} = x e^{tx}$，并且对$|t| < 1$，它在$[0, 1]$上有包络$e$。因此$F'(0) = \int_0^1 x \, dx = \frac12$。由公式$F(t) = \frac{e^t - 1}{t} = 1 + \frac{t}{2} + \frac{t^2}{6} + \cdots$，所以$F'(0) = \frac12$。
2. 对所有$t > 0$都成立的包络至少为$\sup_{t > 0} e^{-tx} |\sin x| = |\sin x|$，而它在$(0, \infty)$上不可积。
3. $F(t) = t$对$t \in [0, 1]$连续。在$t_0 = \frac12$处，映射$t \mapsto \mathbf{1}_{[0, t]}(x)$对每个$x \ne \frac12$连续，因此几乎处处成立；常数$1$是$[0, 1]$上的可积包络。因此定理适用。
:::

::: answer chk:mct-uniform-integrability
1. 对$M < 1$，$\tau(M) = \sup_A \mu(A) = \mu(X)$。对$M \ge 1$，$\{\mathbf{1}_A > M\} = \varnothing$，因此$\tau(M) = 0$。这个函数族是一致可积的。
2. 是的。$\int (n \mathbf{1}_{(0, 1/n^2)})^2 = n^2 \cdot \frac{1}{n^2} = 1$对每一个$n$成立，所以$\tau(M) \le \frac1M$由第二条事实得出。
3. 这里$m([0, \infty)) = \infty$，因此常数$2M$不是可积包络。事实上，对每个$n$，当$M \ge 1$时，$\varphi_M(w_n) = w_n$且$\int |\varphi_M(w_n) - 0| = 1$。
:::

::: answer chk:mct-series
1. 这里 $\int_0^1 \frac{x^k}{k^2} \, dx = \frac{1}{k^2 (k + 1)}$，且这些项的和是有限的。所以积分是 $\sum_{k \ge 1} \frac{(-1)^k}{k^2 (k + 1)}$。
2. 界$\frac{1}{N (N + 1)^N}$在$N = 8$时约为$2.9 \cdot 10^{-9}$，在$N = 9$时约为$1.1 \cdot 10^{-10}$。因此需要$N = 9$项。
3. $\sum_n \frac1n = \infty$。点$x > 0$只有对$n \le \frac1x$才属于$[0, \frac1n]$，而$0$属于所有这些集合。因此$\limsup_n A_n = \{0\}$，其测度为$0$。发散的和并不迫使$\limsup_n A_n$变大。
:::

::: answer chk:mct-link-p1
1. 用包络$|X|$应用控制收敛定理：$|X_n| \le |X|$，且对每个结果$X_n \to X$。
2. $\mathbb{E}[N] = 6$和$m = \frac72$，因此和的期望是$21$。骰子的投掷是相互独立的，且$N$是一个停止时间。
3. 存在$\{N \ge 2\} = \{X_2 = 1\}$。此事件与$X_2$不独立。
:::

## 练习题

::: solution exr:mct-hypotheses
1. 函数递增趋于$\mathbf{1}_{[0, \infty)}$，且$\int f_n = n \to \infty = \int f$。单调收敛定理适用。控制收敛定理不适用：最小包络是$\mathbf{1}_{[0, \infty)}$，它不可积。
2. 对$x < 1$有$x^n \to 0$，因此几乎处处$f = 0$，且$\int_0^1 x^n \, dx = \frac{1}{n + 1} \to 0$。常数$1$是$[0, 1]$上的可积包络，因此控制收敛定理适用。该序列递减，所以按原文表述单调收敛定理不适用，但@exr:mct-decreasing适用。
3. 对$x > 0$有$e^{-nx} \to 0$，因此几乎处处$f = 0$，且$\int_0^\infty e^{-nx} \, dx = \frac1n \to 0$。包络$e^{-x}$可积，因此控制收敛定理适用。序列同样是递减的。
:::

::: solution exr:mct-nxn
$\int_0^1 n x^n \, dx = \frac{n}{n + 1} \to 1$。对$x < 1$，$n x^n \to 0$，因此极限几乎处处为$0$。质量作为尖峰移到点$1$。对$1$附近的$x$，取$n = \lfloor \frac{1}{1 - x} \rfloor$，则对某个常数$c > 0$有$n x^n \ge \frac{c}{1 - x}$，因为$x^n \ge x^{1/(1-x)} \to e^{-1}$。因此对$1$附近的$\sup_n n x^n \ge \frac{c}{1 - x}$，且其积分发散。
:::

::: solution exr:mct-decreasing
由于$\int f_1 < \infty$，$f_1$几乎处处有限（@prop:lint-finite-ae）。在这个零测集之外，$g_n = f_1 - f_n$有定义，$0 \le g_1 \le g_2 \le \cdots$，且$g_n \to f_1 - f$。由@thm:mct-monotone得$\int (f_1 - f_n) \to \int (f_1 - f)$。所有这些积分都有限，且$\int (f_1 - f_n) = \int f_1 - \int f_n$由@thm:lint-additive得，对$f$也同样成立。从$\int f_1$中减去：$\int f_n \to \int f$。对$f_n = \mathbf{1}_{[n, \infty)}$，极限是$0$，但每个$\int f_n = \infty$。
:::

::: solution exr:mct-dct-example
设 $f_n(x) = (1 + \frac{x}{n})^{-n} \sin \frac{x}{n}$ 在 $[0, \infty)$ 上。对于 $n \ge 2$，$(1 + \frac{x}{n})^n \ge (1 + \frac{x}{2})^2$，因此 $|f_n(x)| \le (1 + \frac{x}{2})^{-2}$，其积分是 $2$。对每个 $x$，$\sin \frac{x}{n} \to 0$，且第一个因子不超过 $1$，所以 $f_n(x) \to 0$。由 @thm:mct-dominated 知极限为 $0$。
:::

::: solution exr:mct-gaussian-derivative
$\partial_t e^{-t x^2} = -x^2 e^{-t x^2}$，以及对于$t > \delta$，它具有包络线$x^2 e^{-\delta x^2}$，该包络线在$[0, \infty)$上可积。由@thm:mct-parameter-derivative在$(\delta, \infty)$上，对每一个$\delta > 0$，
$$ -\int_0^\infty x^2 e^{-t x^2} \, dx = F'(t) = -\frac{\sqrt \pi}{4} t^{-3/2} . $$
在$t = 1$，$\int_0^\infty x^2 e^{-x^2} \, dx = \frac{\sqrt \pi}{4} \approx 0.4431$。再次求导，利用包络$x^4 e^{-\delta x^2}$：$\int_0^\infty x^4 e^{-t x^2} \, dx = \frac{3 \sqrt \pi}{8} t^{-5/2}$，因此在$t = 1$处为$\frac{3 \sqrt \pi}{8} \approx 0.6647$。
:::

::: solution exr:mct-fatou-strict
在每一个$x$处，$f_n(x)$取值$1$，对无穷多个$n$成立，且永不小于该值。因此$\liminf_n f_n = 1$，其$1$为整数，而每一个$\int f_n = \frac32$。所以$1 < \frac32$。对于第二个问题，取$f_n = 1 + n^2 \mathbf{1}_{(0, 1/n)}$在$[0, 1]$上。则在每一点处$\liminf_n f_n = 1$，且$\int f_n = 1 + n \to \infty$。
:::

::: solution exr:mct-density-chain
对可测集$A$，在$f = h \mathbf{1}_A \ge 0$条件下@eq:mct-density在$\nu$上成立，得$\rho(A) = \int_A h \, d\nu = \int h \mathbf{1}_A g \, d\mu = \int_A hg \, d\mu$。因此$\rho = (hg) \cdot \mu$。在例子中，$\rho([0, \frac12]) = \int_0^{1/2} 2x \, dx = \frac14$。
:::

::: solution exr:mct-series-limit
在$\mathbb{N}$上取计数测度，函数就是序列，函数的积分就是各项之和（@prop:lint-counting）。函数$k \mapsto a_{n, k}$在每一点都趋于$k \mapsto a_k$，包络为$k \mapsto b_k$。由$\sum_k b_k < \infty$知包络可积。因此由@thm:mct-dominated得$\sum_k a_{n, k} \to \sum_k a_k$。

在这个例子中，令$a_{n, k} = \binom{n}{k} n^{-k}$（$k \le n$），并令$0$（$k > n$）。于是
$$ a_{n, k} = \frac{1}{k!} \cdot \frac{n}{n} \cdot \frac{n - 1}{n} \cdots \frac{n - k + 1}{n} , $$
所以有$0 \le a_{n, k} \le \frac{1}{k!}$和$a_{n, k} \to \frac{1}{k!}$。取$b_k = \frac{1}{k!}$，则和$\sum_k a_{n, k} = (1 + \frac1n)^n$趋于$\sum_k \frac{1}{k!} = e$。
:::

::: solution exr:mct-second-dream
在$(0, 1]$上，$x^x = e^{x \ln x} = \sum_{k \ge 0} \frac{(x \ln x)^k}{k!}$。与@prop:mct-sophomore的证明类似，$\int_0^1 \frac{|x \ln x|^k}{k!} \, dx = \frac{1}{(k + 1)^{k + 1}}$，且这些项的和有限。因为$(x \ln x)^k = (-1)^k |x \ln x|^k$，由@cor:mct-series-signed，
$$ \int_0^1 x^x \, dx = \sum_{k \ge 0} \frac{(-1)^k}{(k + 1)^{k + 1}} = \sum_{n \ge 1} \frac{(-1)^{n + 1}}{n^n} . $$
各项的绝对值递减趋于$0$，所以前$N$项之后的误差至多为下一项$(N + 1)^{-(N + 1)}$。取$N = 8$时，误差为$9^{-9} \approx 2.6 \cdot 10^{-9}$；取$N = 9$时，误差为$10^{-10}$。部分和在$N = 8$时为$0.7834305082$，在$N = 9$时为$0.7834305108$，所以$\int_0^1 x^x \, dx = 0.78343051$精确到八位数字。
:::

::: solution exr:mct-lean
Mathlib 对任意测度陈述该引理，取值为$[0, \infty]$中的测度之和。

```lean
import Mathlib.MeasureTheory.Measure.Basic
import Mathlib.MeasureTheory.OuterMeasure.BorelCantelli

open MeasureTheory Filter ENNReal

theorem borel_cantelli_one {α : Type*} [MeasurableSpace α] (μ : Measure α)
    (s : ℕ → Set α) (hs : ∑' i, μ (s i) ≠ ∞) :
    μ (limsup s atTop) = 0 :=
  measure_limsup_atTop_eq_zero hs
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: solution exr:mct-sinc-limit
1. 分部积分得
$$ \int_R^S h(x) \sin x \, dx = h(R) \cos R - h(S) \cos S + \int_R^S h'(x) \cos x \, dx . $$
由于$h' \le 0$，最后一个积分的绝对值最多为$\int_R^S |h'| = h(R) - h(S)$。因此整个表达式的绝对值最多为$h(R) + h(S) + h(R) - h(S) = 2 h(R)$。
2. 取$h(x) = \frac1x$，由第1部分得$\big| \int_R^S \frac{\sin x}{x} \, dx \big| \le \frac2R$，对$S > R$成立。于是$(0, R]$上的积分构成柯西族（$R \to \infty$时），且$I$存在，满足$\big| I - \int_0^R \frac{\sin x}{x} \, dx \big| \le \frac2R$。取$h(x) = \frac{e^{-tx}}{x}$，它单调递减且$h(R) \le \frac1R$，由第1部分得$\big| \int_R^S e^{-tx} \frac{\sin x}{x} \, dx \big| \le \frac2R$。令$S \to \infty$。@eq:mct-sinc-laplace的积分绝对收敛，所以$(0, S]$上的积分趋于$F(t)$，由此得上界。
3. 在$(0, R]$上，当$t \to 0$时，函数$e^{-tx} \frac{\sin x}{x}$趋于$\frac{\sin x}{x}$，包络$1$在有限测度集上成立。对任意序列$t_n \to 0$应用@cor:mct-bounded，积分收敛。因此，对每个$R$，
$$ \limsup_{t \to 0} |F(t) - I| \le \frac2R + 0 + \frac2R . $$
因此$F(t) \to I$。但$F(t) = \frac{\pi}{2} - \arctan t \to \frac{\pi}{2}$。所以$I = \frac{\pi}{2}$。
:::

::: solution exr:mct-vitali-converse
设$\varepsilon > 0$。选取$N$，使$\int |f_n - f| < \varepsilon$对$n > N$成立。有限个函数$f, f_1, \dots, f_N$都可积。由@thm:lint-absolute-continuity，存在$\delta > 0$，使$\int_A |g| < \varepsilon$在$\mu(A) < \delta$时成立，对这$N + 1$个函数$g$都是如此。积分$\int |f_n|$有公共界$C$，因为$\int |f_n| \le \int |f| + \int |f_n - f|$。由@prop:lint-markov，当$M > \frac{C}{\delta}$时$\mu(\{|f_n| > M\}) \le \frac{C}{M} < \delta$。于是对$n \le N$，有$\int_{\{|f_n| > M\}} |f_n| < \varepsilon$。对$n > N$，取$A = \{|f_n| > M\}$，则
$$ \int_A |f_n| \le \int_A |f_n - f| + \int_A |f| < \varepsilon + \varepsilon . $$
所以对所有$M > \frac{C}{\delta}$，有$\tau(M) \le 2\varepsilon$。
:::

::: solution exr:mct-ui-equivalent
设$\mathcal{F}$一致可积。第1部分是@sec:mct-uniform-integrability的第三条性质。对第2部分，选取$M$使$\tau(M) < \frac{\varepsilon}{2}$，并令$\delta = \frac{\varepsilon}{2M}$。若$\mu(A) < \delta$，则
$$ \int_A |f| \le \int_{A \cap \{|f| \le M\}} |f| + \int_{\{|f| > M\}} |f| \le M \mu(A) + \tau(M) < \varepsilon . $$
反之，设第1部分和第2部分成立，即对一切$f \in \mathcal{F}$有$\int |f| \le C$。给定$\varepsilon$，从第2部分取$\delta$。由@prop:lint-markov，对$M > \frac{C}{\delta}$和每个$f$有$\mu(\{|f| > M\}) \le \frac{C}{M} < \delta$。所以对所有$f$，有$\int_{\{|f| > M\}} |f| < \varepsilon$，从而$\tau(M) \le \varepsilon$。
:::

::: solution exr:mct-densities-converge
因为$(f - f_n)^+ \le f$，$f$可积，且$(f - f_n)^+ \to 0$几乎处处成立，由@thm:mct-dominated得$\int (f - f_n)^+ \to 0$。对实数$y$，$|y| = 2 y^+ - y$，所以$|f_n - f| = 2 (f - f_n)^+ - (f - f_n)$，从而
$$ \int |f_n - f| = 2 \int (f - f_n)^+ + \int f_n - \int f \to 0 + 0 . $$
这些尖峰的积分为$\int t_n = 1$，但极限$0$的积分为$0$，所以$\int f_n \to \int f$在那里不成立。条件$\int f_n \to \int f$正是阻止质量逃逸的条件。
:::

::: solution exr:mct-levi
设$G = \sum_k g_k$。由@prop:mct-series，$\int G = \sum_k \int g_k < \infty$。所以$G$可积，且由@prop:lint-finite-ae几乎处处有限。

对于第二部分，设$g_k = \frac1k \mathbf{1}_{[0, 1]}$。则$\int g_k = \frac1k \to 0$，但在$[0, 1]$的每一点都有$\sum_k g_k = \infty$。
:::
