---
title: 练习
---

::: exercise exr:pest-three-biases {level=1}
设$X_1, \dots, X_n$是一个样本，均值为$\mu$，方差为$\sigma^2$，且$n \ge 2$。考虑$\mu$的三个估计量$T_1 = X_1$、$T_2 = \frac{X_1 + X_2}{2}$和$T_3 = \frac{1}{n+1} \sum_{i=1}^n X_i$。

1. 求每个估计量的偏倚和方差。
2. 求每个估计量及$\bar X_n$的均方误差。
3. 当$n = 9$且$\sigma = 1$时，对哪些$\mu$，$T_3$的均方误差小于$\bar X_n$？
:::

::: exercise exr:pest-mse-mean {level=1}
设$X_1, \dots, X_n$是参数为$p$的伯努利变量。

1. 求$\bar X_n$作为$p$的估计量的均方误差。
2. 求它在$p \in [0, 1]$上的最大值。
3. 要使对每个$p$，均方误差都不超过$0.001$，$n$必须至少多大？
:::

::: exercise exr:pest-poisson-moments {level=1}
健司记录了 8 个一分钟时段内经过他窗前的汽车数量：2，0，3，1，1，4，2，3。

1. 假设服从泊松模型。由一阶矩求$\lambda$的矩估计。
2. 泊松分布的方差也是$\lambda$。求方差的估计$\hat\sigma_n^2$。二阶矩给出的$\lambda$的估计相同吗？
3. 把第 1 问的估计代入$e^{-\lambda}$，估计一分钟内没有车的概率。
:::

::: exercise exr:pest-s2-normal-mse {level=2}
设$X_1, \dots, X_{10}$为正态样本，具有$\sigma^2 = 9$，且$W = \sum_i (X_i - \bar X)^2$。

1. 求$\frac W9$、$\frac{W}{10}$和$\frac{W}{11}$作为$\sigma^2$的估计量时的偏倚、方差和均方误差。
2. $\frac{W}{11}$的均方误差比$S^2$低百分之几？
3. 证明：对任意$n \ge 2$，$\frac{W}{n+1}$与$S_n^2$的均方误差之比为$\frac{n-1}{n+1}$。
:::

::: exercise exr:pest-uniform-multiple {level=2}
1. 在$(0, \theta)$上的均匀模型中，求使$cM_n$的均方误差最小的常数$c$，并证明最小的误差为$\frac{\theta^2}{(n+1)^2}$。与无偏估计量$\frac{\theta^2}{n(n+2)}$比较。
2. 在编号模型中，用@prop:pest-uniform-max的证明中的$E_N M(M+1) = \frac{n(N+1)(N+2)}{n+2}$来证明
$$ \operatorname{Var}_N M = \frac{n(N + 1)(N - n)}{(n + 1)^2 (n + 2)} , $$
并推导$(1 + \frac1n)M - 1$的方差。
:::

::: exercise exr:pest-factorization-four {level=2}
使用@thm:pest-factorization在每个模型中找出样本$X_1, \dots, X_n$的充分统计量。

1. $\mathcal{N}(\mu, 1)$，其中$\mu$未知。
2. $\mathcal{N}(0, \sigma^2)$，其中$\sigma^2$未知。
3. 已知形状参数$\alpha$、未知速率参数$\beta$的伽马分布。
4. 在$(\theta, \theta + 1)$上的均匀分布，其中$\theta \in \mathbb{R}$。这里充分统计量有两部分，尽管$\theta$只有一个。
:::

::: exercise exr:pest-beta-family {level=2}
1. 把在$(0, 1)$（@def:beta-law）上、密度为$\frac{x^{\alpha - 1}(1 - x)^{\beta - 1}}{B(\alpha, \beta)}$的贝塔分布写成两参数指数族。指出$h$、$T$、$\eta$和$B(\theta)$。
2. 求容量为$n$的样本的充分统计量。
3. 当$\beta = 1$固定时，求自然参数$\eta = \alpha$对应的$A(\eta)$，再用@prop:pest-expfam-moments求$E \ln X$。
:::

::: exercise exr:pest-s2-consistent {level=2}
设$X_1, X_2, \dots$是样本，满足$E X_1^4 < \infty$，方差为$\sigma^2$，四阶中心矩为$\mu_4$。可以证明
$$ \operatorname{Var} S_n^2 = \frac1n \Big( \mu_4 - \frac{n - 3}{n - 1} \sigma^4 \Big) . $$

1. 利用这个公式和@prop:pest-mse-consistent，证明$S_n^2$是$\sigma^2$的一致估计量。
2. 用@prop:pest-s2-mse检验对正态数据成立的这个公式，其中$\mu_4 = 3\sigma^4$。
:::

::: exercise exr:pest-compute {level=2 compute=true}
使用包`examples/P2/estimate`，取采样器`Uniform(1)`、$n = 10$和重复次数$R = 100000$，估计$\theta = 1$的四个估计量$2\bar X_n$、$M_n$、$\frac{n+1}{n} M_n$和$\frac{n+2}{n+1} M_n$的偏差、方差和均方误差。把最后一个估计量和$2\bar X_n$写成类型为`Estimator`的小函数。

1. 把每个估计值与@prop:pest-uniform-max和@exr:pest-uniform-multiple给出的精确值比较。差值是否在3个标准误差以内？
2. 用$n = 100$重复。均方误差如何随$n$变化？
3. 用采样器`Normal(0, 1)`代替`Uniform(1)`，用$\bar X_n$和`Median`作为$\mu = 0$的估计量，取$n = 11$运行同一程序。把方差之比与极限$\frac2\pi$以及@pit:pest-efficiency-asymptotic中的精确值比较。
:::

