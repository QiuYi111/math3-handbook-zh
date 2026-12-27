---
title: 强连通性
---

在图中，$u$可达$v$当且仅当$v$可达$u$。在有向图中，这不成立，连通性分裂成若干部分，这些部分之间只能单向到达。

## 强连通分量

::: definition def:dig-strongly-connected (强连通有向图)
如果每个顶点都能到达其他每个顶点，则有向图是**强连通**的，也称[强]{.idx}。
:::

::: lean def:dig-strongly-connected
:::

当$u$可达$v$且$v$可达$u$时，记作$u \sim v$。这个关系是自反的，也是对称的。它还是传递的，因为从$u$到$v$和从$v$到$w$的路径组成一条从$u$到$w$的途径，这条途径中包含一条路径。所以$\sim$是一个等价关系。

::: definition def:dig-strong-component (强连通分量)
有向图$D$的**强连通分量**，是由关系$\sim$的各个等价类在$D$中诱导出的子图。
:::

::: lean def:dig-strong-component
:::

每个强连通分量都是强连通的。一个类中的两个顶点之间的路径始终留在该类中，因为路径上的每个顶点都能到达两端，并且也能被两端所到达。不在任何有向环上的顶点构成一个单独的强连通分量。

::: definition def:dig-condensation (收缩)
有向图$D$的**收缩**，对$D$的每个强连通分量各有一个顶点。若$C \ne C'$，且$D$有一条从$C$的顶点到$C'$的顶点的弧，则从分量$C$到分量$C'$有一条弧。
:::

::: lean def:dig-condensation
:::

::: theorem thm:dig-condensation (收缩图是无环的)
每一个有向图的凝聚都是一个有向无环图。
:::

::: proof
假设收缩图有一个有向环$C_1, C_2, \dots, C_k, C_1$，其中$k \ge 2$。取$u \in C_1$和$v \in C_2$。从$C_1$到$C_2$的弧以及各分量内部的路径组成一条从$u$到$v$的途径。沿环继续走，得到一条从$v$回到$u$的途径。所以$u \sim v$，于是$C_1 = C_2$，矛盾。
:::

::: lean thm:dig-condensation
:::

所以每个有向图都可以看成由强连通分量构成的有向无环图，如@fig:dig-condensation所示。由@thm:dig-topological-order可知，收缩图有一个源分量，没有弧进入它；还有一个汇分量，没有弧离开它。有向图是强连通的，当且仅当它的收缩图只有一个顶点。

::: figure fig:dig-condensation {fig=d3-dig-condensation width=0.9}
左：一个有九个顶点的有向图，它的三个强连通分量已用阴影标出。右：它的收缩图，每个分量对应一个顶点。分量$A$是源，分量$C$是汇。
:::

## 塔扬算法

R. 塔扬在1972年发现，用一次深度优先搜索就能找出强连通分量[@tarjan1972]。对有向图做深度优先搜索的方法与 D1（@alg:dfs）相同，但只顺着弧从尾走到头。按搜索首次到达顶点的顺序给顶点$1, 2, \dots$编号，这个编号称为$\operatorname{index}(v)$。搜索还用一个栈存放已经到达、但还没有归入任何分量的顶点。

::: algorithm alg:dig-tarjan (强连通分量的深度优先搜索方法)
一个有向图 $D$。对于每个尚未访问的顶点 $v$，调用 $\operatorname{visit}(v)$：

1. 给$v$分配下一个索引，令$\operatorname{low}(v) = \operatorname{index}(v)$，把$v$压入栈
2. 对于每条弧 $vw$：若 $w$ 尚未到达，则调用 $\operatorname{visit}(w)$ 并设置 $\operatorname{low}(v) = \min(\operatorname{low}(v), \operatorname{low}(w))$；否则若 $w$ 在栈上，则设置 $\operatorname{low}(v) = \min(\operatorname{low}(v), \operatorname{index}(w))$
3. 若$\operatorname{low}(v) = \operatorname{index}(v)$：弹出栈顶元素直到$v$，并输出弹出的顶点，作为一个强连通分量
:::

$\operatorname{low}(v)$是：从$v$以下的顶点出发，沿一条弧走到栈上的顶点，搜索能看到的最小索引。搜索第一次到达强连通分量$C$的顶点时，会先到达其中的一个顶点，我们称它为$C$的[根]{.idx}。当$\operatorname{visit}(r)$为根$r$运行时，$C$中其余的每个顶点都可以从$r$出发，沿尚未到达的顶点到达。所以$C$的每个顶点都在$\operatorname{visit}(r)$中到达，并且是$r$在搜索树中的后代。

::: proposition prop:dig-tarjan (塔扬算法是正确的) {lean="none: a statement about Tarjan's algorithm, and Mathlib has no model of it"}
第3步恰好输出$D$的各个强连通分量。顶点$v$恰好在其$v$是所在分量的根时，作为该分量的最后一个顶点被弹出；与它一起弹出的顶点就是该分量的其余顶点。
:::

::: proof
我们按调用到达第3步的顺序进行归纳，并假设前面的调用已满足结论。那么栈上的每个顶点$u$都处在一个分量中，而这个分量的根所在的调用还没有结束。因为如果根的调用已经结束，它就会连同$u$一起弹出整个分量。

