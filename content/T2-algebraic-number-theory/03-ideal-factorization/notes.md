---
title: 补充阅读
---

## 历史

Kummer 研究了由素数阶单位根生成的整数。在 1847 年的一篇论文中，他在缺少真正素因子的地方添加了理想素因子，用这些因子满足的整除性判别法来定义它们，并证明了分解为这些因子是唯一的 [@kummer1847]。他在 1850 年发表了关于正则素数情形下费马大定理的一般性证明 [@kummer1850]。Edwards 按历史顺序讲述这一历程，其中一章讲理想因子，一章讲正则素数 [@edwards1977]。

戴德金用真正的数构成的集合取代了理想数。他于1871年为狄利克雷讲义所作的补充中，为每一个代数数域引入了理想@dedekind1871。1877年的论文用$a + b\sqrt{-5}$@dedekind1877阐述了这一理论，史蒂尔威尔曾将其翻译@dedekind1996。1882年，戴德金与韦伯用同样的理想建立了单变量代数函数的理论@dedekindweber1882。这是A7中这一通用理论的一个来源。卡尔利茨关于至多有两个理想类的数域的刻画发表于1960年@carlitz1960。

## 它去了哪里

第4章对每个素数$p$分解$p\mathcal{O}_K$，并说明$L$中的素数如何位于$K$中的素数之上。第6章证明对每个$K$，$\operatorname{Cl}(K)$都是有限的，计算许多域的类数，并再次讨论@sec:idfn-equations的方程。第8章把二次域的类与二元二次型联系起来，并解释@fig:idfn-classes的两行。第9章回到Kummer的环，第10章按范数统计理想。

在 Mathlib [@mathlib2026] 中，理想的范数是 `Ideal.absNorm`。它被定义为幺半群同态，因此 @thm:idfn-norm-multiplicative 是定义的一部分。@prop:idfn-norm-determinant 等于 `Ideal.natAbs_det_basis_change`，@prop:idfn-norm-principal 等于 `Ideal.absNorm_span_singleton`，且 @prop:idfn-finite 等于 `Ring.HasFiniteQuotients.finite_absNorm_le`。@exr:idfn-norm-inside 属于 `Ideal.absNorm_mem`。“包含即整除”的规则是 `Ideal.dvd_iff_le`。类群是 `ClassGroup`，由 `ClassGroup.mk0_eq_one_iff` 可知，一个理想属于平凡类当且仅当它是主理想。分数理想的范数是 `FractionalIdeal.absNorm`。

## 其他书籍

[@marcus2018, 第3章] 讨论了数环中的素因子分解，并配有大量习题。[@stewarttall2015] 从代数数出发，讨论类群，并将理论应用于费马大定理。[@neukirch1999, 第一章] 篇幅较短。它证明了戴德金环中的因子分解，然后讨论了范数和类。