::: exercise exr:pest-rb-convex {level=3}
设$L$是$\mathbb{R}$上的凸函数，并定义风险$R_\delta(\theta) = E_\theta L\big(\delta - g(\theta)\big)$。设$T$是充分统计量，且$\delta^* = E(\delta \mid T)$。

1. 证明对每个$\theta$都有$R_{\delta^*}(\theta) \le R_\delta(\theta)$，利用琴生不等式的条件形式$L(E(Y \mid T)) \le E(L(Y) \mid T)$。
2. 利用第1部分，把@thm:pest-rao-blackwell的第2部分作为不等式推导出来。
3. 给出一个非凸的损失函数的例子，使得该结论不成立。（尝试在伯努利模型中使用$L(u) = 1\{|u| > c\}$。）
:::

::: exercise exr:pest-order-sufficient {level=3}
设$X_1, \dots, X_n$独立，且具有可数集上的共同概率质量函数$f(x; \theta)$。设$X_{(1)} \le \dots \le X_{(n)}$为排序后的样本，即@def:desc-order-statistics的顺序统计量。

1. 用@thm:pest-factorization证明，对于任意模型，排序后的样本对$\theta$是充分的。
2. 直接根据有序样本计算$(X_1, \dots, X_n)$在$n$值互不相同时的条件分布。当某些值重复时，情况如何变化？
:::

::: exercise exr:pest-mvu-poisson-one {level=3}
设$X_1, \dots, X_n$为泊松样本，$n \ge 2$，且$T = \sum_i X_i$。我们要求$g(\lambda) = P_\lambda(X_1 = 1) = \lambda e^{-\lambda}$。

1. 从$\delta = 1\{X_1 = 1\}$出发，证明$E(\delta \mid T) = \frac Tn \big( 1 - \frac1n \big)^{T - 1}$。
2. 证明这是$\lambda e^{-\lambda}$的最小方差无偏估计量。
3. 用$T$的概率生成函数直接检验无偏性。
:::

::: exercise exr:pest-gamma-consistency {level=3}
1. 证明@ex:pest-gamma-moments的矩估计量$\hat\alpha$和$\hat\beta$是强一致的。指出用到了伽马分布的哪些矩。
2. 在指数模型（$\alpha = 1$已知）中，矩法给出$\hat\lambda = \frac{1}{\bar X_n}$。利用$\sum_i X_i$的伽马分布（@thm:gamma-mean-variance及其密度），证明$E_\lambda \hat\lambda = \frac{n}{n - 1} \lambda$对$n \ge 2$成立。
3. 证明$\frac{n - 1}{\sum_i X_i}$是$\lambda$的最小方差无偏估计量，并且是一致估计量。
:::

::: exercise exr:pest-pearson-crabs {level=4 source=pearson1894}
1894年，卡尔·皮尔逊利用两个正态分布的混合模型来拟合螃蟹的测量数据，通过匹配五个矩，将问题化为一个九次方程。这里是一个更简单的情形。设一个观测值的密度为$\lambda \varphi(x - \mu) + (1 - \lambda) \varphi(x - \nu)$，具有已知的单位方差和$\mu < \nu$，如@ex:pest-mixture-labels所示。

1. 写出$X = Y + Z$，其中$Y$以概率$\lambda$取值$\mu$，以概率$1 - \lambda$取值$\nu$，且$Z \sim \mathcal{N}(0, 1)$与$Y$相互独立。用$\lambda$、$\mu$和$d = \nu - \mu$表示$X$的期望$m$、方差$v$和三阶中心矩$k_3$。
2. 证明$v - 1 = \lambda(1 - \lambda) d^2$和$k_3 = \lambda(1 - \lambda)(2\lambda - 1) d^3$。当$v > 1$和$k_3 \ne 0$时，求解$\lambda$、$d$和$\mu$。有多少个解？
3. 当样本给出$\hat v \le 1$时会发生什么？这与@pit:pest-moments-outside有何关系？
4. 当方差未知时，皮尔逊需要五个矩和一个九次方程，而该方程可能有不止一个可接受的根[@amendola2016]。解释为什么第六阶矩能在两个根之间做出选择，以及为什么这种选择本身是随机的。
:::

::: exercise exr:pest-tanks {level=4 source=ruggles1947}
在第二次世界大战期间，位于伦敦的美国大使馆分析人员根据缴获物品上的序列号，估算德国的轮胎、坦克及其他装备的产量[@ruggles1947]。战后，这些估算与德国的记录进行了对比，结果比常规情报的估算更准确[@simon2023]。

1. 假设某个月捕获了4辆坦克，编号分别为31、116、68和140，来自$1, \dots, N$。计算@prop:pest-uniform-max的两个无偏估计及其估计标准误。
2. 证明在编号模型中，最大值$M$是$N$的充分统计量。
3. 证明$M$是完备的。
4. 由此可知，$(1 + \frac1n)M - 1$是$N$的最小方差无偏估计量。当多个工厂各用独立的编号范围时，模型如何变化？
:::

## 讨论

- 你可以使用一个偏倚为 0 但方差较大的估计量，或者一个偏倚小且方差也小的估计量。你选择哪一个来估计鱼群的大小以制定捕捞配额？这个答案是否取决于谁承担每种方向上的误差成本？
- 充分性表示硬币抛掷的顺序不包含关于$p$的信息。小组讨论一个顺序结果确实重要的案例，并说明这对模型意味着什么。
