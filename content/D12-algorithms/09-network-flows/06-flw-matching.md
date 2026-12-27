---
title: 用流求匹配
---

五名工人申请五份工作，每名工人只会做其中一部分工作。在每份工作至多一人做的情况下，最多有多少名工人能得到工作？D1 用增广路径解决了这个问题（@alg:bipartite-matching）。用流可以再次解决它，而最大流最小割定理随后只需几行就能给出柯尼希定理和霍尔定理。

## 二分图的网络

设$G$为二分图，两部分为$U$和$W$，边集为$E$。构造网络$N_G$，其顶点为$U \cup W$加上两个新顶点$s$和$t$。它有如下弧：

- 每个$u \in U$对应一个容量为 1 的$(s, u)$；
- 对每条边$uw \in E$都有容量为 1 的$(u, w)$，其中$u \in U$且$w \in W$；
- $w \in W$对应一个容量为 1 的$(w, t)$。

@fig:flw-matching展示了一个图对应的网络：每侧有五个顶点，共有九条边。

::: figure fig:flw-matching {fig=d12-flw-matching width=0.9}
二部图$\{u_1, \dots, u_5\}$和$\{v_1, \dots, v_5\}$的网络，共有九条边，所有弧的容量都是 1。四条边$u_1 v_2$、$u_2 v_1$、$u_3 v_3$、$u_5 v_4$用强调色标出，它们构成一个最大匹配；流量为 1 的弧也用同一颜色。顶点$u_2$和$u_4$只有一个邻点$v_1$，所以没有一个匹配能同时覆盖它们。
:::

::: theorem thm:flw-bipartite-matching (匹配是整数流) {lean="none: the proof needs integral maximum flows, which this library has not stated yet"}
$G$的最大匹配的边数等于$N_G$中最大流的流量值。如果$f$是一个整数最大流，那么满足$f(u, w) = 1$的边$uw$构成一个最大匹配。福特-富尔克森方法在$O(n(n + m))$步内找到它，其中$G$有$n$个顶点和$m$条边。
:::

::: proof
设$M$是一个匹配。对每条边$uw \in M$，沿$s, u, w, t$发送一个单位。由于$M$的边没有公共端点，每条弧接收的单位不超过 1，因此这是一个值为$|M|$的流。

反过来，设$f$是一个整数流，即每条弧上的流量为 0 或 1。顶点$u \in U$沿$(s, u)$接收的量不超过 1，因此它沿$(u, w)$发送量为 1 的弧至多一条。同样，顶点$w \in W$沿$(w, t)$发送的量不超过 1，因此它沿$(u, w)$接收量为 1 的弧至多一条。于是满足$f(u, w) = 1$的边$uw$没有公共端点，构成一个匹配$M$。对割$S = \{s\} \cup U$应用@lem:flw-cut-flow。没有弧从$T$指向$S$，而从$S$到$T$的弧正是弧$(u, w)$。因此$|f| = f(S, T) = |M|$。

由@thm:flw-integrality可知，存在一个整数最大流，且该方法能找到它。它的匹配大小等于最大流的流量；由第一部分可知，没有更大的匹配。流量值至多为$|U| \le n$，所以至多增广$n$次，每次需要$O(n + m)$步。
:::

::: algorithm alg:flw-bipartite-matching (用流求二部图匹配)
输入：一个二部图$G$，其两部分是$U$和$W$。

1. 构建网络 $N_G$
2. 用@alg:flw-edmonds-karp在$N_G$中求整数最大流$f$
3. 返回满足$f(u, w) = 1$的边$uw$
:::

Go 函数`BipartiteMatching`给左顶点$0, \dots, n_l - 1$、右顶点$n_l, \dots, n_l + n_r - 1$编号，然后加上$s$和$t$。它记住每条边所对应弧的编号，最后读取该弧上的流量。

```go file=examples/D12/flow/matching.go region=bipartite-matching
s, t := nl+nr, nl+nr+1
g := New(nl + nr + 2)
for u := range nl {
    g.AddArc(s, u, 1)
}
for v := range nr {
    g.AddArc(nl+v, t, 1)
}
idx := make([]int, len(edges))
for k, e := range edges {
    idx[k] = g.AddArc(e[0], nl+e[1], 1) // each edge becomes an arc from left to right
}
EdmondsKarp(g, s, t)
var m [][2]int
for k, e := range edges {
    if g.Arcs[idx[k]].Flow == 1 { // the arcs with flow 1 form the matching
        m = append(m, e)
    }
}
return m
```

测试`TestBipartiteMatching`在每侧至多 6 个顶点的随机二部图上，把结果大小与枚举所有边子集的搜索结果进行比较。

