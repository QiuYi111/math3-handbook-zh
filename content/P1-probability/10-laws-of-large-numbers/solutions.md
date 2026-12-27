---
title: 答案与解法
---

## 自我检测

::: answer chk:lln-modes
1. 是的，趋近于 0。对于每一个 $\varepsilon > 0$，$|X_n| \le \frac1n < \varepsilon$对所有 $n > \frac1\varepsilon$成立，因此 $\mathbb{P}(|X_n| > \varepsilon) = 0$对这些 $n$成立。
2. $|X_n(\omega) - X(\omega)| = \frac1n \to 0$ 在每个结果 $\omega$ 处成立，因此收敛是必然的，且几乎必然成立。
3. 包含$0.6$的部分是$[\frac12, 1]$（第2个）、$[\frac12, \frac34]$（第5个）和$[\frac12, \frac58]$（第11个）。所以$X_n(0.6) = 1$属于$n = 2, 5, 11$。
:::

::: answer chk:lln-weak-law
1. 这个上界是$\frac{16}{n \cdot 1^2} \le 0.01$，所以$n \ge 1600$。
2. 泊松：是的，因为方差是有限的。柯西：不是，因为没有均值。$n$ 柯西变量的均值仍然服从柯西分布，因此不会收敛。
3. 这些结果相互独立，因此在出现8次红色之后，黑色的概率依然相同。大数定律不会弥补一段连续的结果：它只是将这段结果分散到后续众多的轮次中（@pit:lln-no-compensation）。
:::

::: answer chk:lln-exponential-bounds
1. 最多450个头表示$\overline{X}_n - \frac12 \le -0.05$。@thm:hoeffding的下尾给出$e^{-2 \cdot 1000 \cdot 0.05^2} = e^{-5} \approx 0.0067$。
2. 步骤$\mathbb{P}(X \ge a) = \mathbb{P}(e^{tX} \ge e^{ta})$需要一个递增函数$x \mapsto e^{tx}$，所以$t \ge 0$。对于$t < 0$，函数是递减的，同样的论证给出$\mathbb{P}(X \le a) \le e^{-ta} \, \mathbb{E}[e^{tX}]$，即下尾的界。
3. 我们需要$2e^{-2n \cdot 10^{-6}} \le 10^{-6}$，所以$n \ge \frac{\ln(2 \cdot 10^6)}{2 \cdot 10^{-6}} \approx 7.25 \cdot 10^6$。
:::

::: answer chk:lln-strong-law
1. $K = \mathbb{E}[(U - \frac12)^4] = \int_{-1/2}^{1/2} y^4 \, dy = \frac{1}{80}$.
2. 在每一种情况下，因子$Y_2$（或$Y_3$）的指数与其他因子的指数无关。由独立性可知，期望值为$\mathbb{E}[Y_1^3] \, \mathbb{E}[Y_2] = 0$，且为$\mathbb{E}[Y_1^2] \, \mathbb{E}[Y_2] \, \mathbb{E}[Y_3] = 0$。
3. 变量$X_i^2$是独立同分布的，具有均值$\mathbb{E}[X_1^2] = 2$，且$\mathbb{E}[X_1^8] = 8!$有限，因此@thm:strong-law-fourth-moment适用。极限为2。
:::

::: answer chk:lln-monte-carlo
1. 积分是$\mathbb{E}[\sqrt{1 - U^2}]$，在$U$上关于$[0, 1]$均匀分布，且等于$\frac\pi4$。数值位于$[0, 1]$内，因此误差棒为$\sqrt{\ln 40 / (2 \cdot 10^4)} \approx 0.0136$。
2. $4 \cdot \mathbf{1}$的值位于$[0, 4]$之中，所以我们需要$4\sqrt{\ln 40 / (2n)} \le 0.001$，即$n \ge \frac{16 \ln 40}{2 \cdot 10^{-6}} \approx 2.95 \cdot 10^7$。
3. 霍夫丁界仅依赖于$n$、取值范围以及风险。点不必填满整个空间。网格规则需要一个填满空间的网格，而在维度$d$中使用$n$个点时，间距仅为$n^{-1/d}$。
:::

::: answer chk:lln-bernstein
1. $B_n f(x) = \mathbb{E}[(\frac{S_n}{n})^2] = \operatorname{Var}(\frac{S_n}{n}) + x^2 = x^2 + \frac{x(1 - x)}{n}$.
2. $B_n f(x)$是变量$f(\frac{S_n}{n}) \ge 0$的平均值，且非负变量的平均值至少为0。
3. $B_n f(\frac12) - f(\frac12) = \mathbb{E}[|\frac{S_n}{n} - \frac12|]$，其中$S_n$是参数为$n$和$\frac12$的二项分布变量。用$\varphi(y) = y^2$的詹森不等式得$\mathbb{E}[|Y|]^2 \le \mathbb{E}[Y^2] = \frac{1}{4n}$。
:::

