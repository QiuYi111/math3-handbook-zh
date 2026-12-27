---
title: 答案与解法
---

## 自测

::: answer chk:pest-models
1. 数据是出现正面的次数$X$，共$\mathcal{X} = \{0, 1, \dots, 20\}$次。模型是$\{\operatorname{Bin}(20, p) : p \in [0, 1]\}$，因此$\theta = p$和$\Theta = [0, 1]$。
2. 否：$\theta$和$-\theta$给出相同的分布$\mathcal{N}(\theta^2, 1)$。在$[0, \infty)$上，映射$\theta \mapsto \theta^2$是一对一的，因此模型是可识别的。
3. $\frac{nM}{k} = \frac{600}{7} \approx 85.7$不是整数，所以概率在$N = 85$（即整数部分）处最大。
:::

::: answer chk:pest-estimators
1. $E \frac{X_1 + 3X_2}{4} = \frac{\mu + 3\mu}{4} = \mu$，因此它是无偏的。其方差为$\frac{1 + 9}{16}\sigma^2 = 0.625\,\sigma^2$，大于$\bar X_2$的方差$0.5\,\sigma^2$。
2. $0.2^2 + 0.3^2 = 0.13$，由@thm:pest-bias-variance得出。
3. $M = 41$和$n = 3$得出$\frac43 \cdot 41 - 1 \approx 53.7$。均值是$\frac{73}{3}$，所以$2\bar X - 1 \approx 47.7$。
:::

::: answer chk:pest-consistency
1. 不，除非$X_1$是常数。概率$P(|X_1 - \mu| > \varepsilon)$与$n$无关，因此不会趋于0。
2. 由弱大数定律，$\bar X_n \to p$依概率成立；$h(u) = u(1 - u)$是连续的，因此由@lem:pest-continuous-map可得$\bar X_n(1 - \bar X_n) \to p(1 - p)$。
3. 偏差是 $-\frac{3\mu}{n+3} + \frac5n \to 0$，方差是 $\frac{n^2}{(n+3)^2} \cdot \frac{\sigma^2}{n} \to 0$。应用 @prop:pest-mse-consistent。
:::

::: answer chk:pest-moments
1. $\frac{1}{\hat p} = \bar X_n$，所以 $\hat p = \frac{1}{\bar X_n}$。
2. $\frac{\hat\alpha}{\hat\alpha + 1} = \bar X_n$给出$\hat\alpha = \frac{\bar X_n}{1 - \bar X_n}$。
3. 每毫米$\hat\alpha = \frac{9}{4.5} = 2$和$\hat\beta = \frac{3}{4.5} \approx 0.67$。
:::

::: answer chk:pest-sufficiency
1. $P_p(X = (1, 0) \mid X_1 = 1) = P_p(X_2 = 0) = 1 - p$，这取决于$p$。因此$X_1$不是充分统计量。
2. $\prod_i (1 - p)^{x_i - 1} p = p^n (1 - p)^{\sum_i x_i - n}$，所以 $\sum_i X_i$是充分的。
3. 联合密度是$(2\pi\sigma^2)^{-n/2} \exp\big( -\frac{1}{2\sigma^2} \sum_i (x_i - \mu)^2 \big)$，所以$\sum_i (X_i - \mu)^2$是充分的。
:::

::: answer chk:pest-exponential-families
1. 所以$(1 - p)^{k-1} p = \exp\big( k \ln(1 - p) + \ln\frac{p}{1-p} \big)$。于是$T(k) = k$，在$\{1, 2, \dots\}$上$h = 1$，$\eta = \ln(1 - p) < 0$，并且$A(\eta) = \ln\frac{1-p}{p} = \eta - \ln(1 - e^\eta)$。
2. $A'(\eta) = \frac{e^\eta}{1 + e^\eta} = p$ 和 $A''(\eta) = \frac{e^\eta}{(1 + e^\eta)^2} = p(1 - p)$。
3. 是。密度是$\frac{1}{\sqrt{2\pi}} \exp\big( \frac x\theta - \frac{x^2}{2\theta^2} - \frac12 - \ln\theta \big)$，其中$T(x) = (x, x^2)$，$\eta = (\frac1\theta, -\frac{1}{2\theta^2})$。自然参数沿着一条曲线取值，而不是在$\mathbb{R}^2$的一个开集上取值。
:::

