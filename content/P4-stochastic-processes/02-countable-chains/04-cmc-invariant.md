---
title: 不变测度
---

在有限集合上，不可约链具有一个平稳分布。P1 通过游走构造了它：即从$x$出发的一次游走中访问$y$的期望次数，除以平均返回时间（@thm:stationary-exists-unique）。在可数集合上，相同的期望值仍然有意义，但它们的总和$m_x$可能是无穷大。因此，我们不再要求总质量为$1$。

::: definition def:cmc-invariant-measure (马尔可夫链的不变测度)
设$P$为可数集$S$上的转移矩阵。具有矩阵$P$的**链的不变测度**是一个函数$\lambda : S \to [0, \infty)$，不恒等于$0$，且满足
$$ \sum_{x \in S} \lambda(x) \, P(x, y) = \lambda(y) \quad \text{for each } y \in S . $$ {#eq:cmc-invariant}
行形式为$\lambda P = \lambda$。
:::

::: lean def:cmc-invariant-measure
:::

@eq:cmc-invariant中的和各项都在$[0, \infty)$中，因此对每个$\lambda$，它都取$[0, \infty]$中的一个值，而条件要求这个值为$\lambda(y)$。满足$\sum_x \lambda(x) = 1$的不变测度是一个平稳分布（@def:stationary-distribution）。若$\sum_x \lambda(x)$有限，则$\lambda / \sum_x \lambda(x)$是一个平稳分布。若该和为无穷，则$\lambda$的任何倍数都不是分布。对$n$进行归纳可得，对每个$n$，有$\lambda P^n = \lambda$。

固定一个状态$x$，设$\tau_x^+$为其首次返回时间（@def:cmc-return-time）。$x$的游走测度统计从$x$出发的第一次游走中对各个状态的访问次数：
$$ \mu_x(y) = \mathbb{E}_x\Big[\sum_{k=0}^{\tau_x^+ - 1} \mathbf{1}_{\{X_k = y\}}\Big] = \sum_{k=0}^{\infty} \mathbb{P}_x(X_k = y, \ k < \tau_x^+) . $$ {#eq:cmc-excursion-measure}
第二种形式可由非负项求和的托内利定理推出。它有$\mu_x(x) = 1$，因为在时刻$\tau_x^+$之前对$x$的唯一访问发生在时刻$0$。对$y$求和，就统计了时刻$\tau_x^+$之前的所有时刻，所以
$$ \sum_{y \in S} \mu_x(y) = \mathbb{E}_x[\tau_x^+] = m_x . $$ {#eq:cmc-excursion-mass}

::: theorem thm:cmc-invariant-measure (游走测度是不变的) {lean="none: the invariant measure built from excursions needs recurrence theory for chains, which Mathlib does not have"}
设$P$不可约且常返，且设$x \in S$。则$\mu_x$是不变测度，满足$\mu_x(x) = 1$且对每个$y$有$0 < \mu_x(y) < \infty$。每个不变测度$\lambda$都有$0 < \lambda(x) < \infty$和$\lambda = \lambda(x) \, \mu_x$。
:::

::: proof
记$\tau = \tau_x^+$。该链是常返的，所以在$\mathbb{P}_x$下，几乎必然有$\tau < \infty$和$X_\tau = x = X_0$。因此，在时刻$0, \ldots, \tau - 1$和时刻$1, \ldots, \tau$访问$y$的次数相同，于是
$$ \mu_x(y) = \sum_{n=1}^{\infty} \mathbb{P}_x(X_n = y, \ n \le \tau) . $$
事件$\{n \le \tau\} = \{\tau \le n - 1\}^c$属于$\mathcal{F}_{n-1}$。由时刻$n - 1$处的马尔可夫性，
$$ \mathbb{P}_x(X_n = y, \ n \le \tau) = \sum_{z \in S} \mathbb{P}_x(X_{n-1} = z, \ n - 1 < \tau) \, P(z, y) . $$
对$n \ge 1$求和，并交换求和次序，各项非负。由@eq:cmc-excursion-measure得$\mu_x(y) = \sum_z \mu_x(z) P(z, y)$，因此$\mu_x P = \mu_x$。

设 $y \in S$。由不可约性可知存在 $n$ 和 $m$，满足 $P^n(x, y) > 0$ 和 $P^m(y, x) > 0$。则有 $\mu_x(y) = (\mu_x P^n)(y) \ge \mu_x(x) P^n(x, y) > 0$，且 $1 = \mu_x(x) = (\mu_x P^m)(x) \ge \mu_x(y) P^m(y, x)$。因此 $\mu_x(y) \le 1 / P^m(y, x) < \infty$。

设$\lambda$为不变测度，先令$\lambda(x) = 1$。在@eq:cmc-invariant中将和式于$z = x$处分裂，并对每个$\lambda(z)$中的$z \ne x$同样进行分裂。经过$n$这样的步骤后，
$$ \lambda(y) = \sum_{k=1}^{n} \mathbb{P}_x(X_k = y, \ k \le \tau) + \sum_{z_1, \ldots, z_n \ne x} \lambda(z_n) P(z_n, z_{n-1}) \cdots P(z_1, y) \ge \sum_{k=1}^{n} \mathbb{P}_x(X_k = y, \ k \le \tau) , $$
因为第一个求和中第$k$项是$P(x, z_{k-1}) P(z_{k-1}, z_{k-2}) \cdots P(z_1, y)$对$z_1, \ldots, z_{k-1} \ne x$的和。令$n \to \infty$。由证明的第一部分，右边趋于$\mu_x(y)$，所以$\lambda \ge \mu_x$。现在$\nu = \lambda - \mu_x$取值于$[0, \infty)$，满足$\nu P = \nu$，且$\nu(x) = 0$。对每个$z$，选取$m$，使得$P^m(z, x) > 0$。于是$0 = \nu(x) = (\nu P^m)(x) \ge \nu(z) P^m(z, x)$，所以$\nu(z) = 0$。因此$\lambda = \mu_x$。

与$\nu = \lambda$相同的论证表明，$\lambda(x) = 0$迫使$\lambda = 0$，而后者不是不变测度。因此$\lambda(x) > 0$，并且将情形$\lambda(x) = 1$应用于$\lambda / \lambda(x)$可得$\lambda = \lambda(x) \mu_x$。
:::

因此，不可约常返链在相差一个正因子的意义下只有一个不变测度。选择$x$只改变这个因子：$\mu_y = \mu_x / \mu_x(y)$。清单中的估计通过反复进行游程并统计访问次数来估计$\mu_x$。

::: algorithm alg:cmc-excursion-measure (估计游程测度) {lean="none: the proof that the method is correct rests on the fact that the excursions are independent and identically distributed, which is not in Lean yet"}
```go file=examples/P4/chains/chains.go region=excursion-measure
// ExcursionMeasure runs the chain from x until it has come back to x runs times. It returns the mean number of
// visits to each state y in one excursion, counting the time 0 and not the return, and the mean length of an
// excursion, which estimates the mean return time m_x.
func ExcursionMeasure(rng *rand.Rand, step Step, x, runs int) (mu map[int]float64, meanLen float64) {
    mu = map[int]float64{}
    steps := 0
    for r := 0; r < runs; r++ {
        y := x
        for {
            mu[y]++
            y = step(rng, y)
            steps++
            if y == x {
                break
            }
        }
    }
    for y := range mu {
        mu[y] /= float64(runs)
    }
    return mu, float64(steps) / float64(runs)
}
```
:::

::: example ex:cmc-reflected-invariant (反射游走)
对于反射游走@eq:cmc-reflected-walk，令$r = p / (1 - p)$。测度$\lambda(k) = r^k$是不变的。在$y \ge 1$处，式@eq:cmc-invariant中的和为$r^{y-1} p + r^{y+1} (1 - p) = r^y \big((1 - p) + p\big) = r^y$；在$y = 0$处为$(1 - p) + r (1 - p) = 1$。当$p = 0.4$时，游走是常返的，正如@prop:cmc-birth-death所示，因此由@thm:cmc-invariant-measure得$\mu_0(y) = (\frac23)^y$。函数`ExcursionMeasure`以种子$2$和$10^5$次游程给出$\mu_0(1) \approx 0.6706$和$\mu_0(2) \approx 0.4441$，对照值为$0.6667$和$0.4444$。其平均长度$2.9996$接近$m_0 = \sum_y (\frac23)^y = 3$，与@eq:cmc-excursion-mass和@eq:cmc-reflected-m0的预测一致（@fig:cmc-invariant）。
:::

::: figure fig:cmc-invariant {fig=p4-cmc-invariant width=1.0}
反射游走在$p = 0.4$时从$0$出发的一次游程中访问$y$的平均次数：用 numpy 种子$4$进行$20\,000$次游程（条形），对照$\mu_0(y) = (\frac23)^y$（点）。除以$m_0 = 3$后，条形估计平稳分布$\pi(y) = \frac13 (\frac23)^y$。
:::

一个暂态链也可能具有不变测度，但这些测度不必成比例。

::: proposition prop:cmc-transient-invariant (暂态游走的不变测度)
设$0 < p < 1$，其中$p \ne \frac12$，并令$q = 1 - p$。在$\mathbb{Z}$上的游走，若$P(x, x + 1) = p$和$P(x, x - 1) = q$，则是暂态的。$\lambda_1(x) = 1$和$\lambda_2(x) = (p/q)^x$都是不变测度，且互不成倍数。
:::

::: proof
写$X_n = X_0 + \xi_1 + \cdots + \xi_n$，其中步长$\xi_k = \pm 1$独立同分布，均值为$p - q \ne 0$。由强大数定律（@thm:slaw-kolmogorov），几乎必然有$X_n / n \to p - q$。因此$\lvert X_n \rvert \to \infty$，游走只访问$0$有限次。由@prop:markov-returns-geometric，状态$0$是暂态的，每个状态也都是暂态的。在$y$处，式@eq:cmc-invariant中的和为$\lambda(y - 1) p + \lambda(y + 1) q$。对$\lambda_1$它为$p + q = 1$。对$\lambda_2$它为$(p/q)^{y} (q + p) = (p/q)^y$。比值$\lambda_2 / \lambda_1$不是常数，因为$p \ne q$。
:::

::: lean prop:cmc-transient-invariant
:::

当$p = \frac12$时，两个测度一致，且游走是常返的（@thm:polya-recurrence）。由@thm:cmc-invariant-measure，此时计数测度是它在相差一个因子意义下唯一的不变测度，且对每个$y$有$\mu_0(y) = 1$。简单随机游走从$0$出发的一次游程，平均访问每个状态$y$一次，无论$y$有多远。

::: check chk:cmc-invariant
1. 求雨链@eq:cmc-rain-chain的所有不变测度。
2. 证明$\mathbb{Z}$上$p = \frac12$的游走没有平稳分布。
3. 一条链在$\mathbb{N}$上，以概率$1$从每个$k$移动到$k + 1$。证明它没有不变测度。
:::
