---
title: 锦标赛与哈密顿路径
---

循环赛产生一个有向图，其中任意两个顶点之间恰好有一条弧。这类图本身具有丰富的理论体系，是本章前半部分的主题。

::: definition def:dig-tournament (比赛锦标赛)
**竞赛图**是完全图$K_n$的一个定向。顶点$v$的[得分]{.idx}$s(v)$是它的出度，即$v$击败的顶点数。
:::

::: lean def:dig-tournament
:::

一个包含$n$个顶点的单向竞赛图有$\binom{n}{2}$条弧，因此各点的得分之和为$\binom{n}{2}$，依据@prop:dig-degree-sum。在固定的$n$个顶点集合上，共有$2^{\binom{n}{2}}$种竞赛图，每种对应一种胜者的选择。

## 传递性单向锦标赛

::: definition def:dig-transitive-tournament (传递性单向锦标赛)
一个**传递性单向锦标赛**是这样一个单向锦标赛：若$u \to v$且$v \to w$，则$u \to w$成立，其中$u \to v$表示$uv$是一条弧。
:::

::: lean def:dig-transitive-tournament
:::

线性序 $v_1, \dots, v_n$ 构成一个传递竞赛：$v_i \to v_j$ 当且仅当 $i < j$。下一个命题说明，每一个传递竞赛都以这种方式出现。

::: proposition prop:dig-transitive (传递性单向锦标赛) {lean="none: Mathlib has no tournaments, and its Digraph library has no walks or cycles"}
对于一个包含 $n$ 个顶点的竞赛图 $T$，下列条件等价：

1. $T$是传递的；
2. $T$是无环的；
3. $T$ 的分数是 $0, 1, \dots, n - 1$ 的某种顺序。
:::

::: proof
设$T$是传递的，且假设$v_1, v_2, \dots, v_k, v_1$是一个有向环。沿$v_1 \to v_2 \to \dots \to v_k$的传递性得到$v_1 \to v_k$，但$v_k \to v_1$，且两条弧中仅有一条存在。因此1蕴含2。

设$T$是无环的。由@thm:dig-topological-order可知，它有一个拓扑序$v_1, \dots, v_n$。每一对之间有一条弧，且所有弧都是向前的，因此$v_i$恰好击败了其后的$n - i$个顶点。所以2蕴含3。

设得分分别为 $0, \dots, n - 1$。得分为 $n - 1$的顶点 $u$击败所有其他顶点。在 $T - u$中，其余每个顶点保持其得分，因此 $T - u$的得分是 $0, \dots, n - 2$。由 $n$上的归纳法可知，$T - u$是传递的，由于 $u$击败所有人，故 $T$也是传递的。所以 3 蕴含 1。
:::

所以，直到同构为止，恰好存在一个$n$个顶点的传递型单向图，且在固定的$n$个顶点集合上，共有$n!$个这样的图，每个对应一种顺序。一个单向图是传递型的，当且仅当它没有长度为3的有向环（@exr:dig-transitive-triangle）。

## 哈密顿路径

一个有向图的哈密顿路径是指经过其所有顶点的有向路径，而哈密顿回路是指经过其所有顶点的有向回路。第4章展示了在图中寻找这些路径和回路的困难性。在竞赛图中，总是存在一条路径。兰兰于1934年证明了这一点 [@redei1934]。

::: theorem thm:dig-redei (雷迪定理) {lean="none: Mathlib has no tournaments, and its Digraph library has no paths"}
每一个竞赛图都有一条哈密顿路径。
:::

::: proof
我们对顶点个数$n$进行归纳。对于$n = 1$，路径只有一个顶点。设$n \ge 2$，取一个顶点$v$，并设$v_1 \to v_2 \to \dots \to v_{n-1}$是$T - v$的一个哈密顿路径。若$v \to v_1$，则将$v$置于路径前端。若$v_{n-1} \to v$，则将$v$置于路径末端。否则$v_1 \to v$和$v \to v_{n-1}$。令$i$为满足$v \to v_i$的最小下标，则$i \ge 2$和$v_{i-1} \to v$，所以
$$ v_1 \to \dots \to v_{i-1} \to v \to v_i \to \dots \to v_{n-1} $$
是一条哈密顿路径$T$。
:::

@fig:dig-redei展示了这一步。兰兰证明了更多内容：一个单向锦标赛的哈密顿路径数量总是奇数。一个传递性锦标赛恰好有一个，由@prop:dig-transitive和@exr:dig-unique-path可知。

::: figure fig:dig-redei {fig=d3-dig-redei width=0.8}
插入步骤。路径$v_1 \to \dots \to v_5$沿底部延伸。新顶点$v$输给$v_1$和$v_2$，却击败$v_3$，因此位于$v_2$与$v_3$之间。新路径在$v$处使用的两条弧线较粗。
:::

证明只需一个位置 $i$ 与 $v_{i-1} \to v \to v_i$，二分搜索能快速找到。保持两个位置 $lo \le hi$，满足以下条件：$v$ 被紧接在 $lo$ 前的顶点击败，或 $lo$ 是起点，且 $v$ 击败位于 $hi$ 的顶点，或 $hi$ 是终点。测试中间的顶点，并将其中一个位置移动到该顶点。

::: algorithm alg:dig-tournament-path (二进制插入法求哈密顿路径)
一个在顶点$v_1, \dots, v_n$上的单向竞赛图。

1. 从空路径开始
2. 对于$j = 1, \dots, n$：用二分查找在路径中找到一个位置，使得$v_j$在该位置前输掉，在该位置后获胜，并在此处插入$v_j$。
:::

