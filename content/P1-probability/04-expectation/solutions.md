---
title: 答案与解法
---

## 检查你自己

::: answer chk:exp-discrete
1. $\mathbb{E}[X] = -1 \cdot 0.3 + 0 \cdot 0.5 + 2 \cdot 0.2 = 0.1$.
2. 收益为$998$，概率为$0.001$；否则为$-2$，所以期望收益为$1000 \cdot 0.001 - 2 = -1$欧元。
3. 第$\sum_n n \cdot \frac{6}{\pi^2 n^2} = \frac{6}{\pi^2} \sum_n \frac1n = \infty$题，由@prop:harmonic-diverges得出。因此$\mathbb{E}[X] = \infty$。
:::

::: answer chk:exp-densities
1. 密度在有界区间上有界，所以均值存在。被积函数$\frac32 x^3$是奇函数，所以$\mathbb{E}[X] = 0$。
2. $\int_1^\infty x (a - 1) x^{-a} \, dx = (a - 1) \int_1^\infty x^{1 - a} \, dx$有限，当且仅当$a > 2$，此时均值为$\frac{a - 1}{a - 2}$。
3. $|x| f(x)$的积分发散，因为$x f(x)$的衰减与$\frac{1}{\pi x}$同阶；两半都无穷大时，对称性无济于事。
:::

::: answer chk:exp-general
1. $\psi_1(1.7) = \min(1, 1.5) = 1$，$\psi_2(1.7) = \min(2, \frac64) = 1.5$和$\psi_3(1.7) = \min(3, \frac{13}{8}) = 1.625$。
2. 否：$\mathbb{E}[|X|] = 3 + \infty = \infty$。由@def:expectation-general可知，它没有期望；不过可以称其值为$-\infty$。
3. $\mathbb{E}[W] = \frac13 \cdot 0 + \frac23 \cdot 1 = \frac23$，证明方法与@ex:exp-general-bus相同。
:::

::: answer chk:exp-linearity
1. 从结果来看：和 $2, \ldots, 12$ 与频数 $1, 2, \ldots, 6, \ldots, 1$ 相乘得到 $\frac{252}{36} = 7$。由线性性质得：$3.5 + 3.5 = 7$。
2. 设$I_k$为骰子$k$出现六点的指示变量。则期望值为$10 \cdot \frac16 = \frac53$。
3. $\mathbb{E}[1/X] = \frac13 (1 + \frac12 + \frac13) = \frac{11}{18} \approx 0.61$，和$1 / \mathbb{E}[X] = \frac12$。前者较大。
:::

::: answer chk:exp-variance
1. 平均数是 5，且$(X - 5)^2 = 25$恒成立，所以$\operatorname{Var}(X) = 25$和$\sigma = 5$。
2. 平均值是 $\frac95 \cdot 20 + 32 = 68$华氏度，标准差是 $\frac95 \cdot 5 = 9$华氏度。
3. $\mathbb{E}[X(X - 1)] + \mathbb{E}[X] = \mathbb{E}[X^2]$由线性性质。减去$\mathbb{E}[X]^2$，并使用@prop:variance-formula。
:::

::: answer chk:exp-inequalities
1. $\mathbb{P}(T \ge 120) \le \frac{60}{120} = \frac12$.
2. $\mathbb{P}(|X - 50| \ge 10) \le \frac{25}{100} = \frac14$，所以$\mathbb{P}(40 < X < 60) \ge \frac34$。
3. 证明使用了$a \mathbf{1}_A \le X$，它在$X < 0$处失效。对于$X = \pm 1$，各概率相等，$\mathbb{P}(X \ge 1) = \frac12$，但$\mathbb{E}[X] / 1 = 0$。
:::

