---
title: 补充阅读
---

## 历史

诺伯特·维纳（1923）在连续路径上建立了测度，我们现在称之为布朗运动@wiener1923。保罗·莱维发现，随着划分越来越细，布朗路径增量的平方和趋近于时间区间的长度。他 1948 年的著作包含了这一结果，以及关于路径的许多其他内容@levy1948。约瑟夫·多布（1953）把离散时间次鞅分解成一个鞅和一个可预测的递增过程@doob1953。

保罗-安德烈·梅耶（1962, 1963）证明了 D 类上鞅的这种分裂的连续时间形式，并证明了它的唯一性 [@meyer1962; @meyer1963]。对于平方可积鞅$M$，它给出递增过程$\langle M \rangle$，其中$M^2 - \langle M \rangle$是鞅。伊藤清与渡边信三（1965）引入了局部鞅，它们在停止后成为鞅 [@itowatanabe1965]。国田宽与渡边信三（1967）构造了协变差$\langle M, N \rangle$，证明了@thm:qvs-kunita-watanabe中的不等式，并用平方可积鞅的空间及其范数定义了随机积分 [@kunitawatanabe1967]。

本章中@thm:qvs-bracket的证明避开了梅耶的一般分解。对于连续路径，只需平方和的二阶矩的一个界和 Doob 不等式就够了。

## 本卷路线

第 2 章在$\mathbb{H}^2$上构造随机积分$\int H \, dM$，以括号项衡量其大小，并通过局部化把它推广到连续局部鞅和连续半鞅。第 3 章证明 Itô 公式，其中括号项给出二阶项。第 4 章用“时钟”$\langle M \rangle$来“驱动”一个连续局部鞅，并得到一个布朗运动。本卷不讨论有跳跃的鞅，在那里@sec:qvs-poisson的两个括号项并不相同。P4 第 12 章的理论（包括停时和可选停时定理）是这里每个证明的基础。

## 进一步阅读

约翰尼斯·卡拉扎斯与史蒂芬·施雷夫的著作先证明 Doob–Meyer 分解，再由它得到括号项[@karatzasshreve1991，第 1 章]。丹尼尔·雷沃与马克·约尔的著作深入讨论了连续局部鞅及其括号项，并附有大量习题[@revuzyor1999，第 IV 章]。让-弗朗索瓦·勒加尔的著作采用与本卷相近的思路，由平方和得到括号项[@legall2016，第 4 章]。

## 兰兰

Mathlib 将布朗运动视为一个谓词，`ProbabilityTheory.IsBrownianReal`，停时（`MeasureTheory.IsStoppingTime`），停止过程（`MeasureTheory.stoppedProcess`）以及鞅（`MeasureTheory.Martingale`）。它包含局部化序列以及过程性质的局部版本（`ProbabilityTheory.IsLocalizingSequence`，`ProbabilityTheory.Locally`），以及可预测过程（`MeasureTheory.IsStronglyPredictable`）。目前我们尚未在 Mathlib 中找到连续局部鞅类、括号$\langle M \rangle$、空间$\mathbb{H}^2$或连续半鞅类@mathlib2026的版本。
