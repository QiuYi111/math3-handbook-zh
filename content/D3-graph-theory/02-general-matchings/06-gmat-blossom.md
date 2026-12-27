---
title: Edmonds的花算法
---

Edmonds 于1965年改进了D1的搜索[@edmonds1965]。搜索遇到奇圈时，把该圈收缩为一个顶点再继续。本节建立该算法，并用一个障碍证明它是正确的。

## 交替森林

搜索同时从所有自由顶点长出树。每个顶点按它到根的距离分为偶顶点或奇顶点。

::: definition def:gmat-alternating-tree (交替森林)
设$M$是$G$的一个匹配。$M$的一个**交替森林**是$G$中的一个森林$F$，具有下列性质。每个树恰好含一个自由顶点，作为它的根。$F$的每棵树恰好含一个自由顶点，即它的根。到根距离为偶数的顶点是偶顶点，距离为奇数的顶点是奇顶点。每个奇顶点在$F$中恰好有两个邻居：它的父顶点，以及它在$M$中的配对顶点，后者是它唯一的子顶点。$F$的一棵树称为**交替树**。
:::

::: lean def:gmat-alternating-tree
:::

在交替树中，从根到任意顶点的路径都是交替路径。它从一条不在$M$中的边开始，并经由$M$的边到达除根以外的每个偶顶点。@fig:gmat-alternating-tree展示了一个有两棵树的森林。

::: figure fig:gmat-alternating-tree {fig=d3-gmat-alternating-tree width=0.55}
一个根为$r$和$r'$的交替森林。偶顶点为实心，奇顶点为空心，粗边属于$M$。虚线边$b_3 b_4$连接两棵树的偶顶点。虚线边$b_1 b_3$连接同一棵树的偶顶点。
:::

搜索取一个偶顶点$u$和一条不在$M$中的边$uv$。共有四种情况。

- 顶点$v$不在森林中。于是$v$被匹配覆盖，$v$以$u$为父顶点成为奇顶点，它的配对顶点成为偶顶点。
- 顶点$v$是奇顶点。这时这条边没有带来新信息。
- 顶点$v$在另一棵树中是偶顶点。从$u$的根到$u$的树路径、边$uv$，以及从$v$到其根的树路径，合起来构成一条增广路径。在@fig:gmat-alternating-tree中，边$b_3 b_4$给出$r\,a_2\,b_2\,a_3\,b_3\,b_4\,a_4\,r'$。
- 顶点$v$在同一棵树中是偶顶点。从$u$和$v$出发的树路径在偶顶点$b$处相遇，加上边$uv$就围成一个奇圈。在@fig:gmat-alternating-tree中，边$b_1 b_3$闭合$r\,a_1\,b_1\,b_3\,a_3\,b_2\,a_2\,r$。

最后一种情况只有被收缩的搜索才会遇到，而二分图上的搜索不会遇到它。在二分图中，两个偶顶点在同一侧，所以不相邻。

## 花与收缩

::: definition def:gmat-blossom (花)
设$M$是$G$的一个匹配。$M$的**花**是$G$中的一个奇圈$B$，它有$(\lvert B \rvert - 1)/2$条边属于$M$。它的底点是$B$中唯一不被这些边覆盖的顶点。图$G/B$是把$G$中的$B$收缩成一个顶点$v_B$，并删去自环和平行边得到的；$M/B$是把$M$中$B$的边删去得到的。
:::

::: lean def:gmat-blossom
:::

在上面的最后一种情况中，奇圈是一朵以$b$为底点的花，从根到$b$的树路径是它的茎。在$G/B$中，顶点$v_B$代替了$b$，所以森林仍是交替森林，且$v_B$是偶顶点。@fig:gmat-blossom展示了一次遇到花的搜索。

::: figure fig:gmat-blossom {fig=d3-gmat-blossom width=0.7}
从自由顶点$r$和$f$出发、取$M = \{ub, c_1 c_2, c_3 c_4, hg\}$的搜索。$r$的树有奇顶点$u$、$c_1$和$c_4$，以及偶顶点$b$、$c_2$和$c_3$。边$c_2 c_3$围成阴影的花，其底点为$b$，茎为$r\,u\,b$。
:::

