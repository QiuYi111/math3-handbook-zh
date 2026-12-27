---
title: 答案与解法
---

## 自我检测

::: answer chk:boot-plug-in
1. 十个数中有三个，即2.4、1.8和4.6，超过1.5，所以代入估计为$0.3$。
2. $\bar x = 3$，所以$\hat\sigma^2 = \frac{4 + 1 + 9}{3} = \frac{14}{3}$和$s^2 = \frac{14}{2} = 7$。
3. 兰兰对$E X^2$的代入估计是$\frac1n \sum_i x_i^2$，其均值为$E X^2$，所以它是无偏的。兰兰对$(E X)^2$的代入估计是$\bar x^2$，且$E \bar X_n^2 = \mu^2 + \frac{\sigma^2}{n}$，所以它有向上的偏差。
:::

::: answer chk:boot-idea
1. 共有$\binom{7}{4} = 35$个不同的重采样。与原数据相同的那个重采样的概率为$\frac{4!}{4^4} = 0.09375$。
2. 由@eq:boot-multinomial，$\frac{10!}{2!\,2!} \cdot 10^{-10} = 907200 \cdot 10^{-10} \approx 9.07 \cdot 10^{-5}$。
3. 标准差至多为$\frac{1}{2\sqrt B}$，所以$B \ge 10000$。
:::

::: answer chk:boot-standard-error
1. 重复试验的平均值为4，平方偏差之和为10，所以$\widehat{\operatorname{se}}_{\mathrm{boot}} = \sqrt{10/4} = 1.581$。偏差估计为$4 - 3.5 = 0.5$。
2. 相关性取决于两个坐标如何共同变化。分别对两列重采样，会得到取在0附近的重复值。
3. 由@eq:boot-se-mc，$\frac{0.2}{\sqrt{2B}} \le 0.005$可得$\sqrt{2B} \ge 40$，所以$B \ge 800$。
:::

::: answer chk:boot-intervals
1. 重复次数为$\lceil 0.05 \cdot 1000 \rceil = 50$和$\lceil 0.95 \cdot 1000 \rceil = 950$。
2. 平方在$[0, \infty)$上递增，所以由@prop:boot-percentile-invariance可知区间为$[4, 25]$。
3. $[2 \cdot 10 - 15, \; 2 \cdot 10 - 8] = [5, 12]$.
:::

::: answer chk:boot-consistency
1. $1 - 0.95^{20} = 0.6415$.
2. 给定数据后，重采样样本是从$F_n$中抽出的，其均值为$\bar X_n$，而不是$\mu$。
3. 不。第一部分只需要数据互不相同。均匀分布仅通过$n(\theta - X_{(n)})$的真实分布起作用。
:::

::: answer chk:boot-parametric
1. 计算$\bar x$，从均值为$\bar x$的泊松分布中抽取$B$个大小为$n$的样本，并计算每个样本的$(\bar x^*)^2$。
2. 重采样样本独立同分布于$\mathcal{N}(\bar x, \hat\sigma^2)$，所以$\bar X^* \sim \mathcal{N}(\bar x, \frac{\hat\sigma^2}{n})$。
3. 均值为$\mu$的指数变量是均值为1的指数变量的$\mu$倍。$S$和$\bar X$都乘以$\mu$，所以它们的比值与$\mu$无关。
:::

::: answer chk:boot-jackknife
1. 留一均值分别为4、3.5和1.5，其平均值为3。于是$v_J = \frac23 (1 + 0.25 + 2.25) = \frac73$，而它等于$\frac{s^2}{3} = \frac73$，正如@prop:boot-jackknife-mean所说。
2. 留一法的代入方差分别为4、6.25和0.25，其平均值为3.5。所以$\hat b_J = 2\big(3.5 - \frac{14}{3}\big) = -\frac73$，且$\hat\theta_J = \frac{14}{3} + \frac73 = 7 = s^2$。
3. 两种情形：删去至多为$X_{(m)}$的值得到$X_{(m+1)}$，删去更大的值得到$X_{(m)}$。
:::

::: answer chk:boot-tests
1. $\hat p$在$k = 1, \dots, 100$时取值$\frac{k}{100}$。由@prop:boot-test-level可知水平为$\frac{\lfloor 0.05 \cdot 100 \rfloor}{100} = 0.05$。
2. 把每个$x_i$替换为$x_i - \bar x + 2$，使重采样分布的均值为2，再对平移后的值重采样。
3. 不平移时，重复值$T^*$集中在观测值$t$附近，所以大约有一半会超过它。
:::

