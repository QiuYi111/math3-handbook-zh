---
title: 一致可积性与闭合鞅
---

仍从一红一蓝的盒子开始。第一次抽到红球后，$M_1 = \frac23$，由@prop:mconv-polya取$r = 2$和$b = 1$，此时极限的密度为$\beta_{2,1}(\theta) = 2\theta$，期望为$\frac23$。所以$\mathbb{E}[M_\infty \mid M_1] = M_1$：当前值就是对极限的最佳猜测。每个时刻都成立：已知前$n$次抽取结果时，极限服从分布$\beta_{R_n, B_n}$，期望为$M_n$。由@prop:mconv-not-l1停下的行走不满足这一条件，因为$X_0 = 0$，且其极限为$1$。

::: definition def:mconv-closed (闭合鞅)
关于σ-代数族$(\mathcal{F}_n)$的鞅$(X_n)$称为**闭鞅**，如果存在可积的$X$，使得
$$ X_n = \mathbb{E}[X \mid \mathcal{F}_n] \qquad \text{for each } n . $$
我们说 $X$闭合 $(X_n)$。一个是一致可积家族的鞅称为 **一致可积鞅**。
:::

由塔性质（@prop:radn-tower），每个可积的$X$和每个σ-代数族都给出一个闭鞅$\mathbb{E}[X \mid \mathcal{F}_n]$。第9章开头用二进制平均得到的鞅就是其中之一。下一个结果说明，闭鞅是一致可积的。

::: proposition prop:mconv-cexp-ui (条件期望是均匀可积的)
设$X$可积。那么所有$\mathbb{E}[X \mid \mathcal{G}]$构成的族（其中$\mathcal{G}$遍历$\mathcal{F}$的所有子σ-代数）是一致可积的。
:::

::: proof
设 $Y = \mathbb{E}[X \mid \mathcal{G}]$。由 @thm:cexp-properties、$\lvert Y \rvert \le \mathbb{E}[\lvert X \rvert \mid \mathcal{G}]$，得 $\mathbb{E}\lvert Y \rvert \le \mathbb{E}\lvert X \rvert$，且由马尔可夫不等式得 $\mathbb{P}(\lvert Y \rvert > K) \le \mathbb{E}\lvert X \rvert / K$。事件 $A = \{\lvert Y \rvert > K\}$属于 $\mathcal{G}$，所以
$$ \mathbb{E}\big[\lvert Y \rvert ; A\big] \le \mathbb{E}\big[\mathbb{E}[\lvert X \rvert \mid \mathcal{G}] ; A\big] = \mathbb{E}\big[\lvert X \rvert ; A\big] . $$
设$\varepsilon > 0$。单个随机变量$X$是一致可积的（@prop:pexp-bounded-lp-ui），所以由@prop:pexp-ui-forms存在$\delta > 0$，使得只要$\mathbb{P}(A) < \delta$，就有$\mathbb{E}[\lvert X \rvert ; A] < \varepsilon$。取$K > \mathbb{E}\lvert X \rvert / \delta$。那么对每个$\mathcal{G}$，都有$\mathbb{E}[\lvert Y \rvert ; \lvert Y \rvert > K] < \varepsilon$。
:::

::: theorem thm:mconv-ui (一致可积鞅)
对于一个鞅 $(X_n)$，这些命题是等价的：

1. $(X_n)$是均匀可积的；
2. $X_n$几乎必然收敛，且在$L^1$中收敛；
3. $(X_n)$是一个闭合的鞅。

如果成立，极限$X_\infty$闭合$(X_n)$。
:::

::: proof
1 蕴含 2。一致可积族在$L^1$中有界（@prop:pexp-ui-forms），所以由@thm:mconv-doob，$X_n \to X_\infty$几乎必然成立。几乎必然收敛推出依概率收敛（@thm:pexp-modes），再由 Vitali 定理（@thm:pexp-vitali）推出在$L^1$中收敛。

2 蕴含 3。固定 $n$ 和 $A \in \mathcal{F}_n$。对于 $m > n$，鞅性质给出 $\mathbb{E}[X_m ; A] = \mathbb{E}[X_n ; A]$。同时有 $\lvert \mathbb{E}[X_m ; A] - \mathbb{E}[X_\infty ; A] \rvert \le \mathbb{E}\lvert X_m - X_\infty \rvert \to 0$。因此对每个 $A \in \mathcal{F}_n$，有 $\mathbb{E}[X_\infty ; A] = \mathbb{E}[X_n ; A]$。由于 $X_n$ 是 $\mathcal{F}_n$-可测的，故有 $X_n = \mathbb{E}[X_\infty \mid \mathcal{F}_n]$。

3 推出 1。这是 @prop:mconv-cexp-ui。
:::

所以盒子在$L^1$中收敛，而被停下的行走不是一致可积的。@sec:mconv-levy-upward给出了闭鞅的极限：如果$X$闭合$(X_n)$，那么$X_\infty = \mathbb{E}[X \mid \mathcal{F}_\infty]$。

## 在$L^p$中有界的鞅

对于$p > 1$而言，条件更易检验，收敛性更强。

