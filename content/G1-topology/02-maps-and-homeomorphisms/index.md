---
title: 连续映射与同胚映射
---

在N3中，度量空间之间的映射连续，当且仅当靠近$x$的点映射到靠近$f(x)$的点。N3第5章证明，这等价于每个开集的原像都是开集（@thm:mcont-open-preimage）。第二种形式仅使用开集，因此适用于每一个拓扑空间，本章将其作为定义，如@fig:tmap-opening所示。

::: figure fig:tmap-opening {fig=g1-tmap-opening width=1}
映射$f(x, y) = x^2 + y^2$将平面映射到$\mathbb{R}$。开区间$V = (1, 2.25)$的原像为阴影的开放环。环上的每个点$p$都有一个内含于环的圆盘$B$，且$f(B)$是内含于$V$的区间。
:::

本章首先证明该定义与N3中的形式相同：以闭集、每点的邻域以及基来定义。接着通过复合、限制以及将映射粘贴在闭集上，构建连续映射。当一个同胚将两个空间连接时，这两个空间在拓扑上是相同的。本章找到了圆去掉一点与直线之间的同胚，以及直线与一个区间之间的同胚。同时，也找到了一个连续双射，其逆映射不连续。

开映射将开集映为开集，闭映射将闭集映为闭集。一组映射可给出定义域上的最粗拓扑，或目标空间上的最细拓扑，使得所有映射连续。第三章正是通过这种方式构建子空间、积空间和商空间。本章末尾讨论序列：连续映射保持极限，但一般情况下逆命题不成立。

## 目标

学完本章后，你可以：

- 证明拓扑空间之间的映射是连续的，可用开集、闭集、邻域、基或子基来刻画；
- 通过复合、限制和粘贴构造连续映射；
- 证明两个空间在简单情况下是同胚的，并找出既是连续双射又不是同胚的映射。
- 判断一个映射是否为开映射或闭映射；
- 描述一组映射的初始拓扑和最终拓扑，并利用它们的普遍性质；
- 说明为什么一般的空间中不能用序列的极限来判断连续性。

## 先决条件

第一章你需要了解拓扑、闭集、闭包、邻域、收敛序列、基、子基以及拓扑之间的比较（@def:tsp-topology，@def:tsp-closed，@def:tsp-closure，@def:tsp-neighbourhood，@def:tsp-convergence，@def:tsp-basis，@def:tsp-subbasis，@prop:tsp-subbasis-generates，@def:tsp-finer，@prop:tsp-cocountable-sequences）。从N3部分你需要了解度量空间中的连续映射和同胚（@def:mcont-continuous，@thm:mcont-open-preimage，@def:mcont-homeomorphism，@prop:mcont-sequential），以及$\mathbb{R}$的连通子集，用于两个练习题。