::: answer chk:exp-jensen
1. 平方根在$(0, \infty)$上是凹函数，因此$\mathbb{E}[\sqrt X] \le \sqrt{\mathbb{E}[X]}$（其中$X > 0$；取值为 0 的情形由$[0, \infty)$同理可得）。
2. $\varphi(\mathbb{E}[X]) = 2.5^2 = 6.25$ 和 $\mathbb{E}[X^2] = \frac{1 + 4 + 9 + 16}{4} = 7.5$。
3. 当$m = 2$时，$c = 1$；当$m = -1$时，$c = -1$。当$m = 0$时，每个$c \in [-1, 1]$都成立。
:::

::: answer chk:exp-tail
1. $\mathbb{P}(X \ge n) = \frac{7 - n}{6}$，其中$n = 1, \ldots, 6$，所以$\mathbb{E}[X] = \frac{6 + 5 + 4 + 3 + 2 + 1}{6} = 3.5$。
2. $\mathbb{E}[X] = \int_0^\infty (1 + x)^{-2} \, dx = 1$。当指数为 1 时，$\int_0^\infty (1 + x)^{-1} \, dx = \infty$，所以均值无穷大。
3. $\sum_{n=1}^{20} 1 + 2^{20} \cdot \mathbb{P}(N > 20) = 20 + 1 = 21$欧元。
:::

## 练习

::: solution exr:exp-means-variances
1. $\mathbb{E}[X] = \frac1n \cdot \frac{n(n + 1)}{2} = \frac{n + 1}{2}$和$\mathbb{E}[X^2] = \frac{(n + 1)(2n + 1)}{6}$。所以
$$ \operatorname{Var}(X) = \frac{(n + 1)(2n + 1)}{6} - \frac{(n + 1)^2}{4} = \frac{(n + 1)\big(2(2n + 1) - 3(n + 1)\big)}{12} = \frac{n^2 - 1}{12} . $$
当$n = 6$时，这就是$\frac{35}{12}$，与@ex:exp-variance-examples相同。
2. $\mathbb{E}[X] = \int_0^1 3x^3 \, dx = \frac34$ 和 $\mathbb{E}[X^2] = \int_0^1 3x^4 \, dx = \frac35$，所以 $\operatorname{Var}(X) = \frac35 - \frac{9}{16} = \frac{3}{80}$。
3. $\mathbb{E}[X] = -\frac14 + \frac14 = 0$ 和 $\operatorname{Var}(X) = \mathbb{E}[X^2] = \frac14 + \frac14 = \frac12$。
:::

::: solution exr:exp-lotus-compute
在$[0, 2]$上，密度为$\frac12$。

- $\mathbb{E}[X^3] = \frac12 \int_0^2 x^3 \, dx = \frac12 \cdot 4 = 2$，对比$1^3 = 1$。
- $\mathbb{E}[e^X] = \frac12 \int_0^2 e^x \, dx = \frac{e^2 - 1}{2} \approx 3.19$，对比$e \approx 2.72$。
- $\mathbb{E}\big[\frac{1}{1 + X}\big] = \frac12 \int_0^2 \frac{dx}{1 + x} = \frac{\ln 3}{2} \approx 0.55$，对比$\frac12$。

每种情况下，函数的平均值都更大。这三个函数在$[0, 2]$上都是凸函数，@thm:jensen解释了这一点。
:::

::: solution exr:exp-indicators
1. $\mathbf{1}_A$只取 0 和 1 两个值，且$0^k = 0$，$1^k = 1$。因此$\mathbf{1}_A^k = \mathbf{1}_A$，其均值为$\mathbb{P}(A)$。
2. $\operatorname{Var}(\mathbf{1}_A) = p(1 - p)$与$p = \mathbb{P}(A)$。这是一条顶点在$p = \frac12$处取得最大值$\frac14$的抛物线。
3. 每个恒等式的两边都是 0 或 1；检查结果在或不在$A$、在或不在$B$的四种情况。线性性给出$\mathbb{E}[\mathbf{1}_A \mathbf{1}_B] = \mathbb{P}(A \cap B)$和$\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$，即@thm:probability-properties这条规则。
:::

