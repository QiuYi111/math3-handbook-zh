---
title: 补充阅读
---

## 历史

弗里杰什·里斯在1909年证明了：每个$C[a, b]$上的有界线性泛函都是斯蒂尔杰斯积分$\int f \, d\alpha$，其中$\alpha$是有界变差函数[@riesz1909]。这就是 N3 中的@thm:bv-riesz。约翰·拉东在1913年构造了对$\mathbb{R}^n$的 Borel 集上的集函数定义的积分。他把$\mathbb{R}^n$的紧子集上的连续函数上的泛函表示成这类积分[@radon1913]。本章的测度以他的名字命名。

安德烈·马尔科夫在1938年把该定理推广到正规空间，用的是仅有限可加的正则集函数[@markov1938]。角谷静夫在1941年研究抽象 (M)-空间时，用可数可加的正则测度证明了紧豪斯多夫空间的情形[@kakutani1941]。@thm:rmk-riesz中关于局部紧空间的形式，就是今天所用的形式。

阿尔弗雷德·哈尔在1933年为每个具有可数基的局部紧群构造了不变测度，方法是像@exr:rmk-haar1933中那样数平移[@haar1933]。安德烈·韦伊在1940年证明了对所有局部紧群的存在性与唯一性[@weil1940]。

## 后续去向

@thm:rmk-dual刻画了$C_0(X)$的对偶空间。后续的函数分析分卷将讨论对偶空间、弱*拓扑，以及巴拿赫–阿劳格鲁定理。该定理说明：紧空间上的概率测度集在弱收敛下是紧的。在概率论中，分布的弱收敛就是依分布收敛，这是 P3 第5章的内容。

## 其他书籍

[@folland1999]第7章证明了正泛函的该定理以及$C_0(X)$的对偶，所用的拉东测度定义相同。[@folland1999]第11章证明了哈尔测度的存在性与唯一性。[@billingsley1995]第25节讨论了$\mathbb{R}$上概率测度的弱收敛，并用到分布函数，见@exr:rmk-weak-cdf。

在 Mathlib 中，@thm:rmk-riesz的测度是`RealRMK.rieszMeasure`，`RealRMK.integral_rieszMeasure`说明它表示该泛函[@mathlib2026]。实例`RealRMK.regular_rieszMeasure`说明它在`MeasureTheory.Measure.Regular`的意义下是正则的，`MeasureTheory.IsFiniteMeasureOnCompacts`是@def:rmk-radon的第一个条件。空间$C_c(X)$是`CompactlySupportedContinuousMap`，$C_0(X)$是`ZeroAtInftyContinuousMap`。@thm:rmk-urysohn-lch的第2部分接近`exists_continuous_one_zero_of_isCompact`，@prop:rmk-partition-unity接近`exists_continuous_sum_one_of_isOpen_isCompact`。对$p < \infty$，@thm:rmk-cc-dense是`MeasureTheory.MemLp.exists_hasCompactSupport_eLpNorm_sub_le`。类型`MeasureTheory.ProbabilityMeasure`带有弱收敛拓扑，而`MeasureTheory.ProbabilityMeasure.tendsto_iff_forall_integral_tendsto`是@def:rmk-weak-convergence对概率测度的情形。哈尔测度是`MeasureTheory.Measure.haarMeasure`，`MeasureTheory.Measure.haarMeasure_unique`给出其在相差一个因子的意义下的唯一性，适用于`MeasureTheory.Measure.IsHaarMeasure`类中的测度。
