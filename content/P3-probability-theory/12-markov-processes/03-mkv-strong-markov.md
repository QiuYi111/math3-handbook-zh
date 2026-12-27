---
title: 强马尔可夫性质
---

兰兰以概率$0.6$上步，以概率$0.4$下步。设$\tau$为首次访问$3$的时间。时间$\tau$是随机的，但游走不需要提前查看未来来决定它。在$\tau$之后，游走应从$3$重新开始，因此$X_{\tau + 20} - X_\tau$的分布与从$0$出发走$20$步后的游走相同。@fig:mkv-strong-markov检验了这一点。模拟中$\tau$的均值为$14.82$，而沃尔德恒等式（@thm:mart-wald）给出$3 / 0.2 = 15$；$\tau$之后的平均增益为$4.05$，而理论值为$20 \cdot 0.2 = 4$。

::: figure fig:mkv-strong-markov {fig=p3-mkv-strong-markov width=1.0 panels=2}
该游走以概率$0.6$向上走，在首次到达$3$的停时$\tau$处截断，随机种子取自 numpy 的$13$。(a) 一条路径：$\tau$之前的部分为灰色，$\tau$之后的$20$步为彩色。(b)$10\,000$次运行中$X_{\tau + 20} - X_\tau$的频率，圆点为从$0$出发走$20$步后游走的分布。两者至多相差$0.006$。
:::

::: theorem thm:mkv-strong-markov (强马尔可夫性质)
设$(X_n)$为具有核$P$和初始律$\mu$的典范链，$\tau$为$(\mathcal{F}_n)$的停时。对每个在$\Omega$上有界的可测$F$及每个$A \in \mathcal{F}_\tau$，
$$ \mathbb{E}_\mu\big[F \circ \theta_\tau ; A \cap \{\tau < \infty\}\big] = \mathbb{E}_\mu\big[\mathbb{E}_{X_\tau}[F] ; A \cap \{\tau < \infty\}\big] . $$
因此，已知$\mathcal{F}_\tau$和$\tau < \infty$时，路径$X \circ \theta_\tau = (X_\tau, X_{\tau + 1}, \ldots)$的分布为$\mathbb{P}_{X_\tau}$。
:::

::: proof
根据$\mathcal{F}_\tau$（@def:mart-past-at-stopping）的定义，$A_n = A \cap \{\tau = n\}$在$\mathcal{F}_n$中。在$\{\tau = n\}$上，有$\theta_\tau = \theta_n$和$X_\tau = X_n$。因此由@eq:mkv-simple-markov可知，
$$ \mathbb{E}_\mu[F \circ \theta_\tau ; A_n] = \mathbb{E}_\mu[F \circ \theta_n ; A_n] = \mathbb{E}_\mu\big[\mathbb{E}_{X_n}[F] ; A_n\big] = \mathbb{E}_\mu\big[\mathbb{E}_{X_\tau}[F] ; A_n\big] . $$
集合$A_n$两两不交，其并集为$A \cap \{\tau < \infty\}$，且$F$有界。对$n$求和，由控制收敛定理（N6，@thm:mct-dominated）。
:::

这是**强马尔可夫性质**。对固定的$\tau = n$，它就是@eq:mkv-simple-markov。对会“向前看”的时间，它不成立。设$\sigma$为从$0$出发的游走中最后一个满足$X_n = 0$的$n \le 10$。在$\{\sigma \le 8\}$上，该游走在时刻$\sigma + 2$不在$0$。从$0$重新出发的游走，在时刻$2$回到$0$的概率为$2 \cdot 0.6 \cdot 0.4 = 0.48$。

