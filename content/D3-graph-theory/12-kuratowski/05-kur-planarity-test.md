---
title: 平面性检验
---

**平面性检验**是一种判断图是否为平面图的算法。一个好的检验方法还能提供证明：当图是平面图时，给出其画法；当图不是平面图时，给出一个库拉托夫斯基子图。本节介绍 G. Demoucron、Y. Malgrange 和 R. Pertuiset [@demoucron1964] 提出的检验方法。该方法逐条绘制图的路径，并且不会回头修改已作出的步骤。

## 分片

::: definition def:kur-fragment (分片)
设$H$是$G$的子图。$G$关于$H$的**分片**有两种：一种是不在$H$中、但两端都在$H$中的$G$的边；另一种是$G - V(H)$的一个连通分量$D$，连同从$D$到$H$的边及这些边的端点。分片中位于$H$的顶点是它的**连接点**。若$H$已画出，当某分片的所有连接点都位于某个面$H$的边界上时，这个面称为该分片的[允许面]{.idx}。
:::

::: lean def:kur-fragment
:::

$G$中不在$H$里的每条边恰好属于一个分片。在$G$的某个延拓$H$的画法的画法中，分片$B$只在连接点处与$H$相交，所以$B$位于$H$的一个面内，且这个面对$B$是允许的。同一面内的两个分片不能互相妨碍。设$C$是一个环。关于$C$，如果两个分片有三个公共连接点，或者它们的连接点交替出现，则称这两个分片[重叠]{.idx}。后一种情况是指：第一个分片的连接点$a_1, b_1$和第二个分片的连接点$a_2, b_2$是四个不同的顶点，它们在$C$上按次序$a_1, a_2, b_1, b_2$排列。

::: proposition prop:kur-fragments-conflict (重叠片段) {lean="none: needs plane drawings and the Jordan curve theorem"}
设$C$为平面图中的一个环。相对于$C$的两个片段，若它们都位于$C$内部，则互不重叠。
:::

::: proof
首先假设连接点交替排列为$a_1, a_2, b_1, b_2$。片段$B_1$中有一条从$a_1$到$b_1$的路径$P_1$。根据@thm:kur-plane-facts中的事实2，$P_1$把$C \cup P_1$的画法中$C$的内部划分为两个面，一个面的边界上有$a_2$，另一个面的边界上有$b_2$。$B_2$中从$a_2$到$b_2$的路径避开$P_1$，因此它停留在其中一个面内，无法同时到达两端，矛盾。

其次假设$B_1$和$B_2$有三个共同的连接点$a, b, c$。它们都不是边，所以由@lem:kur-tripod得到$B_i$中不在$C$上的一个顶点$z_i$，以及$B_i$中分别通向$a$、$b$和$c$的三条路径，它们仅在$z_i$处相交。只保留画法中的$C$、$B_1$和$B_2$，并在$C$外部添加一个新顶点$z$，将它连接到$a$、$b$和$c$。所得是一个包含$K_{3,3}$的细分图的平面图，其中两部分为$\{a, b, c\}$和$\{z_1, z_2, z\}$。这与@cor:col-k5-k33矛盾。
:::

所以在$G$的一个画法中，相对于环$C$的片段分到两侧，重叠的片段分到不同的侧。@fig:kur-fragments展示了这两种情况。在(b)中，三个片段两两重叠，两侧不够用。

::: figure fig:kur-fragments {fig=d3-kur-fragments width=0.8}
相对于六边形$C$的片段。(a) 弦$B_1$和$B_2$重叠，片段$B_3$有一个内部顶点，与两者都不重叠。画法中把$B_2$放在$C$和$B_1$外部，把$B_3$放在内部。(b) 三条长对角线两两重叠，因此不存在这样的画法。这个图是$K_{3,3}$。
:::

## 算法

我们先测试2-连通图。一个不是环的2-连通图含有一个环和一些片段，且每个片段至少有两个连接点。

::: algorithm alg:kur-dmp (德穆克隆、马尔格朗日和佩尔蒂塞的算法)
一个2-连通图 $G$，有 $n \ge 3$ 个顶点。

1. 如果$G$的边数多于$3n - 6$，输出“不平面”。
2. 设$H$是$G$中的一个环，画成包含两个面
3. 当$H \ne G$时：
4. 求$G$相对于$H$的片段，以及每个片段的允许面。
5. 若某个片段没有可接受的面，则输出“非平面”。
6. 如果某个片段只有一个允许面，就选择该片段和这个面；否则选择任意一个片段$B$和任意一个允许面$F$
7. 在$B$中选择两个连接点之间的一条路径$P$，在$F$中画出$P$，并令$H := H \cup P$
8. 输出$H$的图形
:::

第7步中的路径$P$将$F$分成两个面，其边界由@thm:kur-plane-facts中的事实2可知。所以程序从不实际画图：它维护一个面的列表，每个面是顶点组成的一个环，并把$F$替换成两个更短的列表。@fig:kur-dmp演示了该算法在立方体上的运行。

::: figure fig:kur-dmp {fig=d3-kur-dmp width=1.0}
@alg:kur-dmp在立方体上的运行。图$H$用粗线表示，立方体的其余部分用虚线表示。(a) $H$是一个4-圈。唯一的片段以内部和外部为允许面，算法选择内部。(b) 画出一条路径后，剩下的片段只有一个允许面，用阴影标出。(c) 最终的画法。
:::

