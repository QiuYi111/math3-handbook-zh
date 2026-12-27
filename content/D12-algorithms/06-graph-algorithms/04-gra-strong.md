---
title: 强连通分量
---

在@sec:gra-dfs的运行实例中，顶点$a, b, c$两两可达，$d, e, f$与$g, h$也两两可达。但$d$无法到达$a$。这三组顶点就是这个图的强连通分量。在一个组内，每个顶点都能到达其他所有顶点；而在不同组之间，弧只能单向走。

::: definition def:gra-strong-component (强连通分量)
一个有向图的顶点$u$和$v$若满足$u$可达$v$且$v$可达$u$，就称它们互相可达，记作$u \leftrightarrow v$。这个图的强连通分量就是关系$\leftrightarrow$的等价类。如果图只有一个强连通分量，就称它是强连通的。
:::

::: lean def:gra-strong-component
:::

关系$\leftrightarrow$是等价关系（@def:equivalence-relation），因此它的等价类把顶点划分开。它是自反的，因为长度为0的路（从$u$到$u$）总存在。它是传递的，因为一条从$u$到$v$的路接上一条从$v$到$w$的路，就是一条从$u$到$w$的路，反向同理。@sec:gra-lean在Lean中验证了这个证明。设$u \leftrightarrow v$，则从$u$到$v$的每条路上的每个顶点都属于$u$的等价类：它能到达$v$，从而能到达$u$，而$u$能到达它。

::: proposition prop:gra-component-graph (分量图)
设$G$为有向图。分量图的顶点是$G$的每个强连通分量；若$C \ne C'$，且$G$中有一条弧从$C$到$C'$，就在分量图中加一条弧$(C, C')$。分量图是无环的。对$G$做深度优先搜索，设$f(C)$是$C$中各顶点完成时间的最大值。则分量图中每条弧$(C, C')$都满足$f(C) > f(C')$。
:::

::: proof
如果分量图中有一个环$C_1, \dots, C_k, C_1$，那么就可以从$C_1$的每个顶点走到$C_2$的每个顶点再走回来。这样$C_1$和$C_2$就属于同一类，这是矛盾的。所以分量图是无环的。

设$(x, y)$是$G$的一段弧，连接$x \in C$与$y \in C'$。设$z$是搜索最先发现的$C \cup C'$的顶点。若$z \in C$，则在时刻$d(z)$，$C$和$C'$的所有顶点均为白色。每个顶点都可通过一条位于$C$内的路径从$z$到达，可能经过弧$(x, y)$，再经一条位于$C'$内的路径。由@thm:gra-white-path可知，它们都是$z$的后代，因此$f(z) = f(C)$大于$C'$中所有完成时间。若$z \in C'$，则由相同论证可知，$C'$的所有顶点都是$z$的后代，且$f(z) = f(C')$成立。$C$中的任何顶点都无法从$z$到达，否则$C'$将到达$C$，二者将属于同一类。因此，$C$的顶点不是$z$的后代，且在时刻$d(z)$时仍为白色。由@lem:gra-parenthesis可知，它们的时间区间始于$f(z)$之后，故$f(C) > f(z) = f(C')$成立。
:::

::: lean prop:gra-component-graph
:::

## Kosaraju-Sharir算法

顶点中完成时间最大的那个位于一个成分$C$中，该成分没有来自其他成分的弧进入。在反向图$G^R$中，该成分没有弧离开$C$。因此，从该顶点开始对$G^R$进行搜索，恰好找到$C$。**Kosaraju-Sharir算法**重复这一步骤。

::: algorithm alg:gra-kosaraju (Kosaraju-Sharir算法)
一个有向图$G$，带有出邻点列表。

1. 对$G$运行@alg:gra-dfs-times，并按完成时间从大到小列出顶点。
2. 构建反向图 $G^R$，并设置 $k = 0$
3. 对于这个列表中每个尚未有分量的顶点$u$：
4. $\quad$从$u$开始在$G^R$中搜索，只经过还没有分量的顶点
5. $\quad$给找到的每个顶点标上分量编号$k$，并置$k = k + 1$
:::

```go file=examples/D12/graphs/scc.go region=kosaraju
func (g *Digraph) Kosaraju() (comp []int, k int) {
    order := g.DFS().Order // the first pass: decreasing finish times
    r := g.Reverse()
    comp = make([]int, g.N())
    for v := range comp {
        comp[v] = -1
    }
    var visit func(u int)
    visit = func(u int) {
        comp[u] = k
        for _, a := range r.Out[u] {
            if comp[a.To] < 0 {
                visit(a.To)
            }
        }
    }
    for _, u := range order { // the second pass, on the reverse digraph
        if comp[u] < 0 {
            visit(u)
            k++
        }
    }
    return comp, k
}
```

::: theorem thm:gra-kosaraju-sharir (Kosaraju和Sharir) {lean="none: the proof needs the finish times of a depth-first search, which this library has not stated yet"}
第4行的搜索恰好找出强连通分量$G$。第5行给出的数字$0, 1, \dots, k - 1$是分量图的拓扑序：$G$中连接两个分量的每条弧都指向较大的数字。该算法需要$O(n + m)$步。
:::

::: proof
图$G$和图$G^R$的强连通分量相同，因为把一条路反向走，就从$u$到$v$的路变成从$v$到$u$的路。我们对$j$使用归纳法，证明第$j$次在第4行搜索恰好找出一个分量$C_j$，并且$f(C_1) > f(C_2) > \dots$。

