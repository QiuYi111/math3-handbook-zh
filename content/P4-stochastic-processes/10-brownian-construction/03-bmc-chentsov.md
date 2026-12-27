---
title: 科尔莫戈罗夫-切恩索夫定理
---

假设我们已知一个过程在二进制时间点上的取值。如果它的路径在这些点构成的集合上一致连续，它就能延拓为所有时间上的连续路径。所以问题在于：步长是否足够快地缩小，而且对所有网格网格都同时成立。增量矩的一个界决定了这一点。

回顾N3：定义在集合$A \subseteq \mathbb{R}$上的函数$f$称为（阶数为$\gamma > 0$的）霍尔德连续，如果存在$L$，使得对所有$s, t \in A$都有$\lvert f(t) - f(s) \rvert \le L \lvert t - s \rvert^\gamma$。在有界集上，$\gamma$越大，要求越强。N3取$\gamma \le 1$。我们也允许$\gamma > 1$，但这时只有区间上的常值函数才具有这一性质。

::: theorem thm:bmc-kolmogorov-chentsov (科尔莫戈罗夫-切恩索夫定理) {lean="none: Mathlib has the moment condition IsKolmogorovProcess but not the Kolmogorov-Chentsov theorem"}
设$(X_t)_{t \ge 0}$是一个实值过程。假设存在$\alpha, \beta > 0$，且对每个$T > 0$都存在常数$C_T$，使得
$$ \mathbb{E} \lvert X_t - X_s \rvert^\alpha \le C_T \lvert t - s \rvert^{1 + \beta} \qquad \text{for all } s, t \in [0, T] . $$ {#eq:bmc-moment}
那么$X$有一个修正$\tilde X$，使得$\tilde X$的每条路径都连续，而且对每个$\gamma \in (0, \beta/\alpha)$和每个$T > 0$，每条路径在$[0, T]$上都是阶数为$\gamma$的霍尔德连续函数。
:::

这就是**科尔莫戈罗夫-切恩索夫定理**。霍尔德常数$L$依赖于路径，并依赖于$\gamma$和$T$。

指数分成两部分。在$[0, 1]$中有$2^n$段长度为$2^{-n}$的步，其中最大的一步被所有步之和所控制。$1 + \beta$中的$1$用来支付这么多步的代价，剩下的$\beta$留给光滑性。

@fig:bmc-dyadic展示了证明的想法。要比较两个二进制时间$s < t$，从它们是相邻点的那个尺度开始，再逐级走到更细的尺度。每下的一个尺度，两侧各至多增加一步。

::: figure fig:bmc-dyadic {fig=p4-bmc-dyadic width=1.0}
$s = \frac{15}{64}$和$t = \frac{21}{64}$两个二进制时间点之间的链。每一行是一个网格$D_n$，步长为$2^{-n}$。两条链分别从$D_3$的相邻点$s_3 = \frac18$和$t_3 = \frac14$出发，在第$6$层到达$s$和$t$。在相邻两行之间，一条链要么原地不动，要么沿更细的网格走一步。
:::

::: proof
设$D_n = \{k 2^{-n} : k = 0, 1, 2, \ldots\}$，$D = \bigcup_n D_n$。固定一个整数$N \ge 1$，令
$$ M_n = \max_{0 \le k < N 2^n} \big\lvert X_{(k+1) 2^{-n}} - X_{k 2^{-n}} \big\rvert $$
是网格$D_n$在$[0, N]$中的最大步长。

*第1步：步长缩减。* 非负数的最大值不超过它们的和。所以由@eq:bmc-moment（取$T = N$）得，
$$ \mathbb{E}[M_n^\alpha] \le \sum_{k < N 2^n} \mathbb{E} \big\lvert X_{(k+1) 2^{-n}} - X_{k 2^{-n}} \big\rvert^\alpha \le N 2^n \, C_N \, 2^{-n(1 + \beta)} = N C_N 2^{-n \beta} . $$ {#eq:bmc-max-step}
设$0 < \gamma < \beta/\alpha$。由单调收敛得$\mathbb{E} \sum_n (2^{n \gamma} M_n)^\alpha \le N C_N \sum_n 2^{-n(\beta - \alpha \gamma)} < \infty$。因此该级数几乎必然收敛，于是
$$ K = \sup_n 2^{n \gamma} M_n < \infty \quad \text{almost surely} . $$ {#eq:bmc-steps}

*第2步：链式比较。* 设$K(\omega) < \infty$，并设$s < t$是$D \cap [0, N]$中的点，满足$t - s < 1$。选取$m \ge 0$，使得$2^{-(m+1)} \le t - s < 2^{-m}$。对$n \ge m$，令$s_n$为$D_n$中满足$s_n \le s$的最大点，并同样定义$t_n$。那么$s_m$和$t_m$在$D_m$中相等或相邻，因为$t - s < 2^{-m}$。差$s_{n+1} - s_n$是$0$或$2^{-(n+1)}$，所以$\lvert X_{s_{n+1}} - X_{s_n} \rvert \le M_{n+1}$；对$t$也有同样的结论。由于$s, t \in D$，对所有充分大的$n$都有$s_n = s$和$t_n = t$。沿从$s$到$s_m$、再到$t_m$、再到$t$的链使用三角不等式，得到
$$ \lvert X_t - X_s \rvert \le M_m + 2 \sum_{n > m} M_n \le 2 K \sum_{n \ge m} 2^{-n \gamma} = \frac{2K}{1 - 2^{-\gamma}} \, 2^{-m \gamma} \le \frac{2^{1 + \gamma} K}{1 - 2^{-\gamma}} \, (t - s)^\gamma . $$ {#eq:bmc-chain}
在最后一步中，$2^{-m} \le 2 (t - s)$。若$t - s \ge 1$，就把$[s, t]$在点$s + \frac12, s + 1, \ldots$处切成至多$2N$段，再把各段的界相加。所以$X$在$D \cap [0, N]$上是阶数为$\gamma$的霍尔德连续函数。

*第3步：构造修正。* 设$\Omega_0$是所有$\omega$组成的集合，使得对每个整数$N \ge 1$和每个有理数$\gamma \in (0, \beta/\alpha)$，商$\lvert X_t - X_s \rvert / \lvert t - s \rvert^\gamma$在所有满足$s \ne t$且属于$D \cap [0, N]$的【（s, t）】上一致有界。这是可数多个变量上的可数多个条件，所以$\Omega_0$是事件，且由前两步得$\mathbb{P}(\Omega_0) = 1$。

对$\omega \in \Omega_0$，路径在$D \cap [0, N]$上对每个$N$都是一致连续的。所以由@thm:cmpl-extension，它有唯一的连续延拓$t \mapsto \tilde X_t(\omega)$到$[0, \infty)$上。对$\omega \notin \Omega_0$，令$\tilde X_t(\omega) = 0$对所有$t$成立。商的界在取极限后仍成立，而在$[0, N]$上对一个阶数的界也给出对每个更小阶数的界。因此$\tilde X$的每条路径都具有所说的性质。令$\tau_n(t)$为$D_n$在$[0, t]$中的最大点，则$\tilde X_t = \lim_n X_{\tau_n(t)} \mathbf{1}_{\Omega_0}$是随机变量的极限，所以$\tilde X_t$是随机变量。

*第4步：它是修正。* 固定$t$。由马尔可夫不等式和@eq:bmc-moment，对$\varepsilon > 0$和$T \ge t$有
$$ \mathbb{P}\big(\lvert X_{\tau_n(t)} - X_t \rvert > \varepsilon\big) \le \varepsilon^{-\alpha} \, C_T \, 2^{-n (1 + \beta)} \to 0 . $$
所以$X_{\tau_n(t)} \to X_t$依概率成立，且$X_{\tau_n(t)} \to \tilde X_t$几乎必然成立。依概率极限在零测集上是唯一的，因此$\tilde X_t = X_t$几乎必然成立。
:::

这个证明在一个依赖于$t$的零测集上改动了$X_t$。这是允许的，因为第4步只处理一个固定的时间。它还说明了哪些值重要：$\tilde X$只依赖于$X$在二进制时间点上的取值。

::: example ex:bmc-poisson-fails (指数1并不够)
设$N$是速率为$1$的泊松过程。对$\lvert t - s \rvert \le 1$和每个$\alpha > 0$，有$\mathbb{E} \lvert N_t - N_s \rvert^\alpha \le c_\alpha \lvert t - s \rvert$，其中$c_\alpha = \sum_{k \ge 1} k^\alpha / k!$，这是因为当$h \le 1$且$k \ge 1$时$\mathbb{P}(N_h = k) \le h^k / k! \le h / k!$。当$\lvert t - s \rvert > 1$时，左边在$[0, T]$上有界。所以@eq:bmc-moment以$\beta = 0$成立，对每个$\alpha$都成立。但$N$的任何修正都不是路径连续的。若有连续的修正，由@prop:bmc-indistinguishable它就会与$N$不可区分，而$N$的路径有跳跃。所以条件$\beta > 0$不能去掉。
:::

::: remark rem:bmc-metric (其他状态空间)
证明只用到三角不等式和$\mathbb{R}$的完备性。它对取值于完备可分度量空间$(S, \rho)$的过程也逐字成立，只要把$\lvert X_t - X_s \rvert$换成$\rho(X_s, X_t)$。在$\Omega_0$之外，取$S$的一个固定点作为取值。
:::

::: check chk:bmc-chentsov
1. 一个过程在$[0, \infty)$上满足$\mathbb{E} \lvert X_t - X_s \rvert^6 \le 5 \lvert t - s \rvert^2$。定理对哪些阶数给出霍尔德连续路径？
2. 证明在哪里用到$\beta > 0$，在哪里用到$\gamma < \beta/\alpha$？
3. 在@fig:bmc-dyadic中，链在$3$层和$6$层之间，在$s$的一侧走了哪些步，在$t$的一侧又走了哪些步？
:::
