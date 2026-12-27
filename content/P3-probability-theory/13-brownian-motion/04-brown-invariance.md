---
title: 缩放与其他对称性
---

将布朗路径截取到窗口$[0, \frac1{16}]$，时间放大$16$倍，空间放大$\sqrt{16} = 4$倍。@fig:brown-scaling用 numpy 随机种子$4$做到这一点。拉伸后的部分看起来像$[0, 1]$上的一条新布朗路径：没有任何特征能说明哪个面板是放大后的。

::: figure fig:brown-scaling {fig=p3-brown-scaling width=1.0 panels=2}
布朗缩放，numpy 随机种子$4$。（a）路径$B$，定义在$[0, 1]$上，由 Lévy 构造在第$16$级给出，按网格$2^{-10}$画出，窗口$[0, \frac1{16}]$用阴影标出。（b）在$[0, 1]$上的缩放副本$4 B_{t/16}$。两条所画路径的增量平方和与$1$之差都在$0.15$以内，正如@sec:brown-paths对$[0, 1]$上任意布朗路径所预言的那样。
:::

第一个工具是关于$B_t$的大数定律，附带一个路径最大值的界，我们稍后还会用到它。

::: proposition prop:brown-lln (大数定律)
设$B$为布朗运动。则对每个$T > 0$，
$$ \mathbb{E}\Big[\sup_{s \le T} B_s^2\Big] \le 4T , $$ {#eq:brown-doob}
当$t \to \infty$时，几乎必然地$B_t / t \to 0$。
:::

::: proof
固定$j$。值$B(kT 2^{-j})$和$k = 0, \ldots, 2^j$构成鞅，因为它们的增量相互独立且均值为$0$。Doob 的$L^2$不等式（在@thm:mart-doob-lp中取$p = 2$）给出$\mathbb{E}\big[\max_k B(kT 2^{-j})^2\big] \le 4 \, \mathbb{E}[B_T^2] = 4T$。随着$j$增大，最大值增大，由路径的连续性，其极限为$\sup_{s \le T} B_s^2$。由单调收敛定理（N6，@thm:mct-monotone）得@eq:brown-doob。

增量$B_n - B_{n-1}$独立且服从$N(0, 1)$，所以几乎必然地$B_n / n \to 0$（由强定律，@thm:slaw-kolmogorov）。令$R_n = \sup_{0 \le s \le 1} \lvert B_{n+s} - B_n \rvert$。过程$(B_{n+s} - B_n)_{s \ge 0}$增量独立，服从分布$N(0, \cdot)$，因此由@prop:brown-increments可知它是布朗运动。由@eq:brown-doob得$\mathbb{E} R_n^2 \le 4$。对$\varepsilon > 0$，切比雪夫不等式给出$\mathbb{P}(R_n > \varepsilon n) \le 4 / (\varepsilon^2 n^2)$，且这些数之和有限。由 Borel-Cantelli 引理，几乎必然地$R_n / n \to 0$。对$n \le t < n + 1$，
$$ \Big\lvert \frac{B_t}{t} \Big\rvert \le \frac{\lvert B_n \rvert + R_n}{n} \to 0 . $$
:::

## 不变性定理

::: theorem thm:brown-invariance (布朗运动的不变性)
设$B$为一个布朗运动。则下列各项均为布朗运动。

1. 对称性：$(-B_t)_{t \ge 0}$
2. 缩放：对每个$c > 0$，$(c^{-1/2} B_{ct})_{t \ge 0}$。
3. 平移：对每个$s \ge 0$，$(B_{s+t} - B_s)_{t \ge 0}$。它与$\mathcal{F}_s = \sigma(B_u : u \le s)$独立。
4. 时间反演：$X_0 = 0$，且对$t > 0$有$X_t = t B_{1/t}$。
:::

::: proof
在每种情况下，新的族都是$B$在有限个时刻取值的线性像，因此是均值为$0$的高斯过程。我们检验协方差和路径。

1. 协方差不变，路径是连续的。
2. $c^{-1} \min(cs, ct) = \min(s, t)$，且路径是连续的。
3. $\min(s + t, s + u) - s - s + s = \min(t, u)$，且路径连续。当$u \le s$且$t \ge 0$时，有$\operatorname{Cov}(B_u, B_{s+t} - B_s) = u - u = 0$。因此对$u_1, \ldots, u_m \le s$和$t_1, \ldots, t_l$，由@prop:lind-uncorrelated-independent知向量$(B_{u_i})$和$(B_{s + t_j} - B_s)$相互独立。这些有限族的事件构成π-系统，它们生成$\mathcal{F}_s$以及平移过程的σ-代数。由@thm:indep-pi-system可得独立性。
4. 对于$s, t > 0$，有$st \min(1/s, 1/t) = st / \max(s, t) = \min(s, t)$。对$t > 0$，路径连续。在$0$处令$u = 1/t$：则由@prop:brown-lln可知，当$t \to 0$时，$X_t = B_u / u \to 0$几乎必然成立。
:::

第二部分是**布朗运动缩放**，即@fig:brown-scaling背后的事实。它把关于长时间的问题转化为关于$[0, 1]$上的问题。例如，令$M_t = \max_{s \le t} B_s$。则$M_t = \sqrt{t} \max_{s \le 1} t^{-1/2} B_{ts}$，而最后这个最大值是$[0, 1]$上布朗运动的最大值。所以
$$ \mathbb{P}(M_t \ge a) = \mathbb{P}\big(M_1 \ge a / \sqrt{t}\big) . $$ {#eq:brown-max-scaling}
同样地，首次访问$a > 0$的时间$\tau_a = \inf\{t : B_t = a\}$，其分布与$a^2 \tau_1$相同。距离变为两倍，所需时间变为四倍。

第三部分说，路径在每个固定时刻$s$都会重新开始。这就是弱马尔可夫性质，Mathlib 将其记为`IsPreBrownianReal.indepFun_shift`。强马尔可夫性质（在停时处）需要更多工作，属于 P4。

时间反演把$B$在$t = 0$附近的行为变为它在$t = \infty$附近的行为，反过来也一样。于是关于小时间的问题具有零一答案。

::: proposition prop:brown-blumenthal (布卢门撒尔零一律)
设 $\mathcal{F}_{0+} = \bigcap_{t > 0} \sigma(B_s : s \le t)$。$\mathcal{F}_{0+}$中的每个事件的概率为 $0$ 或 $1$。
:::

这里不证明这一点。证明用到时刻$0+$处的马尔可夫性质，见 P4 [@morters2010，定理 2.7]。可将其与柯尔莫哥洛夫的零一律（@thm:indep-kolmogorov-01）比较，后者涉及的是相互独立的变量。

这是一个应用。设 $\tau = \inf\{t > 0 : B_t > 0\}$。对每个 $t > 0$，有 $\mathbb{P}(\tau \le t) \ge \mathbb{P}(B_t > 0) = \frac12$。因此 $\mathbb{P}(\tau = 0) = \lim_n \mathbb{P}(\tau \le 1/n) \ge \frac12$。事件 $\{\tau = 0\}$属于 $\mathcal{F}_{0+}$，所以其概率为 $1$。由对称性，路径在任意接近 $0$ 的时刻也呈负值。在正负值之间，路径必有一个零点，因此几乎必然地，$B$ 在每个区间 $(0, \varepsilon)$ 中有无穷多个零点。

::: check chk:brown-invariance
1. 求$2 B_{t/4}$的分布，以及$B_{9} - B_{5}$的分布。
2. 用@eq:brown-max-scaling比较$\mathbb{P}(M_4 \ge 2)$与$\mathbb{P}(M_1 \ge 1)$。
3. $(B_{2t} - B_t)_{t \ge 0}$ 是布朗运动吗？求 $\operatorname{Var}(B_{2t} - B_t)$ 及其在 $s$ 和 $t$ 处的协方差。
:::
