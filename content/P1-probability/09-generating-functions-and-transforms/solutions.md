---
title: 答案与解法
---

## 自我检测

::: answer chk:gf-pgf
1. $(1 + s)^3 / 8 = (\frac12 + \frac12 s)^3$是$\operatorname{Bin}(3, \frac12)$的概率生成函数。$s^2$的系数是$\mathbb{P}(X = 2) = \frac38$，并且$G'(1) = 3 \cdot 2^2 / 8 = \frac32$。
2. $G(s) = \frac{1}{n + 1} (1 + s + \cdots + s^n) = \dfrac{1 - s^{n+1}}{(n + 1)(1 - s)}$.
3. (a) 是：取$X = 2$的概率为 1。(b) 否：$s^2$的系数为$-\frac12 < 0$，而由@prop:gf-pgf-properties可知，概率生成函数的系数都是概率。(c) 是：$s \, e^{s-1}$是$\operatorname{Poisson}(1)$的概率生成函数乘以$s$，因此它是$Y \sim \operatorname{Poisson}(1)$中$1 + Y$的概率生成函数。
:::

::: answer chk:gf-sums
1. $(\frac12 + \frac12 s)^3 (\frac12 + \frac12 s)^5 = (\frac12 + \frac12 s)^8$，所以 $X + Y \sim \operatorname{Bin}(8, \frac12)$。
2. $X + Y \sim \operatorname{Poisson}(3)$，所以 $\mathbb{P}(X + Y = 1) = 3 e^{-3} \approx 0.149$。
3. 由@prop:gf-random-sum可知，生成函数为$G_N(\frac23 + \frac13 s) = \big( \frac12 + \frac12 (\frac23 + \frac13 s) \big)^{10} = (\frac56 + \frac16 s)^{10}$。保留字母的数量服从$\operatorname{Bin}(10, \frac16)$。
:::

::: answer chk:gf-branching
1. $G(s) = \frac12 + \frac12 s^2$，所以 $\mu = 1$。这里 $p_1 = 0 < 1$，由@thm:extinction-probability可得 $q = 1$。
2. $G(s) = (\frac14 + \frac34 s)^2$. 方程 $G(s) = s$ 是 $9s^2 - 10 s + 1 = 0$，根为 $\frac19$ 和 1。所以 $q = \frac19$。
3. 该过程恰好当三个家族都灭绝时灭绝。这三个家族相互独立，每个家族灭绝的概率均为$q$。
:::

::: answer chk:gf-mgf
1. $M_X(t) = \frac12 (e^t + e^{-t}) = \cosh t = \sum_k t^{2k} / (2k)!$。$t^4$的系数是$\frac{1}{4!}$，所以$\mathbb{E}[X^4] = 1$。这一点从$X^4 = 1$也能直接看出。
2. 由@prop:mgf-normal得$M_X(t) = e^{2t^2}$。于是$M_X''(t) = (4 + 16 t^2) e^{2t^2}$，所以$\mathbb{E}[X^2] = 4$。
3. $M_X'(t) = 6 (1 - 2t)^{-4}$，所以$\mathbb{E}[X] = 6$。这是$\operatorname{Gamma}(3, \frac12)$的矩生成函数，其均值为$3 / \frac12 = 6$。
:::

::: answer chk:gf-uniqueness
1. 由@thm:mgf-sum-independent得$M_Y(t) = e^{5(e^t - 1)} / e^{2(e^t - 1)} = e^{3(e^t - 1)}$，这正是$\operatorname{Poisson}(3)$的矩生成函数。由@thm:mgf-uniqueness得$Y \sim \operatorname{Poisson}(3)$。
2. $e^{2t + 8t^2} = e^{\mu t + \sigma^2 t^2/2}$，其中$\mu = 2$，$\sigma^2 = 16$，所以由@prop:mgf-normal和@thm:mgf-uniqueness得$X \sim \mathcal{N}(2, 16)$。
3. 该定理需要一个在区间$(-h, h)$上有限的矩生成函数。对数正态分布的矩生成函数对于每个$t > 0$都是无穷大的，因此该定理不适用。
:::