## 练习

::: solution exr:boot-small-laws
1. 当三次抽取都是1或2时，$X_{(3)}^* \le 2$，其概率为$\frac{8}{27}$。所以最大值取1、2、6的概率分别为$\frac{1}{27}$、$\frac{7}{27}$和$\frac{19}{27}$。由对称性，最小值取6、2、1的概率分别为$\frac{1}{27}$、$\frac{7}{27}$和$\frac{19}{27}$。
2. 重采样$(3, 3)$、$(3, 7)$、$(7, 3)$和$(7, 7)$的代入方差分别为0、4、4和0。所以$\hat\sigma^{2*}$取0或4，每种的概率都是$\frac12$。于是$E^* \hat\sigma^{2*} = 2$且$\hat\sigma^2 = 4$，所以自助法偏差估计为$-2 = -\frac{\hat\sigma^2}{n}$，这正是@exr:boot-bias-correction在一般情况下所表明的。
:::

::: solution exr:boot-plug-in-data
1. 平均数为8。偏差为$-5, -3, -3, -2, 0, 1, 4, 8$，其平方和为128，所以$\hat\sigma^2 = 16$和$s^2 = \frac{128}{7} \approx 18.29$。代入中位数为$x_{(4)} = 6$，而通常的中位数为7。
2. 八个数中有两个超过10，所以估计值为$0.25$。
3. 立方偏差之和为390，所以第三中心矩为$\frac{390}{8} = 48.75$，偏度为$\frac{48.75}{4^3} \approx 0.76$。
:::

::: solution exr:boot-percentile-given
1. 取$B = 20$时，$0.05$分位数为第$\lceil 1 \rceil = 1$个重复值，而第$0.95$分位数为第19个重复值。百分位区间为$[0.97, 2.22]$，基本区间为$[3.16 - 2.22, \; 3.16 - 0.97] = [0.94, 2.19]$。
2. $1.58 \pm 1.645 \cdot 0.455 = [0.83, 2.33]$.
3. 第2个和第18个重复值给出$[0.98, 2.05]$。若是95%的区间，两端将是第1个和第20个重复值，即最小值和最大值，各自只由一次抽取决定，所以蒙特卡罗误差很大。
:::

::: solution exr:boot-count-resamples
1. $n$次抽取各有$n$种选择，所以共有$n^n$个有序重采样。对$n = 5$来说，这是3125个，而不同的重采样只有$\binom{9}{5} = 126$个。
2. 计数为$m_i$的重采样的概率为$\frac{n!}{m_1! \cdots m_n!} \, n^{-n}$。乘积$m_1! \cdots m_n!$至少为1，当且仅当每个$m_i$为0或1时取等号。由于计数之和为$n$，这意味着所有$m_i = 1$。
:::

::: solution exr:boot-median-three
1. 三次抽取的中位数为1，当且仅当至少有两次抽到1。其概率为$3 \cdot \frac19 \cdot \frac23 + \frac{1}{27} = \frac{7}{27}$。由对称性，中位数为6的概率为$\frac{7}{27}$，其余情况下中位数为2。
2. $E^* \hat\theta^* = \frac{7 + 26 + 42}{27} = \frac{25}{9}$和$E^* \hat\theta^{*2} = \frac{7 + 52 + 252}{27} = \frac{311}{27}$。所以$\operatorname{Var}^* \hat\theta^* = \frac{311}{27} - \frac{625}{81} = \frac{308}{81}$，$\operatorname{se}_{\mathrm{boot}} = \frac{\sqrt{308}}{9} \approx 1.95$，偏差估计为$\frac{25}{9} - 2 = \frac79$。
:::

::: solution exr:boot-jackknife-linear
1. 写出$g_i = g(x_i)$和$\bar g = \hat\theta$。再写出$\hat\theta_{(i)} = \frac{n\bar g - g_i}{n - 1}$。然后用$g_i$代替$x_i$来证明@prop:boot-jackknife-mean，得到$\hat\theta_{(\cdot)} = \bar g$，所以$\hat b_J = 0$。
2. 同样的证明给出$v_J = \frac1n \cdot \frac{1}{n-1}\sum_i (g_i - \bar g)^2 = \frac{S_g^2}{n}$。
3. 取$g(x) = \mathbf{1}\{x > 10\}$时，$\bar g = 0.25$，且$S_g^2 = \frac{2 \cdot 0.75^2 + 6 \cdot 0.25^2}{7} = \frac{1.5}{7}$。所以$v_J = \frac{1.5}{56}$，刀切法标准误差为$0.164$。
:::

