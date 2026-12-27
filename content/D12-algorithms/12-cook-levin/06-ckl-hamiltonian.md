---
title: 哈密顿环
---

## 变量的行

哈密顿回路（@def:hamiltonian-cycle）经过每个顶点一次。在有向图中，它必须沿着弧走。DIR-HAM-CYCLE 问一个有向图是否有哈密顿回路，HAM-CYCLE 则对无向图问同样的问题。从3-SAT出发的归约首先构造一个有向图$D_\varphi$。设$\varphi$有变量$x_1, \dots, x_n$和子句$C_1, \dots, C_m$。

1. 变量$x_i$有一行$3m + 3$个节点，编号为$0, \dots, 3m + 2$，相邻节点之间有双向弧。子句$C_j$拥有每行的节点$3j - 1$和$3j$。其他节点是缓冲节点，节点$0$和$3m + 2$是该行的两端。
2. 起始节点$s$有弧连到第1行的两端。第$i$行的两端都有弧连到第$i + 1$行的两端，第$n$行的两端都有一条弧连到终点节点$t$。还有一条从$t$到$s$的弧。
3. 每个子句$C_j$对应一个节点$c_j$。如果$x_i$是$C_j$的析取项，则从第$i$行的节点$3j - 1$到$c_j$，以及从$c_j$到节点$3j$存在弧。如果$\neg x_i$是$C_j$的析取项，则从节点$3j$到$c_j$，以及从$c_j$到节点$3j - 1$存在弧。

从左到右遍历一行表示$x_i = 1$，从右到左遍历一行表示$x_i = 0$。子句节点可以这样访问：从某行出发，沿使该文字为真的方向绕行进入。图@fig:ckl-hamiltonian画出了一个子句对应的图。

::: figure fig:ckl-hamiltonian {fig=d12-ckl-hamiltonian width=0.95}
单个子句$C_1 = (x_1 \vee \neg x_2 \vee x_3)$的有向图。每个变量对应一行六个节点。高亮的环在$x_1$行和$x_3$行中向右移动，在$x_2$行中向左移动，并从$x_1$行出发绕行访问$c_1$。
:::

::: lemma lem:ckl-detour (绕路返回) {lean="none: the proof follows a Hamiltonian cycle through the graph of the gadgets, and it is long"}
若$D_\varphi$的哈密顿圈$H$从第$i$行的节点$a$进入$c_j$，那么它从$c_j$离开，前往子句$C_j$与$a$配对的那个第$i$行的节点$b$。
:::

::: proof
假设$H$将$c_j$传递给另一个节点。进入$b$的弧来自$a$，来自$c_j$，以及来自$b$另一侧的缓冲区$d$。从$a$出发的弧在$H$中指向$c_j$，而从$c_j$出发的弧不会指向$b$。因此，$H$从$d$进入$b$。它无法返回$d$，因为$H$有超过两个节点，所以它从$b$走向$a$。现在设$e$为$a$另一侧的缓冲区。它的邻居只有$a$和一个额外的行节点$e'$，且$a$已从$b$进入并流向$c_j$。因此，$H$必须从$e'$进入$e$并流向$e'$，而这不可能通过遍历所有节点形成一个环路。
:::

## 降维

::: theorem thm:ckl-hamiltonian (哈密顿环问题是 NP-完全的) {lean="none: the proof needs the lemma on detours, which this library has not stated yet"}
$\varphi$可满足，当且仅当$D_\varphi$有哈密顿环。所以 DIR-HAM-CYCLE 是 NP-完全的。
:::

::: proof
DIR-HAM-CYCLE 属于 NP 类问题（第11章）。该图有 $n(3m + 3) + m + 2$ 个节点，并能在多项式时间内构造出来。

设一个赋值满足$\varphi$。从$s$开始，按顺序把每一行从头走到尾：$x_i = 1$时从左到右，$x_i = 0$时从右到左。然后到$t$，再回到$s$。对每个子句选一个为真的文字。如果它是$x_i$，第$i$行向右走，从节点$3j - 1$走到节点$3j$，就把这条弧换成经由$c_j$的绕行路径。如果它是$\neg x_i$，第$i$行向左走，从节点$3j$走到节点$3j - 1$，绕行路径方向相同。这样得到一个哈密顿环。

反过来，设$H$是哈密顿环。根据@lem:ckl-detour，每条经由$c_j$的绕行路径都会回到它离开的那一行。把每条绕行路径替换成该行两端点之间的弧。所得$H'$是去掉子句节点后的图的一个哈密顿环。在这个图里，一行的内部节点只与同行的两个邻点有弧相连。所以$H'$把每一行从头到尾一次走完。它从$s$出发，依次经过第$1, 2, \dots, n$行，因为离开一行的弧要么从这一行的端点指向下一行的端点，要么从第$n$行指向$t$。如果第$i$行是向右走的，就设$x_i = 1$。节点$c_j$是从第$i$行绕行访问的。如果它的文字是$x_i$，绕行就从节点$3j - 1$走到节点$3j$，方向与行内方向一致，因此$x_i = 1$。如果它的文字是$\neg x_i$，则$x_i = 0$。无论哪种情况，$C_j$都成立。
:::

