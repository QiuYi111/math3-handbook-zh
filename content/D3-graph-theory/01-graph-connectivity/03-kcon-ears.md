---
title: 2-连通图和耳
---

Whitney 从两个方面刻画了 2-连通图：一是任意两个顶点都在某个环上，二是从一个环开始，每次添加一条路径。

## 图的耳分解

::: definition def:kcon-ear-decomposition (耳分解)
$G$的子图$H$的一条[耳]{.idx}是$G$的一条路径，它的两个端点是$H$中不同的顶点，其余顶点和边都不在$H$中。$G$的一个**耳分解**是一个序列$P_0, P_1, \dots, P_k$，其中$P_0$是环，每个满足$i \ge 1$的$P_i$都是$P_0 \cup \dots \cup P_{i-1}$的耳，并且$P_0 \cup \dots \cup P_k = G$。
:::

::: lean def:kcon-ear-decomposition
:::

耳可以是$H$中两个顶点之间的单条边。$H$的一条[闭耳]{.idx}是$G$的一个环，它恰有一个顶点在$H$中，且没有边在$H$中。[闭耳分解]{.idx}允许在$P_0$之后出现耳和闭耳。

每条耳新增的顶点数比边数少 1，而环$P_0$的顶点数与边数相同。因此，含$n$个顶点和$m$条边的图，其耳分解共有$m - n + 1$条路径，其中也包括$P_0$。闭耳分解也有同样的计数。@fig:kcon-ears展示了 Petersen 图耳分解的$15 - 10 + 1 = 6$条路径。

::: figure fig:kcon-ears {fig=d3-kcon-ears width=0.6}
Petersen 图的一个耳分解：外环$P_0 = 0\,1\,2\,3\,4\,0$，然后是耳$P_1 = 0\,5\,7\,2$、$P_2 = 1\,6\,8\,3$、$P_3 = 4\,9\,7$、$P_4 = 9\,6$和$P_5 = 8\,5$，每个耳各用一种颜色。
:::

## 怀特尼定理

::: theorem thm:kcon-whitney-two-connected (Whitney 关于 2-连通图的定理) {lean="none: Mathlib has no vertex connectivity and no ear decompositions; the proof is long"}
对于一个至少有三个顶点的图$G$，下列条件等价：

1. $G$是2连通的；
2. $G$ 中任意两个顶点都位于同一个环上；
3. $G$有一个耳分解。
:::

::: proof
(2) 推出 (1)。假设$G - v$不连通，$x$和$y$位于不同的连通分支中。经过$x$和$y$的环由两条从$x$到$y$的路径组成，这两条路径只在端点处相交，其中一条避开$v$。这与$x$和$y$的选取矛盾。另外，$G$是连通的，所以$G$是 2-连通的。

(1) 推出 (2)。设$x \ne y$，对距离$d(x, y)$归纳。若$d(x, y) = 1$，则$G - xy$由@thm:kcon-whitney-inequality连通，因为$\kappa'(G) \ge \kappa(G) \ge 2$。$G - xy$中从$x$到$y$的路径与边$xy$构成一个环。若$d(x, y) \ge 2$，取从$x$到$y$的最短路径上$y$之前的顶点为$w$。则$d(x, w) = d(x, y) - 1$，所以由归纳法，存在经过$x$和$w$的环$C$，即从$x$到$w$的两条路径$P$和$Q$的并。若$y \in C$，结论得证。否则，由于$G - w$连通，它有一条从$x$到$y$的路径$R$。令$z$为$R$在$C$上的最后一个顶点。它不是$w$，所以可以在$P$上取得它。那么，从$x$到$z$的$P$后接从$z$到$y$的$R$，与$Q$后接边$wy$，是从$x$到$y$的两条只在端点处相交的路径。它们合起来构成经过$x$和$y$的环。

(3) 推出 (1)。环是 2-连通的。设$H$是 2-连通的，$P$是$H$的一条耳，端点为$a \ne b$；证明$H \cup P$是 2-连通的。若$v$是$P$的内顶点，则$(H \cup P) - v$就是$H$，并在$a$和$b$处各接一条路径。若$v \in H$，则$H - v$连通，$P$的内顶点接在$a$或$b$处，这两者中至少有一个不是$v$。所以没有顶点能使$H \cup P$不连通。对耳归纳，即得（1）。

(1) 推出 (3)。由 (2)，2-连通图含有环。在$G$的有耳分解的子图中，取最大的一个，记为$H$。$G$中连接$H$两个顶点的边都在$H$中，否则它就是长度为 1 的耳。假设$V(H) \ne V(G)$。由于$G$连通，它有一条边$uv$，连接$u \in H$和$v \notin H$。图$G - u$连通，所以有一条从$v$到$H - u$的路径；取它到首次进入$H$的顶点$w$为止的部分。在前面加上边$uv$，这就是$H$从$u$到$w$的一条耳。这与$H$的选取矛盾。所以$V(H) = V(G)$，进而$H = G$。
:::

