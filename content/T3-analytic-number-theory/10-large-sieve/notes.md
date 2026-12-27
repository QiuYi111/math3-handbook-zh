---
title: 补充阅读
---

## 历史

林尼克于1941年在一篇三页的短文中发表了大筛法 [@linnik1941]。雷尼于1948年用它证明了：从4开始的每个偶数都是一个素数与其素因子个数有界的数之和 [@renyi1948]。邦比埃于1965年证明了特征情形的强形式，并由此证明了第11章的定理 [@bombieri1965]。达文波特与哈尔伯斯塔姆提出了任意点集在给定最小距离下的不等式 [@davenporthalberstam1966b】。加拉格尔给出了第10.2节的简短证明 [@gallagher1967】。蒙哥马利与沃恩证明了精确形式 [@montgomeryvaughan1973; @montgomeryvaughan1974]。

布伦于1915年用埃拉托斯特尼筛法研究孪生素数[@brun1915]。E. C. 蒂奇马什于1930年用布伦的方法研究等差数列中的素数[@titchmarsh1930]。

## 后续内容

第11章用@thm:anls-bilinear和@thm:anls-brun-titchmarsh证明邦比埃–维诺格拉多夫定理。第12章用均值估计研究$\zeta(s)$的零点。

## 其他书籍

[@montgomery1978] 综述了该不等式、其证明及其常数。[@davenport2000, 第27章] 篇幅简短，内容接近第10.2至10.5节。[@iwanieckowalski2004, 第7章] 给出一般原理，并用许多其他族代替特征。

Mathlib [@mathlib2026] 包含线性映射的伴随算子 `ContinuousLinearMap.adjoint`，其范数相同。这在一般情况下就是 @lem:anls-duality。它还包含塞尔伯格筛法，形式为 `SelbergSieve`。我们在其中没有找到大筛不等式。本章的 Lean 模块将是 `Math3/T3/Ch10LargeSieve.lean`。其中新增的内容是 @thm:anls-additive 和 @thm:anls-brun-titchmarsh。