::: solution exr:exp-markov-chebyshev
1. $\mathbb{P}(X \ge 20) \le \frac{5}{20} = \frac14$.
2. $X \ge 20$蕴含$|X - 5| \ge 15$，所以$\mathbb{P}(X \ge 20) \le \frac{4}{225} \approx 0.018$。
3. $\mathbb{P}(|X - 5| \ge 4) \le \frac{4}{16} = \frac14$，且$\{1 < X < 9\}$是$\{|X - 5| \ge 4\}$的补集。所以$\mathbb{P}(1 < X < 9) \ge \frac34$。
:::

::: solution exr:exp-geometric-tail
1. $N \ge n$表示前$n - 1$次抛掷都是反面，因此$\mathbb{P}(N \ge n) = (1 - q)^{n - 1}$。由@prop:tail-formula可得$\mathbb{E}[N] = \sum_{n \ge 1} (1 - q)^{n - 1} = \frac{1}{1 - (1 - q)} = \frac1q$。
2. $\min(N, m) \ge n$成立，当且仅当$N \ge n$且$n \le m$。所以
$$ \mathbb{E}[\min(N, m)] = \sum_{n=1}^{m} (1 - q)^{n - 1} = \frac{1 - (1 - q)^m}{q} . $$
3. 对于$q = \frac12$，平均数是$2(1 - 2^{-m})$，且$\mathbb{E}[N] = 2$。我们需要$1 - 2^{-m} \ge 0.99$，即$2^m \ge 100$，所以$m \ge 7$。
:::

::: solution exr:exp-affine-variance
1. 设$\mu = \mathbb{E}[X]$。由线性性，$\mathbb{E}[aX + b] = a\mu + b$，所以$(aX + b) - (a\mu + b) = a(X - \mu)$。再由线性性，$\operatorname{Var}(aX + b) = \mathbb{E}[a^2 (X - \mu)^2] = a^2 \operatorname{Var}(X)$。
2. $aX + b$的标准差是$10a$，因此$a = 1.5$。平均值是$1.5 \cdot 50 + b = 100$，因此$b = 25$。
3. $\mathbb{E}[Z] = (\mu - \mu)/\sigma_X = 0$；由第一部分，取$a = 1/\sigma_X$和$b = -\mu/\sigma_X$，可得$\operatorname{Var}(Z) = \operatorname{Var}(X)/\sigma_X^2 = 1$。
:::

::: solution exr:exp-empty-boxes
1. 设$I_k$为事件“盒子$k$是空的”的指示变量。每个球未落入盒子$k$的概率为$1 - \frac1n$，且各球相互独立，因此$\mathbb{P}(I_k = 1) = (1 - \frac1n)^n$。由线性性，空盒子的期望个数为$n (1 - \frac1n)^n$。
2. $\ln\big((1 - \frac1n)^n\big) = n \ln(1 - \frac1n) = -\frac{\ln(1 - 1/n)}{-1/n} \to -1$，因为$\ln$在 1 处的导数为 1。由$\exp$的连续性，$(1 - \frac1n)^n \to e^{-1}$。所以约有$37\%$的盒子是空的。
3. 盒子$k$恰好有一个球，当且仅当$n$个球中有一个落入该盒，其余$n - 1$个球都没落入：其概率为$n \cdot \frac1n (1 - \frac1n)^{n-1} = (1 - \frac1n)^{n-1}$。期望个数为$n(1 - \frac1n)^{n-1}$，也约为$\frac{n}{e}$。
:::

::: solution exr:exp-best-constant
1. 写$X - c = (X - \mu) + (\mu - c)$并展开：
$$ \mathbb{E}[(X - c)^2] = \mathbb{E}[(X - \mu)^2] + 2(\mu - c) \, \mathbb{E}[X - \mu] + (\mu - c)^2 = \operatorname{Var}(X) + (\mu - c)^2 , $$
因为 $\mathbb{E}[X - \mu] = 0$。
2. $(\mu - c)^2$这一项至少为 0，且仅当$c = \mu$时才为 0。所以$c = \mu$使均方误差最小，该误差为$\operatorname{Var}(X)$。
3. $\mu = 2$和$\operatorname{Var}(X) = \frac{4 + 1 + 9}{3} = \frac{14}{3}$。猜测1得到$\frac{14}{3} + 1 = \frac{17}{3}$，其值更大。
:::