::: theorem thm:gmat-shrinking (收缩引理) {lean="none: needs the contraction of a blossom and alternating paths; the proof is long"}
设$B$是$M$的一朵花，其底点$b$是自由的，或者通过一条偶长交替路径与一个自由顶点相连，且该路径只在$b$处与$B$相交。则$M$是$G$的最大匹配，当且仅当$M/B$是$G/B$的最大匹配。
:::

::: proof
如果$b$不是自由的，就沿茎交换$M$和$M/B$。匹配的大小不变，$B$仍是花，$b$变为自由顶点。所以设$b$是自由的。那么$v_B$对$M/B$是自由的，且$M$中与$B$的顶点相接的每条边都属于$B$。

设$M/B$在$G/B$中有一条增广路径$P'$。若$P'$不经过$v_B$，它就是$M$的增广路径。否则，$v_B$是$P'$的一个端点，而$P'$的第一条边来自$G$中一条端点$c \in B$的边$cy$。沿$B$从$b$到$c$有两条路径，其中一条的边数为偶数；除非$c = b$，它以$c$为终点，最后一条边属于$M$。后面接上$cy$和$P'$的其余部分，就是$M$的增广路径。

反之，设$M$在$G$中有一条增广路径$P$。若$P$不经过$B$，它就是$M/B$的增广路径。否则，$b$是$B$唯一的自由顶点，所以$P$的某个端点$x$在$B$之外。设$c$是$B$中在$P$上从$x$出发最先遇到的顶点。$P$中进入$c$的那条边来自$B$之外，所以它不在$M$中。在$G/B$中，$P$从$x$到$c$的一段变成从$x$到自由顶点$v_B$的路径，并以一条不在$M/B$中的边结束。它是$M/B$的增广路径。现在由贝尔热定理（@thm:berge）得到两个方向都成立。
:::

@fig:gmat-shrink展示了对@fig:gmat-blossom中的花进行收缩和提升的过程。

::: figure fig:gmat-shrink {fig=d3-gmat-shrink width=1.0}
左：图$G/B$是@fig:gmat-blossom的花的图。边$c_1 h$变为$v_B h$，搜索找到增广路径$r\,u\,v_B\,h\,g\,f$。右：该路径提升至$G$。它从$c_1$进入$B$，沿偶长度的那一侧绕到基$b$。
:::

## 算法

该算法生长一片森林，遇到每朵花就将其收缩，并在首次发现增广路径时结束一轮。

::: algorithm alg:gmat-blossom (埃德蒙兹的花算法)
1. 从任意匹配$M$开始，例如$M = \emptyset$
2. 把每个自由顶点作为一棵树的根；根是偶顶点，在队列中等待
3. 当队列非空时，从中取出一个偶顶点$u$；对每条边$uv$，若$v$在$u$的花之外且$v$不是$u$的伙伴：
4. $\quad$若$v$不在森林中：把$v$标为奇顶点，把它的伙伴$w$标为偶顶点，并把$w$放入队列
5. $\quad$若$v$在另一棵树中是偶顶点：沿经花提升后的增广路径切换$M$，然后转到第2步
6. $\quad$若$v$在同一棵树中是偶顶点：收缩由$uv$闭合的花；它的奇顶点变为偶顶点，并加入队列
7. 返回$M$；奇顶点构成一个障碍
:::

程序不构造$G/B$，而是给每个顶点分配一个基，即包含该顶点的最大花的基。两个顶点恰好在有相同基时位于同一个收缩后的顶点。这是`examples/D3/blossom`的搜索循环：

```go file=examples/D3/blossom/blossom.go region=search
for len(s.queue) > 0 {
    u := s.queue[0]
    s.queue = s.queue[1:]
    for _, v := range s.g.Neighbors(u) {
        switch {
        case s.base[u] == s.base[v] || s.mate[u] == v:
            continue
        case s.even[v] && s.root[v] != s.root[u]:
            return u, v
        case s.even[v]:
            s.shrink(u, v)
        case s.root[v] == -1: // v is not in the forest yet, so it is matched
            w := s.mate[v]
            s.parent[v], s.root[v], s.root[w], s.even[w] = u, s.root[u], s.root[u], true
            s.queue = append(s.queue, w)
        }
    }
}
```

