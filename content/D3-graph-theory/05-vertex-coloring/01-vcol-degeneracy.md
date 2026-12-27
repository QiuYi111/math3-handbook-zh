---
title: 界与退化度
---

我们回顾一下D1的界限。对于任意一个具有$n$个顶点的图$G$，
$$ \omega(G) \le \chi(G) \qquad \text{and} \qquad \frac{n}{\alpha(G)} \le \chi(G) \le \Delta(G) + 1 . $$ {#eq:vcol-bounds}
下界来自@prop:col-lower-bounds，上界来自任意顺序下的贪心染色（@thm:greedy-bound）。上界用的是最大度，因此只要有一个高度数顶点，这个界就会变弱。星图$K_{1,n}$有$\Delta = n$和$\chi = 2$。更好的界考虑的是贪心染色时顶点的顺序。

## 退化度

贪心染色给每个顶点分配其先前顶点都未使用的最小颜色。因此，一个至多有$d$个先前邻居的顶点，得到的颜色至多为$d + 1$。我们希望有一种顺序，使每个顶点都只有较少的先前邻居。

::: definition def:vcol-degenerate (退化图与着色数)
设$d \ge 0$。图$G$是$d$-退化的，即上界为$d$的**退化图**，如果$G$的每个至少含一个顶点的子图都有一个度至多为$d$的顶点。[退化度]{.idx}$G$是使$G$为$d$-退化的最小$d$。**着色数**$\operatorname{col}(G)$是使$G$的顶点具有这样一种排序的最小$k$：每个顶点在它之前的邻点少于$k$个。
:::

::: lean def:vcol-degenerate
:::

森林是1-退化的，因为每个含边的森林都有叶节点。一个$d$-正则图不是$(d-1)$-退化的，因为整个图的最小度是$d$。只需检验定义中的诱导子图：子图$H$的度数不超过$G[V(H)]$的度数。因此，退化度是图$G$的所有诱导子图$H$中$\delta(H)$的最大值。

着色数所要求的顺序是从后往前构建的。取一个度数最小的顶点，放在最后。删去它，再在剩下的图中取一个度数最小的顶点，放在倒数第二个位置。如此继续，直到没有顶点剩下。

::: algorithm alg:vcol-smallest-last (最小最后顺序)
1. 设$H = G$，且设$i = n$
2. 当$H$还有顶点时：在$H$中选一个度数最小的顶点$v$，令$v_i = v$，从$H$中删去$v$，并将$i$减1
3. 返回顺序$v_1, \dots, v_n$，以及每个被选顶点在被选时度数的最大值
:::

程序`Degeneracy`在`examples/D3/coloring`中按这些步骤进行。它维护剩余图中各顶点的度数，并在每次删除后更新其邻居的度数。

```go file=examples/D3/coloring/coloring.go region=degeneracy
n := g.N()
deg := g.Degrees()
gone := make([]bool, n)
order = make([]int, n)
for i := n - 1; i >= 0; i-- {
    v := -1 // a vertex of least degree among those left
    for u := 0; u < n; u++ {
        if !gone[u] && (v < 0 || deg[u] < deg[v]) {
            v = u
        }
    }
    d = max(d, deg[v])
    gone[v] = true
    order[i] = v
    for _, w := range g.Neighbors(v) {
        if !gone[w] {
            deg[w]--
        }
    }
}
return order, d
```

寻找$v$需要$n$步，因此程序耗时$O(n^2 + m)$。按度数对顶点分桶得到时间$O(n + m)$。

::: theorem thm:vcol-szekeres-wilf (塞凯赖什与威尔夫) {lean="none: the smallest-last order is an algorithm, and its link to induced subgraphs is a long proof"}
设$G$至少有一个顶点，令$d$为算法@alg:vcol-smallest-last选顶点时该顶点度数的最大值。则$d = \max_H \delta(H)$，其中$H$取遍$G$的所有诱导子图。在这个顺序中，每个顶点之前的邻居至多有$d$个，且
$$ \chi(G) \le \operatorname{col}(G) = 1 + \max_{H} \delta(H) . $$ {#eq:vcol-szekeres-wilf}
:::

::: proof
令$d_v$为$v$在算法选$v$时的度数，令$d$为$d_v$的最大值。此时剩下的顶点是$v$中位于$v$之后的那些顶点。所以$d_v$是$v$在$v$之前的邻居数。每个顶点之前的邻居至多有$d$个，所以$\operatorname{col}(G) \le d + 1$。

在选择$v$的时刻，剩下的顶点集合诱导出一个子图$H$，具有$\delta(H) = d_v$，因为$v$在$H$中度数最小。所以$d \le \max_H \delta(H)$。

现在取任意一个顺序和任意一个诱导子图$H$。设$u$是$H$在这个顺序中的最后一个顶点。邻接$u$的所有$\deg_H(u) \ge \delta(H)$个顶点在$H$中都排在$u$之前。所以每个顺序都有一个顶点，它之前的邻居至少有$\max_H \delta(H)$个，且$\operatorname{col}(G) \ge 1 + \max_H \delta(H) \ge d + 1$。这三个数相等。最后，按某种顺序贪心染色时，如果每个顶点之前的邻居都少于$k$个，就至多使用$k$种颜色，所以$\chi(G) \le \operatorname{col}(G)$。
:::

@fig:vcol-degeneracy展示了一个小图的排序。该图包含一个最小度为2的子图，有一个三角形，且没有最小度为3的子图。因此它是2-退化的，按此顺序进行贪心染色需要三种颜色。

::: figure fig:vcol-degeneracy {fig=d3-vcol-degeneracy width=1.0}
七顶点2-退化图的最小最后顺序。(a) 每个顶点上的编号表示它在顺序中的位置，圆盘里的数字是贪心染色所得的颜色。(b) 按顺序排列的顶点，每条边画成一条弧。每个顶点左边至多有两条弧。
:::

这个界总是不比贪心界差，因为$\delta(H) \le \Delta(G)$。对星图，它给出2，正好是精确值。平面图是5-退化的，因为每个平面图都有一个度数至多为5的顶点，所以平面图满足$\chi \le 6$。这就是D1中的@prop:col-six-colors。

::: example ex:vcol-degeneracy-values (某些退化情况)
1. 一棵至少有两个顶点的树退化度为1，所以$\operatorname{col} = 2 = \chi$。
2. 立方体$Q_3$是3-正则的，所以它的退化度为3，且$\operatorname{col}(Q_3) = 4$，而$\chi(Q_3) = 2$。
3. 完全二部图$K_{m,n}$（其中$m \le n$）的退化度为$m$。若子图在小侧有$a$个顶点、大侧有$b$个顶点，则其最小度至多为$\min(a, b) \le m$。
:::

所以$\operatorname{col}(G)$可能与$\chi(G)$相差甚远，但计算起来却很简单。

## 区间图

对于某些图，良好的排序可得到精确的色数。第一个例子来自调度问题。

::: definition def:vcol-interval (区间图)
**区间图**是一种顶点为实数轴上闭区间$[a_v, b_v]$的图，当两个区间相交时，对应的两个顶点相邻。
:::

::: lean def:vcol-interval
:::

时间重叠的两场讲座需要不同的教室，因此教室的最少数量是区间图的色数。

::: proposition prop:vcol-interval (区间图需要$\omega$种颜色) {lean="none: Mathlib has no interval graphs and no greedy coloring in a given order"}
将区间图$G$中的区间按左端点排序。按此顺序贪心着色使用$\omega(G)$种颜色，所以$\chi(G) = \omega(G)$。
:::

::: proof
设 $I = [a, b]$ 为一个区间，设 $J = [a', b']$ 为一个更早的邻接区间。则 $a' \le a$，且 $J$ 与 $I$ 相交，因此 $b' \ge a$。所以 $J$ 包含点 $a$。所有 $I$ 的更早邻接区间都包含 $a$，$I$ 也是如此。共享一个点的区间是两两相邻的，因此 $I$ 及其更早的邻接区间构成一个团。它们至多有 $\omega(G)$ 个顶点，因此 $I$ 至多有 $\omega(G) - 1$ 个更早的邻接区间，并获得至多 $\omega(G)$ 种颜色。在 @eq:vcol-bounds 和 $\chi(G) = \omega(G)$ 之后。
:::

区间图的诱导子图也是区间图，所以它们也恰好需要$\omega$种颜色。第5.7节给出了这个性质的名称。

::: check chk:vcol-degeneracy
1. $K_n$的退化度和着色数是多少？轮图$W_n$的呢？彼得森图的呢？
2. 一个图有$n$个顶点，并且是$d$-退化的。为什么它的边数最多为$dn$条？
3. 五场讲座分别在$[1, 4]$、$[2, 6]$、$[3, 5]$、$[5, 8]$和$[7, 9]$时举行。他们需要多少间教室？
:::
