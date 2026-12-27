---
title: 链的调和函数
---

本章中，$P$是定义在可数集$S$上的转移矩阵，具有规律$\mathbb{P}_x$和状态@sec:cmc-hitting的首次到达时间$\tau_A$。对于定义在$S$上的函数$f$，记$Pf(x) = \sum_y P(x, y) f(y)$为从$x$出发一步后$f$的期望值。

::: definition def:drift-harmonic (链的调和函数)
设$D \subseteq S$。称函数$f : S \to \mathbb{R}$在$D$上是调和的，如果$\sum_y P(x, y) |f(y)| < \infty$，且对每个$x \in D$都有$Pf(x) = f(x)$。若$D = S$，则$f$是矩阵为$P$的屈**链的调和函数**。
:::

::: lean def:drift-harmonic
:::

对于在$\mathbb{Z}^d$上的简单随机游走，该条件说明$f(x)$是$f$在$x$的$2d$个邻点处取值的平均值。在$\mathbb{R}^d$的一个开集上，调和函数等于其在该集合内每个小球上的平均值，这解释了“调和”的名称。

P3 展示了这类函数沿路径的行为。如果$f$在$S$上有界且调和，则$f(X_n)$是鞅（@prop:mkv-chain-martingale）。如果$f$在$A$外有界且调和，则$f(X_{n \wedge \tau_A})$是鞅。若此外$\tau_A < \infty$几乎必然成立，则$f(x) = \mathbb{E}_x[f(X_{\tau_A})]$（@prop:mkv-harmonic-hitting）。

::: example ex:drift-two-ends (两点之间的随机游走)
一个随机游走在集合$\{0, \ldots, 20\}$上行走，以概率$p$向上、以概率$1 - p$向下，到达$0$和$20$时停止。函数$f(x) = \mathbb{P}_x(\tau_{20} < \tau_0)$在$\{1, \ldots, 19\}$上调和，且$f(0) = 0$，$f(20) = 1$。当$p = \frac12$时，由此得$f(x) = x/20$。当$p = 0.6$时（$r = (1 - p)/p = \frac23$），由P1中的赌徒破产问题可得$f(x) = (1 - r^x)/(1 - r^{20})$。@fig:drift-harmonic同时展示了这两种情形。
:::

::: figure fig:drift-harmonic {fig=p4-drift-harmonic width=1.0}
在@ex:drift-two-ends的随机游走中，从$x$出发先到达$20$再到达$0$的概率。当$p = \frac12$时，每个值是相邻两点的平均值。当$p = 0.6$时，圆点位于从$f(2)$到$f(4)$的虚线弦上自下而上$0.6$的位置，其高度为$f(3)$。
:::

在无限集合上，这些方程常常有多个解，链可能永远到达不了$A$。此时正确的解是最小的那个。

## 最小解

