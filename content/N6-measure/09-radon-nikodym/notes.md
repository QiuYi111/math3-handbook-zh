---
title: 补充阅读
---

## 历史

Camille Jordan 在 1881 年将有界变差函数写成两个递增函数之差 [@jordan1881]。由@prop:radn-distribution-jordan可知，这正是有符号测度的 Jordan 分解。Johann Radon 于 1913 年建立了关于 $\mathbb{R}^n$ 的 Borel 集上可数可加集函数的积分 [@radon1913]。他证明了：若一个集函数在另一测度的零集上为零，则它对该测度有密度。Hans Hahn 在 1921 年的著作中把空间分成正部分和负部分 [@hahn1921]。

Otton Nikodym 在 1930 年将 Radon 定理推广到抽象 σ-代数 [@nikodym1930]，该定理现在以两人的名字命名。Andrey Kolmogorov 于 1933 年用它定义了给定随机变量的条件概率和条件期望 [@kolmogorov1933】。Joseph Doob 将其表述为 σ-代数形式的@sec:radn-conditional [@doob1953]。使用$L^2$的简短证明出自@sec:radn-theorem，归功于 John von Neumann [@vonneumann1940]。

## 后续内容

第10章证明了勒贝格微分定理，因此@fig:radn-ratios的比值几乎处处趋近于密度。P3在@sec:radn-conditional的条件期望基础上构建鞅。

## 其他书籍

[@folland1999，第 3 章] 讨论了有符号测度、Radon-Nikodym 定理和 $\mathbb{R}^n$ 上的微分。[@steinshakarchi2005，第 6 章] 在抽象测度空间中给出相同结果。[@tao2011，第 1.6 节] 证明了直线上的微分定理，第 10 章将接着讨论。[@billingsley1995，第 32 节和第 34 节] 证明了该定理，并建立了概率中的条件期望。

在 Mathlib [@mathlib2026] 中，有符号测度是 `MeasureTheory.SignedMeasure`，Hahn 分解是 `MeasureTheory.SignedMeasure.exists_compl_positive_negative`，Jordan 分解是 `MeasureTheory.SignedMeasure.toJordanDecomposition`，而 $|\nu|$ 是 `MeasureTheory.SignedMeasure.totalVariation`。关系 $\perp$ 和 $\ll$ 分别是 `MeasureTheory.Measure.MutuallySingular` 和 `MeasureTheory.Measure.AbsolutelyContinuous`。导数 $\frac{d\nu}{d\mu}$ 是 `MeasureTheory.Measure.rnDeriv`，`MeasureTheory.Measure.withDensity_rnDeriv_eq` 是 Radon-Nikodym 定理。Lebesgue 分解是类 `MeasureTheory.Measure.HaveLebesgueDecomposition`，带有 `MeasureTheory.Measure.singularPart`，且 $\mathbb{E}[f \mid \mathcal{G}]$ 是 `MeasureTheory.condExp`。
