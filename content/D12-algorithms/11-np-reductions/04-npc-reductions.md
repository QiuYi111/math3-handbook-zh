---
title: 多项式时间归约
---

## 归约

归约用另一个问题的算法解决一个问题。第9章将二分图匹配归约到最大流。本章使用最简单的归约形式：保持答案不变的实例转换。

::: definition def:npc-reduction (多项式时间归约)
从决策问题$A$到决策问题$B$的**多项式时间归约**是一个由机器在多项式时间内计算的函数$f: \{0, 1\}^* \to \{0, 1\}^*$，使得对所有$x$，
$$
x \in A \iff f(x) \in B .
$$
若存在这样的归约，记作$A \le_p B$。
:::

::: lean def:npc-reduction
:::

@fig:npc-reduction给出了定义。要证明$f$是归约，需要说明三件事：$f$在多项式时间内完成；“是”实例映射到“是”实例；“否”实例映射到“否”实例。最后一点通常用逆否形式证明：若$f(x) \in B$，则$x \in A$。归约不需要知道是否$x \in A$，它只构造出$f(x)$。

::: figure fig:npc-reduction {fig=d12-npc-reduction width=0.85}
一个从$A$到$B$的归约$f$。它把$A$的每个“是”实例映射到$B$的一个“是”实例（阴影部分），每个“否”实例映射到一个“否”实例。它不必是一一对应或满射。
:::

$A \le_p B$指出$A$在多项式范围内不比$B$难。以下两条规则使这一结论精确成立。

::: theorem thm:npc-reduction-transitive (归约可复合) {lean="none: the proof composes two machines, and Mathlib has no composition of machines with several stacks"}
如果$A \le_p B$和$B \le_p C$，那么$A \le_p C$。
:::

::: proof
设$f$和$g$是这两个归约，它们在长度为$n$的输入上分别至多用$p(n)$步和$q(n)$步计算完成，对应的多项式$p$和$q$的系数非负。机器每步至多写一个符号，因此$|f(x)| \le |x| + p(|x|)$。先运行第一台机器，再运行第二台，就得到$g(f(x))$。这至多需要$p(n) + q(n + p(n))$步，是$n = |x|$的多项式。并且$x \in A \iff f(x) \in B \iff g(f(x)) \in C$。
:::

::: proposition prop:npc-p-closed (P 和 NP 对归约封闭) {lean="none: the proof composes two machines, and Mathlib has no composition of machines with several stacks"}
设 $A \le_p B$。若 $B \in \mathrm{P}$，则 $A \in \mathrm{P}$。若 $B \in \mathrm{NP}$，则 $A \in \mathrm{NP}$。
:::

::: proof
设$f$为归约。若有一台机器能在多项式时间内判定$B$，那么计算$f(x)$并把它输入这台机器，就能判定$A$，所需时间不超过@thm:npc-reduction-transitive的证明所给的时间界。若$V$和$p$构成$B$的验证器，就设$V'(x, y) = V(f(x), y)$，所用多项式为$p'(n) = p(n + r(n))$，其中$r$界定了$f$的运行时间，且两个多项式的系数都非负。那么，$x \in A$当且仅当$f(x) \in B$，也当且仅当存在某个满足$|y| \le p(|f(x)|) \le p'(|x|)$的$y$，使得$V(f(x), y) = 1$。
:::

所以，如果$A \le_p B$且$A$不属于 P，那么$B$也不属于 P。归约把困难性向前传递，把算法向后传递。

## 独立集、团和覆盖

最初的归约来自 D1。一个顶点集合$S$在$G$中是独立的，是指其中任意两个顶点都不相邻。在补图$\overline G$中，两个不同顶点相邻，当且仅当它们在$G$中不相邻（@def:complement-graph）。因此，$S$在$G$中是独立的，当且仅当$S$是$\overline G$的一个团。

::: proposition prop:npc-independent-clique (独立集和团)
映射$(G, k) \mapsto (\overline G, k)$是独立集问题到团问题的多项式时间归约，也是团问题到独立集问题的多项式时间归约。
:::

::: proof
由以上说明，$G$有一个$k$个顶点的独立集，当且仅当$\overline G$有一个$k$个顶点的团。补图的补图是$G$，所以交换两者角色后结论仍然成立。把邻接矩阵对角线以外的元素取反，需要$O(n^2)$步。
:::

::: lean prop:npc-independent-clique
:::

@fig:npc-complement给出了一个例子。扩充这张图的 Go 函数只有一行。

