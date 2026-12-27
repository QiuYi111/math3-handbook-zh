---
title: 托马森定理
---

D1 证明了每个平面图都是 5-可着色的（@thm:five-color）。该证明重新着色了一条 Kempe 链，而这类重新着色需要在各处使用相同的颜色。有列表时这就不成立了。Thomassen 于 1994 年 [@thomassen1994] 找到了一个不用重新着色的归纳证明。它的诀窍是证明一个更强的命题，其附加条件使归纳得以进行。

## 近三角剖分

我们采用D1中的平面图（@def:plane-graph、@def:face），并引用第12章中详尽说明的一些事实。每一个至少有三个顶点的简单平面图，都是某个平面三角剖分的生成子图，其中每个面都被一个三角形所包围。平面图的一个环是闭合的多边形或曲线，根据乔丹曲线定理（@thm:col-jordan），它具有内部和外部。

::: definition def:lcol-near-triangulation (近三角化) {lean="none: needs the faces of plane graphs, which Mathlib does not have"}
一个**近三角剖分**是具有至少三个顶点的平面图，其中除了外面外，每个面都被三角形所包围。其外面必须被一个环所包围，记为 $C$，称为[外环]{.idx}。不在 $C$ 上的顶点称为内顶点。$C$ 的一条[弦]{.idx} 是连接 $C$ 上两个顶点且不是 $C$ 边的边。
:::

一个平面三角剖分是其外圈为三角形的近三角剖分。@fig:lcol-near-triangulation展示了一个外圈有七个顶点、三个内顶点的近三角剖分，它有一条对角线。

::: figure fig:lcol-near-triangulation {fig=d3-lcol-near-triangulation width=0.42}
一个接近三角剖分。外圈$v_1 v_2 \dots v_7$较粗，内点为$a$、$b$和$c$，每个内面都是三角形。顶点$v_1$和$v_2$已有颜色。虚线边$v_3 v_6$是一条对角线。
:::

归纳法使用了两个由乔丹曲线定理推出的事实。我们不给出完整证明而直接使用它们。

1. 一条弦$xy$位于内部$C$。它将$C$分成两条从$x$到$y$的路径，每条路径与$xy$构成一个环。$G$在每个环上的部分是一个近三角剖分。这两部分仅共享$x$、$y$和边$xy$，且没有其他边连接两部分的其余部分。
2. 设$C$没有弦，设$w$是$C$的一个顶点，其邻接顶点为$p$和$q$在$C$上。则$w$的邻接顶点，按其围绕$w$的顺序，是$p, u_1, \dots, u_m, q$，其中包含内顶点$u_i$，且相邻的顶点彼此相邻，因为$w$处位于$C$内部的面都是三角形。若$G$的顶点数超过三个，则图$G - w$是一个近三角剖分，其外边界为$C$，其中$w$被路径$p u_1 \dots u_m q$所替代。

## 更强的陈述

::: theorem thm:lcol-thomassen (托马森定理) {lean="none: needs the faces of plane graphs, which Mathlib does not have"}
设$G$是一个近三角剖分，其外圈为$C = v_1 v_2 \dots v_k$。设$L$是一个满足以下性质的列表赋值：

- $v_1$和$v_2$已经具有不同的颜色，$\alpha$和$\beta$；
- $|L(v)| \ge 3$ 对于每一个其他顶点 $v$ 的 $C$；
- 每个内顶点的 $|L(v)| \ge 5$ 等于 $v$。

则$v_1$和$v_2$的颜色扩展为$L$-染色的$G$。
:::

::: proof
我们对顶点的数量$n$进行归纳。若$n = 3$，则$G$是三角形$v_1 v_2 v_3$。$v_3$的列表至少有三种颜色，因此它包含不同于$\alpha$和$\beta$的颜色。

设 $n \ge 4$。有两种情况。