```go file=examples/D12/sat/reduce.go region=three-sat-to-hamiltonian
n, m := f.N, len(f.Clauses)
L := 3*m + 3 // the row: an end, a buffer, then per clause two nodes and a buffer, an end
row := func(i, k int) int { return i*L + k }
s, t := n*L, n*L+1 // the start and the end of the chain of rows
clause := func(j int) int { return n*L + 2 + j }
g := graphs.New(n*L + 2 + m)
arc := func(u, v int) { g.AddArc(u, v, 0) }
for i := range n {
    for k := 0; k+1 < L; k++ {
        arc(row(i, k), row(i, k+1)) // to the right: x_i is true
        arc(row(i, k+1), row(i, k)) // to the left: x_i is false
    }
    ends := []int{row(i, 0), row(i, L-1)}
    for _, e := range ends {
        if i == 0 {
            arc(s, e)
        }
        if i+1 < n {
            arc(e, row(i+1, 0))
            arc(e, row(i+1, L-1))
        } else {
            arc(e, t)
        }
    }
}
arc(t, s)
for j, c := range f.Clauses {
    for _, l := range c {
        a, b := row(l>>1, 3*j+2), row(l>>1, 3*j+3)
        if l&1 == 1 {
            a, b = b, a // a negated literal is visited while going left
        }
        arc(a, clause(j))
        arc(clause(j), b)
    }
}
return g
```

缓冲区很重要。如果没有位于一行末端与第一对节点之间的缓冲区，那么@lem:ckl-detour的证明在该端点处就会失效，因为末端有连向其他行的弧。测试运行`HasDirectedHamiltonianCycle`，即回溯搜索，对象是400个随机公式的图，以及12个含八个子句、三个变量的公式的图，其中有些公式不可满足。测试把结果与`BruteSAT`比较。

## 从有向到无向

::: proposition prop:ckl-undirected (方向可以被移除) {lean="none: the proof replaces each vertex by a path of three vertices, and it is long"}
设$D$是一个至少有两个节点的有向图。把每个节点$v$替换为路径$v_{\mathrm{in}}$—$v_{\mathrm{mid}}$—$v_{\mathrm{out}}$，把每条弧$(u, v)$替换为边$u_{\mathrm{out}} v_{\mathrm{in}}$。所得的图$G$有哈密顿环，当且仅当$D$有哈密顿环。所以 HAM-CYCLE 是 NP-完全的。
:::

::: proof
$D$的一个哈密顿环$v_1, \dots, v_k$依次经过每个$v_i$的三个顶点，并使用边$(v_i)_{\mathrm{out}} (v_{i+1})_{\mathrm{in}}$。反过来，设$H$是$G$的一个哈密顿环。每个$v_{\mathrm{mid}}$的度数都是2，所以$H$包含路径$v_{\mathrm{in}}, v_{\mathrm{mid}}, v_{\mathrm{out}}$。沿着$H$走过这样一条路径；以它从入到出的方向为准。走过$v_{\mathrm{out}}$之后，它沿一条边前往某个$w_{\mathrm{in}}$，因为$v_{\mathrm{out}}$的其他邻点都是入点。接着它必须走到$w_{\mathrm{mid}}$，再到$w_{\mathrm{out}}$。所以$H$把每条路径都从入走到出，而这些路径的顺序就是$D$的弧上的一个哈密顿环。图$G$有$3n$个顶点，HAM-CYCLE 属于 NP。
:::

```go file=examples/D12/sat/reduce.go region=directed-to-undirected
n := g.N()
h := np.NewGraph(3*n, nil) // in(v) = 3v, mid(v) = 3v+1, out(v) = 3v+2
join := func(u, v int) { h[u][v], h[v][u] = true, true }
for v := range n {
    join(3*v, 3*v+1)
    join(3*v+1, 3*v+2)
    for _, a := range g.Out[v] {
        if a.To != v {
            join(3*v+2, 3*a.To)
        }
    }
}
return h
```

::: corollary cor:ckl-tsp (旅行商问题是 NP-难的。) {lean="none: the proof needs the NP-completeness of Hamiltonian cycles, which this library has not stated yet"}
旅行商问题的决策形式“是否存在长度至多为$L$的旅行路线？”是 NP-完全的。
:::

::: proof
它属于 NP：旅行路线就是证书。给定一个有$n$个顶点的图$G$，令相邻顶点之间的距离为1，其他顶点之间的距离为2，并令$L = n$。长度为$n$的旅行路线只用$G$的边，所以它是$G$的哈密顿环；反过来，每个哈密顿环都是这样的旅行路线。
:::

所以@thm:dyp-held-karp的运行时间$O(2^n n^2)$并非偶然。旅行商问题若有多项式时间算法，NP 中的每个问题也就都有多项式时间算法。哈密顿路径问题 HAM-PATH 也是 NP-完全的（@exr:ckl-ham-path），结合第11章可知，这两个路径问题可以相互归约。

::: check chk:ckl-hamiltonian
1. 计算运行示例中$D_\varphi$的节点数量（@ex:ckl-running）。
2. 在图@fig:ckl-hamiltonian中，哪些赋值能给出哈密顿环？
3. 为什么从有向图到无向图的归约需要中间顶点$v_{\mathrm{mid}}$？
:::
