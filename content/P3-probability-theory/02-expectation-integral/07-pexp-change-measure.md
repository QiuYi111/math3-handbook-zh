---
title: 改变概率
---

样本空间上的密度可将一个概率转化为另一个概率，例如将一枚公平硬币转化为一枚有偏硬币。

::: example ex:pexp-reweight-coin (由公平抛掷得到的偏硬币)
抛一枚公平硬币 $10$ 次，设 $H$ 为出现正面的次数。给每个结果赋予权重
$$ Z = (2p)^H \, \big(2(1 - p)\big)^{10 - H} , \qquad p = 0.7 . $$
每个恰有$H$个正面的序列概率为$2^{-10}$，且$2^{-10} Z = p^H (1 - p)^{10 - H}$，这正是正面概率为$\mathbb{P}(\text{head}) = p$的硬币下该序列的概率。因此，抛掷函数的加权均值就是偏硬币下的均值。程序用种子$5$抽取$200\,000$轮，每轮$10$次公平抛掷，并取$H$的加权均值：

```go file=examples/P3/integrability/integrability.go region=tilt
for range m {
    h := 0
    for range n {
        h += int(rng.Uint64() >> 63)
    }
    z := math.Pow(2*p, float64(h)) * math.Pow(2*(1-p), float64(n-h))
    mean += f(h) * z
    avgZ += z
}
return mean / float64(m), avgZ / float64(m)
```

它给出$7.0586$，而偏硬币的精确均值为$10 \cdot 0.7 = 7$。权重的平均值为$1.0062$，接近其精确均值$1$。加权均值的标准误差约为$0.037$。直接模拟偏硬币的标准误差为$0.003$，因为在加权均值中，少数正面很多的轮次带有很大的权重。
:::

## 具有密度的概率

::: definition def:pexp-change-measure (概率的变换)
设$Z \ge 0$是$(\Omega, \mathcal{F}, \mathbb{P})$上的随机变量，且$\mathbb{E}[Z] = 1$。以$Z$为密度的概率$\mathbb{Q}$为
$$ \mathbb{Q}(A) = \mathbb{E}\big[Z \mathbf{1}_A\big] , \qquad A \in \mathcal{F} . $$
我们记$Z = d\mathbb{Q}/d\mathbb{P}$，并记$\mathbb{E}_\mathbb{Q}$为$\mathbb{Q}$下的期望。从$\mathbb{P}$到$\mathbb{Q}$的过渡称为**概率变换**。
:::

$\mathbb{Q}$是一个概率：$\mathbb{Q}(\Omega) = \mathbb{E}[Z] = 1$，且可数可加性由级数的单调收敛得到。这是 N6 中带密度的测度（@prop:mct-density-measure），且$\mathbb{P}(A) = 0$蕴含$\mathbb{Q}(A) = 0$。Radon–Nikodym 定理（N6，@thm:radn-radon-nikodym）给出逆命题：每个在$\mathcal{F}$上具有这一性质的$\mathbb{Q}$都有密度$Z$，且几乎必然唯一。

::: proposition prop:pexp-change-law (概率变化下的期望值)
设 $\mathbb{Q}$ 关于 $\mathbb{P}$ 的密度为 $Z$。

1. 对每个随机变量$Y \ge 0$，$\mathbb{E}_\mathbb{Q}[Y] = \mathbb{E}[YZ]$。随机变量$Y$是$\mathbb{Q}$-可积的，当且仅当$YZ$是$\mathbb{P}$-可积的，此时同一公式成立。
2. 如果$Z > 0$几乎必然成立，则$\mathbb{P}$关于$\mathbb{Q}$的密度为$1/Z$。
3. 若$X$是随机变量，它在$\mathbb{Q}$下的分布为$\mu_X^\mathbb{Q}(B) = \mathbb{E}[Z \mathbf{1}\{X \in B\}]$。若对可测的$h \ge 0$有$Z = h(X)$，则$\mu_X^\mathbb{Q}$关于$X$在$\mathbb{P}$下的分布$\mu_X$有密度$h$。
:::

::: proof
1. 对于$Y = \mathbf{1}_A$，该公式就是$\mathbb{Q}$的定义。由线性性，它推广到非负简单$Y \ge 0$，再由标准机器推广到每个$Y \ge 0$：取简单$0 \le Y_k \uparrow Y$，利用$\mathbb{Q}$下和$\mathbb{P}$下的单调收敛，因为$Y_k Z \uparrow YZ$。可积情形由$Y^+$和$Y^-$得到。

