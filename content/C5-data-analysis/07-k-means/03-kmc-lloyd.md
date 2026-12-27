---
title: Lloyd 算法
---

@sec:kmc-problem 把 k-means 问题拆成两个简单的部分。解决整个问题的最古老方法，是依次处理这两个部分。

::: definition def:kmc-lloyd (Lloyd 算法)
**Lloyd 算法**从中心 $M = (m_1, \dots, m_k)$ 出发，重复两步。分配步：把每个点归入最近中心所在的簇。如果原来的中心是最近中心之一，点保留原标签；否则取最近中心中索引最小的标签。更新步：把每个中心移到其所在簇的均值处；空簇的中心保持不动。当分配步不再改变任何标签时，算法停止。
:::

::: lean def:kmc-lloyd
:::

平局时的规则对下面的证明很重要：只有当另一个中心严格更近时，点才会换簇。

::: algorithm alg:kmc-lloyd (Lloyd 算法)
1. $\ell \leftarrow$点集对于$M$（@def:kmc-voronoi）的Voronoi划分的标签
2. 重复：
3. | 对于$j = 1, \dots, k$：如果$C_j = \{ i : \ell_i = j \}$非空，则$m_j \leftarrow \bar x_{C_j}$
4. | $\ell'_i \leftarrow$ 为 $x_i$ 最近中心的标签，当 $m_{\ell_i}$ 在最近中心之中时，使用 $\ell'_i = \ell_i$
5. | 若 $\ell' = \ell$: 返回 $\ell$ 和 $M$
6. | $\ell \leftarrow \ell'$
:::

每步耗费$O(nkp)$次运算，对应于$nk$个距离的分配步骤。包`cluster`的函数`Lloyd`执行第1至第6行。

```go file=examples/C5/cluster/kmeans.go region=kmc-lloyd
M = M0
lab = Assign(X, M, nil)
for t := 1; t <= iters; t++ {
    M = Means(X, lab, M) // the update step
    trace = append(trace, WCSS(X, lab, M))
    next := Assign(X, M, lab) // the assignment step, which keeps a label on a tie
    same := true
    for i := range lab {
        if next[i] != lab[i] {
            same = false
        }
    }
    if same {
        return lab, M, trace, t
    }
    lab = next
}
```

@fig:kmc-lloyd 在 90 个模拟点上运行该算法。这些点分为三组，分布成圆形。三个中心都从左侧的一个较差起点出发。

::: figure fig:kmc-lloyd {fig=c5-kmc-lloyd width=0.95}
Lloyd 算法在 90 个点上的四个步骤。这 90 个点分为三组，每组 30 个，分别围绕 $(0, 0)$、$(4, 0)$ 和 $(2, 3.4)$ 分布；初始中心为 $(-1, -1)$、$(-1, 0)$ 和 $(-1, 1)$。面板 $t$ 显示分配步 $t$ 后的各簇，以及从更新前的中心（空心）指向更新后所在簇均值（实心）的箭头。更新后的目标函数值依次降到 294.04、89.22、65.93 和 64.14。第四次分配没有改变任何标签，最终三个簇正好是三组。
:::

## 算法停止

::: theorem thm:kmc-lloyd-terminates (Lloyd 算法停止在局部极小值处。)
从任意中心出发运行 @alg:kmc-lloyd，并设 $W^t = W(\mathcal{C}^t, M^t)$ 为更新步 $t$ 之后的目标值。

