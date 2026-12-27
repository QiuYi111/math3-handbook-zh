---
title: 练习
---

::: exercise exr:npc-encode-graph {level=1}
将顶点为 0, 1, 2, 3 的4-圈写成邻接矩阵编码，并写成二进制边列表（先写顶点数）。每种编码有多少位？在每种编码下，给出一个不对应任何图的字符串。
:::

::: exercise exr:npc-certificates-hand {level=1}
为这些“是”实例给出证书，并说明验证器对每个实例检验什么。这些实例是：图 @fig:npc-complement 在 $k = 2$ 下的 CLIQUE；该图的补图 $\overline G$ 的 HAM-CYCLE；$(7, 11, 13, 17, 19;\ 50)$ 的 SUBSET-SUM；221 的 COMPOSITE。
:::

::: exercise exr:npc-reduce-hand {level=1}
将 @prop:npc-independent-clique 中的归约应用于顶点为 1, 2, 3, 4, 5 的路径，并取 $k = 3$。画出 $\overline G$，在图中找出一个含3个顶点的团，并检验它是该路径的独立集。
:::

::: exercise exr:npc-unary-subset-sum {level=2}
设 UNARY-SUBSET-SUM 为将所有数字以一进制表示的 SUBSET-SUM，形式如 $1^{a_1} 0 1^{a_2} 0 \cdots 0 1^t$。证明该问题属于 P 类。为何这不能说明 SUBSET-SUM 属于 P 类？
:::

::: exercise exr:npc-divisor-search {level=2}
设 DIVISOR 为所有二进制数对 $(x, y)$ 的集合，其中 $x$ 有一个因数 $d$ 满足 $2 \le d \le y$。证明 DIVISOR 属于 NP。证明一个判定 DIVISOR 的过程，经过 $O((\log x)^2)$ 次调用就能找出 $x$ 的素因数分解。
:::

::: exercise exr:npc-preorder {level=2}
证明对每个 $A$ 都有 $A \le_p A$。证明若 $A \in \mathrm{P}$，且 $B$ 既不是 $\emptyset$ 也不是 $\{0, 1\}^*$，则 $A \le_p B$。为什么 $B$ 必须既不是这两个集合中的任何一个？
:::

::: exercise exr:npc-union-intersection {level=2}
证明 NP 在并和交运算下是封闭的：如果 $A, B \in \mathrm{NP}$ 属于 NP，那么 $A \cup B$ 和 $A \cap B$ 也属于 NP。同样地，证明 P 也在并和交运算下是封闭的。
:::

::: exercise exr:npc-search-ham {level=2}
设 $D$ 判定 HAM-CYCLE。给出一个算法，对于有 $m$ 条边的图，当 $G$ 存在哈密顿圈时，至多调用 $D$ $m + 1$ 次就能找出一个这样的圈。证明最后留下的边构成一个哈密顿圈。
:::

::: exercise exr:npc-one-tape {level=3}
证明：一台有 $k$ 条带、运行时间为 $t(n) \ge n$ 的图灵机，可以被一台单带图灵机在时间 $O(t(n)^2)$ 内模拟。提示：将 $k$ 条带放在一条带的 $k$ 条轨道上，并在每个读写头的位置做标记。模拟的一步要在已使用的带上扫描两次。
:::

::: exercise exr:npc-space {level=3}
一台机器若在输入长度为$n$时最多访问$p(n)$个单元格，则称其在多项式空间中运行。证明@thm:npc-np-in-exp的搜索可在多项式空间内完成，因此所有NP问题均可在多项式空间中被判定。为何时间复杂度无法体现同样的性质？
:::

::: exercise exr:npc-p-np-conp {level=3}
证明若 $\mathrm{P} = \mathrm{NP}$，则 $\mathrm{NP} = \mathrm{coNP}$。同时证明若某个 NP-完全问题属于 coNP，则 $\mathrm{NP} = \mathrm{coNP}$。
:::

::: exercise exr:npc-halting {level=3}
设 HALT 为所有数对 $(M, x)$ 的集合，其中图灵机 $M$ 在输入 $x$ 上停机。证明 HALT 是 NP-难的。提示：对于带有验证器 $V$ 的问题 $A \in \mathrm{NP}$，将 $x$ 映射到如下机器：它依次尝试 $x$ 的所有证书，遇到有效的就停机。
:::

::: exercise exr:npc-edmonds-paper {level=4 source=edmonds1965}
Edmonds [@edmonds1965] 在一段题外话中解释了他所说的有效算法，即好算法。阅读它。陈述他的观点及理由，并与类 P 比较。然后解释为什么 Tutte-Berge 公式给出了最大匹配的大小，从而为“$G$ 是否有 $k$ 条边的匹配？”这个问题的两个答案都给出简短证书。因此，即使没有他的算法，这个问题也属于 $\mathrm{NP} \cap \mathrm{coNP}$。
:::

::: exercise exr:npc-hartmanis-paper {level=4 source=hartmanis1965}
Hartmanis 和 Stearns [@hartmanis1965] 按多带图灵机的运行时间定义问题类。阅读他们关于时间复杂度类的定义及其层次定理。陈述该定理，并解释为什么它表明 P 是 EXP 的真子集。
:::

::: exercise exr:npc-ladner-paper {level=4 source=ladner1975}
Ladner [@ladner1975] 构造了一个属于 NP、但既不属于 P 也不是 NP-完全的问题，前提是 $\mathrm{P} \ne \mathrm{NP}$ 成立。阅读该构造。该集合在某些输入长度范围内与一个 NP-完全问题一致，在另一些范围内为空，这些范围由一个较慢的计算选定。解释为什么每个多项式时间机器都会在某些范围内出错，为什么从该 NP-完全问题出发的每个归约都会在某些范围内出错，以及为什么该集合仍属于 NP。
:::

::: exercise exr:npc-fortnow-paper {level=4 source=fortnow2009}
Fortnow [@fortnow2009] 描述了一个 $\mathrm{P} = \mathrm{NP}$ 成立的世界，并介绍了证明 $\mathrm{P} \ne \mathrm{NP}$ 的几种方法及它们遇到的障碍。概述他对那个世界的描述，列出这些方法以及每种方法未能成功的原因。其中哪些遇到了 Baker、Gill 和 Solovay 的障碍 @sec:npc-conp？
:::

::: exercise exr:npc-adder-compute {level=2 compute=true}
编写一台加两个二进制数的图灵机，并用 `Run` 从 `examples/D12/np` 运行它。将输入按列排列：每位一列，从最低位开始，每列存放该位上两个数的二进制位。对所有 $n$ 位的数对，在 $n \le 7$ 下统计步数。再与一台输入为 $x + y$ 的单带图灵机比较，即两个数一个接一个排列：它的步数如何增长？
:::
