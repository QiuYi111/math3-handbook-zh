---
title: 答案与解法
---

## 自我检测

::: answer chk:clt-statement
1. 这里$\mu = p$且$\sigma^2 = p(1 - p)$，所以$Z_n = \frac{S_n - np}{\sqrt{np(1 - p)}}$。
2. 总和的均值为 200，标准差为 $2\sqrt{100} = 20$。数值 230 比均值高 $1.5$ 个标准差，因此概率约为 $1 - \Phi(1.5) \approx 0.067$。
3. 若$\sigma^2 = 0$，则每个$X_i$以概率 1 等于$\mu$，所以$S_n - n\mu = 0$，而除以$\sigma\sqrt n$没有定义。此时不存在可描述的随机性。
:::

::: answer chk:clt-distribution
1. 对于$0 \le x < 1$，有$F_n(x) = \frac{\lfloor nx \rfloor}{n}$，且$|F_n(x) - x| \le \frac1n$。对于$x < 0$，两个函数都为 0；对于$x \ge 1$，两个函数都为 1。因此对每个$x$，都有$F_n(x) \to x$，这正是$U$的分布函数。
2. 是的。该极限是连续的，因此@prop:clt-polya适用。直接地，界$|F_n(x) - F(x)| \le \frac1n$对所有$x$同时成立。
3. 首先，$-Z_n \xrightarrow{d} Z$。事实上，$\Phi$是连续的，因此$\mathbb{P}(Z_n < x) \to \Phi(x)$也成立，并且$\mathbb{P}(-Z_n \le y) = 1 - \mathbb{P}(Z_n < -y) \to 1 - \Phi(-y) = \Phi(y)$。然后，由@prop:clt-affine并取$a = 2$和$b = 3$，得到$3 - 2Z_n \xrightarrow{d} 3 + 2Z$，它服从均值为 3、方差为 4 的正态分布。
:::

::: answer chk:clt-de-moivre
1. 这里 $np = 50$ 和 $\sqrt{npq} = 5$，所以 $\mathbb{P}(S = 50) \approx \frac15 \varphi(0) = \frac{1}{5\sqrt{2\pi}} \approx 0.0798$。精确值是 $\binom{100}{50}2^{-100} \approx 0.0796$。
2. 对于$p = \frac12$。余项在这一阶是$\frac{x^3(q - p)}{6\sqrt{npq}}$，且$q - p = 0$。二项分布具有$p = \frac12$，关于其均值对称，如同正态分布。
3. 箱子服从二项分布，均值为 10，标准差为$\sqrt5 \approx 2.24$。区间$10 \pm 1.96 \cdot 2.24 = 10 \pm 4.4$对应箱子取 6 到 14。这些箱子的精确概率是$0.959$。
:::

::: answer chk:clt-mgf-continuity
1. $M_{Z_n}(t) = \frac{n}{2}\int_{-1/n}^{1/n} e^{tx} \, dx = \frac{\sinh(t/n)}{t/n}$，其中$t \ne 0$，而它趋于 1，即常数 0 的矩母函数。所以$Z_n \xrightarrow{d} 0$。
2. 底数为$1 + \frac{c_n}{n}$，其中$c_n = -2 + \frac1n \to -2$，所以极限是$e^{-2}$。
3. $\mathbb{E}[X^2] = \int_1^\infty 3x^{-2} \, dx = 3$是有限的。对每个$t > 0$，当$x \to \infty$时$e^{tx} x^{-4} \to \infty$，所以$\mathbb{E}[e^{tX}] = \infty$。矩母函数仅在$t \le 0$时有限，在 0 附近的一个区间上都不有限。
:::

::: answer chk:clt-mgf-proof
1. 第 2 步用到了独立性：和的矩母函数是各个矩母函数的乘积。同一定律还用来把乘积写成一个函数$M_Y$的幂。
2. $\cosh s = 1 + \frac{s^2}{2} + \frac{s^4}{24} + \cdots$与$s = \frac{t}{\sqrt n}$，$\cosh\frac{t}{\sqrt n} = 1 + \frac{c_n}{n}$与$c_n = \frac{t^2}{2} + \frac{t^4}{24n} + \cdots \to \frac{t^2}{2}$。@lem:clt-exp-limit给出极限$e^{t^2/2}$。
3. @lem:clt-exp-limit需要$c_n \to \frac{t^2}{2}$。如果$\rho$只是有界的，$c_n$可能趋于另一个数或没有极限，幂的极限也可能不同于$e^{t^2/2}$。
:::

