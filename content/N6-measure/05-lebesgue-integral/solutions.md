---
title: 答案与解法
---

## 自我检测

::: answer chk:lint-simple
1. 标准形式是$4 \cdot \mathbf{1}_{[0, 1]} + \mathbf{1}_{(1, 4]}$，积分是$4 + 3 = 7$。当集合重叠时，有$3 \cdot 1 + 1 \cdot 4 = 7$。
2. 积分是$3$和$\infty$。
3. 标准形式在集合$\mathbb{R} \setminus [0, 1]$上取值为$0$，该集合的测度为$\infty$。要使积分为$1$，项$0 \cdot \infty$必须为$0$。
:::

::: answer chk:lint-nonnegative
1. 当$n = 1$时，$1$处的上限起作用：$\varphi_1$在$[0, \frac14)$、$[\frac14, \frac12)$和$[\frac12, 1]$上分别取值$0$、$\frac12$和$1$，所以$\int \varphi_1 \, dm = \frac58$。当$n \ge 2$时，$n$处的上限不起作用，在$[k/2^{n+1}, (k + 1)/2^{n+1})$上对$k = 0, \dots, 2^{n+1} - 1$有$\varphi_n = 2^{-n} k$。所以$\int \varphi_n \, dm = 2^{-n} \cdot 2^{-n-1} \sum k = 1 - 2^{-n-1}$，极限为$1 = \int_0^1 2x \, dx$。
2. 由$0 \le \int g \le \int f = 0$，得$\int g \, d\mu = 0$。
3. $\varphi_n$递增到$\mathbf{1}_{[0, \infty)}$，所以$\int \mathbf{1}_{[0, \infty)} \, dm = \lim n = \infty$。
:::

::: answer chk:lint-examples
1. 由@prop:lint-counting，得$\sum \big( \frac1n - \frac{1}{n+1} \big) = 1$。
2. $(1 + 1) + (4 + 1) = 7$.
3. $\{f > 0\}$是集合$\{f > 1/n\}$的并集，所以其中有一个集合不可数，因而是无限集。于是$\int f \, d\mu \ge \frac1n \mu\{f > 1/n\} = \infty$。
:::

::: answer chk:lint-integrable
1. $f = x(x - 1)(x + 1)$在$(-1, 0) \cup (1, 2]$上为正，所以在这里$f^+ = x^3 - x$、在其他地方$0$；在$[-2, -1) \cup (0, 1)$上$f^- = x - x^3$、在其他地方$0$。
2. 否：$\int_1^b \frac{dx}{x} = \log b \to \infty$。是：$\int_1^\infty \frac{dx}{x^2} = 1$。两者都由@thm:lint-improper得出。
3. $m\{|f| \ge 10\} \le \frac{5}{10} = \frac12$.
:::

::: answer chk:lint-riemann
1. 它不是黎曼可积的（@prop:ri-dirichlet）。它是一个勒贝格积分等于$m(\mathbb{Q} \cap [0, 1]) = 0$的简单函数。
2. 是。由$|\cos x / x^2| \le 1/x^2$，绝对值的反常积分收敛，所以@thm:lint-improper适用。
3. 每一项$k \, 2^{-n}$（其中$k = \lfloor 2^n f(x_i) \rfloor$）至多为$f(x_i)$，且大于$f(x_i) - 2^{-n}$。所以勒贝格和小于黎曼和，差值小于$2^{-n}$。
:::

::: answer chk:lint-functional
1. 取$y = -5$，由@prop:lint-translation的第2部分得$2$。
2. 由第1部分可知，$\int y \, d(T_*m) = \int_0^1 x^2 \, dx = \frac13$。
3. $\delta = 0.0025$。若$m(A) = a$，则$\int_A x^{-1/2} \, dx \le \int_0^a x^{-1/2} \, dx = 2\sqrt{a}$，因为$A \setminus (0, a)$与$(0, a) \setminus A$的测度相同，并且$f \le a^{-1/2}$在第一个集合上成立、$f \ge a^{-1/2}$在第二个集合上成立。当$a < 0.0025$时，这个值小于$0.1$。
:::

