---
title: 时间中的罕见事件
---

来电随机发生在帮助台，平均每分钟约3个。没有人决定来电的时间，每个来电者与其他来电者相互独立。两分钟内会有多少个来电？我们需等待多久才能接到下一个来电？本节将从二项分布建立此类随机时刻的模型，并回到马踢事件的例子。

## 时间片很小的模型

把时间轴划分成许多长度为$1/n$的时间片，其中$n$很大。在每个时间片内，以概率$\lambda / n$发生一个事件（一次来电），各时间片之间相互独立。我们忽略一个时间片内发生两个事件的概率，当$n$很大时它很小。因此，各时间片的事件相当于无限次抛硬币，每次抛正面的概率为$\mathbb{P}(\text{head}) = \lambda / n$，如@thm:cp-coin-tossing所示；数量$\lambda$是单位时间内事件的平均个数。

设$N_n(t)$为前$\lfloor nt \rfloor$个时段内的事件数量，即到时间$t$为止。设$T_n$为首次事件发生的时间：当首次事件发生在第$j$个时段时，为$T_n = j / n$。

::: proposition prop:dl-slots-limit (在槽模型中进行计数和等待)
设$\lambda > 0$，$t > 0$。

1. $N_n(t) \sim \operatorname{Bin}(\lfloor nt \rfloor, \lambda / n)$；并且对每个$k$，当$n \to \infty$时，$\mathbb{P}(N_n(t) = k) \to e^{-\lambda t} (\lambda t)^k / k!$。
2. $n T_n \sim \operatorname{Geom}(\lambda / n)$；并且当$n \to \infty$时，$\mathbb{P}(T_n > t) \to e^{-\lambda t}$。
3. 互不相交的时间区间内的事件次数相互独立。
:::

::: proof
1. 计数是$\lfloor nt \rfloor$次独立试验中正面的次数，每次试验出现正面的概率为$\lambda / n$。由于$nt - 1 < \lfloor nt \rfloor \le nt$，乘积$\lfloor nt \rfloor \cdot \lambda / n$趋于$\lambda t$。现在对$m = \lfloor nt \rfloor$应用@thm:poisson-limit。
2. 第一个事件所在的时间片就是首次出现正面时的试验序号，它服从$\operatorname{Geom}(\lambda / n)$分布。由@eq:dl-geometric-tail，$\mathbb{P}(T_n > t) = \mathbb{P}(n T_n > \lfloor nt \rfloor) = (1 - \lambda / n)^{\lfloor nt \rfloor}$。与@thm:poisson-limit的证明类似，$\lfloor nt \rfloor \log(1 - \lambda / n) \to -\lambda t$，因此它趋于$e^{-\lambda t}$。
3. 时间不相交的区间包含不相交的时间片集合，仅在区间的端点处例外。由不相交的独立试验块定义的事件是相互独立的，由@exr:cp-blocks可知。
:::

::: lean prop:dl-slots-limit
:::

因此，在极限情况下，长度为$t$的区间内的事件次数为$\operatorname{Poisson}(\lambda t)$，互不相交区间内的事件次数相互独立，而等待第一个事件的时间的尾概率为$e^{-\lambda t}$。这个极限称为泊松过程。第6章对等待时间取极限，得到指数分布，它是几何分布的连续对应（@prop:exponential-geometric-limit）。几何分布的无记忆性在极限下仍然成立。

对于服务热线，每分钟平均有$\lambda = 3$个来电。两分钟内的来电次数为$\operatorname{Poisson}(6)$，均值为6。20秒内没有来电的概率为$e^{-3/3} = e^{-1} \approx 0.37$。在每分钟有$n = 10$个时间片的模型中，这个概率为$(1 - 0.3)^{3} \approx 0.343$；若每分钟有$n = 100$个时间片，则为$0.97^{33} \approx 0.366$。

## 马踢致死的例子

回到本章开头博尔特凯维奇的数据[@bortkiewicz1898]。一个军团有成千上万名士兵，每名士兵每年被马踢死的概率都很小。如果士兵之间大致相互独立，那么一个军团一年的死亡人数应接近泊松分布。下表给出了200个军团年的计数。

| 死亡人数 $k$ | 0 | 1 | 2 | 3 | 4 | 总计 |
|---|---|---|---|---|---|---|
| 军团年 | 109 | 65 | 22 | 3 | 1 | 200 |

拟合泊松分布时，我们将其参数设为样本均值，因为 $\mathbb{E}[X] = \lambda$（@thm:poisson-mean-variance）。下面的程序计算一个计数表中的观测次数、样本均值和样本方差。

```go file=examples/P1/horsekick/horsekick.go region=fit
s, s2 := 0.0, 0.0
for k, c := range counts {
    n += c
    s += float64(k * c)      // the total number of events
    s2 += float64(k * k * c) // the sum of the squares
}
mean = s / float64(n)
variance = s2/float64(n) - mean*mean
```

死亡总数是 $65 + 2 \cdot 22 + 3 \cdot 3 + 4 \cdot 1 = 122$，因此均值是 $122 / 200 = 0.61$。平方和是 $65 + 4 \cdot 22 + 9 \cdot 3 + 16 \cdot 1 = 196$，因此样本方差是 $196 / 200 - 0.61^2 = 0.6079$。均值与方差几乎相等，符合泊松分布的要求。

接下来我们计算$\operatorname{Poisson}(0.61)$预测的200个军团年的计数。最后一个单元格把$m - 1$及以上的值都合并在一起，使预测的计数之和为200。

```go file=examples/P1/horsekick/horsekick.go region=expected
rest := float64(n)
for k := 0; k < m-1; k++ {
    e[k] = float64(n) * Poisson(lambda, k) // n times P(X = k)
    rest -= e[k]
}
e[m-1] = rest // n times P(X >= m-1)
```

| 死亡人数 $k$ | 0 | 1 | 2 | 3 | 4 或以上 |
|---|---|---|---|---|---|
| 观测值 | 109 | 65 | 22 | 3 | 1 |
| 预测值 | 108.67 | 66.29 | 20.22 | 4.11 | 0.71 |

各单元格都吻合得很好。统计学课程用各单元格的$(\text{observed} - \text{predicted})^2 / \text{predicted}$之和来衡量这种吻合程度。把3次及以上死亡合并成一个单元格后，每个预测值都在5左右或以上，此时该和约为0.32。模型正确时，这样小的和是正常的。@fig:dl-rare-events展示了同样的比较。

拟合得好并不能证明马踢致死事件是相互独立的。它只说明，数据与由许多独立的小概率事件构成的模型相符，而且均值足以描述这些数据。这正是博尔特凯维奇的书名“小数定律”的含义。

::: pitfall pit:dl-fit-not-proof (拟合得好不等于说明机制)
许多均值为0.61、由许多独立的小概率事件构成的模型都会给出几乎相同的分布规律。因此，泊松拟合无法判断每名士兵的小概率是否相同，也无法判断小概率是否因军团而异（但都很小）。拟合能够排除的是强烈的成群现象：如果存在强烈的成群现象，方差就会超过均值。
:::

::: check chk:dl-rare-events
1. 长文本中的错误以每页0.5个的速率出现，如时间片模型所述。求4页中没有错误的概率，以及这4页中错误的平均个数。
2. 在时间片模型中，说明为什么$[0, 1]$和$[1, 2]$中的计数相互独立，而$[0, 2]$和$[1, 3]$中的计数不相互独立。
3. 使用拟合的规律 $\operatorname{Poisson}(0.61)$ 预测至少有2人死亡的军团年数，并与实际数据进行比较。
:::