::: answer chk:clt-general
1. @thm:clt适用，因为方差是$3 - \frac94 = \frac34$，它是有限的。@thm:clt-mgf不适用，因为该分布在 0 附近没有矩母函数。
2. $s_n^2 = \sum_{k=1}^n k^2 \approx \frac{n^3}{3}$，以及$\sum_{k=1}^n \mathbb{E}|X_k|^3 = \sum k^3 \approx \frac{n^4}{4}$。取$\delta = 1$时，李雅普诺夫条件中的比值约为$\frac{n^4/4}{(n^3/3)^{3/2}} = \frac{3^{3/2}}{4\sqrt n} \to 0$，因此该条件成立。
3. 这里$s_n = 1$，而@eq:clt-lindeberg中的和是$\mathbb{E}[X_1^2 \, \mathbf{1}\{|X_1| > \varepsilon\}]$，是一个固定的正数。该条件不成立。但$\frac{S_n}{s_n} = X_1$恰好服从正态分布。林德伯格条件是定理成立的充分条件，不是必要条件。
:::

::: answer chk:clt-uses
1. 均值为 50，标准差为 5。不做连续性修正时，$\Phi(\frac{40 - 50}{5}) = \Phi(-2) \approx 0.0228$。做连续性修正时，$\Phi(\frac{40.5 - 50}{5}) = \Phi(-1.9) \approx 0.0287$。精确值是$0.0284$。
2. $12.3 \pm 1.96 \cdot \frac{2.0}{\sqrt{400}} = 12.3 \pm 0.196$，所以区间是 $[12.10, 12.50]$。
3. $1.96 \cdot \frac{1}{2\sqrt n} \le 0.01$推出$n \ge 98^2 = 9604$。
:::

::: answer chk:clt-berry-esseen
1. $\rho = \mathbb{E}|U - \frac12|^3 = 2\int_0^{1/2} x^3 \, dx = \frac{1}{32}$，且$\sigma^3 = 12^{-3/2}$。所以$\frac{\rho}{\sigma^3} = \frac{12^{3/2}}{32} \approx 1.299$。
2. 当$n > 47.48^2 \approx 2254.4$时，上界为$\frac{0.4748}{\sqrt n} < 0.01$，因此$n \ge 2255$。
3. 设$Z_n$的分布函数在点$x_0$处跳跃$J$。在$x_0$稍左侧的点，它接近$F_n(x_0-)$，而在$x_0$处它是$F_n(x_0-) + J$。函数$\Phi$是连续的，所以在$x_0$附近，它接近某个数$\Phi(x_0)$。这个数与$F_n(x_0-)$或$F_n(x_0-) + J$至少相差$\frac J2$。
:::

## 练习题

::: solution exr:clt-normal-binomial
均值为 50，标准差为 5。不做连续性修正时，$\mathbb{P}(S \ge 60) \approx 1 - \Phi(2) = 0.02275$。做连续性修正时，$1 - \Phi\big(\frac{59.5 - 50}{5}\big) = 1 - \Phi(1.9) = 0.02872$。误差分别为$0.0057$和$0.0003$，所以连续性修正把误差缩小到原来的二十分之一。
:::

::: solution exr:clt-normal-poisson
均值为 100，标准差为 10。做连续性修正时，$\mathbb{P}(X \le 90) \approx \Phi\big(\frac{90.5 - 100}{10}\big) = \Phi(-0.95) = 0.1711$。不做连续性修正时，$\Phi(-1) = 0.1587$。精确值是$0.1714$。均值为 100 的泊松变量服从 100 个独立、均值为 1 的泊松变量之和的分布；这些变量具有有限方差，因此@thm:clt适用。@ex:clt-poisson-normal通过矩母函数得到相同结果。
:::

::: solution exr:clt-standardize
1. $\mathbb{E}[\overline{U}] = \frac12$和$\operatorname{Var}(\overline{U}) = \frac{1}{12 \cdot 50} = \frac{1}{600}$，因此标准差是$\frac{1}{\sqrt{600}} \approx 0.0408$。
2. $Z_{50} = \sqrt{600}\,(\overline{U} - \frac12)$.
3. $\mathbb{P}(\overline{U} > 0.55) = \mathbb{P}(Z_{50} > 0.05\sqrt{600}) \approx 1 - \Phi(1.225) \approx 0.110$.
:::