## 练习题

::: solution exr:lln-sample-size
1. 一枚骰子的方差是$\frac{35}{12}$。我们需要$\frac{35/12}{n \cdot 0.01} \le 0.05$，因此$n \ge 5833.3$，所以$n = 5834$次投掷就足够了。
2. 方差是 $p(1 - p) \le \frac14$。我们需要 $\frac{1/4}{n \cdot 10^{-4}} \le 0.1$，所以 $n \ge 25000$。
3. 我们需要$\frac{4}{n \cdot 0.25} \le 0.01$，所以$n \ge 1600$。
:::

::: solution exr:lln-weak-law-examples
1. 是的：方差是3，且$\overline{X}_n \to 3$。
2. 是的：方差是 $\frac14$，且 $\overline{X}_n \to \frac12$。
3. 是的：方差是 $\frac23$，且 $\overline{X}_n \to 0$。
4. 不对。柯西定律没有均值，且$\overline{X}_n$不收敛。
5. 均值是 $\int_1^\infty \frac32 x^{-3/2} \, dx = 3$ 和 $\int_1^\infty \frac32 x^{-1/2} \, dx = \infty$。@thm:weak-law 不适用，但 Khinchin 的弱定律 @exr:lln-truncation 成立，且在概率中 $\overline{X}_n \to 3$ 成立。强定律（@thm:strong-law）给出几乎必然收敛。
:::

::: solution exr:lln-modes-examples
1. $|X_n| \le \frac1n$，所以$X_n \to 0$肯定，且在三种模式中皆然。
2. 对于$U < 1$、$U^n \to 0$和$\mathbb{P}(U < 1) = 1$。因此$X_n \to 0$几乎必然成立，且在概率意义下及分布意义下成立。
3. 对于$U > 0$，$X_n = 0$一旦$\frac1n < U$。因此$X_n \to 0$几乎必然成立，并在另外两种情形下也成立。但$\mathbb{E}[X_n] = n \cdot \frac1n = 1$对每个$n$成立，且极限的期望为0。概率收敛不蕴含期望值。
4. $X_n$ 等于 $U$ 当 $n$ 为偶数，等于 $-U$ 当 $n$ 为奇数。这些情况具有不同的规律，在 $[0, 1]$ 和 $[-1, 0]$ 上是均匀的，因此分布函数不收敛，且 $X_n$ 在三种模式下均不收敛。
:::

::: solution exr:lln-chernoff-binomial
1. 对于$t \ge 0$，@thm:chernoff-bound给出$\mathbb{P}(S_n \ge an) \le e^{-tan} (1 - p + pe^t)^n = e^{-n g(t)}$，其中包含$g(t) = ta - \ln(1 - p + pe^t)$。然后$g'(t) = 0$当$\frac{pe^t}{1 - p + pe^t} = a$时，即为$e^t = \frac{a(1 - p)}{p(1 - a)}$，其值大于1，因为$a > p$。将此值代入$g$：$1 - p + pe^t = \frac{1 - p}{1 - a}$，并得到$g(t) = a \ln \frac{a(1 - p)}{p(1 - a)} - \ln\frac{1 - p}{1 - a} = D(a \| p)$。
2. $D(p \| p) = 0$ 关于 $a$，$\frac{\partial D}{\partial a} = \ln\frac ap - \ln\frac{1 - a}{1 - p}$（在 $a = p$ 处为 0），以及 $\frac{\partial^2 D}{\partial a^2} = \frac{1}{a(1 - a)} \ge 4$ 的函数。在 $a$ 处围绕 $p$ 的泰勒定理展开，得到 $D(a \| p) \ge \frac12 \cdot 4 (a - p)^2 = 2(a - p)^2 > 0$。因此，Chernoff 的界限至少与 Hoeffding 的界限一样好 $e^{-2n(a - p)^2}$。
3. $D(0.2 \| 0.1) = 0.2 \ln 2 + 0.8 \ln\frac89 \approx 0.0444$，且上界为$e^{-4.44} \approx 0.012$。切比雪夫给出$\frac{100 \cdot 0.09}{10^2} = 0.09$。精确值为$0.0020$。切尔诺夫的界限大了6倍，切比雪夫的界限大了45倍。
:::

