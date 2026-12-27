---
title: 贪心算法与上界 Δ + 1
---

上界只需一种染色方式，最简单的方法是逐个染色顶点且不回头。这就是**贪心染色**：依次处理每个顶点，取其未被已染色邻居使用的最小颜色。

## 算法

我们用 $\Delta(G)$ 表示图 $G$ 中顶点的最大度数。顶点按预先固定的顺序 $v_1, v_2, \dots, v_n$ 排列，颜色为正整数。

::: algorithm alg:greedy-coloring (贪心染色)
输入：一个图$G$和它的一个顶点顺序$v_1, \dots, v_n$。

1. 对于$i$从1到$n$：
2. $\quad$ 让 $U$ 为 $v_1, \dots, v_{i-1}$ 中 $v_i$ 的邻居的颜色集合
3. $\quad$ $c(v_i) \gets$ 不在 $U$ 中的最小正整数
4. 返回 $c$
:::

::: lean alg:greedy-coloring
:::

下面的 Go 版本把顶点和颜色都从0开始编号。一个度数为$d$的顶点最多有$d$个已着色的邻居，所以颜色$0, \dots, d$中至少有一个没被用到，切片`used`有$d + 1$个位置。

```go file=examples/D1/coloring/coloring.go region=greedy
c := make([]int, g.N())
for v := range c {
    c[v] = -1 // not colored yet
}
for _, v := range order {
    used := make([]bool, g.Degree(v)+1) // colors 0..deg(v) suffice
    for _, u := range g.Neighbors(v) {
        if c[u] >= 0 && c[u] < len(used) {
            used[c[u]] = true
        }
    }
    k := 0
    for used[k] { // the least free color
        k++
    }
    c[v] = k
}
return c
```

::: theorem thm:greedy-bound (贪心界)
对于顶点的任意顺序，@alg:greedy-coloring都返回$G$的一种着色，所用颜色至多$\Delta(G) + 1$种。特别地，$\chi(G) \le \Delta(G) + 1$。
:::

::: proof
当算法为$v_i$着色时，会给$v_i$一种此前邻接点未使用的颜色。考虑一条边$v_i v_j$，其连接$i < j$。当$v_j$被着色时，$v_i$是其一个更早的邻接点，因此$c(v_j) \ne c(v_i)$。所以$c$是一个合法着色。步骤2中的集合$U$至多有$\deg(v_i) \le \Delta(G)$个元素，因此其中一个数$1, \dots, \Delta(G) + 1$不在$U$中，最小可用颜色不超过$\Delta(G) + 1$。
:::

::: lean thm:greedy-bound
:::

这个界在完全图$K_n$上取到：它有$\Delta = n - 1$和$\chi = n$。对许多图来说，这个界远不准确：有$n - 1$个叶子的星图有$\Delta = n - 1$和$\chi = 2$。

## 顺序很重要

贪心算法的结果依赖于顺序，如@fig:greedy-order所示。

::: figure fig:greedy-order {fig=d1-greedy-order width=1.0}
八顶点的冠图：$a_i$连接到$b_j$当$i \ne j$成立。小灰色数字表示顶点的顺序。（a）在顺序$a_1, b_1, a_2, b_2, \dots$中，每对$a_i, b_i$获得一种新颜色，贪心算法使用4种颜色。（b）在顺序$a_1, \dots, a_4, b_1, \dots, b_4$中，贪心算法仅使用2种颜色。
:::

::: example ex:col-crown (冠图)
$2m$个顶点的冠图有顶点$a_1, \dots, a_m$和$b_1, \dots, b_m$，并对每个满足$i \ne j$的顶点对有一条边$a_i b_j$。它是二部图，所以色数为2。在顺序$a_1, b_1, a_2, b_2, \dots, a_m, b_m$中，贪心算法给$a_i$和$b_i$都染上颜色$i$。验证：假设对$i$之前的各对成立。那么$a_i$在$b_1, \dots, b_{i-1}$上看到的颜色是$1, \dots, i - 1$，于是取颜色$i$，而$b_i$在$a_1, \dots, a_{i-1}$上看到相同的颜色，也取颜色$i$。所以贪心算法用了$m$种颜色，而2种就够。
:::

