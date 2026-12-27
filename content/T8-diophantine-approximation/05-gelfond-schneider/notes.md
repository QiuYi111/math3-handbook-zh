---
title: 补充阅读
---

## 历史背景

希尔伯特于1900年提出了这个问题[@hilbert1902b]。格尔丰德在1929年证明：当$\beta$是虚二次域中的无理数时，$\alpha^\beta$是超越数；这包含了$e^\pi$[@gelfond1929]。库兹敏在1930年研究了实二次域中的$\beta$的情形，这包含了$2^{\sqrt2}$[@kuzmin1930]。1934年，格尔丰德[@gelfond1934]和施奈德[@schneider1935]各自独立地证明了这一定理，两人使用了不同的函数。@sec:dgsc-real采用施奈德选用的函数，@sec:dgsc-gelfond采用格尔丰德选用的函数。

西格尔于1929年为其他函数陈述了他的引理[@siegel1929]。劳伦特用一个行列式替代了辅助函数[@laurent1994]。

## 后续内容

第六章讨论多于两个对数的线性形式。在那里，用下界取代了“非零”，如@exr:dgsc-lower-bound所示。第七章证明西格尔引理的精确形式。T22证明施奈德-朗定理，它包含本章的定理。

在Mathlib [@mathlib2026] 中，西格尔引理是文件`NumberTheory/SiegelsLemma.lean`中的`Int.Matrix.exists_ne_zero_int_vec_norm_le`。数域版本在文件`NumberTheory/NumberField/House.lean`中。本书所用的版本中没有格尔丰德-施奈德定理。

## 其他书籍

[@baker1975b] 的第2章讲对数的线性形式，并把该定理作为一个特例。Niven的书 [@niven1956，第10章] 给出了细节很多的证明。Waldschmidt的书 [@waldschmidt2000] 从一开始就使用插值行列式，并讨论了六指数定理。
