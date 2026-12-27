---
title: 补充阅读
---

## 历史

Paul Erdős 和 Mark Kac（1946）研究了独立随机变量之和的泛函的极限分布，例如最大值@erdoskac1946。本章遵循名为"不变性原理"的方案：证明对各类步长极限都相同，再对一种步长算出极限。Monroe Donsker（1951）证明了路径的极限定理@donsker1951。Yuri Prokhorov（1956）把度量空间上的弱收敛与紧性联系起来@prokhorov1956，同年 Anatoliy Skorokhod 处理了带跳跃的路径@skorokhod1956。

方差有限的独立同分布步长的重对数律由 Philip Hartman 和 Aurel Wintner（1941）给出@hartmanwintner1941。Volker Strassen（1964）证明了它的不变性原理@strassen1964。@sec:dnsk-lil中利用嵌入的证明属于此类。

## 后续应用

P7 将经验过程的收敛用于检验和置信带。P6 需要对扩散作离散逼近时路径的极限。那里的极限是一个随机微分方程的解，证明的思路相同：先证紧性，再证有限维分布，或用其他方式刻画极限。

## 进一步阅读

Patrick Billingsley 的书是关于$C[0, 1]$中以及带跳跃的路径空间$D[0, 1]$中弱收敛的标准教材@billingsley1999。Peter Mörters 和 Yuval Peres 的书对布朗运动作了更详细的论述@morters2010。

## 兰兰

Mathlib 包含紧测度集（`MeasureTheory.IsTightMeasureSet`），以及 Prokhorov 定理两个方向的陈述：`isCompact_closure_of_isTightMeasureSet`和`MeasureTheory.isTightMeasureSet_of_isCompact_closure`。概率测度的弱收敛由`MeasureTheory.ProbabilityMeasure.tendsto_iff_forall_integral_tendsto`描述，函数的紧集由`BoundedContinuousFunction.arzela_ascoli`描述。据我们所知，Mathlib 还没有 Donsker 定理、Skorokhod 嵌入或重对数律的版本@mathlib2026。
