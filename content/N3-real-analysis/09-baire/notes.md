---
title: 补充阅读
---

## 历史

卡尔·魏尔斯特拉斯于1872年7月18日向柏林科学院提交了他的处处无导数的连续函数。他本人没有发表它。保罗·杜布瓦-雷蒙于1875年印行了该函数及其证明[@duboisreymond1875]。@prop:baire-weierstrass-function的证明就是魏尔斯特拉斯的证明，其中条件$ab > 1 + \tfrac{3\pi}{2}$对奇整数$b$成立。高木贞治于1903年在一篇两页的短文中给出了更简单的锯齿波例子[@takagi1903]。皮特·阿拉特和川村基子综述了这一函数后来的工作[@allaart2012]。戈弗雷·哈罗德·哈代于1916年去掉了额外的条件。他证明了当$ab \ge 1$时，$W$没有有限导数，并且满足@exr:baire-holder中的界[@hardy1916]。

本章定理有两个来源。威廉·福格·奥斯古德于1897年证明：若一个连续函数序列在区间内每一点都收敛，则该序列在某个子区间上有界。他的证明使用了实数轴上的定理形式@osgood1897。勒内·贝尔于$\mathbb{R}^n$年在其1899年的博士论文中证明了该定理。他命名了第一范畴集和第二范畴集，研究了连续函数的极限，并证明了@thm:baire-class-one以及@exr:baire-class-one-closed的逆命题@baire1899。维托·沃尔泰拉早在1881年作为比萨大学的学生就已证明，直线上不存在恰好在有理点处连续的函数（@cor:baire-no-rational-continuity）@oconnor2013v。

波兰学派把这一定理推广到函数空间。斯特凡·巴拿赫与胡戈·施泰因豪斯于1927年在一篇关于@thm:baire-uniform-boundedness第二部分奇点凝聚的论文中证明了统一有界原理[@banachsteinhaus1927]。1931年，巴拿赫与斯特凡·马祖尔凯维奇在同一卷的两篇论文中证明：在某一点有导数的函数构成$C[0, 1]$的一个稀疏集[@banach1931；@mazurkiewicz1931]。约翰·奥克斯托比的著作将范畴意义下的稀疏集与测度为零的集合相比较，并说明这两个“小集合”概念在多大程度上一致[@oxtoby1980]。

## 本章定理的去向

第10章证明：紧空间上一个每点有界的等度连续族一致有界。在那里，等度连续性替代了奥斯古德结果中的贝尔定理。第13章定义了测度为零的集合，这是“小集合”的另一个概念。这两个概念不同：$\mathbb{R}$是一个稀疏集与一个测度为零的集合的并[@oxtoby1980]。N7第5章用贝尔定理证明开映射定理和闭图像定理，并完整地证明算子族的一致有界原理。G1研究一般拓扑中的贝尔空间（Baire space）。货架N的傅里叶卷研究傅里叶级数的收敛性，并构造出傅里叶级数发散的连续函数。

## 其他书籍

[@rudin1976, 第7章] 给出了一种由锯齿波构成的连续但处处不可导的函数，接近塔加基函数；[@rudin1976, 第3章] 将巴拿赫定理作为习题提出。[@pugh2015, 第4章] 证明了巴拿赫定理，并利用它说明典型的连续函数是处处不可导的。[@tao2016b] 在关于一致收敛的习题中给出了类似魏尔斯特拉斯类型的函数。[@searcoid2006] 证明了巴拿赫定理在完备度量空间中的形式，并阐述了其应用。[@oxtoby1980] 将范畴与测度并列讨论，[@kechris1995] 将该定理置于描述集合论中，涉及所有阶的巴拿赫类。Mathlib 将巴拿赫空间称为 `BaireSpace`，完备度量空间由实例 `BaireSpace.of_completelyPseudoMetrizable` 定义。巴拿赫定理为 `dense_iInter_of_isOpen` 和 `dense_iInter_of_isOpen_nat`，@cor:baire-category 的第3部分为 `dense_iUnion_interior_of_closed` 和 `nonempty_interior_of_iUnion_of_closed`。处处疏密集、可数疏集以及 $G_\delta$ 集分别为 `IsNowhereDense`、`IsMeagre` 和 `IsGδ`。残余集构成滤子 `residual`，`dense_of_mem_residual` 是 @cor:baire-category 的第1部分。@thm:baire-continuity-points 和 @ex:baire-g-delta 的集合分别为 `IsGδ.setOfPred_continuousAt` 和 `IsGδ.setOfPred_irrational`。一致有界性原理为 `banach_steinhaus` [@mathlib2026]。
