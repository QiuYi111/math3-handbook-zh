---
title: 补充阅读
---

## 历史

弗雷德霍姆于1903年用行列式方法解出了具有连续核的第二类积分方程，将其作为有限线性方程组的极限[@fredholm1903]。@exr:fred-fredholm1903仿照了他的行列式方法。希尔伯特在1904年处理了对称核，并研究了用其本征函数展开函数[@hilbert1904】。里斯在最大范数下的连续函数空间中，在没有内积的情况下研究了紧算子$T$的方程$x - T x = y$[@riesz1918]。他关于几乎正交元素的引理给出了第9.4节的理论。

绍德尔于1930年证明了紧算子的伴随算子是紧的[@schauder1930b]，并在同一卷中证明了他的不动点定理[@schauder1930]。尼斯特罗姆在同一年用求积法则代替了积分[@nystrom1930]。阿伦扎因与史密斯于1954年发现了紧算子的不变子空间[@aronszajnsmith1954]，洛蒙诺索夫于1973年推广了他们的结果[@lomonosov1973]。同一年，恩弗洛构造了一个不具有近似性质的可分巴拿赫空间[@enflo1973]。[@pietsch2007]讲述了紧算子与弗雷德霍姆算子的历史。

## 它去了哪里

第10章证明了紧自伴算子的谱定理。它用第9.6节的特征函数$\sin(n \pi x)$对$K$进行对角化，并从特征值中直接读出弗雷德霍姆二择一定性。其最后一节将第9.5节的二择一定性与N4的边值问题联系起来。N1证明了从闭区间到自身的连续映射有不动点（@prop:fixed-point-interval）。这是布劳威尔定理在$n = 1$中的情形，第9.8节将其推广到无限维。

## 其他书籍

@brezis2011第六章讨论紧算子、Riesz-Fredholm理论以及紧算子的谱，包含Schauder关于伴随算子的定理。

Mathlib 中紧算子为 `IsCompactOperator`，其子空间为 `compactOperator`[@mathlib2026]。理想性质为 `IsCompactOperator.comp_clm`，而 `isClosed_setOfPred_isCompactOperator`与`isCompactOperator_of_tendsto`给出极限。对于 Banach 空间上的紧算子，`IsCompactOperator.hasEigenvalue_or_mem_resolventSet`是 @thm:fred-spectrum的第一部分，包含 `IsCompactOperator.hasEigenvalue_iff_mem_spectrum`与`IsCompactOperator.antilipschitz_of_not_hasEigenvalue`。Fredholm 算子是 `ContinuousLinearMap.IsFredholm`，在定义中具有补核。乘积的指数为 `ContinuousLinearMap.IsFredholm.index_comp`，而 `ContinuousLinearMap.isOpen_setOfPred_isFredholm`与`ContinuousLinearMap.IsFredholm.eventually_nhds_index_eq`给出 @prop:fred-open。
