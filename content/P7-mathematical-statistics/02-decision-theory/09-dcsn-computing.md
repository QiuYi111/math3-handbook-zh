---
title: 计算极小极大规则
---

@thm:dcsn-minimax-finite的证明并没有找出最不利先验。本节用重复博弈来计算它。

## 重复博弈

设$\Theta = \{\theta_1, \ldots, \theta_k\}$，其中$k \ge 2$；设$\delta_1, \ldots, \delta_J$是有限多个规则，并设所有风险$R(\theta_i, \delta_j)$都在$[0, 1]$中。一名玩家持有先验，通过指数因子[@arorahazankale2012]给风险较大的参数更大的权重。另一名玩家对每个先验给出最佳规则。

::: algorithm alg:dcsn-least-favorable (用乘法权重求最不利先验)
输入：风险$R(\theta_i, \delta_j)$，回合数$N$。输出：先验$\bar\pi$，随机化规则$\bar\delta$，以及界$V_- \le V_+$。

1. 设$\eta = \sqrt{8 \ln k/N}$，并对$i = 1, \ldots, k$设$G_i = 0$。
2. 在每一轮$t = 1, \ldots, N$，让$\pi^{(t)}_i = e^{\eta G_i} / \sum_l e^{\eta G_l}$。找一个对先验$\pi^{(t)}$贝叶斯风险最小的规则$\delta_{j_t}$。对每个$i$，把$R(\theta_i, \delta_{j_t})$加到$G_i$上。
3. 设$\bar\pi = \frac1N \sum_t \pi^{(t)}$。让$\bar\delta$以概率$\frac1N \, \lvert \{t : j_t = j\} \rvert$选择规则$\delta_j$。
4. 返回$V_- = \min_j r(\bar\pi, \delta_j)$和$V_+ = \max_i R(\theta_i, \bar\delta) = \max_i \frac{G_i}{N}$。
:::

```go file=examples/P7/risk/risk.go region=play
for range rounds {
    p := weights(total, eta)
    j := best(risk, p)
    share[j] += 1 / n
    for i := range p {
        prior[i] += p[i] / n
        total[i] += risk[j][i]
    }
}
```

::: proposition prop:dcsn-play (N 轮后的差距) {lean="none: Mathlib has Hoeffding's lemma, but no repeated games"}
设$V$为$\delta_1, \ldots, \delta_J$的随机混合的最小最大风险。则@alg:dcsn-least-favorable的个数满足
$$ V_- \le V \le V_+ \le V_- + \sqrt{\frac{\ln k}{2N}} . $$ {#eq:dcsn-gap}
:::

::: proof
混合规则的最大风险至少是它关于$\bar\pi$的贝叶斯风险，而后者至少为$V_-$。规则$\bar\delta$是一个最大风险为$V_+$的混合规则。这就证明了前两个不等式。

设$G_i^{(t)}$为$G_i$在$t$轮之后的值，且设$W_t = \sum_i e^{\eta G_i^{(t)}}$。则$W_0 = k$，且$W_t/W_{t - 1} = \sum_i \pi^{(t)}_i e^{\eta R(\theta_i, \delta_{j_t})}$。这是变量$Y$取值于$[0, 1]$时的$e^{\eta Y}$的平均值，以及平均值$\rho_t = r(\pi^{(t)}, \delta_{j_t})$。由@lem:lln-hoeffding-lemma可知$Y - \rho_t$至多为$e^{\eta \rho_t + \eta^2/8}$。对所有轮次求积，并使用$W_N \ge e^{\eta N V_+}$：
$$ \eta N V_+ \le \ln k + \eta \sum_{t = 1}^N \rho_t + \frac{\eta^2 N}{8} . $$
因为$\delta_{j_t}$是关于$\pi^{(t)}$的最佳规则，所以对每个$j$都有$\rho_t \le r(\pi^{(t)}, \delta_j)$。对$t$取平均，得到对每个$j$都有$\frac1N \sum_t \rho_t \le r(\bar\pi, \delta_j)$，因而它至多为$V_-$。所以$V_+ \le V_- + \frac{\ln k}{\eta N} + \frac{\eta}{8}$。对选定的$\eta$，两项都是$\sqrt{\ln k/(8N)}$。
:::

对于概率为$\frac12$和$\frac34$的硬币，以及三次抛掷的$16$种非随机化检验，$N = 100{,}000$轮给出$V_- = 0.3382$和$V_+ = 0.3383$。精确值是$\frac{23}{68} = 0.33824$。先验为$\bar\pi = (0.529, 0.471)$，份额是$0.431$（对应$m = 3$）和$0.569$（对应$m = 2$），如@ex:dcsn-coin。差距的界@eq:dcsn-gap为$0.0019$。要得到精确答案，需要解一个线性规划。

## 区间内的正态均值

设$X$服从分布$N(\theta, 1)$，其中$\theta$已知属于$[-m, m]$，损失函数为平方误差。

取在$m$和$-m$处各有质量$\frac12$的先验。似然分别与$e^{mx}$和$e^{-mx}$成正比，所以后验均值是$\delta_m(x) = m \tanh(mx)$。它在两端的风险相同。如果它在这个区间内不大于两端，那么由@thm:dcsn-minimax可知$\delta_m$是最小最大准则。我们用数值积分计算风险。

| $m$ | $\delta_m$在$\pm m$处的风险 | $\delta_m$在$0$处的风险 | 最佳规则$cX$ | $\delta_m$的最大风险 |
| --- | --- | --- | --- | --- |
| $0.5$ | $0.1990$ | $0.0434$ | $0.2000$ | 在两端 |
| $1$ | $0.4496$ | $0.3943$ | $0.5000$ | 在两端 |
| $1.5$ | $0.4438$ | $1.2165$ | $0.6923$ | 在$0$处 |

规则$cX$的风险为$c^2 + (1 - c)^2 \theta^2$。它在$[-m, m]$上的最大值在$c = \frac{m^2}{1 + m^2}$时最小，此时为$\frac{m^2}{1 + m^2}$，即第四列。George Casella 与 William Strawderman 证明了：当$m \le m_0$且$m_0 \approx 1.0567$时，$\delta_m$是最小最大准则[@casellastrawderman1981]。对$m = 1.5$，$0$处的风险大于$X$本身的风险@fig:dcsn-bounded-mean。在@exr:dcsn-three-points中，一个在$0$处也有第三点的先验给出的最小最大值接近$0.556$。

::: figure fig:dcsn-bounded-mean {fig=p7-dcsn-bounded-mean width=1.0 panels=2}
(a) 对$m = 0.5$、$1$和$1.5$的规则$m \tanh(mx)$。虚线是规则$x$。(b) 它们的风险，适用于$\lvert \theta \rvert \le m$。对$m = 0.5$和$m = 1$，风险在区间的两端（点）最大。对$m = 1.5$，风险在$0$处最大。
:::

::: check chk:dcsn-computing
1. 若$k = 2$，且差距必须至多为$0.001$，@eq:dcsn-gap要求多少轮？
2. 问题的风险在于$[0, 5]$。我们如何使用@alg:dcsn-least-favorable，以及差距的上界是什么？
3. 证明$\lvert \delta_m(x) \rvert < m$，并证明当$x \to 0$时$\delta_m(x)/x \to m^2$。对小的$m$，把它与最佳规则$cX$作比较。
:::
