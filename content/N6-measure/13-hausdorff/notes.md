---
title: 补充阅读
---

## 历史

康斯坦丁·卡拉泰奥多里于1914年用公理定义了外测度，给出了可测集的判别法，并用小直径的覆盖构造了空间中集合的线性测度[@caratheodory1914]。这个线性测度是$\mathcal{H}^1$。

费利克斯·豪斯多夫于1918年把这一构造推广到任意阶的测度$s > 0$，其中用到直径的幂次[@hausdorff1918]。他证明了康托集在阶$\log 2/\log 3$下具有有限的正测度，因此维数不必是整数。

1946年，帕·帕·莫兰发现，由相似部分构成且重叠不多的集合的维数是方程$\sum_i r_i^s = 1$[@moran1946]的根。1981年，约翰·哈钦森证明了收缩映射的吸引子存在且唯一，并在开集条件下证明了@thm:haus-self-similar[@hutchinson1981]。

## 它去了哪里

等直径不等式和第10章中证明的一类覆盖定理给出了精确常数$\kappa_n = 2^n/\alpha_n$[@mattila1995，第4章]。几何测度论用$\mathcal{H}^1$和$\mathcal{H}^2$来度量$\mathbb{R}^n$中的曲线和曲面。康托集在N10《动力系统》中再次出现，用于符号动力学；这些集合上的不变测度也会在一本后续关于遍历论的书中出现。

## 其他书籍

[@falconer2014，第2至4章]讨论了不带常数的豪斯多夫维数和盒计数维数，以及质量分布原理，和本书一样。[@falconer2014，第9章]证明了@thm:haus-self-similar。[@mattila1995，第4章]使用归一化测度，并证明了等直径不等式。[@folland1999，第11章]和[@steinshakarchi2005，第7章]是覆盖豪斯多夫测度和自相似集的标准教材。

在 Mathlib 中，豪斯多夫测度是`MeasureTheory.Measure.hausdorffMeasure`，记作`μH[d]`，不带常数[@mathlib2026]。它由`MeasureTheory.OuterMeasure.mkMetric`（一种意义下的度量外测度，见`MeasureTheory.OuterMeasure.IsMetric`）构造，而`MeasureTheory.OuterMeasure.IsMetric.borel_le_caratheodory`就是@thm:haus-metric-borel。定理`MeasureTheory.hausdorffMeasure_pi_real`指出，$\mathcal{H}^n$是类型`ι → ℝ`（其距离为$d_\infty$）上的勒贝格测度，所以那里的常数是$1$。在欧几里得空间$\mathbb{R}^n$中，常数$2^n/\alpha_n$仍然保留。定理`MeasureTheory.hausdorffMeasure_real`是@prop:haus-lebesgue-line的第(1)部分。维数是`dimH`，`hausdorffMeasure_of_lt_dimH`和`hausdorffMeasure_of_dimH_lt`分别给出其上、下两侧的@thm:haus-jump。对@prop:haus-countable-stability，有`dimH_iUnion`、`Set.Countable.dimH_zero`和`LipschitzOnWith.dimH_image_le`，而`Real.dimH_of_nonempty_interior`给出了开集的维数。Mathlib 中没有自相似集，也没有盒维数。
