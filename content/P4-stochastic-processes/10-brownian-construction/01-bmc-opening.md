---
title: 更细网格上的路径
---

布朗运动的有限维分布很简单：$B_0 = 0$，且不相交区间上的增量相互独立，分布为$N(0, t - s)$（@prop:brown-increments）。所以网格上的路径每一步用一个正态变量。

::: algorithm alg:bmc-random-walk (格点上的布朗路径) {lean="none: this library has only the covariances, not the joint law"}
$k/n$处的值是$k$个独立步骤之和，每个步骤的分布为$N(0, 1/n)$。所得结果的联合分布恰好与$(B_0, B_{1/n}, \ldots, B_1)$相同。

```go file=examples/P4/brownian/brownian.go region=walk
// WalkPath returns a Brownian path at the times k/n for k = 0, ..., n. The
// steps are independent with the law N(0, 1/n).
func WalkPath(rng *rand.Rand, n int) []float64 {
    b := make([]float64, n+1)
    for k := 1; k <= n; k++ {
        b[k] = b[k-1] + rng.NormFloat64()/math.Sqrt(float64(n))
    }
    return b
}
```
:::

这个程序在格点上没有误差，但它没有说明格点之间的情况。于是我们要问：具有布朗运动有限维分布的过程，其路径连续吗？

@fig:bmc-opening带来了一些希望。相邻两点间的最大步长在$16$步的网格上为$0.723$，在$256$步时为$0.153$，在$65\,536$步时为$0.0179$。跨过时间$2^{-n}$的一步，标准差为$2^{-n/2}$，而$2^n$步中最大的一步要大约$\sqrt n$倍。这两种效应合起来仍然趋于$0$。

有两个事实不容许我们快速作答。第一，路径在不可数多个时刻取值，而网格只看到其中有限多个。第1.6节表明，积 σ-代数在$\mathbb{R}^{[0, \infty)}$上的事件由可数多个时刻的取值决定（@thm:kext-countable-coordinates）。因此，连续路径的集合本身不是事件，第一章的过程甚至无法让我们求它的概率（@prop:kext-continuous-not-measurable）。

第二，有限维分布不能决定这个问题。若$U$在$[0, 1]$上均匀分布，且与布朗运动$B$独立，则$B_t + \mathbf{1}_{\{t = U\}}$与$B$有相同的有限维分布，而它的路径有跳跃。所以最多只能希望：在同一概率空间上存在一个路径连续的过程，它在每个固定时刻以概率$1$等于给定过程。

P3 用勒维中点给出了一个答案（@thm:brown-levy-construction）。这种构造利用了高斯分布的特殊形式。在本章中，我们寻找一个对任意过程都成立的增量条件。@fig:bmc-map展示了这种方法。

::: figure fig:bmc-map {fig=p4-bmc-map width=1.0}
本章的计划。科尔莫戈罗夫-切恩索夫定理是核心。布朗运动在第10.4节中由该定理导出，在第10.6节中则通过维纳级数导出，而无需该定理。
:::

::: check chk:bmc-opening
1. 跨过时间$2^{-16}$的一步，标准差是多少？把它同正文中最大的$65\,536$步比较。
2. 在时刻$k/n$计算路径，再用直线连接。这样连成的路径是布朗运动吗？看看它在一步之内的增量。
3. 为什么事件$\{B_q = 0 \text{ for all rational } q \in [0, 1]\}$属于乘积σ代数，而事件$\{B_t = 0 \text{ for all } t \in [0, 1]\}$不属于？
:::
