---
title: 补充阅读
---

## 历史

括号比流形更早出现。雅可比在1840年前后研究一阶偏微分方程组，他把两个线性算子组合成$A(B(f)) - B(A(f))$，其中二阶导数相互抵消。在同一篇论文中，他证明了关于三个泊松括号的恒等式，这个恒等式现在以他的名字命名。这篇论文在他去世后由克莱布希编辑出版@jacobi1862（@exr:vff-jacobi）。

Lie 把这些算子变成了几何。无穷小变换$Xf = \sum_i \xi_i \, \partial f/\partial x_i$是一个向量场，它的一参数群就是流；一族向量场在括号运算下封闭时，就生成一个群。Lie 和 Engel 在《变换群理论》三卷本中阐述了这一理论，第一卷出版于1888年@lie1888（@exr:vff-lie）。@thm:vff-commuting-flows中可交换的流和@prop:vff-rotation-brackets中的旋转括号是最早的例子之一。

庞加莱研究了平面及曲面上场的曲线形状，而不关注其方程。在他的关于由微分方程定义的曲线的论文第三部分中，他根据类型对曲面上场的奇点进行了计数。他发现了与亏格之间的关系，即@sec:vff-link-g3所回忆的内容[@poincare1885]。霍普夫于1927年证明了这一一般性定理[@hopf1927]。@prop:vff-kronecker中的克罗内克流以克罗内克1884年关于无理数倍数模$1$稠密性的定理命名。

## 它去了哪里

第六章将$TM$视为向量丛，将向量场视为其截面。它询问何时$n$场能在每一点构成一组基，如同在$S^3$中的@exr:vff-s3-frame。第七章通过公式@eq:vff-lie-derivative定义张量的李导数。第十章证明：每个偶维球面上的场必有零点。第十一章证明弗罗贝尼乌斯定理：若一组场在括号运算下封闭，则该组场与一组子流形相切，这将@thm:vff-flow-box从单个场推广到多个场。第十二章求出李群的左不变场，其括号运算即为李代数，且@prop:vff-rotation-brackets的括号运算等同于$SO(3)$的括号运算。N10研究流的长期行为，以@sec:vff-canonical的奇点为出发点。

## 其他书籍

@lee2013第8章和第9章是本章最接近的来源：向量场、括号、积分曲线、流、流盒以及可交换流，其附录D中包含了光滑依赖性的证明。@tu2011第14章将向量场视为导数，并以较少的前提条件来介绍括号，同时提供了更多关于积分曲线和局部流的例子。

Mathlib 定义了流形上的积分曲线，使用 `IsMIntegralCurve γ v` 及其局部形式 `IsMIntegralCurveAt` [@mathlib2026]。在无边界的流形上，光滑向量场的局部存在性是 `exists_isMIntegralCurveAt_of_contMDiffAt_boundaryless`，唯一性是 `isMIntegralCurve_eq_of_contMDiff`，而 `exists_isMIntegralCurve_of_isMIntegralCurveOn` 构造了一条从统一时间出发覆盖整个 $\mathbb{R}$ 的曲线，其思想为 @thm:vff-compact-complete。在赋范空间上，括号运算是 `VectorField.lieBracket`，在流形上则是 `VectorField.mlieBracket`，满足 `mlieBracket_swap` 和雅可比恒等式 `leibniz_identity_mlieBracket_apply`。映射对向量场的拉回是 `VectorField.mpullback`。Mathlib 目前尚无流形上向量场的流，也未实现流盒定理。