::: solution exr:boot-jackknife-variance
1. 去掉$x_i$后，均值移动了$\bar x_{(i)} - \bar x = \frac{\bar x - x_i}{n - 1}$。其余各值关于$\bar x$的平方和为$n\hat\sigma_n^2 - (x_i - \bar x)^2$。换成它们自己的均值时要减去$(n - 1)(\bar x_{(i)} - \bar x)^2 = \frac{(x_i - \bar x)^2}{n - 1}$，由此得到该公式。除以$n - 1$得到$\hat\theta_{(i)}$。
2. $(x_i - \bar x)^2$的平均值为$\hat\sigma_n^2$，所以$\hat\theta_{(\cdot)} = \hat\sigma_n^2 \big( \frac{n}{n-1} - \frac{n}{(n-1)^2} \big) = \frac{n(n-2)}{(n-1)^2}\hat\sigma_n^2$。然后$\hat\theta_J = n\hat\sigma_n^2 - \frac{n(n-2)}{n-1}\hat\sigma_n^2 = \frac{n}{n-1}\hat\sigma_n^2 = S_n^2$。
3. 对1、2、6，有$\hat\theta_{(\cdot)} = \frac{3}{4} \cdot \frac{14}{3} = 3.5$和$\hat\theta_J = 7$，如@chk:boot-jackknife所示。
:::

::: solution exr:boot-percentile-monotone
1. 映射$u \mapsto e^u$是递增的，所以区间为$[e^{0.96}, e^{2.42}] = [2.61, 11.25]$。
2. 对于$\theta$，基本区间是$[0 - 3, \; 0 + 1] = [-3, 1]$。对于$e^\theta$，估计值为1，分位数是$e^{-1} = 0.37$和$e^3 = 20.09$，因此基本区间是$[2 - 20.09, \; 2 - 0.37] = [-18.09, 1.63]$。$[-3, 1]$的像为$[0.05, 2.72]$，第二个区间甚至包含负值，这$e^\theta$无法取到。
:::

::: solution exr:boot-bias-correction
1. 在$P^*$下，重采样是独立同分布的，方差为$\hat\sigma_n^2$。由@prop:boot-plug-in-variance应用于$F_n$、$E^* \hat\sigma^{2*} = \frac{n-1}{n}\hat\sigma_n^2$，因此偏差估计为$-\frac{\hat\sigma_n^2}{n}$。
2. $2\hat\sigma_n^2 - \frac{n-1}{n}\hat\sigma_n^2 = \big(1 + \frac1n\big)\hat\sigma_n^2$. 由于 $S_n^2 = \frac{n}{n-1}\hat\sigma_n^2$ 和 $\frac{n+1}{n} < \frac{n}{n-1}$，两者不同。
3. $E\big(1 + \frac1n\big)\hat\sigma_n^2 = \frac{n+1}{n} \cdot \frac{n-1}{n}\sigma^2 = \big(1 - \frac{1}{n^2}\big)\sigma^2$，因此偏差是$-\frac{\sigma^2}{n^2}$。自助法修正将偏差从阶$\frac1n$降低到阶$\frac{1}{n^2}$，而删一法将其消除。
:::

::: solution exr:boot-compute
对每个样本调用`Percentile(rng, x, bootstrap.Mean, 999, 0.05)`和`BootstrapT(rng, x, bootstrap.Mean, bootstrap.MeanSE, 999, 0.05)`。基本区间是$[2\hat\theta - \mathrm{hi}, \; 2\hat\theta - \mathrm{lo}]$。统计包含真实值的区间数量。当覆盖率为接近0.9时，蒙特卡洛标准差为$\sqrt{0.9 \cdot 0.1 / 1000} \approx 0.01$。使用另一个随机数生成器运行同一模拟得到以下数值；你的结果应与之相差约0.03。

1. 第86百分位、基本法0.83及bootstrap-t法0.95，接近$n = 10$在@fig:boot-coverage中的点。
2. 百分位数 0.94 和基本值 0.76。自助法中位数的分布是块状且偏斜的，关于 $\hat\theta$ 对其作对称反射会使基本区间落在错误的一侧。
:::

