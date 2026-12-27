---
title: 典范链
---

AR(1) 链是由一列独立的服从正态分布的随机变量构造的。如果只给出核$P$和初始分布$\mu$，是否还存在这样的链？链在路径上的分布是被唯一确定的。若$(X_n)$是以核$P$和初始分布$\mu$为特征的链，则由@prop:mkv-kernel-compose的第3部分和塔式法则，
$$ \mathbb{P}(X_0 \in B_0, \ldots, X_n \in B_n) = \int_{B_0} \mu(dx_0) \int_{B_1} P(x_0, dx_1) \cdots \int_{B_n} P(x_{n-1}, dx_n) . $$ {#eq:mkv-fdd}
当$n = 1$时，右边是$\mathbb{E}[\mathbf{1}_{B_0}(X_0) P(X_0, B_1)]$；此后每一步都以同样的方式多一个积分。

::: definition def:mkv-canonical (典范链)
设$\Omega = E^{\mathbb{N}}$配备乘积 σ-代数，$X_n(\omega) = \omega_n$为坐标函数，$\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$。核为$P$、初始分布为$\mu$的**典范链**，是$\Omega$上的概率测度$\mathbb{P}_\mu$之下的一列$(X_n)$，它满足@eq:mkv-fdd对所有$n$和$B_0, \ldots, B_n \in \mathcal{E}$成立。记$\mathbb{P}_x$为$\mathbb{P}_{\delta_x}$，$\mathbb{E}_\mu$和$\mathbb{E}_x$为相应的均值。
:::

集合$\{X_0 \in B_0, \ldots, X_n \in B_n\}$构成一个生成乘积 σ-代数的 π-系。因此这样的$\mathbb{P}_\mu$至多只有一个（@thm:pspace-law-unique），并且每个以核$P$和初始分布$\mu$为特征的链，在$E^{\mathbb{N}}$上的分布都是$\mathbb{P}_\mu$。存在性由下一个定理给出。

::: theorem thm:mkv-ionescu-tulcea (Ionescu-Tulcea 定理)
设$(E, \mathcal{E})$为可测空间，$\mu$为$E$上的分布，$P$为$E$上的马尔可夫核。则$E^{\mathbb{N}}$上恰有一个概率测度$\mathbb{P}_\mu$满足@eq:mkv-fdd。当第$n$步的核依赖于全部过去，即$P_n$是从$E^{n+1}$到$E$的概率核时，结论同样成立。
:::

这就是 **Ionescu-Tulcea 定理**。我们只对可数集$S$证明它。给状态编号，使得$S \subseteq \mathbb{N} \subseteq \mathbb{R}$。令$\nu_{n+1}$为$\mathbb{R}^{n+1}$上的分布，它给$S^{n+1}$中的点$(x_0, \ldots, x_n)$赋予质量$\mu(x_0) P(x_0, x_1) \cdots P(x_{n-1}, x_n)$。由于$P$的每一行之和为$1$，$\nu_{n+2}(B \times \mathbb{R}) = \nu_{n+1}(B)$。Kolmogorov 扩张定理（@thm:indep-kolmogorov-extension）给出$\mathbb{R}^{\mathbb{N}}$上具有这些分布的概率，且它集中在$S^{\mathbb{N}}$上。对一般的$E$，没有拓扑，因此 Kolmogorov 证明中的紧集不再可用。Ionescu Tulcea 的证明用核来代替紧集，并且对$E$不需要任何条件[@ionescutulcea1949]。

平移$\theta \colon \Omega \to \Omega$为$\theta(\omega_0, \omega_1, \ldots) = (\omega_1, \omega_2, \ldots)$，且$\theta_n$是$\theta$作用$n$次。因此$X_k \circ \theta_n = X_{n+k}$，而$F \circ \theta_n$是从时刻$n$开始的路径上计算的变量$F$。对$\Omega$上任意有界可测的$F$，映射$x \mapsto \mathbb{E}_x[F]$是可测的。对$F = \mathbf{1}_{\{X_0 \in B_0, \ldots, X_k \in B_k\}}$，由@eq:mkv-fdd和@prop:mkv-kernel-compose的第1部分得出；π-λ 定理（N6，@thm:salg-pi-lambda）把它推广到所有可测集的指示函数，再由简单函数和单调收敛定理推广到所有$F$。

马尔可夫性质现在可表述为关于条件分布的陈述：已知$\mathcal{F}_n$，未来路径$X \circ \theta_n$的分布为$\mathbb{P}_{X_n}$。用符号表示，对每个有界可测的$F$，
$$ \mathbb{E}_\mu[F \circ \theta_n \mid \mathcal{F}_n] = \mathbb{E}_{X_n}[F] \quad \text{almost surely} . $$ {#eq:mkv-simple-markov}
对$F = \mathbf{1}_{\{X_0 \in B_0, \ldots, X_k \in B_k\}}$和$A = \{X_0 \in A_0, \ldots, X_n \in A_n\}$，$\mathbb{E}_\mu[F \circ \theta_n ; A]$和$\mathbb{E}_\mu[\mathbb{E}_{X_n}[F] ; A]$都由@eq:mkv-fdd用$n + k + 1$个积分给出。π-λ 定理把等式推广到所有$A \in \mathcal{F}_n$及所有指示函数$F$，再由简单函数和单调收敛定理推广到所有有界可测的$F$。

::: check chk:mkv-canonical
1. 把@eq:mkv-fdd在有限集上关于$n = 2$写成和。
2. 对典范链，把存在某个$n \ge 5$使$X_n \in B$的事件，写成路径集$C$的$\theta_5^{-1}(C)$。
3. 在可数情形下，为什么扩展定理给出的分布使$S^{\mathbb{N}}$的概率为$1$？
:::
