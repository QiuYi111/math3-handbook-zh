---
title: 指数倾斜
---

在一种分布下罕见的事件，在另一种分布下可能是典型事件。本节改变每一项的分布，使罕见的均值变成期望均值，并用密度追踪代价。它就是@eq:pexp-tilt中的倾斜，应用于和式的每一项。

## 一枚让罕见事件成为典型事件的硬币

对公平硬币，在$1000$次抛掷中出现$600$次正面是罕见的。对正面概率为$0.6$的硬币，这是典型事件：对该硬币，Go程序给出$\mathbb{P}(S_{100} \ge 60) = 0.54329$和$\mathbb{P}(S_{1000} \ge 600) = 0.51373$。在一次抛掷中比较两种硬币，结果为$h \in \{0, 1\}$：
$$ \frac{0.6^h \, 0.4^{1 - h}}{0.5} = \frac{e^{\theta h}}{M(\theta)} , \qquad \theta = \log 1.5 = 0.405465 , \quad M(\theta) = \frac{1 + e^\theta}{2} = 1.25 . $$
确实，$e^\theta / M(\theta) = 1.2$，$1/M(\theta) = 0.8$。所以有偏硬币就是带密度$e^{\theta h - \Lambda(\theta)}$的公平硬币，其中$\Lambda(\theta) = \log 1.25$。对$n$次独立抛掷，密度相乘，有偏硬币在长度为$n$的序列上的密度为$e^{\theta S_n - n\Lambda(\theta)}$。

