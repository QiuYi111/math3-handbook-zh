---
title: 马尔可夫性质与布伦特哈尔定律
---

由@thm:brown-invariance可知，经过时间$s$后的运动是一个新的布朗运动，与$s$之前的历史路径相互独立。我们现在可以观察$s$之后的第一个时刻。

::: definition def:bpth-right-filtration (滤子的右极限)
对于布朗运动 $B$ 设 $\mathcal{F}_t = \sigma(B_u : u \le t)$ 和
$$ \mathcal{F}_{t+} = \bigcap_{s > t} \mathcal{F}_s , \qquad t \ge 0 . $$
:::

::: lean def:bpth-right-filtration
:::

$\mathcal{F}_{0+}$是P3的初代σ-代数。一个事件属于$\mathcal{F}_{t+}$，当且仅当对于每一个$\varepsilon > 0$，路径到$t + \varepsilon$时即可决定该事件。

::: example ex:bpth-instant (一个需要下一时刻发生的事件)
设事件$A$表示$B$在每个区间$(t, t + \varepsilon)$内都取到高于$B_t$的值。对于连续路径，对任意$m$都有$A = \bigcap_{n \ge m} A_n$，其中$A_n$表示对有理数$q \in (t, t + \frac1n)$有$B_q > B_t$。$A_n$递减且$A_n \in \mathcal{F}_{t + 1/n}$，因此$A \in \mathcal{F}_{t+}$。但在连续路径空间中，$A$不属于$\mathcal{F}_t$：一个$\mathcal{F}_t$中的事件无法区分两条在时刻$t$之前相同的路径。
:::

下一个命题说明，只看最初一瞬间，无助于预测之后的变化。

::: proposition prop:bpth-markov (右极限下的马尔可夫性质) {lean="none: this library has the law of the shifted path, but not the independence from the past"}
设$B$为布朗运动，$s \ge 0$。则$W_t = B_{s+t} - B_s$（$t \ge 0$）是布朗运动，且与$\mathcal{F}_{s+}$相互独立。
:::

::: proof
由@thm:brown-invariance可知，$W$是布朗运动。下面证明独立性。设$A \in \mathcal{F}_{s+}$，设$t_1, \ldots, t_m \ge 0$，并设$f \colon \mathbb{R}^m \to \mathbb{R}$是有界连续函数。令$s_n = s + \frac1n$，$W^n_t = B_{s_n + t} - B_{s_n}$。过程$W^n$是布朗运动，且与$\mathcal{F}_{s_n}$独立，并且$A \in \mathcal{F}_{s_n}$。所以
$$ \mathbb{E}\big[\mathbf{1}_A \, f(W^n_{t_1}, \ldots, W^n_{t_m})\big] = \mathbb{P}(A) \, \mathbb{E}\big[f(W^n_{t_1}, \ldots, W^n_{t_m})\big] = \mathbb{P}(A) \, \mathbb{E}\big[f(W_{t_1}, \ldots, W_{t_m})\big] , $$
因为$W^n$和$W$同分布。几乎必然地，路径连续，所以对每个$i$有$W^n_{t_i} \to W_{t_i}$。由控制收敛定理，
$$ \mathbb{E}\big[\mathbf{1}_A \, f(W_{t_1}, \ldots, W_{t_m})\big] = \mathbb{P}(A) \, \mathbb{E}\big[f(W_{t_1}, \ldots, W_{t_m})\big] . $$ {#eq:bpth-markov-test}

设$F \subseteq \mathbb{R}^m$非空且为闭集，设$f_k(x) = \max(0, 1 - k \operatorname{dist}(x, F))$。这些函数有界且连续，并递减趋于$\mathbf{1}_F$。因此，把$\mathbf{1}_F$换成$f$后，@eq:bpth-markov-test仍然成立，这同样由控制收敛定理得到。对任意有限个时刻和任意闭集$F$，事件$\{(W_{t_1}, \ldots, W_{t_m}) \in F\}$构成一个π-系统，并且生成$\sigma(W_t : t \ge 0)$。由@thm:indep-pi-system可知，$\mathcal{F}_{s+}$与$\sigma(W_t : t \ge 0)$相互独立。
:::

证明只用到了路径在一个步骤中的右连续性：$s_n$之后的增量趋于$s$之后的增量。在时刻$s = 0$，未来是整个路径，而$0+$之前的过去是它的一部分。因此$\mathcal{F}_{0+}$与自身独立。这就是**Blumenthal的0-1律**[@blumenthal1957]，P3陈述了它但没有给出证明（@prop:brown-blumenthal）。

::: theorem thm:bpth-blumenthal (Blumenthal的0-1律) {lean="none: the proof needs the Markov property of Brownian motion for the right-continuous filtration, and Lean has it only for the natural filtration"}
设$B$为布朗运动。$\mathcal{F}_{0+}$中的每个事件的概率为$0$或$1$。取值于$[-\infty, \infty]$且关于$\mathcal{F}_{0+}$可测的随机变量，几乎必然为常数。
:::

::: proof
设$W_t = B_t - B_0$，并设$\mathcal{G} = \sigma(W_t : t \ge 0)$。由满足如下条件的事件$A$组成的类是一个σ-代数：存在某个$A' \in \mathcal{G}$，使得$\mathbb{P}(A \mathbin{\triangle} A') = 0$。它包含每个形如$\{B_t \in F\}$的事件，其中$F$是Borel集，因为$B_0 = 0$几乎必然成立。因此它包含$\sigma(B_t : t \ge 0)$，特别地包含$\mathcal{F}_{0+}$。

