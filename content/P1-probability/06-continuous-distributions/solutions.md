---
title: 答案与解法
---

## 自我检测

::: answer chk:cl-uniform
1. 事件$\lvert E \rvert > 0.4$由两个长度为0.1的区间组成。由@prop:cl-uniform-facts可知，其概率为$0.2$。标准差为$1/\sqrt{12} \approx 0.289$分。
2. 等待时间 $W$ 是 $\operatorname{Unif}(0, 15)$。因此 $\mathbb{P}(W > 10) = \frac{5}{15} = \frac13$，平均等待时间为 7.5 分钟。
3. $\mathbb{E}[X^3] = \int_0^2 \frac{x^3}{2} \, dx = 2$. 兰兰的映射 $x \mapsto 1 - x/2$是仿射且递减的，它将 $(0, 2)$映射到 $(0, 1)$。由 @thm:density-transform可知，$1 - X/2$在 $(0, 1)$上的密度为 $2 \cdot \frac12 = 1$，因此它是 $\operatorname{Unif}(0, 1)$。
:::

::: answer chk:cl-exponential
1. $\mathbb{P}(X > 1) = e^{-2} \approx 0.135$，$\mathbb{P}(1 < X \le 2) = e^{-2} - e^{-4} \approx 0.117$，以及中位数是$\ln 2 / 2 \approx 0.347$。
2. 速率是$\frac14$每年。到@thm:exponential-memoryless时，概率为$\mathbb{P}(X > 2) = e^{-1/2} \approx 0.607$。三年的工作经历无关紧要。
3. 速率分别为每天$0.1$、$0.05$和$0.05$。由@prop:cl-exponential-minimum可知，首次失效服从$\operatorname{Exp}(0.2)$，平均为5天。
:::

::: answer chk:cl-normal
1. 这里 $\sigma = 2$。所以 $\mathbb{P}(X \le 13) = \Phi(1.5) \approx 0.9332$，$\mathbb{P}(8 < X \le 12) = 2\Phi(1) - 1 \approx 0.6826$，和 $\mathbb{P}(X > 6) = 1 - \Phi(-2) = \Phi(2) \approx 0.9772$。
2. 由@thm:normal-affine，得$3 - 2Z \sim \mathcal{N}(3, 4)$。方程$2\Phi(c) - 1 = 0.95$给出$\Phi(c) = 0.975$，因此$c \approx 1.96$。
3. 从$n = 16$到$n = 128$，面板数量加倍三次。每次加倍，误差约除以$2^4 = 16$，因为误差约为常数乘以$h^4$。所以误差约为$5.5 \cdot 10^{-7} / 4096 \approx 1.3 \cdot 10^{-10}$。
:::

::: answer chk:cl-gamma-beta
1. $\mathbb{E}[X] = \frac42 = 2$ 和 $\operatorname{Var}(X) = \frac44 = 1$。由 @thm:gamma-mean-variance 结合 $s = -1$，得 $\mathbb{E}[1/X] = \frac{\Gamma(3)}{\Gamma(4)} \cdot 2 = \frac{2 \cdot 2}{6} = \frac23$。
2. 由@prop:cl-beta-function，得$\mathrm{B}(2, 3) = \frac{1! \, 2!}{4!} = \frac{1}{12}$。因此密度在$(0, 1)$上为$12 x (1 - x)^2$。期望值为$\frac25$。导数$12(1 - x)(1 - 3x)$在$x = \frac13$处为零，所以最大值为$f(\frac13) = 12 \cdot \frac13 \cdot \frac49 = \frac{16}{9} \approx 1.78$。
3. 最大值 $M$在 $[0, 1]$上的分布函数为 $x^{10}$，因此 $M \sim \operatorname{Beta}(10, 1)$。然后 $\mathbb{P}(M < 0.8) = 0.8^{10} \approx 0.107$。
:::

