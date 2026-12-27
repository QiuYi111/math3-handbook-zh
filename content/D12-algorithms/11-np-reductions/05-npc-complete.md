---
title: NP 难和 NP 完全问题
---

## NP中的最难问题

每一个NP问题都能归约到的问题，其难度至少等于所有这些问题的难度。

::: definition def:npc-complete (NP-hard 和 NP-complete)
如果对每个$A \in \mathrm{NP}$都有$A \le_p B$，则称决策问题$B$是 **NP 难**的。如果它是 NP 难的，并且$B \in \mathrm{NP}$，则称它是 **NP 完全**的。
:::

::: lean def:npc-complete
:::

NP 难问题不必属于 NP。停机问题，即在给定输入上会停机的机器的集合，是 NP 难的，而且根本不可判定（@exr:npc-halting）。这个词也用于非决策问题：如果一个优化问题的解再加上多项式时间的工作就能判定一个 NP 难问题，那么这个优化问题就是 NP 难的。在这种意义下，第 8 章的旅行商问题是 NP 难的。

::: theorem thm:npc-complete-in-p (P 中的一个 NP 完全问题) {lean="none: this library has only part 3, not the claim that P equals NP when one NP-complete problem is in P"}
设$B$是NP完全的。

1. 如果$B \in \mathrm{P}$，那么$\mathrm{P} = \mathrm{NP}$。
2. 如果$B \le_p C$且$C \in \mathrm{NP}$，那么$C$是 NP 完全的。
3. 任何两个NP完全问题都可以相互归约。
:::

::: proof
1. 设$A \in \mathrm{NP}$。那么$A \le_p B$，且$B \in \mathrm{P}$，于是由@prop:npc-p-closed得$A \in \mathrm{P}$。因此$\mathrm{NP} \subseteq \mathrm{P}$，而@thm:npc-p-in-np给出了另一个包含关系。
2. 对$A \in \mathrm{NP}$，由$A \le_p B$和$B \le_p C$，根据@thm:npc-reduction-transitive得$A \le_p C$。所以$C$是 NP 难的，且它属于 NP。
3. 两者都在 NP 中，并且另一个是 NP 难的。
:::

所以，NP 完全问题同进同退。如果其中有一个有多项式时间算法，那么 NP 中的所有问题都有。如果其中一个没有，那么它们都没有。经过几十年的努力，这样的算法仍未找到，这就是 NP 完全性证明的实际意义：它是不会找到快速精确算法的有力证据。

## NP 完全性证明的流程

@thm:npc-complete-in-p的第二部分给出了方法。要证明问题$C$是 NP 完全的：

1. 通过证书和验证器，证明$C \in \mathrm{NP}$。
2. 选择一个已知是NP完全的问题$B$。
3. 给出从一个从$B$的实例到$C$的实例的函数$f$，并证明它能在多项式时间内由一台机器计算出来。
4. 证明$B$的一个“是”实例$x$给出$C$的一个“是”实例$f(x)$。
5. 证明$C$的一个“是”实例$f(x)$来自$B$的一个“是”实例$x$。

方向很重要。已知问题$B$归约到新问题$C$，而不是反过来。从$C$到$B$的归约只证明$C$不比$B$更难。这个方法需要一个初始的 NP 完全问题，它必须从定义出发证明是 NP 完全的。S. A. Cook 在 1971 年证明了布尔公式可满足性问题满足这一点 [@cook1971]，L. A. Levin 在苏联独立地得到了同样的结果，并于 1973 年发表 [@levin1973]。随后 R. M. Karp 在 1972 年通过一连串归约证明了 21 个问题是 NP 完全的 [@karp1972]，其中包括 CLIQUE、VERTEX-COVER、HAM-CYCLE 和 SUBSET-SUM 的一种形式。第 12 章沿着这条路径展开。

由@prop:npc-independent-clique和@prop:npc-cover-independent可知，CLIQUE、INDEPENDENT-SET 和 VERTEX-COVER 在归约下等价，而且三者都属于 NP。其中一个是 NP 完全的，另外两个也就是。

