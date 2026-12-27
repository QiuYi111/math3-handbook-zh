---
title: 补充阅读
---

## 历史

亨利·勒贝格在 1902 年的论文[@lebesgue1902]中，用集合$\{a < f < b\}$可测这一条件定义了可测函数。他在 1904 年的讲义[@lebesgue1904]中把函数的值域切成小区间，再把这些区间的原像的测度相加，这就是@sec:mfn-simple中阶梯函数的思路。勒贝格发现，可测函数的极限仍可测，因此他的积分可以取极限，而黎曼积分不行。

德米特里·叶戈罗夫于 1911 年证明，几乎处处收敛近乎一致收敛[@egoroff1911]。卡洛·塞韦里尼早在 1910 年一篇关于正交函数级数的论文中就得到了同样的结果，所以有些书称之为塞韦里尼–叶戈罗夫定理。尼古拉·卢津是叶戈罗夫在莫斯科的学生，他于 1912 年证明可测函数近乎连续[@lusin1912]。后来 J. E. 利特尔伍德把这些事实总结为实分析的三大原理，引文见@sec:mfn-lusin的末尾。

像测度源自概率论。1933 年柯尔莫哥洛夫把概率建立在测度之上[@kolmogorov1933]，随机变量由此成为可测函数，其分布则是概率在该随机变量下的像，如@sec:mfn-link-p1所示。

## 后续内容

第 5 章用标准形式定义简单函数的积分，并把可测函数$f \ge 0$的积分定义为所有不超过它的简单函数之积分的上确界。其主要引理说，@thm:mfn-simple-approx的阶梯函数序列$\varphi_n$能达到这个上确界；第 6 章把这个引理推广为单调收敛定理。第 7 章证明分层蛋糕公式，它用分布函数$\lambda_f$计算$\int |f| \, d\mu$。第 8 章证明紧支连续函数在$L^p$中稠密，这是卢津定理的一种形式；第 12 章对拉东测度证明卢津定理。

## 其他书籍

[@folland1999, 第 2 章] 按本章的顺序讨论可测函数、简单函数和叶戈罗夫定理，并在其第 7 章对拉东测度证明卢津定理。[@steinshakarchi2005, 第 1 章] 对$\mathbb{R}^n$上的勒贝格测度证明这两个定理，并叙述利特尔伍德的三大原理。[@tao2011, 1.3 节] 从简单函数出发建立积分，并把叶戈罗夫定理和卢津定理作为利特尔伍德原理的形式来证明。[@billingsley1995] 把随机变量看作可测映射，把它们的分布看作像测度。

在Mathlib中，可测映射是`Measurable`；`Continuous.measurable`、`Measurable.add`、`Measurable.mul`和`measurable_of_tendsto_metrizable`给出@prop:mfn-continuous-borel、@thm:mfn-operations和@thm:mfn-limits。简单函数是`MeasureTheory.SimpleFunc`，`MeasureTheory.SimpleFunc.eapprox`是@thm:mfn-simple-approx中的阶梯序列。Egorov定理是`MeasureTheory.tendstoUniformlyOn_of_ae_tendsto`，像测度是`MeasureTheory.Measure.map`[@mathlib2026]。