::: answer chk:gf-forward
1. $M_X(t) = e^{e^t - 1}$。取$e^t = 4$，上界为$4^{-4} e^{3} = e^3 / 256 \approx 0.078$。精确值为$1 - e^{-1} (1 + 1 + \frac12 + \frac16) \approx 0.019$。
2. 对于 Cauchy 分布，对每个$t > 0$都有$M_X(t) = \infty$，因此该不等式只说明$\mathbb{P}(X \ge a) \le \infty$。
:::

## 练习题

::: solution exr:gf-classic-pgfs
1. $G(s) = \mathbb{E}[s^{X+1}] = s (q + ps)^n$。于是$G'(s) = (q + ps)^n + nps (q + ps)^{n-1}$，且$G'(1) = 1 + np$。
2. $G(s) = \mathbb{E}[(s^2)^Y] = e^{\lambda (s^2 - 1)}$。于是$G'(1) = 2\lambda$。
3. 失败次数$X$的分布律为$\mathbb{P}(X = k) = q^k p$，其中$k \ge 0$。因此对$|s| < 1/q$，$G(s) = \sum_k p (qs)^k = \dfrac{p}{1 - qs}$，并且$G'(1) = pq/(1 - q)^2 = q/p$。
:::

::: solution exr:gf-read-pmf
1. $\frac14 (s + s^2)^2 = \frac14 s^2 + \frac12 s^3 + \frac14 s^4$。所以$\mathbb{P}(X = 2) = \frac14$，$\mathbb{P}(X = 3) = \frac12$，$\mathbb{P}(X = 4) = \frac14$，均值为 3。$X$是两个独立随机变量之和，这两个变量各以$\frac12$的概率为 1 或 2。
2. $\frac{1}{2 - s} = \frac12 \sum_{k \ge 0} (s/2)^k$。所以对$k \ge 0$，$\mathbb{P}(X = k) = 2^{-(k+1)}$：$X + 1 \sim \operatorname{Geom}(\frac12)$。均值为$G'(1) = 1/(2 - 1)^2 = 1$。
:::

::: solution exr:gf-classic-mgfs
1. $M(t) = G(e^t) = (q + p e^t)^n$，对所有$t$均为有限值。
2. $M(t) = \sum_{k \ge 1} q^{k-1} p e^{tk} = \dfrac{p e^t}{1 - q e^t}$，当$q e^t < 1$时有限，即$t < \log(1/q)$。
3. 对于$|t| < 1$，$M(t) = \frac12 \int_0^\infty e^{(t - 1) x} \, dx + \frac12 \int_0^\infty e^{-(t + 1) x} \, dx = \frac12 \big( \frac{1}{1 - t} + \frac{1}{1 + t} \big) = \frac{1}{1 - t^2}$。对于$|t| \ge 1$，其中一个积分是无穷的。级数$1 + t^2 + t^4 + \cdots$给出$\mathbb{E}[X] = 0$和$\mathbb{E}[X^2] = 2! \cdot 1 = 2$，所以$\operatorname{Var}(X) = 2$。
:::

::: solution exr:gf-dice-three
如同@ex:gf-three-dice，$s^9$在$G(s)^3$中的系数等于$s^6$在$(1 - 3s^6 + \cdots)(1 - s)^{-3}$中的系数，即$\binom82 - 3 \binom22 = 28 - 3 = 25$。因此得$\mathbb{P}(\text{sum} = 9) = \frac{25}{216}$，而总和为10时得$\frac{27}{216}$。六个划分并不等可能。216个有序结果是等可能的：一个包含三个不同面的划分，如$6 + 2 + 1$，对应6个有序结果，而$3 + 3 + 3$只对应1个。9的划分各对应$6, 6, 3, 3, 6, 1$个有序结果，10的划分各对应$6, 6, 3, 3, 6, 3$个有序结果。
:::

::: solution exr:gf-normal-sum
1. 由@thm:mgf-sum-independent和@prop:mgf-normal，$M_{X+Y}(t) = e^{(\mu_1 + \mu_2) t + (\sigma_1^2 + \sigma_2^2) t^2 / 2}$，这是$\mathcal{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)$的矩生成函数。该矩生成函数对所有$t$均有限，因此由@thm:mgf-uniqueness可知这就是它的分布。
2. 由@thm:normal-affine，$-Y \sim \mathcal{N}(-\mu_2, \sigma_2^2)$，且它与$X$独立。所以$X - Y \sim \mathcal{N}(\mu_1 - \mu_2, \sigma_1^2 + \sigma_2^2)$。方差对差也具有可加性。
3. 设$W$和$H$为高度。则$W - H \sim \mathcal{N}(-13, 113)$，且$\mathbb{P}(W > H) = \mathbb{P}(W - H > 0) = 1 - \Phi(13 / \sqrt{113}) \approx 1 - \Phi(1.22) \approx 0.11$。
:::