::: proposition prop:mconv-lp (在$L^p$中的收敛性)
设$p > 1$，并设$(X_n)$是满足$\sup_n \mathbb{E}\lvert X_n \rvert^p < \infty$的鞅。那么$X_n \to X_\infty$几乎必然成立，且在$L^p$中成立，并且
$$ \mathbb{E}\Big[\sup_n \lvert X_n \rvert^p\Big] \le \Big(\frac{p}{p - 1}\Big)^p \sup_n \mathbb{E}\lvert X_n \rvert^p . $$
:::

::: proof
由 Hölder 不等式，该鞅在$L^1$中有界，所以由@thm:mconv-doob，$X_n \to X_\infty$几乎必然成立。令$X^* = \sup_n \lvert X_n \rvert$。由@thm:mart-doob-lp和$\mathbb{E}[\max_{k \le n} \lvert X_k \rvert^p] \le (p/(p-1))^p \, \mathbb{E}\lvert X_n \rvert^p$，再由单调收敛定理（N6，@thm:mct-monotone）得到该不等式。现在$\lvert X_n - X_\infty \rvert^p \le (2 X^*)^p$可积，所以由控制收敛定理（N6，@thm:mct-dominated），$\mathbb{E}\lvert X_n - X_\infty \rvert^p \to 0$。
:::

对于$p = 2$，条件是一个级数。平方可积鞅的增量$D_k = X_k - X_{k-1}$是正交的：当$j < k$时，$\mathbb{E}[D_j D_k] = \mathbb{E}\big[D_j \, \mathbb{E}[D_k \mid \mathcal{F}_{k-1}]\big] = 0$。所以
$$ \mathbb{E}[X_n^2] = \mathbb{E}[X_0^2] + \sum_{k=1}^n \mathbb{E}[D_k^2] , $$ {#eq:mconv-orthogonal}
而$(X_n)$在$L^2$中有界，当且仅当$\sum_k \mathbb{E}[D_k^2] < \infty$。当$D_k$独立且均值为$0$时，这就是第4章的@thm:slaw-variance-series，现在无需独立性。对于$X \in L^2$的二进制平均$X_k$，由条件 Jensen 不等式（@thm:cexp-conditional-jensen），有$\mathbb{E}[X_k^2] \le \mathbb{E}[X^2]$，所以它们在$L^2$中收敛。

## 再次讨论可选停止

第10章在两个条件下证明了$\mathbb{E}[X_\tau] = \mathbb{E}[X_0]$，这两个条件都能使停下的鞅一致可积。这个条件就已经够了。

::: proposition prop:mconv-ui-stopping (一致可积鞅的可选停止定理)
设$(X_n)$是鞅，$\tau$是停时。

1. 若$\tau < \infty$几乎必然成立，且$(X_{\tau \wedge n})$一致可积，则$X_\tau$可积，并且$\mathbb{E}[X_\tau] = \mathbb{E}[X_0]$。
2. 若$(X_n)$一致可积，极限为$X_\infty$，且$X_\tau = X_\infty$在$\{\tau = \infty\}$上成立，则$X_\tau = \mathbb{E}[X_\infty \mid \mathcal{F}_\tau]$。
:::

::: proof
1. 停下的过程是鞅（@prop:mart-stopped）。由@thm:mconv-ui，它在$L^1$中收敛；由于$\tau < \infty$，它的极限是$X_\tau$。所以$\mathbb{E}[X_\tau] = \lim_n \mathbb{E}[X_{\tau \wedge n}] = \mathbb{E}[X_0]$。
2. 设$A \in \mathcal{F}_\tau$，$n < \infty$。那么$A \cap \{\tau = n\} \in \mathcal{F}_n$，并且由@thm:mconv-ui，$X_n = \mathbb{E}[X_\infty \mid \mathcal{F}_n]$，所以
$$ \mathbb{E}\big[X_\tau ; A \cap \{\tau = n\}\big] = \mathbb{E}\big[X_\infty ; A \cap \{\tau = n\}\big] . $$
取$A = \{X_\tau > 0\}$，再取$A = \{X_\tau \le 0\}$，对$n$求和得到$\mathbb{E}\lvert X_\tau \rvert \le \mathbb{E}\lvert X_\infty \rvert$。所以$X_\tau$可积；再对$n \le \infty$求和得到$\mathbb{E}[X_\tau ; A] = \mathbb{E}[X_\infty ; A]$。由于$X_\tau$是$\mathcal{F}_\tau$-可测的，这正是所证。
:::

对于盒子，设$\tau$是首次满足$M_n \ge \frac34$的时刻，若不存在则取$\tau = \infty$。第二部分给出$\mathbb{E}[M_{\tau}] = \mathbb{E}[M_\infty] = \frac12$，其中在$\{\tau = \infty\}$上$M_\tau = M_\infty$。由于在$\{\tau < \infty\}$上$M_\tau \ge \frac34$，这就给出了$\mathbb{P}(\tau < \infty)$的界（@exr:mconv-urn-hit）。

::: check chk:mconv-ui
1. 设$X_n = \prod_{k \le n} \xi_k$，其中$\xi_k = 0$独立同分布，或$2$，各以概率$\frac12$取值。该鞅一致可积吗？它是闭鞅吗？
2. 为何每一个有界鞅都在 $L^1$中收敛？
3. 对于停在$1$的行走，下列三个陈述@thm:mconv-ui中的哪些成立？
:::
