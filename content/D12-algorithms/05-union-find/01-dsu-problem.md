---
title: 并查集问题
---

克鲁斯卡尔算法（@alg:kruskal）按边的权重顺序处理图中的边。对于每条边，它提出一个问题：两个端点是否属于目前已构建的森林中的同一个连通分量？这些分量只会增长，因为边只添加、不移除。对每条边在森林中搜索需要$O(n)$步，因此$m$条边总共需要$O(mn)$步。本章将说明，回答这个问题所需的摊还时间在实际应用中可视为常数。

## 对不相交集合的运算

::: definition def:dsu-disjoint-sets (不相交集结构)
一个**不相交集结构**维护一组不相交的集合。每个集合都选其一个元素作为代表。该结构有三个操作：

1. $\mathrm{MakeSet}(x)$加入新集合$\{x\}$，用于一个尚未属于任何集合的元素$x$；
2. $\mathrm{Find}(x)$返回包含$x$的集合的代表元；
3. $\mathrm{Union}(x, y)$用$x$和$y$的并集替代它们，若两者不同，并为并集指定一个代表元。
:::

::: lean def:dsu-disjoint-sets
:::

并查集结构也称为 union-find 结构。只要在两次查找之间没有发生合并，两个元素$x$和$y$属于同一集合，当且仅当$\mathrm{Find}(x) = \mathrm{Find}(y)$。在本章中，$n$是 MakeSet 操作的次数，$m$是所有操作的次数，因此$m \geq n$。这些集合是$n$个元素的一个划分中的块，而这个划分只会变得更粗。

这个问题有多种用途：

- 在克鲁斯卡尔算法中，这些集合是森林各连通分量的顶点集合。当$\mathrm{Find}(u) \neq \mathrm{Find}(v)$时，选取边$uv$，然后$\mathrm{Union}(u, v)$将两个连通分量连接起来。
- 一条边逐条到达的图，其连通分量只会增长。结构在每个时刻都表明两个顶点之间是否存在路径。
- 编译器读取表示“这两个名称是同一个变量”的语句。名称的类别是集合，每条语句都是一次合并[@galler1964]。

## 链表

最简单的结构是将每个集合保存为元素列表，并让每个元素存储其所属集合的名称。该名称就是代表元。这样，$\mathrm{Find}(x)$只需一步就能读出$x$的名称。$\mathrm{Union}$必须更改两个列表中其中一个列表的每个元素的名称。节省时间的规则是：重新标记较短的列表。

```go file=examples/D12/unionfind/lists.go region=lists
a, b := l.name[x], l.name[y]
if a == b {
    return false
}
if len(l.members[a]) < len(l.members[b]) { // relabel the smaller list
    a, b = b, a
}
for _, z := range l.members[b] {
    l.name[z] = a
    l.Relabels++
}
l.members[a] = append(l.members[a], l.members[b]...)
l.members[b] = nil
```

::: proposition prop:dsu-lists (重新标记较短列表的链表) {lean="none: this library has not stated the linked lists with the smaller list relabelled as a program with a count of its steps"}
使用链表并重新标记较短列表时，一个包含$n$次 MakeSet 操作的$m$次操作序列共需$O(m + n \log n)$步。
:::

::: proof
MakeSet 和 Find 各需$O(1)$步。每次合并（union）需$O(1)$步，再加上重新标记每个元素各需的1步。以元素$x$为例来跟踪。当$x$被重新标记时，它所在的列表是较短的那个，因此合并后，$x$所在列表的长度至少是原来的两倍。一个列表最多有$n$个元素，所以$x$最多被重新标记$\log_2 n$次。因此，所有合并总共最多重新标记$n \log_2 n$个元素。
:::

对这个结构来说，该界是紧的。从$n = 2^k$个单元素集合开始，两两合并，再把合并后的集合两两合并，依此类推，像淘汰赛一样。这$k$轮中，每轮都重新标记$n/2$个元素，所以$n - 1$次合并共重新标记$\frac{n}{2} \log_2 n$个元素。本章其余部分用树代替链表：在树中，合并代价很低，而查找会完成实际工作。

::: check chk:dsu-problem
1. 从集合$\{1\}, \dots, \{6\}$开始，完成$\mathrm{Union}(1, 2)$、$\mathrm{Union}(3, 4)$、$\mathrm{Union}(2, 4)$和$\mathrm{Union}(5, 6)$。剩下的集合是哪些？
2. 在@prop:dsu-lists所述的链表中，第1题中的合并一共重新标记了多少次？
3. 克鲁斯卡尔算法中哪些步骤是“查找”，哪些步骤是“合并”？
:::
