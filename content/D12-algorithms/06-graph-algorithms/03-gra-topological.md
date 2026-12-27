---
title: 拓扑排序
---

一个项目的各项任务、一个课程计划中的各门课程以及电子表格的各个单元格相互依赖。弧$(u, v)$表示$u$必须在$v$之前。计划必须按某个顺序列出顶点，使每条弧都指向前方。这当且仅当图中没有环时才能做到。

::: definition def:gra-topological (无环图与拓扑序)
有向图若没有有向环，则称为无环图。有向图的一个拓扑序是其所有顶点的列表$v_1, v_2, \dots, v_n$，每个顶点出现一次，使得每条弧$(v_i, v_j)$满足$i < j$。
:::

::: lean def:gra-topological
:::

D3 研究无环图及其拓扑序。这里我们可以快速求出一个序。如果图中有一个环$w_0, w_1, \dots, w_k = w_0$，就不存在这样的序：$w_0, w_1, \dots, w_k$在列表中的位置会严格递增，但最后一个顶点又是第一个顶点。反过来也成立，深度优先搜索可以证明这一点。

::: theorem thm:gra-topological-sort (按完成时间进行拓扑排序) {lean="none: this library has only that a topological order exists exactly for acyclic graphs, not the order by finish times"}
有向图有拓扑序，当且仅当它是无环的。对无环图做深度优先搜索时，每条弧$(u, v)$都满足$f(v) < f(u)$。所以按完成时间递减排列的顶点构成一个拓扑序，并且可以在$O(n + m)$步内求出。
:::

::: proof
我们上面已经说明，有环的图没有拓扑序。设图是无环的，且$(u, v)$是一条弧。由@prop:gra-back-arc可知，搜索不会发现后向弧，所以这条弧是树弧、前向弧或交叉弧。对于树弧或前向弧，$v$是$u$的后代，由@lem:gra-parenthesis得$f(v) < f(u)$。对于交叉弧，如我们在@sec:gra-dfs中所证，$f(v) < d(u) < f(u)$。所以按完成时间递减排列时，$u$排在$v$之前。
:::

这种方法就是**拓扑排序**：它用一次搜索算出完成时间，再按完成的逆序列出顶点。Go 包中的方法`TopoSort`返回@alg:gra-dfs-times的`Order`，或者报告存在环。

## 卡恩算法

另一种方法是逐个移除顶点。入度为 0 的顶点称为源点。源点可以排在拓扑顺序的最前面，因为没有弧指向它。移除源点后，剩余图仍为无环图，该方法便重复进行。

::: algorithm alg:gra-kahn (卡恩算法)
输入：一个有向图，给出每个顶点的出邻点列表。

1. 计算每个顶点的入度$\mathrm{in}(v)$，把每个满足$\mathrm{in}(v) = 0$的$v$放入队列$Q$
2. 当$Q$不为空时：
3. $\quad$从$Q$的队首取出$u$，并将它追加到输出列表的末尾
4. $\quad$对$u$的每个出邻点$v$：令$\mathrm{in}(v) = \mathrm{in}(v) - 1$，如果$\mathrm{in}(v) = 0$，就把$v$放到$Q$的队尾
5. 如果输出中有$n$个顶点，就返回它；否则报告存在环
:::

```go file=examples/D12/graphs/dfs.go region=kahn
func (g *Digraph) Kahn() ([]int, bool) {
    in := g.InDegrees()
    var queue, order []int
    for v, d := range in {
        if d == 0 {
            queue = append(queue, v)
        }
    }
    for len(queue) > 0 {
        u := queue[0]
        queue = queue[1:]
        order = append(order, u) // remove the source u
        for _, a := range g.Out[u] {
            in[a.To]--
            if in[a.To] == 0 {
                queue = append(queue, a.To)
            }
        }
    }
    return order, len(order) == g.N()
}
```

::: proposition prop:gra-kahn (卡恩算法是正确的) {lean="none: this library has topological orders, but not Kahn's algorithm"}
@alg:gra-kahn的运行需要$O(n + m)$步。如果图是无环的，它会按拓扑序输出全部$n$个顶点。如果图中有环，环上的顶点一个也不会被输出，算法会报告存在环。
:::

