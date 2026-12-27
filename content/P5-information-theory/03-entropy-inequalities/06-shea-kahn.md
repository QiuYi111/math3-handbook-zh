---
title: 正则二部图中的独立集
---

一个图的独立集是其中没有边连接的顶点集合（@def:col-clique-independent）。空集是一个独立集。一个图可以有多少个独立集？

设每个顶点都有 $d$ 个邻点。@fig:shea-cube 的立方体有 8 个顶点和 $d = 3$。一个程序找出 35 个独立集。图 $K_{3,3}$ 只有 6 个顶点。它的独立集是某一部的子集，所以共有 $8 + 8 - 1 = 15$ 个，因为空集同时属于两部。顶点数不同的两个图需要一个共同的度量标准。对于 $N$ 个顶点，我们比较 $i(G)^{1/N}$，其中 $i(G)$ 是独立集的个数。对立方体这是 $35^{1/8} = 1.560$，对 $K_{3,3}$ 这是 $15^{1/6} = 1.570$。

不相交并集的计数相乘：并集的独立集相当于在每个部分各选一个独立集。所以，测度$i(G)^{1/N}$对单个块$K_{d,d}$和许多这样的块的并集是相同的。下一个定理说明，没有正则二部图能比这些块更好。

::: theorem thm:shea-kahn (正则二部图中的独立集) {lean="none: not in Mathlib"}
设 $d \ge 1$，设 $G$ 是一个有 $N$ 个顶点的二部图，每个顶点的度都是 $d$。则
$$ i(G) \le \left( 2^{d+1} - 1 \right)^{N/(2d)} . $$ {#eq:shea-kahn}
当 $G$ 是若干个图 $K_{d,d}$ 的不相交并集时，等号成立。
:::

这是**卡恩关于独立集的界**。证明的思路是分两步揭示一个随机独立集 $I$，先揭示一部，再揭示另一部。

::: proof
设 $A$ 和 $B$ 为两部。从两部数边得到 $d |A| = d |B|$，所以 $|A| = |B| = \frac N2$。设 $I$ 为一个均匀随机的独立集。我们把 $I \cap A$ 看作一串比特，对每个 $a \in A$ 记录是否 $a \in I$，对 $B$ 也照此记录。集合 $I$ 由 $I \cap A$ 和 $I \cap B$ 确定。所以
$$ \log i(G) = H(I) = H(I \cap A) + H(I \cap B \mid I \cap A) . $$ {#eq:shea-two-sides}

*第一部 $A$。* 对 $v \in B$，邻域 $N(v)$ 是 $A$ 的子集，有 $d$ 个元素。每个 $a \in A$ 恰好属于其中 $d$ 个集合，每个邻点对应一个。由 Shearer 不等式得
$$ H(I \cap A) \le \frac1d \sum_{v \in B} H(I \cap N(v)) . $$
设 $q_v = \mathbb{P}(I \cap N(v) = \emptyset)$，设 $E$ 是指示 $I \cap N(v)$ 是否为空的比特。$E$ 是 $I \cap N(v)$ 的函数，所以由链式法则得 $H(I \cap N(v)) = H(E) + H(I \cap N(v) \mid E)$。如果集合为空，就不需要再知道什么。如果非空，它是 $2^d - 1$ 个集合之一。所以
$$ H(I \cap N(v)) \le h(q_v) + (1 - q_v) \log(2^d - 1) . $$
这同样适用于$q_v = 0$和$q_v = 1$。对于$d = 1$，最后一个对数是 0。

*第二部 $B$。* 由条件次可加性，$H(I \cap B \mid I \cap A)$ 不超过对 $v \in B$ 求和的条件于 $I \cap A$ 的比特“$v \in I$”的熵。这个熵是 $I \cap A$ 取值为 $J$ 时的平均。如果 $J$ 含有一个 $v$ 的邻点，则 $v \notin I$ 必然成立，熵为 0。如果 $J \cap N(v) = \emptyset$，一个比特的熵至多为 1。第二种情况发生的概率为 $q_v$。所以 $H(I \cap B \mid I \cap A) \le \sum_{v \in B} q_v$。

*两部。* 把两个界代入 @eq:shea-two-sides，并写出 $q_v = \frac1d \, q_v \log 2^d$：
$$ \log i(G) \le \frac1d \sum_{v \in B} \left( h(q_v) + q_v \log 2^d + (1 - q_v) \log(2^d - 1) \right) . $$ {#eq:shea-kahn-sum}
设 $M = 2^d + (2^d - 1) = 2^{d+1} - 1$。对分布 $(q_v, 1 - q_v)$ 和信念 $(\frac{2^d}M, \frac{2^d - 1}M)$，吉布斯不等式（@lem:entr-gibbs）说明
$$ h(q_v) \le q_v \log \frac M{2^d} + (1 - q_v) \log \frac M{2^d - 1} . $$
所以 @eq:shea-kahn-sum 中每个括号至多为 $\log M$。和中共有 $\frac N2$ 项，且 $\log i(G) \le \frac N{2d} \log(2^{d+1} - 1)$。

*取等条件。* $K_{d,d}$ 的独立集是某一部的子集，共 $2^d + 2^d - 1$ 个。$k$ 个这样的图的不相交并集有 $N = 2dk$ 个顶点和 $(2^{d+1} - 1)^k$ 个独立集，且 $k = \frac N{2d}$。
:::

@fig:shea-kahn 展示了在一个顶点处的两种情况。顶点 $v \in B$ 对第二步的熵有用，仅当它的邻域为空；此时第一步已在 $v$ 处损失了熵。数 $q_v$ 说明两步如何分配熵，而吉布斯不等式给出了最佳分配。

::: figure fig:shea-kahn {fig=p5-shea-kahn width=1.0 panels=2}
在 $A$ 中的一个顶点 $v \in B$ 及其 $d = 3$ 个邻点。左图：没有邻点在 $I$ 中，其概率为 $q_v$。此时 $v$ 不受约束，至多有一个比特的熵。右图：至少一个邻点在 $I$ 中。此时 $v$ 不在 $I$ 中，邻域至多有 $2^3 - 1 = 7$ 种取值。
:::

::: example ex:shea-kahn-numbers (两个图)
6-环有 $d = 2$ 和 $N = 6$。上界为 $7^{3/2} = 18.52$，程序数出 18 个独立集。立方体有 $d = 3$ 和 $N = 8$，上界为 $15^{4/3} = 36.99$，而实际是 35。

立方体在哪里损失？如果 $I \cap N(v)$ 为空，顶点 $v$ 不受约束，而 $I$ 的其余部分是三条射线的星图的任意独立集。这样的集合有 $2^3 + 1 = 9$ 个。这给出了 35 个集合中的 $2 \cdot (2^3 + 1) = 18$ 个。所以 $q_v = \frac{18}{35} = 0.514$，接近最佳值 $\frac8{15} = 0.533$。两步的熵分别是 $H(I \cap A) = 3.072$ 和 $H(I \cap B \mid I \cap A) = 2.057$，合起来是 $\log 35 = 5.129$。第二步正好是 $4 q_v$，因为每个不受约束的顶点都是一个公平比特。Shearer 不等式把第一步限制在 3.131。对非空集合 $I \cap N(v)$，用 $\log 7$ 的界可将其提高到 3.151。所以几乎全部损失都在第一步。
:::

函数 `IndependentSets` 按一个顶点 $v$ 处的选择来计数：要么 $v$ 不在集合中，要么它在，此时它的邻点都不在。数 `free` 对每个顶点各有一个比特，表示该顶点是否仍未确定。

```go file=examples/P5/shearer/shearer.go region=independent
// IndependentSets counts the independent subsets of the set free, where
// near[v] is the neighbourhood of the vertex v. The empty set counts.
func IndependentSets(near []uint32, free uint32) int {
    if free == 0 {
        return 1
    }
    v := bits.TrailingZeros32(free)
    free &^= 1 << v
    return IndependentSets(near, free) + IndependentSets(near, free&^near[v])
}
```

## 具有奇数环的正则图

这个界对非二部的正则图也成立吗？证明的第一步用到了两部。对 $K_4$，取 $d = 3$，这个数为 $5$，界为 $15^{2/3} = 6.08$。对 $C_5$，二者分别是 11 和 $7^{5/4} = 11.39$。Noga Alon 和 Jeff Kahn 提出了这个问题，Yufei Zhao 在 2010 年证明了答案是肯定的。

::: theorem thm:shea-zhao (正则图中的独立集：陈述) {lean="none: not in Mathlib"}
设$d \ge 1$，设$G$是一个有$N$个顶点的图，其中每个顶点的度为$d$。则$i(G) \le (2^{d+1} - 1)^{N/(2d)}$。
:::

Zhao 的证明 [@zhao2010] 没有重复熵论证。它把 $G$ 与一个二部图作比较，这个二部图把 $G$ 的每个顶点都取了两份副本。@exr:shea-zhao 通过这个证明来引导。

::: check chk:shea-kahn
1. 直接检验@thm:shea-kahn中的$d = 1$情况。
2. 对于 $G = K_{d,d}$，$q_v$ 是什么？为什么证明的每一步都取等号？
3. 证明对集合 $N(v)$（其中 $v \in B$）使用了 Shearer 不等式。对于 $H(I \cap A)$，次可加性会给出什么？由此得到关于 $i(G)$ 的哪个界？
:::
