---
title: 规则与不等式
---

在$[0, T]$上的右连续过程由其在可数稠密集上的取值决定。因此，P3中的不等式通过极限扩展到连续时间。

::: proposition prop:ctm-doob (多布不等式) {lean="none: Mathlib has maximal_ineq for discrete time only, and the passage to right-continuous paths is long"}
设 $T > 0$。

1. 设$X$为一个子鞅，且其所有路径都是右连续的。则$\lambda \, \mathbb{P}\big(\sup_{t \le T} X_t \ge \lambda\big) \le \mathbb{E}[X_T^+]$对$\lambda > 0$成立。
2. 设$M$为一个鞅，且其所有路径均为右连续的。则对于$p > 1$
$$ \big\lVert \sup_{t \le T} \lvert M_t \rvert \big\rVert_p \le \frac{p}{p - 1} \, \lVert M_T \rVert_p . $$ {#eq:ctm-doob-lp}
:::

::: proof
设 $D_n = \{k 2^{-n} T : 0 \le k \le 2^n\}$。由右连续性，对 $[0, T]$ 的上确界等于对 $\bigcup_n D_n$ 的上确界，且等于对 $D_n$ 的最大值的递增极限。特别地，它是可测的。在离散时间下，$D_n$ 上的取值构成一个子鞅。

1. 对于$0 < \nu < \lambda$，事件$\{\max_{D_n} X > \nu\}$增加到$\{\sup X > \nu\}$。因此$\nu \, \mathbb{P}(\sup X > \nu) \le \mathbb{E}[X_T^+]$由@thm:mart-doob-maximal得出。设$\nu \uparrow \lambda$。
2. 若$\lVert M_T \rVert_p = \infty$，则无需证明。否则对$D_n$应用@thm:mart-doob-lp，并使用单调收敛性。
:::

::: example ex:ctm-exponential-bound (一个指数界)
设 $a, t, \theta > 0$。过程 $e^{\theta B_s - \theta^2 s/2}$是鞅，因此 $e^{\theta B_s}$是上鞅，其期望为 $e^{\theta^2 s/2}$。由第1部分结合 $\lambda = e^{\theta a}$，得 $\mathbb{P}(\max_{s \le t} B_s \ge a) \le e^{-\theta a + \theta^2 t/2}$。最优选择是 $\theta = \frac at$：
$$ \mathbb{P}\Big(\max_{s \le t} B_s \ge a\Big) \le e^{-a^2/(2t)} . $$
对于$a = 2$和$t = 1$而言，这是$0.1353$。@cor:ctm-maximum给出了精确值$0.0455$。该界具有正确的指数幂次，且其证明无需对称性。因此，它也适用于其他具有指数鞅的过程。
:::

::: proposition prop:ctm-convergence (收敛) {lean="none: the proof needs the upcrossing bound on dyadic times, which is not in Lean yet"}
设$X$为一个子鞅，其所有路径均为右连续的，且$\sup_t \mathbb{E}[X_t^+] < \infty$。则$X_t$几乎必然地随着$t \to \infty$收敛到一个可积变量$X_\infty$。若$M$为一个一致可积的鞅，且其所有路径均为右连续的，则也满足$M_t \to M_\infty$在$L^1$中，且对每个$t$，有$M_t = \mathbb{E}[M_\infty \mid \mathcal{F}_t]$几乎必然成立。
:::

::: proof
设$a < b$为有理数。设$U_n$为$[a, b]$被$X$在时间$k 2^{-n} \le n$处上穿的次数。由@thm:mconv-upcrossing知，$(b - a) \mathbb{E}[U_n] \le \sup_t \mathbb{E}[X_t^+] + \lvert a \rvert$。$U_n$单调递增，因此$U = \lim_n U_n$具有有限均值且几乎必然有限。若$\liminf_t X_t < a < b < \limsup_t X_t$，则由右连续性可知，路径在二进制时刻依次位于$a$以下且在$b$以上，且无限次发生，故$U = \infty$。所有配对$a < b$的并集是一个零概率事件，且在该事件之外，$X_t$在$[-\infty, \infty]$中趋于极限。由Fatou引理得$\mathbb{E} \lvert X_\infty \rvert \le \sup_t \mathbb{E} \lvert X_t \rvert \le 2 \sup_t \mathbb{E}[X_t^+] - \mathbb{E}[X_0] < \infty$。

对于$M$，@thm:mconv-ui在$L^1$中沿整数给出$M_n \to M_\infty$。对于$n \ge t$，我们有$M_t = \mathbb{E}[M_n \mid \mathcal{F}_t]$，且$n \to \infty$给出$M_t = \mathbb{E}[M_\infty \mid \mathcal{F}_t]$。所以对于$t \ge n$，我们有$\mathbb{E} \lvert M_t - M_n \rvert = \mathbb{E} \big\lvert \mathbb{E}[M_\infty - M_n \mid \mathcal{F}_t] \big\rvert \le \mathbb{E} \lvert M_\infty - M_n \rvert$，且$M_t \to M_\infty$在$L^1$中。
:::

两者都需要右连续路径。不等式@ex:ctm-bad-version说明了这一点。对于收敛性，取那个例子的$U$，并令$M_t = 1$在$t - U$是数字$0, 1, 2, \ldots$或$M_t = 0$时成立，否则不成立。再次，对每个$t$，$M_t = 0$几乎必然成立，但没有任何路径收敛。下一个定理说明可以得到良好的路径。两个过程$M$和$N$是彼此的修改（modification），如果对每个$t$（@def:bmc-modification）都有$\mathbb{P}(M_t = N_t) = 1$。

::: theorem thm:ctm-cadlag (右连续左极限修改) {lean="none: the càdlàg modification needs the upcrossing bound and the usual conditions, which are not in Lean yet"}
设滤子满足通常条件，且$M$为一个鞅。则$M$存在一个修改$N$，该修改是鞅，且其路径均为右连续左极限（càdlàg）。
:::

::: proof
设$D$为二进有理数集合$k 2^{-n} \ge 0$。

*极限存在。* 设$T \in \{1, 2, \ldots\}$，且设$a < b$为有理数。在时间$k 2^{-n} \le T$内，$[a, b]$的上穿次数至多为$(\mathbb{E} \lvert M_T \rvert + \lvert a \rvert)/(b - a)$，且$\lambda \, \mathbb{P}(\max \lvert M \rvert \ge \lambda) \le \mathbb{E} \lvert M_T \rvert$由@thm:mart-doob-maximal在$\lvert M \rvert$处给出。设$n \to \infty$。在某个零概率事件$\Lambda$之外，对所有$T$，$a$和$b$，函数在$D \cap [0, T]$上的取值具有有限次上穿$[a, b]$且有界。取一条路径位于$\Lambda$之外。若$M_q$在$q \downarrow t$趋于$D$时无极限，则存在有理数$a < b$介于下极限与上极限之间，并出现无限多次上穿。同样的结论也适用于$q \uparrow t$。因此，对所有$t$，极限$M_{t+} = \lim_{q \downarrow t, \, q \in D, \, q > t} M_q$和$M_{t-}$（关于$t > 0$）均存在且为有限值。

*过程。* 在$\Lambda$外令$N_t = M_{t+}$，且在$\Lambda$上令$N_t = 0$。若$\lvert M_q - N_t \rvert \le \varepsilon$对所有$q \in D \cap (t, t + \delta)$成立，则$\lvert N_s - N_t \rvert \le \varepsilon$对$s \in [t, t + \delta)$成立。于是$N$右连续，并且同样地，其左极限为$M_{t-}$。零事件$\Lambda$属于$\mathcal{F}_0$。因此对每个$s > t$，$N_t$是$\mathcal{F}_s$-可测的；又由滤子的右连续性，它是$\mathcal{F}_t$-可测的。

*修正。* 令$q_n \in D$递减到$t$，且$t < q_n \le T$。由@prop:mconv-cexp-ui知，变量$M_{q_n} = \mathbb{E}[M_T \mid \mathcal{F}_{q_n}]$一致可积，并且几乎必然收敛到$N_t$。由@thm:mct-vitali知，它们在$L^1$中收敛。对$A \in \mathcal{F}_t$有$\mathbb{E}[M_{q_n} ; A] = \mathbb{E}[M_t ; A]$，故$\mathbb{E}[N_t ; A] = \mathbb{E}[M_t ; A]$。两个变量都是$\mathcal{F}_t$-可测的，所以$N_t = M_t$几乎必然成立。于是$N$也是鞅。
:::

该证明表明，对每个滤子有$M_t = \mathbb{E}[M_{t+} \mid \mathcal{F}_t]$。滤子的右连续性去掉了条件期望。

::: example ex:ctm-no-version (无法通过任何修正消除的跳跃)
设$\xi = \pm 1$各以概率$\frac12$取值。设$\mathcal{F}_t$包含概率为$0$和$1$的事件，对所有$t \le 1$的事件，以及$t > 1$的所有事件。过程$M_t = \xi \mathbf{1}_{\{t > 1\}}$是鞅。若存在右连续修正$N$，则几乎必然有$N_1 = \lim_n N_{1 + 1/n} = \xi$，但几乎必然有$N_1 = M_1 = 0$。因此不存在这样的修正。滤子在$1$处不右连续。
:::

::: check chk:ctm-regularity
1. 为何@prop:ctm-doob对@ex:ctm-bad-version中的过程不成立？请指出证明中的哪一步。
2. 兰兰证明@thm:ctm-cadlag时，哪里用到了$\mathcal{F}_0$包含零集？
3. 设对所有$t$有$\lvert M_t \rvert \le 1$，且路径右连续。$M_t$是否几乎必然收敛，是否也在$L^1$中收敛？
:::
