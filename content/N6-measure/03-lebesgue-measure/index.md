---
title: 外测度与勒贝格测度的构造
---

一个实数集合如果不是区间，它的长度是多少？@fig:omeas-opening展示了一种求解方法。集合$E$是一个区间，其中包含一系列趋近于$0.9$的点。我们用开区间覆盖$E$，并累加这些区间的长度。一个区间给出总长度$0.80$，两个区间给出$0.70$，而每个点都用一个短区间包围的覆盖则给出$0.41$。每一个更优的覆盖都会得到更小的总长度，且没有任何覆盖能比$0.3$更好，即区间部分的长度。所有覆盖中最好的总长度就是$E$的外测度，本章将它转化为勒贝格测度。

::: figure fig:omeas-opening {fig=n6-omeas-opening width=0.9}
底端的集合$E = [0.2, 0.5] \cup \{0.9 - 0.3 \cdot 2^{-n} : n \ge 0\} \cup \{0.9\}$，以及由开区间构成的$E$的三个覆盖。从上到下，总长度分别为$0.8$、$0.7$和$0.40875$。最后一个覆盖对每个点$0.9 - 0.3 \cdot 2^{-n}$配备一个长度为$0.04 \cdot 2^{-n}$的区间，对$n \le 5$个点而言，再为其余部分配备一个长度为$0.01$的区间。对点的区间取更短的长度会使总长度趋近于$0.3$。
:::

第一章说明，无法在$\mathbb{R}$的所有子集上定义长度；第二章给出了$\sigma$-代数和测度的框架。本章完善这一框架。外测度为每一个集合赋予一个大小，但不具备可加性（@sec:omeas-outer）。Carathéodory检验挑选出那些具有可加性的集合（@sec:omeas-caratheodory）；对于区间而言，这给出了包含Borel集合的$\sigma$-代数上的勒贝格测度（@sec:omeas-lebesgue，@sec:omeas-regularity）。相同的构造可以扩展任意预测度（@sec:omeas-extension），为每一个单调且右连续的函数给出测度（@sec:omeas-stieltjes），并适用于$\mathbb{R}^n$（@sec:omeas-rn）。最后一节证明了P1所默认的均匀律的存在性（@sec:omeas-link-p1）。

## 目标

学完本章后，你可以：

- 从覆盖出发计算外测度，并证明区间的外测度等于其长度；
- 证明：通过卡拉泰奥多里检验的集合构成一个$\sigma$-代数，并且该代数包含博雷尔集；
- 将一个可测集夹在紧集和开集之间；
- 把预测度延拓成测度，并构造单调右连续函数的勒贝格-斯蒂尔杰斯测度；
- 用二进制方块计数来估计平面测度，并把勒贝格测度与若尔当内容作比较；
- 证明勒贝格测度是$\mathbb{R}^n$上具有$m([0, 1]^n) = 1$的唯一平移不变测度。

## 先决条件

从第二章需要$\sigma$-代数（@def:salg-sigma-algebra）、博雷尔集（@def:salg-borel）、测度（@def:salg-measure）及其沿单调序列的连续性（@thm:salg-continuity），以及零测集（@def:salg-null-set）。从 N3 需要零测集（@def:leb-measure-zero）以及“区间不是零测集”这一定理（@thm:leb-interval-not-null）。你还需要胖康托集（@prop:leb-fat-cantor）、康托集（@def:cpt-cantor-set，@thm:cpt-cantor-set）和康托函数（@prop:bv-cantor-function）。从 N2 需要海涅-博雷尔定理（@thm:heine-borel）和若尔当内容（@def:content-zero，@def:jordan-measurable）。最后一节使用 P1 中的分布函数和分位函数（@def:distribution-function，@def:quantile-function）。
