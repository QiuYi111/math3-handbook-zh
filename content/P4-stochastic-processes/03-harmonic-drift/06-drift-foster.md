---
title: 福斯特准则
---

具有$\rho = 1$的队列和具有$\rho < 1$的队列都是常返的。在第一个队列中，$x$的漂移为$0$，而在第二个队列中，其漂移是一个负的常数。对有限集合的恒定拉力会带来有限的到达时间，从而形成平稳分布。

::: theorem thm:drift-foster (福斯特准则) {lean="none: this library has the bound for the minimal solution, but not the positive recurrence"}
设$F \subseteq S$为有限且非空，设$V : S \to [0, \infty)$和$\varepsilon > 0$，并假设
$$ PV(x) \le V(x) - \varepsilon \quad (x \notin F) , \qquad PV(x) < \infty \quad (x \in F) . $$ {#eq:drift-foster}
然后对每个 $x \in S$ 对应 $\mathbb{E}_x[\tau_F] \le V(x) / \varepsilon$。如果 $P$ 是不可约的，则它是正递归的。
:::

::: proof
思路：@thm:drift-minimal-solution给出到达$F$所需时间的上界；然后我们在链访问$F$——一个有限集——的时刻观察它。

第一步：上界。函数$w = V/\varepsilon$在$F$上满足$w \ge 0$，在$F$外满足$w \ge 1 + Pw$。由@thm:drift-minimal-solution取$c = 1$与$\varphi = 0$，得$w(x) \ge \mathbb{E}_x[\tau_F]$。这一步不使用不可约性。

步骤2：回到$F$。设$\sigma_0 = 0$，设$\sigma_{j+1}$为首次在$\sigma_j$之后到达$F$的时间。对于$x \in F$，在时间$1$处的马尔可夫性质给出
$$ \mathbb{E}_x[\sigma_1] = 1 + \sum_y P(x, y) \, \mathbb{E}_y[\tau_F] \le 1 + \frac{PV(x)}{\varepsilon} \le B , \qquad B = 1 + \frac1\varepsilon \max_F PV < \infty . $$
因此从$F$出发，所有$\sigma_j$几乎必然有限。

第三步：回到一个状态。现在设$P$不可约，并从$F$出发。由强马尔可夫性质，$Y_j = X_{\sigma_j}$是有限集$F$上的马尔可夫链。它不可约：对任意$x, y \in F$，链$X$从$x$到$y$存在正概率路径，而这条路径在$F$中的状态构成一条$Y$路径。固定$a \in F$，并令$\kappa = \inf\{j \ge 1 : Y_j = a\}$。有限不可约链的平均返回时间有限（@thm:stationary-exists-unique），所以$\mathbb{E}_a[\kappa] < \infty$。

回到$a$的时间为$\tau_a^+ = \sigma_\kappa = \sum_{j \ge 0} (\sigma_{j+1} - \sigma_j) \mathbf{1}_{\{\kappa > j\}}$。事件$\{\kappa > j\}$在时刻$\sigma_j$就已确定。由$\sigma_j$处的强马尔可夫性质及第2步，
$$ \mathbb{E}_a[\tau_a^+] = \sum_{j=0}^{\infty} \mathbb{E}_a\big[ \mathbf{1}_{\{\kappa > j\}} \, \mathbb{E}_{Y_j}[\sigma_1] \big] \le B \sum_{j=0}^{\infty} \mathbb{P}_a(\kappa > j) = B \, \mathbb{E}_a[\kappa] < \infty . $$ {#eq:drift-foster-return}
所以$a$是正回返的，且由@thm:cmc-positive-recurrence可知所有状态都是正回返的。
:::

这个定理是**福斯特-李雅普诺夫准则**，@eq:drift-foster是其漂移条件。只有第3步需要不可约性。在$\{0, \ldots, 20\}$上行走并在两端停止的随机游走满足@eq:drift-foster，取$F = \{0, 20\}$和$V(x) = \mathbb{E}_x[\tau_F]$，并且有两个常返类。@exr:drift-reducible处理了这种情况。

## 排队过程

::: corollary cor:drift-queue (队列恰好在不大于一的负载下稳定) {lean="none: the proof needs the positive recurrence part of the Foster criterion, which is not in Lean yet"}
当$\rho < 1$时，队列@eq:drift-queue是正常返的；当$\rho = 1$时是零常返的；当$\rho > 1$时是暂留的。对于$\rho < 1$，
$$ \mathbb{E}_x[\tau_0] = \frac{x}{1 - \rho} \ (x \ge 0) , \qquad m_0 = \frac{1}{1 - \rho} , \qquad \pi(0) = 1 - \rho . $$ {#eq:drift-queue-empty}
:::

::: proof
设$\rho < 1$。由@eq:drift-queue-x，函数$V(x) = x$满足@eq:drift-foster，其中$F = \{0\}$且$\varepsilon = 1 - \rho$，并且$PV(0) = \rho$。因此队列是正常返的，并且$\mathbb{E}_x[\tau_0] \le x/(1 - \rho) < \infty$。在$\mathbb{P}_x$下，有$X_{\tau_0} = 0 = x + \sum_{i \le \tau_0} (A_i - 1)$，因为队列每步最多减少$1$，并且在$\tau_0$之前它不为空。Wald恒等式（@thm:mart-wald）给出$-x = (\rho - 1) \, \mathbb{E}_x[\tau_0]$，即第一个公式。然后由$1$时刻的马尔可夫性质得$m_0 = 1 + \mathbb{E}[A_1]/(1 - \rho) = 1/(1 - \rho)$，再由@eq:cmc-kac得$\pi(0) = 1/m_0$。

设$\rho = 1$。由@ex:drift-recurrent-walks，队列是常返的。如果它是正常返的，那么$m_0 = 1 + \sum_y P(0, y) \, \mathbb{E}_y[\tau_0]$就是有限的。队列离开$0$时，存在$y \ge 1$使得$P(0, y) > 0$，于是$\mathbb{E}_y[\tau_0]$有限。由 Wald 恒等式会得到$-y = 0 \cdot \mathbb{E}_y[\tau_0]$，这是错的。对于$\rho > 1$，由@eq:drift-queue-below，队列是暂留的。
:::

证明只用到$A_1$的均值和不可约性，没有用到泊松律。对于$V(x) = x$，@thm:drift-foster中的界取等号，因为队列不能越过$0$。在@fig:drift-foster中还能看到另一种选择，即$V(x) = x^2$。它需要更大的集合$F$，但能提供更多信息，如 3.7 节所示。

::: figure fig:drift-foster {fig=p4-drift-foster width=1.0 panels=2}
负载为$\rho = 0.8$的队列中两个函数的漂移。（a）对于$V(x) = x$，在每个$x \ge 1$处漂移为$\rho - 1 = -0.2$，$F = \{0\}$着色。（b）对于$V(x) = x^2$，在$x \ge 1$处漂移为$0.84 - 0.4 x$，在着色集合$F = \{0, \ldots, 4\}$之外至多为$-1$。
:::

::: example ex:drift-simulated-empty (排空时间的模拟)
Go 函数`MeanTimeToEmpty`让队列从$x$开始运行，直到为空。当$\rho = 0.5$、从$x = 10$出发时，精确均值为$20$，用种子$1$运行$10^5$次得到$19.994$，标准误差为$0.020$。当$\rho = 0.8$、从$10$出发时，精确均值为$50$，用种子$2$运行$10^5$次得到$50.13$，标准误差为$0.10$。@fig:drift-bound比较了更多取值下的结果。
:::

::: figure fig:drift-bound {fig=p4-drift-bound width=1.0}
从$x$名顾客出发，排空队列的平均时间。线条是精确值$x/(1 - \rho)$，每个点是用 numpy 种子$13$运行的、$2000$次运行的平均值。负载接近 1 时，时间增长很快：从$\rho = 0.8$到$\rho = 0.9$，时间翻倍。
:::

函数$V$在@thm:drift-foster中不一定趋于无穷。在@exr:cmc-dry-counter的链中，该链记录自上次下雨以来连续干燥的天数，每个干燥日之后，下一天为雨天的概率是$a = 269/2148$。令$V(0) = 0$，并对$k \ge 1$令$V(k) = 1/a$。则$PV(k) = (1 - a)/a = V(k) - 1$对$k \ge 1$成立。因此，从每个$k \ge 1$出发，到达下一个雨天的平均时间至多为$1/a \approx 7.985$天，事实上恰好等于$1/a$。

::: pitfall pit:drift-finite-on-f (F 的条件)
设$\mathbb{N}$上的链从$x \ge 1$走到$x - 1$，并从$0$以概率$b_k > 0$跳到$k \ge 1$。函数$V(x) = x$在$F = \{0\}$之外的漂移为$-1$。但如果$\sum_k k b_k = \infty$，则$PV(0) = \infty$，且@eq:drift-foster在$0$处不成立。此时$m_0 = 1 + \sum_k k b_k = \infty$。该链是零常返的，尽管从每个状态到达下一状态的平均时间有限。
:::

## 逆命题

::: proposition prop:drift-foster-converse (始终存在一个漂移函数) {lean="none: the proof rests on recurrence theory for chains, which is not in Lean yet"}
设$P$不可约且正常返，$F \subseteq S$有限且非空。则$V(x) = \mathbb{E}_x[\tau_F]$有限，并且满足@eq:drift-foster，其中$\varepsilon = 1$，在$F$之外取等号。
:::

::: proof
固定$a \in F$和$x \ne a$。从$a$到$x$的一条正概率最短路径不会回到$a$，所以$\delta = \mathbb{P}_a(\tau_x < \tau_a^+) > 0$。经过$\tau_x$之后，链还需要到达$a$的时间。由强马尔可夫性质，$m_a \ge \delta \, \mathbb{E}_x[\tau_a]$，所以$\mathbb{E}_x[\tau_F] \le \mathbb{E}_x[\tau_a] < \infty$。由@eq:drift-system，取$c = 1$和$\varphi = 0$，得到$F$之外的$V = 1 + PV$。对于$x \in F$，首次回到$F$的平均时间为$1 + PV(x)$，而这次返回不晚于回到$x$。所以$PV(x) \le m_x - 1 < \infty$。
:::

因此，不可约链正常返，当且仅当存在某个$V$满足@eq:drift-foster。这个命题对找$V$帮助不大，因为$\mathbb{E}_x[\tau_F]$正是我们不知道的。实际中，我们尝试$x$、$x^2$、$\log x$或$z^x$这类简单函数。

::: check chk:drift-foster
1. 对于$p < \frac12$的反射随机游走，用$V(x) = x$来估计$\mathbb{E}_x[\tau_0]$的上界。
2. 对于哪些$c$，$V(x) = x^2$能证明@prop:drift-birth-death的随机游走是正常返的？
3. 一个队列有$\rho = 0.95$。平均而言，一条由$50$名顾客组成的队伍需要多长时间才能清空？
:::