程序的核心是第3步到第7步的循环。这里`faces`以顶点列表的形式保存$H$的各个面，函数`split`沿一条路径切开一个面：

```go file=examples/D3/planarity/planarity.go region=dmp
for len(edgeH) < m {
    frags := fragments(adj, inH, edgeH)
    best, bestFaces := -1, []int(nil)
    for i, fr := range frags {
        var ok []int // the admissible faces of fr
        for j, f := range faces {
            if containsAll(f, fr.att) {
                ok = append(ok, j)
            }
        }
        if len(ok) == 0 {
            return nil, false // a fragment with no admissible face: G is not planar
        }
        if best == -1 || len(ok) == 1 && len(bestFaces) > 1 {
            best, bestFaces = i, ok
        }
    }
    fr, j := frags[best], bestFaces[0]
    p := fragmentPath(adj, inH, fr)
    f1, f2 := split(faces[j], p) // the path cuts face j into two faces
    faces[j] = f1
    faces = append(faces, f2)
    addPath(p)
}
```

::: theorem thm:kur-dmp (测试的正确性) {lean="none: a statement about a planarity test algorithm"}
@alg:kur-dmp在循环少于$m$轮后停止。如果$G$是平面图，就输出$G$的画法；否则输出“不是平面图”。
:::

::: proof
每一轮至少给$H$增加一条边，所以循环会结束。算法输出的画法是$G$的画法，因为最后$H = G$。步骤1由@prop:planar-edge-bound保证正确。还需证明：平面图$G$永远不会在第5步输出“不是平面图”。

如果$G$的某个画法在$H$上有相同的面，就称$H$的画法是好的。第一个环画法是好的，因为画法中任何环都有内部和外部。假设$H$是好的，它有$G$的一个画法$\tilde G$。那么每个片段都位于$\tilde G$的一个允许面内，所以第5步不会停止。如果$B$只有一个允许面$F$，那么$B$位于$\tilde G$中$F$的内部，于是$H \cup P$又是好的。如果每个片段至少有两个允许面，片段$B$可能在$\tilde G$中位于一个面$F' \ne F$内。这时可以在$\tilde G$中交换$F$和$F'$，交换的是以两者为允许面的片段。这样就把$B$移到$F$内，得到$G$的一个画法，所以$H \cup P$是好的。这种交换的细节见[@bondymurty1976, 第9.8节]。
:::

直接的程序在每一轮中重新求片段。当$m \le 3n - 6$时共有$O(n)$轮，每轮用$O(n^2)$步比较连接点和面，所以测试运行需要$O(n^3)$步。更好的簿记方法得到$O(n^2)$。J. Hopcroft和R. Tarjan找到了一种运行需$O(n)$步的测试[@hopcroft1974]。

一个图是平面图，当且仅当它的每个块都是平面图。确实，共享一个顶点$x$的两个画法可以像@lem:kur-three-connected-reduction的证明中那样粘合。所以函数`Embed`把图分成块，对每个块运行测试，再在割点处把画法连接起来。

## 答案为“不是平面图”的证书

通过面给出的画法很容易检验：沿着面追踪并验证欧拉公式，如@def:kur-rotation-system所示。答案是“不是平面图”时也需要证明，库拉托夫斯基定理说明这样的证明总是存在。

::: corollary cor:kur-certificate (可以找到库拉托夫斯基子图) {lean="none: rests on Kuratowski's theorem"}
设$G$是一个不是平面图的图。逐条删去$G$的边，如果删去后剩下的图是平面图，就立即把这条边放回。剩下的边构成$G$的一个库拉托夫斯基子图。
:::

::: proof
设$K$是剩下的子图。它不是平面图，因为每一步都保持图不是平面图。对$K$中的每条边$e$，检验$e$这一步时，去掉$e$后图变成了平面图，而$K - e$是那个图的子图。所以对$K$中的每条边$e$，$K - e$都是平面图。由@thm:kur-kuratowski，$K$有一个库拉托夫斯基子图$K'$。如果$K'$缺少$K$的一条边$e$，那么$K'$就是平面图$K - e$的子图。所以$K'$包含$K$的全部边。
:::

::: algorithm alg:kur-certificate (库拉托夫斯基子图)
输入：一个不是平面图的图$G$。

1. 对$G$中的每条边$e$：如果$G - e$不是平面图，就令$G := G - e$
2. 输出$G$的边
:::

这需要运行$m$次测试，循环在`examples/D3/planarity`中只有三行：

```go file=examples/D3/planarity/planarity.go region=certificate
for _, e := range g.Edges() {
    k := [2]int{min(e[0], e[1]), max(e[0], e[1])}
    delete(keep, k)
    if planar() {
        keep[k] = true // e is needed: without it the rest is planar
    }
}
```

测试在最多6个顶点的所有图上运行该程序。在同构意义下，6个顶点的图有156个，其中142个是平面图。每个答案都附带证书，测试会检查证书：每个画法的面都满足欧拉公式，每个库拉托夫斯基子图都是$K_5$或$K_{3,3}$的细分图。对彼得森图，程序找到一个$K_{3,3}$的细分图，如@fig:kur-subdivision所示。

::: check chk:kur-planarity-test
1. $K_4$相对于一个4环有哪些片段，每个片段有多少个可接受的面？
2. 为什么2-连通图的每个片段至少有两个连接点？
3. 对于只多一条边的$K_{3,3}$，@alg:kur-certificate需要运行多少次测试？
:::
