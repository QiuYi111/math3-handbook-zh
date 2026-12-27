---
title: 补充阅读
---

## 历史

Kan 在 1958 年关于伴随函子的论文中，通过现在称为逗号范畴的那些范畴上的极限，构造了以他名字命名的扩张，见@sec:kan-pointwise[@kan1958]。Frobenius 的诱导表示是更早的例子，而@sec:kan-induced给出了$G$-集上的类似情形。

Gabriel 和 Ulmer 在他们关于局部可表范畴的书中研究了 Kan 扩张和稠密函子 [@gabrielulmer1971]。文献@sec:kan-density中的稠密度定理是他们使用的工具之一。Mac Lane 在其书关于 Kan 扩张的一章以“所有概念都是 Kan 扩张”收尾，并列出了@sec:kan-adjoints[@maclane1998, 第X.7节]。

## 后续内容

第12章研究拓扑空间上的预层与层。沿 Yoneda 嵌入的扩张给出单纯集的几何实现。对于把$[n]$映到范畴$[n]$中链的函子，沿其扩张的右伴随是范畴的神经，G5 介绍这些单纯方法。A6 卷讨论模的张量积，它是一个余端。

包`kan`实现了@sec:kan-compute的算法，其测试检查了本章对小范畴和群的结果。

## Mathlib（玛斯利布）

在 Mathlib [@mathlib2026] 中，`F`沿`L`的左 Kan 扩张是一个`Functor.LeftExtension`，`Functor.IsLeftKanExtension`说明它是万有的。取定的扩张是`Functor.leftKanExtension`，其单位是`Functor.leftKanExtensionUnit`；对偶情形是`Functor.RightExtension`、`Functor.IsRightKanExtension`和`Functor.rightKanExtension`。函子`Functor.lan`和`Functor.ran`通过`Functor.lanAdjunction`和`Functor.ranAdjunction`给出@thm:kan-adjoint。

对象上的逗号范畴是`CostructuredArrow`和`StructuredArrow`。@def:kan-pointwise的逐点扩张是`Functor.LeftExtension.IsPointwiseLeftKanExtension`和`Functor.HasPointwiseLeftKanExtension`。公式@eq:kan-pointwise是`Functor.leftKanExtensionObjIsoColimit`，而@prop:kan-preserve使用`Functor.PreservesLeftKanExtension`。

稠密度定理是`Functor.Elements.isColimitYonedaCocone`，`denseAtYoneda`用逗号范畴表述它。@thm:kan-yoneda-extension的伴随是`Presheaf.restrictedULiftYonedaAdjunction`。端和余端是`Limits.end_`和`Limits.coend`，伴随有`Limits.Wedge`和`Limits.Cowedge`。神经是`nerve`，`nerveAdjunction`使`nerveFunctor`成为右伴随。

## 其他书籍

[@maclane1998, 第X章] 讨论 Kan 扩张、余端、逐点公式和稠密度。[@riehl2016, 第6章] 证明逐点公式，并列举属于 Kan 扩张的概念，其中有许多拓扑学的例子。
