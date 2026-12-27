---
title: 补充阅读
---

## 历史

戴德金在1871年版狄利克雷讲义的附录X中，把代数数域的整数定义为整系数首一多项式的根@dedekind1871。他证明这些整数构成一个环，并用理想代替数，以恢复像$\mathbb{Z}[\sqrt{-5}]$这样的环中的唯一分解。诺特1927年的论文把他的理论整理成公理@noether1927。其中一个条件是环是整闭的，于是“环上的整相关性”成了一个独立的概念。克鲁尔最先对整环证明了上方存在、不可比较和上升，并对以整闭整环为底环的情形证明了下延@swansonhuneke2006，第2.2节。科恩和赛登伯格在1946年更一般地证明了这些定理：对每个整扩张成立上方存在和上升；当底环是整闭整环时成立下降@cohenseidenberg1946。

## 它去了哪里

第六章用整性证明扎里斯基引理；诺特正规化使每个仿射代数都是多项式环上的整的有限扩张。第七章用@cor:intx-dimension和@thm:intx-going-down比较维数。第十章研究戴德金整环，即维数为$1$的整闭诺特整环。由@thm:intx-finite-closure可知，数域的整数环是戴德金整环。

在 Mathlib [@mathlib2026] 中，整元素是`IsIntegral`，整扩张是`Algebra.IsIntegral`。有限代数是`Module.Finite`，且@thm:intx-integral-criteria通过`IsIntegral.of_finite`来证明。整扩张的塔是`isIntegral_trans`和`Algebra.IsIntegral.trans`。整闭包是`integralClosure`，带谓词`IsIntegralClosure`。整闭整环是`IsIntegrallyClosed`，带`IsIntegrallyClosed.isIntegral_iff`，而@prop:intx-ufd-normal是实例`UniqueFactorizationMonoid.instIsIntegrallyClosed`。@prop:intx-field是`Algebra.IsIntegral.isField_iff_isField`，其中一个方向由`isField_of_isIntegral_of_isField`给出。@thm:intx-lying-over是`Ideal.exists_ideal_over_prime_of_isIntegral`，极大理想的情形带`Ideal.exists_ideal_over_maximal_of_isIntegral`和`Ideal.isMaximal_comap_of_isIntegral_of_isMaximal`。@prop:intx-incomparability是`Ideal.under_lt_under_of_integral_mem_sdiff`。一个素理想位于另一个之上是`Ideal.LiesOver`。@thm:intx-going-up是类`Algebra.HasGoingUp.of_isIntegral`的实例`Algebra.HasGoingUp`。它通过`Ideal.exists_ideal_ge_liesOver_of_le`使用，若要严格不等的一步则用`Ideal.exists_ideal_gt_liesOver_of_lt`。@thm:intx-going-down是类`Algebra.HasGoingDown`的一个没有独立名字的实例，位于文件`Mathlib/RingTheory/IntegralClosure/GoingDown.lean`中。与本章一样，它要求顶部的环是整环，即`IsDomain`和`FaithfulSMul`。它通过`Ideal.exists_ideal_le_liesOver_of_le`使用，若要严格不等的一步则用`Ideal.exists_ideal_lt_liesOver_of_lt`。@thm:intx-finite-closure是`IsIntegralClosure.finite`，其最后一句是`IsIntegralClosure.isNoetherianRing`。迹形式是`Algebra.traceForm`，且@lem:intx-trace-form是`traceForm_nondegenerate`。@lem:intx-trace-integral是`Algebra.isIntegral_trace`，而@eq:intx-discriminant的判别式是`Algebra.discr`。@cor:intx-dimension是库中新增的。

## 其他书籍

[@atiyahmacdonald1969, 第5章] 证明了本章的定理，然后转向赋值环。[@eisenbud1995] 中的“整依赖与零点定理”一章将整依赖与零点定理结合起来。[@matsumura1986] 在一小节中讨论了整扩张及其上行与下行。