::: solution exr:lln-chernoff-poisson
1. 对于$t \ge 0$，$\mathbb{P}(X \ge a) \le e^{-ta + \lambda(e^t - 1)}$。指数项在$e^t = \frac a\lambda > 1$处取最小值$-a \ln\frac a\lambda + a - \lambda$。所以$\mathbb{P}(X \ge a) \le e^{-\lambda} e^a \left(\frac\lambda a\right)^a = e^{-\lambda} \left(\frac{e\lambda}{a}\right)^a$。
2. $e^{-2} (e/3)^6 \approx 0.075$。精确值为$0.0166$，用马尔可夫不等式得到$\frac26 \approx 0.33$。
:::

::: solution exr:lln-chernoff-normal
1. 对$t \ge 0$，有$\mathbb{P}(Z \ge a) \le e^{-ta + t^2/2}$，取$t = a$可得$e^{-a^2/2}$。
2. $e^{-4.5} \approx 0.0111$约为真值$0.00135$的8倍。切比雪夫不等式给出$\mathbb{P}(|Z| \ge 3) \le \frac19 \approx 0.111$，而真值为$0.0027$。
3. $\overline{Z}_n$的矩生成函数为$e^{t^2/(2n)}$，由@thm:mgf-sum-independent得$\mathbb{P}(\overline{Z}_n \ge \varepsilon) \le e^{-t\varepsilon + t^2/(2n)}$，而$t = n\varepsilon$给出$e^{-n\varepsilon^2/2}$。
:::

::: solution exr:lln-typewriter
1. 第 $k$ 代包含长度为 $2^{-k}$ 的 $2^k$ 个部分，它们的编号为 $n = 2^k - 1, \ldots, 2^{k+1} - 2$，即 $n + 1 = 2^k + j$ 与 $0 \le j < 2^k$。这一代的第 $j$ 部分是 $[\frac{j}{2^k}, \frac{j+1}{2^k}]$。因此 $\mathbb{P}(X_n \ne 0) = 2^{-k}$，且当 $n \to \infty$ 时 $k \to \infty$。对于每个 $\varepsilon > 0$，$\mathbb{P}(|X_n| > \varepsilon) \le 2^{-k} \to 0$。
2. 第 $k$ 代的各部分覆盖 $[0, 1]$，因此 $\omega$ 属于其中某一部分，于是 $X_n(\omega) = 1$，其编号为 $n$。对于 $k \ge 2$，第 $k$ 代的某个部分不包含 $\omega$，因此对该代的某个编号 $n$，有 $X_n(\omega) = 0$。所以该序列无限次取值 0 和 1，不收敛。
3. 取 $n_k = 2^k - 1$，即每一代的第一个部分 $[0, 2^{-k}]$。对于 $\omega > 0$，一旦 $2^{-k} < \omega$，就有 $X_{n_k}(\omega) = 0$。因此 $X_{n_k} \to 0$ 在 $\{0\}$ 之外，这是一个概率为 0 的事件。
:::

::: solution exr:lln-subsequence
对于每个 $k$，当 $n \to \infty$ 时 $\mathbb{P}(|X_n - X| > 2^{-k}) \to 0$，因此可以选取 $n_k > n_{k-1}$，使得 $\mathbb{P}(|X_{n_k} - X| > 2^{-k}) \le 2^{-k}$。设 $A_k$ 为这一事件。则 $\sum_k \mathbb{P}(A_k) \le 1 < \infty$，由 @thm:borel-cantelli-first 可知，几乎必然地仅有有限个 $A_k$ 发生。在“无限多个 $A_k$”这一事件之外，对所有充分大的 $k$ 有 $|X_{n_k} - X| \le 2^{-k}$，所以 $X_{n_k} \to X$。
:::

::: solution exr:lln-constant-limit
常数 $c$ 的分布函数为：当 $x < c$ 时 $F(x) = 0$，当 $x \ge c$ 时 $F(x) = 1$；每个 $x \ne c$ 都是连续点。设 $\varepsilon > 0$。则
$$ \mathbb{P}(|X_n - c| > \varepsilon) \le F_n(c - \varepsilon) + 1 - F_n(c + \varepsilon) . $$
当 $n \to \infty$ 时，$F_n(c - \varepsilon) \to 0$，$F_n(c + \varepsilon) \to 1$。所以右边趋于 0。
:::