记有偏硬币的分布为$\mathbb{P}_\theta$，逆密度为$W = e^{-\theta S_n + n\Lambda(\theta)}$。则
$$ \mathbb{P}(S_n \ge 0.6 n) = \mathbb{E}_\theta\big[ W \, \mathbf{1}\{S_n \ge 0.6n\} \big] . $$ {#eq:ldev-coin-tilt}
在事件$S_n \ge 0.6n$和$\theta > 0$上，有$W \le e^{-n(0.6\theta - \Lambda(\theta))} = e^{-n I(0.6)}$，因为$\theta = \log 1.5$是@ex:lln-chernoff-coin的最大值点。这再次给出切尔诺夫界。@sec:ldev-cramer的下界来自同一公式：在$\mathbb{P}_\theta$下，该事件的概率接近$\frac12$，并且在一部分事件上，$W$不比$e^{-nI(0.6)}$小多少。

## 倾斜分布

::: definition def:ldev-tilted (倾斜分布)
设$X$的分布为$\mu$，累积生成函数为$\Lambda$，且设$\theta \in D_\Lambda$。$\mu$的参数为$\theta$的**倾斜分布**为
$$ \mu_\theta(dy) = e^{\theta y - \Lambda(\theta)} \, \mu(dy) . $$
从$\mu$到$\mu_\theta$的变换称为**指数倾斜**。
:::

密度$e^{\theta y - \Lambda(\theta)}$为正，积分为$\mathbb{E}[e^{\theta X}] e^{-\Lambda(\theta)} = 1$，所以$\mu_\theta$是概率分布。根据@prop:pexp-change-law的第3部分，它是在@eq:pexp-tilt下以密度$Z_\theta = e^{\theta X}/M(\theta)$做概率变换后$X$的分布。对$\theta > 0$，它把质量向右移；对$\theta < 0$，向左移。

::: proposition prop:ldev-tilted-mean (倾斜分布及其均值)
设$\theta$是$D_\Lambda$的内点。

1. $\mu_\theta$具有累积生成函数$t \mapsto \Lambda(\theta + t) - \Lambda(\theta)$，均值$\Lambda'(\theta)$和方差$\Lambda''(\theta)$。
2. 设$X_1, \ldots, X_n$在$\mathbb{P}$下独立同分布，分布为$\mu$。设$\mathbb{P}_\theta$关于$\mathbb{P}$有密度$e^{\theta S_n - n\Lambda(\theta)}$。在$\mathbb{P}_\theta$下，变量$X_1, \ldots, X_n$独立同分布，分布为$\mu_\theta$。
3. 对于每个仅依赖于$X_1, \ldots, X_n$的事件$A$，都有$\mathbb{P}(A) = \mathbb{E}_\theta\big[ e^{-\theta S_n + n\Lambda(\theta)} \mathbf{1}_A \big]$。
4. 如果$X$几乎必然不是常数，则$\Lambda'' > 0$在$D_\Lambda$的内部成立，且$\Lambda'$在那里严格递增。
:::

::: proof
1. $\int e^{ty} e^{\theta y - \Lambda(\theta)} \, \mu(dy) = e^{\Lambda(\theta + t) - \Lambda(\theta)}$，当$t$接近$0$时它是有限的。对$\mu_\theta$应用@prop:ldev-convex的第3部分，均值和方差是在$t = 0$处的前两个导数，即$\Lambda'(\theta)$和$\Lambda''(\theta)$。
2. 密度是乘积：$e^{\theta S_n - n\Lambda(\theta)} = \prod_{i=1}^n e^{\theta X_i - \Lambda(\theta)}$。对于博雷尔集$B_1, \ldots, B_n$，在$\mathbb{P}$下的独立性（@thm:expectation-product-independent）给出
$$ \mathbb{P}_\theta(X_1 \in B_1, \ldots, X_n \in B_n) = \prod_{i=1}^n \mathbb{E}\big[ e^{\theta X_i - \Lambda(\theta)} \mathbf{1}_{B_i}(X_i) \big] = \prod_{i=1}^n \mu_\theta(B_i) . $$
博雷尔集的乘积决定联合分布，所以在$\mathbb{P}_\theta$下的联合分布是$n$个$\mu_\theta$的乘积。
3. 密度为正，所以由@prop:pexp-change-law的第2部分，$\mathbb{P}$关于$\mathbb{P}_\theta$的密度为$e^{-\theta S_n + n\Lambda(\theta)}$。
4. $\mu_\theta$和$\mu$有相同的零测集，因为密度为正。所以$\mu_\theta$是点质量，当且仅当$\mu$是点质量；否则其方差$\Lambda''(\theta)$为正。
:::

所以，满足$\Lambda'(\theta) = x$的倾斜使$x$成为均值，并且在$\mathbb{P}_\theta$下，由大数定律，样本均值集中在$x$附近。由第4部分，这样的$\theta$至多有一个。@prop:ldev-rate-table中四种分布的倾斜分布仍属于同一分布族：

| 分布 $\mu$ | 倾斜分布 $\mu_\theta$ | 均值 $\Lambda'(\theta)$ |
| --- | --- | --- |
| 伯努利分布，$p$ | 伯努利分布，$pe^\theta / (1 - p + pe^\theta)$ | $pe^\theta / (1 - p + pe^\theta)$ |
| 泊松，$\lambda$ | 泊松，$\lambda e^\theta$ | $\lambda e^\theta$ |
| 正态分布，$(m, \sigma^2)$ | 正态分布，$(m + \sigma^2\theta, \sigma^2)$ | $m + \sigma^2\theta$ |
| 指数分布，$\lambda$ | 指数分布，$\lambda - \theta$，其中$\theta < \lambda$ | $1/(\lambda - \theta)$ |

对于正态分布，$e^{\theta y - m\theta - \sigma^2\theta^2/2} e^{-(y - m)^2/(2\sigma^2)} = e^{-(y - m - \sigma^2\theta)^2/(2\sigma^2)}$，可见均值的移动。其余情况类似，@exr:ldev-poisson-tilt要求给出泊松分布的情形。

骰子没有这样的分布族。它的倾斜分布的各点质量为$e^{\theta k}/\sum_{j=1}^6 e^{\theta j}$，均值为$4$时需要$\theta = 0.174629$，由 Go 函数`Gibbs`得到。此时各点质量为$0.1031$、$0.1227$、$0.1461$、$0.1740$、$0.2072$和$0.2468$，如@fig:ldev-tilting的图 (a) 所示。

::: figure fig:ldev-tilting {fig=p3-ldev-tilting width=1.0 panels=2}
指数倾斜。(a) 公平骰子（空心条形）和均值为$4$的倾斜分布（阴影条形），其中质量为$e^{\theta k}/\sum_j e^{\theta j}$，参数为$\theta = 0.1746$。(b) 公平硬币的正面次数$S_{100}$的分布（圆点）和正面概率为$0.6$时的倾斜分布（圆圈）。事件$S_{100} \ge 60$位于虚线处或右侧，在第一种分布下的概率为$0.028$，在第二种分布下的概率为$0.543$。
:::

## 按倾斜分布做模拟

公式@eq:ldev-coin-tilt给出了一种模拟罕见事件的方法。抛掷有偏硬币$n$次，记录$W \mathbf{1}\{S_n \ge 0.6n\}$。多次试验中这些记录的平均值可估计公平硬币下$\mathbb{P}(S_n \ge 0.6n)$的值，因为每条记录的期望就是该概率。直接方法抛掷公平硬币，统计满足$S_n \ge 0.6n$的试验次数。

::: algorithm alg:ldev-tilted (用倾斜分布估计罕见尾部)
```go file=examples/P3/largedev/largedev.go region=tilted
// TiltedCoinTail estimates P(S_n >= x n) for a coin with success probability
// p < x by importance sampling. It tosses a coin with success probability x,
// the tilted law with theta = log(x(1-p)/(p(1-x))), and weights each hit by
// the likelihood ratio exp(-theta S + n cgf(theta)). It returns the estimate
// and its relative standard error.
func TiltedCoinTail(rng *rand.Rand, n int, x, p float64, samples int) (float64, float64) {
    k := Threshold(n, x)
    theta := math.Log(x * (1 - p) / (p * (1 - x)))
    lam := math.Log(1 - p + p*math.Exp(theta))
    sum, sum2 := 0.0, 0.0
    for s := 0; s < samples; s++ {
        h := heads(rng, n, x)
        if h >= k {
            w := math.Exp(-theta*float64(h) + float64(n)*lam)
            sum += w
            sum2 += w * w
        }
    }
    m := sum / float64(samples)
    v := sum2/float64(samples) - m*m
    return m, math.Sqrt(v/float64(samples)) / m
}

```
:::

每种方法各做$10^4$次试验，随机种子取$n$，Go 程序给出：

| $n$ | 精确 | 普通 | 相对误差 | 倾斜 | 相对误差 |
| --- | --- | --- | --- | --- | --- |
| $100$ | $0.028444$ | $0.0275$ | $0.060$ | $0.0281$ | $0.015$ |
| $500$ | $4.4700 \times 10^{-6}$ | $0$ | (无命中) | $4.5779 \times 10^{-6}$ | $0.022$ |
| $1000$ | $1.3642 \times 10^{-10}$ | $0$ | (无命中) | $1.3758 \times 10^{-10}$ | $0.026$ |

相对误差是均值的估计标准差除以均值。简单方法平均约需$1/p$次运行才得到一次命中，对$n = 1000$来说即$7 \times 10^9$次运行。倾斜方法对每个$n$各做$10^4$次运行，误差只有几个百分点。@sec:ldev-uses说明了当$n$增大时误差为何仍然较小。

::: check chk:ldev-tilting
1. 求速率为$1$、均值为$2$的指数分布的倾斜律，以及相应的$\theta$。
2. 证明：参数为$t$的$\mu_\theta$的倾斜律是$\mu_{\theta + t}$。
3. 在@eq:ldev-coin-tilt中，当$S_n = 0.6n$恰好成立时，$W$等于多少？对$n = 100$计算它。
:::
