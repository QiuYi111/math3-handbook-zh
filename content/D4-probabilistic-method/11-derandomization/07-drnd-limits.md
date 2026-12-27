---
title: 方法无法触及的内容
---

该方法需要一个容易计算、而且不会增大的量。本书有些证明并没有给出这样的量。

## 局部引理

第五章的局部引理表明，即使坏事件的平均数量很大，依赖关系有限的坏事件也可能全部发生。此时，用坏事件数量的条件期望已无济于事。第五章中 Moser 和 Tardos 的算法通过随机修复找到一个好的状态@mosertardos2010。J. Beck 给出了首个确定性多项式算法，但其条件比局部引理强得多@beck1991。K. Chandrasekaran、N. Goyal 和 B. Haeupler 把 Moser 和 Tardos 的算法变成了确定性的。他们对修复记录应用条件期望法，所用的条件比局部引理稍强@chandrasekarangoyalhaeupler2013。

## 斯宾塞定理

Spencer 定理（@thm:dsc-spencer）给出在 $n$ 个点上平衡 $n$ 个集合的着色，其偏差为 $\sqrt{n}$ 阶。@thm:drnd-set-balancing 的算法只能达到 $\sqrt{2 n \ln(2n)}$。第10章中达到 $\sqrt{n}$ 阶的算法是随机游走（@sec:dsc-algorithms）。N. Bansal 和 J. Spencer 把 Bansal [@bansal2010] 的随机游走算法变成了确定性的 [@bansalspencer2013]。A. Levy、H. Ramadas 和 T. Rothvoss 后来找到了另一种确定性算法。他们用按权重选取的步骤代替随机游走，这些步骤相当于一个悲观的估计量 [@levyramadasrothvoss2017]。

## 随机性作为一种资源

目前还不知道有什么通用规则能把所有多项式时间的随机化算法变成多项式时间的确定性算法。这个问题属于 D14 计算复杂性，D15 随机化算法专门讨论随机化算法本身。性质比$k$-独立更弱、点数少得多的样本空间也是这一理论的一部分。

第12章转向阈值：一种随机结构的性质，当参数增大时会突然出现。

::: check chk:drnd-limits
1. 为什么需要局部引理时，坏事件数量的条件均值帮不上忙？
2. 举出第10章中一个@thm:drnd-set-balancing没有把它变成确定性算法的结果。
3. Levy、Ramadas 和 Rothvoss 的算法用了本章的哪个工具？
:::