::: proposition prop:col-good-order (好的顺序存在)
每一个图$G$都存在一种顶点排序，使得@alg:greedy-coloring恰好使用$\chi(G)$种颜色。
:::

::: proof
设$k = \chi(G)$，并固定使用$k$种颜色的着色$c$。将顶点排列为：按照$c$，颜色1的顶点全部排在前面，接着是颜色2的全部顶点，依此类推。我们证明，贪心法给每个顶点$v$分配的颜色至多为$c(v)$。假设对$v$之前的顶点都成立，并设$c(v) = j$。由于$v$的色类是独立集，$v$中在$v$之前已着色的邻点所具有的$c$色都小于$j$。由假设，贪心法给它们分配的是$\{1, \dots, j - 1\}$中的颜色。所以$v$最多有$j - 1$种颜色被阻塞，未使用的最小颜色至多为$j$。这样贪心法至多使用$k$种颜色，并且不可能用得更少，因为$k = \chi(G)$。
:::

::: lean prop:col-good-order
:::

该证明在实践中无帮助，因为它从最优着色开始，而目前尚无快速方法能求出任意图的色数。我们只能尝试那些通常效果较好的顺序。

## 威尔士–鲍威尔顺序

度数大的顶点很难排在后面着色，因为那时它的许多邻点都已有了颜色。D. Welsh 与 M. Powell [@welsh1967] 提出按度数递减的顺序给顶点着色。

```go file=examples/D1/coloring/coloring.go region=welshpowell
order := make([]int, g.N())
for v := range order {
    order[v] = v
}
slices.SortStableFunc(order, func(u, v int) int {
    return g.Degree(v) - g.Degree(u) // larger degree first
})
return order
```

::: proposition prop:col-welsh-powell (威尔士–鲍威尔上界)
将顶点排列得使$\deg(v_1) \ge \deg(v_2) \ge \dots \ge \deg(v_n)$。则按此顺序进行贪心着色所用颜色不超过
$$ \max_{1 \le i \le n} \min\bigl(\deg(v_i) + 1, \; i\bigr) $$ {#eq:col-welsh-powell}
颜色。所以$\chi(G)$至多是这个数值。
:::

::: proof
给$v_i$着色时，第2步中的集合$U$至多有$\deg(v_i)$个元素，也至多有$i - 1$个元素，因为排在$v_i$之前的顶点只有$i - 1$个。所以$c(v_i) \le \min(\deg(v_i), i - 1) + 1$，这正是@eq:col-welsh-powell中对应于$i$的项。
:::

::: lean prop:col-welsh-powell
:::

这个上界不会比$\Delta(G) + 1$差，而且当度数大的顶点很少时会更小。对轮图$W_5$，各顶点度数为$5, 3, 3, 3, 3, 3$，各项为$1, 2, 3, 4, 4, 4$，上界为4，而这就是$\chi(W_5)$。@exr:col-random-orders尝试了许多随机顺序。

::: pitfall pit:col-greedy-optimal (贪心法给出一个上界，而不是确切答案。)
当贪心法使用5种颜色时，并不能推出$\chi(G) = 5$：贪心法仅给出一个上界。要证明$\chi(G) \ge 5$，需要单独的论证，例如大小为5的团。
:::

::: check chk:col-greedy
1. 对顶点为$1, 2, 3, 4$（边为$12, 23, 34$）的路径，按顺序$1, 4, 2, 3$运行贪心着色。它使用多少种颜色？给出一种只使用2种颜色的顺序。
2. @thm:greedy-bound对每个顶点度数为3的彼得森图给出什么结果？
3. 一个图的度数是$6, 6, 2, 2, 2, 2, 2, 2$。@eq:col-welsh-powell给出了什么界限？
:::
