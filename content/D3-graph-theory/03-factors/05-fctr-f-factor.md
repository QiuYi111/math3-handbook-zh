---
title: Tutte 的 f-因子定理
---

一个 $k$-因子要求每个顶点的度数都相同。但常常每个顶点都有各自的目标度数。Tutte 把这个一般问题归约为完美匹配。

## f-因子与辅助构造

::: definition def:fctr-f-factor ($f$-因子)
设$G$为一个图，$f$是从$V(G)$到非负整数的函数。$G$的一个**f-因子**是$G$的一个因子$H$，对每个顶点$v$都有$\deg_H(v) = f(v)$。
:::

::: lean def:fctr-f-factor
:::

一个 $k$-因子是对所有 $v$ 都有 $f(v) = k$ 的 $f$-因子。若对某个 $v$ 有 $f(v) > \deg_G(v)$，则不存在 $f$-因子。否则，Tutte 的辅助构造把 $G$ 变成一个图 $G_f$，方法如下。

- 每个顶点$v$的度为$d$，变为$d$个外部顶点，对应每条边在$v$处，以及$d - f(v)$个内部顶点。
- $v$的每个内点都与$v$的所有外点相邻。
- $G$ 的每条边 $uv$ 把 $u$ 中对应边 $uv$ 的外顶点，连到 $v$ 中对应边 $uv$ 的外顶点。

@fig:fctr-gadget 展示了一个顶点的辅助构造。

::: figure fig:fctr-gadget {fig=d3-fctr-gadget width=0.6}
左：$f(v) = 2$ 的顶点 $v$ 有四条边。右：它的辅助构造，有四个外顶点 $o_1, \dots, o_4$ 和 $4 - 2 = 2$ 个空心的内顶点。内顶点在匹配中分别和 $o_1$、$o_3$ 配对。顶点 $o_2$ 和 $o_4$ 必须沿自己的边配对，所以 $v$ 保留了边 $e_2$ 和 $e_4$。
:::

::: theorem thm:fctr-gadget (Tutte 的辅助构造) {lean="none: Mathlib has no f-factors; the gadget graph and its matchings are a long proof"}
设 $f(v) \le \deg_G(v)$ 对每个顶点 $v$ 成立。则 $G$ 存在 $f$-因子当且仅当 $G_f$ 存在一个完美匹配。
:::

::: proof
设$H$为一个$f$-因子。对于$H$的每条边，将其两个外点相互匹配。在每个顶点$v$处，这会留下$\deg_G(v) - f(v)$个$v$的外点未配对，其数量等于$v$的内点数。每个内点都与这些外点相邻，因此可以将它们两两配对。最终得到$G_f$的一个完美匹配。

反过来，设$N$是$G_f$的一个完美匹配。$v$的内点的邻点都是$v$的外点，因此$v$的内点占据$\deg_G(v) - f(v)$个$v$的外点。其余$f(v)$个$v$的外点通过$G$的边与它们的配对点相连。设$H$为$G$中两外点相互匹配的边的集合。则每个顶点$v$恰好位于$f(v)$条$H$的边上，所以$H$是$f$-因子。
:::

这个装置有$\sum_v (2 \deg_G(v) - f(v)) = 4m - \sum_v f(v)$个顶点。因此，花瓣算法可以在多项式时间内判断$G$是否存在$f$-因子，并找到一个这样的因子。

::: algorithm alg:fctr-f-factor (用辅助构造求 $f$-因子)
1. 若$f(v) > \deg_G(v)$对某些$v$成立，则返回不存在$f$-因子
2. 构造辅助图 $G_f$
3. 找出图$G_f$中包含@alg:gmat-blossom的最大匹配$N$
4. 如果 $N$ 不是完美匹配，则返回不存在 $f$-因子
5. 返回 $G$ 中的边 $uv$，这些边的两个外顶点在 $N$ 中互相匹配
:::

`examples/D3/factors` 中的函数 `FFactor` 按如下方式构造辅助图。数组 `end` 保存每条边的两个外顶点。

