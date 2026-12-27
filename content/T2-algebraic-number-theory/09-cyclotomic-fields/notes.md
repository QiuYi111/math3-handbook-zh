---
title: 补充阅读
---

## 历史

欧拉曾在1753年的一封信中声称给出了指数$3$的证明，但他在1770年《代数》一书中的证明存在漏洞。他用数$a + b\sqrt{-3}$进行计算，仿佛这些数具有整数的算术性质。索菲·热尔曼将问题分为两种情形，并证明了对所有小于$100$的素数指数，第一种情形成立@oconnor1996fl。

1847年3月1日，拉梅在巴黎宣布了一项一般性证明@lame1847，并说这一想法来自刘维尔。刘维尔随后发言，对素因子分解的唯一性表示怀疑。5月24日，他宣读了一封库默尔的信，库默尔在信中说素因子分解并不唯一，而理想数可以弥补这一缺陷@oconnor1996fl。库默尔在1845年就已发现理想数@lemmermeyer2009。正则素数的证明完成于1847年3月底，他于4月将证明寄给了狄利克雷。莱默迈尔根据信件指出，雅可比关于雅可比和的工作引导库默尔发现了理想数@lemmermeyer2009。1857年，巴黎科学院授予库默尔该定理的奖项，尽管他并未参赛@oconnor1997ku。关于正则素数的完整证明，包括两种情形和判别准则，见@kummer1850。

## 后续内容

第五章给出了证明类群为平凡群的界限，第六章证明了它总是有限的。第七章求出单位群的秩。第十章证明了类数公式，该公式是库默尔准则的基础。在T4中，曲线$x^3 + y^3 = 1$是一个椭圆曲线，第九节中的界限$\lvert A \rvert < 2\sqrt p$是关于所有椭圆曲线的一个定理的特例。

在 Mathlib [@mathlib2026] 中，素数幂对应的 @thm:cyfd-integers 是 `IsCyclotomicExtension.Rat.isIntegralClosure_adjoin_singleton_of_prime_pow`，而 `IsCyclotomicExtension.Rat.discr_prime_pow` 是判别式。`IsCyclotomicExtension.Rat.three_pid` 和 `IsCyclotomicExtension.Rat.five_pid` 属于 @prop:cyfd-euclidean，整数对应的 @thm:cyfd-three 是 `fermatLastTheoremThree`。我们没有在那里找到正则素数的定义。

## 其他书籍

[@edwards1977] 一步步遵循库默尔的方法，包括他的计算，证明了正则素数的两种情形。[@stewarttall2015] 从代数数开始，引导初学者到达库默尔定理。[@marcus2018] 包含大量关于循环域的练习题。[@irelandrosen1990] 讨论高斯和与雅可比和，并利用它们计算曲线上的点数。[@washington1997] 是库默尔之后关于循环域的标准教材，给出了第8节和第10节陈述的证明，直至赫尔布拉德定理。
