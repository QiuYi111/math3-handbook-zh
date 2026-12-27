---
title: 补充阅读
---

## 历史

弗洛里安·埃根贝格和乔治·波利亚于1923年提出“罐子模型”，用以描述传染现象，其中每一起病例都会使下一个病例更可能发生[@eggenbergerpolya1923]。他们求出了@eq:mconv-beta-binomial的 beta-binomial 分布律。保罗·莱维在其1937年关于相依变量之和的著作中证明了向上定理和0-1定律[@levy1937]。布鲁诺·德·菲尼蒂于1931年证明了可交换的硬币序列是独立硬币序列的混合，他在1937年的讲座中使该定理获得了经典形式[@definetti1937]。

约瑟夫·多布于1940年证明了收敛定理[@doob1940]，他1953年的著作给出了上穿不等式以及所有整数时刻下的各个定理，形式与本章相同[@doob1953]。角谷静夫于1948年证明了无限乘积测度的二分性[@kakutani1948]，当时并未使用鞅。埃德温·海维特与伦纳德·萨维奇于1955年证明了他们的0-1定律[@hewittsavage1955]，后向鞅对强大数定律的证明具有相同的思路。

## 后续联系

第12章把本章的收敛定理用于马尔可夫链：不可约常返链的有界调和函数是常数，因为$f(X_n)$是一个有界鞅。第13章证明了$B_t$和$B_t^2 - t$是鞅，并且本章的定理在连续时间下也适用于它们。P4建立连续时间下的鞅，并在鞅上建立随机积分。N16证明了遍历定理，该定理说明：对不必独立的平稳序列，平均值$S_n / n$会收敛。它与@prop:mconv-slln是近亲。

## 进一步阅读

大卫·威廉姆斯（1991）以波利亚瓮模型、分支过程和角谷定理为主线组织本章内容，并附有许多习题[@williams1991，第11至14章]。里克·杜雷特（2019）给出的收敛定理包含更多应用，其中包括勒维的 Borel-Cantelli 引理和可交换序列[@durrett2019，第4章]。

## Lean 形式化

Mathlib 使用`MeasureTheory.upcrossings`和`MeasureTheory.upcrossingsBefore`计算上穿次数。上穿不等式@thm:mconv-upcrossing是`MeasureTheory.Submartingale.mul_integral_upcrossingsBefore_le_integral_pos_part`，它是不含$Y_0$项的较弱形式。@thm:mconv-doob是`MeasureTheory.Submartingale.ae_tendsto_limitProcess`，其中包含`Submartingale.upcrossings_ae_lt_top`中上穿次数有限这一结论，而@exr:mconv-lean-convergence用到了这一点。对于@thm:mconv-ui，Mathlib 提供了`Submartingale.ae_tendsto_limitProcess_of_uniformIntegrable`、`Submartingale.tendsto_eLpNorm_one_limitProcess`和`Martingale.ae_eq_condExp_limitProcess`。Lévy 向上定理是`MeasureTheory.tendsto_ae_condExp`，而`MeasureTheory.Integrable.tendsto_ae_condExp`和`MeasureTheory.Integrable.tendsto_eLpNorm_condExp`给出了如下情形：$X$对$\mathcal{F}_\infty$可测。Mathlib 不用鞅证明了柯尔莫哥洛夫的 0-1 定律，形式为`ProbabilityTheory.measure_zero_or_one_of_measurableSet_limsup_atTop`（参见第 3 章的注释）。Mathlib 中没有逆鞅、Kakutani 的二分法和 de Finetti 定理。
