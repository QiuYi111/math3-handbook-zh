---
title: 答案与解法
---

## 自我检测

::: answer chk:lsp-norms
1. $\lVert f \rVert_1 = \frac12$，$\lVert f \rVert_2 = (\frac13)^{1/2} \approx 0.577$和$\lVert f \rVert_\infty = 1$。
2. $7$，$5$和$4$。
3. 集合$\{|f| > 1\}$现在是一个点$\frac12$，即零测集。所以在几乎处处意义下，$1$仍然是满足$|f| \le M$的最小$M$。
:::

::: answer chk:lsp-holder
1. $\frac43$ 和 $5$。
2. $ab = 3$且$\frac{a^2}{2} + \frac{b^2}{2} = 5$，所以$3 \le 5$。取等号需要$b = a^{p - 1} = 3$。
3. 当$p < 3$时，$\int_0^1 x^{-p/3} \, dx < \infty$成立。该函数无界，所以不属于$L^\infty$。
:::

::: answer chk:lsp-complete
1. $h_{k+1} - h_k = 2^{-k} \mathbf{1}_{[0, 2^{-k}]}$，所以它的范数是$4^{-k}$。包络是$G = \sum_{j \ge 1} 2^{-j} \mathbf{1}_{[0, 2^{-j}]}$，它在$(2^{-m-1}, 2^{-m}]$上等于$1 - 2^{-m}$，且$\int G = \sum_j 4^{-j} = \frac13$。
2. 由闵可夫斯基不等式得$\lVert G_K \rVert_p \le \lVert h_1 \rVert_p + \sum_{j < K} \lVert h_{j+1} - h_j \rVert_p$，而和中的每一项至多为$2^{-j}$。
3. 可以，因为$\lVert f_m - f_n \rVert_\infty \le \sup |f_m - f_n|$。
:::

::: answer chk:lsp-dense
1. $\frac{1}{2n} \le 0.01$需要$n \ge 50$。
2. 区间$[0, 2]$和$[-h, 2 - h]$相差两段长度为$|h|$的部分，因此范数是$2|h|$。
3. 因为$a^+ - a^- = a$，差值是$t_1 + \sum_{j < k} (t_{j+1} - t_j) = t_k$。
:::

::: answer chk:lsp-modes
1. 几乎处处：成立，因为对$n > 1/x$有$f_n(x) = 0$，所以只有$x = 0$处不成立。依测度及在$L^1$中：成立，因为$\lVert f_n \rVert_1 = \frac1n$。在$L^\infty$中：不成立，因为$\lVert f_n \rVert_\infty = 1$。
2. 这个集合是$(0, \frac1n)$，测度为$\frac1n$。
3. 测度有限，$m(\mathbb{R}) = \infty$。这些凸起处处趋于$0$，但$m\{\mathbf{1}_{[n, n + 1]} > \frac12\} = 1$。
:::

::: answer chk:lsp-convolution
1. $f * g(x) = m([0, 1] \cap [x - 2, x])$在$[0, 1]$上从$0$上升到$1$，在$[1, 2]$上为$1$，并在$[2, 3]$上下降到$0$。当$p = \infty$时：$1 \le 1 \cdot 1$。当$p = 1$时：$\int f * g = 2 = 1 \cdot 2$，此时取等号。
2. 该值为$\int_{x - 1}^{x} \varphi_\varepsilon$，当$[-\varepsilon, \varepsilon] \subseteq [x - 1, x]$时它等于$1$，即对$\varepsilon \le x \le 1 - \varepsilon$成立。
3. 赫尔德不等式在每个$x$处把$\int |g(x - y)| \varphi_\varepsilon(y) \, dy$用$\lVert g \rVert_p \lVert \varphi_\varepsilon \rVert_q$来估计，所以没有漏掉任何一点。
:::