**情形 1：$C$有一条弦$xy$。** 由事实 1，这条弦把$G$分成两个近三角剖分。设$G_1$是其外圈包含边$v_1 v_2$的那一个，$G_2$是另一个，如@fig:lcol-thomassen-chord所示。每一部分都缺$C$的一个顶点，所以每一部分的顶点数都比$G$少。$G_1$这一部分满足定理的条件：它的外圈由$C$的顶点组成并包含$v_1 v_2$，它的内部顶点是$G$的内部顶点。由归纳假设，$v_1$和$v_2$的颜色可以延拓为$G_1$的一个$L$-着色$c_1$。现在$x$和$y$的颜色满足$c_1(x) \ne c_1(y)$，并且它们在$G_2$的外圈上相邻。所以用$x$和$y$代替$v_1$和$v_2$后的$G_2$也满足条件，由归纳假设，它有一个$L$-着色$c_2$，该着色在$x$和$y$处与$c_1$一致。两部分只共有的顶点是$x$和$y$，并且没有边连接$G_1$的其余部分和$G_2$的其余部分。所以$c_1$和$c_2$合起来构成$G$的一个$L$-着色。

**情况2：$C$没有弦。** 观察$v_k$，它是$v_1$在$C$上的邻点，且不同于$v_2$。由事实2可知，它的邻点按顺序为$v_1, u_1, \dots, u_m, v_{k-1}$，其中内点为$u_i$，且图$G' = G - v_k$是一个近三角剖分，其外周为循环结构。
$$ C' = v_1 v_2 \dots v_{k-1} u_m \dots u_1 . $$
$v_k$的列表至少包含三种颜色，因此它包含两种颜色$\gamma$和$\delta$，除了$\alpha$。我们保留它们用于$v_k$。在$G'$上定义新的列表：$L'(u_i) = L(u_i) \setminus \{\gamma, \delta\}$对应$i = 1, \dots, m$，其余顶点的列表为$L'(v) = L(v)$。$u_i$是$G$的内顶点，所以$|L'(u_i)| \ge 5 - 2 = 3$。现在$G'$与$L'$满足定理的条件。顶点$v_1$和$v_2$保持其颜色，$C'$的顶点列表大小至少为3。$G'$的内顶点是$G$的内顶点，并保留其原来的列表。由归纳法可知，$G'$有一个$L'$-着色$c'$。

还需为$v_k$着色。它的邻点是$v_1$，颜色为$\alpha \notin \{\gamma, \delta\}$，顶点$u_i$，其颜色不是$\gamma$或$\delta$，以及$v_{k-1}$，它有一个颜色。因此，$v_{k-1}$最多会阻断$\gamma$和$\delta$之一，而$v_k$获得另一个颜色。@fig:lcol-thomassen-no-chord展示了这种情况。
:::

::: figure fig:lcol-thomassen-chord {fig=d3-lcol-thomassen-chord width=0.8}
证明的第一种情况，针对@fig:lcol-near-triangulation的近三角剖分。左边：弦$v_3 v_6$下方的部分$G_1$包含$v_1 v_2$，先通过归纳法为其着色。右边：弦上方的部分$G_2$，其中$v_3$和$v_6$已着色，扮演整个图的角色，其中$v_3$和$v_6$分别取代了$v_1$和$v_2$。
:::

::: figure fig:lcol-thomassen-no-chord {fig=d3-lcol-thomassen-no-chord width=0.8}
证明的第二种情况。左边：外圈没有弦，且$v_k$的邻点为$v_1, u_1, u_2, u_3, v_{k-1}$，用虚线连接到内圈的点。右边：$G - v_k$，其外圈经过$u_1, u_2, u_3$。这些顶点失去了两种颜色$\gamma, \delta$，而$v_k$保留了这些颜色，因此它们的颜色列表大小至少为3。
:::

归纳成立，因为该命题比我们想要的结果更强。在第二种情形中，顶点$u_i$移动到外层循环，其列表大小为3；在第一种情形中，第二部分以两个染色顶点开始。一个处处列表大小为5的命题无法经受这两步。

::: theorem thm:lcol-five-choosable (平面图是5可选择的。) {lean="none: rests on Thomassen's theorem on near-triangulations"}
每一个平面图都是 5-可着色的。
:::