::: answer chk:lint-link-p1
1. $X = 1 \cdot \mathbf{1}_{\{X = 1\}} + 2 \cdot \mathbf{1}_{\{X = 2\}} + 3 \cdot \mathbf{1}_{\{X = 3\}}$，所以$\mathbb{E}[X] = \frac12 + \frac23 + \frac12 = \frac53$。
2. $\mathbb{E}[X^2] = \int_0^1 x^2 \, dx = \frac13$.
3. 由@prop:lint-zero-ae，几乎必然有$X^2 = 0$，所以几乎必然有$X = 0$。
:::

## 习题

::: solution exr:lint-three-values
对勒贝格测度，$2 + 3 + \frac12 \cdot 4 = 7$。对整数点，$[0, 2)$中有$2$个，$[2, 3)$中有$1$个，$[3, 7)$中有$4$个，所以积分又是$2 + 3 + 2 = 7$。对$\delta_{5/2}$，积分是$\varphi(5/2) = 3$。
:::

::: solution exr:lint-counting-finite
$f$至多取$n$个值，且每个集合都可测，所以$f$是简单函数。它的标准形式是$\sum_v v \, \mathbf{1}_{\{f = v\}}$，而$\mu\{f = v\}$是满足$f(k) = v$的$k$的个数。所以$\int f \, d\mu = \sum_v v \, \#\{k : f(k) = v\} = \sum_k f(k)$。对实数$f$，$\int |f| \, d\mu = \sum_k |f(k)| < \infty$。最后$\int k^2 \, d\mu(k) = \frac{n(n + 1)(2n + 1)}{6}$。
:::

::: solution exr:lint-parts-sine
在$[0, 2\pi]$上，$f^+ = \sin x$在$[0, \pi]$上成立，在$0$及之后取0；$f^- = -\sin x$在$[\pi, 2\pi]$上成立，在$0$及之前取0。由@thm:lint-riemann，得$\int f^+ = 2$、$\int f^- = 2$、$\int f = 0$和$\int |f| = 4$。在$[0, \frac{3\pi}{2}]$上，$\int f^+ = 2$，$\int f^- = \int_\pi^{3\pi/2} (-\sin x) \, dx = 1$，所以$\int f = 1$，$\int |f| = 3$。
:::

::: solution exr:lint-form-independent
这些集合$A_i \cap B_j$互不相交，且$A_i$是$A_i \cap B_1, \dots, A_i \cap B_l$的并集。因此$\mu(A_i) = \sum_j \mu(A_i \cap B_j)$，同样地，对于$B_j$也成立。如果$A_i \cap B_j$非空，则其中一点给出$a_i = b_j$。如果它为空，则其测度为$0$。在两种情况下都成立$a_i \mu(A_i \cap B_j) = b_j \mu(A_i \cap B_j)$，所以
$$ \sum_i a_i \mu(A_i) = \sum_{i, j} a_i \mu(A_i \cap B_j) = \sum_{i, j} b_j \mu(A_i \cap B_j) = \sum_j b_j \mu(B_j) . $$
:::

::: solution exr:lint-markov-square
1. $\int_0^2 x^2 \, dx = \frac83$，且对$0 \le t \le 4$有$m\{x^2 \ge t\} = m([\sqrt t, 2]) = 2 - \sqrt t$。在$t = 1$处，精确值为$1$，上界为$\frac83$。在$t = 3$处，精确值为$2 - \sqrt3 \approx 0.268$，上界为$\frac89 \approx 0.889$。
2. 令$h = g - t \mathbf{1}_{\{g \ge t\}} \ge 0$。由@thm:lint-additive，得$\int g = \int h + t \mu\{g \ge t\}$，且各项都是有限值。所以等式成立当且仅当$\int h = 0$，即由@prop:lint-zero-ae，几乎处处有$h = 0$。现在，在一点处$h = 0$成立，当且仅当在该点有$g = 0$或$g = t$。
:::