::: solution exr:exp-exponential-moments
对于$k = 0$，两边都等于1。令$k \ge 1$。分部积分得到
$$ \int_0^b x^k \lambda e^{-\lambda x} \, dx = \Big[-x^k e^{-\lambda x}\Big]_0^b + k \int_0^b x^{k-1} e^{-\lambda x} \, dx . $$
当$b \to \infty$时，边界项$-b^k e^{-\lambda b}$趋于 0。因此$\mathbb{E}[X^k] = \frac{k}{\lambda} \mathbb{E}[X^{k-1}]$，由归纳法得$\mathbb{E}[X^k] = \frac{k}{\lambda} \cdot \frac{(k-1)!}{\lambda^{k-1}} = \frac{k!}{\lambda^k}$。

利用$m = \frac1\lambda$和线性性质，
$$ \mathbb{E}[(X - m)^3] = \mathbb{E}[X^3] - 3m \, \mathbb{E}[X^2] + 3m^2 \, \mathbb{E}[X] - m^3 = \frac{6 - 6 + 3 - 1}{\lambda^3} = \frac{2}{\lambda^3} . $$
它是正的：指数律在右侧有长尾。
:::

::: solution exr:exp-running-means
1. 对于每一个$x$，$\tan(\pi(u - \frac12)) \le x$恰好成立当且仅当$u \le \frac12 + \frac1\pi \arctan x$，因为$\tan$在$(-\frac\pi2, \frac\pi2)$上是递增的。因此，分布函数是$\frac12 + \frac1\pi \arctan x$。其导数是$\frac{1}{\pi(1 + x^2)}$，即柯西密度。
2. 程序包中的函数`Means`计算滑动均值。测试`TestTable`对种子$(2026, 4)$输出它们，并给出@sec:exp-densities的表格。正态那一列趋于 0。柯西那一列不收敛。
3. 函数 `FarFraction` 执行运行。使用种子 $(2026, 4)$，400 次柯西分布运行中有 197 次、400 次正态分布运行中没有一次超出 $[-1, 1]$。1000 个标准柯西分布样本的均值服从标准柯西分布，因此其超出 $[-1, 1]$ 的概率为 $1 - \frac2\pi \arctan 1 = \frac12$，197 接近 200。1000 个正态样本的均值具有标准差 $\frac{1}{\sqrt{1000}} \approx 0.03$。根据切比雪夫不等式，其超出 $[-1, 1]$ 的概率最多为 $0.001$，因此在 400 次运行中，我们期望最多 $0.4$ 次超出。
:::

::: solution exr:exp-lean-chebyshev
Mathlib中的定理有如下陈述：

```lean
theorem ProbabilityTheory.meas_ge_le_variance_div_sq {Ω : Type*} {mΩ : MeasurableSpace Ω}
    {μ : Measure Ω} [IsFiniteMeasure μ] {X : Ω → ℝ} (hX : MemLp X 2 μ) {c : ℝ} (hc : 0 < c) :
    μ {ω | c ≤ |X ω - μ[X]|} ≤ ENNReal.ofReal (variance X μ / c ^ 2)
```

一个概率测度是有限测度，因此实例`IsFiniteMeasure P`来自`IsProbabilityMeasure P`，证明仅需一行：

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : Ω → ℝ) (hX : MemLp X 2 P) (t : ℝ) (ht : 0 < t) :
    P {ω | t ≤ |X ω - P[X]|} ≤ ENNReal.ofReal (variance X P / t ^ 2) :=
  meas_ge_le_variance_div_sq hX ht