```go file=examples/D3/factors/factors.go region=gadget
edges := g.Edges()
outer := make([][]int, g.N()) // outer[v] lists the outer vertices of v
end := make([][2]int, len(edges))
size := 0
for i, e := range edges {
    for s, v := range e {
        end[i][s] = size
        outer[v] = append(outer[v], size)
        size++
    }
}
var inner [][]int
for v := range outer {
    k := len(outer[v]) - f[v] // the number of inner vertices of v
    if k < 0 {
        return nil // f(v) is larger than the degree of v
    }
    for ; k > 0; k-- {
        inner = append(inner, append([]int{size}, outer[v]...))
        size++
    }
}
h := graphs.New(size)
for _, e := range end {
    _ = h.AddEdge(e[0], e[1])
}
for _, in := range inner {
    for _, x := range in[1:] {
        _ = h.AddEdge(in[0], x)
    }
}
```

然后，`blossom.Max`与这个装置匹配，而外端已匹配的边构成该因子。该测试将`FFactor`与在至多 8 个顶点的 1500 个随机图上搜索所有边集的结果进行比较，其中$f$取随机值。它还找到了彼得森图的一个 1-因子。

## f-因子定理

将 Tutte 定理应用于 $G_f$ 可以得到关于 $G$ 的一个条件。对于一个顶点集 $X$，记为 $f(X) = \sum_{v \in X} f(v)$。对于不相交的集合 $S$ 和 $T$，若 $f(C)$ 加上 $C$ 与 $T$ 之间的边数为奇数，则称 $C$ 为 $G - S - T$ 的一个奇分量，记 $q(S, T)$ 为奇分量的个数。

::: theorem thm:fctr-f-factor (Tutte 的$f$-因子定理) {lean="none: Tutte's f-factor theorem is not in Mathlib; the proof is long"}
一个图$G$存在$f$-因子当且仅当
$$ f(S) - f(T) + \sum_{v \in T} \deg_{G - S}(v) - q(S, T) \ge 0 $$
对所有不相交的顶点集$S$和$T$。
:::

当$f(v) = 1$对所有$v$成立且$T = \emptyset$时，该条件为$\lvert S \rvert \ge \operatorname{odd}(G - S)$。这就是 Tutte 定理。我们不证明一般情形。Tutte 的简短证明是把 Tutte 定理应用于$G_f$，并仔细选取集合[@tutte1954]；另见[@lovasz1986]和[@akiyama2011]。

## 度序列

各顶点度数为$d_1, \dots, d_n$的简单图，就是$K_n$的一个$f$-因子，其中$f(v_i) = d_i$。对于$K_n$，@thm:fctr-f-factor中的条件形式很简单。埃尔德什和加莱最早用其他方法发现了它。

::: theorem thm:fctr-erdos-gallai (埃尔德什和加莱) {lean="none: the Erdős-Gallai theorem is not in Mathlib; the proof is long"}
设$d_1 \ge d_2 \ge \dots \ge d_n \ge 0$为整数。它们是简单图的度数当且仅当$d_1 + \dots + d_n$为偶数，且对每个$k = 1, \dots, n$
$$ \sum_{i \le k} d_i \le k(k - 1) + \sum_{i > k} \min(d_i, k) . $$
:::

必要性可以用计数说明。度数最大的$k$个顶点，两两之间最多有$k(k - 1)$个边端点。其余每个顶点$v_i$最多向它们连$\min(d_i, k)$条边。充分性来自@thm:fctr-f-factor中关于$K_n$的结论：令$S$为度数大的顶点，$T$为度数小的顶点。

序列$3, 3, 3, 1$的和为偶数，但当$k = 2$时，条件为$6 \le 2 + 2 + 1$，这是错的。所以不存在以这些数为度数的简单图。事实上，三个度数为 3 的顶点各自都要与另外三个顶点全部相邻，于是最后一个顶点的度数也会是 3。

::: check chk:fctr-f-factor
1. 当$G$是彼得森图且$f(v) = 1$对所有$v$成立时，$G_f$有多少个顶点？
2. 当$f(v) = \deg_G(v)$对所有$v$成立时，$G_f$是什么？它给出的是哪个$f$-因子？
3. $4, 4, 4, 1, 1$是否是简单图的度序列？
:::