::: solution exr:clt-dice-sum
该和的均值为 350，标准差为$\sqrt{100 \cdot 35/12} \approx 17.08$。做连续性修正后，$\mathbb{P}(S \le 330) \approx \Phi\big(\frac{330.5 - 350}{17.08}\big) = \Phi(-1.142) \approx 0.1268$，精确值为$0.12695$。对于上侧 1%，$1 - \Phi(z) = 0.01$给出$z = 2.326$。再由$\mathbb{P}(S \ge c + 1) \approx 1 - \Phi\big(\frac{c + 0.5 - 350}{17.08}\big) = 0.01$得到$c + 0.5 \approx 389.7$，所以$c \approx 389$。
:::

::: solution exr:clt-uniform-twelve
1. $\mathbb{E}[W] = 12 \cdot \frac12 - 6 = 0$，且$\operatorname{Var}(W) = 12 \cdot \frac{1}{12} = 1$由@thm:variance-of-sum得到。
2. $W = \frac{1}{\sqrt{12}}(Y_1 + \cdots + Y_{12})$，其中$Y_i$相互独立，均值为 0，方差为 1。在$\mathbb{E}[(Y_1 + \cdots + Y_{12})^4]$中，只有$Y_i^4$和$Y_i^2 Y_j^2$这两类项的均值不为 0。第一类有 12 项，第二类有$3 \cdot 12 \cdot 11$项。所以$\mathbb{E}[W^4] = \frac{12 \cdot \frac95 + 396}{144} = 2.9$，略小于 3。$W$的尾部比正态分布的尾部更轻。
3. $|W| \le 6$总是成立，所以$\mathbb{P}(|W| > 6) = 0$。正态分布给出$2 \cdot 10^{-9}$。在中心附近，$W$近似得很好，但它没有延伸很远的尾部。用$W$模拟稀有事件时，将永远看不到这些事件。第 13 章给出了精确的方法。
:::

::: solution exr:clt-monte-carlo-samples
1. $\mathbb{E}[e^U] = e - 1$和$\mathbb{E}[e^{2U}] = \frac{e^2 - 1}{2}$，所以$\operatorname{Var}(e^U) = \frac{e^2 - 1}{2} - (e - 1)^2 \approx 0.2420$，和$\sigma \approx 0.492$。
2. $1.96 \cdot \frac{0.492}{\sqrt n} \le 0.001$近似给出$n \ge 930{,}000$。
3. 霍夫丁不等式要求$2e^{-2n\varepsilon^2/(e - 1)^2} \le 0.05$，所以$n \ge \frac{(e - 1)^2 \ln 40}{2 \cdot 10^{-6}} \approx 5.45$百万，几乎多出六倍。
:::

::: solution exr:clt-poll-small-p
函数$p(1 - p)$在$[0, \frac12]$上递增，所以对于$p \le 0.1$，有$p(1 - p) \le 0.09$。条件$1.96\sqrt{0.09/n} \le 0.03$推出$n \ge \frac{1.96^2 \cdot 0.09}{0.0009} = 384.2$，因此 385 人足够。不知道$p \le 0.1$时，对@ex:clt-poll的调查需要 1068 人。知道一些关于$p$的知识，可以节省近三分之二的样本。
:::

::: solution exr:clt-sample-sd
展开平方：$\sum_i (X_i - \overline{X}_n)^2 = \sum_i X_i^2 - 2\overline{X}_n \sum_i X_i + n\overline{X}_n^2 = \sum_i X_i^2 - n\overline{X}_n^2$。除以$n - 1$得到公式。变量$X_i^2$相互独立同分布，具有有限均值$\sigma^2 + \mu^2$，因此$\frac1n\sum X_i^2 \to \sigma^2 + \mu^2$几乎必然成立（由强定律）。同时$\overline{X}_n \to \mu$也几乎必然成立。两者在概率为0的事件外成立，因为两个此类事件的并集的概率为0。在那里，$s_n^2 \to 1 \cdot (\sigma^2 + \mu^2 - \mu^2) = \sigma^2$，且$s_n \to \sigma$，因为平方根是连续函数。
:::

