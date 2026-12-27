---
title: 握手引理
---

第一章计算了会议中握手的次数，发现这些次数相加得到一个偶数。用图论的语言来说，参加会议的人是顶点，握手是边，次数是度数。本节陈述图论中的这一结果，推导出它的推论，并提出一个反向问题：哪些数字列表可以作为某个图的度数？

## 度数和

::: theorem thm:handshake (握手引理)
在每一张图$G = (V, E)$中，
$$ \sum_{v \in V} \deg(v) = 2 \lvert E \rvert . $$ {#eq:graph-handshake}
:::

::: proof
数出配对 $(v, e)$ 与 $v \in V$、$e \in E$ 和 $v \in e$ 的组合，如 @fig:handshake 所示。对于固定的顶点 $v$，有 $\deg(v)$ 条这样的边，因此配对的总数等于所有度数之和。对于固定的边 $e$，有两个这样的顶点，即它的两个端点，因此配对的总数是 $2 \lvert E \rvert$。两种计数方式结果一致，这是双重计数法。这就是 @prop:handshake-count 的另一种表述。
:::

::: lean thm:handshake
:::

::: figure fig:handshake {fig=d1-handshake width=0.6}
每条边有两个端点，由短而粗的线条标记。一个度数为$d$的顶点带有$d$个端点，每个顶点旁边的数字表示它的度数。所有度数之和为$2 + 3 + 2 + 2 + 4 + 1 = 14$，等于边数7的两倍。两个奇数度的顶点是空心的。
:::

::: theorem thm:odd-degree-even (奇度顶点的个数是偶数)
在每一张图中，奇数度的顶点个数是偶数。
:::

::: proof
将和 @eq:graph-handshake 按偶数度顶点与奇数度顶点分开。总和为偶数，且偶数度顶点部分为偶数，因此奇数度顶点部分也为偶数。奇数的和为偶数，当且仅当其项数为偶数。
:::

::: lean thm:odd-degree-even
:::

这两个结论提供了判断图不存在的快速方法。一个顶点度为$3, 3, 3, 3, 3, 3, 3$的图会有$21/2$条边，因此不存在7个顶点的3-正则图。一般地，一个$k$-正则图在$n$个顶点上共有$nk/2$条边，所以$nk$必须是偶数。

::: corollary cor:graph-average-degree (平均度数)
一个有$n \ge 1$个顶点和$m$条边的图，其平均度为$2m/n$，且为$\delta(G) \le 2m/n \le \Delta(G)$。
:::

::: proof
$n$度的平均值是它们的和除以$n$，即$2m/n$除以@thm:handshake。平均值介于这些数中的最小值和最大值之间。
:::

::: lean cor:graph-average-degree
:::

::: example ex:graph-polyhedron-faces (立体的顶点)
一个立体有12个顶点，每个顶点处有5条边相交。由它的顶点和边构成的图是12个顶点的5-正则图，因此它有$12 \cdot 5 / 2 = 30$条边。这是二十面体。由上面的计数可知，不存在有7个顶点、每个顶点处有3条边的立体。
:::

## 度序列

一个整数列表$(d_1, d_2, \dots, d_n)$若满足$d_1 \ge d_2 \ge \dots \ge d_n \ge 0$，则称为是图的度序列[graphic]{.idx}。握手引理给出一个条件：总和必须为偶数。另一个条件是$d_1 \le n - 1$，因为一个顶点最多有$n - 1$个邻居。这两个条件还不够。列表$(3, 3, 1, 1)$的总和为偶数，且没有超过3的项，但它不是图的度序列。度为3的两个顶点都与其余所有顶点相邻，因此最后两个顶点至少各有2个邻居，而不是1个。

Havel（哈维尔）在1955年、Hakimi（哈基米）在1962年各自发现了一个总是有效的检验方法[@havel1955; @hakimi1962]。其思路是去掉一个度最大的顶点，再看其余顶点的度必须变成多少。

::: theorem thm:graph-havel-hakimi (哈夫-哈基米算法)
设$d_1 \ge d_2 \ge \dots \ge d_n \ge 0$，其中$n \ge 2$，$d_1 \le n - 1$。设$d'$是从$(d_2, \dots, d_n)$中将前$d_1$项$d_2, \dots, d_{d_1 + 1}$各减1得到的$n - 1$个数组成的列表。那么，$d$可图化当且仅当$d'$可图化。
:::

::: proof
假设$d'$可图化，它是顶点为$H$的图$v_2, \dots, v_n$的度序列。其中，顶点$v_i$的度为$d_i - 1$（当$2 \le i \le d_1 + 1$时），度为$d_i$（当$i > d_1 + 1$时）。添加一个新顶点$v_1$，并将它与$v_2, \dots, v_{d_1 + 1}$相连。新图的度序列为$d_1, d_2, \dots, d_n$。

反过来，假设$d$可图化。在所有顶点为$v_1, \dots, v_n$且对所有$i$都满足$\deg(v_i) = d_i$的图中，选取这样的一个图$G$：$v_1$在集合$S = \{v_2, \dots, v_{d_1 + 1}\}$中的邻点尽可能多。我们证明$N(v_1) = S$。若不然，由于$\lvert N(v_1) \rvert = d_1 = \lvert S \rvert$，存在一个顶点$v_i \in S$不是$v_1$的邻点，又存在一个顶点$v_j \notin S$，$j \ge 2$，它是$v_1$的邻点。由于$i < j$，有$d_i \ge d_j$。

设$A = N(v_i) \setminus \{v_j\}$和$B = N(v_j) \setminus \{v_i\}$。若$v_i v_j$是一条边，则两个集合各失去一个元素；否则两个集合都不失去元素。无论哪种情况，都有$\lvert A \rvert - \lvert B \rvert = d_i - d_j \ge 0$。顶点$v_1$属于$B$而不属于$A$。若$B$中有一个元素不在$A$中，那么元素个数不少于$B$的集合$A$不可能是$B$的子集。因此存在顶点$w \in A \setminus B$：它与$v_i$相邻，与$v_j$不相邻，并且不同于$v_1$和$v_j$。

现在删去边$v_1 v_j$和$v_i w$，添上边$v_1 v_i$和$v_j w$。这两条新边原本都不是边，所以结果仍是一个图。$v_1, v_i, v_j, w$中每个顶点都失去一条边又得到一条边，所以所有度都不变。但$v_1$在$S$中的邻点现在多了一个。这与$G$的选取矛盾。所以$N(v_1) = S$，于是$G - v_1$（即删去$v_1$及与其相连的边后得到的图）排序后的度序列是$d'$。
:::

::: lean thm:graph-havel-hakimi
:::

这个定理可以变成一个算法。先把列表排序，去掉第一个数$k$，再把接下来的$k$个数各减1，然后重复。若最终得到全为零的列表，则原列表可图化；若某个数变成负数，或$k$大于剩余数的个数，则不可图化。

::: algorithm alg:havel-hakimi (这个列表可图化吗？)
1. 重复：
2. $\quad$ 将列表按降序排列
3. $\quad$ 如果列表为空，或者第一个数是 0，就停止：该列表可图化
4. $\quad$ 去掉第一个数$k$；如果剩下的数不到$k$个，就停止：不可图化
5. $\quad$ 把前$k$个数各减 1；如果有一个变成负数，就停止：不可图化
:::

::: lean alg:havel-hakimi
:::

```go file=examples/D1/havelhakimi/havelhakimi.go region=havel-hakimi
for {
    sort.Sort(sort.Reverse(sort.IntSlice(d))) // the largest degree first
    if len(d) == 0 || d[0] == 0 {
        return true // no degree is left: the graph with no edges
    }
    k := d[0]
    d = d[1:] // take away a vertex of the largest degree k
    if k > len(d) {
        return false // too few other vertices
    }
    for i := 0; i < k; i++ {
        d[i]-- // join it to the k vertices of the next largest degrees
        if d[i] < 0 {
            return false
        }
    }
}
```

::: example ex:graph-hh-run (两个例子)
取$(3, 3, 2, 2, 2)$。去掉 3，并把接下来的三个数各减 1：$(2, 1, 1, 2)$，排序后为$(2, 2, 1, 1)$。去掉 2：$(1, 0, 1)$，排序后为$(1, 1, 0)$。去掉 1：$(0, 0)$。全是零，所以这个列表可图化。再取$(4, 4, 4, 1, 1)$。去掉 4：$(3, 3, 0, 0)$。去掉 3：三个数要各减 1，其中两个是 0，于是它们都变成$-1$。这个列表不可图化。
:::

`examples/D1/havelhakimi`中的函数`Realize`按同样的步骤进行，但保留顶点的名称。每一步都把去掉的顶点与要减 1 的$k$个顶点相连，所以证明的第一部分构造出了这个图。测试在$n \le 6$时把结果与所有图的列表比较；在$n \le 9$时把结果与 Erdős–Gallai 检验（@exr:graph-erdos-gallai）比较。

::: pitfall pit:graph-sort-each-step (每步进行排序)
这个定理去掉一个度最大的顶点，并把接下来的一些度最大的顶点各减 1。一步之后，列表可能不再有序，例如上面的$(2, 1, 1, 2)$，因此必须重新排序。如果减错了项，一个可图化的列表可能变得不可图化。
:::

::: check chk:graph-handshake
1. 一个图的度数是$4, 3, 3, 2, 2, 2$。它有多少条边？
2. 是否存在一个图，它有 5 个度为 3 的顶点，还有一些度为 2 的顶点？
3. 对$(3, 3, 3, 3)$和$(3, 3, 1, 1)$分别运行算法@alg:havel-hakimi。
:::