::: answer chk:lsp-hilbert
1. 这个常数是 $\int_0^1 x^2 \, dx = \frac13$。平方距离是 $\frac15 - \frac19 = \frac{4}{45}$，所以距离是 $\frac{2}{3 \sqrt 5} \approx 0.298$。
2. $\lVert x + y \rVert_\infty = \lVert x - y \rVert_\infty = 1$，所以左边是 $2$。右边是 $4$。
3. $g(x) = x$。最佳的$A$是$\lVert g \rVert_2 = \frac{1}{\sqrt 3}$，在$f = g$处达到。
:::

::: answer chk:lsp-compact
1. 它们有界，且对$|h| \le 1$以及它们每一个都有$\lVert \tau_h f - f \rVert_1 = 2|h|$。尾部不成立：当$k > R$时，全部质量$1$都位于$|x| > R$中。
2. 在$[0, 1 - h]$上，$\sin(2 \pi k (x + h)) = -\sin(2 \pi k x)$，所以差值在那里等于$-2 w_k$。其平方范数约为$4 \cdot \frac12 = 2$，所以范数约为$\sqrt 2$。
3. 是的。映射$t \mapsto \mathbf{1}_{[0, t]}$连续地映入$L^1$，因为$\lVert \mathbf{1}_{[0, s]} - \mathbf{1}_{[0, t]} \rVert_1 = |s - t|$。所以该集合是紧集$[0, 1]$的像，因而是紧的。
:::

::: answer chk:lsp-link-p1
1. $\frac12$，$\frac{1}{\sqrt 3} \approx 0.577$和$1$。
2. 在概率中成立，因为$\mathbb{P}(X_n > \varepsilon) \le \frac1n$；对$p < \infty$在$L^p$中也成立，因为$\lVert X_n \rVert_p = n^{-1/p}$。不在$L^\infty$中，也不总是几乎必然成立：把长度为$\frac1n$的区间首尾相接，铺满$[0, 1)$。由于$\sum \frac1n = \infty$，每个点都被无穷多次覆盖。
3. $\sigma = \frac12$，所以 $\lVert \overline{X}_n - \frac12 \rVert_2 = \frac{1}{2 \sqrt n}$。
:::

## 练习题

::: solution exr:lsp-indicator
对$p < \infty$，$\int |c \mathbf{1}_A|^p = |c|^p \mu(A)$，所以$\lVert c \mathbf{1}_A \rVert_p = |c| \mu(A)^{1/p}$。由于$\mu(A) > 0$，$\lVert c \mathbf{1}_A \rVert_\infty = |c|$。若$\mu(A) = \infty$，则$\mathbf{1}_A$只属于$L^\infty$。
:::

::: solution exr:lsp-conjugate
共轭指数是$3$、$2$和$\frac32$。由$\frac1p + \frac1q = 1$得$p + q = pq$，所以$(p - 1)(q - 1) = pq - p - q + 1 = 1$，且$q = 1 + \frac{1}{p - 1} = \frac{p}{p - 1}$。
:::

::: solution exr:lsp-inverse-sqrt
在$(0, 1)$上，$\int_0^1 x^{-ap} \, dx < \infty$当且仅当$ap < 1$。函数在$0$附近无界，因此不属于$L^\infty(0, 1)$。在$(1, \infty)$上，$\int_1^\infty x^{-ap} \, dx < \infty$当且仅当$ap > 1$，而$x^{-a} \le 1$给出$L^\infty$。在$(0, \infty)$上，若存在有限的$p$，则需满足$ap < 1$和$ap > 1$，但$p = \infty$在$0$附近失效。
:::

::: solution exr:lsp-decay
对$1 < s < \infty$，$\int_{\mathbb{R}} (1 + |x|)^{-s} \, dx = \frac{2}{s - 1}$；对$s = 1$，积分为$\infty$。该函数至多为$1$。这证明了第一个结论。现在$(1 + |x|)^{-1/p}$属于$L^r$，因为$\frac rp > 1$，但不属于$L^p$。而$x^{-1/r} \mathbf{1}_{(0, 1)}$属于$L^p$，因为$\frac pr < 1$，但不属于$L^r$。
:::