::: solution exr:clt-maximum-uniform
对于$x \ge 0$和$n > x$，由@prop:elem-exp-limit得$\mathbb{P}(n(1 - M_n) > x) = \mathbb{P}(M_n < 1 - \frac xn) = (1 - \frac xn)^n \to e^{-x}$。所以$\mathbb{P}(n(1 - M_n) \le x) \to 1 - e^{-x}$对$x \ge 0$成立，而在$x < 0$时两边都是 0。这是均值为 1 的指数分布。对于$n = 1000$，$\mathbb{P}(M_{1000} < 0.999) = \mathbb{P}(1000(1 - M_{1000}) > 1) \approx e^{-1} \approx 0.368$。精确值为$0.999^{1000} \approx 0.3677$。
:::

::: solution exr:clt-galton
该包的测试 `TestBoardHundredRows` 使用种子 $(2026, 2)$ 实现。

1. 50 号箱中有 7975 个球。其均值为 $7958.9$，局部极限定理给出 $100000 \cdot \frac{\varphi(0)}{5} = 7978.8$。计数的标准差约为 $\sqrt{7958.9 \cdot 0.92} \approx 86$，所以该计数完全在随机波动范围内。
2. 31 号到 69 号箱的期望频数至少为 5，共有 39 个这样的箱。该统计量为$32.23$。对于正确的板，其均值约为 38，所以该数值是正常的。
3. 在$k \le 29$和$k \ge 71$的箱子共 60 个，其期望频数都低于 1。0 号箱的概率为$2^{-100} \approx 7.9 \cdot 10^{-31}$，所以平均要等$2^{100} \approx 1.3 \cdot 10^{30}$个球。
:::

::: solution exr:clt-sup-distance
该包的测试`TestBernoulliTenth`用种子$(2026, 300)$、$(2026, 301)$和$(2026, 302)$执行。它得到$D_n = 0.2353$、$0.0822$和$0.0284$，因此$\sqrt n \, D_n = 0.744$、$0.822$和$0.897$。这三个值都低于 Berry-Esseen 值$1.298$。在$n = 1000$处的精确距离为$\frac{0.841}{\sqrt{1000}} = 0.0266$。10 万个副本的经验分布函数与真实分布函数最多相差约$0.003$，而上确界正是在最坏点捕捉到了这种随机波动。因此，这个估计值略偏大。
:::

