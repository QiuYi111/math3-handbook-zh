---
title: 补充阅读
---

## 历史

“鞅”一词最初指@sec:mart-fair-games的倍投策略。保罗·莱维于1937年研究了在已知过去信息的条件下条件均值为零的相依项之和[@levy1937]。让·维利在其1939年的论文中赋予该词现今的含义[@ville1939]。他在其中证明了非负鞅的最大不等式，并表明投注系统比冯·米泽斯的选择规则更能检验随机性。

约瑟夫·多布于1940年证明了首批收敛定理[@doob1940]。他1953年的著作[@doob1953]使该理论成形，其中包括可选停止、分解、最大值及$L^p$不等式，以及第11章的收敛定理。阿布拉罕·沃尔德于1944年为序贯检验找到了其恒等式，当数据足够清楚时停止[@wald1944]。

瓦西里·霍夫丁于1963年证明了独立和的界，并指出该证明对鞅也成立[@hoeffding1963]。Kazuoki Azuma 于1967年发表了鞅形式[@azuma1967]。Eli Shamir 和 Joel Spencer 于1987年将其用于随机图的色数[@shamirspencer1987]。Bob Li 于1980年发现了赌徒赌场中某个词的等待时间定义[@li1980]，Leo Guibas 和 Andrew Odlyzko 于1981年求出了该问题的生成函数[@guibasodlyzko1981]。

## 后续内容

第11章证明在$L^1$中有界的鞅几乎必然收敛，且一致可积性足以保证可选停止定理。用这种余项 Schoenberg 不等式可得调和函数的界。第12章由马尔可夫链的调和函数构建鞅$f(X_n)$。第13章表明，$B_t$和$B_t^2 - t$是布朗运动的鞅。在连续时间下，鞅变换变为 Itô 随即积分。

## 第14章将布朗运动应用于连续时间内的随机过程，而鞅变换则成为 Itô 随即积分（？）章和布朗运动在连续时间内的情形（？）

大卫·威廉姆斯（1991）从下注解释出发构建理论，并附有许多习题 [@williams1991, 第10至14章]。里克·杜雷特（2019）给出理论并包含许多应用实例 [@durrett2019, 第4章]。诺加·阿隆与乔尔·斯宾塞（2016）在组合数学中使用有界差异 [@alon2016, 第7章]。

## 兰兰

Mathlib 以条件期望定义了 `MeasureTheory.Filtration`、`MeasureTheory.Martingale`、`MeasureTheory.Submartingale` 和 `MeasureTheory.Supermartingale`。停时是 `MeasureTheory.IsStoppingTime`，其取值在 `WithTop ℕ` 中。它的 σ-代数是 `MeasureTheory.IsStoppingTime.measurableSpace`，而 `MeasureTheory.stoppedProcess` 是停止过程。@thm:mart-optional-stopping 的第一部分是 `MeasureTheory.Submartingale.expected_stoppedValue_mono`，这被 @exr:mart-lean-optional 所使用。Doob 分解为 `MeasureTheory.martingalePart` 加上 `MeasureTheory.predictablePart`。对非负次鞅的 Doob 最大不等式是 `MeasureTheory.maximal_ineq`。Azuma 不等式是 `ProbabilityTheory.measure_sum_ge_le_of_hasCondSubgaussianMGF` [@mathlib2026]。
