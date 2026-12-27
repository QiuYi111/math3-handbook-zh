---
title: 有向图与增广路径
---

格林的梅格尔定理证明很短，但没有说明怎样找这些路径。D1用增广路径求二分图的最大匹配（@alg:bipartite-matching）。同样的想法可以找不相交路径，并且对有向图最有效。

## 有向图

::: definition def:kcon-directed-graph (有向图)
**有向图** $D$ 是顶点集 $V(D)$（有限集）与弧集 $A(D)$，每条弧是一个由不同顶点组成的有序对 $(u, v)$，记作 $uv$。弧 $uv$ 从它的[尾]{.idx}$u$指向它的[头]{.idx}$v$。顶点$v$的**出度**$\deg^{+}(v)$是以$v$为尾的弧的条数，**入度**$\deg^{-}(v)$是以$v$为头的弧的条数。
:::

::: lean def:kcon-directed-graph
:::

每条弧有一个尾点和一个头点，所以
$$ \sum_{v} \deg^{+}(v) = \sum_{v} \deg^{-}(v) = \lvert A(D) \rvert , $$ {#eq:kcon-directed-handshake}
这就是握手引理的有向形式（@thm:handshake）。从$s$到$t$的[有向路径]{.idx}是一个互不相同的顶点序列$s = v_0, v_1, \dots, v_k = t$，其中每个$v_{i-1}v_i$都是一条弧。若两条有向路径没有公共弧，就称它们是[弧不相交]{.idx}的。

::: theorem thm:kcon-menger-directed (有向图的门格尔定理) {lean="none: needs directed paths and flows, and the Digraph library of Mathlib has no walks"}
设$s \ne t$为有向图$D$的顶点。从$s$到$t$的弧不相交的有向路径的最大数目，等于使从$s$到$t$不存在有向路径所需的最少弧数。此外，这个最小值由所有从$X$到$V(D) \setminus X$的弧构成的集合达到，其中$X$是包含$s$但不包含$t$的某个顶点集。
:::

其中一个不等式见第5节，另一个来自一个算法。

## 单位流与残差图

算法运行时，路径可能让出某条弧给另一条路径，所以算法只记录正在使用的弧的集合。从$s$到$t$的[单位流]{.idx}是弧集$F$，使得除$s$和$t$外的每个顶点处，进入与离开$F$的弧一样多。它的[值]{.idx}是$F$中离开$s$的弧数减去进入$s$的弧数。从$s$到$t$的$k$条弧不相交路径的并是值为$k$的单位流；反过来也成立。

::: lemma lem:kcon-flow-paths (一个单位流包含其路径) {lean="none: needs network flows and their split into directed paths, which Mathlib does not have"}
一个值为$k$的单位流包含从$s$到$t$的$k$条弧不相交的有向路径。
:::

::: proof
对$k$用归纳法。设$k \ge 1$，从$s$出发沿$F$的弧行走，每条弧至多走一次。在顶点$v \notin \{s, t\}$处，走进$v$的弧比走出它的弧多一条，所以$F$中有一条未使用的弧离开$v$。在$s$处也有未使用的弧离开，因为离开$s$的$F$中弧比进入它的多。因此行走停在$t$，它包含一条从$s$到$t$的有向路径$P$。$F$中不在$P$上的弧构成值为$k - 1$的单位流。
:::

::: definition def:kcon-residual-graph (残存图)
设$F$是$D$中的一个单位流。**残存图**$D_F$的顶点是$D$的顶点，并且对$D$的每条弧$uv$对应一条弧：若$uv \notin F$，则对应弧$uv$；若$uv \in F$，则对应反向弧$vu$。$F$的[增广路径]{.idx}是$D_F$中从$s$到$t$的有向路径。
:::

::: lean def:kcon-residual-graph
:::

$D_F$中的每条弧都保留它来自的$D$中的弧。增广路径中的反向弧意味着$F$中的一条路径放弃弧$uv$，改走另一条路线。

::: algorithm alg:kcon-augment (用增广路径构造不相交路径)
1. 设$F = \varnothing$。
2. 重复：
3. $\quad$从$s$出发，在$D_F$中做广度优先搜索
4. $\quad$若搜索到不了$t$：停止，并返回$F$和到达的顶点集$X$
5. $\quad$对到达$t$的路径上的每条弧：若它来自弧$a \notin F$，则把$a$加入$F$；否则从$F$中删去$a$
:::

下一个证明表明该算法是正确的，因此它证明了@thm:kcon-menger-directed。

::: proof
每一步之后，$F$是一个单位流，其值增加一。事实上，取路径中的一个弧$uv$。将$uv$加到$F$，或从$vu$中移除，会使$u$处出弧减入弧的余额增加一，同时在$v$处减少一。因此，余额仅在$s$和$t$处发生变化。

现在假设搜索停止时得到集合$X$，所以$s \in X$且$t \notin X$。若$D$中的弧$uv$满足$u \in X$和$v \notin X$，则它在$F$中；否则$D_F$中有弧$uv$，搜索就会到达$v$。若$D$中的弧$vu$满足$v \notin X$和$u \in X$，则它不在$F$中；理由相同，看$D_F$中的弧$uv$。在$X$上把差值求和：只有$s$有贡献，$X$内部的弧相互抵消。所以$F$的值$k$等于从$X$指向$D$外部的弧数。这些弧拦截每一条从$s$到$t$的有向路径，而由@lem:kcon-flow-paths，$F$包含$k$条弧不相交的路径。
:::

每步找到路径的时间与$n + m$成正比，而最多有$\deg^{+}(s)$步，因为每条路径都从$s$经由一条独有的弧离开。所以算法运行的时间与$\deg^{+}(s)(n + m)$成正比。@fig:kcon-augment展示了一次需要两步的运行。

::: figure fig:kcon-augment {fig=d3-kcon-augment width=1.0}
左：第一条增广路径$s\,a\,b\,t$。中：它的残存图，其中路径上的弧被反向；第二条增广路径$s\,c\,b\,a\,d\,t$使用了从$b$到$a$的反向弧。右：结果，即两条弧不相交的路径$s\,a\,d\,t$和$s\,c\,b\,t$。
:::

::: example
在@fig:kcon-augment中，弧为$sa$、$sc$、$ab$、$ad$、$cb$、$bt$和$dt$。搜索先找到$s\,a\,b\,t$，而$D$中没有路径能避开它的弧，所以贪心方法得到一条路径后就停下了。第二步使用$D_F$中的弧$ba$，所以$ab$离开$F$，而$F$包含右图中的两条路径。第三次搜索只到达$s$，所以$X = \{s\}$，有两条弧$sa$和$sc$离开它。
:::

函数`MaxPaths`（位于`examples/D3/flow`）实现@alg:kcon-augment。它把 $D$ 的每条弧 $a$ 和它的反向弧 $a \oplus 1$ 成对存放。每条弧都有剩余容量：未使用的弧是 1 和 0，已使用的弧是 0 和 1。$D_F$的弧就是容量为 1 的那些弧。

```go file=examples/D3/flow/flow.go region=augment
for flow < limit {
    via := make([]int, n) // via[v] is the arc along which the search reached v
    for v := range via {
        via[v] = -1
    }
    seen := make([]bool, n)
    seen[s] = true
    queue := []int{s}
    for len(queue) > 0 && !seen[t] { // breadth-first search in the residual graph
        u := queue[0]
        queue = queue[1:]
        for _, a := range d.out[u] {
            if v := d.head[a]; d.cap[a] > 0 && !seen[v] {
                seen[v], via[v] = true, a
                queue = append(queue, v)
            }
        }
    }
    if !seen[t] {
        break // no augmenting path: the vertices in seen give a cut of size flow
    }
    for v := t; v != s; v = d.head[via[v]^1] { // go back from t along the path
        d.cap[via[v]]--   // use the arc
        d.cap[via[v]^1]++ // and let a later path send the unit back
    }
    flow++
}
```

## 计算连通性

有向版本的定理也能推出无向的两种形式。对于@thm:kcon-menger-edge，把$G$的每条边$uv$换成两条弧$uv$和$vu$。$G$中的边不相交路径给出弧不相交的有向路径。反过来，取算法得到的单位流$F$。若它同时用到$uv$和$vu$，就删去这两条弧；这仍保持单位流，且值不变。这样@lem:kcon-flow-paths中的路径对$G$的每条边至多使用一次。从$X$指向外部的弧对应于$G$的边割$[X, \overline{X}]$中的边，这个边割把$x$与$y$分开，共有$k$条边。这就证明了@thm:kcon-menger-edge。

对于内部不相交路径，把$G$中的每个顶点$v$拆成一个入口$v^{-}$和一个出口$v^{+}$，用弧$v^{-}v^{+}$连接，并把每条边$uv$换成弧$u^{+}v^{-}$和$v^{+}u^{-}$。从$x^{+}$到$y^{-}$的有向路径经过任何其他顶点$v$时都要走弧$v^{-}v^{+}$，所以这个图中弧不相交的路径就是$G$中内部不相交的路径。函数`Local`构造这个图，其中$v^{-} = 2v$、$v^{+} = 2v + 1$，并运行`MaxPaths`。

- 若$G$是完备图，则$\kappa(G) = n - 1$。否则，最小分离集把两个不相邻的顶点$x$和$y$分开，所以$\kappa(G)$是所有这类顶点对中最小的局部数。函数`Kappa`取这个最小数，最多运行$n^2/2$次`Local`。
- 最小边割$[X, \overline{X}]$把顶点$0$放在一侧，把某个顶点$t$放在另一侧。所以$\kappa'(G)$是对$n - 1$种$t$的选择，从$0$到$t$的边不相交路径数的最小值，`EdgeKappa`计算这个数。

`Kappa`的时间复杂度与$n^3(n + m)$成正比，且`EdgeKappa`的时间复杂度与$n\,m(n + m)$成正比。实验将其与在600个随机图上对所有集合进行搜索的结果进行了比较。

如果每条弧$a$最多能承载$c(a)$个单位，同样的增广路径能找到最大流，而从$X$出发的弧给出容量相同的割。这就是Ford和Fulkerson的最大流最小割定理，C7 组合优化中会讲到。

::: check chk:kcon-directed
1. 给$C_4$的边定向，使每个顶点满足$\deg^{+}(v) = \deg^{-}(v) = 1$，并验证@eq:kcon-directed-handshake。
2. 从@fig:kcon-augment的图中删去弧$dt$。运行@alg:kcon-augment，给出它返回的集合$X$。
3. 为什么`EdgeKappa`只需要$(0, t)$这一对，而`Kappa`需要所有不相邻的顶点对？
:::