::: solution exr:lln-uncorrelated
1. $\operatorname{Var}(S_n) = \sum_i \operatorname{Var}(X_i) + \sum_{i \ne j} \operatorname{Cov}(X_i, X_j) \le n\sigma^2$。则切比雪夫不等式给出 $\mathbb{P}(|\overline{X}_n - \mu| \ge \varepsilon) \le \frac{\sigma^2}{n\varepsilon^2} \to 0$，如同 @thm:weak-law 的证明中那样。
2. 每个 $X_n$ 以概率 $\frac12$ 取 $\pm 1$，所以 $\mathbb{E}[X_n] = 0$ 且 $\operatorname{Var}(X_n) = 1$。两个不同项的乘积是若干个 $Y$ 的乘积，其中某些 $Y_i$ 恰好出现一次：例如 $Y_1 \cdot Y_1 Y_2 = Y_2$。其期望为 0，所以这些项两两不相关。它们并不独立：在每个结果下 $X_1 X_2 X_3 = Y_1^2 Y_2^2 = 1$，而对独立项有 $\mathbb{E}[X_1 X_2 X_3] = \mathbb{E}[X_1] \, \mathbb{E}[X_2] \, \mathbb{E}[X_3] = 0$。由第 1 部分，$\overline{X}_n \to 0$ 依概率成立。
3. $\operatorname{Var}(S_n) \le n\sigma^2 + 2n \sum_{k \ge 1} c^k = n\left(\sigma^2 + \frac{2c}{1 - c}\right)$，所以第 1 部分的界以更大的常数成立。
:::

::: solution exr:lln-hoeffding-poll
1. 切比雪夫：$\frac{1/4}{n \cdot 0.0004} \le 0.01$给出$n \ge 62500$。霍夫丁：$2e^{-2n \cdot 0.0004} \le 0.01$给出$n \ge \frac{\ln 200}{0.0008} \approx 6623$。
2. 半宽是 $\sqrt{\ln 40 / 5000} \approx 0.027$，因此区间是 $[0.493, 0.547]$。它包含低于 $\frac12$ 的值，所以在这种风险下，调查不能说明大多数人支持该计划。
3. 联合界限给出 $20 \cdot 0.05 = 1$，这毫无意义。如果选民调查相互独立，那么所有20个区间都包含其 $p$ 的概率至少为 $0.95^{20} \approx 0.36$，因此某个区间未包含的概率最高为 $0.64$。要使全年安全，风险控制在 $0.05$ 内，每个调查需承担风险 $0.0025$。
:::

::: solution exr:lln-hoeffding-sum
1. 这里 $\sum (b_i - a_i)^2 = 100$，两个尾部加起来得到 $\mathbb{P}(|S| \ge s) \le 2e^{-2s^2/100}$。对于 $s = 10$，它是 $2e^{-2} \approx 0.27$，对于 $s = 20$，它是 $2e^{-8} \approx 0.00067$。
2. $\operatorname{Var}(S) = \frac{100}{12} \approx 8.33$。切比雪夫不等式给出$\frac{8.33}{100} \approx 0.083$（当$s = 10$时）和$\frac{8.33}{400} \approx 0.021$（当$s = 20$时）。
3. 在 10 元时切比雪夫不等式更好，在 20 元时霍夫丁不等式更好。霍夫丁不等式只用到每个误差的取值范围；长度为 1 的取值范围允许方差最大为 $\frac14$，是真实方差的 3 倍。切比雪夫不等式用真实方差，但其界只按 $\frac{1}{s^2}$ 的速度下降。在尾部远处，指数衰减胜出。
:::

::: solution exr:lln-monte-carlo-ball
1. 程序包的函数 `BallVolume` 完成这一计算，测试 `TestBallVolume` 用种子 $(2026, 10)$ 运行它。当 $n = 10^4$ 时它给出 $3.174 \pm 13.9$，当 $n = 10^5$ 时给出 $2.734 \pm 4.40$，当 $n = 10^6$ 时给出 $2.557 \pm 1.39$。真实体积为 $2.550$。
2. 霍夫丁界只用到值的范围 $[0, 1024]$。大多数值为 0，方差 $1024^2 \hat p(1 - \hat p)$ 比范围的平方小约 400 倍。第 11 章的界限用到方差，测试输出 $1.12$、$0.33$ 和 $0.10$。霍夫丁不等式的界限对每个 $n$ 都成立，而第 11 章的界限只在极限时成立。
3. 测试 `TestPiCoverageSmall` 用种子 $(2026, 11)$ 做此检验：1000 个区间中有 998 个包含 $\pi$。保证值是平均 900 个，且该界不紧。
:::

::: solution exr:lln-lean-strong-law
Mathlib 中的定理有相同的条件，用记号 `X i ⟂ᵢ[μ] X j` 表示 `IndepFun (X i) (X j) μ`。所以证明只有一行：

