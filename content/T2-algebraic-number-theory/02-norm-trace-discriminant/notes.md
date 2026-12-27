---
title: 补充阅读
---

## 历史

戴德金把判别式归属于域，不只是方程。1878年，他研究了整数$\theta$的指数，并说明了如何用多项式判断某个素数是否整除这个指数[@dedekind1878]。三次多项式$x^3 - x^2 - 2x - 8$属于@ex:nrmd-dedekind，是他的例子。他算出了根的幂的判别式$-2012$，以及域的判别式$-503$，他称后者为*Grundzahl*（基本数）。他并证明了每个指数都是偶数。后来，亨泽尔研究了整除一个域的所有指数的素数[@hensel1894]。

判别式的符号可追溯到布里尔1877年关于方程判别式的一篇论文[@brill1877]。斯蒂克尔贝格那篇涉及模$4$的论文，收在1897年苏黎世第一届国际数学家大会的论文集里[@stickelberger1897]。报告曾列入议程，但当时没有时间进行了。

对随机多项式来说，条件@cor:nrmd-squarefree常常成立。但要证明它在给定的次数下有无穷多次成立，却很困难。凯德拉对每个次数都给出了一个构造，也对该次数所允许的每个实根个数都给出了构造[@kedlaya2012]。

## 走向何处

第四章说明哪些素数整除$d_K$。这些素数，就是它们在$\mathcal{O}_K$中的理想含有重因子的那些素数。同一章用指数来分解素数，并证明戴德金的三次域没有幂整基。在第五章中，数$\sqrt{\lvert d_K\rvert}$是格的一个单元格体积除以$2$的某次幂，如@fig:nrmd-area所示。第九章求出每个分圆域的判别式。

在 Mathlib [@mathlib2026] 中，一族元素的判别式是`Algebra.discr`，$d_K$定义为`NumberField.discr`。定理`NumberField.discr_eq_discr`说，每个整数基都给出同一个数。@prop:nrmd-square等于`Algebra.discr_eq_det_embeddingsMatrixReindex_pow_two`，@prop:nrmd-power-basis的范数形式是`Algebra.discr_powerBasis_eq_norm`。@prop:nrmd-units中判断单位的条件是`NumberField.isUnit_iff_norm`，@prop:nrmd-sign是`NumberField.sign_discr`。

## 其他书籍

[@marcus2018，第 2 章] 在一章中讨论判别式、整数基和合成域，并配有许多习题。[@stewarttall2015] 用同样的素数处检验计算整数基，还有许多小例子。[@neukirch1999，第 I 章] 篇幅较短，它把判别式放在整环扩张的一般框架中讨论。