::: solution exr:gf-exponential-moments
1. 对于$|t| < \lambda$，$M(t) = \frac{1}{1 - t/\lambda} = \sum_n t^n / \lambda^n$。由@thm:mgf-moments可知，$t^n$的系数为$\mathbb{E}[X^n] / n!$，所以$\mathbb{E}[X^n] = n! / \lambda^n$。
2. 设$m_n = \mathbb{E}[X^n] = \int_0^\infty x^n \lambda e^{-\lambda x} \, dx$。取$u = x^n$和$dv = \lambda e^{-\lambda x} dx$作分部积分，对$n \ge 1$得到$m_n = [-x^n e^{-\lambda x}]_0^\infty + n \int_0^\infty x^{n-1} e^{-\lambda x} \, dx = \frac{n}{\lambda} m_{n-1}$。由$m_0 = 1$，用归纳法得$m_n = n! / \lambda^n$。
3. 用$m = 1/\lambda$、$\mathbb{E}[(X - m)^3] = \mathbb{E}[X^3] - 3m \mathbb{E}[X^2] + 3m^2 \mathbb{E}[X] - m^3 = \frac{6}{\lambda^3} - \frac{6}{\lambda^3} + \frac{3}{\lambda^3} - \frac{1}{\lambda^3} = \frac{2}{\lambda^3}$。正值表示长的右尾。
:::