::: solution exr:clt-lean
本题的条件与 Mathlib 定理一致，因此证明只需一行：

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example {Ω Ω' : Type*} [MeasurableSpace Ω] [MeasurableSpace Ω']
    {P : Measure Ω} [IsProbabilityMeasure P] {P' : Measure Ω'} [IsProbabilityMeasure P']
    (X : ℕ → Ω → ℝ) (Y : Ω' → ℝ)
    (hY : HasLaw Y (gaussianReal 0 Var[X 0; P].toNNReal) P')
    (hX : MemLp (X 0) 2 P) (hindep : iIndepFun X P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    TendstoInDistribution (fun n ω ↦ (√n)⁻¹ * (∑ k ∈ Finset.range n, X k ω - n * P[X 0]))
      atTop Y (fun _ ↦ P) P' :=
  tendstoInDistribution_inv_sqrt_mul_sum_sub hY hX hindep hident
```

极限`Y`的方差为$\sigma^2$，而不是 1，所以不除以$\sigma$。@thm:clt的标准化和是本题结论中序列的$\frac1\sigma$倍。由@prop:clt-affine（取$a_n = \frac1\sigma$和$b_n = 0$），它依分布收敛于$\frac{Y}{\sigma}$，即标准正态分布。条件`MemLp (X 0) 2 P`说明$\mathbb{E}[X_0^2] < \infty$，即方差有限。
:::

::: solution exr:clt-berry-esseen-n
对于一枚骰子，$\frac{\rho}{\sigma^3} = 1.280$，由$\frac{0.4748 \cdot 1.280}{\sqrt n} < 0.01$得$n \ge 3693$。对于参数$p = 0.1$的伯努利分布，比值为$2.733$，因此$n \ge 16{,}843$。对于公平硬币，$\frac{0.399}{\sqrt n} < 0.01$给出$n \ge 1592$，而界限要求$n \ge 2255$。对于硬币，这个界限在$n$上只多浪费了$1.4$倍的因子。
:::

::: hint exr:clt-fixed-point
1. $\frac{W + W'}{\sqrt2}$的矩生成函数为$M(\frac{t}{\sqrt2})^2$，由@thm:mgf-sum-independent得到。将恒等式$k$次。
2. 如同@eq:clt-mgf-taylor，$M(s) = 1 + \frac{s^2}{2} + o(s^2)$。当$n = 2^k$时，由@lem:clt-exp-limit得$M(\frac{t}{\sqrt n})^n \to e^{t^2/2}$，而对每个$k$，左边是$M(t)$。最后由@thm:mgf-uniqueness和@prop:mgf-normal完成。
:::

::: hint exr:clt-de-moivre-full
1. 将$\binom{2m}{m + d} / \binom{2m}{m}$写成阶乘的商，并约分。
2. $\ln\frac{m - j + 1}{m + j} = \ln\big(1 - \frac{2j - 1}{m + j}\big)$，即对$j \le d$有$-\frac{2j - 1}{m} + O\big(\frac{d^2}{m^2}\big)$。$2j - 1$对$j = 1, \ldots, d$求和得$d^2$，且$\frac{d^2}{m} = \frac{2d^2}{n}$。误差相加为$O(\frac{d^3}{m^2})$，它趋于 0。
3. 由@thm:stirling得$\binom{2m}{m} 4^{-m} \sim \frac{1}{\sqrt{\pi m}}$。将两部分合并，并与$\frac{2}{\sqrt n}\varphi\big(\frac{2d}{\sqrt n}\big)$比较。
:::

::: hint exr:clt-gamma
写出$(n - 1)! = \frac{n!}{n}$，并用斯特林公式处理$n!$。令$x = n + \sqrt n z$，则$\ln(x^{n-1}e^{-x}) = (n - 1)\ln n + (n - 1)\ln(1 + \frac{z}{\sqrt n}) - n - \sqrt n z$。展开$\ln(1 + u) = u - \frac{u^2}{2} + O(u^3)$；阶为$\sqrt n$的项相互抵消，剩下$-\frac{z^2}{2}$。求峰值时，令$(n - 1)\ln x - x$的导数为 0。
:::

::: hint exr:clt-cauchy
1. 标准柯西分布满足$\mathbb{P}(|X| \le 1) = \frac{2}{\pi}\arctan 1 = \frac12$。
2. $\mathbb{P}(|\sqrt n \, \overline{X}_n| \le a) = \frac2\pi \arctan\frac{a}{\sqrt n} \to 0$。如果极限$W$存在，那么对每个这样的$a$，在连续点$\pm a$处有$\mathbb{P}(-a < W \le a) = 0$，这是不可能的。
3. $a_n = n$: $\frac{S_n}{n} = \overline{X}_n$对每个$n$都是标准柯西分布。
:::

::: hint exr:clt-lindeberg
1. 在此事件上，$\frac{|X_k - \mu_k|}{\varepsilon s_n} > 1$，所以$(X_k - \mu_k)^2 \le \frac{|X_k - \mu_k|^{2+\delta}}{(\varepsilon s_n)^{\delta}}$。对$k$求和，再除以$s_n^2$。
2. 将 $\sigma_k^2 = \mathbb{E}[(X_k - \mu_k)^2]$ 按事件 $|X_k - \mu_k| \le \varepsilon s_n$ 和 $|X_k - \mu_k| > \varepsilon s_n$ 分拆。第一部分至多为 $\varepsilon^2 s_n^2$。
3. 对$k \le n$有$|X_k| \le n^a$，且$s_n^2 = \frac13 \sum_{k \le n} k^{2a} \ge c \, n^{2a+1}$。所以$\frac{n^a}{s_n} \to 0$，从而当$n$很大时指示函数为零。
4. $\frac{\sigma_n^2}{s_n^2} \to \frac34$。和$S_n$以相等的概率取$2^n$个值$\pm 2 \pm 4 \pm \cdots \pm 2^n$，这些值等距分布。$\frac{S_n}{s_n}$的极限在$[-\sqrt3, \sqrt3]$上均匀分布，而不是正态分布。
:::
