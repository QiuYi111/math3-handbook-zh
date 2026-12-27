---
title: 连续时间中的链
---

一个分子在三种形式$1$、$2$和$3$之间切换。处于形式$1$时，它以速率$2$变为形式$2$，以速率$1$变为形式$3$。因此，由@prop:mkv-superposition可知，它等待一个速率$3$的指数时间，然后以概率$\frac23$变为形式$2$，以概率$\frac13$变为形式$3$。其他形式也按同样方式运行，速率取自行中的数值
$$ Q = \begin{pmatrix} -3 & 2 & 1 \\ 1 & -2 & 1 \\ 1 & 2 & -3 \end{pmatrix} . $$ {#eq:mkv-q3}
Go函数`Gillespie`以种子$7$将这条规则运行到时间$10^4$。分子跳了$24\,902$次，在三种形式中分别停留了$0.2513$、$0.5007$和$0.2480$的时间比例，接近$\frac14$、$\frac12$和$\frac14$。

::: definition def:mkv-q-matrix (Q矩阵)
设$S$为可数集。$S$上的**Q矩阵**是一个矩阵$Q = (q(x, y))_{x, y \in S}$，满足：对$x \ne y$，有$q(x, y) \ge 0$；对每个$x$，有$\sum_y q(x, y) = 0$。数$q(x) = -q(x, x) = \sum_{y \ne x} q(x, y)$是离开$x$的速率，它是有限的。
:::

::: definition def:mkv-jump-chain (跳跃链与停留时间)
$Q$的跳跃矩阵的元素为：当$q(x) > 0$时，对$y \ne x$有$\Pi(x, y) = q(x, y) / q(x)$且$\Pi(x, x) = 0$；当$q(x) = 0$时，有$\Pi(x, x) = 1$。具有矩阵$\Pi$的马尔可夫链$(Y_n)$是$Q$的**跳跃链**。设$E_1, E_2, \ldots$服从分布$\operatorname{Exp}(1)$，彼此独立，且与$(Y_n)$独立。在状态$Y_{n-1}$中的**停留时间**为$S_n = E_n / q(Y_{n-1})$，当$q(Y_{n-1}) = 0$时为$S_n = \infty$。
:::

所以，给定$Y_{n-1} = x$时，$S_n$服从分布$\operatorname{Exp}(q(x))$。跳跃时刻为$J_0 = 0$和$J_n = S_1 + \cdots + S_n$。

::: definition def:mkv-continuous-chain (连续时间马尔可夫链)
设$Q$是定义在有限集合$S$上的Q矩阵，且$(Y_n)$和$(S_n)$如@def:mkv-jump-chain所述，满足$Y_0 \sim \mu$。该过程
$$ X_t = Y_n \quad \text{for } J_n \le t < J_{n+1} $$
是**连续时间马尔可夫链**，其Q矩阵为$Q$，初始分布为$\mu$。
:::

由强大数定律，$S_n \ge E_n / \max_x q(x)$且$\sum_n E_n = \infty$，因此$J_n \to \infty$，且$X_t$对所有$t$有定义。在无限集上，跳跃可能在有限时间内累积，这时需要格外小心[@norris1997，第2章]。该构造就是Gillespie的算法[@gillespie1977]。

::: algorithm alg:mkv-gillespie (由Q矩阵构造连续时间中的链)
```go file=examples/P3/markov/markov.go region=gillespie
// Gillespie runs the chain in continuous time with the Q-matrix q from the
// state x0 up to the time T. In the state x it waits an exponential time of
// rate -q[x][x], then jumps to y with probability q[x][y] / (-q[x][x]). The
// result holds the jump times (from 0) and the states entered at them.
func Gillespie(rng *rand.Rand, q [][]float64, x0 int, T float64) (times []float64, states []int) {
    t, x := 0.0, x0
    times, states = []float64{0}, []int{x0}
    for {
        rate := -q[x][x]
        if rate <= 0 {
            return times, states
        }
        t += rng.ExpFloat64() / rate
        if t > T {
            return times, states
        }
        u := rng.Float64() * rate
        y := -1
        for z, r := range q[x] {
            if z == x || r <= 0 {
                continue
            }
            y = z
            u -= r
            if u < 0 {
                break
            }
        }
        x = y
        times = append(times, t)
        states = append(states, x)
    }
}

```
:::

@fig:mkv-q-matrix将@eq:mkv-q3的链以图的形式绘制出来并运行它。

::: figure fig:mkv-q-matrix {fig=p3-mkv-q-matrix width=1.0 panels=2}
Q矩阵为@eq:mkv-q3的链。（a）三个状态，对每个速率$q(x, y) > 0$有一条从$x$到$y$的箭头。（b）从状态$1$到时间$5$的一条路径，由numpy种子$7$生成。停留时间服从指数分布，跳跃遵循跳跃矩阵。
:::

## 矩阵指数

::: theorem thm:mkv-matrix-exponential (转移概率是$e^{tQ}$)
设$(X_t)$为定义在有限集合$S$上的连续时间马尔可夫链，其Q矩阵为$Q$。则
$$ \mathbb{P}_x(X_t = y) = \big(e^{tQ}\big)(x, y) \quad \text{for all } x, y \in S \text{ and } t \ge 0 . $$
所以$P(t) = e^{tQ}$是随机矩阵，且$P(s + t) = P(s) P(t)$。
:::

::: proof
设$p_t(x, y) = \mathbb{P}_x(X_t = y)$。若$q(x) = 0$，则对所有$t$有$X_t = x$，且$Q$的第$x$行是$0$，所以$e^{tQ}$的第$x$行就是$I$的该行。设$q(x) > 0$，并在首次跳跃$J_1 = E_1 / q(x)$处分割。在$\{J_1 > t\}$上，有$X_t = x$和$\mathbb{P}_x(J_1 > t) = e^{-q(x) t}$。在$J_1$之后，过程由$(Y_1, Y_2, \ldots)$和$(E_2, E_3, \ldots)$按同样的规则构造。由$(Y_n)$在时间$1$的马尔可夫性及$E_n$的独立性，给定$Y_1 = z$时，它就是从$z$出发的链，且与$J_1$独立。所以
$$ p_t(x, y) = e^{-q(x) t} \, \mathbf{1}_{\{x = y\}} + \int_0^t q(x) e^{-q(x) s} \sum_{z \ne x} \Pi(x, z) \, p_{t-s}(z, y) \, ds . $$
代入$u = t - s$，使用$q(x) \Pi(x, z) = q(x, z)$，再乘以$e^{q(x) t}$：
$$ e^{q(x) t} p_t(x, y) = \mathbf{1}_{\{x = y\}} + \int_0^t e^{q(x) u} \sum_{z \ne x} q(x, z) \, p_u(z, y) \, du . $$
被积函数有界，所以右边关于$t$连续。因此$p_t$连续，被积函数连续，右边也可导。求导得
$$ \frac{d}{dt} p_t(x, y) = -q(x) p_t(x, y) + \sum_{z \ne x} q(x, z) \, p_t(z, y) = \big(Q P(t)\big)(x, y) . $$
所以$P'(t) = Q P(t)$且$P(0) = I$。于是$\frac{d}{dt}\big(e^{-tQ} P(t)\big) = e^{-tQ}\big(-Q P(t) + Q P(t)\big) = 0$，因此$e^{-tQ} P(t) = I$和$P(t) = e^{tQ}$（A1，第9章）。$P(t)$的各行都是分布，且$e^{(s+t)Q} = e^{sQ} e^{tQ}$。
:::

::: proposition prop:mkv-forward-backward (前向方程与后向方程)
在有限集上，$P(t) = e^{tQ}$满足后向方程$P'(t) = Q P(t)$和前向方程$P'(t) = P(t) Q$，且$P(0) = I$。一个分布$\pi$对所有$t \ge 0$满足$\pi P(t) = \pi$，当且仅当$\pi Q = 0$。
:::

::: proof
级数$e^{tQ} = \sum_n t^n Q^n / n!$可以逐项求导，且$Q$与每一个$Q^n$可交换，因此$P' = QP = PQ$。若$\pi Q = 0$，则$\frac{d}{dt} \pi P(t) = \pi Q P(t) = 0$，所以$\pi P(t) = \pi P(0) = \pi$。若对所有$t$都有$\pi P(t) = \pi$，在$t = 0$处的导数得到$\pi Q = 0$。
:::

后向方程来自第一次跳跃。前向方程来自$t$之前的最后一次跳跃：$\frac{d}{dt} p_t(x, y) = \sum_z p_t(x, z) q(z, y)$，即流入$y$的流量减去流出的流量。柯尔莫哥洛夫于1931年写下了这两个方程[@kolmogorov1931b]。

对于@eq:mkv-q3，$\pi = (\frac14, \frac12, \frac14)$是$\pi Q = 0$的解。设$\Pi_\infty$为三行均等于$\pi$的矩阵。则$Q = 4(\Pi_\infty - I)$，且$\Pi_\infty^2 = \Pi_\infty$，所以
$$ e^{tQ} = e^{-4t} e^{4t \Pi_\infty} = e^{-4t}\big(I + (e^{4t} - 1) \Pi_\infty\big) = \Pi_\infty + e^{-4t}(I - \Pi_\infty) . $$
例如$\mathbb{P}_1(X_t = 1) = \frac14 + \frac34 e^{-4t}$。Go函数`ExpQ`用缩放与平方计算$e^{tQ}$。它的第一行在$t = 0.5$时为$(0.3515, 0.4323, 0.2162)$，在$t = 2$时为$(0.2503, 0.4998, 0.2499)$。函数`TransitionAt`以种子$8$从状态$1$运行$10^5$条链到时间$0.5$，得到比例$0.3511$、$0.4335$和$0.2155$。@fig:mkv-matrix-exponential将第一行与$t$画在一起。

::: figure fig:mkv-matrix-exponential {fig=p3-mkv-matrix-exponential width=0.62}
$e^{tQ}$的第一行对应@eq:mkv-q3，曲线$\mathbb{P}_1(X_t = y)$对应$y = 1, 2, 3$，其中$t \le 1.5$。它们以速率$e^{-4t}$趋近$\frac14$、$\frac12$和$\frac14$。圆点是链从状态$1$出发运行$4000$次所得的比例，由numpy种子$8$生成。
:::

收敛性对每个能从一个状态到达任意另一个状态的有限链成立。设$Q$为这样的Q矩阵，并设$c = \max_x q(x)$。矩阵$Q + cI$没有负元素，且$e^{hQ} = e^{-ch} \sum_n h^n (Q + cI)^n / n!$。所以对每个$h > 0$，$P(h)$的所有元素都为正。由P1，@thm:stationary-exists-unique和@thm:markov-convergence知，具有矩阵$P(h)$的链$X_0, X_h, X_{2h}, \ldots$有唯一的平稳分布$\pi$，且$P(nh) \to \Pi_\infty$，这是各行均等于$\pi$的矩阵。对于$t = nh + s$，其中$0 \le s < h$，有$P(t) - \Pi_\infty = P(s)\big(P(nh) - \Pi_\infty\big)$，因为$P(s) \Pi_\infty = \Pi_\infty$。所以当$t \to \infty$时，$P(t)(x, y) \to \pi(y)$。由于$P(t)$与$P(h)$可交换，$\pi P(t)$是$P(h)$的平稳分布，因此由@prop:mkv-forward-backward得$\pi P(t) = \pi$和$\pi Q = 0$。每个满足$\pi' Q = 0$的分布都有$\pi' P(h) = \pi'$，所以$\pi' = \pi$。

## 生灭链

一个在$S = \{0, 1, 2, \ldots\}$上，或在$\{0, \ldots, N\}$上的**生灭链**，只能移动到相邻状态。它的转移速率是$q(k, k + 1) = \lambda_k$和$q(k, k - 1) = \mu_k$，其中$\mu_0 = 0$，并且在$\{0, \ldots, N\}$上有$\lambda_N = 0$。其余非对角线上的速率均为$0$。在无限的$S$上，我们用$\pi Q = 0$表示方程$\sum_x \pi(x) q(x, y) = 0$，其中每个方程至多含三项。

::: proposition prop:mkv-birth-death-stationary (生灭链的平稳分布)
对每个$k \ge 1$∈$S$，令$\mu_k > 0$。$S$上的概率分布$\pi$满足$\pi Q = 0$，当且仅当
$$ \pi(k) \lambda_k = \pi(k + 1) \mu_{k+1} \quad \text{for each } k \text{ with } k + 1 \in S , $$ {#eq:mkv-detailed-balance}
也就是说，$\pi(k) = \pi(0) \prod_{j=1}^{k} \lambda_{j-1} / \mu_j$。因此，这样的概率分布存在当且仅当$\sum_k \prod_{j=1}^{k} \lambda_{j-1} / \mu_j < \infty$，且此时它是唯一的。
:::

::: proof
$\pi Q = 0$的$0$列是$-\pi(0) \lambda_0 + \pi(1) \mu_1 = 0$，它对$k = 0$成立（见@eq:mkv-detailed-balance）。$k \ge 1$列是
$$ \pi(k - 1) \lambda_{k-1} - \pi(k) (\lambda_k + \mu_k) + \pi(k + 1) \mu_{k+1} = 0 . $$
若@eq:mkv-detailed-balance对$k - 1$成立，则首项与$\pi(k) \mu_k$抵消，剩下的正是@eq:mkv-detailed-balance对$k$。因此由归纳法，$\pi Q = 0$推出@eq:mkv-detailed-balance。反过来，由@eq:mkv-detailed-balance对$k - 1$成立以及$k$，即得$k$列。由此得到乘积公式，而$\pi(0)$由$\sum_k \pi(k) = 1$确定。
:::

方程@eq:mkv-detailed-balance表明，从$k$到$k + 1$的流量等于反向的流量，正如 P1 中@def:reversible-chain的细致平衡那样。

::: check chk:mkv-continuous-time
1. 写出@eq:mkv-q3的跳跃矩阵，并求出每个状态的平均停留时间。
2. 由上式的$e^{tQ} = \Pi_\infty + e^{-4t}(I - \Pi_\infty)$，求$\mathbb{P}_1(X_t = 2)$，并用$t = 0.5$处的值$0.4323$检验。
3. 对于@eq:mkv-q3，证明$\tilde\pi(x) = \pi(x) q(x) / \sum_z \pi(z) q(z)$在跳跃矩阵中是平稳的。有多少比例的跳跃形成$2$？为什么这个比例小于$\frac12$？
:::
