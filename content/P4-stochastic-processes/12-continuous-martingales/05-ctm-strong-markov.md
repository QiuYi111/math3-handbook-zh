---
title: 强马尔可夫性质
---

固定时间$s$之后，布朗运动重新开始。停时之后也一样，例如首次到达某个水平（@fig:ctm-strong-markov）之后。

在本节及接下来的两节中，$B$是$\mathbb{R}^d$上的布朗运动，满足$B_0 = 0$，所以它的坐标是相互独立的实值布朗运动。我们在一个零概率事件上重新定义它，使它的所有路径都连续。令$\mathcal{F}_t = \sigma(B_u : u \le t)$。对$x \in \mathbb{R}^d$，过程$x + B$是以$x$为起点的布朗运动，若$B$以$x$为起点，我们记作$\mathbb{P}_x$和$\mathbb{E}_x$。

::: theorem thm:ctm-strong-markov (强马尔可夫性质) {lean="none: the strong Markov property of Brownian motion has a long proof that is not in Lean yet"}
设$\tau$是$(\mathcal{F}_{t+})$的停时，且几乎必然有$\tau < \infty$。则对$t \ge 0$，$W_t = B_{\tau + t} - B_\tau$是以$0$为起点的布朗运动，且与$\mathcal{F}_{\tau+}$独立。
:::

::: proof
取$\tau_n$自@lem:ctm-dyadic，令$W^n_t = B_{\tau_n + t} - B_{\tau_n}$。令$A \in \mathcal{F}_{\tau+}$⊆$A \subseteq \{\tau < \infty\}$，令$t_1, \ldots, t_m \ge 0$，并设$f$在$(\mathbb{R}^d)^m$上有界连续。对$r = k 2^{-n}$，事件$A \cap \{\tau_n = r\}$属于$\mathcal{F}_r$，因为$A \in \mathcal{F}_{\tau_n}$。在该事件上，$W^n_t = B_{r + t} - B_r$。这个过程是与$\mathcal{F}_r$独立的布朗运动：对每个坐标使用@thm:brown-invariance，再利用坐标间的独立性。对$k$求和：
$$ \mathbb{E}\big[f(W^n_{t_1}, \ldots, W^n_{t_m}) ; A\big] = \sum_{k \ge 1} \mathbb{P}(A \cap \{\tau_n = k 2^{-n}\}) \, \mathbb{E}\big[f(B_{t_1}, \ldots, B_{t_m})\big] = \mathbb{P}(A) \, \mathbb{E}\big[f(B_{t_1}, \ldots, B_{t_m})\big] . $$ {#eq:ctm-strong-grid}
当$n \to \infty$时，$\tau_n$递减趋于$\tau$，由连续性得$W^n_{t_i} \to W_{t_i}$。由控制收敛定理，@eq:ctm-strong-grid成立，其中用$W$代替$W^n$。

闭集$F$的示性函数是函数$\max(0, 1 - k \operatorname{dist}(\cdot, F))$的单调递减极限，因此可以代替$f$。对$A = \{\tau < \infty\}$，这说明$W$具有$B$的有限维分布。它的路径连续，因此是布朗运动。对一般的$A$，这给出了独立性，因为事件$\{(W_{t_1}, \ldots, W_{t_m}) \in F\}$构成 π-系统（@thm:indep-pi-system）。
:::

若只有$\mathbb{P}(\tau < \infty) > 0$，同样的证明在$\{\tau < \infty\}$上成立。对$A \in \mathcal{F}_{\tau+}$⊆$A \subseteq \{\tau < \infty\}$和每个可测路径集$C$，有$\mathbb{P}(A, W \in C) = \mathbb{P}(A) \, \mathbb{P}(B \in C)$。我们也以这种形式使用该定理。对以$x$为起点的运动，在$\tau$之后的路径是以$B_\tau$为起点的布朗运动。

常数$\tau = 0$是停时。对此定理表明，$B$与$\mathcal{F}_{0+}$独立。但每个$A \in \mathcal{F}_{0+}$本身都是关于$B$的事件，所以它与自身独立，于是$\mathbb{P}(A) = \mathbb{P}(A)^2$。这又是布卢门塔尔定律：这样的事件概率为$0$或$1$。因此带$\mathcal{F}_{\tau+}$的形式比带$\mathcal{F}_\tau$的形式内容更多，后者在$\tau = 0$处没有内容。

::: figure fig:ctm-strong-markov {fig=p4-ctm-strong-markov width=1.0 panels=2}
(a) 从 numpy 随机种子$162$模拟的一条路径，直到它首次到达水平$1$的时间$T_1$，以及三种独立的延续方式。(b) 这三条延续路径在各自的时间下，移到起点$0$。它们是布朗运动，且不依赖于$T_1$之前的路径。
:::

该定理需要一个停止时间。

::: example ex:ctm-last-zero-not (最后一个零点之后)
设$g = \sup\{t \le 1 : B_t = 0\}$，$d = 1$。则几乎必然有$g < 1$，且$B$在$(g, 1]$中没有零点。若$g$是$(\mathcal{F}_{t+})$的停时，则$W_t = B_{g + t}$将是布朗运动。由布卢门塔尔定律，它几乎必然在每个区间$(0, \varepsilon)$中都有零点（第 11 章）。这是矛盾，所以$g$不是停时。$g \le t$是否成立取决于$t$之后的路径。
:::

第 11 章对$d = 1$表明，几乎必然零点集$\mathcal{Z} = \{t \ge 0 : B_t = 0\}$是闭的、无界的，且勒贝格测度为$0$，并且$0$在它不是孤立的。它没有回答另一个零点在随机时刻是否可能是孤立的。

::: corollary cor:ctm-zero-set-perfect (没有孤立零点) {lean="none: the proof rests on the strong Markov property of Brownian motion, which is not in Lean yet"}
设$d = 1$。几乎必然，$\mathcal{Z}$中没有任何点在$\mathcal{Z}$中是孤立的。所以几乎必然$\mathcal{Z}$是不可数的。
:::

::: proof
对有理数$q \ge 0$，令$d_q = \inf\{t \ge q : B_t = 0\}$。由@prop:ctm-hitting-times的证明，这是停时，其中用了$[q, t]$中的有理时间。若$d_q < \infty$，则$B_{d_q} = 0$，且$W_t = B_{d_q + t}$成立。由强马尔可夫性质和布卢门塔尔定律，几乎必然在$\{d_q < \infty\}$上，对每个$(d_q, d_q + \varepsilon)$，$\varepsilon > 0$中都有零点。所以除一个零概率事件外，没有$d_q$从右侧是孤立的。

设$t \in \mathcal{Z}$不同于所有$d_q$。则$t > 0$。对每个有理数$q < t$，有$q \le d_q \le t$，所以$q \le d_q < t$。当$q \uparrow t$时，零点$d_q$趋于$t$，且$t$不是孤立的。

集合$\mathcal{Z}$是闭的且非空，因此是完备度量空间。由于它没有孤立点，由@prop:baire-perfect-uncountable可知它是不可数的。
:::

大多数零点都不是形如$d_q$的，因为这样的零点只有可数多个。几乎必然，形如$d_q$的零点右侧没有空隙，但左侧可能有。

::: check chk:ctm-strong-markov
1. 设$\tau$是$T_1$之后$B$取$0$值的时刻。这是停时吗？$B_{\tau + 1}$的分布是什么？
2. @thm:ctm-strong-markov的证明在哪里用了路径的连续性？
3. 设$\tau$为$B$在$[0, 1]$中取得最大值的时刻。这是一个停时吗？
:::
