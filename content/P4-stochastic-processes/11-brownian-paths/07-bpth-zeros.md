---
title: 零点集
---

::: definition def:bpth-zero-set (零点集)
**布朗运动的零集**是随机集合 $\mathcal{Z} = \{t \ge 0 : B_t = 0\}$。
:::

::: lean def:bpth-zero-set
:::

由@cor:bpth-zeros-near-zero可知，几乎必然地，点$0 \in \mathcal{Z}$是其他零点的极限。因此，零点无法按递增顺序列出。

::: proposition prop:bpth-zero-set (零点集是闭的、无界的，且测度为零。)
几乎必然地，$\mathcal{Z}$是闭合且无界的，其勒贝格测度为$0$。
:::

::: proof
路径是连续的，所以$\mathcal{Z}$是闭合的。由@thm:bpth-lil可知，几乎必然地，$B$在任意大的时间点上取正值和负值。在这样的两个时间点之间存在一个零点，因此$\mathcal{Z}$是无界的。

对于测度，设$B^n_t = B_{\lfloor nt \rfloor / n}$。映射$(t, \omega) \mapsto B^n_t(\omega)$在每个区间$[\frac kn, \frac{k+1}{n})$上关于$t$为常数，因此它在$[0, \infty) \times \Omega$上可测。每条路径都是连续的，所以对所有$t$和$\omega$都有$B^n_t(\omega) \to B_t(\omega)$，从而$(t, \omega) \mapsto B_t(\omega)$是可测的。于是集合$\{(t, \omega) : B_t(\omega) = 0\}$是可测的。由Tonelli定理（@thm:fub-tonelli），勒贝格测度$\lambda(\mathcal{Z})$是一个随机变量，并且
$$ \mathbb{E}[\lambda(\mathcal{Z})] = \int_0^\infty \mathbb{P}(B_t = 0) \, dt = 0 , $$
这是因为对$t > 0$而言，$B_t \sim N(0, t)$没有原子。一个几乎必然不小于$0$的变量，如果其均值为$0$，那么它几乎必然等于$0$。
:::

::: lean prop:bpth-zero-set
:::

可见，$\mathcal{Z}$ 从一个角度看很大，从另一个角度看又很小。它几乎必然不包含任何长度为正的区间，而每个固定时刻 $t > 0$ 也几乎必然不在其中。第 12 章将用强马尔可夫性质证明，几乎必然没有孤立零点。单靠 @cor:bpth-zeros-near-zero 推不出这一点，因为它讨论的是固定时刻 $0$，而其余零点出现的时刻是随机的。

程序只能通过两个网格时刻之间是否变号来发现零点。

::: algorithm alg:bpth-zeros (二进网格上的变号)
```go file=examples/P4/bmpaths/bmpaths.go region=zeros
// SignChanges takes a path at the times k/2^n and returns, for each
// j = 0, ..., n, the number of intervals [k h, (k+1) h] with h = 2^-j and
// k >= 1 whose two end values have different signs.
func SignChanges(b []float64) []int {
    var out []int
    for w := len(b) - 1; w >= 1; w /= 2 {
        count := 0
        for k := w; k+w < len(b); k += w {
            if (b[k] > 0) != (b[k+w] > 0) {
                count++
            }
        }
        out = append(out, count)
    }
    return out
}
```
:::

::: lean alg:bpth-zeros
:::

::: example ex:bpth-sign-changes (有多少个区间改变符号？)
设$0 < s < t$。数对$(B_s / \sqrt s, B_t / \sqrt t)$服从高斯分布，其方差均为$1$，协方差为$\sqrt{s/t}$。因此它与$(X, X \cos \alpha + Y \sin \alpha)$同分布，其中$X, Y \sim N(0, 1)$，是两个独立的随机变量，且$\alpha \in (0, \frac\pi2)$、$\cos \alpha = \sqrt{s/t}$。方向$(X, Y)$是均匀的；在角度为$\alpha$的两个扇形内，这两个变量异号。因此
$$ \mathbb{P}(B_s B_t < 0) = \frac{\alpha}{\pi} = \frac1\pi \arctan \sqrt{\frac{t - s}{s}} . $$
对于$s = kh$和$t = (k + 1)h$，这个值为$\frac1\pi \arctan \frac{1}{\sqrt k}$，对每个$h$都是如此。在$[0, 1]$上步长为$n$的网格中，除第一个区间外，发生变号的区间数的期望为
$$ \frac1\pi \sum_{k=1}^{n-1} \arctan \frac{1}{\sqrt k} \sim \frac{2}{\pi} \sqrt n . $$
对于$n = 2^{12}$，该和为$40.06$，而$\frac2\pi \sqrt n = 40.74$。Go 测试在$4000$条路径上得到均值$40.30$。Go 种子$4$对应的路径在$n = 2^4, 2^8, 2^{12}, 2^{16}$和$2^{20}$时的变号次数分别为$3$、$12$、$50$、$138$和$596$。发生变号的区间所占比例从$0.19$降到$0.0006$。
:::

这个计数按$\sqrt n$的量级增长，而每个区间的长度为$\frac1n$。因此平均而言，发生变号的区间总长度约为$\frac2\pi n^{-1/2}$，它趋于$0$。@fig:bpth-zeros展示了一条路径的情况。这些区间成簇出现，簇与簇之间间隔很长，因为每个零点附近还有更多零点。

::: figure fig:bpth-zeros {fig=p4-bpth-zeros width=1.0}
一条在$[0, 1]$上取$2^{20}$步的模拟路径，使用 numpy 种子$4$；其下方是步长分别为$2^{-4}$、$2^{-8}$、$2^{-12}$、$2^{-16}$的网格上发生变号的区间。这样的区间分别有$4$、$18$、$84$和$334$个。在最下面两行中，标记比区间更宽，靠近的标记会合并。网格越细，显示的簇越多，每簇内的细节也越多。
:::

::: check chk:bpth-zeros
1. 几乎必然地，$\{t \ge 0 : B_t = 1\}$是闭的、无界的，且勒贝格测度为$0$吗？
2. 计算$\mathbb{P}(B_1 B_2 < 0)$和$\mathbb{P}(B_1 B_4 < 0)$。
3. 一个网格区间是否可以包含零而没有符号变化？这对计数意味着什么？
:::
