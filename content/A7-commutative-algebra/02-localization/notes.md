---
title: 补充阅读
---

## 历史

克鲁尔在只有一个极大理想的诺特环上建立了维数理论，这类环他称为 Stellenringe，即“位置环”[@krull1938]。舍瓦利取英文名称“局部环”来称呼它们，并研究了由极大理想幂所定义的拓扑[@chevalley1943]。扎里斯基与萨缪尔讨论了商环以及两个环的理想之间的对应[@zariskisamuel1958]。条件$u(at - bs) = 0$是@eq:lclz-equivalence中使该构造在有零因子时仍然成立的关键。

## 后续内容

第四章用局部化分离理想的准素分支。第五章证明，对整环而言，整闭性是局部性质。第七章用理想生成元的个数来界定$\dim A_{\mathfrak{p}}$。第八至十一章研究局部环：它们的完备化、维数以及正则局部环。第十章证明戴德金环的理想是局部自由的，第十二章证明平坦性是局部性质。

在 Mathlib [@mathlib2026] 中，局部化是 `Localization`，带有谓词 `IsLocalization` 和映射 `IsLocalization.lift` 作用于 @thm:lclz-universal。@sec:lclz-examples 的情形是 `Localization.Away` 和 `Localization.AtPrime`，且 @prop:lclz-local 等于 `Localization.AtPrime.isLocalRing`。@thm:lclz-prime-correspondence 是 `IsLocalization.orderIsoOfPrime` 与 `IsLocalization.isPrime_iff_isPrime_disjoint` 的组合。@prop:lclz-height 等于 `IsLocalization.AtPrime.ringKrullDim_eq_height`，且 @prop:lclz-noetherian 等于 `IsLocalization.isNoetherianRing`。模是 `LocalizedModule` 和 `IsLocalizedModule`。@prop:lclz-exact-local 是 `Module.eq_zero_of_localization_maximal` 与 `injective_of_localized_maximal`、`surjective_of_localized_maximal` 和 `exact_of_localized_maximal` 的组合。 annihilator 是 `Module.annihilator`，support 是 `Module.support`，且 @thm:lclz-support 等于 `Module.support_eq_zeroLocus`。@prop:lclz-fitting-generators 以这种形式未包含在 Mathlib 中。

## 其他书籍

[@atiyahmacdonald1969, 第3章] 讨论分式环和分式模、局部性质以及局部化的素理想，其习题中涉及支撑集。[@eisenbud1995, 第2章] 结合谱的几何来发展局部化理论。[@matsumura1986, 第4节] 讨论局部化，以及支撑集和谱。
