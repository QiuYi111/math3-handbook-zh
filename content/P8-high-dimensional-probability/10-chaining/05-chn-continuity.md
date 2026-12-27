---
title: 连续路径
---

有限的熵积分也给出连续路径。靠近$0$的那部分积分控制连续模。

::: theorem thm:chn-continuity (连续版本及其连续模) {lean="none: Mathlib has no entropy condition for a continuous version"}
设$(X_t)_{t \in T}$是中心化过程，关于$d$的增量为次高斯的，常数为$K$，且$\int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon$有限。

1. 存在一个版本，其所有路径在$T$上都是一致连续的。
2. 对这个版本及每个$\delta > 0$
$$ \mathbb{E} \sup_{d(s, t) < \delta} \lvert X_s - X_t \rvert \le 37 K \int_0^\delta \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon . $$ {#eq:chn-modulus}
若@eq:chn-exponential成立，则$37K$可被$26$替代。
:::

对于第2部分，每条链从一点通向半径$\delta$的网。若两点距离小于$\delta$，则它们各自链在该网中的终点也彼此接近。

::: proof
*有限集的界。* 设$\Delta = \Delta(T)$。若$\delta \ge \Delta$，则@eq:chn-two-point比@eq:chn-modulus更强。所以设$0 < \delta < \Delta$，并设$F \subseteq T$有限。令$r_k = 2^{-k} \delta$对$k \ge 0$成立。设$U_k$是半径$r_k$的$M_k = N(T, d, r_k)$个球构成的网，并给每个$s \in U_k$（$k \ge 1$）指定$U_{k-1}$中的父节点，使其距离小于$r_{k-1}$。对每个$t \in F$，令$t_m \in U_m$满足$d(t, t_m) < r_m$，并沿父节点一路走到$t_0 \in U_0$。则
$$ d(t, t_0) < r_m + \sum_{k=1}^m r_{k-1} = r_m + 2\delta - 2 r_m < 2 \delta . $$

*链式结构。* 最大的$M$数$\lvert X_s - X_{s'} \rvert$是最大的$2M$增量。因此由@eq:chn-links
$$ \mathbb{E} \max_{t \in F} \lvert X_t - X_{t_0} \rvert \le 2 K r_m \sqrt{\log(2 \lvert F \rvert)} + \sum_{k=1}^m 2 K r_{k-1} \sqrt{\log(2 M_k)} . $$
对于$k \ge 1$我们有$r_k < \Delta/2$，所以$M_k \ge 2$和$\log(2 M_k) \le 2 \log M_k$。如同证明@thm:chn-dudley一样，$\sum_{k \ge 1} r_k \sqrt{\log M_k} \le 2 \int_0^{\delta/2} \sqrt{\log N} \, d\varepsilon$。当$m$足够大时，右边至多为$8 \sqrt2 \, K \int_0^{\delta/2} \sqrt{\log N} \, d\varepsilon$加上一个我们可以任意小的数。

*收尾。* 设$s, t \in F$且$d(s, t) < \delta$。则$d(s_0, t_0) < 5\delta$。共有至多$M_0^2$对$(s_0, t_0)$（按两种顺序计），所以最大$\lvert X_{s_0} - X_{t_0} \rvert$的均值至多为$2K \cdot 5 \delta \sqrt{\log M_0^2} = 10 \sqrt2 \, K \delta \sqrt{\log N(T, d, \delta)} \le 10 \sqrt2 \, K \int_0^\delta \sqrt{\log N} \, d\varepsilon$。将它加上链的界的二倍，得到
$$ \mathbb{E} \max_{s, t \in F, \; d(s, t) < \delta} \lvert X_s - X_t \rvert \le 26 \sqrt2 \, K \int_0^\delta \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon , $$ {#eq:chn-modulus-finite}
其中$26 \sqrt 2 = 36.8$。在@eq:chn-exponential下，$2K$变为$\sqrt2$，其因子为$26$。

*这个版本。* 数$N(T, d, \varepsilon)$都有限，所以$T$有可数稠密子集$D$。令$\omega(\delta)$为$\lvert X_s - X_t \rvert$在$s, t \in D$且$d(s, t) < \delta$上的上确界。由单调收敛（@thm:mct-monotone），$\mathbb{E} \omega(\delta)$至多为@eq:chn-modulus-finite的右端。该积分有限，所以$\mathbb{E} \omega(\delta) \to 0$当$\delta \to 0$。但$\omega(\delta)$不随$\delta$减小而增加，所以对每条路径其极限都存在。该极限的均值为$0$，且$\omega(\delta) \to 0$几乎必然成立。在这个事件上，路径在$D$上一致连续；若先把距离为$0$的点等同，则由@thm:cmpl-extension它可一致连续地延拓为$\tilde X$，定义在$T$上。在此事件之外，令$\tilde X = 0$。

设$t \in T$和$s_k \in D$满足$s_k \to t$。则$X_{s_k} \to \tilde X_t$几乎必然成立，且$X_{s_k} \to X_t$依概率成立。所以$\tilde X_t = X_t$几乎必然成立，且$\tilde X$是其一个版本。因为其路径连续，@eq:chn-modulus中的上确界几乎必然为$\omega(\delta)$。
:::

## 布朗运动

::: corollary cor:chn-brownian (布朗运动的模) {lean="none: it rests on thm:chn-continuity"}
设$(B_t)$为布朗运动。存在通用常数$c, C > 0$，使得对$0 < \delta \le 1$
$$ c \, \sqrt{\delta \log(e/\delta)} \le \mathbb{E} \max_{s, t \in [0, 1], \; \lvert s - t \rvert \le \delta} \lvert B_s - B_t \rvert \le C \sqrt{\delta \log(e/\delta)} , $$ {#eq:chn-brownian-modulus}
并且$C = 37$足够大。
:::

::: proof
*上界。* 设$d(s, t) = \sqrt{\lvert s - t \rvert}$。由@eq:chn-line-cover，对$\varepsilon \le 1$有$N([0, 1], d, \varepsilon) \le \varepsilon^{-2}$：当$\varepsilon^2 > \frac12$时左边为$1$，当$\varepsilon^2 \le \frac12$时至多为$\frac{1}{2\varepsilon^2} + 1 \le \varepsilon^{-2}$。令$\varepsilon = \sqrt\delta \, v$。平方根函数是凹的，且$\int_0^1 \log(1/v) \, dv = 1$，所以
$$ \int_0^{\sqrt\delta} \sqrt{\log N} \, d\varepsilon \le \sqrt\delta \int_0^1 \sqrt{\log(1/\delta) + 2 \log(1/v)} \, dv \le \sqrt{\delta \, ( \log(1/\delta) + 2 )} \le \sqrt{2 \delta \log(e/\delta)} . $$
由@eq:chn-modulus及因子$26$可知，对$\lvert s - t \rvert < \delta$的上确界取平均，结果至多为$26 \sqrt2 \sqrt{\delta \log(e/\delta)}$。路径是连续的，所以$\lvert s - t \rvert = \delta$的配对不会有影响。

*下界。* 设 $m = \lfloor 1/\delta \rfloor \ge 1$。在区间 $[(i-1)\delta, i \delta]$（其中 $i \le m$）上的增量为 $\sqrt\delta \, g_i$，其中 $g_i$ 是独立标准高斯变量。由 @prop:sgv-gaussian-maximum 可知，存在常数 $c_1 > 0$，使得对所有 $m \ge 1$ 都有 $\mathbb{E} \max_{i \le m} \lvert g_i \rvert \ge c_1 \sqrt{\log(em)}$。由于 $m \ge 1/(2\delta)$ 且 $\log(e/\delta) \ge 1$，我们有 $\log(em) \ge \log(e/\delta) - \log 2 \ge (1 - \log 2) \log(e/\delta)$。
:::

@fig:chn-modulus给出了单条路径的阶。

::: figure fig:chn-modulus {fig=p8-chn-modulus width=0.95 panels=2}
(a) 布朗运动在 $[0, 1]$ 上的一条路径。(b) 对该路径，满足 $\lvert s - t \rvert \le \delta$ 的最大 $\lvert B_s - B_t \rvert$（用点表示）随 $\delta$ 的变化。实线为 $\sqrt{2 \delta \log(1/\delta)}$，虚线为 $\sqrt\delta$。两个坐标轴均为对数坐标。
:::

## 余弦的随机和

::: example ex:chn-cosines (系数 $1/k$)
设 $g_1, g_2, \ldots$ 为相互独立的标准高斯变量，并对 $t \in [0, 2\pi]$ 令
$$ X_t = \sum_{k=1}^\infty \frac{g_k}{k} \cos kt . $$
对每个 $t$，级数在 $L^2$ 中收敛，且 $(X_t)$ 是中心高斯过程。但 $\sum \frac1k \lvert g_k \rvert = \infty$ 几乎必然成立，因此需要论证路径是连续的。对 $h = \lvert s - t \rvert$，有 $\lvert \cos ks - \cos kt \rvert \le 2 \lvert \sin(kh/2) \rvert$，因此
$$ d(s, t)^2 \le \sum_{k=1}^\infty \frac{4 \sin^2(kh/2)}{k^2} = \sum_{k=1}^\infty \frac{2 (1 - \cos kh)}{k^2} = \pi h - \frac{h^2}{2} \le \pi h . $$
最后的和是抛物线的傅里叶级数。所以 $N([0, 2\pi], d, \varepsilon) \le \pi^2/\varepsilon^2 + 1$，熵积分有限，从而该过程存在路径连续的版本。由 @eq:chn-modulus 可知，相距 $h$ 的两点上的增量至多是 $\sqrt{h \log(1/h)}$ 这个阶，与布朗运动相同。@exr:chn-cosines 讨论了其他系数。
:::

## 用矩代替尾概率 {#sec:chn-p4-link link=P4}

P4 用矩证明连续性：若 $\mathbb{E} \lvert X_s - X_t \rvert^p \le C \lvert s - t \rvert^{1+b}$ 且 $b > 0$，则存在连续版本（@thm:bmc-kolmogorov-chentsov，其中 $\alpha = p$，$\beta = b$）。对 $1 + b \le p$ 来说，这也是链式法，所用距离为 $\lvert s - t \rvert^{(1+b)/p}$，并用 $N^{1/p}$ 代替 $\sqrt{\log N}$（@exr:chn-moments）。对布朗运动，矩方法只能给出低于 $\frac12$ 的 Hölder 阶。P4 还给出了 @eq:chn-brownian-modulus 的精确常数：由 @thm:bpth-levy-modulus 可知，当 $\delta \to 0$ 时，模量与 $\sqrt{2\delta \log(1/\delta)}$ 之比几乎必然趋于 $1$。

::: check chk:chn-continuity
1. @ex:chn-bad-version 的过程 $(Y_t)$ 的常数 $K$ 可以任意小。@thm:chn-continuity 给出的是哪个版本？
2. 在 $[0, 1]$ 上的中心化过程满足 @eq:chn-exponential，其中 $d(s, t) = \lvert s - t \rvert^{1/10}$。它有连续版本吗？
3. 如果我们只知道 $\omega(\delta)$ 的均值趋于 $0$，为什么它的极限几乎必然为 $0$？
:::
