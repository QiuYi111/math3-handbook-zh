---
title: 补充阅读
---

## 历史背景

1882 年，Leopold Kronecker 用他的消元法 [@kronecker1882] 按自由参数的个数给一个方程组的解分类。在同一工作中，他证明了一个定理：用现代语言说，就是$n + 1$个超曲面足以表示$\mathbb{P}^n$中的每个代数集 [@hartshornepolini2021]。用素理想链定义维数的方法是 Wolfgang Krull 提出的。他在 1928 年证明了主理想定理 [@krull1928b]。在几何中，它是@thm:vdim-hypersurface。

Claude Chevalley 定义了可构造集，并在 Henri Cartan 1955 年的讨论班上证明了可构造集的像是可构造的 [@chevalley1955]。这就是@prop:vdim-image。Serge Lang 和 André Weil 在 1954 年估计了有限域上代数簇的点的个数 [@langweil1954]。David Eisenbud 和 Graham Evans 在 1973 年证明了$n$个超曲面足以表示$n$维空间中的每个代数集 [@eisenbudevans1973]。@exr:vdim-n-hypersurfaces给出了$\mathbb{P}^n$的证明。

## 本章内容在全书中的位置

第 5 章将代数簇的维数与其切空间的维数作比较，并用到@thm:vdim-hypersurface-model。第 7 章定义射影代数簇的次数，并计算超曲面截出的各个分量的次数。第 10 章把@thm:vdim-fibres和@thm:vdim-irreducible用于线性子空间，并证明每个三次曲面都包含一条直线。第 11 章从这样一条直线出发，找出光滑三次曲面的全部$27$条直线。A7 给出了本章背后的代数基础：@thm:nlst-dimension用于链，@thm:kpit-height用于多个方程。

对概形来说，有限态射的定义与此相同，只是用环的谱代替仿射代数簇。在概形中，具有有限纤维的真态射是有限态射，而@prop:vdim-finite-fibres是一个特例。

在 Mathlib [@mathlib2026] 中，`topologicalKrullDim`是用不可约闭子集的链定义的拓扑空间的维数。Noether 环上的多项式环的维数是`MvPolynomial.ringKrullDim_of_isNoetherianRing`，而主理想定理是`Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes`。

## 其他书籍

Shafarevich 在第 I 卷第 5、6 节中讨论了有限态射与维数 [@shafarevich2013]。Harris 在第 11 讲和第 12 讲中给出了许多例子，其中包括行列式代数簇和关联代数簇 [@harris1992]。Mumford 在第 I 卷第 8 节中证明了纤维维数定理 [@mumford1999]。Reid 用切空间定义维数，并在第 6 节中证明它等于函数域的超越次数 [@reid1988]。
