---
title: 补充阅读
---

## 历史

帕维尔·乌里松在一篇关于连通集势的长篇论文中证明了他的引理@urysohn1925。他于1924年8月在布列塔尼海岸游泳时溺水身亡，年仅26岁；这篇论文在他去世后的1925年发表。他用该引理证明了：一个有两点（注：原文如此）的连通正规空间至少有$\mathfrak{c}$个点，如@exr:ury-urysohn-paper所示。他还给出了一个可数的连通豪斯多夫空间，说明豪斯多夫性质不能代替正规性。该引理也包含了他的度量化定理，即第10章的定理。

海因里希·蒂茨于1915年证明了度量空间中闭集的延拓定理 [@tietze1915]。布劳威尔和勒贝格曾在欧几里得空间中证明过特殊情形。乌里松引理使该证明在正规空间中成立，而@exr:ury-tietze-normal表明该定理需要正规性。安德烈·廷霍夫于1930年为完全正则空间命名，并将它们嵌入区间的乘积中 [@tychonoff1930]，这就是@thm:ury-cube-embedding的内容。埃德温·休伊特于1946年用一个正则空间回答了乌里松的一个问题，在该空间上每个连续实值函数都是常数 [@hewitt1946]，从而表明正则空间不必是完全正则的。

## 后续章节

第九章证明立方体$[0, 1]^J$是紧致的，因此完全正则空间就是紧致豪斯多夫空间的子空间；它还利用@thm:ury-cube-embedding中的映射$e$构造 Stone–Čech 紧化。第十章把正则的第二可数空间嵌入希尔伯特立方体，从而证明乌里松度量化定理；它还把单位分解推广到仿紧空间上的无限覆盖。在G4中，单位分解用于粘合流形上的局部对象，如度量和积分；@thm:ury-manifold-embedding的嵌入于是成为惠特尼嵌入定理。在N6中，局部紧豪斯多夫空间上的乌里松引理给出了黎斯表示定理所需的函数，用于从正线性泛函构造测度。

## 其他书籍

[@munkres2000, Chapter 4] 讨论乌里松引理、蒂茨定理、单位分解和紧致流形的嵌入，第5章讨论完全正则空间。[@engelking1989, Chapters 1 and 2] 介绍该引理、该定理以及廷霍夫空间及其在立方体中的嵌入。[@steen1978] 中有休伊特空间，以及许多其他非完全正则的正则空间。在 Mathlib 中，乌里松引理是 `exists_continuous_zero_one_of_isClosed`，蒂茨定理是 `ContinuousMap.exists_restrict_eq`，带有类 `TietzeExtension`；完全正则空间是 `CompletelyRegularSpace`，并且结合 $T_1$ 就是 `T35Space` [@mathlib2026]。函数的支撑是 `tsupport`，有限单位分解和局部有限单位分解是 `PartitionOfUnity`，而正规仿紧空间中闭集的一个覆盖的单位分解的存在性由 `PartitionOfUnity.exists_isSubordinate` 给出。Mathlib 在 `ChartedSpace` 的基础上构建流形，@thm:ury-manifold-embedding 的光滑形式是 `exists_embedding_euclidean_of_compact`。
