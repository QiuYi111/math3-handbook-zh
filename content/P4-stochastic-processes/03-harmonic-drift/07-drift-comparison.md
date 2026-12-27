---
title: 用漂移求矩
---

正常返说明，当$\rho < 1$时，队列有平稳分布$\pi$。在$\pi$下平均队长是多少？若把常数$\varepsilon$换成函数$g$，这样的漂移条件可以回答这类问题。

::: theorem thm:drift-comparison (比较定理) {lean="none: the proof needs the Cesàro limits from the ergodic theorem for Markov chains, which is not in Lean yet"}
设$P$不可约且正常返，平稳分布为$\pi$。设$V, g, s : S \to [0, \infty)$，其中$s$有界，并假设
$$ PV \le V - g + s \quad \text{on } S . $$ {#eq:drift-comparison}
则$\pi(g) \le \pi(s)$。特别地，如果对某个集合$F \subseteq S$和数$b \ge 0$有$PV \le V - g + b \mathbf{1}_F$，那么$\pi(g) \le b \, \pi(F)$。
:::

::: proof
思路：沿路径对不等式求和，除以时间，再让时间趋于无穷。

我们把$P^k$应用到@eq:drift-comparison上，得到$P^{k+1} V + P^k g \le P^k V + P^k s$。通过归纳法可知这些函数都是有限的。我们对$k < n$求和，并舍去$P^n V \ge 0$：
$$ \sum_{k=0}^{n-1} P^k g(x) \le V(x) + \sum_{k=0}^{n-1} P^k s(x) . $$ {#eq:drift-summed}
固定 $x$ 和一个数 $M$，除以 $n$。由 @thm:cmc-ergodic，有界函数 $g \wedge M$ 和 $s$ 的时间平均值几乎必然地趋近于 $\pi(g \wedge M)$ 和 $\pi(s)$。由控制收敛定理，其在 $\mathbb{P}_x$ 下的平均值也趋于相同结果。因此 $\pi(g \wedge M) \le \pi(s)$，因为 $V(x)/n \to 0$。设 $M \to \infty$。
:::

直接将 @eq:drift-comparison 与 $\pi$ 相加并消去 $\pi(PV) = \pi(V)$ 更简洁。但这仅在 $\pi(V) < \infty$ 成立时才允许。当已知该条件且 @eq:drift-comparison 为等式时，这种简捷方法可得 $\pi(g) = \pi(s)$。

::: example ex:drift-mean-queue (线段的平均长度)
将$\rho < 1$代入@eq:drift-queue，并令$V(x) = x^2$。均值为$\rho$的泊松变量$A$具有$\mathbb{E}[A^2] = \rho + \rho^2$和$\mathbb{E}[(A - 1)^2] = 1 - \rho + \rho^2$。所以
$$ PV(x) - V(x) = -2 (1 - \rho) x + 1 - \rho + \rho^2 \ (x \ge 1) , \qquad PV(0) - V(0) = \rho + \rho^2 . $$ {#eq:drift-queue-square}
这是@eq:drift-comparison与$g(x) = 2(1 - \rho) x$，以及有界函数$s$与$s(0) = \rho + \rho^2$和$s(x) = 1 - \rho + \rho^2$在$x \ge 1$上的情况。由@eq:drift-queue-empty可知，$\pi(0) = 1 - \rho$。所以
$$ \pi(s) = (1 - \rho)(\rho + \rho^2) + \rho (1 - \rho + \rho^2) = \rho (2 - \rho) , \qquad \sum_x x \, \pi(x) \le \frac{\rho (2 - \rho)}{2 (1 - \rho)} . $$ {#eq:drift-mean-queue}
对于$\rho = 0.8$，界限是$2.4$；对于$\rho = 0.9$，是$4.95$；对于$\rho = 0.99$，约为$50$。@exr:drift-general-arrivals表明该界限恰好等于平均值，也适用于其他到达规律。到达过程的方差出现在其中，尽管它在空置时间的平均值中不起作用。
:::

## 几何漂移

对于队列，$V(x) = x$的漂移是常数。对于$V(x) = z^x$与$z > 1$，它是$V$的倍数：对于$x \ge 1$，
$$ PV(x) = \lambda V(x) , \qquad \lambda = \mathbb{E}\big[z^{A - 1}\big] = \frac{e^{\rho (z - 1)}}{z} . $$ {#eq:drift-queue-geometric}
这在$z = 1/\rho$处取得最小值，其中$\lambda = \rho \, e^{1 - \rho}$。由于$e^u > 1 + u$在$u \ne 0$成立，因此有$e^{\rho - 1} > \rho$，进而$\lambda < 1$在$\rho < 1$成立。对于$\rho = 0.8$，其值约为$0.977$。

设$V \ge 1$在集合$F$上满足$PV \le \lambda V$，且满足$0 < \lambda < 1$。则$\lambda^{-(n \wedge \tau_F)} V(X_{n \wedge \tau_F})$是非负超级鞅，由@lem:drift-supermartingale的证明可知。其期望至多为$V(x)$，且$V \ge 1$。设$n \to \infty$，由Fatou引理得：
$$ \mathbb{E}_x\big[\lambda^{-\tau_F}\big] \le V(x) , \qquad \text{so} \quad \mathbb{P}_x(\tau_F \ge n) \le V(x) \lambda^n . $$ {#eq:drift-exponential-moment}
到达$F$所需的时间具有指数尾部。如果漂移具有这种形式，该链也将以几何速率收敛到其平稳分布。

::: proposition prop:drift-geometric (几何漂移，如所述) {lean="none: the geometric ergodic theorem is not in Mathlib"}
设$P$不可约且非周期。设$F$为有限，$V : S \to [1, \infty)$、$0 < \lambda < 1$和$b < \infty$为
$$ PV \le \lambda V + b \mathbf{1}_F \quad \text{on } S . $$ {#eq:drift-geometric}
然后 $P$ 是正复发的，并且存在常数 $C < \infty$ 和 $r < 1$ 使得
$$ \sum_{y \in S} |P^n(x, y) - \pi(y)| \, V(y) \le C \, V(x) \, r^n \quad \text{for all } x \in S , \ n \ge 0 . $$ {#eq:drift-geometric-rate}
:::

第一个结论由@thm:drift-foster及$\varepsilon = 1 - \lambda$得出：在$F$之外，我们有$PV \le V - (1 - \lambda) V \le V - \varepsilon$，因为$V \ge 1$。速率@eq:drift-geometric-rate的一个证明是将两条链耦合在一起，当两者均处于$F$时可能相遇。我们此处不给出证明。Meyn 和 Tweedie 在一般状态空间中证明了此类定理[@meyn2009, 定理15.0.1]。具有$\rho < 1$的队列是非周期的，因为$P(0, 0) = e^{-\rho} > 0$，所以其分布以几何速率收敛到$\pi$。

::: check chk:drift-comparison
1. 将@thm:drift-comparison应用于具有$V(x) = x$和$g = (1 - \rho) \mathbf{1}_{\{x \ge 1\}}$的队列。它对$\pi(0)$说了什么？
2. 对于$\rho = 0.5$，求@eq:drift-mean-queue的界。
3. 对于$\rho = 0.8$和一条有$10$个顾客的队列，使用@eq:drift-exponential-moment来界定前$300$步中队列从未为空的概率。
:::