::: solution exr:lint-inverse-sqrt
每个$s_n$取有限个值，每个值对应的集合是有限个区间和点的并，所以$s_n$是简单函数。$s_n$逐点递增到$f$，且$f(0) = 0$。在$((k - 1)/2^n, k/2^n)$上它的值为$(k/2^n)^{-1/2}$，所以取$N = 2^n$。
$$ \int s_n \, dm = \sum_{k=1}^N 2^{-n} (k/2^n)^{-1/2} = 2^{-n/2} \sum_{k=1}^N k^{-1/2} . $$
这些界由$\int_k^{k+1} x^{-1/2} \, dx \le k^{-1/2} \le \int_{k-1}^k x^{-1/2} \, dx$得出，第二个不等式对$k \ge 2$成立。它们给出$2\sqrt{1 + 2^{-n}} - 2^{1 - n/2} \le \int s_n \le 2 - 2^{-n/2}$。两边都趋于$2$，所以由@thm:lint-simple-increasing，得$\int f \, dm = 2$。
:::

::: solution exr:lint-dirichlet
$f_n$除$n$个点外都等于$0$，所以它的黎曼积分是$0$。并且$f_n \le f_{n+1}$。在$x = q_k$处，对$n \ge k$有$f_n(x) = 1$；对无理数$x$，有$f_n(x) = 0$。所以$f_n \to \mathbf{1}_{\mathbb{Q} \cap [0, 1]}$，由@prop:ri-dirichlet知它不是黎曼可积的。$f_n$是简单函数，积分是$0$，所以由@thm:lint-simple-increasing，极限的勒贝格积分是$0$，这是必然的，因为$m(\mathbb{Q}) = 0$。由@thm:lint-linear，得$\int_0^1 \mathbf{1}_{[0, 1] \setminus \mathbb{Q}} \, dx = 1 - 0 = 1$。
:::

::: solution exr:lint-dirac-sum
@prop:lint-counting的证明对博雷尔集也成立：对简单函数$\varphi$，有$\int \varphi \, d\mu = \sum_k 2^{-k} \varphi(1/k)$；而阶梯函数对每个可测函数$f \ge 0$给出结论。所以$\mu([0, 1]) = \sum 2^{-k} = 1$、$\int x \, d\mu = \sum_k \frac{2^{-k}}{k} = \log 2$和$\int x^{-1} \, d\mu = \sum_k k \, 2^{-k} = 2$。因此$x^{-1}$可积，尽管它在$0$处为$\infty$：点$0$的测度为$0$。每个$1/k$都是有理数，所以无理数处的$\mu$为$0$。
:::

::: solution exr:lint-dilation
令$g(x) = e^{-x^2/2}$。则$e^{-(x - a)^2/(2\sigma^2)} = g((x - a)/\sigma)$。由@prop:lint-translation的第2部分，平移$a$不改变积分；再由第3部分取$r = 1/\sigma$，得$\int g(x/\sigma) \, dx = \sigma \int g = \sigma \sqrt{2\pi}$。第一个积分由@thm:lint-improper是勒贝格积分，它是$[0, \infty)$上和$(-\infty, 0]$上的积分，因为$g \ge 0$连续，且它的反常积分收敛。
:::

::: solution exr:lint-finite-not-integrable
设$f(x) = 1/x$，其中$x > 0$，并令$f(0) = 0$。由@thm:lint-improper，得$\int f \, dm = \lim_{c \to 0^+} \int_c^1 \frac{dx}{x} = \lim (-\log c) = \infty$。对计数测度，$a_n = 1/n$有$\int a \, d\mu = \sum 1/n = \infty$。
:::

