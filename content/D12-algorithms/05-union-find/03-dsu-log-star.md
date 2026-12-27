---
title: 路径压缩与 log* n 的界
---

一个 find 操作从某个节点出发，沿路径爬到它的根。爬升结束后，find 就知道根在哪里，于是可以把路径上的每个节点都直接挂到根下面。这就是**路径压缩**。它至多使 find 的代价翻倍，而且以后对这些节点的 find 只需一步。

::: algorithm alg:dsu-find (带路径压缩的查找)
输入：不相交集森林中的元素$x$。

1. 置$r = x$
2. 当$p(r) \neq r$时：置$r = p(r)$
3. 当$p(x) \neq r$时：
4. $\quad$置$y = p(x)$，再置$p(x) = r$，再置$x = y$
5. 返回$r$
:::

第1、2行爬到根。第3、4行再沿路径爬一遍，把每个节点的父节点都设为根。@fig:dsu-compression展示了一条含五个节点的路径上的效果。下面是 Go 中的 find 代码：

```go file=examples/D12/unionfind/forest.go region=find
root := x
f.Steps++
for f.parent[root] != root { // climb to the root
    root = f.parent[root]
    f.Steps++
}
for f.parent[x] != root { // path compression: hang each node of the path below the root
    next := f.parent[x]
    f.parent[x] = root
    f.Changes++
    x = next
}
return root
```

::: figure fig:dsu-compression {fig=d12-dsu-compression width=0.9}
$x_0$展示了路径压缩前后的情况。路径$x_0, x_1, x_2, x_3, x_4$向上爬到根$x_4$，其上的节点下面挂着子树$T_0, \dots, T_3$。经过 find 后，路径上的每个节点都成为根的子节点。各节点中的秩不变。
:::

使用路径压缩后，@sec:dsu-rank的界依然成立，因为压缩不改变秩。但这个界现在已经远非紧的。开头的图显示，当$n = 10^6$时，find 的平均路径长度仍接近2个节点。本节证明 J. E. Hopcroft 和 J. D. Ullman [@hopcroft1973b] 的界$O(m \log^{*} n)$。@sec:dsu-alpha证明了更好的界$O(m \, \alpha(n))$。

## 迭代对数

::: definition def:dsu-log-star (迭代对数与塔函数)
设$\log_2^{(0)} x = x$且$\log_2^{(i)} x = \log_2 \log_2^{(i-1)} x$，只要$\log_2^{(i-1)} x > 0$成立。实数$x \geq 1$的**迭代对数**是
$$ \log^{*} x = \min \{ i \geq 0 : \log_2^{(i)} x \le 1 \} . $$
塔函数满足$t(0) = 1$，且对于$j \geq 1$，有$t(j) = 2^{t(j-1)}$。
:::

::: lean def:dsu-log-star
:::

迭代对数计数的是：要对$x$反复应用$\log_2$多少次，才能使它降到至多1。塔函数从$1, 2, 4, 16, 65536, 2^{65536}$开始，而$t(5)$有19,729个十进制数字。两个函数在这一意义下互为反函数：$\log^{*} x \le j$当且仅当$x \le t(j)$。为证明这一点，对$j$进行归纳。当$j = 0$时，这就是定义。当$x > 1$时，$\log^{*} x = 1 + \log^{*}(\log_2 x)$，并且$\log_2 x \le t(j - 1)$当且仅当$x \le t(j)$。

因此，当$17 \le x \le 65536$时$\log^{*} x = 4$；当$65536 < x \le 2^{65536}$时$\log^{*} x = 5$。可观测宇宙中的原子数约为$10^{80} < 2^{266}$，所以计算机所能表示的每个数的$\log^{*}$至多为5。

## 按秩分块

Hopcroft 和 Ullman 把秩划分成块。对于$r \geq 1$，秩$r$位于块$B(r) = \log^{*} r$中，秩0位于块0中。所以块0是$\{0, 1\}$；对于$j \geq 1$，块$j$是从$t(j - 1) + 1$到$t(j)$的区间。@fig:dsu-rank-blocks展示了前五个块。

