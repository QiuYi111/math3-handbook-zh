---
title: 补充阅读
---

## 历史

低次部分早于定义出现。希尔伯特关于代数数域的报告中包含循环扩张的定理 90 [@hilbert1897]。因子集出现在舒尔关于射影表示的工作中 [@schur1904]，施赖埃尔首次系统处理了具有给定核（不必是阿贝尔群）的扩张 [@schreier1926]。布饶尔用因子集描述中心单代数 [@brauer1929]。贝尔看到，阿贝尔核的扩张类可以相加，而无需选择因子集 [@baer1934]。

高次部分源于拓扑学。霍普夫证明了空间的基本群决定了其第二同调群模去球面映射类的商，并给出了该商的公式 [@hopf1942a]。寻找各维数中的类似陈述，引出了群同调。艾伦伯格与麦克莱恩于1943年公布定义，弗罗伊登塔尔、霍普夫和埃克曼几乎同时独立得到它。艾伦伯格与麦克莱恩系列论文的第一篇 [@eilenbergmaclane1947] 讨论一般理论。霍赫希尔德于1950年给伽罗瓦上同调命名。沙普洛引理首次刊于霍赫希尔德与中山1952年的论文。朗与泰特于1958年讨论了射有限群和连续上链。本历史叙述依据 [@weibel1999]。

## 后续内容

第 7 章对李代数和结合代数重复这一框架。在那里，一阶群也由导子模内导子组成，二阶群仍是扩张。第 10 章有霍赫希尔德-塞尔谱序列，它比较一个群与其正规子群及商群。在低次时，它把@sec:grco-subgroups的限制映射补成一个正合序列。A8（有限群的表示）在$G$的射影表示中遇到$H^2(G, \mathbb{C}^\times)$。拟出版的卷册 T6（类域论）证明@sec:grco-brauer所述关于$\operatorname{Br}(\mathbb{Q}_p)$和$\operatorname{Br}(\mathbb{Q})$的两个结果。

Mathlib [@mathlib2026] 包含`groupCohomology`和棒分解`Rep.barComplex`。循环群的上同调群是`Rep.FiniteCyclicGroup.groupCohomologyIsoEven`和`groupCohomologyIsoOdd`，沙普洛引理是`groupCohomology.coindIso`。定理 90 是`groupCohomology.isMulCoboundary₁_of_isMulCocycle₁_of_aut_to_units`，文档称之为诺特的推广。扩张是结构`GroupExtension`，补子群是`GroupExtension.Splitting`。布饶尔群定义为`BrauerGroup`。

## 其他书籍

[@brown1982] 是一本群上同调教材，面向具备一定拓扑知识的读者，其中的群常常是无限的。[@serre1979] 讨论有限群、伽罗瓦上同调和布饶尔群，并借此引出局部类域论。[@neukirchschmidtwingberg2008] 从一开始就使用射有限群。
