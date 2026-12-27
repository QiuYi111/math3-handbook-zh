---
title: Dynkin 公式与常返性
---

对于连续时间链，设其 Q 矩阵为$Q$，函数$f$在某一状态取$1$，在其他状态取$0$，则$f(X_t)$的均值的导数为$\mathbb{E}[(Qf)(X_t)]$。这是第 6 章的前向方程。对于布朗运动，算子$\frac12 \Delta$起到$Q$的作用，其中$\Delta f = \sum_i \partial_i^2 f$。P6 有一般理论。这里我们只需要一个公式。

::: theorem thm:ctm-dynkin (Dynkin 的公式) {lean="none: the proof needs the heat semigroup and martingales in continuous time, which are not in Lean yet"}
设$f \in C^2(\mathbb{R}^d)$具有紧支集，并设$B$从$x$出发。则
$$ N_t = f(B_t) - \int_0^t \tfrac12 \Delta f(B_s) \, ds $$ {#eq:ctm-dynkin-martingale}
对$(\mathcal{F}_t)$是鞅。若$\tau$是$(\mathcal{F}_{t+})$的停时且满足$\mathbb{E}_x[\tau] < \infty$，则**Dynkin 公式**成立：
$$ \mathbb{E}_x[f(B_\tau)] = f(x) + \mathbb{E}_x \int_0^\tau \tfrac12 \Delta f(B_s) \, ds . $$ {#eq:ctm-dynkin}
:::

::: proof
*固定时间。* 从起点$x$出发，$B_t$的密度为$p_t(y - x)$，其中$p_t(z) = (2 \pi t)^{-d/2} e^{-\lvert z \rvert^2/(2t)}$。对$t > 0$，它满足热方程：
$$ \partial_t p_t(z) = \Big(\frac{\lvert z \rvert^2}{2 t^2} - \frac{d}{2t}\Big) p_t(z) = \tfrac12 \Delta p_t(z) . $$
在$[\varepsilon, T]$上，该导数有界，其中$\varepsilon > 0$，且$f$具有紧支集。所以可以在积分号下求导（@thm:mct-parameter-derivative），然后在每个坐标方向上两次分部积分，没有边界项：
$$ \frac{d}{dt} \mathbb{E}_x[f(B_t)] = \int \tfrac12 \Delta p_t(y - x) \, f(y) \, dy = \int p_t(y - x) \, \tfrac12 \Delta f(y) \, dy = \mathbb{E}_x\big[\tfrac12 \Delta f(B_t)\big] . $$
从$\varepsilon$积分到$t$，再令$\varepsilon \downarrow 0$。由于$f$和$\Delta f$有界且连续，且$B_\varepsilon \to x$，由控制收敛定理得
$$ \mathbb{E}_x[f(B_t)] = f(x) + \int_0^t \mathbb{E}_x\big[\tfrac12 \Delta f(B_s)\big] \, ds . $$ {#eq:ctm-dynkin-fixed}

*鞅。* $N_t$有界且适应。设$s < t$和$A \in \mathcal{F}_s$。在$s$之后，路径为$B_s + W$，其中$W$与$\mathcal{F}_s$独立。由 Fubini 定理，以及起点$B_s$处的@eq:ctm-dynkin-fixed，$N_t - N_s = f(B_t) - f(B_s) - \int_s^t \frac12 \Delta f(B_u) \, du$在$A$上的均值是$0$。

*停止。* 由@cor:ctm-unbounded，$\mathbb{E}_x[N_{\tau \wedge t}] = f(x)$对所有$t$成立。由于$t \to \infty$，$f(B_{\tau \wedge t}) \to f(B_\tau)$几乎必然且有界，且积分至多为$\frac{\tau}{2} \sup \lvert \Delta f \rvert$，其具有有限期望。因此，控制收敛定理给出@eq:ctm-dynkin。
:::

若直到时刻$\tau$时$\Delta f = 0$，则$f(B_\tau)$的均值为$f(x)$。我们在两个球面之间使用这个结论。作为$\rho = \lvert y \rvert$的函数，对$y \ne 0$有$\Delta h = h'' + \frac{d-1}{\rho} h'$，因此下列函数在远离$0$处满足$\Delta h = 0$：
$$ h(y) = \lvert y \rvert \;\; (d = 1) , \qquad h(y) = \ln \lvert y \rvert \;\; (d = 2) , \qquad h(y) = \lvert y \rvert^{2 - d} \;\; (d \ge 3) . $$ {#eq:ctm-radial}

::: proposition prop:ctm-recurrence (常返性与非常返性) {lean="none: the proof rests on Dynkin's formula, which is not in Lean yet"}
设$S_\rho = \inf\{t \ge 0 : \lvert B_t \rvert = \rho\}$，且设$0 < r < \lvert x \rvert < R$。

1. 由$h$中的@eq:ctm-radial，将其写为$\lvert y \rvert$的函数，得$\displaystyle \mathbb{P}_x(S_r < S_R) = \frac{h(R) - h(\lvert x \rvert)}{h(R) - h(r)}$。
2. 设 $d \le 2$。对于每一个起点，几乎必然地 $B$ 在任意大的时间都会访问每一个非空开集。
3. 设$d \ge 2$和$y \in \mathbb{R}^d$。对每个起点，几乎必然地$B_t \ne y$对所有$t > 0$成立。
4. 设 $d \ge 3$。对每个起点，$\lvert B_t \rvert \to \infty$几乎必然成立。
:::

::: proof
1. 设 $\tau = S_r \wedge S_R$。它至多等于第一个坐标离开 $(-R, R)$ 的退出时间，而该退出时间由 @prop:brown-exit 知具有有限期望。函数 $h$ 在 $0$ 处未定义，因此乘以一个在 $r \le \lvert y \rvert \le R$ 上为 $1$、在 $\lvert y \rvert \le \frac r2$ 和 $\lvert y \rvert \ge 2R$ 上为 $0$ 的 $C^2$ 函数。乘积 $f$ 属于 $C^2$ 且具有紧支集，且在 $s \le \tau$ 上满足 $\Delta f(B_s) = 0$。由 @thm:ctm-dynkin 知，$h(\lvert x \rvert) = q \, h(r) + (1 - q) \, h(R)$ 具有 $q = \mathbb{P}_x(S_r < S_R)$。
2. 设 $R \to \infty$。则 $h(R) \to \infty$，且 $S_R \to \infty$，因为路径在有界区间上有界。所以当 $\lvert x \rvert > r$ 时 $\mathbb{P}_x(S_r < \infty) = 1$ 成立。对 $n \in \mathbb{N}$，路径在 $n$ 之后是起点为 $B_n$ 的布朗运动。因此，路径几乎必然在某个时刻 $t \ge n$ 位于球 $\{\lvert y \rvert \le r\}$ 内，而且这对所有 $n$ 同时成立。对以其他中心为心的球也是如此。每个非空开集都包含可数个以有理点为球心、有理数为半径的球之一。
3. 不妨取 $y = 0$。先设起点为 $x \ne 0$，并取 $d = 2$。在到达 $S_R$ 之前先到达 $0$ 的路径，在此之前会到达半径为 $r < \lvert x \rvert$ 的每个球面，所以 $\mathbb{P}_x(S_0 < S_R) \le \frac{\ln R - \ln \lvert x \rvert}{\ln R - \ln r} \to 0$ 对 $r \to 0$ 成立。设 $R \to \infty$：$\mathbb{P}_x(S_0 < \infty) = 0$。对任意起点，几乎必然有 $B_{1/n} \ne 0$，所以路径在 $\frac1n$ 之后几乎必然不访问 $0$。对 $n$ 取并集。对 $d \ge 3$，看前两个坐标。
4. 在第一部分中取 $R \to \infty$：对 $\lvert x \rvert > r$ 有 $\mathbb{P}_x(S_r < \infty) = (r/\lvert x \rvert)^{d-2}$。对 $R > \max(r, \lvert x \rvert)$，时间 $S_R$ 是有限的，且由强马尔可夫性，路径在 $S_R$ 之后以概率 $(r/R)^{d-2}$ 访问 $\{\lvert y \rvert \le r\}$。所以对这些 $R$ 全部成立，$B$ 在任意大时刻处于该球内的概率至多为 $(r/R)^{d-2}$，因此该概率为 $0$。取 $r = 1, 2, \ldots$。
:::

在平面上，返回所需时间较长（@fig:ctm-annulus）。从距离 $1$ 出发，路径在到达距离 $\frac{1}{100}$ 之前比到达距离 $100$ 的概率为 $\frac12$，比到达距离 $10^6$ 的概率为 $\frac{6}{8} = \frac34$。在维度 $3$ 中，第一个概率为 $\frac{0.99}{99.99} = 0.0099$。P1 在维度 $2$ 和 $3$ 之间，对于简单随机游走（@thm:polya-recurrence）具有相同的性质。游走会在平面上返回起点，但布朗运动仅会返回到其邻域内。

::: figure fig:ctm-annulus {fig=p4-ctm-annulus width=1.0 panels=2}
(a) 从距$0$为$1$的点出发的三条模拟平面路径，绘制到离开圆环$\frac12 < \lvert y \rvert < 2$为止，随机种子取自 numpy，值为$12$。先到达内圆周的概率为$\frac12$。(b) 从距离$1$处出发，先到达距离$\frac12$而不是距离$R$的概率。对于$d = 1$和$2$，它趋于$1$，对于$d = 2$则趋于得很慢。对于$d = 3$，它趋于$\frac12$。
:::

::: example ex:ctm-ball (从一个球的平均退出时间)
设 $\lvert x \rvert < R$。取 $f(y) = \lvert y \rvert^2$（$\lvert y \rvert \le R$），并在外部截断。于是 $\frac12 \Delta f = d$。所以 $R^2 = \lvert x \rvert^2 + d \, \mathbb{E}_x[S_R]$，且 $\mathbb{E}_x[S_R] = \frac{R^2 - \lvert x \rvert^2}{d}$。对 $d = 1$ 和 $a = b = R$，若起点为 $0$，这仍是 $ab$。
:::

在维度$3$中，路径最后一次到达球体，因此它在那里停留了有限时间。这个时间的期望有一个简洁的表达形式。

::: example ex:ctm-occupation (单位球内的时间)
设 $d = 3$。对 $z \ne 0$ 作代换 $u = \lvert z \rvert / \sqrt t$，得
$$ \int_0^\infty p_t(z) \, dt = \frac{2}{(2 \pi)^{3/2} \lvert z \rvert} \int_0^\infty e^{-u^2/2} \, du = \frac{1}{2 \pi \lvert z \rvert} . $$
由富比尼定理，起点为 $0$ 时在单位球内停留的总时间的均值是
$$ \int_{\lvert y \rvert \le 1} \frac{dy}{2 \pi \lvert y \rvert} = \int_0^1 \frac{4 \pi \rho^2}{2 \pi \rho} \, d\rho = 1 . $$
第一次离开该球发生在均值 $\frac13$ 之后。所以三分之二的时间属于后续访问。对 $d \le 2$，在 $t$ 上的积分发散，因为 $p_t(z)$ 是 $t^{-d/2}$ 的量级。
:::

::: check chk:ctm-dynkin
1. 为什么@prop:ctm-recurrence的第一部分证明需要使用下界半径$r > 0$？
2. 对于$d = 3$和$\lvert x \rvert = 2$，路径最终到达单位球的概率是多少？
3. @eq:ctm-dynkin是否适用于$d = 1$，起点$0$以及$\tau = T_1$和$f(y) = y$？哪些定理的条件不成立？
:::
