---
title: M/M/1 排队模型
---

顾客以每分钟速率$\lambda = 2$的泊松过程到达一个服务台，服务时间相互独立，服从分布$\operatorname{Exp}(\mu)$、$\mu = 3$。顾客排队等待，并按照到达顺序接受服务。函数`MM1`以种子$9$从空队列开始运行该排队系统。

| 运行到 | 平均顾客数$L$ | 平均停留时间$W$ | 每分钟到达数 | 系统中人数为$0, 1, 2, 3, 4$的时间比例 |
| --- | --- | --- | --- | --- |
| $10^3$ | $1.7278$ | $0.8762$ | $1.9720$ | $0.3682$, $0.2225$, $0.1473$, $0.0927$, $0.0626$ |
| $10^6$ | $1.9958$ | $0.9986$ | $1.9986$ | $0.3339$, $0.2222$, $0.1479$, $0.0986$, $0.0658$ |

这些比例趋于$\frac13 (\frac23)^k$，平均顾客数趋于$2$，平均停留时间趋于$1$。两次运行中，到达率与$W$的乘积与$L$之差都在$0.0002$以内。本节解释这三件事。

::: algorithm alg:mkv-mm1 (事件驱动的 M/M/1 排队模型)
```go file=examples/P3/markov/markov.go region=mm1
// MM1 runs an M/M/1 queue that starts empty, with arrivals at rate lambda
// and service at rate mu, up to the time T. It serves the customers in
// order of arrival. It returns the time average of the number in the
// system, the mean time in the system of the customers who leave by T, the
// number of arrivals per unit time, and the fraction of time with k in the
// system for k = 0, ..., 4.
func MM1(rng *rand.Rand, lambda, mu, T float64) (meanQ, meanW, rate float64, frac [5]float64) {
    t := 0.0
    var queue []float64 // arrival times of the customers in the system
    nextA := rng.ExpFloat64() / lambda
    nextD := math.Inf(1)
    area, sumW, left, arrived := 0.0, 0.0, 0, 0
    for {
        next := math.Min(nextA, nextD)
        if next > T {
            next = T
        }
        n := len(queue)
        area += float64(n) * (next - t)
        if n < 5 {
            frac[n] += next - t
        }
        t = next
        if t >= T {
            break
        }
        if nextA <= nextD {
            queue = append(queue, t)
            arrived++
            if len(queue) == 1 {
                nextD = t + rng.ExpFloat64()/mu
            }
            nextA = t + rng.ExpFloat64()/lambda
        } else {
            sumW += t - queue[0]
            left++
            queue = queue[1:]
            if len(queue) > 0 {
                nextD = t + rng.ExpFloat64()/mu
            } else {
                nextD = math.Inf(1)
            }
        }
    }
    for i := range frac {
        frac[i] /= T
    }
    return area / T, sumW / float64(left), float64(arrived) / T, frac
}

```
:::

设$Q_t$为时刻$t$时系统中的顾客数（包括正在服务的那一位）。这就是**M/M/1排队模型**：第一个M表示到达间隔无记忆，第二个M表示服务时间无记忆，$1$是服务器的个数。在状态$k \ge 1$下，下一次到达要等一段服从$\operatorname{Exp}(\lambda)$的时间，正在进行的服务在另一段独立的、服从$\operatorname{Exp}(\mu)$的时间后结束。这由无记忆性（P1，@thm:exponential-memoryless）得出。两者中先发生的那一个，等待时间服从$\operatorname{Exp}(\lambda + \mu)$；它是到达的概率为$\lambda / (\lambda + \mu)$（@prop:mkv-superposition）。因此$(Q_t)$是生灭链，其中$\lambda_k = \lambda$，$\mu_k = \mu$。它的速率不超过$\lambda + \mu$，所以@def:mkv-continuous-chain的构造在无限集合$\{0, 1, 2, \ldots\}$上仍适用。

::: theorem thm:mkv-mm1 (M/M/1 排队模型)
设$\rho = \lambda / \mu$。若$\rho < 1$，则恰有一个分布$\pi$满足$\pi Q = 0$，即几何分布
$$ \pi(k) = (1 - \rho) \rho^k \quad (k \ge 0) , $$
其均值为$\rho / (1 - \rho) = \lambda / (\mu - \lambda)$。若$\rho \ge 1$，则不存在满足$\pi Q = 0$的分布$\pi$。
:::

