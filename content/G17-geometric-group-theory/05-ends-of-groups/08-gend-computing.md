---
title: 计算与可及性
---

计算机只能看到一个凯莱图的有限部分。关于端，它能得出什么结论？

::: algorithm alg:gend-components (计算球体外部的部分)
输入：一个有限生成集、元素的正规形，以及$n < R$。输出：$B(R) \setminus B(n)$中包含长度为$R$的元素的连通分量个数$c(n, R)$。

1. 依@alg:wmet-ball计算$B(R)$中的长度。
2. 对每个长度为$R$且尚未属于任何部分的元素，开始一个新部分。只要还有新元素，就添加长度为$n + 1, \dots, R$的邻接元素。
:::

设$c(n)$为$X \setminus B(n)$的无穷连通分量个数。则对每个$R$有$c(n) \leq c(n, R)$：从无穷分量中一个长度至少为$R$的元素出发，通向$1$的最短路径在该分量内一直延伸到长度$R$之后。同理，$c(n, R)$不随$R$增大。$R$很大时，两个数相等。每个部分包含长度为$n + 1$的有限多个元素中的一个。有限分量达不到长度$R$，同一分量中的两个元素由位于某个$B(R)$中的路径连接。但程序不知道哪个$R$足够大。因此，$c(n, R) = 1$证明了$B(n)$外至多有一个分量是无穷的，而更大的值什么也证明不了。

| $c(3, R)$ | $R = 4$ | $5$ | $6$ | $7$ | $8$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{Z}^2$ | 16 | 1 | 1 | 1 | 1 |
| $H(\mathbb{Z})$ | 82 | 24 | 1 | 1 | 1 |
| $BS(1, 2)$ | 36 | 1 | 1 | 1 | 1 |
| $L_2$ | 22 | 20 | 13 | 3 | 1 |
| $\mathbb{Z}/2 * \mathbb{Z}/3$ | 6 | 6 | 6 | 6 | 6 |

@fig:gend-components展示了$n$较小时$c(n)$的情形。

::: figure fig:gend-components {fig=g17-gend-components width=0.8}
五个群的$c(n)$值：半径为$n$的球外的无穷连通分量个数。$c(n)$的刻度是对数的。对$\mathbb{Z}^2$和$L_2$，该数始终为$1$。
:::

::: algorithm alg:gend-narrow (窄切口)
输入：一个凯莱图$X$，以及满足$c(n, R) = c(n) \geq 2$的$n < R$。输出：一个数$k_n$。

1. 将$X \setminus B(n)$的无穷连通分量分成两个非空类。设$P$和$Q$为两个类中长度为$R$的元素组成的集合。用流计算$B(R)$中从$P$到$Q$的无公共边路径的最大数量。
2. 对所有这样的划分都这样做，并设$k_n$为其中最小的数。
:::

将$P$收缩为一个源点，将$Q$收缩为一个汇点，并将每条边替换为两条方向相反、容量为$1$的弧。于是最大流最小割定理（@thm:flw-max-flow-min-cut和@thm:flw-integrality）说明，第一步中的数是$B(R)$中分离$P$与$Q$所需的最少边数（见@exr:flw-menger-undirected）。该定理在 D12（《算法》）第9章中。只有本程序使用它，因此本章其余部分不需要 D12 的内容。设$A$为$P$的一侧。长度大于$R$的每个元素属于两个类之一，我们把第一类的元素加入$A$。这样得到$X$的一个割，其边界相同。所以$k \leq k_n$。反过来，设$A$是$X$的一个割，使得$\partial A$的每条边都有一个端点在$B(n)$中。则$X \setminus B(n)$的每个连通分量都在一侧，所以$A$给出一种划分，且$k_n \leq |\partial A|$。因此对一切足够大的$n$有$k_n = k$，但程序仍不知道它何时成立。它证明了$k \leq k_n$。在@ex:gend-narrow中，另一半来自无公共边的无穷路径。

该程序对具有生成元$1$和$2$的$\mathbb{Z}$求出$k_n = 3$，对梯子求出$2$，对$F_2$和$\mathbb{Z}/2 * \mathbb{Z}/3$求出$1$。所有穿过一条边的窄割都来自@lem:gend-finitely-many的证明。搜索过程删去一条边，取其两端点间的一条最短路径，并尝试路径上的每条边。

```go file=examples/G17/ends/ends.go region=cuts
// Cuts returns each set A of vertices with e.U in A and e.V not in A whose
// boundary has k edges and whose two sides are connected.
func (g Graph) Cuts(e Edge, k int) [][]bool {
    var found [][]bool
    removed := map[Edge]bool{e.norm(): true}
    var search func()
    search = func() {
        edges, side := g.path(e.U, e.V, removed)
        if side != nil {
            if len(removed) == k && g.connectedSides(side, e.V, removed) && !contains(found, side) {
                found = append(found, side)
            }
            return
        }
        if len(removed) == k {
            return
        }
        for _, f := range edges {
            removed[f] = true
            search()
            delete(removed, f)
        }
    }
    search()
    return found
}
```

对有限图，该列表是完整的。在凯莱图的球$B(R)$中，当$R$足够大时，它包含每条穿过$e$的窄割，但它也可能包含这个球的割，而这些割不是$X$的割。

## 可及群

若$G$有不止一个端，则它像@thm:gend-structure-tree中那样作用在一棵树上。顶点的稳定子群也可能不止一个端，我们也可以切分它们。这个过程会终止吗？第六章用分裂来提出问题，我们则用割来提出这个问题。

::: definition def:gend-accessible (可及群)
设$G$是有限生成群，$X$是关于某个有限生成集的凯莱图。如果存在一个数$n$，具有如下性质，就称$G$是**可及群**：对$X$的任意两个不同的端，存在一个割$A$，满足$|\partial A| \leq n$，使得$A$包含其中一个端，$A^*$包含另一个端。
:::

这与生成集的选取无关。设$S'$是另一个生成集，设$C$是$S'$中元素关于旧生成元的长度最大值。我们把每条新边替换为一条由至多$C$条旧边组成的路径。若新边离开$A$，则它的路径包含$\partial A$中的一条边。每条旧边至多位于$2C|S'|$条这样的路径上。所以$A$的新边界至多有$2C|S'|n$条边。

至多有两个端的群是可及的。$F_2$和$\mathbb{Z}/2 * \mathbb{Z}/3$是可及的，$n = 1$即可。Thomassen 和 Woess 证明了：$G$可及，当且仅当切分过程会终止，即经过有限步后得到至多有一个端的群 [@thomassenwoess1993]。我们不加证明地叙述 Dunwoody 的两个定理。

::: theorem thm:gend-dunwoody (Dunwoody 的定理（叙述）)
1. 每个有限呈示群都是可及的 [@dunwoody1985]。
2. 存在一个有限生成群，它不可访问 [@dunwoody1993]。
:::

所以第2部分中的群没有有限呈示。对每个$n$，它的凯莱图有两个端，不能用至多$n$条边的割分开。

::: pitfall
窄割能分开某些端，但不能分开所有端。$(\mathbb{Z} \times \mathbb{Z}/2) * \mathbb{Z}/2$的图由若干用单条边相连的梯子组成。它有只含一条边的割，但要分开同一个梯子的两个端需要两条边。
:::

::: check chk:gend-computing
1. 该程序对某个群给出$c(5, 9) = 4$。你知道关于$c(5)$以及端点的数量吗？
2. 为什么$c(n, R) = 1$对$(n, R)$成立，不能证明$G$有一个端？
3. 哪个$n$在@def:gend-accessible中适用于梯子？
:::