::: solution exr:lint-simple-increasing-egorov
我们必须对每个简单$\psi \le f$证明$\lim \int \varphi_n \ge \int \psi$，因为另一个方向由单调性成立。$\varphi_n$和$f$取实值且$\mu(X) < \infty$，所以叶戈罗夫定理给出$E$，带有$\mu(X \setminus E) < \varepsilon$，在其上$\varphi_n \to f$一致成立。对大的$n$，有$\varphi_n \ge f - \varepsilon \ge \psi - \varepsilon$在$E$上。因此$\varphi_n + \varepsilon \mathbf{1}_E \ge \psi \mathbf{1}_E$处处成立，并且$\psi \le \psi \mathbf{1}_E + M \mathbf{1}_{X \setminus E}$。由@prop:lint-well-defined，
$$ \int \varphi_n \, d\mu \ge \int \psi \mathbf{1}_E \, d\mu - \varepsilon \mu(E) \ge \int \psi \, d\mu - M\varepsilon - \varepsilon \mu(X) . $$
设 $n \to \infty$，然后 $\varepsilon \to 0$，并对 $\psi$ 取上确界。
:::

::: solution exr:lint-linear-ae
设 $N = \{|f| = \infty\} \cup \{|g| = \infty\}$。由 @prop:lint-finite-ae得 $\mu(N) = 0$。函数 $f \mathbf{1}_{N^c}$ 和 $g \mathbf{1}_{N^c}$ 是实值、可积的，并且几乎处处等于 $f$ 和 $g$，因此由 @prop:lint-zero-ae可知它们的积分相等。现在 $h = f \mathbf{1}_{N^c} + g \mathbf{1}_{N^c}$，而 @thm:lint-linear给出 $\int h = \int f + \int g$。
:::

::: solution exr:lint-riemann-upper
一块$P_{n+1}$包含在一块$P_n$内，而在较小的集合上取上确界，结果不会变大。因此$S_1 \ge S_2 \ge \dots \ge f$，且$S_1 - S_n \ge 0$是简单函数，并且递增。在$f$的每个连续点处，若该点不属于任何$P_n$，则$S_n \to f$。因此在$N$之外的零测集上，有$S_1 - S_n \to S_1 - f$，正如@thm:lint-riemann的证明中那样。然后应用@thm:lint-simple-increasing，取因子$\mathbf{1}_{N^c}$，得到
$$ \int (S_1 - f) \, dm = \lim_n \int (S_1 - S_n) \, dm = U(f, P_1) - \lim_n U(f, P_n) . $$
所有这些数都是有限的，且@thm:lint-linear给出$\int f \, dm = \lim_n U(f, P_n)$，这是由@cor:ri-sequence-of-partitions定义的黎曼积分。
:::

::: solution exr:lint-absolute-continuity-sequences
1. 设$\varepsilon > 0$，从@thm:lint-absolute-continuity中取出$\delta$。由@prop:lint-markov知，当$M > \int |f| / \delta$时$\mu\{|f| > M\} \le \frac1M \int |f| \, d\mu < \delta$成立。于是$\int_{\{|f| > M\}} |f| \, d\mu < \varepsilon$。
2. 对于$x < y$、$F(y) - F(x) = \int_{(x, y]} f \, dt$，在$x$和$y$各种符号情况下，由@thm:lint-linear得证。所以当$y - x < \delta$时，有$|F(y) - F(x)| \le \int_{(x, y]} |f| \, dt < \varepsilon$。
3. 对每个$\delta > 0$都有$\int_{(0, \delta)} \frac{dx}{x} = \infty$，而对$M \ge 1$有$\{1/x > M\} = (0, 1/M)$。因此两个陈述都不成立。
:::