::: answer chk:cl-normal-functions
1. $\mathbb{E}[V] = 4$和$\operatorname{Var}(V) = 8$。分布$\chi^2(4)$即为$\operatorname{Gamma}(2, \frac12)$，密度为$\frac14 x e^{-x/2}$。分部积分得$\mathbb{P}(V > 4) = e^{-2}(1 + 2) = 3e^{-2} \approx 0.406$。
2. 由@prop:cl-cauchy-tangent可知，$F(x) = \frac14$表示$\arctan\big( (x - 1)/2 \big) = -\frac\pi4$，因此$x = -1$。同样地，上四分位数是$3$。所以$\mathbb{P}(X > 3) = \frac14$。
3. $Y = e^X$与$X \sim \mathcal{N}(0, 1)$。所以$\mathbb{P}(Y \le 1) = \mathbb{P}(X \le 0) = \frac12$，且$\mathbb{P}(Y > e^2) = \mathbb{P}(X > 2) = 1 - \Phi(2) \approx 0.0228$。
:::

::: answer chk:cl-sampling
1. $-1 + 4U$ 是 $\operatorname{Unif}(-1, 3)$，依据是 @prop:cl-uniform-facts。公式 $-2 \ln(1 - U)$ 给出 $\operatorname{Exp}(\frac12)$，$-2 \ln U$ 同样如此。
2. 分布函数在$F(x) = x^2$上为$[0, 1]$，因此$F^{-1}(u) = \sqrt u$。对于$U = 0.25$，样本是$0.5$。
3. 方差9得到$\sigma = 3$。所以取$10 + 3 Z$，其中$Z$是`Normal`的结果。由@thm:normal-affine可知，这等于$\mathcal{N}(10, 9)$。
:::

## 练习题

::: solution exr:cl-normal-table
1. $\mathbb{P}(X > 130) = 1 - \Phi(2) \approx 0.0228$.
2. $\mathbb{P}(85 < X \le 115) = 2\Phi(1) - 1 \approx 0.6826$.
3. $\mathbb{P}(X \le 92.5) = \Phi(-0.5) = 1 - 0.6915 = 0.3085$.
4. $\Phi(1.645) = 0.95$，所以分数是 $100 + 15 \cdot 1.645 \approx 124.7$。
:::

::: solution exr:cl-exponential-waits
1. 每分钟 $\lambda = \frac15 = 0.2$。
2. $\mathbb{P}(W > 10) = e^{-2} \approx 0.135$ 和 $\mathbb{P}(W \le 1) = 1 - e^{-0.2} \approx 0.181$。
3. 由@thm:exponential-memoryless可知，概率为$\mathbb{P}(W \ge 5) = e^{-1} \approx 0.368$。等待的8分钟不会改变它。
:::

::: solution exr:cl-uniform-basics
1. $f(x) = \frac16$对于$2 \le x \le 8$，否则$f(x) = 0$。$F(x) = 0$对于$x < 2$，$F(x) = (x - 2)/6$对于$2 \le x \le 8$，以及$F(x) = 1$对于$x > 8$。
2. $\mathbb{P}(3 < X \le 5) = \frac26 = \frac13$。均值为5，方差为$\frac{36}{12} = 3$。
3. $\mathbb{P}(X > 5 \mid X > 3) = \frac{3/6}{5/6} = \frac35$，而$\mathbb{P}(X > 4) = \frac46 = \frac23$。两者不同。随着时间推移，8这个终点越来越近，所以均匀分布具有记忆性。
:::

::: solution exr:cl-gamma-beta-values
1. $\Gamma(5) = 4! = 24$，和 $\Gamma(\frac52) = \frac32 \cdot \frac12 \cdot \Gamma(\frac12) = \frac{3\sqrt\pi}{4} \approx 1.329$。
2. $\mathrm{B}(3, 3) = \frac{2! \, 2!}{5!} = \frac{4}{120} = \frac{1}{30}$。另外，$\Gamma(3)\Gamma(3)/\Gamma(6) = 4/120$。
3. 对于伽马分布，均值是 $3 / \frac12 = 6$，方差是 $3 / \frac14 = 12$。对于贝塔分布，均值是 $\frac12$，方差是 $\frac{9}{36 \cdot 7} = \frac{1}{28}$。
:::

