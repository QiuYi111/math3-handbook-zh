---
title: 补充阅读
---

## 历史

Puppe于1962年针对稳定同伦范畴给出了正合三角形的公理[@may1999，第20节]。Verdier在Grothendieck指导下的论文包含八面体公理和商$\mathcal{T}/\mathcal{N}$；该论文写于1967年，全文于1996年印出[@verdier1996]。Neeman [@neeman2001]研究大三角范畴。

## 它去了哪里

第12章把@thm:tria-verdier-quotient应用于无环复形，得到导出范畴，并用望远镜处理无界复形。第13章把函子延拓到商范畴，而@thm:tria-adjoint使其伴随对成为三角的。

在Mathlib [@mathlib2026]中，公理TR1至TR3对应`CategoryTheory.Pretriangulated`，八面体公理在`CategoryTheory.IsTriangulated`中加入。两个分式演算`HasLeftCalculusOfFractions`和`HasRightCalculusOfFractions`位于命名空间`CategoryTheory.MorphismProperty`下。第二个就是我们的@def:tria-calculus。

## 其他书籍 {#sec:tria-other-books}

Weibel[@weibel1994，第10章]沿着同样的路径得到导出范畴，但锥的符号相反。Kashiwara和Schapira[@kashiwaraschapira2006，第7章和第10章]先讨论局部化，且讨论更一般。在Neeman的书中，八面体公理有另一种形式：TR3中的填充可选得使它的锥也是好三角形。
