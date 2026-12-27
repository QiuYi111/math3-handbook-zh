---
title: 用条件期望去随机化
---

彼得森图有15条边。一个随机顶点集以概率$1/2$割断每条边，因此 D1 得出结论：存在一个割至少包含8条边（@prop:large-cut）。该证明没有指出这样的割。我们能否不用随机位，也不查看全部$2^{10}$个顶点集，就找到它？

::: figure fig:drnd-opening {fig=d4-drnd-opening width=1}
条件期望法在彼得森图上的应用。(a) 顶点按顺序$0, 1, \dots, 9$放置；每个顶点放到与其已放置邻居中的多数位于相反的一侧，平局时放到较轻的一侧。12条粗边被割断。(b) 每一步后割的大小的条件期望：从$7.5$开始，从不下降，最终等于所找到的割的大小12。彼得森图没有超过12条边的割。
:::

答案是肯定的，工具就是均值本身。一次放置一个顶点。给定目前已选定的两侧，割的大小的均值等于下一步两个均值的平均，所以总有一种选择不会使它下降。最后，均值就是该割的大小。

本章把第一矩法的证明转化为算法。条件期望法可求大割、满足多数子句的赋值，以及使$K_n$中只有少数单色团的着色。在游戏中，它为防守方给出策略。当条件均值难以计算时，具有同样平均性质的上界可以代替它。若证明只用到$k$-wise 独立性，则可在小样本空间中搜索，代替随机选择。本章最后给出这类空间大小的下界。

## 学习目标

学完本章后，你可以：

- 对割、$k$-SAT 公式和$K_n$的着色运用条件期望法；
- 证明 Erdős–Selfridge 定理，并将其应用于拉姆齐游戏；
- 构造悲观估计器，并用确定性算法平衡一个集合系统，使其偏差小于$\sqrt{2n \ln(2m)}$；
- 用素域上的多项式构造$k$-wise 独立变量，并搜索这样的空间；
- 证明：由$n$个非常数变量构成的$k$-wise 独立空间至少有$\sum_{i \le k/2} \binom{n}{i}$个点；
- 把本章的算法写成程序并运行。

## 预备知识

来自 D1：割（@def:dp-cut，@prop:large-cut）、有限空间上的期望（@def:expectation-finite，@thm:linearity-expectation-finite）、指示变量（@def:indicator-variable）、拉姆齐数（@def:ramsey-number）和单色团（@def:monochromatic）。来自 P1：条件概率（@def:conditional-probability）、给定一个值时的条件期望（@def:conditional-expectation-value）、独立随机变量（@def:independent-random-variables，@thm:expectation-product-independent）、两两独立（@prop:pairwise-not-mutual）、并集界（@thm:union-bound）和马尔可夫不等式（@thm:markov-inequality）。来自 A1：域（@def:field）、线性无关（@thm:exchange）和标准正交组（@def:inner-product，@thm:orthogonal-independent）。来自第 1 章：一阶矩方法（@rem:fmm-method）和单色团的平均个数（@eq:fmm-ramsey-mean）。来自第 2 章：通过删除法得到独立集（@thm:altr-independent）。来自第 10 章：偏差（@def:dsc-discrepancy）和随机着色（@thm:dsc-random）。
