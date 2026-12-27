---
title: 多布收敛定理
---

一条不收敛的路径会无限次穿过具有有理端点的区间。上穿不等式说明，一个在$L^1$处有界的子鞅只会有限次穿过每个区间。

::: theorem thm:mconv-doob (多布收敛定理)
设$(X_n)$为鞅下过程，满足$\sup_n \mathbb{E}[X_n^+] < \infty$。则$X_n$几乎必然收敛到极限$X_\infty$，且$\mathbb{E}\lvert X_\infty \rvert < \infty$。
:::

::: proof
设$K = \sup_n \mathbb{E}[X_n^+]$，并固定有理数$a < b$。计数$U_n[a, b]$增加到所有上穿的总次数$U_\infty[a, b]$。由@thm:mconv-upcrossing和$(x - a)^+ \le x^+ + \lvert a \rvert$，
$$ (b - a) \, \mathbb{E}\big[U_n[a, b]\big] \le K + \lvert a \rvert \quad \text{for each } n . $$
由单调收敛定理（N6，@thm:mct-monotone），$\mathbb{E}\big[U_\infty[a, b]\big] < \infty$，所以$U_\infty[a, b] < \infty$几乎必然成立。在事件$\{\liminf_n X_n < a < b < \limsup_n X_n\}$上，路径对$[a, b]$有无限多次上穿，所以该事件概率为零。在可数多个有理数对上，这些事件的并集概率也为零。在该并集之外有$\liminf_n X_n = \limsup_n X_n$，所以$X_n$几乎必然在$[-\infty, \infty]$中收敛。

对于可积性，Fatou引理（N6，@thm:mct-fatou）给出$\mathbb{E}[X_\infty^+] \le \liminf_n \mathbb{E}[X_n^+] \le K$。由于$\mathbb{E}[X_n] \ge \mathbb{E}[X_0]$，
$$ \mathbb{E}[X_n^-] = \mathbb{E}[X_n^+] - \mathbb{E}[X_n] \le K - \mathbb{E}[X_0] , $$
Fatou引理给出$\mathbb{E}[X_\infty^-] \le K - \mathbb{E}[X_0]$。因此$\mathbb{E}\lvert X_\infty \rvert < \infty$，特别地，$X_\infty$几乎必然有限。
:::

这就是**鞅收敛定理**。同样的计算表明，$\sup_n \mathbb{E}[X_n^+] < \infty$当且仅当$\sup_n \mathbb{E}\lvert X_n \rvert < \infty$，所以该条件说明鞅下过程在$L^1$中有界。对于超鞅，把定理应用于$-X$。

::: proposition prop:mconv-supermartingale (非负超鞅的收敛)
设$(X_n)$为超鞅，且对每个$n$有$X_n \ge 0$。则$X_n \to X_\infty$几乎必然成立，且$\mathbb{E}[X_\infty] \le \mathbb{E}[X_0]$。
:::

::: proof
$(-X_n)$是子鞅，且满足$(-X_n)^+ = 0$，因此@thm:mconv-doob成立。由Fatou引理可知$\mathbb{E}[X_\infty] \le \liminf_n \mathbb{E}[X_n] \le \mathbb{E}[X_0]$。
:::

## 三个例子

该定理只给出几乎必然收敛，没有更多结论。第一个例子表明，期望未必收敛。

::: proposition prop:mconv-not-l1 (一个在均值上不收敛的鞅)
设$S_n$为从$0$出发的公平随机游走，设$\tau = \min\{n : S_n = 1\}$和$X_n = S_{\tau \wedge n}$。则$\tau < \infty$和$X_n \to 1$几乎必然成立，而$\mathbb{E}[X_n] = 0$对每个$n$成立。因此$X_n$在$L^1$中不收敛。
:::

::: proof
$(X_n)$是鞅（@prop:mart-stopped），且$X_n \le 1$，所以$\mathbb{E}[X_n^+] \le 1$；由@thm:mconv-doob，$X_n$几乎必然收敛到有限极限。$X$的步长在$\tau$之前为$\pm 1$，之后为$0$。取整数值的收敛路径，从某个时刻起保持不变，所以$\tau < \infty$，极限为$X_\tau = 1$。由于$\mathbb{E}[X_n] = \mathbb{E}[X_0] = 0$，$\mathbb{E}\lvert X_n - 1 \rvert \ge 1 - \mathbb{E}[X_n] = 1$。
:::

证明再次给出了$\tau < \infty$，无需计算。均值保持为$0$，因为尚未停止的路径远低于$0$。由反射原理（D1，第三章），对$n = 100$有$\mathbb{P}(\tau > n) = \mathbb{P}(S_n = 0) = 0.0796$，这些路径的均值为$-0.9204 / 0.0796 = -11.56$。Go 函数`StoppedWalk`用种子$5$运行$100\,000$条路径，得到$0.9206$的已停止比例，以及其余路径的均值$-11.51$。@fig:mconv-not-l1展示了这些路径。

::: figure fig:mconv-not-l1 {fig=p3-mconv-not-l1 width=1.0 panels=2}
公平行走于$1$处停止，来自 numpy 的种子为$5$。（a）二十条路径在$n = 400$处停止。多数路径早早就到达$1$，少数则远低于此点。（b）对于$10\,000$次行走，被时间$n$停止的比例（上升曲线）以及$X_n$的平均值（在$0$处保持平坦）。
:::

