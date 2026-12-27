---
title: 用漂移证明常返
---

一个在远处取值较小的有界测试函数可以证明瞬态性。现在我们想要一个在远处取值较大的函数，像高度一样，并且平均而言会下降。一步中的平均变化有了一个名称。

::: definition def:drift-drift (函数的漂移)
设$V : S \to [0, \infty)$，并设$x \in S$满足$PV(x) < \infty$。函数$V$在$x$处的**漂移**为
$$ PV(x) - V(x) = \mathbb{E}_x\big[ V(X_1) - V(X_0) \big] . $$ {#eq:drift-def}
:::

::: lean def:drift-drift
:::

函数$V \ge 0$在$D$上是超调和的，当且仅当它的漂移在$D$上至多为$0$。下一个算法根据$P$在某一状态的行，计算任意集合$S$上的链的漂移。

::: algorithm alg:drift-check (一个测试函数的漂移)
```go file=examples/P4/drift/drift.go region=drift
// Move is a transition of a chain on S: the next state and its probability.
type Move[S any] struct {
    To S
    P  float64
}

// Drift returns the drift PV(x) - V(x), the sum of P(x, y) (V(y) - V(x)) over the moves y from x. The function row
// lists the moves from each state.
func Drift[S any](row func(x S) []Move[S], V func(x S) float64, x S) float64 {
    d, v := 0.0, V(x)
    for _, m := range row(x) {
        d += m.P * (V(m.To) - v)
    }
    return d
}
```
:::

::: lean alg:drift-check
:::

如果对每个数$M$，集合$\{x : V(x) \le M\}$都是有限的，我们就说$V$在$S$上趋于无穷。

::: proposition prop:drift-recurrence-criterion (用漂移证明常返) {lean="none: the proof rests on the link between recurrence and superharmonic functions, which is not in Lean yet"}
设$P$不可约。设$V : S \to [0, \infty)$在$S$上趋于无穷，并且在有限集$F$之外的每个状态处，$V$的漂移至多为$0$。则$P$是常返的。
:::

::: proof
思路：瞬态链可以避开$F$，此时$V(X_n)$趋于无穷又趋于有限极限。

我们可以向$F$添加状态，因此设$F \ne \emptyset$。假设$P$是瞬态的。那么从每个初始状态出发，链几乎必然只访问每个状态有限次（@prop:markov-returns-geometric，结合强马尔可夫性质）。先假设对每个$y \in S$都有$\mathbb{P}_y(\tau_F < \infty) = 1$。由时刻$1, 2, \ldots$处的马尔可夫性质，链会无限次访问$F$。由于$F$是有限的，它会以正概率无限次访问某个状态，矛盾。因此存在$y$使得$\mathbb{P}_y(\tau_F = \infty) > 0$。

由@lem:drift-supermartingale可知，序列$V(X_n)$在$\{\tau_F = \infty\}$上几乎必然收敛于一个有限极限。因此它被某个依赖于路径的$M$有界，且路径始终位于有限集合$\{V \le M\}$中。于是它会无限次访问某个状态。该事件的概率为$0$，矛盾。
:::

::: example ex:drift-recurrent-walks (两条无漂移的游走)
1. 对于$\mathbb{Z}$上的简单随机游走，设$V(x) = |x|$。在每个$x \ne 0$处，漂移为$0$，因此该游走是常返的。
2. 对于队列@eq:drift-queue，设$V(x) = x$。漂移为
$$ PV(x) - V(x) = \rho - 1 \ (x \ge 1) , \qquad PV(0) - V(0) = \rho . $$ {#eq:drift-queue-x}
对于$\rho \le 1$，它在$F = \{0\}$之外至多为$0$，因此该队列是常返的。这就解决了$\rho = 1$中@fig:drift-opening的问题：该直线再次变空，概率为$1$。
:::

::: pitfall pit:drift-bounded-v (有界函数不能证明什么)
$V$趋于无穷这一条件不能省略。$p = 0.6$时的反射游走是瞬态的，而$V(x) = (\frac23)^x$的漂移在每个$x \ge 1$处都是$0$。常数函数$V = 1$对任何链的漂移都是$0$。
:::

## 一个向外的小推力

反射游走在$p = \frac12$时是常返的，在$p > \frac12$时是瞬态的。我们来看两者之间的情形：$\mathbb{N}$上的游走，其向外的推力随距离衰减。它从$x$向上走的概率为
$$ p_x = \frac12 + \frac{c}{x} $$ {#eq:drift-near-half}
向下走的概率为$1 - p_x$。这条规则在$x = 0$处没有意义；对于小的$x$，它可能以另一种方式失效。当$c = \frac12$时，它导致$p_1 = 1$，因此游走永远无法从$1$返回$0$，也就不是不可约的。所以我们只要求从某个状态$x_0$起满足@eq:drift-near-half。在插图和 Go 代码中，我们对$x \ge 1$使用$p_x = \min(\frac12 + \frac{c}{x}, \frac34)$。下一个结果不依赖于这一选择。

::: proposition prop:drift-birth-death (推力为 1/x 量级的游走) {lean="none: the proof rests on the drift criteria for recurrence and transience in this chapter, which are not in Lean yet"}
设$c \in \mathbb{R}$和$x_0 > 2|c|$。$\mathbb{N}$上的链从$0$走到$1$，从$x \ge 1$以概率$p_x \in (0, 1)$向上走，以概率$1 - p_x$向下走，其中对所有$x \ge x_0$有$p_x = \frac12 + \frac{c}{x}$。若$c \le \frac14$，则链是常返的；若$c > \frac14$，则链是瞬态的。
:::

::: proof
这条链是不可约的。设$x \ge x_0$和$x \ge 2$，并写出$t = 1/x$。函数$V$在$x$处的漂移是
$$ \tfrac12 \big( V(x + 1) + V(x - 1) - 2 V(x) \big) + c \, t \, \big( V(x + 1) - V(x - 1) \big) . $$ {#eq:drift-near-half-drift}

设$c \le \frac14$。取$V(x) = \log x$作为$x \ge 1$和$V(0) = 0$。该函数趋于无穷。由@eq:drift-near-half-drift和对数的幂级数，它在$x$处的漂移为
$$ \tfrac12 \log(1 - t^2) + ct \log \frac{1 + t}{1 - t} = \sum_{k=1}^{\infty} \Big( \frac{2c}{2k - 1} - \frac{1}{2k} \Big) t^{2k} \le - \sum_{k=1}^{\infty} \frac{k - 1}{2k (2k - 1)} \, t^{2k} \le 0 . $$
第一个不等式用到了$2c \le \frac12$。因此由@prop:drift-recurrence-criterion，该链是常返的。

设$c > \frac14$。取$f(x) = x^{-\alpha}$作为$x \ge 1$和$f(0) = 1$，其中$0 < \alpha < 4c - 1$。由@eq:drift-near-half-drift和二项式级数，
$$ Pf(x) - f(x) = x^{-\alpha} \Big( \frac{\alpha (\alpha + 1)}{2} t^2 - 2 c \alpha \, t^2 + O(t^4) \Big) = \frac{\alpha}{2} \, x^{-\alpha - 2} \big( \alpha + 1 - 4c + O(x^{-2}) \big) . $$
对某个$R$，这对所有$x \ge R$都是负的。取$F = \{0, \ldots, R - 1\}$时，函数$f$有界且降至$0$，因此由@prop:drift-transience-criterion，该链是瞬态的。
:::

临界值是$\frac14$。当$c = \frac14$时，链是常返的，但@fig:drift-birth-death显示了它返回得有多慢。经过$10^4$步后，约有$30\%$的游走仍在外，尽管每条游走最终都会返回，概率为$1$。

::: figure fig:drift-birth-death {fig=p4-drift-birth-death width=1.0}
在$p_x = \min(\frac12 + \frac{c}{x}, \frac34)$下，$20\,000$条游走中到时刻$n$已回到$0$的比例，来自 numpy 种子$12$。对于$c = 0.1$和$c = 0.25$，游走是常返的，曲线缓慢上升到$1$。对于$c = 0.5$，游走是瞬态的，曲线趋于平稳，稳定在返回概率$\frac25$（@ex:drift-half-exact）。
:::

::: example ex:drift-half-exact (c = 1/2 时的返回概率)
设 $c = \frac12$，遵循规则 @fig:drift-birth-death。则 $p_1 = \frac34$ 与 $p_x = \frac{x + 1}{2x}$ 对于 $x \ge 2$ 成立。函数 $w(x) = \frac{2}{5x}$ 对于 $x \ge 1$，在 $w(0) = 1$ 下，满足关于 $h(x) = \mathbb{P}_x(\tau_0 < \infty)$ 的系统。在 $x \ge 2$ 处有 $\frac{x + 1}{2x} \cdot \frac{1}{x + 1} + \frac{x - 1}{2x} \cdot \frac{1}{x - 1} = \frac1x$，在 $1$ 处有 $\frac34 \cdot \frac15 + \frac14 = \frac25$。因此 $h \le w$，且 $h$ 趋于 $0$。差值 $w - h$ 有界，在 $0$ 和 $0$ 外部关于 $0$ 是调和的。由 @prop:mkv-harmonic-hitting，在 $\tau_0 \wedge \tau_n$ 处停止，对每个 $n$，其值至多为 $\max(w(n), h(n))$。所以 $h = w$，且该随机游走以概率 $h(1) = \frac25$ 返回 $0$。
:::

::: check chk:drift-recurrence
1. 求$V(x) = x^2$在@prop:drift-birth-death的行走中于$x \ge x_0$处的漂移量。
2. 对于排队系统中$\rho = 1$，求$x^2$在$x \ge 1$和$0$处的漂移。这有助于证明遍历性吗？
3. 在@prop:drift-recurrence-criterion中，为何$\{V \le M\}$必须是有限的，而不仅仅是$F$？
:::