顶点$v_j$最多需要$\lceil \log_2 j \rceil$场比赛才能确定其位置。因此，该算法最多需询问$n \lceil \log_2 n \rceil$次胜负情况。在传递性竞赛中，此方法相当于二分插入排序，路径即为排序后的顺序。所以，一般情况下没有任何方法能少于$\log_2 n!$次询问（@exr:dig-insertion-count）。在`examples/D3/digraph`中，函数`TournamentPath`会询问函数`beats`：

```go file=examples/D3/digraph/digraph.go region=insertion
for v := range n {
    // Keep: lo = 0 or path[lo-1] -> v, and hi = len(path) or v -> path[hi].
    lo, hi := 0, len(path)
    for lo < hi {
        mid := (lo + hi) / 2
        if beats(v, path[mid]) {
            hi = mid
        } else {
            lo = mid + 1
        }
    }
    path = slices.Insert(path, lo, v) // now path[lo-1] -> v -> path[lo+1]
}
```

## 哈密顿环

哈密顿回路经过每一个顶点，因此存在哈密顿回路的单向图是强连通的。P. 兰在1959年证明了其逆命题 [@camion1959]。

::: theorem thm:dig-camion (卡米翁定理) {lean="none: Mathlib has no tournaments, and its Digraph library has no cycles and no strong connectivity"}
一个顶点数至少为三个的竞赛图具有哈密顿环，当且仅当它是强连通的。
:::

J. W. Moon 在1966年证明了一个更强的结果 [@moon1966]。一个具有 $n$ 个顶点的有向图是 [vertex-pancyclic]{.idx} 的，当且仅当每个顶点都位于每个长度为 $3, 4, \dots, n$ 的有向环上。

::: theorem thm:dig-moon (月神定理) {lean="none: Mathlib has no tournaments, and its Digraph library has no cycles and no strong connectivity"}
每一个至少有三个顶点的强竞赛图都是顶点广圈的。
:::

::: proof
设$T$是一个有$n \ge 3$个顶点的强竞赛图，设$v$为一个顶点。首先，$v$位于一个长度为3的有向环中。令$O$为$v$所击败的顶点集合，令$I$为击败$v$的顶点集合。两者均非空，因为$v$可以到达每一个顶点，且每一个顶点都能到达$v$。不存在从$v$指向$I$的弧。如果也不存在从$O$指向$I$的弧，那么$\{v\} \cup O$将无法到达$I$。因此，存在某个$o \in O$击败某个$i \in I$，从而形成一个有向环$v \to o \to i \to v$。

现在设$C = v_0 \to v_1 \to \dots \to v_{k-1} \to v_0$是一个有向环，包含$v_0 = v$和$3 \le k < n$。我们通过$v$找到一个长度为$k + 1$的有向环。分两种情况讨论。

情形 1：有一个不在$C$上的顶点$x$，它击败$C$的一个顶点，又输给另一个顶点。沿$C$走一圈。在某个位置，$x$与$v_i$之间的弧指向$x$，而$x$与$v_{i+1}$之间的弧指离$x$，其中$v_k = v_0$。于是$v_i \to x \to v_{i+1}$，我们把$x$插入$C$中，放在$v_i$和$v_{i+1}$之间。新圈仍包含$v$。

情形2：每个位于$C$的顶点都战胜所有位于$C$的顶点，或都输给所有位于$C$的顶点。设$A$为那些战胜所有位于$C$的顶点的集合，$B$为那些都输给所有位于$C$的顶点的集合。所有从$C$到$B$之间的弧都指向$B$，且$C$到达所有位于$C$外的顶点，因此$B$非空。同样地，$A$也非空。从$B$到$C$的路径必须使用一条从$B$到$A$的弧，因为不存在从$B$到$C$的弧。因此，某些$b \in B$战胜某些$a \in A$。然后
$$ v_0 \to b \to a \to v_2 \to v_3 \to \dots \to v_{k-1} \to v_0 $$
是一个经过$k + 1$到$v$的有向环。它减少$v_1$，增加$a$和$b$。

从长度为3的循环开始，应用步骤$n - 3$次。
:::

定理的$k = n$情形给出了@thm:dig-camion的困难部分，而@exr:dig-camion-direct则要求一个直接证明。@fig:dig-camion显示了一个强竞赛图的哈密顿圈。每一个竞赛图都分解为强连通分量，且其收缩图是无环的，由@thm:dig-condensation可知。竞赛图的收缩图仍然是一个竞赛图，因此是传递的，由@prop:dig-transitive可知。所以强连通分量排成一条链$T_1, T_2, \dots, T_k$，且$T_i$中的每一个顶点都战胜$T_j$中的每一个顶点，由$i < j$可知。各连通分量的哈密顿圈，每条圈在一条弧上打开，组合成$T$的一个哈密顿路径。这是@thm:dig-redei的第二个证明。

::: figure fig:dig-camion {fig=d3-dig-camion width=0.42}
一个六顶点的强竞赛图。粗线弧构成一个哈密顿环 $0 \to 1 \to 2 \to 3 \to 4 \to 5 \to 0$，细线弧是其余九条弧。
:::

::: check chk:dig-tournaments
1. 在顶点集$\{1, 2, 3\}$上共有多少个单向锦标赛？其中有多少个是传递的？
2. 将顶点$v$插入路径$1 \to 2 \to 3 \to 4$，当$v$仅击败顶点1和4时。二分插入找到哪个位置？@thm:dig-redei的证明找到哪个位置？
3. 一个有两个顶点的单向图是强连通的吗？
:::