::: solution exr:lint-lebesgue-1904
设 $\varphi = \sum_i y_{i-1} \mathbf{1}_{E_i}$ 和 $\psi = \sum_i y_i \mathbf{1}_{E_i}$。$E_i$ 是可测的、互不相交且覆盖 $[a, b]$。因此 $\varphi \le f < \psi$ 且 $\psi - \varphi \le \max_i (y_i - y_{i-1})$。两者在有限测度集上有界，故可积，且由 @thm:lint-linear 得 $\int \varphi = s$ 和 $\int \psi = S$。单调性给出 $s \le \int f \le S$，且 $S - s = \sum_i (y_i - y_{i-1}) m(E_i) \le (b - a) \max_i (y_i - y_{i-1})$。勒贝格取 $s$ 与 $S$ 的公共极限作为他的积分。这里 $s$ 和 $S$ 是位于 $f$ 上下界的简单函数的积分。对于有界函数 $f$ 在有限测度集上，两个极限与 @def:lint-nonnegative 的上确界一致。当 $f$ 不有界或 $\mu(X) = \infty$ 时，上确界同样适用，此时上和可以为无穷大。
:::

::: solution exr:lint-daniell-1918
1. 阶梯函数在$[a, b]$上是简单函数，并且可积。$s_1 - s_n \ge 0$递增，在每一点趋于$s_1$。由@thm:lint-simple-increasing得$\int (s_1 - s_n) \to \int s_1$，因此$\int s_n = \int s_1 - \int (s_1 - s_n) \to 0$。
2. 由迪尼定理，该收敛在紧集$[a, b]$上一致，因此$\int_a^b h_n \le (b - a) \max h_n \to 0$。
3. 设$h_n(x) = \max(0, 1 - nx)$。则$h_n \ge 0$连续且有界，对每个$x \in (0, 1]$有$h_n \downarrow 0$，并且对每个$n$有$I(h_n) = 1$。因此$I$是线性的且为正的，但它不满足达尼埃尔条件。第6章表明，测度对应的积分满足该条件，所以$I$不是$(0, 1]$上任何测度的积分。
:::

::: solution exr:lint-level-compute
黎曼和与精确值$0.378530$的差不超过$6 \times 10^{-9}$。勒贝格和给出

| $n$ | 准确值减去勒贝格和 | 间隙除以 $2^{-n}$ |
|---|---|---|
| $2$ | $0.1126$ | $0.450$ |
| $4$ | $0.0311$ | $0.497$ |
| $6$ | $7.70 \times 10^{-3}$ | $0.493$ |
| $8$ | $1.96 \times 10^{-3}$ | $0.501$ |
| $10$ | $4.89 \times 10^{-4}$ | $0.501$ |
| $12$ | $1.22 \times 10^{-4}$ | $0.500$ |
| $14$ | $3.05 \times 10^{-5}$ | $0.500$ |
| $16$ | $7.63 \times 10^{-6}$ | $0.500$ |

每个小单元的间隙等于$2^{-n}$乘以$2^n f(x_i)$的小数部分。当$n$很大时，这些小数部分在$[0, 1)$上均匀分布，因此它们的平均值趋于$\frac12$，而勒贝格和的误差约为$2^{-n-1}$。
:::

::: solution exr:lint-lean
`lintegral_indicator_one`给出了可测集情形的第一个断言。对于区间情形，`Real.volume_Icc`给出测度`ENNReal.ofReal (2 - 0)`，然后由`norm_num`完成证明。

```lean
import Mathlib

open MeasureTheory

theorem lintegral_indicator_one_example {α : Type*} [MeasurableSpace α] (μ : Measure α)
    {s : Set α} (hs : MeasurableSet s) :
    ∫⁻ x, s.indicator 1 x ∂μ = μ s :=
  lintegral_indicator_one hs

example : ∫⁻ x, (Set.Icc (0 : ℝ) 2).indicator 1 x = 2 := by
  rw [lintegral_indicator_one measurableSet_Icc, Real.volume_Icc]
  norm_num
```
:::