设$\operatorname{visit}(v)$到达第3步。先设$v$不是根，设$r$是它所在分量的根。从$v$到$r$的路径会离开$v$的子树，因为$r$比$v$先到达。设$xw$是第一条离开子树的弧。那么$w$比$v$先到达，因为从$x$第一次到达的顶点位于$x$之下。另外，$w$与$v$在同一分量中，因为$w$可达$r$。这个分量还没有输出，所以$w$在栈上。因此$\operatorname{low}(v) \le \operatorname{index}(w) < \operatorname{index}(v)$，第3步什么也不做。

现在设$v$是它所在分量$C$的根。假设弧$xw$中$x$在$v$之下，且终点是栈上的顶点$w$，并满足$\operatorname{index}(w) < \operatorname{index}(v)$。$w$所在分量的根$r'$在一个尚未结束的调用中，所以$r'$在树中高于$v$，并且$r'$可达$v$。另外，$v$可达$w$，$w$可达$r'$。所以$r'$在$C$中，这与$v$是根矛盾。因此$\operatorname{low}(v) = \operatorname{index}(v)$，第3步进行弹出。栈上位于$v$之上的顶点都是在$\operatorname{visit}(v)$中到达的。这样一个顶点$u$所在分量的根在一个尚未结束的调用中，所以它就是$v$，或者位于$v$之上。如果它位于$v$之上，它能到达$v$，而$v$能到达$u$，所以它在$C$中，这又是不可能的。所以弹出的顶点都在$C$中。反过来，$C$的每个顶点都在$\operatorname{visit}(v)$中到达，并且还没有输出，所以它和$v$一起被弹出。
:::

搜索对每条弧只查看一次，所以塔扬算法的时间与$n + m$成正比。它先输出汇分量：当$C$被弹出时，从$C$出发的弧所到达的每个分量都已经输出了。所以输出顺序的逆序是收缩图的一个拓扑序。在`examples/D3/digraph`中，函数`Strong`按输出顺序给分量编号。

```go file=examples/D3/digraph/digraph.go region=tarjan
var visit func(v int)
visit = func(v int) {
    t++
    index[v], low[v] = t, t
    stack = append(stack, v)
    onStack[v] = true
    for _, w := range out[v] {
        if index[w] == 0 {
            visit(w)
            low[v] = min(low[v], low[w])
        } else if onStack[w] { // w is in a component that is not finished
            low[v] = min(low[v], index[w])
        }
    }
    if low[v] == index[v] { // v is the first vertex of its component: pop the component
        for {
            w := stack[len(stack)-1]
            stack = stack[:len(stack)-1]
            onStack[w] = false
            comp[w] = k
            if w == v {
                break
            }
        }
        k++
    }
}
```

测试把结果与可达性作比较：$u$和$v$编号相同，当且仅当从$u$出发的搜索能到达$v$，且从$v$出发的搜索能到达$u$。

## 强定向

一个城镇的道路是双向的。我们能否将所有道路改为单向，但仍能从任意一处到达另一处？霍华德·E·罗宾斯于1939年回答了这个问题[@robbins1939]。

::: definition def:dig-strong-orientation (强定向)
图$G$的**强定向**，是$G$的一个强连通的定向（@def:lcol-orientation）。
:::

::: lean def:dig-strong-orientation
:::

::: theorem thm:dig-robbins (罗宾斯定理) {lean="none: the Digraph library of Mathlib has no walks and no strong connectivity"}
至少有兩個顶点的图有强定向，当且仅当它是2-边连通的。
:::

::: proof
设$G$有一个强定向$D$。那么$G$是连通的。设$uv$是一条边，在$D$中从$u$指向$v$。那么$D$有一条从$v$到$u$的有向路径，并且不用弧$uv$。所以$G - uv$仍然连通，$G$没有桥。

反过来，设$G$是2-边连通的。由@thm:kcon-closed-ears可知它有一个闭耳分解$P_0, P_1, \dots, P_k$，其中$P_0$是一个环。把$P_0$沿环定向。把后面的每个耳定向为从一端到另一端的有向路径，把每个闭耳沿它的环定向。设$H$是到目前为止已定向部分的并，并假设$H$是强连通的。一个从$a$到$b$的耳$P$会增加新的内部顶点。其中每个顶点都能沿$P$从$a$到达，也能沿$P$到达$b$，所以$H \cup P$是强连通的。在$a$处的闭耳也一样，此时$b = a$。最后$G$全部定向完毕，且这个定向是强连通的。
:::

@fig:dig-robbins展示了证明的实际过程。深度优先搜索给出了第二个证明和一个快速算法：把每条树边定向为背离根的方向，把其他每条边定向为指向根的方向。在`examples/D3/digraph`中，函数`Orient`就是这样做的，而@exr:dig-robbins-dfs要求给出证明。

::: figure fig:dig-robbins {fig=d3-dig-robbins width=0.8}
强定向是逐耳构建的。循环$P_0$被围绕，耳$P_1$从$a$到$b$作为有向路径，闭合耳$P_2$在$c$处围绕其循环。颜色标记了三个部分。
:::

::: check chk:dig-strong
1. 弧为 $12$、$23$、$31$、$34$、$45$、$54$ 和 $56$。求强连通分量及缩点图。
2. 一个有向图是强连通的，当且仅当对于任意一个顶点集 $X$，其中包含 $\varnothing \ne X \ne V$ 个顶点，总存在一条弧从该集合中离开 $X$。
3. 下列图形$K_4$、$K_{2,3}$和路径$P_4$中，哪些具有强定向？
:::
