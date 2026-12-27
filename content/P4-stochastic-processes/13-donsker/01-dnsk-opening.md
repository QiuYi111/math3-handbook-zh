---
title: 从远处看的一条小径
---

两个游戏是公平的，因为每轮的期望收益为$0$。在第一个游戏中，每轮的收益为$+1$或$-1$，每种情况的概率均为$\frac12$。在第二个游戏中，每轮的收益为$E - 1$，其中$E$服从均值为$1$的指数分布。因此，第二游戏中玩家大多数情况下略有亏损，但偶尔会获得大额收益。两个游戏的收益方差均为$1$。

十轮之后，可以从总收益的图中判断是玩了哪一局游戏。在$10^4$轮之后，即使画在同一张纸上，也无法（@fig:dnsk-opening）。这是否对所有收益规律都成立？

::: definition def:dnsk-rescaled-walk (重缩放行走)
设$\xi_1, \xi_2, \ldots$相互独立同分布，具有均值$0$和方差$\sigma^2 \in (0, \infty)$，且设$S_k = \xi_1 + \cdots + \xi_k$、$S_0 = 0$。缩放游走$\widetilde{W}_n$是定义在$[0, 1]$上的连续函数，满足
$$ \widetilde{W}_n\big(\tfrac kn\big) = \frac{S_k}{\sigma \sqrt n} , \qquad k = 0, 1, \ldots, n , $$ {#eq:dnsk-rescaled}
也就是说，在每个区间上是线性的$[\frac{k-1}{n}, \frac kn]$。我们称$\xi_k$为步长，称$S$为路径。
:::

::: lean def:dnsk-rescaled-walk
:::

时间缩小为$n$倍，高度缩小为$\sigma \sqrt n$倍。因此，$\widetilde{W}_n(1)$对每一个$n$的方差为$1$，中心极限定理说明其分布趋于$N(0, 1)$。

::: algorithm alg:dnsk-rescale (重缩放一条路径)
```go file=examples/P4/donsker/donsker.go region=rescale
// Rescale returns the values at the times k/n, k = 0, ..., n, of the rescaled
// walk with the given n steps. Between these times the path is linear.
func Rescale(steps []float64, sigma float64) []float64 {
    w := make([]float64, len(steps)+1)
    scale := sigma * math.Sqrt(float64(len(steps)))
    sum := 0.0
    for k, x := range steps {
        sum += x
        w[k+1] = sum / scale
    }
    return w
}
```
:::

::: lean alg:dnsk-rescale
:::

## 关于路径的两个问题

总收益在时间$\sigma \sqrt n$内达到$n$的可能性有多大？以及路径中$\widetilde{W}_n$在最多十分之一时间内高于$0$的可能性有多大？这两个问题都涉及整个路径。仅在某一时刻应用中心极限定理无法回答它们。下表给出了在种子$1$下进行$\pm 1$步模拟游戏和种子$2$下进行$E - 1$步模拟游戏时，在$20000$中的比例。

| | 达到 $\sigma \sqrt n$: $\pm 1$ | 达到 $\sigma \sqrt n$: $E - 1$ | 高于 $0$ 最多持续 $\frac1{10}$: $\pm 1$ | 高于 $0$ 最多持续 $\frac1{10}$: $E - 1$ |
| --- | --- | --- | --- | --- |
| $n = 10$ | 0.2313 | 0.2341 | 0.2480 | 0.3000 |
| $n = 100$ | 0.3220 | 0.2874 | 0.2199 | 0.2306 |
| $n = 1000$ | 0.3134 | 0.3148 | 0.2070 | 0.2142 |
| 布朗运动 | 0.3173 | 0.3173 | 0.2048 | 0.2048 |

最后一行属于在$[0, 1]$上的布朗运动$B$。它的第一个数来自@cor:ctm-maximum的$\mathbb{P}(\max_{t \le 1} B_t \ge 1)$。第二个数由$\frac1{10}$处的弧线定律得出，依据如下@prop:dnsk-arcsine。对于两个游戏，各行逐渐趋近于它。

P3 对步骤 $\pm 1$中的有限时刻值收敛性进行了证明（@prop:brown-walk-fdd）。它未加证明地指出，对于方差有限的所有步骤，整个路径都收敛（@prop:brown-donsker）。本章对这一命题进行证明并加以使用。该极限与步骤的分布无关，因此我们可以采用最简便的步骤来计算它。

证明定理有两种方法。第一种方法运用法则。它需要路径空间（@sec:dnsk-space），该空间上的紧性条件（@sec:dnsk-tightness），以及中心极限定理（@sec:dnsk-donsker）。然后@sec:dnsk-uses得到最大值的极限分布、超过$0$的时间分布以及最后零点的极限分布。第二种方法是在布朗路径内寻找随机游走（@sec:dnsk-skorokhod）。它也传递几乎必然成立的陈述，例如迭代对数定律（@sec:dnsk-lil）。

::: check chk:dnsk-opening
1. $\widetilde{W}_n$在$[\frac{k-1}{n}, \frac kn]$上的斜率是多少？当$n \to \infty$时，典型斜率的走势如何？
2. 求第一局最早在$n = 4$之前到达$\sqrt n$的精确概率。它与$0.3173$相比如何？
3. 假设这些步长的均值为$m \ne 0$。当$n \to \infty$时，$S_{\lfloor nt \rfloor} / \sqrt n$对$t > 0$有什么作用？
:::