::: solution exr:gf-pgf-variance
1. $G(s) = ps/(1 - qs)$、$G'(s) = p/(1 - qs)^2$和$G''(s) = 2pq/(1 - qs)^3$。所以$G'(1) = 1/p$和$G''(1) = 2q/p^2$，以及$\operatorname{Var}(X) = \frac{2q}{p^2} + \frac1p - \frac{1}{p^2} = \frac{2q + p - 1}{p^2} = \frac{q}{p^2}$。
2. 设 $H = G^r$。则 $H' = r G^{r-1} G'$ 和 $H'' = r(r-1) G^{r-2} (G')^2 + r G^{r-1} G''$。在 $s = 1$，由 $G(1) = 1$得：$H'(1) = r/p$ 和 $H''(1) = r(r-1)/p^2 + 2rq/p^2$。因此均值为 $r/p$，方差为 $\frac{r(r-1) + 2rq}{p^2} + \frac{r}{p} - \frac{r^2}{p^2} = \frac{r(2q + p - 1)}{p^2} = \frac{rq}{p^2}$。
:::

::: solution exr:gf-branching-compute
1. `Law{0.25, 0.25, 0.5}.Extinction(1e-12, 1000)`返回 0.5；而用测试的种子$n = 100$，`Frequency`设$M = 1000$并运行10000次，返回 0.5026。
2. 用$p_k = e^{-1.5} 1.5^k / k!$为$k < 20$构建分布，其余的概率放在20上。迭代在55步后达到$q = 0.41719$，容差为$10^{-12}$。相同设置下的模拟结果为0.4130。10000次试验中比例的标准差约为$\sqrt{0.42 \cdot 0.58 / 10000} \approx 0.005$，因此差异在一个标准差以内。
3. `Extinction(0, n)`进行$n$步并返回$q_n$。数值$1 - q_n$分别为0.158、0.0194和0.00199，与之对应的是$2/n = 0.2$、0.02和0.002。在临界情形下，$1 - q_n$缓慢降至0，像$2/(\sigma^2 n)$一样；这里$\sigma^2 = 1$。用测试的种子和10000次运行，100代后存活的比例为0.0181，接近$1 - q_{100} = 0.0194$。
:::

::: solution exr:gf-lean-mgf-normal
该定理对分布和点$t$提出假设：

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {X : Ω → ℝ}
    (μ : ℝ) (v : NNReal) (hX : HasLaw X (gaussianReal μ v) P) (t : ℝ) :
    mgf X P t = Real.exp (μ * t + v * t ^ 2 / 2) :=
  mgf_gaussianReal hX t
```

方差$v$属于`NNReal`，是实数$\ge 0$的一种，Lean 在公式中将其转换为$\mathbb{R}$。在$v = 0$处，定律`gaussianReal μ 0`表现为点质量于$\mu$，公式给出$e^{\mu t}$，即常数$\mu$的矩生成函数。本书要求$\sigma > 0$在@def:normal-law中成立，因此Mathlib的陈述稍显更一般。
:::

::: solution exr:gf-binary-branching
1. $G(s) = q + ps^2$和$\mu = 2p$。方程$ps^2 - s + q = 0$的根是$s = 1$和$s = q/p$，因为它们的和是$1/p$，它们的积是$q/p$。
2. 由@thm:extinction-probability可知，$q_{\text{ext}}$是$[0, 1]$中的最小不动点。若$p \le \frac12$，则$q/p \ge 1$，且$[0, 1]$中的最小不动点为1。若$p > \frac12$，则它是$q/p < 1$。两种情形下它都是$\min(1, q/p)$。
3. 对于$p = 0.6$，灭绝概率是$0.4 / 0.6 = \frac23$。到第二代时，它变为$q_2 = G(G(0)) = G(0.4) = 0.4 + 0.6 \cdot 0.16 = 0.496$。
:::

::: solution exr:gf-random-sum-mean
1. $G_S = G_N \circ G_X$，所以$G_S'(s) = G_N'(G_X(s)) \, G_X'(s)$。令$s$增大到1。则$G_X(s) \to 1$，由@prop:gf-pgf-moments得$\mathbb{E}[S] = \mathbb{E}[N] \, \mathbb{E}[X_1]$。
2. $G_S'' = G_N''(G_X) (G_X')^2 + G_N'(G_X) \, G_X''$。取$m = \mathbb{E}[X_1]$，在$s = 1$处得到$\mathbb{E}[S(S - 1)] = \mathbb{E}[N(N - 1)] m^2 + \mathbb{E}[N] \, \mathbb{E}[X_1 (X_1 - 1)]$。由@prop:gf-pgf-moments，
$$ \operatorname{Var}(S) = \mathbb{E}[N(N-1)] m^2 + \mathbb{E}[N] \, \mathbb{E}[X_1(X_1 - 1)] + \mathbb{E}[N] m - \mathbb{E}[N]^2 m^2 . $$
把$\mathbb{E}[N(N-1)] = \operatorname{Var}(N) + \mathbb{E}[N]^2 - \mathbb{E}[N]$和$\mathbb{E}[X_1(X_1 - 1)] = \operatorname{Var}(X_1) + m^2 - m$代入。含$\mathbb{E}[N]^2 m^2$、$\mathbb{E}[N] m^2$和$\mathbb{E}[N] m$的项相互抵消，得到$\operatorname{Var}(S) = \mathbb{E}[N] \operatorname{Var}(X_1) + \operatorname{Var}(N) m^2$。
3. 由$N \sim \operatorname{Poisson}(\lambda)$和$X_i \sim \operatorname{Ber}(p)$得：$\lambda p (1 - p) + \lambda p^2 = \lambda p$，这是$\operatorname{Poisson}(\lambda p)$的方差。
:::

::: hint exr:gf-extinction-markov
1. $\mathbb{P}(Z_n \ge 1) \le \mathbb{E}[Z_n] = \mu^n \to 0$，且$\{Z_n \ge 1\}$递减趋于无灭绝事件。对于灭绝时间$T$，由@prop:tail-formula得$\mathbb{E}[T] = \sum_{n \ge 0} \mathbb{P}(T > n) \le \sum_n \mu^n$。
2. $H(s) = G(s) - s$在$[0, 1)$上有$H(1) = 0$和$H'(s) = G'(s) - 1 < G'(1) - 1 = 0$，因为当$p_k > 0$对某个$k \ge 2$成立时，$G'$严格递增。如果所有$p_k = 0$在$k \ge 2$时都为0，那么$\mu = p_1 < 1$。所以$H$严格递减，且对$s < 1$有$H(s) > 0$。序列$q_n$的极限$q$是一个不动点，因此$q = 1$。
3. $H(1) = 0$且$H'(1) = \mu - 1 > 0$，所以当$s < 1$接近1时$H(s) < 0$。由于$H(0) = p_0 \ge 0$，由@thm:intermediate-value得一个不动点$s_0 < 1$，且因为$G$递增，由归纳法对所有$n$有$q_n \le s_0$。
:::

::: hint exr:gf-mgf-sum
1. 由@thm:mgf-sum-independent，$M_{\bar X}(t) = \mathbb{E}[e^{(t/n)(X_1 + \cdots + X_n)}] = M(t/n)^n$。
2. $\big( e^{\mu t/n + \sigma^2 t^2 / (2n^2)} \big)^n = e^{\mu t + (\sigma^2/n) t^2/2}$，所以$\bar X \sim \mathcal{N}(\mu, \sigma^2/n)$。对于指数分布，$(1 - t/(n\lambda))^{-n}$是$\operatorname{Gamma}(n, n\lambda)$的矩生成函数。
3. $n \log M(t/n) = n \big( mt/n + O(1/n^2) \big) \to mt$，由@thm:mgf-moments和$\log(1 + x) = x + O(x^2)$得出。极限$e^{mt}$是常数$m$的矩生成函数：均值$\bar X$趋近于$m$。第10章证明这一大数定律，第11章用到级数的下一项。
:::

::: hint exr:gf-generation-variance
1. $G_{n+1}'(s) = G_n'(G(s)) \, G'(s)$ 和 $G_{n+1}''(s) = G_n''(G(s)) \, G'(s)^2 + G_n'(G(s)) \, G''(s)$。在 $s = 1$ 处使用 $G_n''(1) = v_n + \mu^{2n} - \mu^n$ 和 $G''(1) = \sigma^2 + \mu^2 - \mu$。
2. 验证该公式满足递推关系且$v_1 = \sigma^2$。
3. $Z_n$以接近1的概率为0，并在一个小事件上很大。均值$1 = \mathbb{E}[Z_n]$来自这些罕见的大值。
:::

::: hint exr:gf-loaded-dice-impossible
这个和函数的 pgf 将是$s^2 a(s) \, b(s) = \frac{1}{11} s^2 (1 + s + \cdots + s^{10})$。对于$s \ne 1$，$1 + s + \cdots + s^{10} = (1 - s^{11})/(1 - s)$，其值不为0，而在$s = 1$处的值是11。因此$a(s) \, b(s)$没有实根。$s^{10}$的系数是$a_5 b_5 = \frac{1}{11} > 0$，所以$a$和$b$都是5次多项式。奇数次的实系数多项式必有实根（@thm:intermediate-value），矛盾。
:::

::: hint exr:gf-sicherman-dice
1. 第一个骰子的 pgf 是$\frac16 (s + 2s^2 + 2s^3 + s^4) = \frac16 s (1 + s)(1 + s + s^2)$，第二个是$\frac16 s (1 + s)(1 + s + s^2)(1 - s + s^2)^2$。它们的乘积是$\big( \frac16 s (1 + s)(1 + s + s^2)(1 - s + s^2) \big)^2$。
2. 每个 pgf 乘以6后，都是四个因子（指数为整数）的乘积。在$s = 1$处取值为6，迫使含有一个因子$1 + s$和一个因子$1 + s + s^2$；点数均为正，又迫使含有一个因子$s$。只有$1 - s + s^2$的指数是自由的，取值为0、1或2。
:::

::: hint exr:gf-family-names
1. $\sum_{k \ge 1} \frac15 (\frac35)^{k-1} = \frac15 \cdot \frac52 = \frac12$。则$G(s) = \frac12 + \frac{s}{5 - 3s}$，且$\mu = G'(1) = \frac{5}{(5 - 3)^2} = \frac54$。
2. $G(s) = s$给出$(5 - 3s)(s - \frac12) = s$，即$6s^2 - 11s + 5 = 0$，其根为$\frac56$和1。所以$q = \frac56$。
3. $q^m = (\frac56)^m$。当$m = 10$时，这约为 0.16。
4. Watson 证明了$q$是$G$的一个不动点，并且他取的是不动点1。@thm:extinction-probability表明$q$是最小的不动点；当$\mu > 1$时，它小于1。
:::