::: solution exr:lsp-ell-p
对$r < \infty$有$\sum_k k^{-r/p} < \infty$，因为$\frac rp > 1$；对$r = \infty$有$k^{-1/p} \le 1$。但$\sum_k (k^{-1/p})^p = \sum_k \frac1k = \infty$。
:::

::: solution exr:lsp-typewriter
函数$f_n$是长度为$2^{-k}$的一段的指示函数，且$2^k \le n + 1 < 2^{k+1}$。所以$\lVert f_n \rVert_p = 2^{-k/p} \to 0$且$m\{f_n > \varepsilon\} \le 2^{-k} \to 0$。但$\lVert f_n \rVert_\infty = 1$。把长度为$2^{-k}$的片段扫过时，第一个片段是$[0, 2^{-k}]$，这些指示函数在每个$x > 0$处趋于$0$。
:::

::: solution exr:lsp-three-holder
设 $\frac1s = \frac1q + \frac1r$，于是 $s > 1$，而 $s$ 是 $p$ 的共轭。由霍尔德不等式得 $\int |f g h| \le \lVert f \rVert_p \lVert g h \rVert_s$。指数 $\frac qs$ 与 $\frac rs$ 互为共轭，再次由霍尔德不等式得
$$ \int |g|^s |h|^s \le \Big( \int |g|^q \Big)^{s/q} \Big( \int |h|^r \Big)^{s/r} , $$
也就是说，$\lVert g h \rVert_s \le \lVert g \rVert_q \lVert h \rVert_r$。
:::

::: solution exr:lsp-limit-infinity
设 $M = \lVert f \rVert_\infty$，且设 $0 < t < M$。集合 $A = \{|f| > t\}$具有 $\mu(A) > 0$，且由马尔可夫不等式得 $\mu(A) \le t^{-r} \lVert f \rVert_r^r < \infty$。于是 $\lVert f \rVert_p \ge t \mu(A)^{1/p} \to t$，故 $\liminf_p \lVert f \rVert_p \ge M$。若 $M < \infty$ 且 $p > r$，则 $|f|^p \le M^{p - r} |f|^r$ 几乎处处成立，因此 $\lVert f \rVert_p \le M^{1 - r/p} \lVert f \rVert_r^{r/p} \to M$。
:::

::: solution exr:lsp-interpolation
写出 $|f|^p = |f|^{p \theta} |f|^{p (1 - \theta)}$，并对指数 $\frac{p_0}{p \theta}$ 和 $\frac{p_1}{p (1 - \theta)}$ 使用霍尔德不等式。因为 $\frac{p \theta}{p_0} + \frac{p (1 - \theta)}{p_1} = 1$，所以它们互为共轭。于是
$$ \int |f|^p \le \Big( \int |f|^{p_0} \Big)^{p \theta / p_0} \Big( \int |f|^{p_1} \Big)^{p (1 - \theta) / p_1} = \lVert f \rVert_{p_0}^{p \theta} \lVert f \rVert_{p_1}^{p (1 - \theta)} . $$
取 $p$ 次方根。
:::

::: solution exr:lsp-escape
对每个 $x$，当 $k > x$ 时有 $f_k(x) = 0$。但对每个 $k$ 和 $p$，有 $m\{f_k > \frac12\} = 1$ 和 $\lVert f_k \rVert_p = 1$。条件 $\mu(X) < \infty$ 不成立。
:::

::: solution exr:lsp-nearest-step
$V_n$ 是有限维的，因此是闭集。设 $P f$ 在 $I_j = (\frac{j - 1}{n}, \frac jn)$ 上由 $c_j = n \int_{I_j} f$ 定义。那么对每个 $j$，有 $\int (f - Pf) \mathbf{1}_{I_j} = 0$，因此 $f - Pf \in V_n^\perp$，且 @thm:lsp-projection 的第3部分适用。对于 $f(x) = x$，在每个 $I_j$ 上，误差 $f - Pf$ 等于 $x - c_j$，其中 $c_j$ 为中点，因此 $\int_{I_j} (x - c_j)^2 \, dx = \frac{1}{12 n^3}$。平方距离为 $\frac{1}{12 n^2}$，距离为 $\frac{1}{2 \sqrt 3 \, n}$。
:::