::: proof
由@prop:mkv-birth-death-stationary，满足$\pi Q = 0$的分布必有$\pi(k) = \pi(0) \rho^k$。当且仅当$\rho < 1$时，和$\sum_k \rho^k$有限，此时$\pi(0) = 1 - \rho$。均值为$\sum_k k (1 - \rho) \rho^k = \rho / (1 - \rho)$。
:::

对于$\lambda = 2$和$\mu = 3$，有$\rho = \frac23$，$\pi(k) = \frac13 (\frac23)^k$，均值为$2$，如表所示。服务器忙的时间比例为$1 - \pi(0) = \rho$。当$\rho > 1$时，队列趋向$\infty$。当$\rho = 1$时，队列会一次又一次回到$0$，但平均返回时间是无穷大。@fig:mkv-queue展示了一条路径和各状态的时间比例。

::: figure fig:mkv-queue {fig=p3-mkv-queue width=1.0 panels=2}
M/M/1 排队模型，$\lambda = 2$，$\mu = 3$，numpy 随机种子$9$。(a) 从空队列出发，系统中人数随时间的变化，直到$t = 100$。(b) 运行到$t = 100\,000$为止，系统中人数为$k$的时间比例，$k \le 8$，圆点表示几何分布$\frac13 (\frac23)^k$。
:::

一个长时间运行的时间比例趋于$\pi$。这是连续时间马尔可夫链的遍历定理，P4在@norris1997第3章中证明了它。系统平均停留时间遵循几乎适用于任何排队系统的规则。

::: proposition prop:mkv-little (利特尔定律)
考虑一个初始为空、顾客按到达顺序离开的队列，就如同单服务器系统。设$a_n$为第$n$位顾客的到达时间，$W_n$为其在系统中的停留时间，$Q_t$为时刻$t$时系统中的顾客数。假设沿某条路径$a_n / n \to 1 / \lambda$且$\frac1n \sum_{i=1}^{n} W_i \to W$，其中$0 < \lambda, W < \infty$。则
$$ L = \lim_{T \to \infty} \frac1T \int_0^T Q_t \, dt \quad \text{exists, and} \quad L = \lambda W . $$
:::

::: proof
顾客$i$在$[a_i, a_i + W_i)$期间处于系统中，所以$Q_t$正好统计了$i$中满足$t$的时刻。设$A(T)$为到$T$为止的到达数，$D(T)$为到$T$为止离开的顾客数。由离开顺序可知，这些人正是前$D(T)$位顾客。对$Q_t$在$[0, T]$上积分，就累加了每位顾客在$T$之前的停留时间，所以
$$ \sum_{i \le D(T)} W_i \le \int_0^T Q_t \, dt \le \sum_{i \le A(T)} W_i . $$
现在$A(T) / T \to \lambda$，因为$a_n / n \to 1 / \lambda$，所以右边除以$T$后趋于$\lambda W$。由于$\frac1n \sum_{i \le n} W_i$收敛，$W_n / n \to 0$，所以离开时刻$a_n + W_n$也满足$(a_n + W_n) / n \to 1 / \lambda$。于是$D(T) / T \to \lambda$也成立，而左边除以$T$后趋于$\lambda W$。
:::

对于参数满足$\rho < 1$的M/M/1排队模型，$L = \rho / (1 - \rho)$，到达率为$\lambda$。P4的遍历理论还表明，系统中停留时间的均值$W$存在。承认这一点，该命题就给出
$$ W = \frac{L}{\lambda} = \frac{1}{\mu - \lambda} . $$
对于$\lambda = 2$和$\mu = 3$，这个值为$1$，而长期观测值为$0.9986$。证明中的不等式对每个$T$都成立，所以$L$与到达率乘以$W$的积只相差$T$时刻仍在系统中的顾客数。这就是表中两者如此接近的原因。

P4更进一步。它研究排队网络，即顾客离开一个服务器后进入另一个服务器；也研究具有一般到达分布和服务分布的排队系统。这些不是马尔可夫链，此时由更新理论取代Q矩阵。

::: check chk:mkv-queue
1. 对于$\lambda = 2$和$\mu = 3$，求在随机时刻观察到至少$3$名顾客的概率。
2. 当$L$和$W$随着$\lambda$增加到$\mu$时会发生什么？求出$L$在$\rho = 0.9$和$\rho = 0.99$中的值。
3. 一家商店里平均有$10$名顾客在内，每小时有$40$名顾客进入。一名顾客平均停留多久？
:::