1. 对每个 $t$，$W^{t+1} \le W^t$；当相邻两步之间的分配步改变了标签时，$W^{t+1} < W^t$。
2. 算法至多经过 $k^n$ 步后停止，停在一个任何一步都不能再改变的划分上。
3. 设$M$为最终的中心。如果没有点有两个最近的中心（在$M$中），那么$M$是@eq:kmc-phi的$\varphi$在@def:local-minimum意义下的局部极小值，其中用距离$\max_j \lVert m'_j - m_j \rVert$代替$\lvert x - c \rvert$。此外，如果每个簇都非空，那么对所有接近$M$的$M' \ne M$，有$\varphi(M') > \varphi(M)$。
:::

::: proof
设 $\ell^t$ 为更新步 $t$ 所用的标签，$\mathcal{C}^t$ 为这些标签构成的划分。更新步把 $\mathcal{C}^t$ 的每个非空簇的均值放入 $M^t$，因此 $W^t = W(\mathcal{C}^t)$。空簇的中心对 $W(\mathcal{C}^t, M^t)$ 没有贡献。

下一步的分配步比较每个点的项。保留标签的点保留其项。改变标签的点按平局规则移到严格更近的中心。因此 $W(\mathcal{C}^{t+1}, M^t) \le W^t$；如果有标签改变，则是不等号严格成立的情况。下一步的更新步把中心换成均值，对每个簇应用 @prop:kmc-mean，得到 $W^{t+1} = W(\mathcal{C}^{t+1}) \le W(\mathcal{C}^{t+1}, M^t)$。合起来就证明了第 1 部分。

对于第二部分，假设每一步 $1, \dots, t$ 标签都会改变。由第一部分，各值 $W(\mathcal{C}^1) > W(\mathcal{C}^2) > \dots$ 严格递减，所以没有哪种标签分配会出现两次。标签分配共有 $k^n$ 种，因此 $t \le k^n$，算法终止。终止时，分配步会给出原来的标签，再用这些标签做更新步会得到同样的均值。所以任何一步都不再改变划分。

对于第 3 部分，设 $\mathcal{C}$ 为最终划分。每个点都在最近中心所在的簇中，由假设，这个中心是唯一的最近中心。设 $\delta > 0$ 为所有点中，到第二近中心的距离与到最近中心的距离之差的最小值。设 $M'$ 满足：对每个 $j$，都有 $\lVert m'_j - m_j \rVert < \delta / 2$。由三角不等式，每个距离的变化都小于 $\delta / 2$，所以在 $M'$ 中每个点仍以 $m'_{\ell_i}$ 为唯一的最近中心。因此 $\varphi(M') = W(\mathcal{C}, M')$。每个非空簇的均值都在 $M$ 中，而 @prop:kmc-mean 给出
$$ \varphi(M') = W(\mathcal{C}) + \sum_{j : C_j \ne \emptyset} |C_j| \, \lVert m'_j - m_j \rVert^2 \ge W(\mathcal{C}) = \varphi(M) . $$
如果没有空簇，则当 $M' \ne M$ 时该和为正。
:::

::: lean thm:kmc-lloyd-terminates
:::

界 $k^n$ 远远太大。在 @fig:kmc-lloyd 中，算法四步后就停止了。

该定理不说明停下来的结果有多好。最终划分是这两步的不动点：每个簇都在其自身均值的 Voronoi 单元内。许多划分都有这个性质。第 3 部分需要其假设。到两个中心距离相等的点可以无代价地归到另一个中心，而该中心稍微移动就会使 $\varphi$ 变小（@exr:kmc-lloyd-ties）。

## 差的局部极小值与重启

@fig:kmc-local-min 展示了一个远离最优划分的不动点。一步之后，右侧的两组合成一个簇，其均值落在两组之间的空白处。右侧各点到这个均值比到任何其他中心都近，所以分配步不会移动它们。左下组里的两个中心都落在这个簇的均值上，没有哪一步会移动它们。

::: figure fig:kmc-local-min {fig=c5-kmc-local-min width=0.95}
Lloyd 算法在 100 个点上的运行：每个角附近有 25 个点，矩形的角为 $(0, 0)$ 和 $(6, 5)$。左图：从初始中心 $(0, -0.5)$、$(0, 0.5)$、$(0, 5)$、$(6, 2.5)$ 出发，算法一步后停在 $W = 377.35$。两个中心分割了左下组，同一个簇同时包含右侧的两组（灰色方块）。右图：每组一个簇，$W = 76.67$，这是各次运行中找到的最小值。大点是最终中心。
:::

解决办法是重新开始。从数据中均匀地选 $k$ 个不同的点作为起点，共运行 200 次，其中 133 次到达四个组，且 $W = 76.67$；其余 67 次的结果在 364.21 到 529.88 之间。函数 `KMeans` 从多个起点运行算法，并保留 $W$ 最小的那次运行。如果每次运行失败的概率 $67/200$，且各次运行相互独立，那么十次运行全部失败的概率为 $(67/200)^{10} \approx 1.8 \cdot 10^{-5}$。

当好的运行结果很常见时，重启才有效。如果簇很多且大小悬殊，均匀的起点常把两个中心放进一个大组，却不在小组里放任何中心，于是大多数运行都会失败。@sec:kmc-plusplus 会更精心地选择起点。

::: check chk:kmc-lloyd
1. 对直线上的点 0、1、4 和 6，从中心 0 和 1 出发，手工做一次分配步和一次更新步。
2. 为什么 @thm:kmc-lloyd-terminates 的证明需要“点在平局时保留标签”这条规则？
3. Lloyd 算法的一次运行停止时有一个空簇。它的最终中心可能是 $\varphi$ 的严格局部极小值吗？
:::
