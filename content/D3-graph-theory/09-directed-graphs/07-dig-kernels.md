---
title: 核与半核
---

第七章用核从列表中给图着色。回顾（@def:lcol-kernel）：有向图$D$的核是一个独立集$K$，使得$K$以外的每个顶点都有一条弧指向$K$。并非每个有向图都有核：长度为3的有向环就没有核。本节研究有向无环图中的核，并证明一种较弱形式的核总是存在。

## 无环图的核

一个集合$K$是核，当且仅当每个顶点$v$满足该规则。
$$ v \in K \iff \text{no arc goes from } v \text{ into } K . $$ {#eq:dig-kernel-rule}
事实上，从左到右的方向说明$K$是独立的，另一个方向说明每个在$K$之外的顶点都有一条弧指向$K$。

::: proposition prop:dig-acyclic-kernel (无环图有一个核) {lean="none: the Digraph library of Mathlib has no kernels and no cycles"}
每一个有向无环图都有且仅有一个核。
:::

::: proof
取一个拓扑序 $v_1, \dots, v_n$，由 @thm:dig-topological-order确定，因此每一条从 $v_i$出发、离开 $v_i$的弧都终止于后续的顶点。依次决定 $v_n, v_{n-1}, \dots, v_1$，由 @eq:dig-kernel-rule确定。当处理到 $v_i$时，所有从 $v_i$出发的弧的头端均已确定，因此规则决定了 $v_i \in K$。以这种方式构造出的集合在每个顶点上都满足该规则，所以它是一个核。每一个核都满足该规则，因此都是以相同方式构造的，且该核是唯一的。
:::

特别地，每个汇点都在核中。`examples/D3/digraph`中的函数`AcyclicKernel`按照这个证明来构造核。M. Richardson 于1953年把存在性部分推广到更大的一类图 [@richardson1953]。我们陈述他的定理，但不给出证明。@exr:dig-richardson-strong证明了强图的情形。

::: theorem thm:dig-richardson (理查森定理) {lean="none: Richardson's theorem is not in Mathlib; the proof is long"}
每个没有奇数长度有向环的有向图都有一个核。
:::

长度为3的有向环说明必须排除奇数环。在锦标赛图中，核就是单个顶点，并且每个其他顶点都有一条弧指向它，所以大多数锦标赛图没有核。

## 半核

一个核要求每个外部顶点在一步内到达$K$。如果我们允许两步，那么每个有向图都存在这样的集合。V. Chvátal 和 L. Lovász 在一篇一页的论文中证明了这一点[@chvatal1974]。

::: definition def:dig-semi-kernel (半核)
有向图$D$的**半核**是独立集$S$，使得$S$以外的每个顶点都沿一条长度至多为2的有向路径到达$S$。
:::

::: lean def:dig-semi-kernel
:::

每个核都是半核。Chvátal 和 Lovász 把弧反向使用，得到的是从$S$通向其他顶点的路径。这两种形式是同一个定理，分别用于$D$以及把所有弧反向后的$D$。

::: theorem thm:dig-semi-kernel (楚瓦特尔与洛瓦斯兹) {lean="none: Mathlib has no semi-kernels; the proof is long"}
每一个有向图都有一个半核。
:::

::: proof
我们对顶点数进行归纳。空图的半核为空。设$D$有顶点$x$。令$D'$为$D$去掉$x$，并去掉每个有弧$ux$指向$u$的顶点。由归纳假设，$D'$有半核$S'$。分两种情况。

情况1：没有弧从$x$指向$S'$。令$S = S' \cup \{x\}$。由于进入$x$的弧的尾不在$D'$中，没有弧从$S'$指向$x$。所以$S$是独立集。$D'$中的每个顶点至多走两步就能到达$S'$。每个被移除的顶点$u$都有弧$ux$指向$S$。

情况2：有弧从$x$指向某个顶点$y \in S'$。令$S = S'$。则$x$一步到达$S$，每个被移除的顶点$u$沿$u \to x \to y$走两步到达它。$D'$的顶点如前到达$S'$。

在两种情况下，$S$都是$D$的半核。
:::

归纳法是一种算法。取剩余的最小顶点$x$，移除$x$及其指向的弧尾至$x$，并重复此过程。然后决定所选顶点的顺序，从最后开始：$x$连接$S$，除非它有弧指向$S$。这就是`SemiKernel`在`examples/D3/digraph`中的体现。

```go file=examples/D3/digraph/digraph.go region=semikernel
gone := make([]bool, n)
var taken []int
for x := range n {
    if gone[x] {
        continue
    }
    taken = append(taken, x)
    gone[x] = true
    for _, u := range into[x] { // the vertices with an arc into x
        gone[u] = true
    }
}
in := make([]bool, n)
for i := len(taken) - 1; i >= 0; i-- {
    x := taken[i]
    // x joins S unless x has an arc into S; no arc of S enters x, since those tails were removed with x
    in[x] = !slices.ContainsFunc(out[x], func(w int) bool { return in[w] })
}
```

在竞赛图中，独立集只有一个顶点。所以半核是一个顶点$w$，其他每个顶点至多走两步就能到达它。把所有弧反向，$w$就变成一个至多走两步能到达其他每个顶点的顶点，即国王。所以@thm:dig-semi-kernel给出了“每个竞赛图都有国王”的第二个证明，只是它没有指出是哪个顶点。

::: check chk:dig-kernels
1. 求有向路径 $1 \to 2 \to 3 \to 4 \to 5$的核。
2. 求有向环 $1 \to 2 \to 3 \to 1$ 的半核。它是否唯一？
3. 为什么有顶点时，有向无环图的核不为空？
:::
