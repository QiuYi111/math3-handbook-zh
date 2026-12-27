---
title: 补充阅读
---

## 历史

1931年10月，冯·诺依曼告诉伯克霍夫：平均值在均方意义下收敛。伯克霍夫于12月1日将他的逐点定理寄往《国家科学院院刊》，该文于当月发表[@birkhoff1931]。冯·诺依曼的论文随后于1932年1月发表[@vonneumann1932a]。伯克霍夫和库普曼不久后指出，冯·诺依曼的结果更早。穆尔讲述了这段历史[@moore2015】。

霍普夫早年写过一本这方面的书[@hopf1937】。1954年，他证明了保序算子的极大定理[@hopf1954】；1965年，加西亚给出了@thm:bkh-maximal的简短证明[@garsia1965】。辛钦在流的情形下证明了@thm:bkh-khinchin[@khinchin1934】。

博雷尔在1909年研究了正规数[@borel1909】，那时还没有遍历定理。富斯滕贝格和凯斯滕在1960年研究了随机矩阵的乘积[@furstenbergkesten1960】。金曼1968年的定理是为一个随机介质中的流体模型而提出的，它包含了他们的结果[@kingman1968】。

布尔盖恩证明了：当$f \in L^p$满足$p > 1$时，平均值$\frac1N \sum_{n<N} f(T^{n^2}x)$几乎处处收敛[@bourgain1989]。

## 后续内容

第四章用各项本身代替平均值，并讨论混合。第六章将@thm:bkh-birkhoff应用于连分数，第八章用@lem:bkh-fekete定义熵。第十章把系统分解为遍历部分，第十一章研究跨多个$T$的幂的平均值。Oseledets定理在N27，Bourgain定理属于N37。

@cor:bkh-strong-law的证明是本手册中的第三个证明，前两个在P3第4章和第11章。N13第1章的朝阳引理与@fig:bkh-maximal有相同的图景。

## 其他教材

Einsiedler与Ward在第二章证明了这些定理[@einsiedler2011】，Petersen在其著作第二章中也有证明[@petersen1983】。Walters同样证明了这些定理[@walters1982】。Krengel的书只讨论遍历定理[@krengel1985]。

Mathlib 将@thm:bkh-von-neumann作为`ContinuousLinearMap.tendsto_birkhoffAverage_orthogonalProjection`，将@thm:bkh-maximal作为`setIntegral_support_birkhoffMax_nonneg`，并将实数的@lem:bkh-fekete作为`Subadditive.tendsto_lim`[@mathlib2026]。