::: solution exr:cl-normal-moments
1. 所有矩都存在，因为对常数$C_k$有$\lvert t \rvert^k \varphi(t) \le C_k e^{-t^2/4}$。写出$t^{n+2} \varphi(t) = t^{n+1} \cdot \big( -\varphi'(t) \big)$，并在$[-b, b]$上分部积分。边界项$\mp b^{n+1} \varphi(b)$当$b \to \infty$时趋于0，剩下的积分是$(n + 1) \int_{-b}^{b} t^n \varphi(t) \, dt$。因此$\mathbb{E}[Z^{n+2}] = (n + 1) \, \mathbb{E}[Z^n]$。
2. $\mathbb{E}[Z^3] = 2 \, \mathbb{E}[Z] = 0$和$\mathbb{E}[Z^4] = 3 \, \mathbb{E}[Z^2] = 3$。由归纳法得$\mathbb{E}[Z^{2m}] = (2m - 1)(2m - 3) \cdots 3 \cdot 1 = \frac{(2m)!}{2^m \, m!}$。
3. $\mathbb{E}[\lvert Z \rvert] = 2 \int_0^\infty t \varphi(t) \, dt = 2 \big[ -\varphi(t) \big]_0^\infty = 2\varphi(0) = \sqrt{2/\pi} \approx 0.798$.
:::

::: solution exr:cl-exponential-min-max
1. $\min(X, Y) \sim \operatorname{Exp}(2\lambda)$，由@prop:cl-exponential-minimum得出。
2. $M \le t$ 当且仅当 $X \le t$ 且 $Y \le t$。由独立性可知，$F_M(t) = (1 - e^{-\lambda t})^2$ 对 $t \ge 0$，且 $F_M(t) = 0$ 对 $t < 0$。
3. $\mathbb{E}[M] = \int_0^\infty \big( 1 - (1 - e^{-\lambda t})^2 \big) \, dt = \int_0^\infty (2 e^{-\lambda t} - e^{-2\lambda t}) \, dt = \frac2\lambda - \frac{1}{2\lambda} = \frac{3}{2\lambda}$.
4. 利用$\lambda = \frac{1}{1000}$，平均寿命为1500小时。两台设备均能工作超过1000小时的概率是$e^{-1} \cdot e^{-1} = e^{-2} \approx 0.135$。
:::

::: solution exr:cl-geometric-rounding
1. 对于整数$n \ge 0$，$\lceil T \rceil > n$当且仅当$T > n$。因此$\mathbb{P}(N > n) = e^{-\lambda n} = q^n$与$q = e^{-\lambda}$。此外$N \ge 1$以概率1成立，因为$\mathbb{P}(T = 0) = 0$。然后$\mathbb{P}(N = n) = q^{n-1} - q^n = q^{n-1}(1 - q)$对$n \ge 1$成立，其为$\operatorname{Geom}(1 - e^{-\lambda})$。
2. $\mathbb{E}[N] = \frac{1}{1 - e^{-\lambda}}$。于是
$$ \mathbb{E}[N] - \mathbb{E}[T] = \frac{\lambda - 1 + e^{-\lambda}}{\lambda (1 - e^{-\lambda})} = \frac{\lambda^2/2 - \lambda^3/6 + \cdots}{\lambda^2 - \lambda^3/2 + \cdots} \to \frac12 . $$
与均值相比单位很小时，向上取整平均约增加半个单位。
3. $\lambda = 0.1$，所以 $\mathbb{P}(N = 1) = 1 - e^{-0.1} \approx 0.0952$。
:::

::: solution exr:cl-lognormal
1. $\exp$是严格递增的，因此$\mathbb{P}(Y \le e^\mu) = \mathbb{P}(X \le \mu) = \frac12$。$Y$的分布函数在$(0, \infty)$上连续且严格递增，因此$e^\mu$是唯一的中位数。
2. 由@thm:lotus，$\mathbb{E}[e^{sX}] = \int e^{sx} \frac{1}{\sigma\sqrt{2\pi}} e^{-(x - \mu)^2/(2\sigma^2)} \, dx$。指数是
$$ sx - \frac{(x - \mu)^2}{2\sigma^2} = -\frac{(x - \mu - s\sigma^2)^2}{2\sigma^2} + s\mu + \frac{s^2 \sigma^2}{2} . $$
积分剩下的部分是$\mathcal{N}(\mu + s\sigma^2, \sigma^2)$的密度，其积分值为1（由@thm:normal-density-integrates可知）。
3. 由$s = 1$和$s = 2$：$\mathbb{E}[Y] = e^{\mu + \sigma^2/2}$与$\mathbb{E}[Y^2] = e^{2\mu + 2\sigma^2}$。所以$\operatorname{Var}(Y) = e^{2\mu + \sigma^2} (e^{\sigma^2} - 1)$。
4. 中位数是1，平均值是$e^{0.02} \approx 1.020$。一半的结果亏损，但平均收益为2%。
:::

::: solution exr:cl-normalcdf-compute
1. 包的测试`TestErrorTable`会打印@sec:cl-normal的表格，并包含`go test -v`。它还检查从$n = 8$开始，每次$n$加倍，误差都会被缩小到12到20之间的因子。
2. 使误差小于$10^{-10}$的最小偶数$n$是138。该上界仅从$n = 358$起才小于$10^{-10}$。比率$(358/138)^4 \approx 45$是该上界高估误差的倍数，正如在$n = 64$时$9.6 \cdot 10^{-8}$与$2.1 \cdot 10^{-9}$的比较所示。
3. 对于$x = 5$，`1 - Phi(5, 64)`得出$2.86685 \cdot 10^{-7}$，而`PhiErf(-5)`得出$2.86652 \cdot 10^{-7}$。辛普森法则的小误差相比尾项要大。对于$x = 10$，`1 - Phi(10, 64)`得出$2.2 \cdot 10^{-16}$，而真实值为$7.62 \cdot 10^{-24}$。在接近1时，一个`float64`的间距约为$10^{-16}$，因此差值丢失了所有尾项的有效数字。
:::

::: solution exr:cl-lean-normal-integrates
该定理`ProbabilityTheory.integral_gaussianPDFReal_eq_one`在Mathlib中的表述为：

```lean
lemma integral_gaussianPDFReal_eq_one (μ : ℝ) {v : ℝ≥0} (hv : v ≠ 0) :
    ∫ x, gaussianPDFReal μ v x = 1
```

所以证明只需一行：

```lean
open MeasureTheory ProbabilityTheory NNReal

example (μ : ℝ) (v : ℝ≥0) (hv : v ≠ 0) :
    ∫ x, gaussianPDFReal μ v x = 1 := by
  exact integral_gaussianPDFReal_eq_one μ hv
```

假设`hv`排除了方差为0的情况。在Lean中$0^{-1} = 0$，因此对于$v = 0$，该函数处处为0，其积分也为0。书中在@def:normal-law中用$\sigma > 0$排除了这种情况。
:::

::: hint exr:cl-memoryless-characterization
1. 将条件概率写成一个商，并使用$\{T > s + t\} \subseteq \{T > s\}$。结合$s = t = 0$、$G(0) = G(0)^2$和$G(0) > 0$。
2. 由归纳法可知，$G(mt) = G(t)^m$。结合$t = 1/n$和$m = n$，$G(1/n)$是$q$的正$n$次方根。
3. 对于有理数$r < t < r'$，$q^{r'} \le G(t) \le q^r$。让$r$和$r'$趋于$t$。
4. 由假设可知$q > 0$。若$q = 1$，则$G = 1$处处成立；但由@thm:cdf-properties可知，当$t \to \infty$时$G(t) \to 0$。于是$1 - G$是$\operatorname{Exp}(\lambda)$的分布函数，而@thm:cdf-determines-distribution给出了分布律。
:::

