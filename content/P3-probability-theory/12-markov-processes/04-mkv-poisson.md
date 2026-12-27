---
title: 泊松过程
---

顾客随机到达柜台，平均每分钟3人。把相邻顾客的时间间隔建模为独立指数时间，均值为$\frac13$（P1，@def:exponential-law），并统计到时刻$t$为止的到达次数$N_t$。Go 函数`CountStats`在$[0, 2]$上、以种子$3$运行$10^5$次。计数$N_1$的均值为$3.0089$，方差为$2.9966$，两分钟内计数的协方差为$-0.0068$。$N_1 = 0, \ldots, 5$的频率为
$$ 0.0488, \ 0.1487, \ 0.2237, \ 0.2240, \ 0.1679, \ 0.1019 , $$
与泊松概率$e^{-3} 3^k / k!$对比，它们分别为$0.0498$、$0.1494$、$0.2240$、$0.2240$、$0.1680$和$0.1008$。因此计数看起来服从泊松分布，均值和方差为$3$，两分钟看起来相互独立。

::: definition def:mkv-poisson-process (泊松过程)
设$\lambda > 0$。速率为$\lambda$的**泊松过程**是一族取值于$\{0, 1, 2, \ldots\}$的随机变量$(N_t)_{t \ge 0}$，满足

1. $N_0 = 0$，且每条路径$t \mapsto N_t$递增、右连续，并且只通过大小为$1$的跳跃上升；
2. 对$0 \le t_0 < t_1 < \cdots < t_k$，增量$N_{t_1} - N_{t_0}, \ldots, N_{t_k} - N_{t_{k-1}}$相互独立；
3. 对$s < t$，$N_t - N_s \sim \operatorname{Poisson}(\lambda (t - s))$。
:::

有限维分布由第2和第3部分确定，因此所有速率为$\lambda$的泊松过程在路径上的分布相同。这就是计数过程的构造。设$G_1, G_2, \ldots$相互独立，服从分布$\operatorname{Exp}(\lambda)$，设$T_n = G_1 + \cdots + G_n$为到达时间，满足$T_0 = 0$，且
$$ N_t = \#\{n \ge 1 : T_n \le t\} . $$ {#eq:mkv-gaps}
由强大数定律$T_n / n \to 1 / \lambda$，几乎必然有$T_n \to \infty$，并且对每个$t$，$N_t$都是有限的。第一部分在此事件上成立。

::: theorem thm:mkv-poisson-increments (计数服从泊松分布)
过程@eq:mkv-gaps是速率为$\lambda$的泊松过程。此外，对每个$t \ge 0$，平移后的过程$N_{t+u} - N_t$，$u \ge 0$，是速率为$\lambda$的泊松过程，且与$\mathcal{F}_t = \sigma(N_s : s \le t)$独立。
:::

