---
title: 小定律与 M/G/1 排队论
---

P3 证明了小定律 $L = \lambda W$：对按到达顺序离开的顾客，当到达率 $\lambda$ 和系统中平均停留时间 $W$ 作为极限存在时（@prop:mkv-little），该定律成立。对于反复清空的队列，更新理论证明这两个极限都存在，而且不需要按到达顺序离开。

## 小定律

顾客 $i$ 在时刻 $a_i$ 到达，且 $0 \le a_1 \le a_2 \le \cdots$；他在系统中停留的时间为 $W_i \ge 0$。时刻 $t$ 时系统中的人数为 $Q_t = \#\{i : a_i \le t < a_i + W_i\}$，而 $A(t) = \#\{i : a_i \le t\}$ 统计到达人数。我们假设系统每当变空时就再生：

> 存在一个更新过程 $(S_n)$，满足 $\mu < \infty$，并有正整数 $\nu_n \ge 1$，使得有 $\nu_n$ 名顾客在 $[S_{n-1}, S_n)$ 内到达，且全部在 $S_n$ 之前离开。设 $V_n$ 为这些顾客的停留时间之和 $W_i$。三元组 $(X_n, \nu_n, V_n)$ 独立同分布，且满足 $\mathbb{E}[\nu_1] < \infty$ 和 $\mathbb{E}[V_1] < \infty$。

我们称这样的系统为「具有再生性质的队列」。服务器的数量和服务顺序均无限制。