::: answer chk:pest-rao-blackwell
1. 由对称性，$E(X_i \mid T)$对每个$i$都相同，且$n$的值相加等于$E(T \mid T) = T$。所以$E(X_1 \mid T) = \frac Tn = \bar X_n$。
2. $E_p T(T - 1) = \operatorname{Var} T + (E T)^2 - E T = np(1 - p) + n^2 p^2 - np = n(n - 1)p^2$。由指数族的相关结果，统计量$T$是完备充分统计量，因此可以应用@thm:pest-lehmann-scheffe。
3. $0.9^4 \approx 0.656$ 和 $e^{-0.4} \approx 0.670$。
:::

::: answer chk:pest-comparison
1. $0.81 + 0.01\,\theta^2 < 1$，当且仅当$|\theta| < \sqrt{19} \approx 4.36$。
2. 约需$101 \cdot \frac2\pi \approx 64$个观测值。
3. $f(0) = \frac14$，所以效率是$4 \cdot \frac{1}{16} \cdot \frac{\pi^2}{3} = \frac{\pi^2}{12} \approx 0.82$。
:::

## 练习题

::: solution exr:pest-three-biases
1. $T_1$和$T_2$是无偏的，方差分别为$\sigma^2$和$\frac{\sigma^2}{2}$。$T_3 = \frac{n}{n+1}\bar X_n$的期望值为$\frac{n}{n+1}\mu$，因此偏差为$-\frac{\mu}{n+1}$，方差为$\frac{n\sigma^2}{(n+1)^2}$。
2. 均方误差分别为$\sigma^2$、$\frac{\sigma^2}{2}$、$\frac{n\sigma^2 + \mu^2}{(n+1)^2}$和$\frac{\sigma^2}{n}$，对应$\bar X_n$。
3. 取$n = 9$和$\sigma = 1$时，$T_3$的误差为$\frac{9 + \mu^2}{100}$，$\bar X_9$的误差为$\frac19$。当$\mu^2 < \frac{100}{9} - 9 = \frac{19}{9}$时，前者更小，即$|\mu| < 1.45$。
:::

::: solution exr:pest-mse-mean
1. $\bar X_n$无偏，因此其误差等于其方差$\frac{p(1 - p)}{n}$。
2. $p(1 - p)$在$p = \frac12$处最大，所以最大的误差是$\frac{1}{4n}$。
3. $\frac{1}{4n} \le 0.001$当 $n \ge 250$。
:::

::: solution exr:pest-poisson-moments
1. 和是16，所以$\hat\lambda = \bar X = 2$。
2. 平方和为44，所以$\hat m_2 = 5.5$，$\hat\sigma_n^2 = 5.5 - 4 = 1.5$。匹配方差得$\hat\lambda = 1.5$，而不是2。矩法依赖于对矩的选择。
3. $e^{-2} \approx 0.135$.
:::

::: solution exr:pest-s2-normal-mse
1. 这里$\sigma^4 = 81$、$E W = 81$和$\operatorname{Var} W = 2 \cdot 9 \cdot 81 = 1458$。对于$\frac W9$：偏差为0，方差为18，误差为18。对于$\frac{W}{10}$：偏差为$-0.9$，方差为14.58，误差为15.39。对于$\frac{W}{11}$：偏差为$\frac{81}{11} - 9 \approx -1.64$，方差为$\frac{1458}{121} \approx 12.05$，误差为$\frac{162}{11} \approx 14.73$。
2. 百分之$1 - \frac{14.73}{18} \approx 18$。
3. 根据@prop:pest-s2-mse，误差为$\frac{2\sigma^4}{n+1}$和$\frac{2\sigma^4}{n-1}$，比值为$\frac{n-1}{n+1}$。
:::

