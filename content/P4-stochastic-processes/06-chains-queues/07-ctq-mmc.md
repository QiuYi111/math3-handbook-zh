---
title: 多个服务台
---

顾客以速率$\lambda$的泊松过程到达，$c$个服务员并行工作。服务时间相互独立，服从分布$\operatorname{Exp}(\mu)$。顾客排成一队，按到达顺序接受服务。系统中的顾客数量$X_t$构成**M/M/c队列**。对于P3中的单个服务员来说，无记忆性使它成为$\{0, 1, 2, \ldots\}$上的生灭链，其速率如下：
$$ \lambda_k = \lambda \ (k \ge 0), \qquad \mu_k = \mu \min(k, c) \ (k \ge 1) . $$ {#eq:ctq-mmc-rates}
对于$c = \infty$，每个顾客都有一个服务器；对于$\mu_k = k \mu$，所有$k$共享一个服务器。$a = \lambda / \mu$是提供负载，即一个服务时间内平均到达的顾客数。对于$c < \infty$，一个服务器的负载是$\rho = a / c$。

## 平稳分布 {#sec:ctq-mmc-law}

::: proposition prop:ctq-mmc (M/M/c队列的平稳分布) {lean="none: this library has only the algebra of the balance equations, not the recurrence"}
速率为@eq:ctq-mmc-rates的链不会爆炸。

1. 设$c < \infty$。若$\rho < 1$，则该链是正常返的，其平稳分布为
$$ \pi(k) = \pi(0) \frac{a^k}{k!} \ (k \le c), \qquad \pi(k) = \pi(c) \, \rho^{k - c} \ (k \ge c) , $$ {#eq:ctq-mmc-law}
其中$1/\pi(0) = \sum_{k=0}^{c-1} a^k/k! + \frac{a^c}{c! \, (1 - \rho)}$。若$\rho \ge 1$，则该链不是正常返的。
2. 设$c = \infty$。对每个$a > 0$，该链都是正常返的，其平稳分布为$\operatorname{Poisson}(a)$。
:::

::: proof
经过$n$次跳跃后，状态至多为$Y_0 + n$，所以$q(Y_n) \le \lambda + \mu (Y_0 + n)$且$R = \sum_n 1/q(Y_n) = \infty$。由@thm:ctq-explosion知，该链不会爆炸。该链不可约，因此由@thm:ctq-invariant知，它正常返当且仅当存在满足$\pi Q = 0$的分布。由@prop:mkv-birth-death-stationary知，这样的分布满足$\pi(k) = \pi(0) \prod_{j=1}^{k} \lambda / \mu_j$，并且它存在当且仅当这些乘积之和有限。

对$k \le c$，乘积为$a^k / k!$。对$c < \infty$，之后的每个因子都是$\lambda / (c \mu) = \rho$，所以从$k = c$开始的和为$\frac{a^c}{c!} \sum_{i \ge 0} \rho^i$。该和有限当且仅当$\rho < 1$，此时它等于$\frac{a^c}{c! (1 - \rho)}$。对$c = \infty$，所有$a^k/k!$之和为$e^a$，因此$\pi(k) = e^{-a} a^k / k!$。
:::

对于帮助台$a = 2$，$c = 3$且$\rho = \frac23$。所以$1/\pi(0) = 1 + 2 + 2 + \frac{8}{6} \cdot 3 = 9$，以及$\pi = \frac19 (1, 2, 2, \frac43, \frac89, \ldots)$（@fig:ctq-mmc）。对于$c = 1$，该命题给出@thm:mkv-mm1的几何分布。

::: figure fig:ctq-mmc {fig=p4-ctq-mmc width=1.0 panels=3}
M/M/3队列在三种负载下的平稳分布：(a)$\rho = 0.5$，(b)$\rho = \frac23$，帮助台，(c)$\rho = 0.9$。深色柱表示三个服务台都忙碌的状态，以及这些状态的总概率。
:::

## 等待的概率 {#sec:ctq-erlang}

若所有$c$个服务台正在忙碌，则顾客会等待（@fig:ctq-erlang）。

::: proposition prop:ctq-erlang-c (厄朗等待公式) {lean="none: this library has only part 3"}
设$c < \infty$和$\rho = a / c < 1$。设
$$ C(c, a) = \sum_{k \ge c} \pi(k) = \frac{a^c}{c! \, (1 - \rho)} \, \pi(0) . $$ {#eq:ctq-erlang-c}

1. 无论从哪种初始分布出发，遇到所有服务台都忙碌的顾客所占比例几乎必然趋于$C(c, a)$。
2. 如果顾客到达时系统中的顾客数服从$\pi$，则该顾客的等待时间$W$满足：对$s \ge 0$，有$\mathbb{P}(W > s) = C(c, a) \, e^{-(c \mu - \lambda) s}$。因此$\mathbb{E}[W] = C(c, a) / (c \mu - \lambda)$。
3. 设$B_0 = 1$，并对$k \ge 1$设$B_k = a B_{k-1} / (k + a B_{k-1})$。则$C(c, a) = B_c / (1 - \rho (1 - B_c))$。
:::

::: proof
@eq:ctq-erlang-c的两个形式由@eq:ctq-mmc-law保证一致。

（1）遇到所有服务台都忙碌的顾客，正是$k \ge c$的向上跳跃$k \to k + 1$。由@thm:ctq-ergodic知，它们以速率$\lambda \sum_{k \ge c} \pi(k) = \lambda \, C(c, a)$到达，而所有顾客以速率$\lambda$到达。

（2）设顾客遇到$k \ge c$个其他顾客。所有服务台都忙碌时，服务结束的总速率为$c \mu$，相邻两次服务结束之间的时间间隔相互独立，服从$\operatorname{Exp}(c \mu)$。顾客要等到$k - c + 1$次服务结束后才能开始接受服务。因此，$W > s$等价于：速率为$c \mu$的泊松过程在$[0, s]$内至多有$k - c$个点。取$\pi(k) = C(c, a) (1 - \rho) \rho^{k - c}$和$i = k - c$，
$$ \mathbb{P}(W > s) = C(c, a) (1 - \rho) \sum_{i=0}^{\infty} \rho^i \sum_{j=0}^{i} e^{-c \mu s} \frac{(c \mu s)^j}{j!} = C(c, a) \sum_{j=0}^{\infty} e^{-c \mu s} \frac{(\rho c \mu s)^j}{j!} , $$
其中先对$i \ge j$求和。结果为$C(c, a) e^{-c \mu (1 - \rho) s}$，且$c \mu (1 - \rho) = c \mu - \lambda$。对$s$积分可得平均值。

（3）设$G_k = \sum_{j \le k} a^j / j!$和$b_k = (a^k / k!) / G_k$。则$b_0 = 1$，且$1/b_k = 1 + G_{k-1} \, k! / a^k = 1 + k / (a \, b_{k-1})$。这正是$B_k$的递推式，所以$B_k = b_k$。由@prop:ctq-mmc，
$$ \frac{1}{C(c, a)} = 1 + (1 - \rho) \frac{G_{c-1}}{a^c / c!} = 1 + (1 - \rho) \Big( \frac{1}{B_c} - 1 \Big) , $$
结论得证。
:::

在递推中，$B_k$保留在$(0, 1]$中。@eq:ctq-erlang-c的幂和阶乘在几百台服务器上会出现溢出。

::: algorithm alg:ctq-erlang (厄朗公式与客服人数)
```go file=examples/P4/queues/queues.go region=erlang
// ErlangC is the probability of waiting with c agents and the offered load a < c.
func ErlangC(c int, a float64) float64 {
    b := 1.0
    for k := 1; k <= c; k++ {
        b = a * b / (float64(k) + a*b)
    }
    rho := a / float64(c)
    return b / (1 - rho*(1-b))
}

// Agents is the smallest number of agents for which a caller waits with a probability below p.
func Agents(a, p float64) int {
    c := int(a) + 1
    for ErlangC(c, a) >= p {
        c++
    }
    return c
}
```
:::

::: lean alg:ctq-erlang
:::

对于帮助台$B_1 = \frac23$，$B_2 = \frac25$且$B_3 = \frac{4}{19}$，因此$C(3, 2) = \frac{4/19}{9/19} = \frac49$。第6.1节的模拟得到$0.4441$。平均等待时间为$\frac49 / (1 - \frac23) = \frac43$分钟，长时间模拟得到$1.330$。等待超过$5$分钟的概率为$\frac49 e^{-5/3} \approx 0.0839$，模拟结果为$0.0834$。

::: figure fig:ctq-erlang {fig=p4-ctq-erlang width=1.0}
等待概率$C(c, a)$随客服人数$c$的变化，提供负载分别为$a = 2$、$5$和$10$。公式要求$c > a$。带圆圈的标记表示使等待概率低于$0.2$的最少客服人数。
:::

客服人数越多，效率越高。下表列出使$C(c, a) < 0.2$成立的最少客服人数，以及每个客服的负载。

| 提供负载$a$ | $2$ | $5$ | $20$ | $100$ | $500$ |
| --- | --- | --- | --- | --- | --- |
| 客服人数$c$ | $4$ | $8$ | $26$ | $111$ | $525$ |
| 负载 $\rho$ | $0.50$ | $0.63$ | $0.77$ | $0.90$ | $0.95$ |

当$a = 500$时，备用$25$个客服就够了。这接近$\sqrt{a} \approx 22$，即分布$\operatorname{Poisson}(a)$的标准差。

::: check chk:ctq-mmc
1. 由和与递推关系计算 $C(2, 1)$。
2. 帮助台增加了第4个客服。新的负载、等待概率$C(4, 2)$和平均等待时间是多少？
:::
