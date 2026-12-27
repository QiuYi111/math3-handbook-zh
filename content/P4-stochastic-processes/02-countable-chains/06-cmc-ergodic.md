---
title: 遍历定理
---

P1 陈述了有限链的遍历定理并给出了证明概要（@thm:markov-ergodic）。借助游程可在可数集上给出完整证明：从固定状态出发的每个游程都给和式加上一个独立项，其余由强大数定律完成。对于$S$上的分布$\pi$，以及满足$\sum_y \pi(y) |f(y)| < \infty$的函数$f : S \to \mathbb{R}$，记 $\pi(f) = \sum_y \pi(y) f(y)$。

::: theorem thm:cmc-ergodic (马尔可夫链的遍历定理) {lean="none: the ergodic theorem for chains needs recurrence theory, which Mathlib does not have"}
设$P$不可约且正回返，其平稳分布为$\pi$。设$f : S \to \mathbb{R}$满足$\sum_y \pi(y) |f(y)| < \infty$。则对每个初始分布$\mu$，
$$ \frac1n \sum_{k=0}^{n-1} f(X_k) \to \pi(f) \quad \mathbb{P}_\mu\text{-almost surely} . $$ {#eq:cmc-ergodic}
:::

::: proof
首先设$f \ge 0$，并对固定状态$x$取$\mu = \delta_x$。令
$$ Y_k = \sum_{j = \tau_x^{(k-1)}}^{\tau_x^{(k)} - 1} f(X_j) $$
为第$k$次从$x$出发的游程中$f$的总和。它是$E_k$的函数，所以由@prop:cmc-excursions-iid可知，在$\mathbb{P}_x$下各$Y_k$独立同分布。和$Y_1$恰好把$f(y)$对第一次游程中每次访问$y$计一次，所以由@eq:cmc-excursion-measure得$\mathbb{E}_x[Y_1] = \sum_y \mu_x(y) f(y)$。由@thm:cmc-invariant-measure和@eq:cmc-kac得$\mu_x = m_x \pi$，从而$\mathbb{E}_x[Y_1] = m_x \pi(f) < \infty$。由均值有限的独立同分布变量强大数定律（@prop:slaw-iid-truncation），$(Y_1 + \cdots + Y_k)/k \to m_x \pi(f)$几乎必然成立。

设$N = V_x(n)$为时刻$n$之前访问$x$的次数。时刻$0, \ldots, n - 1$包含前$N - 1$个游程，并位于前$N$步之内。由于$f \ge 0$，
$$ \sum_{k=1}^{N-1} Y_k \le \sum_{j=0}^{n-1} f(X_j) \le \sum_{k=1}^{N} Y_k . $$
由 @eq:cmc-visit-fraction 和 $N / n \to 1/m_x$ 可得，特别是 $N \to \infty$。将左边除以 $n$ 写成 $\frac{N - 1}{n}$ 乘以 $Y_1, \ldots, Y_{N-1}$ 的均值。它趋于 $\frac{1}{m_x} \, m_x \pi(f) = \pi(f)$，右边亦然。对一般的 $f$，将其应用于在 $\pi$ 下具有有限均值的 $f^+$ 与 $f^-$，再相减。

现在设$A$为$f$的平均值趋于$\pi(f)$的事件，并设$y \in S$。在$\mathbb{P}_y$下，由@prop:cmc-recurrent-closed可知，击中时间$T = \tau_x$几乎必然有限。对$n > T$，
$$ \frac1n \sum_{k=0}^{n-1} f(X_k) = \frac1n \sum_{k=0}^{T - 1} f(X_k) + \frac{n - T}{n} \cdot \frac{1}{n - T} \sum_{j=0}^{n - T - 1} f(X_{T + j}) . $$
第一项是有限和除以$n$，因此它趋近于$0$，且$(n - T)/n \to 1$。所以$\mathbf{1}_A = \mathbf{1}_A \circ \theta_T$在$\{T < \infty\}$上成立。由于$X_T = x$，强马尔可夫性质（@thm:mkv-strong-markov）给出$\mathbb{P}_y(A) = \mathbb{P}_x(A) = 1$。最后$\mathbb{P}_\mu(A) = \sum_y \mu(y) \mathbb{P}_y(A) = 1$。
:::

这是**马尔可夫链的遍历定理**。证明与周期无关，所以定理对周期链也成立。若$f \ge 0$且$\pi(f) = \infty$，用@prop:slaw-infinite-mean做同样的夹逼，可知平均值趋于$\infty$。取$f = \mathbf{1}_{\{y\}}$时，定理说明从任一初始状态出发，在$y$处的停留时间比例$V_y(n)/n$趋于$\pi(y)$。这推广了@eq:cmc-visit-fraction，后者要求从$y$出发。由于$0 \le V_y(n)/n \le 1$，由控制收敛定理得
$$ \frac1n \sum_{k=0}^{n-1} P^k(x, y) \to \pi(y) \quad \text{for all } x, y \in S . $$ {#eq:cmc-cesaro}

::: example ex:cmc-rain-ergodic (雨链所预测的内容)
对于雨链 @eq:cmc-rain-chain、@thm:cmc-ergodic，$f = \mathbf{1}_{\{1\}}$ 表明，无论从湿润开始还是从干燥开始，湿润天数的比例趋于 $\pi(1) = 269/1343 \approx 0.2003$。@ex:cmc-rain-spells 模拟的 $10^6$ 天数中，湿润天数的比例为 $0.1998$。记录中包含 $536$ 个湿润天，共 $2708$ 天，湿润比例为 $0.1979$。该定理是关于模型的，而记录并非模型的路径。记录包含 $30$ 个冬季，每个冬季约有 $90$ 天，每个冬季都有其自身的起始状态。$0.1979$ 与 $0.2003$ 的一致性并不能检验模型，因为 $a$ 和 $b$ 是基于相同的天数拟合的。只有连续湿润时段的长度才能检验模型（@exr:cmc-winters-compute）。针对两个连续状态函数的同一定理，也支持了 $a$ 和 $b$ 对 @sec:cmc-opening 的估计（@exr:cmc-pairs）。
:::

对于取$p = 0.4$和$f(x) = x$的反射游走，在$\pi(k) = \frac13 (\frac23)^k$下的平均值为$\pi(f) = \sum_k k \, \pi(k) = 2$。@fig:cmc-ergodic画出了从不同起点出发的五条路径的运行平均值。本章索引用例$0$中从 0 出发、走$10^6$步（原文此处沿用了“the index”，仅保留其编号）的路径，其平均值为$1.980$。

::: figure fig:cmc-ergodic {fig=p4-cmc-ergodic width=1.0}
反射游走（$p = 0.4$）的运行平均值 $\frac1n (X_0 + \cdots + X_{n-1})$，分别从状态 $0$、$0$、$10$、$20$、$40$ 出发，使用 numpy 随机种子 $8$，在 $n$ 下按对数尺度绘制。在 $n = 10^5$ 时，五条路径都在 $\pi(f) = 2$ 的 $0.15$ 以内。从 $40$ 出发的路径在 $n = 1000$ 时平均值仍高于 $3$。
:::

::: pitfall pit:cmc-slow-start (极限与起点无关，但收敛速度有关)
由$40$，取$p = 0.4$的反射游走到达$0$平均需要$40/(1 - 2p) = 200$步（由 Wald 等式），这些步上$X_k$的期望和为$4500$。由一步分析，从$h$出发的期望总和为$(5h^2 + 25h)/2$。除以$n$后，这第一段趋于$0$，正如证明所示。但在$n = 1000$时，它在平均值中仍平均贡献$4.5$，而极限是$2$。因此长期模拟常会丢掉每条路径的前一段。定理对给定$n$时这一项的大小没有任何说明。
:::

非正返的链没有平稳分布，且它在每个状态上停留的时间比例趋于零。

::: proposition prop:cmc-null-fraction (非正返的链) {lean="none: the proof rests on the ergodic theorem for Markov chains, which is not in Lean yet"}
设$P$不可约且不是正返的。对每个初始分布$\mu$和每个状态$y$，$V_y(n)/n \to 0$在$\mathbb{P}_\mu$下几乎必然成立。因此对每个有限集合$F \subseteq S$，满足$X_k \in F$的时刻$k < n$所占比例趋于$0$。
:::

::: proof
设链是暂留的。由@prop:markov-returns-geometric，访问$y$的次数在$\mathbb{P}_y$下几乎必然有限。在$\mathbb{P}_\mu$下，第一次访问$y$之后的路径是从$y$出发的链，由在$\tau_y$处的强马尔可夫性可得。所以访问次数在$\mathbb{P}_\mu$下几乎必然有限，且$V_y(n)$有界。设链是零常返的。则由@eq:cmc-visit-fraction可知，$V_y(n)/n \to 1/m_y = 0$在$\mathbb{P}_y$下几乎必然成立。@thm:cmc-ergodic证明的最后一部分，取$x = y$和$f = \mathbf{1}_{\{y\}}$，可将其推广到$\mathbb{P}_\mu$。对有限集合$F$，把各$y \in F$的比例相加即可。
:::

对于每一个不可约链和每一个起点，$V_y(n)/n \to 1/m_y$，且$1/\infty = 0$。一个瞬态状态的$m_y = \infty$，因为$\tau_y^+ = \infty$以正概率发生。在$\mathbb{Z}$上从种子$4$开始的简单随机游走，在$10^6$步中约有$0.0003$的比例停留在$0$。该游走是零常返的，而$P^{2n}(0, 0) \approx 1/\sqrt{\pi n}$预测这一比例约为$10^{-3}$。

::: check chk:cmc-ergodic
1. 对于$p = 0.4$的反射随机游走，求在$k < n$中满足$X_k \ge 3$的时间所占比例的极限。
2. 在$\{0, 1\}$上，具有$P(0, 1) = P(1, 0) = 1$的链，其周期为$2$。@thm:cmc-ergodic对此有何说法？$P^n(0, 0)$是否收敛？
3. 对于$p = 0.4$且$f(x) = 2^x$的反射随机游走，@thm:cmc-ergodic是否适用？平均值会怎样？
:::
