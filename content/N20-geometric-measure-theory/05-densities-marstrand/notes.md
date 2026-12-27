---
title: 补充阅读
---

## 历史

Besicovitch 于1928年证明：几乎处处密度为$1$的平面有限长度集是可求长的[@besicovitch1928a；@besicovitch1938]。Marstrand 在1954年研究了其他维度的平面集，并在同一篇论文中给出了投影定理[@marstrand1954]。关于在$\mathbb{R}^n$中，密度存在需要整数维的定理，见其1964年的论文[@marstrand1964]。Preiss 引入了切测度，并于1987年证明了@thm:mdns-preiss[@preiss1987]。Kowalski 和 Preiss 的分类发表于同一年[@kowalskipreiss1987]。

Frostman 引理来自他1935年关于势和容量的工作[@frostman1935]。Kaufman 在1968年给出了投影定理的简短证明[@kaufman1968]。

## 后文中的出现

切测度在本卷中以电流、变分簇与极小曲面的切锥形式再次出现。在这里，一个单调的商使得密度在每一点都存在。

## 其他书籍

[@mattila1995] 完整证明了密度、切测度、能量和投影的内容。[@delellis2008] 是一门关于 Preiss 定理的课程。[@mattila2015] 用傅里叶变换研究能量、投影和 Kakeya 集。[@falconer2014] 是一本分形入门书。

Mathlib [@mathlib2026] 包含豪斯多夫测度以及比较 `MeasureTheory.Measure.le_hausdorffMeasure`，@exr:mdns-lean 使用了它。
