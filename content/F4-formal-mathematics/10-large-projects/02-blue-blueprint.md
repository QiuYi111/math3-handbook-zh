---
title: 蓝图
---

第9.1节将一章中的命题画成图，并为一个文件确定了顺序。多人参与的项目需要同样的图，但要采用所有人都能阅读和修改的形式，并且能随时显示已经完成了哪些工作。这种形式就是蓝图。

## 蓝图与依赖图

::: definition def:blue-blueprint (蓝图) {lean="none: a document about a Lean project, not a Lean object"}
**蓝图**是用数学语言写成的文本，把工作分成若干节点。每个节点是一个定义或一个带标签的命题。一个节点给出在Lean中实现它的名称、它的命题所用的节点标签，以及它的证明所用的节点标签。一个节点可以有两个标记：一个表示它的命题已在Lean中实现，一个表示它的证明已在Lean中实现。
:::

蓝图是一份文稿，其中的证明被切成许多简短的引理，数量比期刊愿意刊登的还多。每条引理应该小到一个人几天内就能完成。蓝图先于Lean代码写成，并在工作过程中不断修改。

::: definition def:blue-dependency-graph (依赖图) {lean="none: a graph built from a document, not a Lean object"}
**依赖图**是蓝图对应的有向图，其顶点是各个节点：当$v$的命题或证明用到$u$时，就有一条从$u$指向$v$的弧。只有当蓝图的依赖图没有有向环时，这份蓝图才是正确的。
:::

出现环就意味着，某个节点会通过一串其他节点，被用到它自己的证明中。回顾D3（@def:dig-topological-order）：没有环的有向图具有拓扑序，即顶点的一种排列，使得每条弧都朝前。在这种顺序中，每个节点都排在它用到的所有节点之后。一个人可以按这种顺序完成整个项目，项目的文件也可以按这个顺序组织。

## 一个节点的状态

本章中，每个节点处于四种状态之一。证明已在Lean中写出的节点称为*已证*。如果它还没被证明，但它用到的所有节点都已证明，那么它就是*就绪*，无论它的命题是否已在Lean中写出。如果它还没就绪，但它的命题已在Lean中写出，那么它就是*已陈述*。其余情况称为*等待*。@fig:blue-colours用本书的颜色展示了这四种状态。

::: figure fig:blue-colours {fig=f4-blue-colours width=1.0}
一个节点的四种状态。灰色：该节点在等待它用到的节点。蓝色：它用到的所有节点都已证明，因此可以开始做它了。青色轮廓：它的命题已用Lean写出，但还没有就绪。青色填充：它的证明已在Lean中完成。
:::

Patrick Massot 的工具`leanblueprint`可以从一个 LaTeX 文件 [@massot2021] 生成蓝图。命令`leanblueprint web`生成带图的网页，`leanblueprint pdf`生成 PDF，`leanblueprint checkdecls`检查蓝图中的每个 Lean 名称是否存在。在 LaTeX 文件中，一个节点就是一个定理，再加上几条额外的命令。下面是 F1 的蓝图中欧几里得引理（@thm:euclid-lemma）的节点：

```latex
\begin{lemma}[Euclid's lemma]\label{thm:euclid-lemma}
  \lean{Nat.Prime.dvd_mul} \leanok \uses{def:prime}
  If a prime $p$ divides $ab$, then $p \mid a$ or $p \mid b$.
\end{lemma}
\begin{proof}
  \leanok \uses{lem:div-coprime-divides}
  If $p \nmid a$, then $p$ and $a$ are coprime. Cancel $a$.
\end{proof}
```

`\lean` 命令给该 Lean 声明命名。陈述中的一个 `\leanok` 表示该陈述是在 Lean 中，证明中的一个则表示该证明是在 Lean 中。`\uses` 命令列出进入该节点的弧。`leanblueprint` 的图比我们的图有更多颜色。其主要区别在于：当证明所使用的节点只是*被陈述*而非被证明时，它就把该证明视为就绪。在 Lean 中，你可以使用一个证明仍为 `sorry` 的引理，因此在下方的引理完成之前就可以开始该证明的工作。

## 前沿

