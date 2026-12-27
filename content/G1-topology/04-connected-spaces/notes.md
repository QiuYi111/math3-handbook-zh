---
title: 补充阅读
---

## 历史

N3 讲述了连通集现有定义是如何出现的。N. J. Lennes 在1911年针对平面上的集合，用分离集给出了这一定义[@lennes1911]，@exr:tcon-lennes比较了他的形式与我们的形式。费利克斯·豪斯多夫在1914年出版的第一本一般拓扑学著作中写入了连通性[@hausdorff1914]。他在其中把集合的连通分支定义为它最大的连通子集，还定义了拟分支，即把连通集换成既开又闭的集合。因此，@prop:tcon-quasi这一对概念和这门学科一样古老。

布罗尼斯瓦夫·纳斯特与卡齐米日·库拉托夫斯基在1921年的一篇长文中研究了连通分支和割点[@knasterkuratowski1921]。他们的例子，包括去掉一个点就变成孤立点的连通集，说明了连通空间可以离区间有多远。梳状空间和拓扑学家的正弦曲线是同类中较温和的例子。在紧致豪斯多夫空间中连通分支与拟分支一致，这一点归功于 Šura-Bura，[@engelking1989, 定理6.1.23] 以@exr:tcon-sura-bura的形式给出了它。

## 它去了哪里

第5章加入紧致性，并由此得到@exr:tcon-compact-quasi的情形。第12章问的是：映射空间什么时候是路径连通的？也就是问两个映射能否由一条映射路径连接起来。这个问题是同伦论的起点：G5 用闭路及其变形定义基本群，并能区分$\mathbb{R}^2$与$\mathbb{R}^3$，而连通性做不到这一点。在复分析中，N5 研究区域，即平面上的开连通集，其中@thm:tcon-open-path-connected为积分提供路径。

## 其他书籍

[@munkres2000, 第3章] 讲了连通空间、路径连通空间、连通分支、路径分支和局部连通性，习题中有梳状空间和拓扑学家的正弦曲线。[@engelking1989, 第6章] 深入讲了连通性，包括拟分支、遗传不连通空间和连续统。Mathlib 把一个空间称为连通的，如果`ConnectedSpace`成立；称一个集合连通，如果`IsConnected`成立。像和乘积的结论是`IsConnected.image`和`isConnected_univ_pi`。一个点的连通分支是`connectedComponent`，`connectedComponent_subset_iInter_isClopen`把它放在拟分支之内。路径连通空间记为`PathConnectedSpace`，路径分支记为`pathComponent`，两个局部性质是`LocallyConnectedSpace`和`LocallyPathConnectedSpace`[@mathlib2026]。
