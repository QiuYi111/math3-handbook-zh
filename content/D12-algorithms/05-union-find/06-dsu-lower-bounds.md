---
title: 变体与下界
---

路径压缩会沿每条路径爬升两次：一次寻找根，一次修改父节点。两种变体在第一次爬升时就修改父节点。路径减半使路径上每隔一个节点成为其祖父节点的子节点。路径分裂使路径上每个节点成为其祖父节点的子节点。

::: algorithm alg:dsu-halving (用路径减半法求解)
一个不相交集森林中的元素 $x$。

1. 当$p(x) \neq x$时：
2. $\quad$集 $p(x) = p(p(x))$
3. $\quad$集 $x = p(x)$
4. 返回 $x$
:::

第2行把$x$挂到其祖父节点之下，第3行则跳到该祖父节点。因此查找只访问路径上的$x_0, x_2, x_4, \dots$，每个被访问的节点上移一层。路径分裂把第3行改为跳到旧父节点$p(x)$，因此会访问路径上的每个节点。下面是 Go 中的路径减半实现。测试`g != p`在父节点就是根节点时省去这次写入：

```go file=examples/D12/unionfind/forest.go region=halving
f.Steps++
for f.parent[x] != x {
    p := f.parent[x]
    g := f.parent[p]
    if g != p { // hang x below its grandparent and jump there
        f.parent[x] = g
        f.Changes++
        f.Steps++
    }
    f.Steps++
    x = g
}
return x
```

兰兰和本证明了：路径减半和路径分裂与按秩合并结合时，仍保持@thm:dsu-alpha的界限$O(m \, \alpha(n))$[@tarjan1984]。他们还证明了按大小合并（D1规则）也有同样的界限。@exr:dsu-halving-log-star用@sec:dsu-log-star的块证明了路径减半的较弱界限$O(m \log^{*} n)$。

不带按秩合并的路径压缩也很快，塔扬和范·莱文也分析了它[@tarjan1984]。其界限$O(m \log n)$由@exr:dsu-compression-only证明。章首的图显示，在随机合并下，这种结构比带秩的慢，但只慢一个小常数倍。

## 下界

因子$\alpha(n)$是否必要，或者能否通过更好的分析将其去掉？答案是，任何广泛类别的结构都无法避免它。以下两个结果都给出了一个关于两个变量@tarjan1975的函数$\alpha(m, n)$的上界。该函数也是阿克曼函数的一种逆函数，其增长与$m$无关，且如同$\alpha(n)$一样，在所有实际的$m$和$n$情况下，其值至多为一个很小的常数。

指针算法将集合保存在指向其他节点的节点中。每个元素都有一个节点，查找必须从该元素的节点出发，沿着指针追踪到其集合名称的节点。本章的森林都是指针算法。塔贾恩定理需要一个称为可分离性的条件，它大致表示不同集合的节点不会相互指向。本章所有的森林都满足这一条件。

::: theorem thm:dsu-lower-bound (不相交集合的下界) {lean="none: this library has no separable pointer algorithms and no cell probe model yet"}
1. 每个并查集问题的可分离指针算法，对于某一系列的$n - 1$次合并和$m \geq n$次查找操作，在$n$个元素上，需要$\Omega(m \, \alpha(m, n))$步[@tarjan1979]。
2. 在每个单元有$\log_2 n$位的单元探针模型中，对于某些由$m \geq n$个操作构成的操作序列，对$n$个元素进行的每个不相交集结构需要$\Omega(m \, \alpha(m, n))$次单元探针@fredman1989。
:::

单元探测模型只统计内存单元的读写，其余计算都免费。因此第二个界限适用于所有字长为$\log_2 n$位的 word RAM 上的结构，包括用算术运算计算地址的结构。塔扬1975年的论文还证明了$m \geq n$时上界为$O(m \, \alpha(m, n))$[@tarjan1975]，这是@thm:dsu-alpha的更精确形式。所以按秩合并加路径压缩在常数因子内是最优的。

下界的证明构造出困难的合并与查找序列，篇幅很长。R. Seidel 和 M. Sharir 在2005年给出了上界的更短证明[@seidel2005]。该证明按秩把森林分成上部和下部，再用递推式界定各部分查找的代价。这种分析称为自顶向下分析。反复分裂会得到同样的$O(m \, \alpha(n))$界限。

::: check chk:dsu-lower-bounds
1. 从 $x_0$ 出发，在路径 $x_0, x_1, \dots, x_5$ 上，以根节点 $x_5$ 为基准进行路径减半。哪些父节点会发生变化？
2. 为什么@thm:dsu-lower-bound的界限不与$O(1)$的界限相矛盾？后者是在@sec:dsu-problem的链表中做一次查找的界限。
3. 细胞探测模型是否计算秩的比较？
:::