::: proof
未被输出的顶点称为剩余顶点。循环保持一个不变量：$Q$保存着剩余顶点中满足$\mathrm{in}(v) = 0$的顶点，而$\mathrm{in}(v)$是来自剩余顶点的、指向$v$的弧的数量。当$u$离开剩余顶点时，第4行保持这一不变量。

一个至少含有一个顶点的有向无环图一定有源点。为此，从任意一个顶点出发，只要有一条弧进入当前顶点，就沿这条弧反向走一步。这条反向路径上的顶点各不相同，因为重复出现一个顶点就会形成一个环。所以这条路最多走$n - 1$步就会停止，停在一个源点。只要剩余部分非空，它仍是一个无环图，所以它有源点，$Q$非空。因此循环会输出全部$n$个顶点。当输出$v$时，$\mathrm{in}(v) = 0$，所以$v$的每个入邻点都在$v$之前被输出，因此每条弧在输出顺序中都指向后面。

设$C$为一个环。$C$的每个顶点都在$C$上有一个入邻点，因此它会一直保持$\mathrm{in}(v) \ge 1$，直到该入邻点被输出。所以在$C$中不可能有第一个被输出的顶点，因而$C$中没有任何顶点被输出。每个顶点至多进入$Q$一次，每个列表只被读一次，所以共需$O(n + m)$步。
:::

@fig:gra-kahn展示了在六个顶点上的一次运行。一开始$a$是唯一的源点。移除它后，$b$和$d$成为源点，队列给出的顺序是$a, b, d, c, e, f$。

::: figure fig:gra-kahn {fig=d12-gra-kahn width=0.95}
用Kahn算法处理弧$ab, ad, bc, dc, de, cf, ef$。每幅图展示剩余的图，源点用阴影标出，入度标在顶点旁。被移除的顶点为灰色，目前的输出写在下方。最终输出是$a, b, d, c, e, f$。
:::

队列可以换成栈或堆。每种选择都会给出一个拓扑序。以名称为键建立源点的堆，会给出列表字典序中最小的顺序，每个顶点额外需要$O(\log n)$步。在@fig:gra-opening中，队列给出的顺序是$1, 2, 3, 4, 10, 5, \dots$，堆给出的顺序是$1, 2, \dots, 12$。

## 无环图中的路径

在有向无环图上，很多关于路径的问题都很容易，因为借助拓扑序，程序可以在一个顶点的所有入邻点都处理完之后再处理它。这是一种动态规划，第8章会一般地介绍这种方法。

::: algorithm alg:gra-dag-paths (从s出发，在有向无环图中求路径)
输入：一个带权$w(u, v)$的无环图，一个拓扑序，以及一个顶点$s$。

1. 置$N(s) = 1$，$S(s) = L(s) = 0$，并对$v \ne s$置$N(v) = 0$，$S(v) = \infty$，$L(v) = -\infty$
2. 对拓扑序中满足$N(u) > 0$的每个顶点$u$：
3. $\quad$对每条弧$(u, v)$：把$N(u)$加到$N(v)$上，置$S(v) = \min(S(v), S(u) + w(u, v))$和$L(v) = \max(L(v), L(u) + w(u, v))$
4. 返回 $N$、$S$ 和 $L$
:::

当循环到达$v$时，$v$的所有入邻点都已处理完，因为它们在拓扑序中排在前面。沿拓扑序归纳可知，$N(v)$就是从$s$到$v$的路径条数，$S(v)$和$L(v)$分别是这些路径的最小权和最大权。每条到达$v$的路径，都先是一条到达$u$的路径，最后再接一条弧$(u, v)$，并且每条这样的路径恰好被计数一次。该算法需要$O(n + m)$步，而且权可以为负数。

在@fig:gra-opening中，每条弧的权为1，从$s = 1$出发时$L(12) = 6$：最长的链有六条弧。在含环的图中，问题就不一样了，因为路径不能重复顶点。含$n - 1$条弧的路径是经过所有顶点的路径，第11章讨论这样的路径是否存在。

::: check chk:gra-topological
1. 给出具有弧$ab, ac, bd, cd$的图的两个拓扑序。共有多少个？
2. 对弧$ab, bc, ca, cd$运行@alg:gra-kahn。哪些顶点会被输出？
3. 数一数@fig:gra-kahn中从$a$到$f$的路径条数。
:::
