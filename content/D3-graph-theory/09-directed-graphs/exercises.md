---
title: 练习
---

::: exercise exr:dig-topological-count {level=1}
设$D$为有向无环图。$D$有且仅有一个拓扑序当且仅当$D$存在一条有向哈密顿路径。
:::

::: exercise exr:dig-strong-components {level=1 compute=true}
弧为$12$、$21$、$23$、$34$、$45$、$53$、$46$、$67$、$78$和$86$。求强连通分量和缩点图。用`examples/D3/digraph`中的`Strong`和`Condensation`检查你的答案。
:::

::: exercise exr:dig-scores {level=1 compute=true}
利用@thm:dig-landau-scores列出五个顶点的竞赛图的所有得分序列，并用`Landau`检查这个列表。其中哪些属于强竞赛图？
:::

::: exercise exr:dig-transitive-triangle {level=2}
证明：竞赛图是传递的，当且仅当它没有长度为3的有向环。
:::

::: exercise exr:dig-count-n4 {level=2 compute=true}
在顶点集$\{1, 2, 3, 4\}$上有$2^6 = 64$个竞赛图。统计其中具有@fig:dig-landau中四种得分序列的竞赛图各有多少个。用`Scores`验证计数，并遍历全部64个竞赛图逐一检查。
:::

::: exercise exr:dig-unique-path {level=2}
证明传递竞赛图恰好只有一条哈密顿路径。
:::

::: exercise exr:dig-de-bruijn-3-2 {level=2}
画出$B(3, 2)$，求出一条欧拉回路，并为$k = 3$和$n = 2$写下一个德布鲁因序列。把它与`DeBruijn(3, 2)`比较。
:::

::: exercise exr:dig-three-kings {level=2}
设$T$是竞赛图，其中没有顶点击败所有其他顶点。证明$T$至少有三个国王。提示：若$u$被某个顶点击败，则在击败$u$的顶点构成的子竞赛图中，任取一个国王，它也是$T$的国王。
:::

::: exercise exr:dig-robbins-dfs {level=3}
设$G$是无桥连通图。从根$r$开始做深度优先搜索，把每条树边定向为远离$r$的方向，把其他每条边定向为指向$r$的方向。证明所得有向图是强连通的。这就是`examples/D3/digraph`中的`Orient`。
:::

::: exercise exr:dig-camion-direct {level=3}
直接证明：有$n \ge 3$个顶点的强竞赛图$T$有哈密顿回路。先证明$T$有有向环，取一个最长的有向环，再证明它的长度为$n$。
:::

::: exercise exr:dig-strong-scores {level=3}
设$s_1 \le \dots \le s_n$为竞赛图$T$的得分序列。证明$T$是强连通的当且仅当$s_1 + \dots + s_k > \binom{k}{2}$对$1 \le k < n$成立。
:::

::: exercise exr:dig-richardson-strong {level=3}
设$D$是强连通有向图，没有奇长的有向环。固定一个顶点$r$。证明从$r$到任一顶点$v$的所有有向途径的长度奇偶性都相同。然后证明与$r$距离为偶数的顶点集合是一个核。
:::

::: exercise exr:dig-insertion-count {level=3}
有一个算法，在$n$个顶点的竞赛图中找一条哈密顿路径。它只通过询问两个顶点之间谁赢来了解这个竞赛图。证明在最坏情况下，它至少要询问$\log_2 n!$次。提示：按传递竞赛图的情形来回答。
:::

::: exercise exr:dig-robbins-paper {level=4}
阅读 H. E. Robbins 的论文 [@robbins1939]。陈述该论文所解决的交通问题，并将其证明与 @thm:dig-robbins的证明进行比较。
:::

::: exercise exr:dig-landau-paper {level=4}
阅读 H. G. Landau 关于得分结构的论文@landau1953。是关于动物社会的哪个问题促使他研究得分序列的？把他对@thm:dig-landau-scores的证明与用霍尔定理给出的证明作比较。
:::

::: exercise exr:dig-semi-kernel-paper {level=4}
阅读 V. Chvátal 和 L. Lovász 的短文 [@chvatal1974]。把他们的定理改写成@def:dig-semi-kernel的形式，并比较他们的证明与@thm:dig-semi-kernel的证明。
:::
