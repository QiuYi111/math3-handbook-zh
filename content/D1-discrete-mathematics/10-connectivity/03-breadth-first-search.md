---
title: 距离与广度优先搜索
---

从一个城镇到另一个城镇的最短行程需要几班车？在图中，这个问题等价于寻找一条路径的最少步数。本节定义了两个顶点之间的距离，并给出计算从一个顶点出发到所有其他顶点距离的算法。

## 距离

::: definition def:graph-distance (距离)
设$u$和$v$是图$G$的顶点。**距离**$d(u, v)$是从$u$到$v$的最短路径长度。当$v$不可达于$u$时，设定$d(u, v) = \infty$。
:::

::: lean def:graph-distance
:::

由@prop:walk-contains-path，最短的游走是路径，所以$d(u, v)$也是从$u$到$v$的路径的最短长度。它像几何中的距离一样满足这些性质：$d(u, v) = 0$当且仅当$u = v$，$d(u, v) = d(v, u)$，并且
$$ d(u, w) \le d(u, v) + d(v, w) , $$ {#eq:conn-triangle}
这是$u$到$v$的最短游走后接$v$到$w$的最短游走，构成从$u$到$w$的游走。连通图的直径是其任意两个顶点之间距离的最大值。在 $C_n$ 中，直径是 $\lfloor n/2 \rfloor$；在超立方体 $Q_d$ 中，直径是 $d$，因为两个字的距离就是它们不同位置的个数。

## 搜索

固定一个起始顶点 $s$。距离为 1 的顶点是 $s$的邻居。距离为 2 的顶点是这些顶点的邻居，但之前未见过的，依此类推。遵循这一思想的搜索称为 **广度优先搜索**。它将已找到但尚未处理的顶点保存在一个[队列]{.idx}中。新加入的顶点放在队列的末尾，下一个需要处理的顶点则从队列的前端取出。

::: algorithm alg:bfs (从 s 开始的广度优先搜索)
1. 设$\mathrm{dist}(s) = 0$，并对每个其他顶点$v$设$\mathrm{dist}(v) = -1$；将$s$放入队列
2. 当队列不为空时：
3. $\quad$ 取出队列前端的顶点 $u$
4. $\quad$ 对$u$的每个邻居$v$，若$\mathrm{dist}(v) = -1$：
5. $\quad\quad$ 令$\mathrm{dist}(v) = \mathrm{dist}(u) + 1$，$\mathrm{parent}(v) = u$，并将$v$放到队列末尾
:::

::: lean alg:bfs
:::

值 $-1$ 表示搜索尚未找到的顶点。函数 `Search` 在第 9 章的图类型上执行以下步骤，`examples/D1/bfs`：

```go file=examples/D1/bfs/bfs.go region=bfs
dist[s] = 0
queue := []int{s}
for len(queue) > 0 {
    u := queue[0] // take the vertex at the front of the queue
    queue = queue[1:]
    for _, v := range g.Neighbors(u) {
        if dist[v] == -1 { // v is new: it goes into the next layer
            dist[v] = dist[u] + 1
            parent[v] = u
            queue = append(queue, v)
        }
    }
}
```

每个顶点最多进队列一次，因为它入队时标记就从$-1$改变了。当$u$离开队列时，搜索查看它的$\deg(u)$个邻居。因此时间与$n + \sum_u \deg(u) = n + 2m$成正比，由@thm:handshake可知：搜索会读取每个邻接表一次。每个顶点$v \ne s$到其父节点的边构成[搜索树]{.idx}，在@fig:bfs-layers中以彩色画出。

::: figure fig:bfs-layers {fig=d1-bfs-layers width=0.85}
从$s$开始的广度优先搜索。每个顶点所在列下方写的是它到$s$的距离。彩色边连接每个顶点与它的父节点；灰色边是图中的其他边。没有一条边跨过某列。
:::

## 为什么搜索是正确的

搜索按照顶点到$s$的距离顺序找到顶点。证明遵循这一思路。

::: theorem thm:bfs-distance (广度优先搜索找出距离)
当@alg:bfs结束时，对每个从$s$可达的顶点$v$都有$\mathrm{dist}(v) = d(s, v)$，对其他顶点有$\mathrm{dist}(v) = -1$。对每个满足$\mathrm{dist}(v) \ge 0$的$v \ne s$，沿父节点回溯$(v, \mathrm{parent}(v), \mathrm{parent}(\mathrm{parent}(v)), \dots, s)$是从$v$到$s$的最短路径。
:::

::: proof
首先，对每个已找到的顶点$v$都有$\mathrm{dist}(v) \ge d(s, v)$。确实，父节点给出从$v$到$s$、长度为$\mathrm{dist}(v)$的游走，因为每个顶点都与它的父节点相邻，且它的值比父节点的值大 1。

其次，队列中的值从不下降，并且在任何时刻至多取两个相邻的值 $t$ 和 $t + 1$。开始时就如此，因为队列中只有 $s$。每一步从队首取出值为最小 $t$ 的顶点 $u$，并把值为 $t + 1$ 的顶点放到队尾。因此这两个性质始终保持。于是顶点离开队列的顺序中$\mathrm{dist}$不下降。

第三，$\mathrm{dist}(v) \le d(s, v)$。假设不成立，并在使该式不成立的可达顶点中，选取$v$使$d(s, v) = k$最小。那么$v \ne s$，所以$k \ge 1$。令$u$为从$s$到$v$的最短路径上$v$前面的顶点。那么$d(s, u) = k - 1$，所以由$v$的选择有$\mathrm{dist}(u) = k - 1$，并且$u$会在某一时刻离开队列。在那时，要么$v$已经被找到，要么是$u$找到它。如果是$u$找到它，那么$\mathrm{dist}(v) = k$。如果$v$之前已被找到，那么它是由在$u$之前离开队列的顶点$w$找到的，所以$\mathrm{dist}(v) = \mathrm{dist}(w) + 1 \le \mathrm{dist}(u) + 1 = k$。两种情况下都有$\mathrm{dist}(v) \le k$，矛盾。特别地，每个可达顶点都会被找到。

不可达的顶点永远不会被找到，因为搜索只沿边走。所以对可达顶点有$\mathrm{dist}(v) = d(s, v)$，并且沿父节点的游走长度为$d(s, v)$，因此它是长度最短的游走，也就是路径。
:::

::: lean thm:bfs-distance
:::

这个定理可以画成一幅图：在@fig:bfs-layers中，没有边连接不相邻的两列。由@eq:conn-triangle，边$uv$给出$d(s, v) \le d(s, u) + 1$，反过来也一样，所以两个距离至多相差 1。

## 搜索给出的结果

函数`Path`的`examples/D1/bfs`返回从$s$到$t$的父节点路径，构成最短路径。函数`Components`从每个尚未被先前搜索发现的顶点开始运行，并为每个顶点赋予其所在连通分量的编号。其时间仍与$n + m$成正比，因为每个顶点恰好被一次搜索所发现。

::: example ex:conn-bfs-run (手工搜索)
取顶点依次为$0, \dots, 5$的圈$C_6$，加入边$14$。从$s = 0$开始，邻居按递增顺序处理。队列依次是$(0)$，然后是$(1, 5)$，在 1 找到 2 和 4 之后是$(5, 2, 4)$，然后因为 5 没有找到新顶点，队列是$(2, 4)$，接着是$(4, 3)$和$(3)$。顶点$0, \dots, 5$的距离为$0, 1, 2, 3, 2, 1$，到 3 的父节点路径为$(0, 1, 2, 3)$。
:::

::: pitfall pit:conn-mark-early (顶点进队列时就标记它)
当$v$进队列时，搜索就设置$\mathrm{dist}(v)$，而不是在它出队列时。如果等到出队列才标记，那么同一层中有一个以上邻居的顶点会两次进队列，而在稠密图中队列可能增长到 $m$ 的量级。
:::

::: check chk:conn-bfs
1. 求彼得森图中一个顶点到其余所有顶点的距离。彼得森图的直径是多少？
2. 在@ex:conn-bfs-run中，如果搜索以递减顺序遍历邻居会怎样？
3. 为何使用栈进行搜索——其中下一个元素来自栈顶——无法找到距离？
:::
