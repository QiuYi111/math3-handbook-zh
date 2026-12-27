---
title: 滤过与停时
---

第P3卷第10章有滤过$\mathcal{F}_0 \subseteq \mathcal{F}_1 \subseteq \cdots$和取整数值的停时。在连续时间中出现了新问题：我们能否看到时刻$t$之后的一瞬间？

固定概率空间$(\Omega, \mathcal{F}, \mathbb{P})$。连续时间中的滤过是一族σ-代数$(\mathcal{F}_t)_{t \ge 0}$，满足$\mathcal{F}_s \subseteq \mathcal{F}_t \subseteq \mathcal{F}$，其中$s \le t$。如果对每个$t$，$X_t$都是$\mathcal{F}_t$-可测的，则称过程$X$为适应过程。

::: definition def:ctm-right-continuous (右连续滤过)
令$\mathcal{F}_{t+} = \bigcap_{s > t} \mathcal{F}_s$。如果对所有$t \ge 0$都有$\mathcal{F}_{t+} = \mathcal{F}_t$，则称该滤过为**右连续滤过**。
:::

::: lean def:ctm-right-continuous
:::

族$(\mathcal{F}_{t+})$总是右连续的，因为$\bigcap_{s > t} \mathcal{F}_{s+} = \mathcal{F}_{t+}$。布朗运动的自然滤过$\mathcal{F}_t = \sigma(B_u : u \le t)$则不是。在连续路径空间中，考虑这样的事件：$B$在每个区间$(t, t + \varepsilon)$中的某个时刻都高于$B_t$。它属于$\mathcal{F}_{t+}$，但直到$t$为止的路径并不能决定它。第11章有详细说明。

::: definition def:ctm-usual-conditions (通常条件)
设$\mathcal{F}$完备。如果滤过右连续，且$\mathcal{F}_0$包含概率为$0$的每个事件的每个子集，则称该滤过满足**通常条件**。
:::

::: lean def:ctm-usual-conditions
:::

每个滤子都可以扩大为满足通常条件的滤子。将$\mathcal{F}$完备化，并令$\bar{\mathcal{F}}_t$为与$\mathcal{F}_{t+}$中的某个集合仅相差一个零集的集合所成的类。若对所有$n$都有$A \in \bar{\mathcal{F}}_{t + 1/n}$，则选取与$A$仅相差一个零集的$A_n \in \mathcal{F}_{(t + 1/n)+}$。那么$A$与属于$\mathcal{F}_{t+}$的$\limsup_n A_n$仅相差一个零集。因此$\bar{\mathcal{F}}$是右连续的。

::: definition def:ctm-stopping-time (连续时间中的停时)
映射$\tau \colon \Omega \to [0, \infty]$称为$(\mathcal{F}_t)$的停时，如果对所有$t \ge 0$都有$\{\tau \le t\} \in \mathcal{F}_t$。它的过去$\mathcal{F}_\tau$是由满足以下条件的$A \in \mathcal{F}$构成的σ-代数：对所有$t \ge 0$都有$A \cap \{\tau \le t\} \in \mathcal{F}_t$。对于$(\mathcal{F}_{t+})$的停时$\tau$，其在这个更大滤过中的过去记作$\mathcal{F}_{\tau+}$。
:::

::: lean def:ctm-stopping-time
:::

每个$(\mathcal{F}_t)$的停时也是$(\mathcal{F}_{t+})$的停时。较大的类有一个简单的检验方法：$\tau$是$(\mathcal{F}_{t+})$的停时当且仅当$\{\tau < t\} \in \mathcal{F}_t$对所有$t > 0$成立。其中一个方向是$\{\tau < t\} = \bigcup_n \{\tau \le t - \frac1n\}$，另一个方向是$\{\tau \le t\} = \bigcap_{n \ge m} \{\tau < t + \frac1n\}$对每个$m$成立。同样地，$A \in \mathcal{F}_{\tau+}$当且仅当$A \cap \{\tau < t\} \in \mathcal{F}_t$对所有$t > 0$成立。如同离散时间情形，$\sigma \wedge \tau$是一个停时，且$\sigma \le \tau$蕴含$\mathcal{F}_\sigma \subseteq \mathcal{F}_\tau$和$\mathcal{F}_{\sigma+} \subseteq \mathcal{F}_{\tau+}$。

主要例子是击中时间 $T_A = \inf\{t \ge 0 : X_t \in A\}$，其中 $\inf \emptyset = \infty$。若 $X_0 \in A$，则 $T_A = 0$。

::: proposition prop:ctm-hitting-times (击中时间) {lean="none: hitting times of closed sets for continuous paths need a countable approximation argument, which is not in Lean yet"}
设$X$以值域在$\mathbb{R}^d$中，且其所有路径连续。

1. 若$A$是闭集，则$T_A$是$(\mathcal{F}_t)$的停止时间，且$X_{T_A} \in A$在$\{T_A < \infty\}$上成立。
2. 如果 $A$ 是开集，则 $T_A$ 是 $(\mathcal{F}_{t+})$ 的停止时间。
:::

::: proof
1. 设 $A \ne \emptyset$。集合 $\{s : X_s \in A\}$是闭集，因此如果非空，则包含其下确界。故 $T_A \le t$当且仅当 $X_s \in A$对某个 $s \le t$成立。设 $d(x)$为 $x$到 $A$的距离，它是连续的，且设 $Q_t$由 $t$及 $[0, t]$中的有理数构成。连续函数 $s \mapsto d(X_s)$在 $[0, t]$上取得最小值。所以 $\{T_A \le t\} = \{\inf_{q \in Q_t} d(X_q) = 0\}$，且该事件属于 $\mathcal{F}_t$。
2. 当且仅当 $T_A < t$，对于某个 $X_s \in A$。由于 $A$是开集且路径是连续的，因此存在有理数 $s$使得 $s < t$。所以 $\{T_A < t\} = \bigcup_{q < t} \{X_q \in A\} \in \mathcal{F}_t$，其中有理数为 $q$。
:::