::: figure fig:npc-complement {fig=d12-npc-complement width=0.8}
左：图$G$，即带一条弦的 6 圈，以及独立集$\{0, 2, 4\}$。右：补图$\overline G$，同一个集合在其中是一个三角形。两者都是各自类型中最大的，大小都是 3。
:::

```go file=examples/D12/np/reduce.go region=reduce-independent-clique
return g.Complement(), k
```

$G$的一个顶点覆盖是一个顶点集合$C$，它与每条边都相交（@def:vertex-cover）。令 VERTEX-COVER 为所有数对$(G, k)$组成的集合，其中$G$有一个至多含$k$个顶点的顶点覆盖。

::: proposition prop:npc-cover-independent (顶点覆盖与独立集)
$G$的顶点集合$S$是独立的，当且仅当$V \setminus S$是顶点覆盖。因此，$(G, k) \mapsto (G, n - k)$是从 INDEPENDENT-SET 到 VERTEX-COVER 的多项式时间归约，反过来也成立，其中$n$是顶点数。
:::

::: proof
$S$是独立的，当且仅当没有边两端都在$S$中，也就是说，每条边至少有一个端点在$V \setminus S$中。因此，$G$有一个$k$个顶点的独立集，当且仅当它有一个$n - k$个顶点的顶点覆盖。顶点更少的覆盖可以通过添加顶点变得更大，所以“至多$n - k$”给出相同的答案。该映射计算$n - k$，并复制$G$。
:::

::: lean prop:npc-cover-independent
:::

这些测试通过遍历所有子集，对最多有6个顶点的所有图验证了两个命题。

## 哈密顿路径与哈密顿回路

$G$的哈密顿路径是经过每个顶点一次的路径。令 HAM-PATH 为具有这种路径的图的集合。路径就是删去闭合边后的环，因此可以加一个新顶点把路径闭合起来。

::: proposition prop:npc-path-cycle (哈密顿路径与哈密顿回路) {lean="none: the proof turns a Hamiltonian path into a cycle through the new vertex and back, and it is long"}
设图$G$有$n \ge 2$个顶点，令$G^+$为在$G$上添加一个新顶点$z$并把它与$G$的所有顶点相连所得的图。那么，$G$有哈密顿路径，当且仅当$G^+$有哈密顿回路。因此 HAM-PATH $\le_p$ HAM-CYCLE。
:::

::: proof
如果$v_1, \dots, v_n$是$G$的一个哈密顿路径，那么$z, v_1, \dots, v_n, z$是$G^+$的一个哈密顿回路，因为$z$与$v_1$相邻，也与$v_n$相邻。它有$n + 1 \ge 3$个顶点。反之，一个$G^+$的哈密顿回路经过$z$一次，正如$\dots, v_1, z, v_n, \dots$所示。移除$z$及其两条边后，剩下的是一条经过$G$所有顶点的路径，且仅包含$G$的边。

在归约中，当$n \ge 2$时，令$f(G) = G^+$。顶点数至多为 1 的图有哈密顿路径——空路径或那个单独的顶点——而$f$把它映到一个固定的“是”实例，即三角形。构造$G^+$需$O(n^2)$步。
:::

```go file=examples/D12/np/reduce.go region=reduce-path-cycle
n := len(g)
h := NewGraph(n+1, nil)
for u := 0; u < n; u++ {
    copy(h[u], g[u])
    h[u][n], h[n][u] = true, true // the new vertex n sees every vertex
}
return h
```

@fig:npc-path-cycle展示了该构造。反方向的归约，即从回路到路径的归约，也存在，但需要更细致地处理。第 12 章证明这两个问题都是 NP 完全的，之后它们就通过@thm:npc-complete-in-p互相归约。

::: figure fig:npc-path-cycle {fig=d12-npc-path-cycle width=0.7}
一个顶点为 0 到 4 的图$G$，其哈密顿路径 0, 1, 2, 3, 4 用强调色标出。顶点 0 只有一个邻点，因此$G$没有哈密顿回路。新顶点$z$用虚线与所有顶点相连，边$z0$和$z4$把这条路径闭合为$G^+$的一条哈密顿回路。
:::

::: check chk:npc-reductions
1. @prop:npc-independent-clique的约简对完全图$K_4$和$k = 2$会产生什么结果？答案是肯定的吗？
2. 一个图有 10 个顶点，其最大的独立集有 4 个顶点。它的最小顶点覆盖的大小是多少？
3. 为何@prop:npc-path-cycle在仅含一个顶点的图中，缺少特殊情形时会失效？
:::