设前$j - 1$次搜索找出了$C_1, \dots, C_{j-1}$。下一个起点$u$是其余顶点中完成时间最大的顶点。设$C$是它所在的分量，于是$f(u) = f(C)$，并且在剩下的分量中$f(C)$最大。从$u$在$G^R$中搜索，会找到整个$C$，因为$C$在$G^R$中是强连通的，并且它的顶点都还没有编号。如果搜索沿$G^R$的一条弧$(x, y)$从$C$走到外面，且$x \in C$、$y \in C' \ne C$，那么$(y, x)$是$G$的一条弧，由@prop:gra-component-graph可得$f(C') > f(C)$。所以$C'$不是剩下的分量，它属于$C_1, \dots, C_{j-1}$。搜索不会进入它的顶点。因此搜索恰好找到$C_j = C$。

对$G$中从$C_i$到$C_j$的弧，若$i \ne j$，由@prop:gra-component-graph可得$f(C_i) > f(C_j)$，从而$i < j$。两次搜索以及$G^R$的构造都只需$O(n + m)$步。
:::

在这个运行实例中，第一次搜索得到按完成时间递减排列的顺序$g, h, a, b, d, e, f, c$。在$G^R$中从$g$搜索，找到$\{g, h\}$；下一次从$a$搜索，找到$\{a, b, c\}$；最后一次从$d$搜索，找到$\{d, e, f\}$。@fig:gra-strong-components画出了各分量和分量图。

::: figure fig:gra-strong-components {fig=d12-gra-strong-components width=0.9}
左图：运行实例中的三个强连通分量用阴影标出，并按Kosaraju-Sharir算法找到它们的顺序编号为0、1、2。右图：分量图，它的弧是$\{g, h\} \to \{d, e, f\}$和$\{a, b, c\} \to \{d, e, f\}$。分量图是无环的，弧都指向编号更大的顶点。
:::

## Tarjan算法

Tarjan算法[@tarjan1972]用一次搜索找出各连通分量。搜索最先发现的某个分量$C$中的顶点是它的根。由@thm:gra-white-path，$C$中的全部顶点都位于搜索森林中该根的下方。算法维护一个栈，存放分量尚未知的顶点。它按发现顺序给顶点编号为$1, 2, \dots$，并为每个顶点$u$计算低链接$\mathrm{low}(u)$。

::: algorithm alg:gra-tarjan-scc (塔尔jan算法)
一个有向图，包含每个节点的出邻点列表。

1. 对于每个没有编号的顶点$u$，调用$\mathrm{visit}(u)$，其中$\mathrm{visit}(u)$执行以下操作：
2. $\quad$给出 $u$下一个数字 $\mathrm{index}(u)$，设置 $\mathrm{low}(u) = \mathrm{index}(u)$，并将 $u$压入栈中
3. $\quad$ 对于每个出邻接点 $v$ 的 $u$：
4. $\quad\quad$如果$v$没有编号：调用$\mathrm{visit}(v)$，并令$\mathrm{low}(u) = \min(\mathrm{low}(u), \mathrm{low}(v))$
5. $\quad\quad$否则，如果$v$在栈上：令$\mathrm{low}(u) = \min(\mathrm{low}(u), \mathrm{index}(v))$
6. $\quad$若 $\mathrm{low}(u) = \mathrm{index}(u)$：将栈向下弹出至 $u$，这些顶点构成一个新的连通分量
:::

该算法基于一个不变量。当$\mathrm{visit}(u)$结束时，考虑仍留在栈中的顶点，以及$u$通过树边再加一条边所能到达的子树。则$\mathrm{low}(u)$是这样的顶点中的最小值，或$\mathrm{index}(u)$若更小。由此可知，$\mathrm{low}(u) = \mathrm{index}(u)$成立当且仅当$u$是其连通分量的根，且栈中位于$u$之上的顶点构成其连通分量。@exr:gra-tarjan-correct要求证明。该算法共需$O(n + m)$步。它只有在到达所有可达的连通分量之后才找到一个分量，因此它按拓扑序的逆序对连通分量进行编号。在运行示例中，它先找到$\{d, e, f\}$，然后是$\{a, b, c\}$，最后是$\{g, h\}$。Go包的测试在随机图上验证了`Kosaraju`和`TarjanSCC`给出相同的类，并且这些类正是相互可达性类。

## 每个子句包含两个文字

一个2-可满足式的公式是若干子句的合取式$(a \lor b)$，其中每个$a$和$b$都是变量$x_i$或其否定$\lnot x_i$。问题是是否存在一种将真或假赋值给变量的方法，使得每个子句都为真。子句$(a \lor b)$表示：如果$a$为假，则$b$为真；如果$b$为假，则$a$为真。蕴含图以$2n$个文字作为顶点，并为每个子句包含两条弧$(\lnot a, b)$和$(\lnot b, a)$。从$a$到$b$的一条路径意味着$a$为真会迫使$b$为真。

这个公式有一个满足赋值，当且仅当没有变量$x_i$位于同一个强连通分量中作为$\lnot x_i$。如果成立，则按照拓扑顺序对分量编号，并在$x_i$所在分量在$\lnot x_i$所在分量之后时，将$x_i$设为真。该赋值满足公式@aspvall1979。@exr:gra-two-sat要求证明。Go包中的函数`TwoSAT`通过`Kosaraju`实现，耗时$O(n + m)$步处理$m$个子句。其测试将结果与穷举所有$2^n$种赋值的搜索结果进行比较。当子句中包含三个文字时，该问题为NP完全问题，如第12章所示。

::: check chk:gra-strong
1. 求具有弧$(1, 2), (2, 3), (3, 1), (3, 4), (4, 5), (5, 4)$的图的强连通分量，并绘制其分量图。
2. 加上弧 $(5, 1)$。还剩下多少个组成部分？
3. 写出$(x_1 \lor x_2) \land (\lnot x_1 \lor x_2)$的蕴含图。$x_2$必须为真吗？
:::
