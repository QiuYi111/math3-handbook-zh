---
title: 分部分计算
---

设$X$是有限集，$T : X \to X$保持一个概率测度$\mu$。由庞加莱定理（@thm:prc-poincare），每个权重为正的点$x$都会回到自身。因此，它位于一个循环上。由于$\mu(\{Tx\}) \ge \mu(\{x\})$，同一循环上的所有点权重相同。所以，遍历部分是各循环上的均匀测度，程序一次遍历就能找到它们。

::: algorithm alg:edc-components (有限系统的遍历部分)
*输入：* 一个 $T$ 的 $\{0, \dots, n - 1\}$ 映射和权重 $w$，由 $T$ 保存。*输出：* 每个正权重点的部分，以及各部分的大小。

1. 没有点有部分。遍历点$x = 0, 1, \dots, n - 1$，并对每个尚未有部分的$x$与$w(x) > 0$执行步骤2。
2. 新建一个部分。沿$x, Tx, T^2x, \dots$前进，把每个点放入这个部分，直到下一个点已属于某个部分。这个下一个点是$x$。
:::

```go file=examples/N16/decomposition/decomposition.go region=components
// Components returns the ergodic parts of the map t of {0, ..., n-1} that
// keeps the weights w. part[x] is the number of the part of x, or -1 if
// w[x] = 0, and size[p] is the number of points of the part p.
func Components(t []int, w []float64) (part, size []int) {
    part = make([]int, len(t))
    for x := range part {
        part[x] = -1
    }
    for x := range t {
        if w[x] == 0 || part[x] >= 0 {
            continue
        }
        p := len(size)
        size = append(size, 0)
        for y := x; part[y] < 0; y = t[y] {
            part[y] = p
            size[p]++
        }
    }
    return part, size
}
```

::: example ex:edc-cat-five (25个点上的猫映射)
设$A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$在模$5$的数对上作用。特征多项式$t^2 - 3t + 1$模$5$为$(t + 1)^2$。因此$A = -(I + M)$，其中$M^2 = 0$，并且$A^n = (-1)^n (I + nM)$。方程$Mv = 0$对$v = (1, 2)$的五个倍数成立。此处$A = -1$，因此我们得到不动点$0$以及两个长度为$2$的循环。对其余的$20$个点，$A^n v = v$需要$5$整除的偶数$n$。它们构成两个长度为$10$的循环（@fig:edc-components）。因此$\mu$是五个遍历部分的平均，权重为$\frac1{25}, \frac2{25}, \frac2{25}, \frac{10}{25}, \frac{10}{25}$。
:::

::: figure fig:edc-components {fig=n16-edc-components width=0.55}
猫映射在$5 \times 5$网格上的情形。标记相同的点位于同一个循环中。各循环长度为$1, 2, 2, 10, 10$。
:::

对于正方形上的一个测度，我们可以估计其条件测度。设$\mathcal{Y}$为第一个坐标的 σ-代数。把正方形切成窄竖条。落在$x$对应条带中的点的直方图，是$\mu_x$的一个估计。它有两种误差。若一个条带中有$n$个点，则落在概率为$p$的单元格中的点的比例，其标准差为$\sqrt{p(1 - p) / n}$。此外，该条带还把各条线的测度$\mu_{x'}$混在一起。

@fig:edc-histogram展示了对$10^5$个密度$x + y$的@ex:edc-density点，使用十条条带和十个单元格的情况。对于这种密度，条带上的规律恰好等于其中线的条件测度，因此我们仅看到第一个误差。

::: figure fig:edc-histogram {fig=n16-edc-histogram width=0.95 panels=2}
从密度$x + y$的$10^5$个点得到的条件测度，在十个条带中的第一个（左图）和最后一个（右图）上。柱形是直方图，线是$\mu_x$在条带中心线上的精确密度。
:::

::: check chk:edc-computing
1. 对于映射$0 \mapsto 1$，$1 \mapsto 0$，$2 \mapsto 0$，权重为$\frac12, \frac12, 0$的算法返回什么结果？
2. 在一个有$10^4$个点的条带中，比例的标准差是多少？其中该比例是落在概率为$\frac1{10}$的单元格中的点的比例。
3. 为什么仅凭$\mu$的点，直方图对未知映射的$\mathcal{Y} = \mathcal{I}$不起作用？
:::