::: solution exr:pest-uniform-multiple
1. $E(cM_n - \theta)^2 = c^2 \frac{n}{n+2}\theta^2 - 2c \frac{n}{n+1}\theta^2 + \theta^2$. 这个关于$c$的二次函数在$c = \frac{n+2}{n+1}$处取得最小值$\theta^2 \big( 1 - \frac{n(n+2)}{(n+1)^2} \big) = \frac{\theta^2}{(n+1)^2}$。由于$(n + 1)^2 > n(n + 2)$，该值略低于$\frac{\theta^2}{n(n+2)}$。
2. $\operatorname{Var} M = E M(M+1) - E M - (E M)^2 = \frac{n(N+1)(N+2)}{n+2} - \frac{n(N+1)}{n+1} - \frac{n^2(N+1)^2}{(n+1)^2}$。提出$\frac{n(N+1)}{(n+1)^2(n+2)}$。剩下的是$(N + 2)(n + 1)^2 - (n + 1)(n + 2) - n(n + 2)(N + 1) = N - n$。于是$\operatorname{Var}\big( (1 + \frac1n)M - 1 \big) = \frac{(n+1)^2}{n^2} \operatorname{Var} M = \frac{(N+1)(N-n)}{n(n+2)}$。
:::

::: solution exr:pest-factorization-four
1. $\prod_i \varphi(x_i - \mu) = (2\pi)^{-n/2} e^{-\sum_i x_i^2/2} \cdot e^{\mu \sum_i x_i - n\mu^2/2}$，所以 $\sum_i X_i$是充分的。
2. $(2\pi\sigma^2)^{-n/2} e^{-\sum_i x_i^2/(2\sigma^2)}$，所以 $\sum_i X_i^2$是充分的。
3. $\prod_i \frac{\beta^\alpha}{\Gamma(\alpha)} x_i^{\alpha-1} e^{-\beta x_i} = \frac{\prod_i x_i^{\alpha - 1}}{\Gamma(\alpha)^n} \cdot \beta^{n\alpha} e^{-\beta \sum_i x_i}$，所以 $\sum_i X_i$是充分的。
4. 联合密度是 $1\{\theta < \min_i x_i\} \, 1\{\max_i x_i < \theta + 1\}$，是 $\theta$ 和有序对 $(\min_i X_i, \max_i X_i)$ 的函数，且该函数是充分的。
:::

::: solution exr:pest-beta-family
1. $f(x) = \frac{1}{x(1 - x)} \exp\big( \alpha \ln x + \beta \ln(1 - x) - \ln B(\alpha, \beta) \big)$在$(0, 1)$上。所以$h(x) = \frac{1}{x(1-x)}$，$T(x) = (\ln x, \ln(1 - x))$，$\eta = (\alpha, \beta)$和$B(\theta) = \ln B(\alpha, \beta)$。
2. $\big( \sum_i \ln X_i, \sum_i \ln(1 - X_i) \big)$，由@prop:pest-expfam-sufficient得出。
3. 由$\beta = 1$、$f(x) = \alpha x^{\alpha - 1} = \frac1x \exp(\alpha \ln x + \ln\alpha)$可知$A(\eta) = -\ln\eta$。然后$E \ln X = A'(\alpha) = -\frac1\alpha$。
:::

::: solution exr:pest-s2-consistent
1. $S_n^2$是无偏的，其方差趋于0，因此其误差趋于0，@prop:pest-mse-consistent成立。
2. 取$\mu_4 = 3\sigma^4$时，方括号内为$\big( 3 - \frac{n-3}{n-1} \big)\sigma^4 = \frac{2n}{n-1}\sigma^4$，方差为$\frac{2\sigma^4}{n-1}$，如@prop:pest-s2-mse所示。
:::

