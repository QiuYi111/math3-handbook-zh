---
title: 补充阅读
---

## 历史

1847年，库默尔分解了由素数阶单位根生成的整数，并在缺少真正素因子的地方引入了理想素因子@kummer1847。1871年，戴德金在狄利克雷讲义的补充卷X中，用理想（数的集合）取代了库默尔的理想因子@dedekind1871。1894年版的补充卷XI中，他再次讨论了这一理论@dedekind1894。一般认为，这些公理（包括链条件和整闭性）以及由这些公理证明的理想唯一分解，是诺特在1927年的一篇论文中提出的@noether1927。

1911年的一篇论文给出了整数环上有限生成模的结构定理，这归功于斯坦因茨@steinitz1911。@thm:dede-steinitz将其推广到任意戴德金整环上的无挠模。

克鲁尔1932年关于一般赋值的论文让赋值可以取自任意有序阿贝尔群@krull1932。在此之前，赋值只取实数值。同年，普吕弗研究了域中的整除性@prufer1932。那些非零有限生成理想都可逆的整环以他的名字命名。扎里斯基和塞缪尔的第二卷用了整整一章讨论赋值@zariskisamuel1960。

## 后续内容在哪里

第八章讨论了环在理想处的完备化。第十一章把离散赋值环推广到正则局部环，这类环的极大理想所需的生成元数达到了维数允许的少。T2《代数数论》从@prop:dede-closure和@thm:dede-factorization出发，证明数域的类群有限，并研究素数上方素理想的分解。在G7《代数簇》中，离散赋值环是曲线在光滑点处的局部环，类群则成为除子类群。G25和A13会再讲赋值和戴德金整环上的模。

在 Mathlib [@mathlib2026] 中，赋值环是`ValuationRing`，或者作为域的子环看是`ValuationSubring`；赋值是`Valuation`，值用乘法记号表示。@thm:dede-existence等于`LocalSubring.exists_le_valuationSubring`，@cor:dede-intersection等于`iInf_valuationSubring_superset`。离散赋值环是`IsDiscreteValuationRing`，@thm:dede-dvr等于`IsDiscreteValuationRing.TFAE`。戴德金整环是`IsDedekindDomain`，并满足维数条件`Ring.DimensionLEOne`，所以域也算在内。@prop:dede-local等于`isDedekindDomain_iff_isDiscreteValuationRing_atPrime`，@prop:dede-closure等于`integralClosure.isDedekindDomain`。分数理想是`FractionalIdeal`，@thm:dede-invertible等于`isDedekindDomain_iff_mul_inv_cancel`。关于分解，有`Ideal.uniqueFactorizationMonoid`和`Ideal.prod_normalizedFactors_eq_self`。非零素理想是`IsDedekindDomain.HeightOneSpectrum`，@prop:dede-crt的第一部分是`IsDedekindDomain.exists_forall_sub_mem_ideal`，@prop:dede-two-generators等于`IsDedekindDomain.exists_eq_span_pair`。类群是`ClassGroup`，`card_classGroup_eq_one_iff`是@prop:dede-class-trivial的一部分。@prop:dede-sum、@thm:dede-steinitz和@prop:dede-class-z-sqrt-5的证明是库中新加的。

## 其他书籍

[@atiyahmacdonald1969第9章] 用几页讲了离散赋值环和戴德金整环，第5章讲赋值环。[@matsumura1986]和[@eisenbud1995]把这两者放进了一般理论中。[@swansonhuneke2006]详细讲述了赋值和整闭性。[@zariskisamuel1958]介绍了戴德金整环的经典理想论。