::: proof
设$G$是平面图，各列表大小均为5。顶点数至多为2的图可从列表中着色，因此设$G$至少有3个顶点。在平面上画出$G$，并添加边，直到它成为平面三角剖分$T$。其外面是三角形$v_1 v_2 v_3$，因此$T$是近三角剖分。给$v_1$从其列表中取颜色$\alpha$，给$v_2$从其列表中取颜色$\beta \ne \alpha$。其余列表大小均为5，因此@thm:lcol-thomassen为$T$提供一个$L$着色。由$L$着色可得到$G$的一个着色，而它的边数更少。
:::

所有列表都等于$\{1, \dots, 5\}$，这是D1五色定理的一个新证明。

## 算法

证明是一个递归算法。该程序需要平面图作为[旋转系统]{.idx}：对于每个顶点，列出其邻点按其周围循环顺序排列的列表。第12章研究旋转系统。这里给出了情况2的顺序$v_1, u_1, \dots, u_m, v_{k-1}$。

::: algorithm alg:lcol-thomassen (汤玛森归纳法)
输入：一个近三角剖分及其旋转系统，外圈$v_1 \dots v_k$，列表如@thm:lcol-thomassen所示，以及$v_1$和$v_2$处的颜色。

1. 如果$G$是三角形，给$v_3$涂上其列表中除$v_1$和$v_2$的颜色之外的一种颜色，然后停止
2. 如果$C$有一条弦$xy$，沿这条弦将其分割$G$；先解包含$v_1 v_2$的部分，再解另一部分，其两个彩色顶点为$x$和$y$。
3. 否则，从旋转系统中读出$v_k$的邻点$v_1, u_1, \dots, u_m, v_{k-1}$，取$L(v_k) \setminus \{c(v_1)\}$中的两种颜色$\gamma, \delta$，将它们从$u_i$的列表中删除，并以$v_1 \dots v_{k-1} u_m \dots u_1$为外圈求解$G - v_k$
4. 给$v_k$涂上$\gamma, \delta$中没有的颜色，该颜色不等于$v_{k-1}$的颜色
:::

在`examples/D3/listcolor`中，函数`Thomassen`运行此算法。它将当前部分的顶点标记为存活，并通过一次不穿过$x$或$y$的搜索来查找弦的部分。它从$v_k$处的旋转中读取情况2：

```go file=examples/D3/listcolor/listcolor.go region=nochord
v1, vk, vk1 := outer[0], outer[k-1], outer[k-2]
var ring []int // the alive neighbours of vk in their cyclic order, starting at v1
r := rot[vk]
at := 0
for i, x := range r {
    if x == v1 {
        at = i
    }
}
for i := range r {
    if x := r[(at+i)%len(r)]; alive[x] {
        ring = append(ring, x)
    }
}
if ring[1] == vk1 { // the inner neighbours lie on the other side
    ring = append([]int{v1}, reverse(ring[1:])...)
}
inner := ring[1 : len(ring)-1]  // u_1, ..., u_m from v1 to v_{k-1}
ab := without(L[vk], c[v1])[:2] // two colors of vk kept in reserve
L2 := append([][]int(nil), L...)
for _, u := range inner {
    L2[u] = without(L[u], ab...)
}
alive[vk] = false
thomassen(g, rot, alive, append(append([]int{}, outer[:k-1]...), reverse(inner)...), L2, c)
alive[vk] = true
c[vk] = ab[0]
for _, w := range g.Neighbors(vk) {
    if alive[w] && c[w] == ab[0] {
        c[vk] = ab[1] // at most one neighbour, v_{k-1}, can have a color in ab
    }
}
```

测验构建带有旋转的随机平面三角剖分，移除一些外点以延长外圈，然后对大小为3和5的随机列表进行检验。每一步要么移除一个顶点，要么在搜索后分裂图，因此运行时间是$O(n^2)$。

::: check chk:lcol-thomassen
1. 在证明的第二种情形中，为什么$\gamma$和$\delta$必须与$v_1$的颜色不同，却不必与$v_{k-1}$的颜色不同？
2. 为什么定理要求$v_1$和$v_2$相邻？
3. 对轮图$W_4$（一个4圈$v_1 v_2 v_3 v_4$带中心$z$）手动执行证明。设$v_1, v_2$的颜色为1和2，设$v_3, v_4$的列表为$\{1, 2, 3\}$，设$z$的列表为$\{1, 2, 3, 4, 5\}$。
:::
