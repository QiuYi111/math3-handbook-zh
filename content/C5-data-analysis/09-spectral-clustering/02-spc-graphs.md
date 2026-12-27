---
title: 相似性图
---

谱聚类在图上进行。当数据是$\mathbb{R}^p$中的点$x_1, \dots, x_n$时，第一步是构建一张图，用边连接相似的点。本节介绍三种常用的图，以及后续各节需要的量。

## 权重、次数与体积

::: definition def:spc-similarity-graph (相似性图)
顶点集为$V = \{1, \dots, n\}$的**相似性图**是一个对称矩阵$W = (w_{ij})$，满足$w_{ij} \ge 0$和$w_{ii} = 0$。当$w_{ij} > 0$时，顶点$i$和$j$之间有一条权值为$w_{ij}$的边。$i$的度为$d_i = \sum_j w_{ij}$，且$D = \operatorname{diag}(d_1, \dots, d_n)$。对于集合$A, B \subseteq V$，
$$ w(A, B) = \sum_{i \in A} \sum_{j \in B} w_{ij}, \qquad \operatorname{vol} A = \sum_{i \in A} d_i = w(A, V) . $$
:::

::: lean def:spc-similarity-graph
:::

不含权重的图是情形$w_{ij} \in \{0, 1\}$，此时$W$是邻接矩阵，$d_i$是邻居的个数。体积用边来衡量集合的大小，而不是用顶点来衡量。$\operatorname{vol} V = \sum_i d_i$是全部边权重的两倍，而$w(A, A)$把$A$内部的每条边计算两次。对于补集$\bar A = V \setminus A$，有$\operatorname{vol} A = w(A, A) + w(A, \bar A)$。权重$w(A, \bar A)$是$A$与$\bar A$之间的割。我们假定对每个$i$都有$d_i > 0$，因为没有任何边的顶点无法归入任何组。

本章采用三种方法将距离转化为权重。每种方法都需要一个尺度，但没有任何规则能确定这个尺度。

1. 当$\lVert x_i - x_j \rVert \le \varepsilon$时，$\varepsilon$-邻域图连接$i$和$j$，权重为1。
2. 当$j$是$i$的$k$个最近点之一，或$i$是$j$的$k$个最近点之一时，$k$-近邻图以权重1连接$i$和$j$。互$k$-近邻图要求两个条件同时满足。
3. 高斯图连接所有点对，其中包含$w_{ij} = \exp(-\lVert x_i - x_j \rVert^2 / (2 \sigma^2))$。

“或”的规则使$k$-近邻图成为对称的，因为关系“$j$是$i$的$k$个最近邻之一”并不对称。在该图中，每个顶点的度至少为$k$，因此没有孤立顶点。高斯图有$n(n - 1)/2$条边，但相距较远的点对权重非常小。通常选用欧几里得距离；如果各变量的单位不同，先对变量做标准化（@sec:dmx-scaling）。

::: algorithm alg:spc-graph (k近邻图)
1. 对于$i = 1, \dots, n$：$N_i \leftarrow$的$k$最小$j \ne i$，优先考虑较小的$\lVert x_i - x_j \rVert$
2. 对每一个$i$和每一个$j \in N_i$：
3. | 若图是互近邻图且$i \notin N_j$：跳过$j$
4. | $w_{ij} \leftarrow 1$, $w_{ji} \leftarrow 1$
5. 返回 $W$
:::

第1行计算距离需要$O(n^2 p)$次操作，排序需要$O(n^2 \log n)$次。k-d 树在低维时能更快地找到邻居，但数字数据的$p = 64$较高，此时树帮不上多少忙。包`spectral`中的函数`KNN`把图存为邻居列表，所以后续步骤每次乘以$W$需要$O(nk)$次运算。

```go file=examples/C5/spectral/graph.go region=spc-graph
nb := Nearest(X, k) // the k nearest of each point, ties to the smaller index
set := make([]map[int]bool, len(X))
for i := range set {
    set[i] = map[int]bool{}
}
for i := range nb {
    for _, j := range nb[i] {
        if mutual && !contains(nb[j], i) {
            continue
        }
        set[i][j], set[j][i] = true, true
    }
}
```

## 在相同的点上构建三种图

@fig:spc-graphs在60个模拟点上画出了三种图。这些点位于两条交错的半圆（“月牙”）附近：30个点在$(\cos t, \sin t)$，30个点在$(1 - \cos t, 0.5 - \sin t)$，其中$t$在$[0, \pi)$上均匀分布。随后给每个坐标加上标准差为0.08的正态噪声。随机种子为20261901。

::: figure fig:spc-graphs {fig=c5-spc-graphs width=0.95}
同一个模拟点集上的三个相似性图：共 60 个模拟点，每个月亮 30 个点（随机种子 20261901）。左图：$\varepsilon$ 邻域图，其中$\varepsilon = 0.3$，有 134 条边和 4 个连通分量。中图：5-最近邻图有 175 条边，它的 2 个连通分量就是两个月亮。右图：高斯图，其中$\sigma = 0.1$，边权大于 0.01 的 137 条边按权重画成深浅不同的颜色，权重越大颜色越深。它的最大度数为 4.2270。
:::

$\varepsilon$ 图对所有点使用同一个半径，而两个月亮的密度不同。当$\varepsilon = 0.2$时，它有 81 条边和 16 个连通分量，其中 6 个是孤立点。当$\varepsilon = 0.4$时，它有 180 条边，仍只有 3 个连通分量。$k$-最近邻图能适应密度的变化：当$k = 3$时，它有 109 条边和 4 个连通分量；当$k = 5$时，它的 2 个连通分量就是两个月亮；当$k = 8$时，它是连通的，有 275 条边。互邻图更稀疏：当$k = 5$时，它有 125 条边和 5 个连通分量。

连通分量恰好是真实群体的图，是@sec:spc-algorithm的理想情况。把某个群体切成几块的图，比群体之间只有几条边的连通图更差。谱会把每一块都看成独立的群体（@thm:laplacian-components）。因此，我们把尺度选得足够大，使每个群体内部连通。本章其余部分会把“群体之间只有几条边”说得更精确。

## 环与数字

@fig:kmc-rings中的两个环各含 150 个模拟点，位于半径为 1 和 3 的圆周上，噪声的标准差为 0.1。它们的 10-最近邻图有 1674 条边和 2 个连通分量，也就是这两个环。没有边连接两个环：两个环上不同的两点之间的距离至少为 1.4506，而每个点到它最近的第 10 个邻居的距离不超过 1.0872。

数字数据集包含1797张手写数字图像，每张图像为8×8的灰度网格，灰度值范围从0到16，因此$p = 64$[@alpaydin1998]。十个数字的图像数量在174到183之间。原始灰度值上的10近邻图有12339条边，且是连通的。因此没有一个连通分量能单独给出类别，谱必须找出通过边连接的群体。@sec:spc-algorithm对这个图进行聚类。

::: check chk:spc-graphs
1. 证明$\sum_i d_i = \operatorname{vol} V = 2 \sum_{i < j} w_{ij}$。
2. 为什么$k$-最近邻图的每个顶点度数都至少为$k$，而互邻图中某个顶点的度数却可以为 0？
3. 对于高斯图，当 $\sigma \to 0$ 和 $\sigma \to \infty$ 发生变化时，$W$ 会怎样？
:::
