---
title: 相关不等式：Harris、FKG 与四函数定理
---

画出$G(6, 1/2)$。它包含三角形的概率约为$0.823$。现在假设你知道这个图是连通的。那么三角形是更可能、更不可能，还是不变？当边被添加时，这两个性质依然成立。本章证明这些性质彼此帮助：在连通性的条件下，三角形出现的概率约为$0.866$。对于$(0, 1)$中的每一个$p$，连通性使得三角形至少同样可能，且对这类性质的每一对也是如此。

::: figure fig:corr-opening {fig=d4-corr-opening width=1}
$\{1, 2, 3\}$的八个子集，按包含关系排序；集合$\{1, 3\}$写作$13$。（a）包含$1$或同时包含$2$和$3$的上集$\mathcal{U}$。（b）最多包含一个元素的下集$\mathcal{D}$。在均匀测度$\mu(\mathcal{U}) = 5/8$和$\mu(\mathcal{D}) = 1/2$下，但$\mu(\mathcal{U} \cap \mathcal{D}) = 1/8$，小于乘积$5/16$。
:::

这里是有限集合的所有子集构成的族，按包含关系排序。如果事件在取的集合更大时仍然成立，它就是上集。T. E. Harris 在 1960 年证明：在乘积测度下，两个上集正相关 [@harris1960]。R. Ahlswede 和 D. E. Daykin 在 1978 年发现了支撑这一结论及其推广的一个不等式，即四函数定理 [@ahlswede1978]。

本章证明这些结果，并把它们用于随机图、相交族和渗流。最后两节转向负相关：不相交发生和均匀生成树。

## 目标

学完本章后，你可以：

- 判断一个集合族或图的性质是上集（up-set）还是下集（down-set）；
- 对点的个数作归纳，证明 Harris 不等式，并将其用于递增事件的交；
- 证明四函数定理，并由此推出 Daykin、FKG 和 Holley 不等式；
- 检查一个测度是否是对数超模的，并找出一个不是对数超模的测度；
- 用 van den Berg–Kesten 不等式，估计两个递增事件不相交发生的概率的上界；
- 对一个小集合的所有子集计算精确平均，并用程序检验每个不等式。

## 先决条件

来自 F1：偏序（@def:partial-order）和幂集（@def:power-set）。来自 N6：乘积测度（@def:fub-product-measure）。来自 P1：协方差（@def:covariance）。来自 P3：渗流中方盒的穿越（@ex:indep-percolation）。来自 D1：生成树（@def:spanning-tree）、完美匹配（@def:perfect-matching）和平面图（@def:plane-graph）。来自第 4 章：二项随机图与均匀随机图（@def:gnp-model）、单调图性质（@def:gnp-monotone）和@prop:gnp-monotone-coupling。来自第 5 章：@thm:lll-general。