设$A \in \mathcal{F}_{0+}$，且设$A' \in \mathcal{G}$如上所述。由@prop:bpth-markov结合$s = 0$，可知$A$与$A'$相互独立。所以
$$ \mathbb{P}(A) = \mathbb{P}(A \cap A') = \mathbb{P}(A) \, \mathbb{P}(A') = \mathbb{P}(A)^2 , $$
且$\mathbb{P}(A)$是$0$或$1$。若$X$关于$\mathcal{F}_{0+}$可测，则对每个$x \in [-\infty, \infty]$，$\mathbb{P}(X \le x)$是$0$或$1$。它关于$x$递增，且在$x = \infty$处等于$1$，所以由$c = \inf\{x : \mathbb{P}(X \le x) = 1\}$可得，$X = c$几乎必然成立。
:::

要证明一个$\mathcal{F}_{0+}$中的事件几乎必然发生，只需证明它的概率为正。

::: corollary cor:bpth-zeros-near-zero (时刻0附近的零点) {lean="none: the proof rests on the Blumenthal 0-1 law, which is not in Lean yet"}
几乎必然地，对每个$\varepsilon > 0$，路径在$(0, \varepsilon)$中取到正值、负值和$0$。因此它在每个区间$(0, \varepsilon)$中都有无穷多个零点。
:::

::: proof
设事件$A_n$表示：存在有理数$q \in (0, \frac1n)$，使得$B_q > 0$成立。$A_n$递减，且$A_n \in \mathcal{F}_{1/n}$，因此$A = \bigcap_n A_n \in \mathcal{F}_{0+}$。若$q \in (0, \frac1n)$是有理数，则$\mathbb{P}(A_n) \ge \mathbb{P}(B_q > 0) = \frac12$。所以$\mathbb{P}(A) = \lim_n \mathbb{P}(A_n) \ge \frac12$，再由@thm:bpth-blumenthal得到$\mathbb{P}(A) = 1$。对布朗运动$-B$应用同样的结论，就得到负值的情形。在两个事件与连续路径事件的交集中，每个区间$(0, \varepsilon)$内都有取正值和取负值的时刻，在这两个时刻之间存在一个零点。
:::

@fig:bpth-blumenthal展示了模拟路径上的这一现象。由于尺度变换，商$B_t / \sqrt t$在对数时间轴上处处看起来都一样，并且在趋近于$t = 0$的过程中一次又一次地经过$0$。

::: figure fig:bpth-blumenthal {fig=p4-bpth-blumenthal width=1.0 panels=2}
三条模拟路径，由 numpy 的随机种子$1$至$3$生成，采样时刻为$2^{-k/16}$，其中$k = 0, \ldots, 960$。（a）$[0, 1]$上的路径。（b）商$B_t / \sqrt t$对$\log_2 t$作图。底部的标记显示相邻采样时刻之间的符号变化。在$t = 2^{-60}$到$t = 1$之间，三条路径分别有$46$、$98$和$46$次符号变化。
:::

::: example ex:bpth-sqrt (除以平方根的商无界)
设$L$为$B_h / \sqrt h$当$h \downarrow 0$时的上极限。对于连续路径，只需考虑有理数$h$，因此$L$关于$\mathcal{F}_{0+}$可测，而$L$几乎必然为常数。设$c > 0$。若对无穷多个$n$都有$B_{1/n} > c / \sqrt n$，则$L \ge c$。对于$Z \sim N(0, 1)$，该事件的概率至少为$\limsup_n \mathbb{P}(B_{1/n} > c / \sqrt n) = \mathbb{P}(Z > c) > 0$。所以对每个$c = 1, 2, \ldots$，$L \ge c$几乎必然成立，且$L = \infty$几乎必然成立。上极限为无穷大，但这并未说明商增长有多快。@sec:bpth-lil给出了增长的速度。
:::

::: check chk:bpth-blumenthal
1. 事件$\{B_1 > 0\}$是否在$\mathcal{F}_{0+}$中？是否在$\{\int_0^{\varepsilon} B_t \, dt > 0 \text{ for all small } \varepsilon > 0\}$中？
2. 为什么@cor:bpth-zeros-near-zero与路径在$0$处的连续性并不矛盾？
3. 事件“对每个$\varepsilon > 0$，$B$在$(1, 1 + \varepsilon)$中都有零点”属于$\mathcal{F}_{1+}$。它的概率是$0$还是$1$？为什么该定理的证明在时刻$1$不成立？
:::
