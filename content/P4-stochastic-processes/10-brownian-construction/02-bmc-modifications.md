---
title: 修改
---

同一概率空间上的两个过程可以在弱意义下一致（在每个固定时刻一致），也可以在强意义下一致（沿整条路径一致）。

::: definition def:bmc-modification (修改)
设$X = (X_t)_{t \in T}$和$Y = (Y_t)_{t \in T}$是同一概率空间上取值于同一空间的过程。若对每个$t \in T$都有$\mathbb{P}(X_t = Y_t) = 1$，则称$Y$是过程$X$的**修改**，也称它的一个版本。
:::

::: lean def:bmc-modification
:::

::: definition def:bmc-indistinguishable (不可区分的过程)
若存在事件$\Omega_0$满足$\mathbb{P}(\Omega_0) = 1$，使得对所有$\omega \in \Omega_0$和所有$t \in T$都有$X_t(\omega) = Y_t(\omega)$，则称过程$X$和$Y$**不可区分**。
:::

::: lean def:bmc-indistinguishable
:::

第一个定义中的零测集$\{X_t \ne Y_t\}$可以依赖$t$。第二个定义中，同一个零测集对所有时刻都成立。我们要求的是一个事件$\Omega_0$，因为当$T$是不可数集时，集合$\{X_t = Y_t \text{ for all } t\}$不一定是事件。

不可区分的过程互为修改。修改与原过程有相同的有限维分布：对$t_1, \ldots, t_m$，向量$(X_{t_i})$和$(Y_{t_i})$在$m$个零测集的并集之外一致。

::: example ex:bmc-jump (一个带跳跃的修改)
设$B$是每条路径都连续的布朗运动，设$U$在$[0, 1]$上均匀分布且与$B$独立，并令$B'_t = B_t + \mathbf{1}_{\{t = U\}}$。对每个$t$都有$\mathbb{P}(B'_t \ne B_t) = \mathbb{P}(U = t) = 0$，所以$B'$是$B$的一个修改。但$B'$的每条路径都在某一时刻$U(\omega)$与$B$的路径不同。因此$\{B'_t = B_t \text{ for all } t\}$是空集，二者不可区分。图@fig:bmc-modification给出了一对路径。
:::

::: figure fig:bmc-modification {fig=p4-bmc-modification width=1.0 panels=2}
图(a)是模拟的布朗路径$B$，图(b)是它的修改$B'$，取自numpy随机种子$3$。路径$B'$在随机时刻$U$处取值为$B_U + 1$，这里$U = 0.832$，其余时刻都与$B$一致。
:::

固定时间网格错过跳跃的概率为$1$。若有人观察所有时间，则能看见该跳跃，而时间变量上的连续性会排除这种跳跃。

::: proposition prop:bmc-indistinguishable (正则修改是无法区分的)
设$X$和$Y$是$[0, \infty)$上的实值过程，$Y$是$X$的修改。若$X$的几乎每条路径和$Y$的几乎每条路径都是右连续的，则$X$和$Y$不可区分。
:::

::: proof
设$\Omega_0$为一个概率为$1$的事件，在该事件上以下三件事同时成立：$X$的路径是右连续的，$Y$的路径是右连续的，且对每个满足$q \ge 0$的有理数，都有$X_q = Y_q$。最后一个条件是概率为$1$的事件的可数交，所以这样的事件存在。设$\omega \in \Omega_0$，并设$t \ge 0$。选取满足$q_n \to t$的有理数$q_n > t$。于是
$$ X_t(\omega) = \lim_n X_{q_n}(\omega) = \lim_n Y_{q_n}(\omega) = Y_t(\omega) . $$
:::

::: lean prop:bmc-indistinguishable
:::

同样的证明对$[0, 1]^d$中路径连续的过程也成立，因为有有理数点是稠密的。因此，一个过程至多有一个连续的修正，且在不可区分的意义下唯一。还需要证明它存在。

两个过程需要在同一侧右连续。泊松过程$N$与它的左极限$N_{t-}$互为修正，一个右连续，另一个左连续，而@exr:bmc-left-limits表明它们不可区分。

::: check chk:bmc-modifications
1. 设$T$是可数的。证明$X$的一个修正与$X$不可区分。
2. 设$Z \sim N(0, 1)$，$X_t = tZ$和$Y_t = -tZ$。$X$与$Y$是否具有相同的有限维分布？$Y$是否是$X$的修正？
3. 在@ex:bmc-jump中，令$U$以概率$\frac12$分别取值$\frac13$和$\frac23$。$B'$是否仍是$B$的修正？
:::