在第二部分中，滤过$(\mathcal{F}_t)$并不足够。若一条路径首次到达水平$1$的时间为$t$，则首次超过$1$的时间为$t$，当路径立即越过$1$时称为“立即”，若路径随后返回，则称为“稍后”。

一个随机时间$\tau$的取值太多，使得P3的方法无法适用。我们用二进制网格上的时间点从上方进行近似（@fig:ctm-dyadic）。

::: lemma lem:ctm-dyadic (从上方逼近)
设$\tau$是$(\mathcal{F}_{t+})$的停时。设$\tau_n = 2^{-n} \big( \lfloor 2^n \tau \rfloor + 1 \big)$在$\{\tau < \infty\}$上，其余情况为$\tau_n = \infty$。则$\tau_n$是$(\mathcal{F}_t)$的停时，且$\tau < \tau_n \le \tau + 2^{-n}$当$\tau < \infty$成立。时间$\tau_n$递减至$\tau$，且$\bigcap_n \mathcal{F}_{\tau_n} = \mathcal{F}_{\tau+}$。
:::

::: proof
设 $k = \lfloor 2^n t \rfloor$ 和 $r = k 2^{-n} \le t$。则 $\{\tau_n \le t\} = \{\tau < r\} \in \mathcal{F}_r$。对于 $A \in \mathcal{F}_{\tau+}$ 也成立 $A \cap \{\tau_n \le t\} = A \cap \{\tau < r\} \in \mathcal{F}_r$，所以 $A \in \mathcal{F}_{\tau_n}$。界限是明确的，更细的网格会得到更小的 $\tau_n$。若 $A$ 在所有 $\mathcal{F}_{\tau_n}$ 中，则 $A \cap \{\tau < t\} = \bigcup_n (A \cap \{\tau_n < t\}) \in \mathcal{F}_t$，因此 $A \in \mathcal{F}_{\tau+}$。
:::

::: lean lem:ctm-dyadic
:::

::: figure fig:ctm-dyadic {fig=p4-ctm-dyadic width=1.0}
从 numpy 随机种子$89$模拟出的一条路径，其首次出现时间$\tau$位于第$\frac12$层，之后每隔$\tau_1 > \tau_2 > \tau_3 > \tau_4$个网格时间发生一次。在$\tau_n$时，我们知道$\tau$已经结束。在$\tau$之前最后一个网格时间需要未来信息。
:::

若$X$被修正，则其所有路径均为右连续且$\tau < \infty$，则$X_\tau = \lim_n X_{\tau_n}$。每个$X_{\tau_n}$都是$\mathcal{F}_{\tau_n}$-可测的，因此$X_\tau$是$\mathcal{F}_{\tau+}$-可测的。若$\tau$是$(\mathcal{F}_t)$的停止时间，则$X_\tau$甚至为$\mathcal{F}_\tau$-可测。在$\{\tau < t\}$上，它是$\mathcal{F}_t$-可测变量$X_{\min(\tau_n, t)}$的极限，在$\{\tau = t\}$上为$X_t$。

::: definition def:ctm-martingale (连续时间下的鞅)
一个可积变量的调整过程$(M_t)_{t \ge 0}$是**连续时间鞅**，如果$\mathbb{E}[M_t \mid \mathcal{F}_s] = M_s$几乎必然地对所有$s < t$成立。将$\ge$代入$=$的位置，它是一个次鞅；将$\le$代入，则为超鞅。
:::

::: lean def:ctm-martingale
:::

对于$B$的自然滤子，过程$B_t$、$B_t^2 - t$和$e^{\theta B_t - \theta^2 t/2}$是鞅，依据@prop:brown-martingales。若$N_t$表示在$[0, t]$内速率为$\lambda$的泊松过程中点的计数，则$N_t - \lambda t$在其自然滤子下是鞅，因为增量与均值$0$相互独立。其路径有跳跃。

::: definition def:ctm-cadlag (右连续左极限路径)
在$[0, \infty)$上的一个函数是** càdlàg 路径**，如果它在每个$t \ge 0$处右连续，并且在每个$t > 0$处左极限有限。
:::

::: lean def:ctm-cadlag
:::

“”缩写自法语“继续向右，左极限”。鞅的定义并未涉及路径，这一点很重要。

::: example ex:ctm-bad-version (具有不良路径的鞅)
设$U$在$[0, 1]$上服从均匀分布。若$t = U$则定义$M_t = 1$，否则定义$M_t = 0$。对每个固定的$t$，$M_t = 0$几乎必然成立。因此，$M$是包含仅概率为$0$和$1$事件的σ-代数的鞅。但$\sup_{t \le 1} M_t = 1$且$\mathbb{E}[M_1^+] = 0$。此处无法成立最大不等式。
:::

::: check chk:ctm-filtrations
1. 设$\tau$为一个停止时间且$c > 0$。$\tau + c$是停止时间吗？$\max(\tau - c, 0)$是吗？
2. 对于布朗运动 $B$ 和 $A = (0, \infty)$，$T_A$ 几乎必然是什么？$B_{T_A} \in A$ 吗？
3. $\lfloor 2^n \tau \rfloor 2^{-n}$是一个停止时间吗？
:::
