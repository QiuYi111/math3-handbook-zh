---
title: 补充阅读
---

## 历史

介值定理比连通集的概念出现得更早。伯纳德·波尔查诺于1817年不借助几何证明了它[@russ1980; @oconnor2005b]，N1 讲述了这个故事。他证明背后所用的区间性质，又过了一个世纪才以如今的形式出现。

格奥尔格·康托尔于1883年在他的点集系列论文第五部分中给出了第一个定义[@cantor1883]。他称一个点集是连通的，如果对每个$\varepsilon > 0$，它的任意两点都能用集合中有限多个点连接起来，且步长都小于$\varepsilon$。这就是@sec:mcon-components中的ε链。康托尔随后把连续统定义为一个完备集，并且在这个意义下连通。按他的定义，$\mathbb{Q}$是连通的，而@exr:mcon-epsilon-chains表明他的定义只有在紧集上才与现在的定义一致。

卡米尔·若尔当与阿瑟·舍恩弗利斯研究的是平面中的闭有界集，链的定义在这类集合上表现良好[@wilder1978]。对非闭集它就不成立了，现在的定义出现在1905年至1914年之间。N. J. 莱恩斯于1905年宣布了它，并于1911年发表[@lennes1911]：一个集合是连通的，如果它不能表示成两个非空集合的并，且这两个集合中任何一个都不含另一个的极限点。弗里杰什·里斯给出了类似的定义，费利克斯·豪斯多夫把它写进了1914年的著作[@hausdorff1914]。豪斯多夫还把集合的连通分量定义为它最大的连通子集。雷蒙德·怀尔德在一篇短文中追溯了这段历史[@wilder1978]。

1921年布罗尼斯瓦夫·克纳斯特和卡齐米日·库拉托夫斯基的长篇论文[@knasterkuratowski1921]使连通集成为一门独立的研究课题。文中研究了连通分量和割点，并给出了平面中的一个连通集，去掉一个点后就变成完全不连通的。瓦茨瓦夫·西尔皮恩斯基于1918年证明：至少包含两个非空闭集的连续统，不可能是可数多个不相交非空闭集的并[@sierpinski1918]。习题@exr:mcon-sierpinski对$[0, 1]$证明了这一点。

## 它去了哪里

第8章用压缩映射证明不动点定理，并与不需要压缩的@ex:mcon-fixed-point的不动点作比较。第11章中，赋范空间之间映射的中值不等式适用于包含任意两点间线段的集合。在开连通集上，它说明导数为零的映射是常值映射，如@exr:mcon-discrete-values所示。在复分析（N5 的主题）中，域是平面上的开连通集。@thm:mcon-open-path-connected中的路径承载积分，而连通性使得在一个小圆盘上为零的全纯函数处处为零。在书架 G 上，关于拓扑学的分册定义了拓扑空间的连通性和道路连通分量，并用基本群区分割点无法区分的空间，如$\mathbb{R}^2$和$\mathbb{R}^3$。

## 其他书籍

[@rudin1976, 第2章] 采用伦内斯的方法，通过分离集来定义连通集，并证明 $\mathbb{R}$ 中的连通子集是区间。[@pugh2015, 第2章] 讨论了连通性与路径连通性，配有大量图表。[@tao2016b, 第2章] 讨论了度量空间中的连通空间，中间值定理作为推论出现。[@searcoid2006] 讨论了度量空间中的连通性，包含许多例子。[@munkres2000, 第3章] 讨论了拓扑学中的一般连通空间与路径连通空间，涉及连通分量、路径分量和局部连通性。Mathlib 将一个集合称为预连通，当它没有分离（`IsPreconnected`）；称为连通，当它既没有分离又非空（`IsConnected`）。根据 `isPreconnected_iff_ordConnected`，$\mathbb{R}$ 中的区间是其预连通子集，中间值定理为 `IsPreconnected.intermediate_value`。像与闭包分别为 `IsPreconnected.image` 和 `IsConnected.closure`。点的连通分量为 `connectedComponent`，完全不连通的空间为 `TotallyDisconnectedSpace`。路径为 `Path`，路径连通集为 `IsPathConnected`，`IsPathConnected.isConnected` 和 `IsOpen.isConnected_iff_isPathConnected` 是 @thm:mcon-path-connected 和 @thm:mcon-open-path-connected [@mathlib2026]。
