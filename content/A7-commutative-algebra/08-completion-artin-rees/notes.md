---
title: 补充阅读
---

## 历史

亨泽尔在1897年的一篇笔记中引入了$p$进数，类比幂级数，把它们写成素数的幂展开[@hensel1897]。1938年，克鲁尔研究了只有一个极大理想的诺特环，并将它们命名为Stellenringe[@krull1938]。谢瓦莱1943年的论文使用了“local ring”（局部环）这个英文名称，并研究了由极大理想的幂定义的拓扑以及完备化[@chevalley1943]。科恩在1946年证明了他关于完备局部环的结构定理[@cohen1946]。

兰兰1956年的论文给出了克鲁尔的两个定理——交集定理和主理想定理的简明证明@rees1956。其第一个引理是关于理想的阿廷-雷斯引理，通过环$A[It, t^{-1}]$中的@exr:acmp-rees证明。沙普的讣告记载了雷斯如何解释该名称的由来。雷斯在1954年已得出证明，并于1955年5月提交了论文。埃米尔·阿廷独立发现了相同的论证，并在日本的一次会议上作了报告。 nagata被问及应归功于谁时，他回答说，这是阿廷-雷斯引理@sharp2016。

## 它去了哪里

第九章利用关联格环和Artin-Rees引理来衡量$A/\mathfrak{m}^n$的长度如何增长，并证明这种增长的次数等于局部环的维数。第十一章将正则局部环与其完备化进行比较。第十二章由@thm:acmp-exact和@prop:acmp-tensor推导出$\hat{A}$在Noetherian环$A$上是平展的。

在 Mathlib@mathlib2026中，滤过是`Ideal.Filtration`和`Ideal.Filtration.Stable`，其中$(I^nM)$的滤过是`Ideal.stableFiltration`。@prop:acmp-same-topology是`Ideal.Filtration.Stable.bounded_difference`。环的拓扑是`Ideal.adicTopology`。完备化是`AdicCompletion`，带映射`AdicCompletion.of`。谓词`IsAdicComplete`合并`IsHausdorff`和`IsPrecomplete`，且@prop:acmp-complete是`AdicCompletion.isAdicComplete`，适用于有限生成理想。对于局部环$A$，@prop:acmp-local的第2部分是`AdicCompletion.isLocalRing_of_fg`，带`AdicCompletion.maximalIdeal_eq_map_of_fg`和`AdicCompletion.isAdicComplete_of_fg`。Rees 代数是`reesAlgebra`，@lem:acmp-stable-finite是`Ideal.Filtration.submodule_fg_iff_stable`，@thm:acmp-artin-rees是`Ideal.exists_pow_inf_eq_pow_smul`。@thm:acmp-exact是`AdicCompletion.map_exact`，带`AdicCompletion.map_injective`和`AdicCompletion.map_surjective`。@prop:acmp-tensor是`AdicCompletion.ofTensorProduct_bijective_of_finite_of_isNoetherian`。幂级数是`PowerSeries`和`MvPowerSeries`，@cor:acmp-power-series是`MvPowerSeries.isNoetherianRing`。@thm:acmp-krull-intersection的部分是`Ideal.mem_iInf_smul_pow_eq_bot_iff`、`Ideal.iInf_pow_smul_eq_bot_of_le_jacobson`和`Ideal.iInf_pow_eq_bot_of_isDomain`，局部环情形为`Ideal.iInf_pow_eq_bot_of_isLocalRing`。@prop:acmp-hensel是`IsAdicComplete.henselianRing`，它是类`HenselianRing`的一个实例，针对首一多项式，且不包含唯一性。$p$进整数是`PadicInt`，带`hensels_lemma`。我们在库中没有找到一般诺特环的@thm:acmp-noetherian的任何形式。

## 其他书籍

[@atiyahmacdonald1969, 第10章] 从拓扑群过渡到完备化，并以相同顺序证明精确性定理和诺特定理。[@eisenbud1995] 首先处理关联的格雷德环和阿廷-雷斯引理，之后再处理完备化与赫森引理。[@matsumura1986] 将完备化与阿廷-雷斯引理合并到一个章节中。
