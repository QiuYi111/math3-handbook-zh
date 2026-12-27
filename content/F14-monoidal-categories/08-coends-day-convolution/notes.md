---
title: 补充阅读
---

## 历史

Yoneda 于1960年在一篇关于$\operatorname{Ext}$ [@loregian2021] 的论文中使用了端与余端。Day 于1970年为在对称单态闭范畴中富集的范畴构建了卷积 [@day1970]。Im 与 Kelly 于1986年证明了它的万有性质 [@imkelly1986]。Joyal 于1981年引入了 species，用于形式幂级数的组合理论 [@joyal1981]。

## 它通向哪里

第11章从作用于向量空间的函子 $\omega$ 出发，结合 $\operatorname{Nat}(\omega, \omega \otimes V) \cong \operatorname{Hom}(B, V)$，构建出一个余代数 $B$，并用 Fubini 定理计算 $B$ 的乘积。第12章加入幂等元的和与像，如 @sec:cody-karoubi 所示，构建出一个类似于 $S_n$ 表示的范畴，其中用数 $t$ 代替 $n$。

## Mathlib（玛斯利布）

Mathlib [@mathlib2026] 将端与余端作为 `end_` 和 `coend`，将包络作为 `Idempotents.Karoubi`，将卷积作为 `MonoidalCategory.DayConvolution` 及其内部 hom，以及 `Profunctor`。在我们引用的版本中，搜索未找到 @prop:cody-trace 和 @prop:cody-cauchy。关于 `DayFunctor` 的文件指出，@thm:cody-day-universal 的万有性质尚待完成。

## 其他书籍

[@maclane1998, 第九章和第十章] 讨论了端、Fubini 定理和 Kan 延拓。[@loregian2021] 是一整本关于范畴演算的书，第五章讨论 profunctor。[@riehl2016, 第六章] 从极限和余极限构建 Kan 延拓。
