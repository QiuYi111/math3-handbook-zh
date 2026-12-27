---
title: 补充阅读
---

## 历史

Eduard Helly 于1912年在一篇关于线性泛函的论文中证明了适用于区间上有界变差函数的选择定理 [@helly1912]。Paul Lévy 在1925年的著作中用分布函数和特征函数研究概率测度的极限，@def:wconv-levy-distance以他的名字命名 [@levy1925]。Evgeny Slutsky 于1925年研究了随机变量函数的依概率收敛 [@slutsky1925]。以他名字命名的引理是其结果的后继形式。

Alexandr Aleksandrov 在1940年至1943年的一系列论文中发展了一般空间上测度的弱收敛理论，给出了@thm:wconv-portmanteau在闭集和开集上的形式 [@aleksandrov1943]。1956年，Yuri Prokhorov 在完备可分度量空间上证明了@thm:wconv-prokhorov，并引入了@def:wconv-levy-prokhorov的度量 [@prokhorov1956]。在同一期刊的同一卷中，Anatoliy Skorokhod 证明了@thm:wconv-skorokhod，并引入了带跳跃的路径空间 [@skorokhod1956]。Patrick Billingsley 1968年的著作汇集了这一理论，并使其成为过程极限定理的标准工具 [@billingsley1968]。

## 本章的后续位置

第6章证明 Lévy 连续性定理：概率测度弱收敛当且仅当其特征函数收敛。其证明使用了@thm:wconv-helly和@prop:wconv-tight-real，并给出了 P1 中预告的@thm:clt的一般证明。第7章证明 Lindeberg–Feller 定理，以及@prop:berry-esseen的 Berry–Esseen 界，它给出对@ex:wconv-distances的 Kolmogorov 距离的界。第13章构造布朗运动。P4 证明 Donsker 定理，即随机游走在空间$C[0, 1]$中依分布收敛到布朗运动。在那里，用 N3 中的 Arzelà–Ascoli 定理检验紧性，Prokhorov 定理给出收敛子列。

## 进一步阅读

Billingsley 著作的第二版在度量空间章节中给出了本章的全部结果，第6节包含 Skorokhod 表示与 Lévy–Prokhorov 度量 [@billingsley1999]。Rick Durrett（2019）讨论了实线上的弱收敛、Helly 定理、紧性和 Lévy 距离 [@durrett2019，第3.2节]。Billingsley（1995）给出了实线上的相同结果，并用分位数方法给出 Skorokhod 表示 [@billingsley1995，第25节]。

## 兰兰

在 Mathlib 中，拓扑空间$\Omega$上的概率测度构成类型 `MeasureTheory.ProbabilityMeasure Ω`，其拓扑是弱收敛拓扑（@def:wconv-weak）。`ProbabilityMeasure.tendsto_iff_forall_integral_tendsto`表明，一列测度收敛当且仅当有界连续函数的积分收敛。随机变量的依分布收敛是`MeasureTheory.TendstoInDistribution`。

Portmanteau 定理见`Mathlib.MeasureTheory.Measure.Portmanteau`：`ProbabilityMeasure.limsup_measure_closed_le_of_tendsto`（闭集）、`ProbabilityMeasure.le_liminf_measure_open_of_tendsto`（开集）、`ProbabilityMeasure.tendsto_measure_of_null_frontier_of_tendsto`（连续集）和`tendsto_iff_forall_lipschitz_integral_tendsto`（Lipschitz 函数）。@exr:wconv-lean使用了第一种情形。

紧族是 `MeasureTheory.IsTightMeasureSet`。Prokhorov 定理是 `isCompact_closure_of_isTightMeasureSet` 和 `isTightMeasureSet_of_isCompact_closure`，@def:wconv-levy-prokhorov 的度量是 `MeasureTheory.LevyProkhorov`，位于文件 `LevyProkhorovMetric.lean` 中。Slutsky 引理表现为 `MeasureTheory.TendstoInDistribution.prodMk_of_tendstoInMeasure_const`。Mathlib 中未找到 Helly 选择定理和 Skorokhod 表示。