::: proof
向量$(G_1, \ldots, G_{n+1})$在$(0, \infty)^{n+1}$上有密度$\lambda^{n+1} e^{-\lambda (g_1 + \cdots + g_{n+1})}$。到$(T_1, \ldots, T_{n+1})$的线性映射的行列式为$1$，因此$(T_1, \ldots, T_{n+1})$在$\{0 < t_1 < \cdots < t_{n+1}\}$上有密度$\lambda^{n+1} e^{-\lambda t_{n+1}}$。固定$t > 0$。在事件$\{N_t = n\}$上，即$\{T_n \le t < T_{n+1}\}$，记$T_{n+1} = t + R$。则向量$(T_1, \ldots, T_n, R, G_{n+2}, G_{n+3}, \ldots, G_{n+m})$具有密度
$$ \lambda^n e^{-\lambda t} \, \mathbf{1}_{\{0 < t_1 < \cdots < t_n < t\}} \cdot \lambda e^{-\lambda r} \cdot \prod_{j=2}^{m} \lambda e^{-\lambda g_{n+j}} $$ {#eq:mkv-poisson-density}
其中$r > 0$且$g_{n+j} > 0$。先对$r$和$g_{n+j}$积分：每个因子$\lambda e^{-\lambda r}$和$\lambda e^{-\lambda g_{n+j}}$积分都得到$1$。这样剩下单纯形$\{0 < t_1 < \cdots < t_n < t\}$上的密度$\lambda^n e^{-\lambda t}$。再对单纯形积分，其体积为$t^n / n!$。由此得到$\mathbb{P}(N_t = n) = \lambda^n e^{-\lambda t} \cdot t^n / n!$。所以$N_t \sim \operatorname{Poisson}(\lambda t)$。

密度@eq:mkv-poisson-density是乘积。所以给定$N_t = n$时，时间$R, G_{n+2}, G_{n+3}, \ldots$相互独立，服从分布$\operatorname{Exp}(\lambda)$，且与$(T_1, \ldots, T_n)$独立。平移后的过程具有到达时间$R$、$R + G_{n+2}$，依此类推。因此，它由@eq:mkv-gaps构建，基于新的独立指数间隔，且与$N_t$和$(T_1, \ldots, T_{N_t})$独立。这些变量决定了每个$s \le t$的$N_s$，并生成了$\mathcal{F}_t$。这证明了第二项结论。@def:mkv-poisson-process的第3部分成立，因为$N_t - N_s$是平移后在时间$t - s$上的计数过程，平移量为$s$。对于第2部分，将第二项结论应用于$t_{k-1}$：最后的增量与前面的增量相互独立，而前面的增量对$\mathcal{F}_{t_{k-1}}$可测。对$k$进行归纳完成证明。
:::

证明给出的信息比计数更多。在$\{N_t = n\}$上，消去$R$后，$(T_1, \ldots, T_n)$在单纯形上的密度为$\lambda^n e^{-\lambda t}$，是常数。除以$\mathbb{P}(N_t = n)$。

::: proposition prop:mkv-order-statistics (给定计数时的到达)
给定$N_t = n$，到达时间$(T_1, \ldots, T_n)$在$\{0 < t_1 < \cdots < t_n < t\}$上有密度$n! / t^n$。这正是$[0, t]$上$n$个独立均匀点按从小到大排列的分布。
:::

$n$个独立均匀点的次序在$n!$种排列中均匀分布，排序后的向量在单纯形上有密度$n! / t^n$。所以，在$[0, t]$上构造该过程的另一种方法是：先抽$N_t \sim \operatorname{Poisson}(\lambda t)$，再抽$N_t$个均匀点并排序。Go代码用两种方法构造该过程。

::: algorithm alg:mkv-poisson (用间隔和次序统计量构造泊松过程)
```go file=examples/P3/markov/markov.go region=poisson
// PoissonByGaps returns the arrival times in [0, T] of a Poisson process of
// rate lambda, built from independent exponential gaps.
func PoissonByGaps(rng *rand.Rand, lambda, T float64) []float64 {
    var t []float64
    s := rng.ExpFloat64() / lambda
    for s <= T {
        t = append(t, s)
        s += rng.ExpFloat64() / lambda
    }
    return t
}

// PoissonByOrder returns the arrival times in [0, T] of a Poisson process of
// rate lambda: first the number N of arrivals, with the Poisson law of mean
// lambda T, then N uniform points of [0, T] in increasing order.
func PoissonByOrder(rng *rand.Rand, lambda, T float64) []float64 {
    n := PoissonSample(rng, lambda*T)
    t := make([]float64, n)
    for i := range t {
        t[i] = T * rng.Float64()
    }
    sort.Float64s(t)
    return t
}

// PoissonSample draws from the Poisson law of mean m by inversion of its
// distribution function.
func PoissonSample(rng *rand.Rand, m float64) int {
    u := rng.Float64()
    k, p := 0, math.Exp(-m)
    cdf := p
    for u > cdf && p > 0 {
        k++
        p *= m / float64(k)
        cdf += p
    }
    return k
}

```
:::

取种子$4$时，第二种方法给出开头部分计数的均值$3.0026$、方差$3.0100$和协方差$0.0123$，所得频率与泊松分布的差在$0.003$以内。@fig:mkv-poisson展示过程的路径和$N_{10}$的分布，@fig:mkv-order-statistics检验@prop:mkv-order-statistics。

::: figure fig:mkv-poisson {fig=p3-mkv-poisson width=1.0 panels=2}
速率为$1$的泊松过程，由指数间隔生成，使用numpy种子$3$。(a) $N_t$在$[0, 20]$上的三条路径，直线$t$画成虚线。(b) $N_{10}$在$10\,000$次运行中的频率，$\operatorname{Poisson}(10)$的概率用圆点标出。
:::

::: figure fig:mkv-order-statistics {fig=p3-mkv-order-statistics width=1.0 panels=2}
在$[0, 1]$上速率为$10$的过程，使用numpy种子$14$，只保留满足$N_1 = 10$的运行。约$0.127$的运行被保留，而理论值为$\mathbb{P}(N_1 = 10) = 0.125$。(a) 八个保留运行的到达。(b) $10\,000$个保留运行的到达合并在一起，均匀密度画成虚线。与均匀分布的柯尔莫哥洛夫距离为$0.0036$。
:::

小数定律给出另一个途径得到同一过程。把$[0, t]$分成$m$段，每段长为$t / m$；在每段中，以概率$\lambda t / m$独立地放一个到达点。$[0, t]$中的计数为$\operatorname{Bin}(m, \lambda t / m)$，当$m \to \infty$时趋于$\operatorname{Poisson}(\lambda t)$（P1，@thm:poisson-limit）。不相交区间中的计数使用不相交的段，因此相互独立。在这个意义下，泊松过程是大量稀有且独立的到达机会的极限。

::: check chk:mkv-poisson
1. 用@eq:mkv-gaps和$N_t \sim \operatorname{Poisson}(\lambda t)$分别求$\mathbb{P}(T_1 > t)$。两者一致吗？
2. 对$s < t$，求$\mathbb{E}[N_t N_s]$。提示：$N_t = N_s + (N_t - N_s)$。
3. 给定$N_1 = 1$，$T_1$的分布是什么？给定$N_1 = 2$，$\mathbb{E}[T_1]$是多少？
:::
