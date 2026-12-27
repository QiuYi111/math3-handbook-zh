---
title: 补充阅读
---

## 历史

路易·巴舍利耶在1900年用一个公平博弈的极限对巴黎交易所的价格建模，并发现了正态增量和最大值的分布[@bachelier1900]。阿尔伯特·爱因斯坦在1905年用分子碰撞解释了布朗运动[@einstein1905]。诺伯特·维纳在1923年建立了连续路径上的测度[@wiener1923]。雷蒙德·帕莱、维纳和安东尼·齐格蒙德在1933年证明了路径没有导数[@paley1933b]。保罗·莱维在他1948年的书中给出了中点构造和连续模[@levy1948]。门罗·唐斯克在1951年证明了不变性原理[@donsker1951]。阿里耶·德沃雷茨基、保罗·埃尔德什和角谷静夫在1961年找到了处处不可导的简短证明[@dvoretzky1961]。

## 后续内容

P4 一般地构造布朗运动，证明强马尔可夫性质、布朗运动本身的反射原理、Blumenthal 定律和唐斯克定理，并初步介绍莱维过程。P6 依据@thm:brown-quadratic-variation构造 Itô 积分，并研究扩散过程。P7 用布朗桥进行 Kolmogorov-Smirnov 检验，P8 研究高斯过程的上确界，N16 研究维纳测度上的平移。

## 进一步阅读

彼得·莫特斯和尤瓦尔·佩雷斯（2010）的书是布朗运动的完整教程，像本章一样从莱维构造讲起[@morters2010，第1章和第2章]。Rick Durrett（2019）用一章讲述布朗运动及其与随机游走的联系[@durrett2019]。Patrick Billingsley（1999）证明了唐斯克定理，并研究了空间$C[0, 1]$[@billingsley1999]。William Feller（1968）给出了随机游走的反射原理和反正弦定律[@feller1968，第三章]。

## Lean 形式化

Mathlib 中包含布朗运动的`Mathlib/Probability/BrownianMotion/Basic.lean`。`ProbabilityTheory.IsPreBrownianReal`是@def:brown-brownian的第一部分，而`IsBrownianReal`增加了连续路径。`IsPreBrownianReal.hasIndepIncrements`和`HasIndepIncrements.isPreBrownianReal_of_hasLaw`是@prop:brown-increments的两个方向。`IsPreBrownianReal.covariance_eval`给出了协方差$\min(s, t)$。对于预布朗运动，`neg`、`smul`、`shift`和`inv`是@thm:brown-invariance的四个部分，其中时间反演在$0$处的连续性被省略。`ProbabilityTheory.IsGaussianProcess`是@def:brown-gaussian-process，高斯分布为`ProbabilityTheory.gaussianReal`和`multivariateGaussian`。勒维构造、二次变差、处处不可导性以及随机游走的反射原理（@thm:brown-levy-construction、@thm:brown-quadratic-variation、@thm:brown-nowhere-differentiable、@thm:brown-walk-reflection）尚未包含在 Mathlib 中。