(1) 推出 (3) 的证明说明，任意一个环都可以作为分解的开头。由@exr:kcon-closed-ears，闭耳对边起同样的作用。

::: theorem thm:kcon-closed-ears (闭耳) {lean="none: Mathlib has no ear decompositions; the proof is long"}
一个至少有两个顶点的图是 2-边连通的，当且仅当它有闭耳分解。
:::

## 深度优先树的耳

深度优先搜索可在线性时间内得到一个耳分解。每条后向边从其上端点$v$指向其下端点$w$。对于每条后向边，按照搜索顺序在$v$处，算法向下到达$w$，然后沿树向上爬升，直到遇到一个标记的顶点。所经过的路径是一条[链]{.idx}。

::: algorithm alg:kcon-ears (用链构造耳)
1. 进行深度优先搜索；设$v_1, \dots, v_n$为搜索顺序中的顶点。
2. 对于$v = v_1, \dots, v_n$，对每条从$v$向下连到某个$w$的回边：
3. $\quad$标记$v$，并开始链$v, w$
4. $\quad$当链的最后一个顶点$x$未被标记时：标记$x$，并把$\mathrm{parent}(x)$加入链中
5. $\quad$输出这条链
:::

```go file=examples/D3/connectivity/connectivity.go region=ears
visited := make([]bool, n)
for _, v := range order {
    for _, w := range g.Neighbors(v) {
        if pre[w] < pre[v] || parent[w] == v {
            continue // only the back edges from v down to a descendant w
        }
        visited[v] = true
        ear := []int{v, w}
        for x := w; !visited[x]; x = parent[x] { // climb the tree to a visited vertex
            visited[x] = true
            ear = append(ear, parent[x])
        }
        ears = append(ears, ear)
    }
}
```

::: proposition prop:kcon-chains (这些链构成耳分解) {lean="none: a statement about the output of the chain algorithm, and Mathlib has no model of it"}
若$G$是 2-连通的，则@alg:kcon-ears给出的链按输出顺序构成$G$的一个耳分解。第一条链是经过根的一个环，之后每条链都是一条耳。
:::

::: proof
设$r$为根。由于$G - r$连通，$r$只有一个子节点。又由于$r$的度数至少为 2，有一条回边从$r$连到某个$w$。第一条链从$w$出发，经过未标记的顶点爬到$r$，所以它是一个环。之后每条链都从一个已标记的顶点开始，到爬升时遇到的第一个已标记顶点结束，其内部顶点都是新顶点。还需证明每条链的两个端点不同，且所有链用到了每条边。

考虑顶点$x \ne r$。从$u$开始的链，是由$u$的后代向上爬升，停在$u$处或它的下方。因此，只有从$x$的真祖先开始、$x$在$x$或其下方的链，才会碰到$x$的后代。从$x$到其父节点的树边不是桥，所以有一条回边从$x$的真祖先连到$x$的后代中（第 2 节）。搜索先到达祖先，所以这条回边形成的链排在从$x$或其下方开始的链之前。因此，第一条碰到$x$后代的链从$x$的真祖先开始，此时这些后代尚未标记，链会经过$x$爬到其父节点。于是每个顶点都在从它开始的链开始之前被标记；每条树边都在某条链中，每条回边也都在某条链中，因为每条回边都开始了一条链。

现在让一条较晚的链 $C'$ 从 $v$ 开始，向下到达 $w$，且让 $c$ 是 $v$ 的子节点，其后代包含 $w$。若 $v = r$ 是第一个被标记为 $c$ 的链；若 $v \ne r$，则 $\mathrm{low}(c) < \mathrm{pre}(v)$ 由 @prop:kcon-lowpoint 标记，因为 $v$ 不是割点。因此，一条后向边从 $v$ 的一个真祖先指向 $c$ 的后代，如上所述，一条从高于 $v$ 的位置开始的链在 $v$ 处的链之前标记了 $c$。在两种情况下，$C'$ 的上升过程均在 $c$ 或其下方停止，因此 $C'$ 的两个端点不同。
:::

对 Petersen 图，函数`Ears`返回另一种有六条路径的分解；其测试在 500 个随机的 2-连通图上检验输出。若$G$不是 2-连通的，则第一条之后的某条链会是一个环，或某条边不在任何链中。J. M. Schmidt 据此给出了线性时间的 2-连通性测试。

::: check chk:kcon-ears
1. $K_4$的耳分解有几条耳？写出来。
2. 为什么两个共用一个顶点的三角形构成的图不是2-连通的？它具有哪种闭耳分解？
3. 在$P_0 \cup \dots \cup P_3$中，@fig:kcon-ears里哪些耳的内部顶点度数为 2？
:::
