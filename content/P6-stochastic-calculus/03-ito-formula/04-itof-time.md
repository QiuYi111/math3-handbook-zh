---
title: 时间与热方程
---

许多感兴趣的函数也依赖于时间，例如$B_t^2 - t$或$e^{\theta B_t - \theta^2 t/2}$。对于这些函数，只需在$t$中取一个导数就足够了，因为$dt \, dt = 0$和$dt \, dX = 0$。我们记$C^{1,2}(\mathbb{R} \times U)$表示具有连续偏导数$\partial_t f$、$\partial_i f$和$\partial_{ij} f$的函数$f(t, x)$。定义在$C^{1,2}([0, \infty) \times U)$上的函数可扩展为定义在$\mathbb{R} \times U$上的函数，通过$f(t, x) = 2 f(0, x) - f(-t, x)$在$t < 0$上实现，因此要求所有实数$t$是无损失的。

::: corollary cor:itof-time (伊藤公式（含时间）)
设$U \subseteq \mathbb{R}^d$为开集，$f \in C^{1,2}(\mathbb{R} \times U)$，且$X$如@thm:itof-ito所述。则几乎必然地，对所有$t \ge 0$，
$$ f(t, X_t) = f(0, X_0) + \int_0^t \partial_t f(s, X_s) \, ds + \sum_i \int_0^t \partial_i f(s, X_s) \, dX^i_s + \frac12 \sum_{i, j} \int_0^t \partial_{ij} f(s, X_s) \, d\langle X^i, X^j \rangle_s . $$ {#eq:itof-time}
:::

::: proof
对于多项式 $f$ 在 $(t, x)$ 中的情况，将 @thm:itof-ito 在 $\mathbb{R}^{d+1}$ 中应用于半鞅 $(t, X_t)$。其第一个分量具有有限变差，因此与所有分量的协变消失，@eq:itof-ito 变为 @eq:itof-time。对于一般的 $f$，根据 @lem:itof-approx 的第二部分选取多项式，使得 $\partial_t p_k$、$\partial_i p_k$ 和 $\partial_{ij} p_k$ 在 $1/k$ 中位于 $f$ 在 $[-k, k] \times K_k$ 上导数的附近。然后按照 @thm:itof-ito 证明的第2步取极限。新的积分 $\int_0^t \partial_t p_k(s, X_s) \, ds$ 对每条路径都收敛，由一致收敛性保证。
:::

对于在$\mathbb{R}^d$和$U = \mathbb{R}^d$中的布朗运动，@eq:itof-time式为
$$ f(t, B_t) = f(0, B_0) + \int_0^t \nabla f(s, B_s) \cdot dB_s + \int_0^t \Big( \partial_t f + \frac12 \Delta f \Big)(s, B_s) \, ds , $$
其中$\nabla$和$\Delta$作用于$x$。第一个积分是局部鞅。因此$f(t, B_t)$的漂移由算子$\partial_t + \frac12 \Delta$给出，且对反向热方程的解而言该漂移为零。

::: proposition prop:itof-heat (鞅与反向热方程)
设 $f \in C^{1,2}(\mathbb{R} \times \mathbb{R}^d)$，设 $B$是定义在 $\mathbb{R}^d$上的布朗运动，从 $x$出发。则 $f(t, B_t)$是连续局部鞅当且仅当
$$ \partial_t f + \frac12 \Delta f = 0 \quad \text{on } [0, \infty) \times \mathbb{R}^d . $$ {#eq:itof-backward-heat}
:::

::: proof
设 $g = \partial_t f + \frac12 \Delta f$ 为一个连续函数。若 $g = 0$，如上所示，$f(t, B_t)$ 等于 $f(0, x)$ 加上一个关于连续局部鞅 $B$ 的随机积分。反之，若 $f(t, B_t)$ 是一个连续局部鞅，则 $\int_0^t g(s, B_s) \, ds$，作为两个这样的鞅的差，也是一个连续局部鞅。它连续且具有有限变差，因此由 @thm:qvs-fv-constant 可知它是 $0$：几乎必然地，对所有 $t$ 有 $\int_0^t g(s, B_s) \, ds = 0$，因此由连续性可知，对所有 $s$ 有 $g(s, B_s) = 0$。对于 $s > 0$，$B_s$ 的分布在其定义域 $\mathbb{R}^d$ 上具有正密度，且 $g(s, \cdot)$ 连续，因此 $g(s, \cdot) = 0$ 处处成立。$s$ 的连续性保证了 $g(0, \cdot) = 0$。
:::

@fig:itof-heat 展示了函数 $f(t, x) = x^2 - t$，它在一维情形下满足 @eq:itof-backward-heat，同时画出了 $(t, x)$ 平面中的一条布朗路径。沿这条路径，$f$ 的值是一个鞅：路径在等高线之间上下穿行，没有趋势。

::: figure fig:itof-heat {fig=p6-itof-heat width=0.95}
(a) 函数 $c = -1, -\frac12, 0, \frac12, 1, 2$ 在 $(t, x)$ 平面中的等高线 $x^2 - t = c$（为抛物线），以及 $0 \le t \le 2$ 的一条布朗路径 $(t, B_t)$。(b) 沿同一条路径的值 $B_t^2 - t$。它从 $0$ 出发，且在每个时刻的均值都是 $0$。
:::

::: example ex:itof-space-time (时空多项式)
函数$e^{\theta x - \theta^2 t/2}$对每个实数$\theta$求解@eq:itof-backward-heat：$\partial_t$给出因子$-\theta^2/2$，$\frac12 \partial_{xx}$给出$\theta^2/2$。将其按$\theta$的幂级数展开，
$$ e^{\theta x - \theta^2 t/2} = \sum_{n \ge 0} \frac{\theta^n}{n!} H_n(t, x) . $$ {#eq:itof-space-time}
该级数连同它的各阶导数在 $(t, x, \theta)$ 上局部一致收敛，因此每个系数 $H_n$ 也满足 @eq:itof-backward-heat。把 $e^{\theta x}$ 与 $e^{-\theta^2 t/2}$ 的级数相乘，得到前四项：
$$ H_1 = x , \quad H_2 = x^2 - t , \quad H_3 = x^3 - 3tx , \quad H_4 = x^4 - 6tx^2 + 3t^2 . $$
由@prop:itof-heat、$B_t$、$B_t^2 - t$、$B_t^3 - 3t B_t$和$B_t^4 - 6t B_t^2 + 3t^2$可知，@exr:itof-hermite-four与@sec:itof-moments表明它们是局部鞅；它们是鞅。这些是时空多项式。在$t = 1$处，$H_n(1, x)$是概率学家所称的埃尔米特多项式，即$x^n$减去低阶项，Mathlib中记为`Polynomial.hermite`，而$H_n(t, x) = t^{n/2} H_n(1, x/\sqrt t)$是$t > 0$通过缩放得到的。@fig:itof-hermite展示了这两个鞅在同一路径上的情形。
:::

::: figure fig:itof-hermite {fig=p6-itof-hermite width=0.95}
布朗路径 $[0, 2]$ 上沿四条轨道的鞅 $B_t^2 - t$(a) 和 $B_t^3 - 3t B_t$(b)，水平线为 $0$。每条都从 $0$ 出发并保持均值 $0$；$B_t^2 - t \ge -t$ 以虚线 $-t$ 为下界。
:::

调和函数是不依赖于时间的解。如果$h \in C^2(\mathbb{R}^d)$具有$\Delta h = 0$，则$h(B_t)$是连续局部鞅，依据@prop:itof-heat。例如$\ln \lvert x \rvert$在$\mathbb{R}^2$中以及$\lvert x \rvert^{2-d}$在$\mathbb{R}^d$中的函数，仅在$0$之外是调和的，下一条陈述将处理这类情形。

::: proposition prop:itof-harmonic (布朗运动的调和函数)
设$U \subseteq \mathbb{R}^d$为开集且$h \in C^2(U)$在$\Delta h = 0$上成立，$U$。设$D$为有界开集且满足$\overline{D} \subset U$，令$B$从$x \in D$出发，且令$\sigma = \inf \{ t : B_t \notin D \}$。则$\mathbb{E}_x \sigma < \infty$，过程$h(B_{t \wedge \sigma})$是有界鞅，且$h(x) = \mathbb{E}_x h(B_\sigma)$。若$B$的每条路径均保持在$U$内，则$h(B)$为连续局部鞅。
:::

::: proof
最后一个结论是 @thm:itof-ito 与 $\Delta h = 0$。其余部分，由 @lem:itof-approx 证明中的截断可知，存在 $g \in C^2(\mathbb{R}^d)$，其在 $\overline{D}$ 的邻域内具有紧支集且满足 $g = h$。由 @eq:itof-brownian 对于 $g$ 及停止规则 @prop:itoi-stopping（3），
$$ g(B_{t \wedge \sigma}) = h(x) + \int_0^{t \wedge \sigma} \nabla g(B_s) \cdot dB_s + \frac12 \int_0^{t \wedge \sigma} \Delta g(B_s) \, ds . $$
对于$s < \sigma$，点$B_s$在$D$内，其中$\Delta g = \Delta h = 0$，因此最后一个积分消失。被积函数$\nabla g(B)$有界，所以随机积分是鞅，且$h(B_{t \wedge \sigma}) = g(B_{t \wedge \sigma})$是有界鞅。对于$\sigma$的期望，将相同的方法应用于$\lvert x \rvert^2$乘以截断函数，利用@ex:itof-powers的第2部分：$\lvert B_{t \wedge \sigma} \rvert^2 - d (t \wedge \sigma)$是鞅，因此$d \, \mathbb{E}_x (t \wedge \sigma) \le \sup_{y \in \overline D} \lvert y \rvert^2$，且由单调收敛定理得$\mathbb{E}_x \sigma < \infty$。最后在$h(x) = \mathbb{E}_x h(B_{t \wedge \sigma})$中取极限$t \to \infty$，由有界收敛定理。
:::

兰兰的P4（@thm:ctm-dynkin）是@eq:itof-brownian在$f \in C^2$上的情形，其支撑域为紧集。过程@eq:ctm-dynkin-martingale是$f(x) + \int_0^t \nabla f(B) \cdot dB$，因为被积函数有界，所以是一个鞅，且@eq:ctm-dynkin由停时和控制收敛定理得出，如同P4所述。P4是从高斯密度的热方程推导出该结果的。对每一个$f \in C^{1,2}$，伊藤公式将过程表示为一个局部鞅，写成一个积分形式。当该积分在$\tau$处停止后成为一致可积的鞅（例如，有界于$L^2$）且满足$\mathbb{E} \int_0^\tau \lvert \partial_t f + \frac12 \Delta f \rvert (s, B_s) \, ds < \infty$时，Dynkin公式成立。这种情况适用于有界$\nabla f$、有界$\partial_t f + \frac12 \Delta f$以及$\mathbb{E} \tau < \infty$。第12章对扩散过程也做了同样的处理。

::: check chk:itof-time
1. 对于哪个常数$c$，$e^{B_t + ct}$是一个局部鞅？
2. $h(x) = x_1^2 - x_2^2$在$\mathbb{R}^2$上是否是调和的？$(B^1_t)^2 - (B^2_t)^2$从$0$到$B$的平均值是多少？
:::
