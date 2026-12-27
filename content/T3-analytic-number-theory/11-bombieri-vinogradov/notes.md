---
title: 补充阅读
---

## 历史

关于该假设在平均意义下是否成立的问题，比该定理本身更早。A. 雷尼在1948年使用对模的平均，把偶数写成一个素数加一个只有少数素因子的数[@renyi1948]。M. B. 巴尔班发展了一种利用零点密度的方法[@barban1966]。1965年，E. 邦别里用他的大筛法证明了本章的定理[@bombieri1965]。同年，A. I. 维诺格拉多夫用巴尔班的方法，对模数不超过$x^{1/2 - \varepsilon}$的情形发表了它[@vinogradov1965]。P. X. 加拉格尔在1968年给出了一个更短的证明，不需要零点[@gallagher1968]。R. C. 沃恩用他的恒等式替代了$\frac{L'}{L}$的使用[@vaughan1980]，这就是本书中的证明。

H. Davenport 和 H. Halberstam 于1966年证明了均方定理@davenporthalberstam1966。该定理也以 Barban 命名，以纪念他@barban1966。E. C. Titchmarsh 于1930年在广义假设下求出了$\sum \tau(p - 1)$中的常数@titchmarsh1930。Yu. V. Linnik 用他的离散方法证明了无需假设的公式@linnik1963。P. D. T. A. Elliott 和 H. Halberstam 在一篇1970年发表的论文中提出了他们的猜想@elliotthalberstam1970。

## 它去了哪里

第12章收集了关于黎曼假设的已知内容。其中零点是按平均值来计数的，正如这里的误差项一样。计划中的卷册T9（筛法）将使用该定理代替假设。

## 其他书籍

[@davenport2000] 以这种方式证明了该定理，第29章则涉及平方平均值。[@iwanieckowalski2004] 第17章讨论了比素数更一般的序列。[@bombieri1987] 是发现者本人的完整论述，包含筛法及其应用。

Mathlib [@mathlib2026] 中，字符的原始特征由 `DirichletCharacter.primitiveCharacter` 表示，函数 $L(s, \chi)$ 的模变化由 `DirichletCharacter.LFunction_changeLevel` 表示。后者是 @lem:anbv-reduction 的模型。其中未发现模上的平均值。本章的 Lean 模块将是 `Math3/T3/Ch11BombieriVinogradov.lean`。其中新增的内容为 @lem:anbv-reduction 和 @thm:anbv-bombieri-vinogradov。