函数`shrink`找出从$u$和$v$到根的两条路径上的第一个公共基。它记录环上的父指针，以便`flip`之后能提升一条穿过花的增广路径。在@fig:gmat-blossom中，队列先放入$r$和$f$。顶点$b$使$c_1$和$c_4$成为奇顶点，然后$c_2$找到它自己树中的偶顶点$c_3$。收缩后$c_1$成为偶顶点，它与$f$树中的偶顶点$h$之间的边给出@fig:gmat-shrink中的路径。

::: theorem thm:gmat-blossom-correct (花算法是正确的) {lean="none: a statement about the blossom algorithm, and Mathlib has no model of it"}
@alg:gmat-blossom返回一个最大匹配$M$。它最后一片森林中的奇顶点集合$A$是一个障碍。
:::

::: proof
每次切换都沿$G$的一条增广路径进行（由@thm:gmat-shrinking证明中的提升可知），因此$M$增加一条边。至多经过$n/2$轮后，会有一轮以空队列结束。

看最后一片森林。每个偶顶点在变成偶顶点后都被扫描过。因此，每个偶顶点$u$处的边要么通向奇顶点，要么进入$u$的花。否则，之后的扫描就会增加一个顶点、增广或收缩。所以，每个收缩后的偶顶点，以及每个不在花中的偶顶点，都是$G - A$的一个连通分量。它的顶点数是奇数，因为一朵花收缩的是奇数个部分，而每个部分都有奇数个顶点。

在收缩后的森林中，每个奇顶点有一个子顶点，它是偶顶点。除根外的每个偶顶点都有一个奇父顶点。因此，偶顶点数是$\lvert A \rvert$加上树的数量，而每个自由顶点对应一棵树。所以$\operatorname{odd}(G - A) - \lvert A \rvert \ge n - 2\lvert M \rvert$。由@prop:gmat-deficiency-parity可知等号成立，@cor:gmat-barrier-maximum表明$M$是最大的，$A$是障碍。
:::

一轮中每条边至多被扫描两次。一次收缩所需时间与$n$成正比，并至少去掉收缩图中的两个顶点，所以一轮至多有$n/2$次收缩。一轮所需时间与$n^2 + m$成正比，算法所需时间与$n^3$成正比。`examples/D3/blossom`的测试在至多12个顶点的3000个随机图上，把`Max`的结果与遍历所有匹配的搜索比较，并在500个二部图上与`examples/D1/matching`比较。

## 从一次搜索得到的Gallai-Edmonds集合

最后一次搜索还给出@thm:gmat-gallai-edmonds中的集合。

::: algorithm alg:gmat-gallai-edmonds (从最大匹配出发的Gallai-Edmonds集合)
1. 从最大匹配$M$开始，生长一次@alg:gmat-blossom的森林；它找不到增广路径
2. 返回$D$= 偶顶点，$A$= 奇顶点，$C$= 森林外的顶点
:::

在一朵花内，每个顶点$c$沿偶侧有一条到基的长度为偶数的交替路径；有嵌套的花时，由归纳法同样成立。因此，每个偶顶点$v$从它的根出发有一条长度为偶数的交替路径。沿这条路径切换，得到遗漏$v$的最大匹配，所以$v \in D$。

奇顶点构成障碍$A'$。由@cor:gmat-barrier-maximum，每个最大匹配都覆盖$A'$和森林外的顶点。这些顶点在它们之间配对，且没有偶邻点，所以它们组成$G - A'$的偶连通分量。因此$D$是偶顶点的集合。每个奇顶点有一个偶父顶点，所以$A'$是$D$在$D$之外的邻点集合。在@fig:gmat-gallai-edmonds中，从被最大匹配遗漏的$d_1$开始的搜索返回图中的这些集合。函数`GallaiEdmonds`完成这一操作，它的测试在随机图上检查@thm:gmat-gallai-edmonds的四个部分。

::: check chk:gmat-blossom
1. 在@fig:gmat-alternating-tree中，被$b_1 b_3$闭合的花里，哪些顶点在收缩前是奇顶点？
2. 为什么一朵花在每一轮中顶点数都是奇数，即使它吸收了其他花？
3. 若$h$与$c_4$相邻（而不是与$c_1$相邻），提升@fig:gmat-shrink中的路径$r\,u\,v_B\,h\,g\,f$。
:::