就绪节点构成了工作的前沿。两个就绪节点不会相互使用，因此两个人可以同时处理它们。只要还有工作未完成，前沿就永远不会为空。

::: proposition prop:blue-ready-nodes (就绪节点) {lean="none: a fact about finite graphs; Exercise exr:blue-ready-lean formalizes it"}
设$G$是一个有限的无环有向图，$D$是一个顶点集，其中的顶点是已经完成的节点。一个顶点如果不在$D$中，并且它的所有前驱都在$D$中，就称为就绪。于是，没有一条弧连接两个就绪的顶点。如果$D$不是全部顶点，那么至少有一个顶点就绪。
:::

::: proof
若$u \to v$是一条弧，且$v$就绪，则$u \in D$，所以$u$不就绪。对于第二个结论，从任意顶点$v_0 \notin D$出发。若$v_0$不就绪，它有一个前驱$v_1 \notin D$。若$v_1$不就绪，它有一个前驱$v_2 \notin D$，依此类推。这些顶点$v_0, v_1, v_2, \dots$互不相同，因为重复的顶点会形成一个环。图是有限的，所以这个过程会在某个就绪的顶点处停止。
:::

因此，一份正确的蓝图所描述的项目永远不会卡住。每天，每位工人可以取一个就绪节点，直到所有节点都完成。下面的算法为$k$名工人安排这项工作，其中每个节点需要一天。

::: algorithm alg:blue-frontier (在蓝图上规划工作)
1. 给定依赖图$G$和工人数$k$
2. 找出$G$的一个拓扑序；若不存在，则报告一个环并停止
3. 对于每个节点$v$，设$h(v)$为从$v$出发的最长路径上的节点数量。
4. 设$D$为空。
5. 当$D$还不是$G$的全部时
6. | 让$F$为已就绪节点的集合，按$h$从大到小排序
7. | 工人取$F$中的前$k$个节点，这些节点在当天结束时加入$D$
:::

该程序`examples/F4/blueprint`使用 Go 实现。前沿和计划的一天由这些代码行构成。

```go file=examples/F4/blueprint/blueprint.go region=frontier
// Ready returns the frontier: the nodes that are not done and whose uses are all done, in the order of the file.
func Ready(g *Graph, done map[string]bool) []string {
    var front []string
    for _, v := range g.Nodes {
        if done[v] {
            continue
        }
        ok := true
        for _, u := range g.Uses[v] {
            ok = ok && done[u]
        }
        if ok {
            front = append(front, v)
        }
    }
    return front
}

// Simulate gives the work to k workers. Each day each worker takes one node of the frontier and proves it by the
// end of the day. The nodes with the longest chain of nodes above them go first. Simulate returns the nodes of each
// day; it assumes that the graph has no cycle.
func Simulate(g *Graph, k int) [][]string {
    height := Heights(g)
    done := map[string]bool{}
    var days [][]string
    for len(done) < len(g.Nodes) {
        front := Ready(g, done)
        sort.SliceStable(front, func(i, j int) bool { return height[front[i]] > height[front[j]] })
        if len(front) > k {
            front = front[:k]
        }
        for _, v := range front {
            done[v] = true
        }
        days = append(days, front)
    }
    return days
}
```

$h$较大的节点会开启一条长工作链，所以先做它。$G$的最长路径是所需天数的下界，无论有多少工人。@fig:blue-frontier展示了算术基本定理（@thm:fundamental-theorem-arithmetic）的蓝图中的前沿，其中只包括其证明所需的 F1 的13个节点。其最长路径有7个节点。一名工人需要13天，两名工人需要8天，三名工人需要7天。

::: figure fig:blue-frontier {fig=f4-blue-frontier width=1.0}
算术基本定理的蓝图，取自 F1 第7章至第9章，弧从每个节点指向用到它的节点。上：两名工人工作两天后。下：四天后。虚线是前沿：它左边的节点都已证明，虚线上蓝色的节点就绪。随着工作推进，前沿向右移动。
:::

::: check chk:blue-blueprint
1. 在@fig:blue-frontier的上图中，哪些节点就绪？
2. 正确的蓝图为什么不能有环？
3. 一个节点能否在`leanblueprint`的颜色中是就绪的，却在本章的状态中是等待的？请举一个例子。
:::