## 搜索归约到判定

一个决策问题仅询问是否存在一个团。一个能回答“是”或“否”的算法，通过再问几个问题，也能找到这个团。

::: algorithm alg:npc-search-clique (用判定过程寻找团)
输入：图$G$，顶点为$1, \dots, n$，一个数$k \ge 2$，以及一个过程$D(H, k)$，它判定$H$是否有$k$个顶点的团。

1. 如果$D(G, k)$为假：返回“none”
2. 设 $H = G$
3. 对$v = 1, \dots, n$：
4. $\quad$令$H'$为从$H$中删除$v$处所有边后得到的图
5. 若$D(H', k)$为真，则$\quad$：令$H = H'$
6. 返回在$H$中有边的顶点
:::

```go file=examples/D12/np/reduce.go region=search-clique
if !decide(g, k) {
    return nil
}
h := NewGraph(len(g), nil)
for u := range g {
    copy(h[u], g[u])
}
for v := range h { // try to delete v: remove all its edges
    row := append([]bool(nil), h[v]...)
    for u := range h {
        h[v][u], h[u][v] = false, false
    }
    if !decide(h, k) { // v is needed: put its edges back
        for u := range h {
            h[v][u], h[u][v] = row[u], row[u]
        }
    }
}
var c []int // the vertices that still have an edge form a k-clique
for v := range h {
    for u := range h {
        if h[v][u] {
            c = append(c, v)
            break
        }
    }
}
return c
```

::: theorem thm:npc-search-decision (团的搜索归约到判定) {lean="none: the statement counts the calls to a decision procedure, and this library has no model of such calls yet"}
@alg:npc-search-clique最多调用$n + 1$次$D$。如果$G$有$k$个顶点的团，它就返回一个。因此，如果 CLIQUE 属于 P，就能在多项式时间内找到$k$个顶点的团。
:::

::: proof
电话呼叫在第1条线上一个，在每条$v$上一个。假设$G$有一个大小为$k$的团。循环保持$H$有一个团的不变性，因为$H$仅被改变为一个$H'$，而$D$曾对它表示同意。设$H_{\text{end}}$为最终图，$K$是其中的一个大小为$k$的团。

设$v$是$H_{\text{end}}$中有边的顶点，设$H_v$是尝试$v$时的图。在$v$处，这些边得以保留，所以$D(H_v', k)$为假：$H_v$的每个大小为$k$的团都包含$v$。循环只删除边，所以$H_{\text{end}} \subseteq H_v$，且$K$是$H_v$的一个团。因此$v \in K$。反之，$K$的每个顶点在$K$中都有边，因为$k \ge 2$。所以，在$H_{\text{end}}$中有边的顶点恰好是$K$中的顶点。

如果$D$在多项式时间内运行，整个算法也将在多项式时间内完成，因为它对相同规模的图进行了$n + 1$次调用，且每次删除操作需要$O(n)$步。
:::

@fig:npc-search展示了运行过程。本章的其他问题也适用同样的思路：逐个固定证书的一部分，然后询问其余部分是否仍能完成。@exr:npc-search-ham将其应用于哈密顿环问题。对于NP完全问题，搜索与决策在多项式时间内是等价的。

::: figure fig:npc-search {fig=d12-npc-search width=1.0}
在包含三角形 012 和 345 的图上运行@alg:npc-search-clique，其中$k = 3$。每个子图显示尝试强调色顶点后的图，被删除的边用虚线表示。删除 0、1 或 2 后会留下一个三角形，所以它们的边被删除；删除 3、4 或 5 则一个也不剩，所以这些边保留。最后一个子图显示团 345。
:::

::: check chk:npc-complete
1. 一个问题$C$满足$C \le_p \text{CLIQUE}$。这对$C$说明了什么？
2. 在@fig:npc-search中，对$D$的哪些调用回答“否”？在同一张图上，算法对$k = 2$返回什么？
3. 修改@alg:npc-search-clique，使其在知道大小后，用$O(n)$次对$D$的调用找出一个最大团。
:::