```

集合的测度是$[0, \infty]$中的值，所以这个界被包在`ENNReal.ofReal`中。该定理不要求集合可测，原因见第 1 章 Lean 注释。
:::

::: hint exr:exp-jensen-cases
1. 取@lem:exp-supporting-line在$m = \mathbb{E}[X]$处的支撑线$\varphi(m) + c(x - m)$，它位于$I$中，如@thm:jensen的证明所示。将$\varphi(x) \ge \varphi(m) + c(x - m)$乘以$p_X(x)$，再对$x$求和；级数绝对收敛。
2. 同样，用$f_X(x) \, dx$代替$p_X(x)$，并使用反常积分。
3. 当$\varphi$严格凸时，不等式$\varphi(x) \ge \varphi(m) + c(x - m)$在$x \ne m$处严格成立。若$\mathbb{P}(X \ne m) > 0$，则差$\varphi(X) - \varphi(m) - c(X - m) \ge 0$以正概率为正，所以它的期望为正（对差至少为$\frac1n$的事件，利用概率的连续性）。
:::

::: hint exr:exp-cauchy-no-mean
1. 被积函数是奇函数。
2. 由第一部分得$\int_{-b}^{2b} = \int_{b}^{2b}$，以及$\int_b^{2b} \frac{x \, dx}{\pi(1 + x^2)} = \frac{1}{2\pi} \ln \frac{1 + 4b^2}{1 + b^2}$。
3. 用端点$-b$和$kb$对常数$k > 0$求积分，得到$\frac{\ln k}{\pi}$；取$k = e^{\pi L}$。
4. $|x|^r f(x)$在 0 附近有界，且按$|x|^{r - 2}$衰减，并且$r - 2 < -1$。
:::

::: hint exr:exp-lyapunov
把$Y = |X|^r \ge 0$和$p = s/r > 1$放在一起；函数$y^p$在$[0, \infty)$上是凸函数。Jensen 不等式给出$\mathbb{E}[Y]^p \le \mathbb{E}[Y^p] = \mathbb{E}[|X|^s]$。支撑线论证也适用于$[0, \infty)$，也可以对$Y + \varepsilon$应用 Jensen 不等式并令$\varepsilon \to 0$。两边取$1/s$次幂。
:::

::: hint exr:exp-tail-moments
1. $k^2 = \sum_{n=1}^{k} (2n - 1)$. 写出 $\mathbb{E}[N^2] = \sum_k k^2 p(k)$，并像 @prop:tail-formula 的证明一样交换非负双重求和的顺序。
2. 像在@prop:tail-formula第 2 部分的证明中那样做分部积分，用$-x^k (1 - F(x))$代替$-x(1 - F(x))$。
3. $\mathbb{E}[N^2] = \sum_n (2n - 1)(1 - q)^{n-1} = \frac{2 - q}{q^2}$，所以 $\operatorname{Var}(N) = \frac{1 - q}{q^2}$。
:::

::: hint exr:exp-st-petersburg
1. 由@sec:exp-tail得$\mathbb{P}(Y > b) \le \frac2b$，且并界给出最多为$\frac{2n}{b_n} = \frac{2}{\log_2 n}$。
2. 截断收益保留了满足$2^k \le b_n$的抛掷，每次使均值增加 1，使$\mathbb{E}[Y'^2]$增加$2^k$。几何级数求和得到$\mathbb{E}[Y'^2] \le 2 b_n$。
3. $\operatorname{Var}(S_n') \le 2 n b_n$，所以 $\mathbb{P}(|S_n' - n \mathbb{E}[Y']| > \varepsilon b_n) \le \frac{2}{\varepsilon^2 \log_2 n}$。也 $n \mathbb{E}[Y'] / b_n \to 1$，且 $S_n = S_n'$位于第一部分事件之外。这是费勒[@feller1945]的方法。
4. 每款 $n$ 游戏以 $\log_2 n$ 欧元的价格出售是合理的，因为总收益与总价格之比在概率意义上趋于 1。合理的价格随着游戏数量的增加而增长。
:::