::: solution exr:lsp-mollify-error
设 $u = \mathbf{1}_{[0, 1]} * \varphi_\varepsilon$，于是 $u(x) = \int_{x - 1}^x \varphi_\varepsilon$，并设 $\Phi(x) = \int_{-\infty}^x \varphi_\varepsilon$。当 $x \le 1 - \varepsilon$ 时，有 $u(x) = \Phi(x)$，且在 $[\varepsilon, \infty)$ 上 $\Phi = 1$。所以在 $(-\infty, 1 - \varepsilon]$ 上，当 $x < 0$ 时误差为 $\Phi$，当 $x \ge 0$ 时误差为 $1 - \Phi$。由托内利定理，
$$ \int_{-\infty}^0 \Phi + \int_0^\infty (1 - \Phi) = \int y^- \varphi_\varepsilon(y) \, dy + \int y^+ \varphi_\varepsilon(y) \, dy = \int |y| \varphi_\varepsilon(y) \, dy = \varepsilon \int |y| \varphi(y) \, dy . $$
由于 $\varphi$ 是偶函数，有 $u(1 - x) = u(x)$，且在 $[\varepsilon, \infty)$ 上的误差相同。两部分 $(-\infty, 1 - \varepsilon]$ 和 $[\varepsilon, \infty)$ 覆盖 $\mathbb{R}$，并在 $[\varepsilon, 1 - \varepsilon]$ 上重叠；在重叠处有 $u = 1$，误差为 $0$。因此总误差为 $2 \varepsilon \int |y| \varphi(y) \, dy$。
:::

::: solution exr:lsp-compute
程序包 `examples/N6/lp` 求出下面两个比值。`Trials(p, 10, 10000, 1)` 用固定种子绘制向量，并返回最大的比值。

```go file=examples/N6/lp/lp.go region=ratios
q := Conjugate(p)
prod := make([]float64, len(a))
sum := make([]float64, len(a))
for i := range a {
    prod[i] = a[i] * b[i]
    sum[i] = a[i] + b[i]
}
h = Norm(prod, 1) / (Norm(a, p) * Norm(b, q))
m = Norm(sum, p) / (Norm(a, p) + Norm(b, p))
```

对于 $p = \frac32, 2, 3, 6$，最大的 $H$ 为 $0.979$、$0.989$、$0.984$ 和 $0.960$，最大的 $M$ 为 $0.981$、$0.974$、$0.987$ 和 $0.998$。这些值都小于 $1$，正如霍尔德不等式和闵可夫斯基不等式所述。$H$ 始终小于 $0.99$，而 $M$ 在 $p$ 很大时接近 $1$。当 $b_i = |a_i|^{p - 1} \operatorname{sign} a_i$ 时霍尔德不等式取等号，因为此时 $|b|^q = |a|^p$。当 $b = 2a$ 时闵可夫斯基不等式取等号。该程序包的测试对两者都做了检验。
:::

::: solution exr:lsp-lean
Mathlib 的 `eLpNorm` 取值为 $p \in [0, \infty]$，且证明三角不等式不需要可测性。

