---
title: 补充阅读
---

## 历史

亨利·勒贝格在 1904 年的讲座中研究了如何从导数恢复函数 [@lebesgue1904]。他在那里证明了连续递增函数几乎处处有导数，并说明该导数不一定等于该函数的积分。1910 年，他把积分及其导数推广到多变量，并证明了可积函数的平均值几乎处处趋于该函数 [@lebesgue1910]。他使用了在一点附近规则收缩的集合族，即@sec:ldiff-nicely中的集合，而@def:ldiff-lebesgue-point中的点如今以他的名字命名。

朱塞佩·维塔利在 1908 年证明了区间上的覆盖定理，并用它来对积分求导 [@vitali1908]。直线上的@exr:ldiff-vitali1908就是他的定理。极大函数出现得更晚。G. H. 哈代和 J. E. 利特尔伍德于 1930 年在直线上引入它，用的是以某点为端点的区间上的平均值 [@hardylittlewood1930]。他们用板球运动员的击球平均率来表述该问题，并通过把函数按递减顺序重排来证明这些界。

诺伯特·维纳于 1939 年证明了多维情形下球上平均值的弱型不等式，所用的是@thm:ldiff-vitali-lemma中那种覆盖论证 [@wiener1939]。他把它用于遍历定理。埃利亚斯·斯坦使极大函数成为调和分析的核心工具 [@stein1970, 第一章]。

## 本节位置

第11章通过本章的定理对测度$E \mapsto m(\varphi(E))$进行微分，证明了$C^1$映射$\varphi$的变量替换公式。第12章构建了Radon测度，这些测度在@prop:ldiff-measure-derivative中需要$\mathbb{R}^n$。第13章测量任意维度的集合，并使用了同类型的覆盖定理。N5复分析利用Poisson核解决了圆盘内的Dirichlet问题。@prop:ldiff-approximate-identity的一个变体，适用于具有径向递减可积上界核的情况，涵盖了Poisson核，并几乎处处给出有界调和函数的边界值。后续关于傅里叶分析的卷册通过极大函数对奇异积分进行估计。

## 其他书籍

福兰德[@folland1999, 第3章]按相同顺序讨论了极大函数、$\mathbb{R}^n$上的微分定理和有界变差函数。斯坦与沙卡奇[@steinshakarchi2005, 第3章]先用维塔利引理证明极大定理，再证明直线上的定理。陶[@tao2011, 第1.6节]先在直线上讨论，使用@exr:ldiff-hardylittlewood1930的日出引理，然后推广到$\mathbb{R}^n$。

在 Mathlib [@mathlib2026] 中，局部可积函数的类型是 `MeasureTheory.LocallyIntegrable`。覆盖引理是 `Vitali.exists_disjoint_subfamily_covering_enlargement`。Mathlib 证明了 Vitali 家族 `v` 的微分定理 `VitaliFamily.ae_tendsto_average`，以及球的微分定理 `IsUnifLocDoublingMeasure.ae_tendsto_average`。密度定理是 `Besicovitch.ae_tendsto_measure_inter_div`，测度的导数是 `VitaliFamily.ae_tendsto_rnDeriv`。在直线上，`Monotone.ae_differentiableAt` 是 @thm:ldiff-monotone 的第1部分。`AbsolutelyContinuousOnInterval` 是 @def:ldiff-absolutely-continuous，当已知导数可积时，`intervalIntegral.integral_eq_sub_of_hasDerivAt` 给出 @cor:ldiff-bounded-derivative。Mathlib 目前还没有在 $\mathbb{R}^n$ 上定义 Hardy-Littlewood 极大函数。