可数集$S$上的两种用法。设$T_y = \min\{n \ge 1 : X_n = y\}$，令$T_y^{(k)}$为时刻$0$之后第$k$次访问$y$的时刻。则在$\{T_y^{(k)} < \infty\}$上有$T_y^{(k+1)} = T_y^{(k)} + T_y \circ \theta_{T_y^{(k)}}$，且$X_{T_y^{(k)}} = y$。取$F = \mathbf{1}_{\{T_y < \infty\}}$和$A = \Omega$的定理给出
$$ \mathbb{P}_y\big(T_y^{(k+1)} < \infty\big) = \mathbb{P}_y\big(T_y^{(k)} < \infty\big) \, \mathbb{P}_y(T_y < \infty) . $$
因此，返回$y$的次数是几何分布的，如 P1 的@prop:markov-returns-geometric所述。同样，取$\tau = T_y$、$A = \{T_y = j\}$和$F = \mathbf{1}_{\{X_{n-j} = y\}}$，得到首次通过分解
$$ P^n(x, y) = \sum_{j=1}^{n} \mathbb{P}_x(T_y = j) \, P^{n-j}(y, y) \quad (n \ge 1) . $$ {#eq:mkv-first-passage}

## 链的鞅

::: proposition prop:mkv-chain-martingale (链的鞅)
设$(X_n)$为具有核$P$的马尔可夫链，且$f$有界可测。则
$$ M_n = f(X_n) - f(X_0) - \sum_{k=0}^{n-1} (Pf - f)(X_k) $$
对$(\mathcal{F}_n)$是鞅。
:::

::: proof
$M_n$以$(2n + 2) \sup \lvert f \rvert$为界，且是适应的。其增量为$M_{n+1} - M_n = f(X_{n+1}) - Pf(X_n)$，由@prop:mkv-kernel-compose的第3部分给出$\mathbb{E}[f(X_{n+1}) \mid \mathcal{F}_n] = Pf(X_n)$。
:::

算子$P - I$的作用类似于导数：$f(X_n)$以速率$(Pf - f)(X_n)$漂移。在集合$D$上满足$Pf = f$的函数在$D$上是调和的，此时当链位于$D$中时，$f(X_n)$没有漂移。

::: proposition prop:mkv-harmonic-hitting (调和函数与击中)
设$A \in \mathcal{E}$，设$H_A = \min\{n \ge 0 : X_n \in A\}$，并设$f$在$E \setminus A$上有界可测且满足$Pf = f$。则$f(X_{n \wedge H_A})$在每个$\mathbb{P}_x$下都是鞅。若$\mathbb{P}_x(H_A < \infty) = 1$，则
$$ f(x) = \mathbb{E}_x\big[f(X_{H_A})\big] . $$
:::

::: proof
增量$f(X_{(n+1) \wedge H_A}) - f(X_{n \wedge H_A})$等于$\mathbf{1}_{\{H_A > n\}} (M_{n+1} - M_n)$，其中$M$来自@prop:mkv-chain-martingale，因为在$\{H_A > n\}$上有$Pf(X_n) = f(X_n)$。事件$\{H_A > n\}$属于$\mathcal{F}_n$，所以这是鞅变换（@thm:mart-transform）。因此$\mathbb{E}_x[f(X_{n \wedge H_A})] = f(x)$。当$n \to \infty$时，$\{H_A < \infty\}$上有$f(X_{n \wedge H_A}) \to f(X_{H_A})$，有界收敛定理给出该公式。
:::

在$\{0, \ldots, 6\}$上、以概率$p$上步的游走，取$A = \{0, 6\}$。设$f(0) = 0$和$f(6) = 1$。当$r = (1 - p)/p \ne 1$时，函数$f(i) = (r^i - 1)/(r^6 - 1)$在$\{1, \ldots, 5\}$上是调和的，且游走几乎必然到达$A$。因此$f(i) = \mathbb{P}_i(\text{reach } 6 \text{ before } 0)$，这就是 P1 的赌徒破产问题@prop:gamblers-ruin。Go 函数`HitBefore`用$p = 0.4$和种子$2$运行$10^5$次游走。它由 1、3、5 处的$1$、$3$和$5$，得到$0.0490$、$0.2285$和$0.6355$，与`HitExact`的精确值$0.04812$、$0.22857$和$0.63459$相对照。

结合收敛定理，该鞅还表明：对不可约常返链，若$f$在$S$上处处满足$Pf = f$，则它为常数。由@thm:mconv-doob，有界鞅$f(X_n)$几乎必然收敛。固定状态$y$。在$\mathbb{P}_y$下，链无限次返回$y$（P1，@prop:markov-returns-geometric）。由强马尔可夫性质，这些返回之间的游程相互独立，且每个游程以相同的概率$\mathbb{P}_y(T_x < T_y) > 0$访问$x$。因此链无限次访问每个状态$x$，且$f(X_n)$无限次取到值$f(x)$和$f(y)$。收敛序列只有一个极限，所以$f(x) = f(y)$对所有$x, y$。

::: check chk:mkv-strong-markov
1. 若$\tau$是停时，$\tau + 1$是停时吗？$\tau - 1$呢？
2. 在@fig:mkv-strong-markov中，为什么每次运行都有$X_\tau - X_{\tau - 1} = 1$，而$X_{\tau + 1} - X_\tau = 1$只以概率$0.6$成立？
3. 对于在$\{0, \ldots, 6\}$上的公平随机游走，证明$f(i) = i / 6$在$\{1, \ldots, 5\}$上是调和的，并求出$\mathbb{P}_2(\text{reach } 6 \text{ before } 0)$。
:::