2. 由第1部分及几乎必然定义的$Y = \mathbf{1}_A / Z$，得$\mathbb{E}_\mathbb{Q}[\mathbf{1}_A / Z] = \mathbb{E}[\mathbf{1}_A \mathbf{1}\{Z > 0\}] = \mathbb{P}(A)$。

3. 第一个公式是第1部分取$Y = \mathbf{1}\{X \in B\}$。若$Z = h(X)$，则由@thm:pexp-change-variables得$\mathbb{E}[h(X) \mathbf{1}\{X \in B\}] = \int_B h \, d\mu_X$。
:::

在@ex:pexp-reweight-coin中，密度是$Z = h(H)$，其中$h(k) = (2p)^k (2(1 - p))^{10 - k}$。由第3部分，$H$在$\mathbb{Q}$下的分布具有权重$h(k) \binom{10}{k} 2^{-10} = \binom{10}{k} p^k (1 - p)^{10 - k}$，即参数为$p$的二项分布。@fig:pexp-tilt展示了密度和这两个分布。

::: figure fig:pexp-tilt {fig=p3-pexp-tilt width=1.0 panels=2}
一枚公平硬币被重新加权为正面概率为$\mathbb{P}(\text{head}) = 0.7$的硬币，进行十次抛掷。(a) 对数尺度下正面次数$H$的密度$Z$：当$H \le 6$时低于虚线$1$，当$H \ge 7$时高于该线。(b) $\mathbb{P}$下的$H$分布为参数$p = \frac12$的二项分布，$\mathbb{Q}$下的分布为参数$p = 0.7$的二项分布。第二个分布的每个条形是第一个分布对应条形乘以$Z$。
:::

## 指数倾斜

@ex:pexp-reweight-coin中的密度有特殊形式。当$\theta = \log\frac{p}{1 - p}$时，它为$Z = e^{\theta H} / \mathbb{E}[e^{\theta H}]$，因为$\mathbb{E}[e^{\theta H}] = \big(\frac{1 + e^\theta}{2}\big)^{10}$。一般地，设$X$为随机变量，其矩母函数$M(\theta) = \mathbb{E}[e^{\theta X}]$在某个$\theta$附近有限。$\mathbb{P}$关于$X$的指数倾斜，是把概率改变为具有该密度的概率。
$$ Z_\theta = \frac{e^{\theta X}}{M(\theta)} . $$ {#eq:pexp-tilt}
由@prop:pexp-change-law的第1部分，倾斜概率下$X$的均值为$\mathbb{E}[X e^{\theta X}] / M(\theta) = M'(\theta)/M(\theta)$，其中在内部点附近，可用控制收敛定理将求导移入积分内。因此，这种倾斜把$X$的均值移到选定的值。第八章用它证明克拉默定理：通过倾斜使样本均值的稀有取值变为典型值，并为此付出密度的代价。

::: pitfall pit:pexp-singular-sequences (无限序列没有密度)
对于$n$次抛掷，密度为$Z_n = (2p)^{H_n} (2(1 - p))^{n - H_n}$；无限次抛掷则没有密度。由强大数定律，在$\mathbb{P}$下$H_n/n \to \frac12$几乎必然成立，在$\mathbb{Q}$下$H_n/n \to p$几乎必然成立。因此事件$\{H_n/n \to p\}$在$\mathbb{P}$下的概率为$0$，在$\mathbb{Q}$下的概率为$1$。两个分布相互奇异。模拟中的权重体现了这一点：$\mathbb{E}[Z_n^2] = 1.16^n$，在$n = 10$下等于$4.41$，在$n = 100$下约为$2.8 \times 10^6$，所以加权平均值在长序列中变得无用。
:::

::: check chk:pexp-change-measure
1. 设$\mathbb{P}$在$\{1, \ldots, 6\}$上均匀分布，并设$Z(k) = k/3.5$。求$\mathbb{Q}(\{6\})$和$\mathbb{E}_\mathbb{Q}[X]$，其中$X(k) = k$。
2. 设$\mathbb{P}$下$X$服从标准正态分布，且$Z = e^{\theta X - \theta^2/2}$。求$\mathbb{Q}$下$X$的分布律。
3. 在@def:pexp-change-measure中，为什么必须有$\mathbb{E}[Z] = 1$？
:::