设 $A \subseteq S$。在时间 $\tau_A$ 之前每步的成本为 $c(X_k)$，到达 $A$ 的成本为 $\varphi(X_{\tau_A})$。总成本的期望值是
$$ u(x) = \mathbb{E}_x\Big[ \sum_{k < \tau_A} c(X_k) + \varphi(X_{\tau_A}) \mathbf{1}_{\{\tau_A < \infty\}} \Big] \in [0, \infty] . $$ {#eq:drift-cost}

::: theorem thm:drift-minimal-solution (最小非负解) {lean="none: this library has the minimal solution, but not its value as a mean cost"}
设$A \subseteq S$，并设$c : S \setminus A \to [0, \infty)$和$\varphi : A \to [0, \infty)$。函数$u$（@eq:drift-cost）满足
$$ u = \varphi \ \text{on } A , \qquad u = c + Pu \ \text{on } S \setminus A . $$ {#eq:drift-system}
如果$w : S \to [0, \infty]$在$A$上满足$w \ge \varphi$，并且在$S \setminus A$上满足$w \ge c + Pw$，那么$w \ge u$在$S$上成立。
:::

::: proof
思路：把成本在时刻$n$处截断，然后逐步比较。

对于$x \in A$我们有$\tau_A = 0$和$u(x) = \varphi(x)$。设$x \notin A$。在$\mathbb{P}_x$下，成本为$c(x)$加上从时间$1$开始路径的成本。在时间$1$处，由马尔可夫性质，第二部分的期望值为$\sum_y P(x, y) u(y) = Pu(x)$。这证明了@eq:drift-system。

设$u_n(x)$为时间$n$之前的平均成本，
$$ u_n(x) = \mathbb{E}_x\Big[ \sum_{k < \min(\tau_A, n)} c(X_k) + \varphi(X_{\tau_A}) \mathbf{1}_{\{\tau_A < n\}} \Big] . $$
于是$u_0 = 0$。与上面相同的一步给出$u_{n+1} = \varphi$（在$A$上）和$u_{n+1} = c + Pu_n$（在$A$之外）。现在$w \ge 0 = u_0$。若$w \ge u_n$，则$w \ge \varphi = u_{n+1}$在$A$上，$w \ge c + Pw \ge c + Pu_n = u_{n+1}$在$A$之外。因此由归纳法，对每个$n$都有$w \ge u_n$。当$n \to \infty$时，成本增加到完整的成本，故由单调收敛可得$u_n \uparrow u$，从而$w \ge u$。
:::

所以$u$是系统@eq:drift-system在取值于$[0, \infty]$的所有解中的**最小非负解**。有两种情形反复出现。当$c = 0$且$\varphi = 1$时，函数$u$是击中概率$h(x) = \mathbb{P}_x(\tau_A < \infty)$；当$c = 1$且$\varphi = 0$时，它是平均击中时间$\mathbb{E}_x[\tau_A]$。P1已对系统（@thm:first-step-analysis）的解证明了这两种情形。我们需要的只是定理的最后一句，其中$w$只满足不等式。

::: example ex:drift-walk-minimal (在自然数上的行走)
兰兰走$\mathbb{N}$步，每步向上的概率为$p$，向下的概率为$q = 1 - p$。我们要求$h(x) = \mathbb{P}_x(\tau_0 < \infty)$。该系统满足$h(0) = 1$和$h(x) = p h(x + 1) + q h(x - 1)$，其中$x \ge 1$。当$r = q/p \ne 1$时，它的解对实数$B$为$h(x) = 1 - B + B r^x$。

若$p > \frac12$，则$r < 1$。解非负当且仅当$B \le 1$，而$B = 1$给出最小的解：$h(x) = r^x$（@fig:drift-minimal）。当$p = 0.6$时，从$5$出发的游走到达$0$的概率为$(\frac23)^5 \approx 0.1317$。若$p < \frac12$，则$r > 1$，而解非负仅当$B \ge 0$。最小的解是$h = 1$。当$p = \frac12$时，解为$1 + Bx$，再次有$h = 1$。

该系统不规定游走在$0$处如何走。因此，永远停在$0$的游走与反射游走@eq:cmc-reflected-walk有相同的$h$。当$p = 0.6$时，反射游走返回$0$的概率为$q + p h(1) = 0.4 + 0.6 \cdot \frac23 = 0.8$。
:::

::: figure fig:drift-minimal {fig=p4-drift-minimal width=1.0}
该系统有四个解$1 - B + B(\frac23)^x$，对应到达$0$的概率，用于$p = 0.6$的游走。到达概率是其中满足$B = 1$的那个解，即处处非负的最小解。当$B = 1.3$时，虚线解更小，但会低于$0$。
:::

## 求最小解

链在$\mathbb{N}$上以$1$为步长移动，从每个$x \ge 1$出发，以概率$p_x$向上走，以概率$1 - p_x$向下走，其中$0 < p_x < 1$。我们在状态$N$处截断，求$h_N(x) = \mathbb{P}_x(\tau_0 < \tau_N)$，边界条件为$h_N(0) = 1$和$h_N(N) = 0$。这是有限系统，有唯一解。链几乎必然离开$\{1, \ldots, N - 1\}$，所以对$x \le N$，在$\tau_N$处用强马尔可夫性质可得
$$ h(x) = h_N(x) + \big(1 - h_N(x)\big) h(N) . $$
设$\psi \ge 0$在$\{1, 2, \ldots\}$上满足$\psi(0) \ge 1$和$P\psi \le \psi$。由@thm:drift-minimal-solution得$h(N) \le \psi(N)$。所以
$$ h_N(x) \le h(x) \le h_N(x) + \big(1 - h_N(x)\big) \psi(N) . $$ {#eq:drift-truncation}

::: algorithm alg:drift-hitting (在截断状态空间上的命中概率)
```go file=examples/P4/drift/drift.go region=hitting
// HitZero returns h[x] = P_x(tau_0 < tau_N) for x = 0, ..., N, for a chain on {0, 1, 2, ...} that steps from x >= 1
// up with the probability up(x) and down with the probability 1 - up(x), 0 < up(x) < 1. It solves h[0] = 1, h[N] = 0,
// and h[x] = up(x) h[x+1] + (1 - up(x)) h[x-1] by elimination: h[x] = a[x] h[x+1] + b[x], with a[0] = 0 and b[0] = 1.
// The probability to hit 0 from x lies between h[x] and h[x] + (1 - h[x]) psi(N), for each function psi >= 0 with
// psi(0) >= 1 that satisfies up(x) psi(x+1) + (1 - up(x)) psi(x-1) <= psi(x) at each x >= 1.
func HitZero(up func(x int) float64, N int) []float64 {
    a, b := make([]float64, N+1), make([]float64, N+1)
    b[0] = 1
    for x := 1; x < N; x++ {
        p, q := up(x), 1-up(x)
        a[x] = p / (1 - q*a[x-1])
        b[x] = q * b[x-1] / (1 - q*a[x-1])
    }
    h := make([]float64, N+1)
    for x := N - 1; x >= 0; x-- {
        h[x] = a[x]*h[x+1] + b[x]
    }
    return h
}
```
:::

::: lean alg:drift-hitting
:::

对$p = 0.6$的游走，函数$\psi(x) = 0.8^x$可用，因为$0.6 \cdot 0.8 + 0.4 / 0.8 = 0.98 \le 1$。当$N = 20$时，`HitZero`和@eq:drift-truncation表明$h(5)$介于$0.13142$和$0.14145$之间。当$N = 60$时，两个界之差小于$1.4 \cdot 10^{-6}$。

::: pitfall pit:drift-boundary (截断处的边界值)
假设我们把$h_N(N) = 1$改为$0$。则截断系统对每个$N$都有解$h_N = 1$，即使$N$更大也无法修正。程序会计算到达$0$或$N$的概率。最小解是截断处取$0$时的极限。
:::

::: check chk:drift-harmonic
1. 对于在$\mathbb{Z}^2$上的简单随机游走，$f(x) = x_1 x_2$是调和的吗？$f(x) = x_1^2$是调和的吗？
2. 在@ex:drift-walk-minimal中设$p = 0.75$。求$h(2)$，以及反射随机游走返回$0$的概率。
3. 哪些成本函数$c$和$\varphi$给出状态$y \notin A$在$\tau_A$之前的平均访问次数？
:::
