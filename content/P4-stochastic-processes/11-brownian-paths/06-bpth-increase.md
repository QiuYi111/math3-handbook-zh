---
title: 增点
---

一条路径在任何一个区间上都不上升。它会不会有某个时刻，从较低的值变到较高的值？

::: definition def:bpth-point-of-increase (上升点)
一个时刻$t > 0$是函数$f \colon [0, \infty) \to \mathbb{R}$的**上升点**，如果存在$\varepsilon \in (0, t]$，使得：
$$ f(u) \le f(t) \text{ for } u \in [t - \varepsilon, t] \qquad \text{and} \qquad f(t) \le f(v) \text{ for } v \in [t, t + \varepsilon] . $$
:::

::: lean def:bpth-point-of-increase
:::

一个固定时刻$t > 0$几乎必然不是$B$的上升点，因为在紧接$t$之后会出现低于$B_t$的值。如同@ex:bpth-exceptional中那样，这并不排除随机上升点。上一节也没有排除它们。

::: example ex:bpth-one-point (处处不单调且存在增点)
取 $B$ 中的路径如 @prop:bpth-nowhere-monotone 所示，令 $f(1 + t) = \lvert B_t \rvert$ 对应 $t \ge 0$，$f(1 - t) = - \lvert B_t \rvert$ 对应 $0 \le t \le 1$。函数 $f$ 是连续的，$1$ 是一个增点。但 $f$ 在任何区间上都不是单调的：每个区间都包含一个更小的区间，在该区间上 $B$ 没有零点，而在该区间上 $\lvert B \rvert$ 是 $B$ 或 $-B$。因此，证明必须使用比单调区间不存在更深入的条件。
:::

::: proposition prop:bpth-no-increase (没有增点) {lean="none: the proof by Dvoretzky, Erdős and Kakutani is long and is not in Lean yet"}
几乎必然地，布朗运动的路径没有增加点。
:::

这是Dvoretzky、Erdős和Kakutani的一个定理@dvoretzky1961。本节其余部分给出了一个通过随机游走证明的概要@morters2010，第5.2节。这并非完整的证明。@exr:bpth-dvoretzky1961补充了游走步骤，并给出了一条关于布朗运动的事实。

在一个$n$步的网格中，观察值$S_k = B_{k/n}$。若$S_i \le S_k$对所有$i \le k$成立，且$S_k \le S_j$对所有$j \ge k$成立，则称$k$为$S_0, \ldots, S_n$的一个增点。第一个想法是计算这些增点的平均数量。这个平均值不趋近于$0$。

::: lemma lem:bpth-one-on-average (平均增加一点) {lean="none: the proof needs a combinatorial lemma for exchangeable walks, which is not in Lean yet"}
设 $S_0 = 0$，设 $S_k$ 是 $k$ 个独立的 $N(0, \sigma^2)$ 步的和，$\sigma > 0$。对每一个 $n$，$S_0, \ldots, S_n$ 的点数增加的期望值是 $1$。
:::

::: proof
设$A_k = \{S_i \le S_k \text{ for } i \le k\}$，$C_k = \{S_j \ge S_k \text{ for } j \ge k\}$。它们分别只依赖互不相交的若干步，所以$k$以概率$\mathbb{P}(A_k) \, \mathbb{P}(C_k)$成为一个上升点。各步是对称的，所以$\mathbb{P}(C_k) = \mathbb{P}(S_j \le S_k \text{ for } j \ge k)$。因此，这个乘积就是$S_0, \ldots, S_n$的最大值在$k$处取到的概率。几乎必然地，最大值恰好在一个$k$处取到，因为没有两个值相等。所以这些概率加起来等于$1$。
:::

所以，平均只数一个证明不了什么。第二个想法是，上升点成群出现。假设路径有上升点，并记$k$为第一个。在$k$之后，路径一直位于$S_k$之上。若路径从$k$到$l$一直低于$S_l$，并且在$l$之后一直高于$S_l$，则后面的时刻$l$也是上升点。这一事件的条件概率至少为某个常数乘以$1/(l - k)$。所以，一旦前半段有一个上升点，平均就至少会有$c \log n$个上升点。由于对全部路径的平均为$1$，前半段有上升点的概率至多为$1/(c \log n)$。后半段由时间反演类似可得。所以有$n$步的路径有上升点的概率至多为$C / \log n$。

第三个想法把这一点推广到$B$。路径在网格时刻之间的上升点，不一定对应网格值中的上升点。因此，证明考察$B$每次移动一个很小量$r > 0$时的各个连续时刻。这些值构成一个简单随机游走，而$B$的上升点会给出该游走的上升点。当$r \downarrow 0$时，步数趋于无穷，界$C / \log n$趋于$0$。

@alg:bpth-increase一趟扫描就能找出路径的上升点。它保留没有被任何更早的值排除的时刻，并在后面出现更低值时删掉这样的时刻。所保留时刻上的值从不下降，所以更低的值只会从列表末尾删除时刻。

::: algorithm alg:bpth-increase (路径的上升点) {lean="none: this library has only a part of the correctness of the algorithm"}
```go file=examples/P4/bmpaths/bmpaths.go region=increase
// PointsOfIncrease returns the times k with b[i] <= b[k] for i <= k and
// b[k] <= b[j] for j >= k.
func PointsOfIncrease(b []float64) []int {
    var keep []int
    top := math.Inf(-1)
    for k, x := range b {
        for len(keep) > 0 && b[keep[len(keep)-1]] > x {
            keep = keep[:len(keep)-1]
        }
        if x >= top {
            keep, top = append(keep, k), x
        }
    }
    return keep
}
```
:::

::: example ex:bpth-increase-count (带上升点的路径有多罕见？)
Go 测试对三种长度$n$分别模拟$10\,000$条步长为正态的路径。表格给出至少有一个上升点的路径所占比例、所有路径上升点数的均值，以及有上升点的路径上升点数的均值。

| $n$ | 有上升点的比例 | 平均值，所有路径 | 平均值，有上升点的路径 |
| --- | --- | --- | --- |
| $2^4$ | $0.339$ | $0.989$ | $2.91$ |
| $2^8$ | $0.239$ | $0.988$ | $4.13$ |
| $2^{12}$ | $0.179$ | $0.995$ | $5.56$ |

第三列与@lem:bpth-one-on-average一致。最后一列随$\log n$增长，正如第二个想法所说，而比例则下降。下降很慢：从第一行到最后一行，$\log n$变为三倍，而比例只降到约一半。所以在一个网格上模拟，不能说明$B$没有上升点。
:::

@fig:bpth-increase显示：在粗网格上的一个上升点，在更细的网格上消失了。

::: figure fig:bpth-increase {fig=p4-bpth-increase width=1.0 panels=2}
由 numpy 随机种子$1617$模拟得到的一条路径，定义在$[0, 1]$上。（a）在间距为$2^{-5}$的网格上，标出的时刻$0.5625$是这$33$个值的一个上升点：之前没有更高的值，之后没有更低的值。（b）在间距为$2^{-12}$的网格上，它就不是了。在标出的时刻之前，粗线段所画出的路径在虚线的水平之上；之后在虚线的水平之下。这个更细的网格上完全没有上升点。
:::

::: check chk:bpth-increase
1. $f$的严格局部最小值是上升点吗？对于$f(t) = (t - 1)^3$，$t = 1$是上升点吗？
2. 路径$S_0, \ldots, S_n$的下降点个数的期望是多少？
3. 对$n = 1$，给出该随机游走，并检验@lem:bpth-one-on-average对它是否成立。
:::