::: figure fig:dsu-rank-blocks {fig=d12-dsu-rank-blocks width=0.9}
从0到65536的秩按$\log^{*}$分块。块$j \geq 1$从$t(j - 1) + 1$到$t(j)$，块2到块4的宽度遵循秩的$\log_2 \log_2$。每个块下方标出其节点的界$n/t(j)$（来自@lem:dsu-rank-count），以及分摊到每个节点的费用上界$t(j)$。
:::

由@prop:dsu-rank-properties可知，每个秩至多为$\log_2 n$。当$n \geq 2$时，最大的块至多有$\log^{*}(\log_2 n) = \log^{*} n - 1$个秩，所以总共至多用到$\log^{*} n$个块。由@lem:dsu-rank-count可知，块$j \ge 1$中只有少量节点：
$$ \sum_{r = t(j-1)+1}^{t(j)} \frac{n}{2^r} < \frac{n}{2^{t(j-1)}} = \frac{n}{t(j)} . $$

::: theorem thm:dsu-log-star (Hopcroft 与 Ullman) {lean="none: the proof needs the cost of path compression over a sequence of operations, which this library has not stated yet"}
在$n \geq 2$个元素上使用按秩合并与路径压缩。那么$m$次操作在它们的查找路径上总共至多访问$2m(\log^{*} n + 1) + n \log^{*} n$个节点，因此代价为$O(m \log^{*} n)$步。
:::

::: proof
每个操作至多执行两次查找，其余部分耗时$O(1)$步。考虑一次路径为$x_0, x_1, \dots, x_s$的查找，其中$x_s$是根。路径上的每个节点，要么把费用记到这次查找上，要么记到该节点自身上。

把根$x_s$及其子节点$x_{s-1}$的费用记到查找上。还要把每个父节点$x_{i+1}$位于不同块的节点$x_i$的费用记到查找上。沿路径，秩的性质由@prop:dsu-rank-properties给出，因此块至多变化$\log^{*} n - 1$次。所以每次查找至多有$\log^{*} n + 1$项费用，所有查找至多有$2m(\log^{*} n + 1)$项费用。

把其他每个节点$x_i$的费用记到该节点自身上。这样的节点及其父节点都不是根，并且位于同一块中。路径压缩使根$x_s$成为$x_i$的新父节点。旧父节点$x_{i+1}$不是根，所以$x_i$的父节点的秩至少增加1。

现在统计记到秩为$r$的节点$x$上的费用。由于$x$不是根，$r$保持不变。每次当$\mathrm{rank}(p(x))$位于$r$所在的块中时，就会产生一项费用，并且每项费用都会使$\mathrm{rank}(p(x))$增加。块0有2个秩，所以如果$r$位于块0中，$x$至多得到1项费用。块$j \geq 1$中的秩$r$在该块中只留下少于$t(j)$个更大的秩，所以$x$得到的费用少于$t(j)$项。

获得费用的节点到最后都不是根，并且保持各自的秩。由上面的求和可知，块$j \geq 1$中这样的节点少于$n/t(j)$个，所以它们总共获得的费用少于$n$项。块0中至多有$n$个这样的节点，每个至多1项费用。总共有至多$\log^{*} n$个块，所以这些节点总共至多获得$n \log^{*} n$项费用。把记到查找上的费用加上，并利用$n \le m$。
:::

该证明不依赖于操作的顺序。它只需要三个事实：沿路径秩会增大，秩高的节点很少，并且每项记到节点上的费用都会使其父节点的秩增大。@sec:dsu-alpha的证明也用到同样的三个事实，只是用一个比塔函数增长快得多的函数来衡量父节点秩的增长。

::: check chk:dsu-log-star
1. 计算$\log^{*} 3$、$\log^{*} 16$、$\log^{*} 17$和$\log^{*} 10^{9}$。
2. 秩1、2、5和20分别位于哪些块中？
3. 在证明中，为什么把根$x_s$的费用记到查找上，而不是记到某个节点上？
:::