::: hint exr:boot-max-general
对于1，@thm:boot-max-fails的证明仅使用数据中最大值恰好出现一次这一事实。对于2，当$X_{(n)}$至少出现两次时，重采样中第二大的值为$X_{(n)}$。其补集是“从不”或“恰好一次”，对应的概率为$(1 - \frac1n)^n$和$(1 - \frac1n)^{n-1}$。极限是$1 - 2e^{-1} \approx 0.264$。
:::

::: hint exr:boot-jackknife-square
对于1，$E \bar X_n^2 = \operatorname{Var} \bar X_n + \mu^2$，因此$a = \sigma^2$和$b = 0$。对于2，放入$d_i = \bar x - x_i$，展开平方，并使用$\sum_i d_i = 0$和$\sum_i d_i^2 = (n - 1)S_n^2$。对于3，$\hat b_J = (n - 1) \cdot \frac{S_n^2}{n(n-1)}$，和$E S_n^2 = \sigma^2$。
:::

::: hint exr:boot-basic-coverage
第 1 题：解关于 $\mu$ 的不等式。第 2 题：由中心极限定理，$H_n(x) \to \Phi(\frac x\sigma)$ 一致成立，所以几乎必然地 $\hat H_n(x) \to \Phi(\frac x\sigma)$ 一致成立。极限函数连续且严格递增，因此分位数收敛，于是 $\Phi^{-1}(p) = z_{1-p}$。第 3 题：$\sqrt n (\bar X_n - \mu)$ 趋于 $\mathcal{N}(0, \sigma^2)$，两端的极限都是常数。百分位区间也适用，因为正态极限是对称的。
:::

::: hint exr:boot-mc-se
对于1，写出$m$表示该分布的均值，以及$V_B = \frac{1}{B-1}\sum_b (\hat\theta_b^* - m)^2 - \frac{B}{B-1}(\bar\theta^* - m)^2$。第一项服从中心极限定理，其方差为$\operatorname{Var}(\hat\theta^* - m)^2 = \mu_4 - \sigma^4$，第二项是阶为$\frac1B$的量。对于2，$h'(\sigma^2) = \frac{1}{2\sigma}$，且$\mu_4 = 3\sigma^4$服从正态分布。对于3，$\frac{0.229\sqrt{19.9}}{2\sqrt{200}} \approx 0.036$，因此两倍标准差给出带状区域的半宽为0.072，出现在@fig:boot-b中。对比$\frac{0.229}{\sqrt{400}} \approx 0.011$在正态分布下的情况。
:::

::: hint exr:boot-efron-median
第 1 题：当且仅当至多有 $m - 1$ 次抽样的结果不大于 $x_{(l)}$ 时，$X_{(m)}^* > x_{(l)}$，而每次抽样结果不大于 $x_{(l)}$ 的概率为 $\frac ln$。第 2 题：用 $l - 1$ 和 $l$ 对应的值相减。第 3 题：$P(\operatorname{Bin}(13, \frac{6}{13}) \le 6) - P(\operatorname{Bin}(13, \frac{7}{13}) \le 6) \approx 0.611 - 0.389 = 0.223$。
:::

::: hint exr:boot-bickel-freedman
对于1，给定数据，$E^* S_n^{*2} = \hat\sigma_n^2$、$\operatorname{Var}^* S_n^{*2}$ 至多是常数倍的 $\frac{\hat\mu_{4,n}}{n}$，其中 $\hat\mu_{4,n} = \frac1n\sum_i (X_i - \bar X_n)^4 \to \mu_4$ 几乎必然成立（由强定律可知）。对于2，$\hat\sigma_n \to \sigma > 0$ 几乎必然成立，因此 $\frac{S_n^*}{\sigma} \to 1$ 在 $P^*$ 概率意义下成立，且极限 $\Phi$ 是连续的，这使得收敛是均匀的。对于3，按照 @exr:boot-basic-coverage，结合标准化重复样本的分位数。
:::

::: hint exr:boot-quenouille
第 1 题：$E\, \hat\theta_{(\cdot\cdot)} = \theta + \frac{a}{n-2} + \frac{b}{(n-2)^2} + \frac{c}{(n-2)^3}$。权重必须满足 $\sum w_j = 1$、$\sum \frac{w_j}{n-j} = 0$ 和 $\sum \frac{w_j}{(n-j)^2} = 0$。第 2 题：检验这三个方程，并求出剩余的偏差 $\frac{c}{n(n-1)(n-2)}$。权重按 $n^2$ 的量级增长，这会使方差增大很多倍。
:::
