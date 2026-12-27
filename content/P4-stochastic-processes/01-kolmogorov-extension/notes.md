---
title: 补充阅读
---

## 历史

珀西·约翰·丹尼尔在1918年和1919年从有限维的相容积分出发，构建了无穷维的积分 [@daniell1918; @daniell1919]。安德雷·柯尔莫哥洛夫在1933年的著作中，对实坐标和任意指标集证明了扩张定理，使概率成为测度论的一部分 [@kolmogorov1933]。卡修斯·伊奥内斯库·图尔恰在1949年证明，核能在序列上定义分布，且不需要拓扑 [@ionescutulcea1949]。约瑟夫·杜布1953年的著作在这一基础上建立了连续时间过程理论，并用可分版本处理了@sec:kext-countable的问题 [@doob1953]。布鲁诺·德·菲内蒂在1937年的论文中提出了他的定理 [@definetti1937]。Ulam 引理指出波兰空间上的每个分布都是紧的，见比林斯利著作 [@billingsley1999, 第1章]。

## 它去了哪里

第二章利用Ionescu-Tulcea定理构建马尔可夫链，第九章研究高斯过程。第十章围绕@prop:kext-continuous-not-measurable进行连续修正。

## 进一步阅读

皮特·比林斯利（1995）证明了扩展定理，并研究了乘积σ-代数无法观测的内容[@billingsley1995, 第36至38节]。里克·杜雷特（2019）证明了实数序列的定理，并讨论了可交换序列与逆向鞅[@durrett2019, 附录A和第4章]。

## 兰兰

Mathlib 有投影族作为 `MeasureTheory.IsProjectiveMeasureFamily`，用于 @def:kext-projective-family。@thm:kext-extension是 `MeasureTheory.projectiveLimit`，具有 `isProjectiveLimit_projectiveLimit`，其唯一性是 `IsProjectiveLimit.unique`，这由 @exr:kext-lean-unique使用。定律的积是 `Measure.infinitePi`，具有 `isProjectiveLimit_infinitePi`。有限维分布确定一个定律的陈述是 `ProbabilityTheory.map_eq_iff_forall_finset_map_restrict_eq`，具有 `isProjectiveLimit_map`，适用于 @prop:kext-fdd-determine。Ionescu-Tulcea 定理是 `ProbabilityTheory.Kernel.traj`，具有 `Kernel.isProjectiveLimit_trajFun` 和 `Kernel.condExp_traj`，适用于 @thm:kext-ionescu-tulcea。Mathlib 不包含 @thm:kext-countable-coordinates、@prop:kext-continuous-not-measurable 或 de Finetti 的定理。