::: solution exr:pest-compute
估计量$2\bar X_n$是函数`func(x []float64) float64 { return 2 * estimate.Mean(x) }`，$M_n$的倍数以相同方式使用`estimate.Max`。每个估计量均通过`MonteCarlo`传递，并附带`Uniform(1)`、$n = 10$和$\theta = 1$。

1. $n = 10$的精确值：$2\bar X_n$的偏倚为0，误差为$\frac{1}{30} \approx 0.0333$。$M_n$的偏倚为$-\frac{1}{11} \approx -0.091$，方差为$\frac{10}{121 \cdot 12} \approx 0.0069$，误差为$\frac{2}{132} \approx 0.0152$。$\frac{11}{10}M_n$的偏倚为0，误差为$\frac{1}{120} \approx 0.00833$。$\frac{12}{11}M_n$的偏倚为$-\frac{1}{121}$，误差为$\frac{1}{121} \approx 0.00826$。误差之差超过4个标准误，说明代码中存在错误。
2. 对于$n = 100$，$2\bar X_n$的误差是$\frac{1}{300}$，约为其1/10。$M_n$的倍数的误差约为$\frac{1}{n^2}$，约为其1/100。
3. $\bar X_{11}$与中位数的方差比应接近精确的$0.66$，略高于极限$0.64$。
:::

::: hint exr:pest-rb-convex
对于第1题，将条件Jensen不等式应用于$Y = \delta - g(\theta)$，并使用塔式法则取平均值。对于第2题，使用$L(u) = u^2$。对于第3题，使用$n = 2$、$\delta = X_1$、$\delta^* = \frac{X_1 + X_2}{2}$、$c = 0.4$和$p = 0.95$：计算$P(|\delta - p| > c)$和$P(|\delta^* - p| > c)$。
:::

::: hint exr:pest-order-sufficient
联合质量函数$\prod_i f(x_i; \theta)$在$x_i$重新排列时不变，因此它是排序后值的函数。对于不同的排序值，每种$n!$的排列都有条件概率$\frac{1}{n!}$。存在重复时，需计算不同排列的数量，并使用多项式系数。
:::

::: hint exr:pest-mvu-poisson-one
给定$T = t$，$X_1$服从$\operatorname{Bin}(t, \frac1n)$，如@ex:pest-poisson-rao-blackwell所示。$T$是完备的（@ex:pest-complete-cases）。对于3，对$E s^T = e^{n\lambda(s - 1)}$在$s$中求导得到$E\, T s^{T-1}$，并取$s = 1 - \frac1n$。
:::

::: hint exr:pest-gamma-consistency
使用@thm:pest-moments-consistent，配合@sec:pest-moments中求得的矩映射$U$的像；伽马分布具有所有阶矩。对于2，$\sum_i X_i$服从形状为$n$、速率为$\lambda$的伽马分布，且$\int_0^\infty \frac1s \frac{\lambda^n s^{n-1}}{(n-1)!} e^{-\lambda s} \, ds = \frac{\lambda}{n-1}$。对于3，总和在指数族中是完备且充分的。
:::

::: hint exr:pest-pearson-crabs
$Y$的方差是$\lambda(1 - \lambda)d^2$，$Y$的三阶中心矩是伯努利变量的三阶矩乘以$d^3$。由$u = 2\lambda - 1$可知，两个方程得到$\frac{u^2}{1 - u^2} = \frac{k_3^2}{4(v - 1)^3}$，而$u$的符号与$k_3$的符号相同。因此条件$\mu < \nu$仅留下一个解。对于4，样本六阶矩本身是一个估计值，具有自身的误差。
:::

::: hint exr:pest-tanks
对于1，$M = 140$得到$\frac54 \cdot 140 - 1 = 174$，平均值$88.75$得到$176.5$。将估计值代入@prop:pest-uniform-max的方差中。对于2，联合概率质量函数是$1/\binom Nn$，在最大值至多为$N$的集合上成立。对于3，$E_n \phi(M) = \phi(n)$因为当$N = n$时$M = n$；继续向上，使用$P_N(M = N) > 0$。
:::
