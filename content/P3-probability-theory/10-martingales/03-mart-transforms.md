---
title: 投注策略作为变换
---

在知道第$n - 1$轮的结果后，策略据此选择第$n$轮的下注额。若$X_n$是某个玩家每轮下注$1$时的财富，则另一个玩家在第$n$轮下注$H_n$时，该轮赢得的金额为$H_n (X_n - X_{n-1})$。

::: definition def:mart-predictable (可预测过程与鞅变换)
如果对每个$n \ge 1$，$H_n$都是$\mathcal{F}_{n-1}$-可测的，则称过程$(H_n)_{n \ge 1}$对于$(\mathcal{F}_n)$是**可预测**的。对于适应过程$(X_n)_{n \ge 0}$和可预测过程$(H_n)$，$X$关于$H$的**鞅变换**是
$$ (H \cdot X)_n = \sum_{k=1}^n H_k (X_k - X_{k-1}) , \qquad (H \cdot X)_0 = 0 . $$ {#eq:mart-transform}
:::

这个变换是一个离散随机积分$\int H \, dX$。输后下注$2$、赢后下注$1$的策略是可预测的，因为$H_k$只依赖于第$k - 1$次抛掷。

::: theorem thm:mart-transform (你无法战胜公平游戏。)
设$(X_n)$是适应过程，设$(H_n)$是可预测过程，且对常数$c_n$有$\lvert H_n \rvert \le c_n$。

1. 如果$(X_n)$是鞅，那么$(H \cdot X)_n$是鞅。
2. 如果$(X_n)$是子鞅，且对每个$n$有$H_n \ge 0$，那么$(H \cdot X)_n$是子鞅。超鞅也有同样结论。

特别地，对第1部分中的每个$n$，$\mathbb{E}[(H \cdot X)_n] = 0$。
:::

::: proof
$(H \cdot X)_n$是$\mathcal{F}_n$-可测的，因为$H_k$是$\mathcal{F}_{k-1}$-可测的，且对$k \le n$，$X_k, X_{k-1}$是$\mathcal{F}_k$-可测的。它可积，因为$\lvert H_k (X_k - X_{k-1}) \rvert \le c_k (\lvert X_k \rvert + \lvert X_{k-1} \rvert)$。有界变量$H_{n+1}$是$\mathcal{F}_n$-可测的，因此可以提取已知部分（@thm:cexp-properties，第4部分），得到
$$ \mathbb{E}\big[(H \cdot X)_{n+1} - (H \cdot X)_n \bigm| \mathcal{F}_n\big] = \mathbb{E}[H_{n+1} (X_{n+1} - X_n) \mid \mathcal{F}_n] = H_{n+1} \, \mathbb{E}[X_{n+1} - X_n \mid \mathcal{F}_n] . $$
在第1部分中，最后一个因子是$0$。在第2部分中，它是$\ge 0$，$H_{n+1}$也是如此。对于超鞅，对$-X$应用第2部分。对于$0$时刻取值为$0$的鞅，其均值为$0$。
:::

可预测性很重要：一个在下注前知道抛硬币结果的玩家取$H_k = X_k - X_{k-1}$，并在$n$次公平抛掷中赢得$n$。对$H$的界只保证每一项可积。例如，对每个$n$都有$H_n, X_n \in L^2$也就够了（@exr:mart-transform-l2）。

加倍策略是$H_k = 2^{k-1} \mathbf{1}\{\tau \ge k\}$的变换，其中$\tau$是首次获胜的那次抛掷。事件$\{\tau \ge k\}$表示前$k - 1$次抛掷都输，所以$H$是可预测的，且$\lvert H_k \rvert \le 2^{k-1}$。由@thm:mart-transform，在每个固定时刻$n$，收益的均值为$0$。收益$1$只在无界的随机时刻$\tau$出现，所以问题就转到了停止时间上。

::: check chk:mart-transforms
1. $H_n = \mathbf{1}\{X_{n-1} > 0\}$对于$(X_n)$的自然滤子是可预测的吗？$H_n = \mathbf{1}\{X_{n+1} > X_n\}$呢？
2. 对于鞅$X$，若每个$X_n \in L^2$且$H_n = X_{n-1}$，证明$(H \cdot X)_n = \frac12\big(X_n^2 - X_0^2 - \sum_{k \le n} (X_k - X_{k-1})^2\big)$。公平随机游走时，它是多少？
:::