$N_f$中的增广路径是指D1（@def:augmenting-path）意义下的匹配的增广路径。它从$s$出发，到达一个$u$顶点，该顶点不被$M$中的任何边覆盖，并从一个$w$顶点到达$t$，该顶点不被$M$中的任何边覆盖。在中间部分，它沿着不在$M$中的边向前走，从$U$到$W$，再沿着$M$中的边向后走，从$W$到$U$。因此，D1的方法就是$N_G$上的福特-富尔克森方法。

## Kőnig 定理与 Hall 定理

$N_G$的最小割给出一个最小顶点覆盖（@def:vertex-cover）。如果弧$(u, w)$的容量大于$|U|$（例如$n + 1$），证明会更简洁。这不改变@thm:flw-bipartite-matching证明中的流，因为顶点$u$接收的量仍不超过 1，流量保持不变。

::: proposition prop:flw-konig (Kőnig 定理) {lean="none: the proof needs integral maximum flows, which this library has not stated yet"}
在二部图中，最大匹配的大小等于最小顶点覆盖的大小。
:::

::: proof
每条匹配边$M$都需要一个独立的顶点在覆盖集$C$中，因为没有顶点能同时覆盖$M$中的两条边。所以$|M| \le |C|$。

给弧$(u, w)$赋容量$n + 1$，设$(S, T)$是$N_G$的最小割。割$S = \{s\}$的容量为$|U| \le n$，所以$(S, T)$没有前向弧$(u, w)$。令$C = (U \cap T) \cup (W \cap S)$。它的前向弧是满足$u \in U \cap T$的弧$(s, u)$和满足$w \in W \cap S$的弧$(w, t)$，因此$c(S, T) = |C|$。集合$C$是顶点覆盖。如果边$uw$满足$u \notin C$且$w \notin C$，则$u \in S$且$w \in T$成立，这条边对应的弧就会是该割的前向弧。由@thm:flw-max-flow-min-cut和@thm:flw-bipartite-matching，最大匹配的大小等于$c(S, T) = |C|$。
:::

这就是 D1 中的定理（@thm:konig），现在看成最大流最小割的特例。在@fig:flw-matching中，最小割为$S = \{s, u_2, u_4, v_1\}$，它给出大小等于 4 的覆盖$\{u_1, u_3, u_5, v_1\}$。对集合$X \subseteq U$，令$N(X)$为$W$中与$X$有邻点的顶点集合。Hall 条件可由同一个割得出。

::: proposition prop:flw-hall (Hall 定理)
一个部分为$U$、另一部分为$W$的二部图，当且仅当对每个$X \subseteq U$都有$|N(X)| \ge |X|$时，才存在一个覆盖$U$的匹配。
:::

::: proof
如果匹配覆盖$U$，它就$X$映到$N(X)$的$|X|$个不同顶点。反过来，假设没有匹配覆盖$U$。那么在弧$(u, w)$上容量为$n + 1$的$N_G$的最大流，其值小于$|U|$。设$(S, T)$是最小割，于是$c(S, T) < |U|$，并令$X = U \cap S$。该割没有前向弧$(u, w)$，所以$N(X) \subseteq W \cap S$。因此
$$|U| > c(S, T) = |U \setminus X| + |W \cap S| \ge |U| - |X| + |N(X)|,$$
且$|N(X)| < |X|$。
:::

::: lean prop:flw-hall
:::

在@fig:flw-matching中，集合$X = \{u_2, u_4\}$满足$N(X) = \{v_1\}$，所以没有匹配能覆盖全部五个左顶点，最大匹配的大小为 4。@sec:flw-lean把霍尔定理表述为 Mathlib 的形式。

## 更快的匹配

当每个顶点都有一条边时，@thm:flw-bipartite-matching给出$O(nm)$步。J. E. Hopcroft 和 R. M. Karp 找到了一个需要$O(m \sqrt{n})$步的算法[@hopcroft1973]。每一轮中，它沿着一组没有公共端点的最短增广路径增广，这些路径的数量取到最大，并且$O(\sqrt{n})$轮就够了。用流的语言来说，这就是$N_G$上的 Dinitz 算法：一轮就是一个阶段，一个阶段中的路径构成一个阻塞流。

::: check chk:flw-matching
1. 在@fig:flw-matching中，给出另一个最大匹配，并验证覆盖$\{u_1, u_3, u_5, v_1\}$覆盖全部九条边。
2. 为何@prop:flw-konig的证明需要弧$(u, w)$上的大容量？
3. 将边 $u_4 v_5$ 添加到图 @fig:flw-matching 中。现在存在完美匹配吗？
:::
