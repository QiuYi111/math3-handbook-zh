---
title: 补充阅读
---

## 历史

亨泽尔在1897年把数写成素数幂的级数，模型是函数在某点处的展开[@hensel1897]。他1908年的书全书都用这类级数[@hensel1908]。书中先给出级数，再从中读出大小。库尔沙克反过来做[@kurschak1913]。他在任意域上定义绝对值，并用它完备化该域，就像康托尔对实数所做的那样。@lem:padl-completion的证明走的就是这条路。

1907年，汉恩研究了阿基米德公理不成立的有序群，并把它们的元素写成良序集上的和[@hahn1907]。广义幂级数的域就从这一思想发展而来[@exr:lcmp-rational-exponents]。

为什么数域与$\mathbb{F}_q(t)$的有限扩张共用一个名称？阿廷和惠普尔斯证明，乘积公式加上关于一个点的一个条件，就能刻画它们以及其它常数域上的函数域[@artinwhaples1945]。在这些域中，整体域是那些非阿基米德完备化有有限剩余域的域。

## 后续内容

第3章通过从$n$位到$n + 1$位数字的那一步，把因式分解从剩余域提升到$\mathcal{O}_K$。第4章研究群$U_K^{(n)}$，并证明每个局部域都是$\mathbb{Q}_p$的有限扩张或是形如$\mathbb{F}_q((t))$的域。T6 一次性考虑一个整体域在$F_v$的所有完备化。

在 Mathlib [@mathlib2026] 中，域的完备化是`UniformSpace.Completion`，形式洛朗级数是`LaurentSeries`。@thm:lcmp-locally-compact与引理`Valued.integer.properSpace_iff_completeSpace_and_isDiscreteValuationRing_integer_and_finite_residueField`很接近，后者谈的是整数环。类`IsNonarchimedeanLocalField`就是局部域的定义。

## 其他书籍

@cassels1986第二章和第四章以相似的顺序讲述完备化与级数，并配有大量习题。@serre1979第一卷和第二卷从离散赋值环开始，篇幅简短且完整。@neukirch1999第二章第4节讲述完备化，第5节讲述局部域。
