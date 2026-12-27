---
title: 路径有多粗糙？
---

设$B$为@def:brown-brownian中的布朗运动。对于$0 < h \le 1$，考察单位区间内时间$h$的最大增量。
$$ M(h) = \max_{0 \le t \le 1 - h} \lvert B_{t+h} - B_t \rvert . $$
一个固定增量遵循$N(0, h)$，其大小为$\sqrt h$。当多次增量叠加时，总量会变大。@alg:bpth-modulus在模拟路径的网格上找到它。

::: algorithm alg:bpth-modulus (路径的最大增量)
```go file=examples/P4/bmpaths/bmpaths.go region=modulus
// Largest takes a path on a grid and returns the largest |B(t+h) - B(t)| over
// the grid times t, where h is w steps of the grid.
func Largest(b []float64, w int) float64 {
    top := 0.0
    for k := w; k < len(b); k++ {
        top = max(top, math.Abs(b[k]-b[k-w]))
    }
    return top
}

// LargestIncrements takes a path at the times k/2^n. It returns the largest
// increments for h = 2^-j with j = 0, ..., n.
func LargestIncrements(b []float64) []float64 {
    var out []float64
    for w := len(b) - 1; w >= 1; w /= 2 {
        out = append(out, Largest(b, w))
    }
    return out
}

// Levy returns sqrt(2 h log(1/h)).
func Levy(h float64) float64 { return math.Sqrt(2 * h * math.Log(1/h)) }
```
:::

::: lean alg:bpth-modulus
:::

表格显示了一条包含$2^{20}$步的模拟路径，从“起点”$1$出发。最大值仅针对网格乘以$t$计算。

| $h$ | $M(h)$ | $M(h) / \sqrt h$ | $\sqrt{2 \log(1/h)}$ | 最后两项的商 |
| --- | --- | --- | --- | --- |
| $2^{-4}$ | $0.97398$ | $3.896$ | $2.355$ | $1.654$ |
| $2^{-8}$ | $0.21252$ | $3.400$ | $3.330$ | $1.021$ |
| $2^{-12}$ | $0.06699$ | $4.287$ | $4.079$ | $1.051$ |
| $2^{-16}$ | $0.01945$ | $4.978$ | $4.710$ | $1.057$ |
| $2^{-20}$ | $0.00480$ | $4.915$ | $5.266$ | $0.933$ |

第三列不会稳定：最大的增量并不等于$\sqrt h$。第四列是猜测。存在$1/h$个互不相交的增量，且$n$个独立的$N(0, 1)$变量中的最大值接近$\sqrt{2 \log n}$。从$h = 2^{-8}$开始，最后一列始终接近$1$。在最后一行，最大值仅遍历$2^{20}$个互不相交的步长，因此遗漏了在两个网格时间之间开始的增量。

本章提出三个问题。

1. *小尺度情形。* 对于所有小的$h$，沿几乎每条路径，$M(h) / \sqrt{2 h \log(1/h)}$是否接近$1$？@sec:bpth-modulus回答是。
2. 大时间情形下，$B_t$在某一固定时刻$\sqrt t$具有大小$t$。在过程中它的大小会如何变化？@sec:bpth-lil找到了上界$\sqrt{2 t \log \log t}$，时间反演后，该上界转化为路径在固定时刻附近大小的估计。
3. *形状。* 路径在何处上升、转弯并消失？后文部分讨论单调区间、局部最大值、增点和零点。

每个答案几乎必然成立：没有该性质的路径位于概率为$0$的事件中。在某个固定时刻$t$，单个概率便决定了结果。而对于所有时刻同时考虑，我们需要一个不依赖于$t$的零概率事件，且时刻有不可数多个。本章大部分工作都用于完成这一步，而@fig:bpth-map说明了各结果之间的相互依赖关系。

::: figure fig:bpth-map {fig=p4-bpth-map width=1.0}
本章的计划。第11.2节的0-1律给出了关于零点和极值的结果。第11.3和11.4节的两个精确界利用高斯尾部和博雷尔-坎特利引理。
:::

从@sec:bpth-modulus开始，我们假设$B_0 = 0$成立，且路径对每一个$\omega$都是连续的。如果在某个零概率事件上不成立，则在该事件上将路径替换为常数$0$。这不会改变关于几乎每一个路径的任何陈述。

::: check chk:bpth-opening
1. $M(h) / \sqrt h$对于$h = 1$有什么定律？
2. 使用缩放$c^{-1/2} B_{ct}$，表示在时间$h$内通过$[0, T]$到$M(h/T)$的最大增量。
3. 为什么所有$t$的最大值至少不小于网格乘积的值？
:::