::: theorem thm:renw-little (小定律) {lean="none: the proof rests on the renewal reward theorem, which is not in Lean yet"}
在具有再生性质的队列中，以下极限几乎必然存在：
$$ \lambda = \lim_{t \to \infty} \frac{A(t)}{t} = \frac{\mathbb{E}[\nu_1]}{\mu} , \qquad W = \lim_{n \to \infty} \frac1n \sum_{i=1}^n W_i = \frac{\mathbb{E}[V_1]}{\mathbb{E}[\nu_1]} , \qquad L = \lim_{t \to \infty} \frac1t \int_0^t Q_s \, ds = \frac{\mathbb{E}[V_1]}{\mu} . $$ {#eq:renw-little}
所以 $L = \lambda W$。这是**小定律**。
:::

::: proof
*速率。* $A(t)$ 介于 $\nu_1 + \cdots + \nu_{N_t}$ 与再多加一个同类的下一项的和之间。除以 $t$ 后，由 @thm:renw-reward，这两个和都有极限 $\mathbb{E}[\nu_1] / \mu$，因为 $\nu_{N_t + 1} / t \to 0$ 成立，正如在 @prop:renw-regenerative 的证明中那样。

*人数。* 第 $n$ 个周期的顾客只在 $[S_{n-1}, S_n)$ 期间处于系统中。所以 $\int_{S_{n-1}}^{S_n} Q_s \, ds$ 是他们的时间之和，等于 $V_n$。由 @prop:renw-regenerative 的证明，极限为 $\mathbb{E}[V_1]/\mu$。

*在系统中的时间。* 改为统计顾客，而不是统计时间。和 $M_k = \nu_1 + \cdots + \nu_k$ 是一个更新过程，其间隔为 $\nu_k$，而 $V_k$ 是它的第 $k$ 个周期的奖励。和 $\sum_{i \le n} W_i$ 介于到 $n$ 时为止已结束的各个周期的奖励之和，与再多一个周期的奖励之和之间。因此由 @thm:renw-reward，沿整数 $n$ 的极限为 $\mathbb{E}[V_1] / \mathbb{E}[\nu_1]$。

前两个极限的乘积等于第三个极限。
:::

@fig:renw-little 展示了证明的思路。到达阶梯与离开阶梯之间的面积可以切成列，得到 $\int Q$；也可以切成行，得到 $\sum W_i$。

::: figure fig:renw-little {fig=p4-renw-little width=1.0}
只有一个服务台的队列中，在两个周期内的到达（上阶梯）与离开（下阶梯）。时刻 $t$ 处阴影的一列高度为 $Q_t$。若顾客按到达顺序离开，则一行的长度为 $W_i$。每个周期的面积为 $V_n$。
:::

## M/G/1 队列

**M/G/1 队列**只有一个服务台。顾客按强度 $\lambda$ 的泊松过程到达，其服务时间 $B_1, B_2, \ldots$ 独立同分布，服从 $(0, \infty)$ 上的任意分布，且与到达过程独立。队列从空开始，按到达顺序服务。M 表示无记忆（memoryless），G 表示一般（general）。负载 $\rho = \lambda \, \mathbb{E}[B_1]$ 是一次服务期间到达的平均人数，我们假设 $\rho < 1$。

对于一般的 $B$ 分布，系统中的人数不是马尔可夫过程，因为正在进行的服务已经持续了多久会有影响。Kendall 只在顾客离开的时刻观察队列 [@kendall1951]。设 $D_n$ 为顾客 $n$ 离开后留在系统中的顾客数。下一个离开的顾客要在这之后接受服务，而这次服务期间有 $J_{n+1}$ 名新顾客到达。所以
$$ D_{n+1} = \max(D_n - 1, 0) + J_{n+1} , \qquad D_0 = 0 . $$ {#eq:renw-departures}
$J_n$ 独立同分布，因为它们统计的是不相交服务时段内的到达人数。在给定 $B = b$ 的条件下，$J$ 服从均值为 $\lambda b$ 的泊松分布。因此 $(D_n)$ 是 $\mathbb{N}$ 上的马尔可夫链，称为*嵌入链*。第3章在泊松 $J$ 的情形下研究过它，即服务时间恒定的情形。这里
$$ \mathbb{E}[J] = \rho , \qquad \mathbb{E}[J(J - 1)] = \lambda^2 \, \mathbb{E}[B^2] . $$ {#eq:renw-arrival-moments}

::: proposition prop:renw-pollaczek-khinchine (Pollaczek-Khinchine 公式) {lean="none: the proof rests on the ergodic theory of Markov chains, which is not in Lean yet"}
设 $\rho < 1$ 和 $\mathbb{E}[B^2] < \infty$。嵌入链是不可约的、非周期的，并且是正常返的。它的平稳分布 $\pi$ 满足 $\pi(0) = 1 - \rho$，其均值为
$$ \sum_{j \ge 0} j \, \pi(j) = \rho + \frac{\lambda^2 \, \mathbb{E}[B^2]}{2 (1 - \rho)} . $$ {#eq:renw-pk}
这个均值也就是系统中平均人数的长期平均值 $L$。
:::

::: proof
*递推。* 由于 $B > 0$，$J$ 的每个取值都有正概率。因此从 $0$ 一步就能到达每个状态，而从 $j \ge 1$ 一步以正概率到达 $j - 1$。该链不可约，而且是非周期的，因为 $P(0, 0) > 0$。对 $V(j) = j$ 和 $j \ge 1$，漂移为 $PV(j) - V(j) = \rho - 1 < 0$，并且 $PV(0) = \rho$。由 Foster 准则（@thm:drift-foster），该链是正常返的。

*平稳分布。* 设 $G(s) = \sum_j \pi(j) s^j$，并设 $K(s) = \mathbb{E}[s^J]$ 对 $0 \le s < 1$ 成立。若 $D$ 服从分布 $\pi$ 且与 $J$ 独立，则 $\max(D - 1, 0) + J$ 服从分布 $\pi$。对 $0 < s < 1$，这写作
$$ G(s) = \Big( \pi(0) + \frac{G(s) - \pi(0)}{s} \Big) K(s) , \qquad \text{so} \qquad G(s) \, \big( K(s) - s \big) = \pi(0) (1 - s) K(s) . $$ {#eq:renw-pk-transform}
设 $u = 1 - s$。由 @eq:renw-arrival-moments，$K(1 - u) = 1 - \rho u + \frac12 \kappa u^2 + o(u^2)$与$\kappa = \lambda^2 \mathbb{E}[B^2]$，当$u \to 0$时，得$K(s) - s = (1 - \rho) u + \frac12 \kappa u^2 + o(u^2)$。将@eq:renw-pk-transform除以$u$，令$u \to 0$：$G(1) = 1$得$1 - \rho = \pi(0)$。接下来，
$$ \frac{1 - G(s)}{u} = \frac{K(s) - s - (1 - \rho) u K(s)}{u \, (K(s) - s)} = \frac{\frac12 \kappa u^2 + \rho (1 - \rho) u^2 + o(u^2)}{(1 - \rho) u^2 + o(u^2)} \to \rho + \frac{\kappa}{2 (1 - \rho)} . $$
左边是$\sum_j \pi(j) (1 + s + \cdots + s^{j-1})$，当$s \to 1$时，它增加到$\sum_j j \, \pi(j)$，由单调收敛性可知，这证明了@eq:renw-pk。

*队列再生。* 设 $S_n$ 是服务台第 $n$ 次变为空闲的时刻。在 $S_n$ 之后的到达构成一个新的泊松过程，与过去独立；以后的服务时间也是新的。所以各周期独立同分布。一个周期中的顾客数 $\nu_1$ 是嵌入链返回 $0$ 的时间，故由 @eq:cmc-kac 得 $\mathbb{E}[\nu_1] = 1/\pi(0) = 1/(1 - \rho)$。一个周期包括均值为 $1/\lambda$ 的空闲时间，以及 $\nu_1$ 次服务。事件 $\{\nu_1 \ge i\}$ 在顾客 $i$ 开始接受服务之前就已确定，所以像 Wald 恒等式那样有 $\mu = \frac1\lambda + \mathbb{E}[B] \, \mathbb{E}[\nu_1] = \frac{1}{\lambda (1 - \rho)}$。因此，在 @eq:renw-little 中的到达速率为 $\mathbb{E}[\nu_1]/\mu = \lambda$。

*两个均值相等。* 顾客 $i$ 离开时留下的顾客，是在时间 $W_i$ 内到达的。这段时间只依赖于到 $a_i$ 为止的到达情况以及服务时间 $B_1, \ldots, B_i$，事件 $\{\nu_1 \ge i\}$ 也是如此。此后的到达与两者都独立。因此 $\mathbb{E}[D_i \mathbf{1}_{\{\nu_1 \ge i\}}] = \lambda \, \mathbb{E}[W_i \mathbf{1}_{\{\nu_1 \ge i\}}]$，对 $i$ 求和得 $\mathbb{E}[\sum_{i=1}^{\nu_1} D_i] = \lambda \, \mathbb{E}[V_1]$。由于 $D_0 = D_{\nu_1} = 0$，由 @eq:cmc-excursion-measure 和 @thm:cmc-invariant-measure，左边等于 $\mathbb{E}[\nu_1] \sum_j j \, \pi(j)$。它是有限的，所以 $\mathbb{E}[V_1] < \infty$ 成立，从而可以用 @thm:renw-little。因此 $\sum_j j \, \pi(j) = \lambda \, \mathbb{E}[V_1] / \mathbb{E}[\nu_1] = \lambda W = L$。
:::

服务分布只通过它的前两阶矩起作用。在相同负载下，不均匀的服务会使队伍更长（@fig:renw-mg1），原因是检查悖论。一位顾客发现服务台忙时，要等待已经开始的那次服务的剩余部分，而这个剩余部分的均值为 $\mathbb{E}[B^2] / (2 \mathbb{E}[B])$。因子 $1/(1 - \rho)$ 来自前面的顾客（@exr:renw-pk-wait）。

::: algorithm alg:renw-mg1 (模拟一个M/G/1队列)
状态是系统中各顾客离开时间的列表。程序把 $L$ 作为一个面积来求，把 $W$ 作为对顾客的平均值来求。

```go file=examples/P4/renewal/renewal.go region=mg1
// MG1 returns the mean number L in the system up to the arrival of customer n, and the mean time W in the system of
// the n customers. The arrivals have the rate lambda.
func MG1(rng *rand.Rand, lambda float64, service Law, n int) (L, W float64) {
    arrival, free, area := 0.0, 0.0, 0.0
    var leave []float64 // the departure times of the customers in the system, in order
    for range n {
        next := arrival + rng.ExpFloat64()/lambda
        area += float64(len(leave)) * (next - arrival)
        for len(leave) > 0 && leave[0] <= next {
            area -= next - leave[0]
            leave = leave[1:]
        }
        arrival = next
        free = max(free, arrival) + service(rng) // the server is free again
        leave = append(leave, free)
        W += free - arrival
    }
    return area / arrival, W / float64(n)
}
```
:::

::: lean alg:renw-mg1
:::

对于均值为1的服务和到达率 $\lambda = 0.8$，从种子4开始运行一百万次，得到

| 服务分布 | $\mathbb{E}[B^2]$ | 由 @eq:renw-pk 得到的 $L$ | 模拟得到的 $L$ | 模拟得到的 $\lambda W$ |
| --- | --- | --- | --- | --- |
| 常数 | $1$ | $2.4$ | $2.404$ | $2.402$ |
| 指数 | $2$ | $4$ | $3.963$ | $3.964$ |
| 形状为$\frac12$的伽马分布 | $3$ | $5.6$ | $5.609$ | $5.609$ |

最后两列来自同一条路径，因此它们彼此之间比与公式更一致。

::: figure fig:renw-mg1 {fig=p4-renw-mg1 width=0.9}
在M/G/1队列中，平均等待数$L$随负载$\rho$的变化情况，三种服务规律具有相同的平均值。表格中的点表示模拟值。
:::

::: check chk:renw-queues
1. 一家医院每天有 40 位病人到达，每位病人平均住院 6 天。平均有多少张病床在使用？
2. 在具有$\rho = 0.5$的M/G/1队列中，比较$L$在服务时间恒定与服从指数分布时的情况。
3. 将小定律应用于服务器本身，而不应用在整个队列上。它说明了服务器处于忙碌状态的时间比例是多少？
:::
