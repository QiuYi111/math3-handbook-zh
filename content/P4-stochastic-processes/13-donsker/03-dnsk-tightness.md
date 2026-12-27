---
title: 路径空间中的紧性
---

@ex:dnsk-tent的帐篷在每个时刻都收敛，但它的分布在$C[0, 1]$上仍没有极限。原因是高度$1$在越来越短的时间内上升。本节将说明，这种上升是唯一的障碍。

## 路径的紧集族

路径$x \in C[0, 1]$的连续性模是
$$ \omega_x(\delta) = \max\{\lvert x(s) - x(t) \rvert : s, t \in [0, 1], \ \lvert s - t \rvert \le \delta\} , \qquad \delta > 0 . $$ {#eq:dnsk-modulus}
$[0, 1]$上的连续函数一致连续，所以对每条路径$x$，当$\delta \to 0$时都有$\omega_x(\delta) \to 0$。由三角不等式$\lvert \omega_x(\delta) - \omega_y(\delta) \rvert \le 2 \lVert x - y \rVert_\infty$，因此对固定$\delta$，$x \mapsto \omega_x(\delta)$是连续的。

根据阿泽拉-阿斯科利定理（@thm:asc-arzela-ascoli），一个集合$F \subseteq C[0, 1]$的闭包是紧集，当且仅当它有界且等度连续。等度连续意味着$\sup_{x \in F} \omega_x(\delta) \to 0$当$\delta \to 0$时：所有$F$的路径共享同一个连续性模（@fig:dnsk-compact）。

::: figure fig:dnsk-compact {fig=p4-dnsk-compact width=1.0 panels=2}
(a) 从$0$出发、满足对所有$\delta$有$\omega_x(\delta) \le \sqrt\delta$的四条路径。它们都留在灰色区域$\lvert x(t) \rvert \le \sqrt t$内，并且从$0$出发且具有这一公共模量的所有路径构成紧集。(b) @ex:dnsk-tent在$n = 2, 4, 8, 16$时的帐篷路径。它们有界，但没有一个模量能同时适用于它们所有。
:::

::: definition def:dnsk-modulus-tight (一致小的连续模)
设$\mu_1, \mu_2, \ldots$是$C[0, 1]$上的分布。如果对每个$\varepsilon > 0$，它们具有一致小的连续模，就称它们具有一致小的连续模。
$$ \lim_{\delta \to 0} \limsup_{n \to \infty} \mu_n\{x : \omega_x(\delta) \ge \varepsilon\} = 0 . $$ {#eq:dnsk-small-modulus}
:::

::: lean def:dnsk-modulus-tight
:::

::: theorem thm:dnsk-tightness ($C[0, 1]$的紧性) {lean="none: the proof joins the Arzelà-Ascoli theorem with a long estimate on the modulus of continuity, which is not in Lean yet"}
$C[0, 1]$上的分布序列$(\mu_n)$是紧的，当且仅当

1. 对每一个$\eta > 0$，都存在一个$a$，使得$\mu_n\{x : \lvert x(0) \rvert > a\} \le \eta$对所有$n$成立，并且
2. 这些分布具有一致小的连续模。
:::

::: proof
*这些条件是必要的。* 设$\eta > 0$，并设$K$是紧集，且对所有$n$都有$\mu_n(K) \ge 1 - \eta$。则$K$有界且等度连续。所以存在$a$，使$\lvert x(0) \rvert \le a$在$K$上成立；对每个$\varepsilon > 0$，存在$\delta_0$，使$\omega_x(\delta_0) < \varepsilon$在$K$上成立。因此$\mu_n\{\lvert x(0) \rvert > a\} \le \eta$，且对所有$n$和所有$\delta \le \delta_0$都有$\mu_n\{\omega_x(\delta) \ge \varepsilon\} \le \eta$。

*从大的$n$推广到所有$n$。* 假设1和2成立。我们先证明，对$\varepsilon, \eta > 0$，存在一个$\delta$，使得
$$ \mu_n\{x : \omega_x(\delta) \ge \varepsilon\} \le \eta \qquad \text{for all } n . $$ {#eq:dnsk-all-n}
由条件2，存在$\delta_0$和$n_0$，使得当$\delta = \delta_0$且$n \ge n_0$时该式成立。对单个$n < n_0$，事件$\{\omega_x(\delta) \ge \varepsilon\}$随$\delta \downarrow 0$递减到空集，因为对每个$x$都有$\omega_x(\delta) \to 0$。所以它们的概率趋于$0$。有限多个$n < n_0$只需取更小的$\delta$，而更小的$\delta$仍保持对$n \ge n_0$的界。

*这些条件是充分的。* 设$\eta > 0$。选取$a$，使对所有$n$都有$\mu_n\{\lvert x(0) \rvert > a\} \le \frac\eta2$。由@eq:dnsk-all-n，对$k \ge 1$选取$\delta_k > 0$，使对所有$n$都有$\mu_n\{\omega_x(\delta_k) \ge \frac1k\} \le 2^{-k-1} \eta$。设
$$ K = \big\{x : \lvert x(0) \rvert \le a , \ \omega_x(\delta_k) \le \tfrac1k \text{ for all } k \ge 1\big\} . $$
则对所有$n$都有$\mu_n(K) \ge 1 - \frac\eta2 - \sum_k 2^{-k-1} \eta = 1 - \eta$。集合$K$是闭的，因为$x(0)$和$\omega_x(\delta_k)$关于$x$连续。它是等度连续的。它有界：每个$t$都能从$0$出发，经过至多$\frac{1}{\delta_1} + 1$步到达，每步长度至多$\delta_1$，所以$\lvert x(t) \rvert \le a + \frac{1}{\delta_1} + 1$。由阿泽拉-阿斯科利定理，$K$是紧的。
:::

对于单个分布，两个条件都自动成立。这就是为什么在@eq:dnsk-small-modulus中只需对$n$取上极限。

## 在时间块上检查连续模

连续模比较所有时间对。对随机路径，更容易的做法是把它看成一个个时间块，每块有自己的起点。

::: lemma lem:dnsk-blocks (时间对与时间块)
设$0 = t_0 < t_1 < \cdots < t_r = 1$，且对所有$j < r$都有$t_j - t_{j-1} \ge \delta$。则对每个$x \in C[0, 1]$，
$$ \omega_x(\delta) \le 3 \max_{1 \le j \le r} \ \max_{t_{j-1} \le s \le t_j} \lvert x(s) - x(t_{j-1}) \rvert . $$
:::

::: proof
设$m$是双重最大值，并设$s < t \le s + \delta$。如果$s$和$t$落在同一个时间块中，则$\lvert x(s) - x(t) \rvert \le 2m$。否则，它们落在相邻的时间块中，$t_{j-1} \le s \le t_j \le t$，因为它们之间若隔着一整个时间块，该块的长度至少为$\delta$。于是
$$ \lvert x(s) - x(t) \rvert \le \lvert x(s) - x(t_{j-1}) \rvert + \lvert x(t_{j-1}) - x(t_j) \rvert + \lvert x(t_j) - x(t) \rvert \le 3m . $$
:::

::: lean lem:dnsk-blocks
:::

最后一个时间块可能短于$\delta$。对于分布，这个引理和并集界给出
$$ \mu\{\omega_x(\delta) \ge \varepsilon\} \le \sum_{j=1}^r \mu\Big\{ \max_{t_{j-1} \le s \le t_j} \lvert x(s) - x(t_{j-1}) \rvert \ge \tfrac\varepsilon3 \Big\} . $$ {#eq:dnsk-block-bound}
大约有$\frac1\delta$个块。因此，若长度为$\delta$的一个块内的振荡超过$\frac\varepsilon3$，其概率远小于$\delta$，则条件2成立。对于缩放后的随机游走，当@fig:dnsk-modulus增大时，模量趋于$n$。

::: figure fig:dnsk-modulus {fig=p4-dnsk-modulus width=0.72}
在$400$条模拟路径上的$\omega_x(\delta)$的中位数，模拟使用 numpy 随机种子$5$，以对数刻度表示。对于步数为$n = 100$和$n = 1600$的重新缩放的随机游走，$\pm 1$在$\delta \ge 0.08$处的点相差不到$15$%。将步数$1600$除以$10$而非$40$的随机游走，其高度为原来的$4$倍。
:::

## 从点到路径

::: proposition prop:dnsk-fdd-tight (有限维分布与紧性) {lean="none: the proof needs Prokhorov's theorem through isCompact_closure_of_isTightMeasureSet and the fact that the finite-dimensional laws fix a law on the continuous functions on the unit interval, which is not in Lean yet"}
设$(\mu_n)$是$C[0, 1]$上的一列紧的概率测度。假设对任意$t_1, \ldots, t_m \in [0, 1]$，$\mu_n$在$x \mapsto (x(t_1), \ldots, x(t_m))$下的像弱收敛到$\mathbb{R}^m$上的一个概率测度。则存在$C[0, 1]$上的概率测度$\mu$，以这些极限作为其有限维分布，并且满足$\mu_n \Rightarrow \mu$。
:::

::: proof
由普罗霍罗夫定理（@thm:wconv-prokhorov），$(\mu_n)$的每个子列都有一个进一步子列弱收敛到$C[0, 1]$上的某个概率测度。映射$x \mapsto (x(t_1), \ldots, x(t_m))$连续。因此由映射定理，每个这样的极限概率测度都具有给定的有限维分布。由@sec:dnsk-space可知，这些有限维分布唯一确定该概率测度，故所有这些极限都是同一个概率测度$\mu$。

假设对于某个有界连续的$f$，有$\int f \, d\mu_n \not\to \int f \, d\mu$。则存在一个$\varepsilon > 0$，以及一个子列，使得两个积分的差值至少为$\varepsilon$。再取一个子列，它在弱意义下收敛到$\mu$，这导致矛盾。
:::

该命题还给出了$\mu$的存在性。对于布朗运动我们并不需要这一点，因为第10章有其他证明（@thm:bmc-existence）。

::: check chk:dnsk-tightness
1. @thm:dnsk-tightness的哪个条件对@ex:dnsk-tent中的帐篷函数不成立？对$x_n = n$中的常值路径，又是哪个条件不成立？
2. 设$Z \sim N(0, 1)$，并设$X_n(t) = Z \sin(nt)$。$X_n$的概率测度是否有一致地小的连续模？
3. 设$\mu_n$是紧的。在$\mu_n$下，$\max_t \lvert x(t) \rvert$的概率测度在$\mathbb{R}$上是否紧？
:::
