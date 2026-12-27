---
title: 补充阅读
---

## 历史

约瑟夫·杜布（Joseph Doob，1953年）的著作论述了离散时间与连续时间中的鞅，包括其路径以及可选停时[@doob1953]。保罗·莱维（Paul Lévy）通过路径研究了布朗运动的最大值、击中时间和零点。他1948年的著作包含了反正弦定律[@levy1948]。

特殊随机时刻的马尔可夫性质自20世纪30年代起就有人使用。吉尔伯特·亨特（Gilbert Hunt，1956年）以及独立地尤金·邓金（Eugene Dynkin）给出了严格证明[@hunt1956；@morters2010]。罗伯特·布卢门塔尔（Robert Blumenthal，1957年）就此发表了一篇论文[@blumenthal1957]。角谷静夫（Shizuo Kakutani，1944年）把平面布朗运动与调和函数联系起来[@kakutani1944]。公式@thm:ctm-dynkin以尤金·邓金的名字命名；他的马尔可夫过程著作于1959年出版，英文版于1961年问世[@dynkin1961]。

## 它去了哪里

第13章说明随机游走作为整条路径收敛到布朗运动。于是最大值和最后零点的分布也传到一般步长的随机游走上。P6把$\frac12 \Delta$换成其他算子，并把邓金公式中的积分换成随机积分。本章中路径右连续且左极限存在的鞅就是那里的积分器。

## 进一步阅读

彼得·默特斯（Peter Mörters）与尤瓦尔·佩雷斯（Yuval Peres）的著作论述了强马尔可夫性质、零点以及多维狄利克雷问题[@morters2010]。里克·杜雷特（Rick Durrett）的著作包含同样的结果，并配有许多习题[@durrett2019]。

## 兰兰

Mathlib 中有一��索引集上的滤子与停时（`MeasureTheory.Filtration`、`MeasureTheory.IsStoppingTime`）、右连续滤子（`MeasureTheory.Filtration.IsRightContinuous`）以及 càdlàg 函数（`IsCadlag`）。可数索引集上的可选停时定理也有（`MeasureTheory.Martingale.stoppedValue_ae_eq_condExp_of_le`），还有离散时间的 Doob 极大不等式（`MeasureTheory.maximal_ineq`）。布朗运动是一个谓词`ProbabilityTheory.IsBrownianReal`，带有不变性规则。据我们所知，Mathlib 中还没有 càdlàg 修正、强马尔可夫性质、反射原理或邓金公式的版本[@mathlib2026]。