::: proposition prop:mconv-polya (波利亚坛子模型的极限)
在波利亚坛子模型中，初始有$r$个红球和$b$个蓝球。几乎必然有$M_n \to M_\infty$，且$M_\infty$具有@eq:mconv-mixture的贝塔密度$\beta_{r,b}$。当$r = b = 1$时，极限在$[0, 1]$上均匀分布。
:::

::: proof
$(M_n)$是取值在$[0, 1]$中的鞅，因此由@thm:mconv-doob几乎必然收敛。设$f$在$[0, 1]$上连续。由@eq:mconv-mixture，$\mathbb{E}[f(M_n)] = \int_0^1 g_n(\theta) \, \beta_{r,b}(\theta) \, d\theta$，其中$g_n(\theta) = \mathbb{E}\big[f\big((r + N)/(n + r + b)\big)\big]$，而$N$服从参数为$n$和$\theta$的二项分布。由弱大数定律，$(r + N)/(n + r + b) \to \theta$依概率成立，所以由有界收敛定理得$g_n(\theta) \to f(\theta)$。再次由有界收敛定理得$\mathbb{E}[f(M_n)] \to \int_0^1 f \beta_{r,b}$。另外有$\mathbb{E}[f(M_n)] \to \mathbb{E}[f(M_\infty)]$，因此$M_\infty$服从分布$\beta_{r,b}$。
:::

第三个例子是 P1 的分支过程（@def:branching-process），其后代分布为$(p_k)$，均值为$m \in (0, \infty)$。

::: proposition prop:mconv-branching (分支过程)
设$(Z_n)$为分支过程，后代的均值为$m \in (0, \infty)$，且$\mathcal{F}_n = \sigma(Z_0, \ldots, Z_n)$。

1. $W_n = Z_n / m^n$是非负的鞅，因此$W_n \to W$几乎必然成立。
2. 若$m \le 1$且$p_1 < 1$，则对足够大的$n$，几乎必然有$Z_n = 0$。
:::

::: proof
1. 给定$\mathcal{F}_n$，$Z_{n+1}$是$Z_n$个独立后代数的和，因此$\mathbb{E}[Z_{n+1} \mid \mathcal{F}_n] = m Z_n$，且$W$是一个鞅。应用@prop:mconv-supermartingale。
2. 现在 $\mathbb{E}[Z_{n+1} \mid \mathcal{F}_n] = m Z_n \le Z_n$，所以 $(Z_n)$是一个非负超级鞅，且几乎必然收敛。它的取值是整数，因此从某个时刻起保持不变。固定 $k \ge 1$。由于 $p_1 < 1$，要么 $p_0 > 0$，要么 $p_j > 0$ 对于某个 $j \ge 2$成立。所以 $Z_{n+1} \ne k$在给定 $Z_n = k$的情况下以概率 $c_k > 0$发生，并且由马尔可夫性质得 $\mathbb{P}(Z_N = Z_{N+1} = \cdots = Z_{N+i} = k) \le (1 - c_k)^i$。令 $i \to \infty$，并对 $N$取并集：路径以概率 $0$停留在 $k$。因此该常数为 $0$。
:::

第二部分是@thm:extinction-probability适用于$m \le 1$时的第2部分，无需使用生成函数即可证明。对于$m > 1$，极限$W$衡量了增长情况：$Z_n \approx W m^n$。取P1的后代分布$p_0 = p_1 = \frac14$和$p_2 = \frac12$，其中$m = \frac54$，灭绝概率为$q = \frac12$。后代方差为$\frac{11}{16}$，且$\operatorname{Var}(W_n) = \frac{11}{16} (1 - m^{-n}) / (m(m - 1))$（@exr:mconv-branching-l2）。Go函数`Branching`用种子$6$运行$20\,000$个过程，每个持续$30$代。它求出$W_{30}$的均值$0.9865$和方差$2.2266$，并与$1$和$2.1973$比较，还求出$0.5072$次运行中出现$Z_{30} = 0$的次数，并与$\mathbb{P}(Z_{30} = 0) = 0.49997$比较。@fig:mconv-branching展示了二十次运行的结果。

::: figure fig:mconv-branching {fig=p3-mconv-branching width=1.0}
$W_n = Z_n / m^n$展示了20个分支过程，其中$p_0 = p_1 = \frac14$、$p_2 = \frac12$和$m = \frac54$，随机种子来自 numpy 的$6$。大约一半的过程会灭绝，得到$W = 0$。其余的则稳定在随机的正数水平上。
:::

::: check chk:mconv-doob
1. 公平随机游走$S_n$是否满足@thm:mconv-doob的条件？它是否收敛？
2. 设$X_n = \prod_{k \le n} \xi_k$，其中$\xi_k \ge 0$独立同分布，均值为$1$，且不是常数。证明$X_n$几乎必然收敛，并证明其极限是$0$。
3. 在@prop:mconv-not-l1中，为什么该极限不满足$\mathbb{E}[X_\infty] = \mathbb{E}[X_0]$？
:::