```lean
open MeasureTheory ProbabilityTheory Filter Topology Finset

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : ℕ → Ω → ℝ) (hint : Integrable (X 0) P)
    (hindep : Pairwise fun i j => IndepFun (X i) (X j) P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    ∀ᵐ ω ∂P, Tendsto (fun n : ℕ => (∑ i ∈ range n, X i ω) / n) atTop (𝓝 P[X 0]) :=
  strong_law_ae_real X hint hindep hident
```

定理 `MeasureTheory.tendstoInMeasure_of_tendsto_ae` 指出：在有限测度下，若每个函数都几乎处处强可测，则几乎处处收敛蕴含依测度收敛。这就是 @prop:as-implies-probability，它把强大数定律转化为弱大数定律。Mathlib 只需要两两独立。Etemadi 的证明给出了这一更强的形式 [@etemadi1981]。
:::

::: hint exr:lln-strong-law-details
1. 展开 $T_n^4$。只有形如 $Y_i^4$ 和 $Y_i^2 Y_j^2$（其中 $i \ne j$）的项有非零均值，如同 @thm:strong-law-fourth-moment 的证明中那样，它们的个数分别为 $n$ 和 $3n(n - 1)$。
2. $T_2$取值$2, 0, 0, -2$，因此$\mathbb{E}[T_2^4] = 8 = 2 \cdot 1 + 3 \cdot 2 \cdot 1$。
3. $\mathbb{P}(|\overline{X}_{k^2} - \mu| > \varepsilon) \le \frac{\sigma^2}{k^2 \varepsilon^2}$，且 $\sum_k \frac{1}{k^2} < \infty$。
4. 对于$X_i \ge 0$，$S_{k^2} \le S_n \le S_{(k+1)^2}$。除以$n$，并使用$\frac{(k + 1)^2}{k^2} \to 1$。
:::

::: hint exr:lln-bernstein-lipschitz
1. $|B_n f(x) - f(x)| \le L \, \mathbb{E}[|\frac{S_n}{n} - x|]$，以及詹森不等式结合$y^2$得到$\mathbb{E}[|Y|] \le \sqrt{\mathbb{E}[Y^2]}$。
2. 使用@ex:lln-bernstein-sine的泰勒展开式。一阶项的均值为 0，二阶项至多为$\frac12 \lVert f'' \rVert \frac{x(1 - x)}{n}$。
3. 对于$\sin(2\pi x)$，第2部分得到$\frac{4\pi^2}{8n} \approx \frac{4.93}{n}$，计算误差接近$\frac{3.9}{n}$。
:::


::: hint exr:lln-truncation
1. 联合界给出第一个结论。对于第二个结论，$cn \, \mathbf{1}_{\{|X_1| > cn\}} \le |X_1| \mathbf{1}_{\{|X_1| > cn\}}$，而右边的均值当 $n \to \infty$ 时趋于 0，因为 $X_1$ 可积。
2. $|\mathbb{E}[Y_{n,1}] - \mu| \le \mathbb{E}[|X_1| \mathbf{1}_{\{|X_1| > \varepsilon^3 n\}}] \to 0$.
3. $Y_{n,1}^2 \le \varepsilon^3 n \, |X_1|$.
4. $\mathbb{P}(|\frac1n \sum_i Y_{n,i} - \mathbb{E}[Y_{n,1}]| > \varepsilon) \le \frac{\varepsilon^3 n \, \mathbb{E}[|X_1|]}{n \varepsilon^2} = \varepsilon \, \mathbb{E}[|X_1|]$。结合第 1 部分和第 2 部分，对每个 $\varepsilon$ 有 $\limsup_n \mathbb{P}(|\overline{X}_n - \mu| > 2\varepsilon) \le \varepsilon \, \mathbb{E}[|X_1|]$。这就是辛钦的方法 [@khinchin1929]。
:::

::: hint exr:lln-borel-normal
1. 事件$\{D_1 = d_1, \ldots, D_k = d_k\}$是一个长度为$10^{-k}$的区间。
2. 将@cor:lln-frequency应用于事件$\{D_i = d\}$。
3. 对于长度为 $k$、类别为 $r$ 的块 $w$，当 $m = 0, 1, 2, \ldots$ 时，事件“块 $w$ 从位置 $mk + r$ 开始”用到互不相交的数字集合。所以它们相互独立，每个的概率为 $10^{-k}$。所有位置上的频率是 $k$ 个类频率的平均值。
4. 可数个概率为 0 的事件的并集概率也为 0。每个有理数在十进制下都不是正规数，因为它的数字会重复；例如 $\frac13 = 0.333\ldots$。博雷尔 1909 年的论文是来源 [@borel1909]。
:::