```lean
import Mathlib.MeasureTheory.Function.LpSeminorm.TriangleInequality

open MeasureTheory
open scoped ENNReal

theorem minkowski_eLpNorm {α : Type*} [MeasurableSpace α] (μ : Measure α) {p : ℝ≥0∞}
    (hp : 1 ≤ p) (f g : α → ℝ) :
    eLpNorm (f + g) p μ ≤ eLpNorm f p μ + eLpNorm g p μ :=
  eLpNorm_add_le hp
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: solution exr:lsp-dominated-measure
如果不是这样，那么存在$\delta > 0$以及一个子列满足$\lVert f_k - f \rVert_p \ge \delta$。它仍然在测度上收敛，因此由@prop:lsp-riesz-subsequence可知，再取一个子列几乎处处收敛到$f$。于是有$|f| \le g$几乎处处成立，且$|f_k - f|^p \le (2g)^p$，后者是可积的。由控制收敛定理可知$\lVert f_k - f \rVert_p \to 0$沿该子列成立，这与$\delta$的选择矛盾。
:::

::: solution exr:lsp-clarkson
1. 对 $(a + b, a - b)$ 应用 @prop:lsp-inclusions 的第2部分，得 $|a + b|^p + |a - b|^p \le \big( (a + b)^2 + (a - b)^2 \big)^{p/2} = 2^{p/2} (a^2 + b^2)^{p/2}$。由于 $t \mapsto t^{p/2}$ 是凸的，有 $\big( \frac{a^2 + b^2}{2} \big)^{p/2} \le \frac{|a|^p + |b|^p}{2}$。两者合起来给出界 $2^{p/2} \cdot 2^{p/2 - 1} = 2^{p - 1}$。
2. 令 $a = f(x)$，$b = g(x)$，然后除以 $2^p$ 并积分。
3. 由第2部分可知，$\lVert \frac{f + g}{2} \rVert_p^p \le 1 - \lVert \frac{f - g}{2} \rVert_p^p \le 1 - (\delta / 2)^p$。
:::

::: solution exr:lsp-riesz-dual
1. 由 @prop:lsp-inclusions（取 $\mu[0, 1] = 1$）得 $\lVert f \rVert_p \le \lVert f \rVert_2$。所以 $\Lambda$ 在 $L^2$ 上有界，且 @prop:lsp-l2-functional 对 $f \in L^2$ 给出 $g \in L^2$，其中 $\Lambda f = \int f g$。
2. 设 $g_N = g \mathbf{1}_{\{|g| \le N\}}$。测试函数 $f$ 有界，因此属于 $L^2$，且 $f g = |g_N|^q$。由于 $(q - 1) p = q$，
$$ \int |g_N|^q = \Lambda f \le C \lVert f \rVert_p = C \Big( \int |g_N|^q \Big)^{1/p} . $$
所以 $\lVert g_N \rVert_q \le C$，且单调收敛定理给出 $\lVert g \rVert_q \le C$。
3. 对于 $f \in L^p$，截断 $f \mathbf{1}_{\{|f| \le N\}}$ 属于 $L^2$，并由控制收敛定理在 $L^p$ 中趋于 $f$。当 $f$ 变为 $f'$ 时，$\Lambda f$ 和 $\int f g$ 的变化都不超过 $C \lVert f - f' \rVert_p$，其中后者由霍尔德不等式得到。所以公式可以取极限。
:::

::: solution exr:lsp-kr-converse
设$\delta > 0$，且以$f_1, \dots, f_N$为中心、半径为$\delta$的球覆盖$\mathcal{F}$。每个$f \in \mathcal{F}$都有一个$i$，其具有$\lVert f - f_i \rVert_p < \delta$。

1. $\lVert f \rVert_p < \max_i \lVert f_i \rVert_p + \delta$.
2. 由@prop:lsp-translation可知，对所有$i$和$|h| < \eta$，存在$\eta > 0$，其满足$\lVert \tau_h f_i - f_i \rVert_p < \delta$。由于$\tau_h$保持范数，故$\lVert \tau_h f - f \rVert_p \le \lVert \tau_h (f - f_i) \rVert_p + \lVert \tau_h f_i - f_i \rVert_p + \lVert f_i - f \rVert_p < 3 \delta$。
3. 对每个 $i$，当 $R \to \infty$ 时，在 $|f_i|^p$ 的界下 $|f_i|^p \mathbf{1}_{\{|x| > R\}} \to 0$。所以由控制收敛定理得 $R$，其中 $\lVert f_i \mathbf{1}_{\{|x| > R\}} \rVert_p < \delta$，对所有 $i$ 成立。于是 $\lVert f \mathbf{1}_{\{|x| > R\}} \rVert_p < 2 \delta$。
:::