::: hint exr:cl-normal-square
1. $\{Z^2 \le y\} = \{-\sqrt y \le Z \le \sqrt y\}$，且$\Phi(-\sqrt y) = 1 - \Phi(\sqrt y)$。
2. 由链式法则得$2 \varphi(\sqrt y) \cdot \frac{1}{2\sqrt y}$。与@def:cl-chi-squared比较，取$k = 1$，并结合$\Gamma(\frac12) = \sqrt\pi$。
3. $\mathbb{P}(R \le r) = 1 - e^{-r^2/2}$，所以对于$r > 0$，$f_R(r) = r e^{-r^2/2}$。均值为$\int_0^\infty r^2 e^{-r^2/2} \, dr = \frac12 \sqrt{2\pi} \, \mathbb{E}[Z^2] = \sqrt{\pi/2} \approx 1.25$。
:::

::: hint exr:cl-mills-ratio
1. 使用乘积法则和$\varphi'(t) = -t\varphi(t)$。
2. 将三个函数$(1 - 3t^{-4})\varphi(t) < \varphi(t) < (1 + t^{-2})\varphi(t)$在$[x, \infty)$上积分。无穷远处的边界项趋于0。
3. 对于$x = 2$：$0.0203 < 0.0228 < 0.0270$。对于$x = 3$：$0.00131 < 0.00135 < 0.00148$。对于$x = 4$：$3.14 \cdot 10^{-5} < 3.17 \cdot 10^{-5} < 3.35 \cdot 10^{-5}$。
4. 将界限乘以$x/\varphi(x)$：比值介于$1 - x^{-2}$与1之间。
:::

