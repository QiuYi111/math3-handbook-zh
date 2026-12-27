---
title: 本章小结
---

- 一枚公平硬币投掷$n$次，出现至少$xn$次正面的概率，当$x > \frac12$时，衰减如$e^{-nI(x)}$，其中$I(x) = x \log(2x) + (1 - x)\log(2(1 - x))$（@eq:ldev-coin-bounds）。远离均值时，正态近似会给出错误的指数（@pit:ldev-clt-tails）。
- 累积量生成函数$\Lambda(\theta) = \log \mathbb{E}[e^{\theta X}]$是凸函数（@def:ldev-cumulant，@prop:ldev-convex）。其勒让德变换$I(x) = \sup_\theta (\theta x - \Lambda(\theta))$是速率函数（@def:ldev-rate）。它凸、下半连续，且仅在均值处为$0$（@prop:ldev-rate-properties）。@prop:ldev-rate-table列出了伯努利、泊松、正态和指数分布的速率函数，@alg:ldev-rate给出了计算方法。
- Cramér上界（@thm:ldev-upper）：对每个$n$及任意$x \ge m$，有$\mathbb{P}(S_n \ge nx) \le e^{-nI(x)}$。Hoeffding不等式是同一个上界，只是速率更小：@eq:ldev-hoeffding-rate。
- 倾斜分布$\mu_\theta(dy) = e^{\theta y - \Lambda(\theta)} \mu(dy)$的均值是$\Lambda'(\theta)$，方差是$\Lambda''(\theta)$（@def:ldev-tilted，@prop:ldev-tilted-mean）。它把罕见事件变成典型事件，而权重$e^{-\theta S_n + n\Lambda(\theta)}$用来修正这一变换。
- Cramér定理（@thm:ldev-cramer）：$S_n/n$的分布满足大偏差原理，速率函数为$I$（@def:ldev-ldp），且$\frac1n \log \mathbb{P}(S_n \ge nx) \to -I(x)$。下界把分布倾斜到均值$x$，再应用弱大数定律。
- 相对熵$H(\nu \mid \mu) = \sum_a \nu_a \log(\nu_a/\mu_a)$不小于$0$，仅在$\nu = \mu$时取等号（@def:ldev-relative-entropy，@prop:ldev-gibbs）。类型方法把每个经验分布的概率限制在$e^{-nH(\nu \mid \mu)}$以内，最多差一个因子$(n + 1)^k$（@prop:ldev-types-count）。
- Sanov定理（@thm:ldev-sanov）：有限字母表上的经验分布满足大偏差原理，速率函数为$H(\cdot \mid \mu)$。由收缩原理，Cramér速率是均值为$x$的分布的最小相对熵，在倾斜分布处取到（@thm:ldev-contraction）。
- 对稀有概率的倾斜估计，其相对方差至多为$e^{-nI(x)}/p - 1$；对硬币，它最多按$n + 1$增长（@prop:ldev-importance，@alg:ldev-tilted）。Lundberg不等式把破产概率限制在$e^{-Ru}$以内（@prop:ldev-lundberg）。Chernoff信息@eq:ldev-chernoff-information是两个分布之间似然比检验的误差指数。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Lambda(\theta)$ | 累积量生成函数$\log \mathbb{E}[e^{\theta X}]$ | @sec:ldev-legendre |
| $D_\Lambda$ | 满足$\Lambda(\theta) < \infty$的$\theta$组成的集合 | @sec:ldev-legendre |
| $I(x)$ | 速率函数，即$\Lambda$的勒让德变换 | @sec:ldev-rare |
| $\mu_\theta$，$\mathbb{P}_\theta$ | 倾斜分布与倾斜概率 | @sec:ldev-tilting |
| $W$ | 权重$e^{-\theta S_n + n\Lambda(\theta)}$ | @sec:ldev-tilting |
| $r$ | $X_1$的本质下确界 | @sec:ldev-cramer |
| $s$ | $X_1$的本质上确界 | @sec:ldev-cramer |
| $H(\nu \mid \mu)$ | $\nu$相对于$\mu$的相对熵 | @sec:ldev-sanov |
| $h(\nu)$ | 熵$-\sum_a \nu_a \log \nu_a$ | @sec:ldev-sanov |
| $L_n$，$T_n(\nu)$ | 经验分布与$\nu$的类型类 | @sec:ldev-sanov |
| $\Delta$ | 有限字母表上分布的单纯形 | @sec:ldev-sanov |
| $\psi(u)$，$R$ | 破产概率与Lundberg指数 | @sec:ldev-uses |
| $C$ | 两个分布的Chernoff信息 | @sec:ldev-uses |