::: hint exr:cl-beta-order-statistics
1. $U_{(k)} \le x$当且仅当$U_i$中至少有$k$个不超过$x$。这样的$U_i$的个数服从$\operatorname{Bin}(n, x)$。
2. 使用$j \binom{n}{j} = n \binom{n-1}{j-1}$和$(n - j) \binom{n}{j} = n \binom{n-1}{j}$。然后由@prop:cl-beta-function得$n \binom{n-1}{k-1} = 1/\mathrm{B}(k, n + 1 - k)$。
3. 由@prop:cl-beta-moments可得$\mathbb{E}[U_{(k)}] = \frac{k}{n + 1}$。$n$个点把$[0, 1]$分成$n + 1$段；由对称性，这些段的平均长度相同。第$k$个点位于前$k$段的末端。
:::

::: hint exr:cl-maxwell
1. 取$y = z = 0$，则$H(s) = h(\sqrt s) + 2h(0)$，所以$H$对$s > 0$可导。在$x$处求导，得到$h'(x) = 2x H'(x^2 + y^2 + z^2)$。对于两个值$x$和$x'$，选取$y$和$z$，使两个平方和相等。
2. $h'(x) = -2ax$给出$h(x) = h(0) - ax^2$。密度$g$的积分必须为1，因此$a > 0$，且$\sigma^2 = 1/(2a)$。
3. $S^2/\sigma^2 \sim \chi^2(3)$。取$g(w) = \sigma\sqrt w$，应用@thm:density-transform。密度为$f_S(s) = \sqrt{2/\pi} \, s^2 e^{-s^2/(2\sigma^2)} / \sigma^3$，适用于$s > 0$；且$\mathbb{E}[S] = 2\sigma\sqrt{2/\pi} \approx 1.60\,\sigma$。
4. 本部分尚未解决。一种方法是研究分子之间的碰撞，并问：哪种速度分布律在碰撞下保持不变。
:::
