---
title: 补充阅读
---

## 历史

韦伊用通用域（一个包含所有坐标的大代数闭域）来处理抽象簇的乘积和域的扩张@weil1946。格罗滕迪克用基变换取代了它。在《代数几何原理》第一卷中，纤维积居于中心地位，基上的概形是主要研究对象@grothendieck1960。这使得模$p$的约化和域的扩张成了同一构造的两种情形。@exr:fpr-field-dimension的维数公式在格罗滕迪克的《代数几何原理》中就已经出现。夏普对它作了单独处理@sharp1977。

## 本章在书中的位置

本章的基变换是第二部分的基础。第五章讨论态射的有限性，第六章使用对角态射和闭浸入。第八章用拟凝聚理想层来描述闭子概形。第十章和第十一章研究纤维光滑或其变化不发生跳跃的族。拉回的一般概念见F6的第五章，张量积见A6的第五章。

在Mathlib@mathlib2026中，纤维积是`CategoryTheory.Limits.pullback`，@lem:fpr-affine是`AlgebraicGeometry.pullbackSpecIso`。闭浸入是`AlgebraicGeometry.IsClosedImmersion`。闭集上约化诱导结构的理想是`AlgebraicGeometry.Scheme.IdealSheafData.vanishingIdeal`，而一个域上的概形若其所有基变换都约化，则称它为`AlgebraicGeometry.GeometricallyReduced`。

## 其他书籍

哈茨霍恩在第二章第三节中介绍了纤维积、纤维和浸入@hartshorne1977。格茨和韦德霍恩在第四章讨论纤维积，在第五章讨论域上概形的几何性质@gortzwedhorn2010。瓦基尔列出了一长串纤维积的例子，并详细论述了态射的像@vakil2025。艾森伯格和哈里斯计算了许多带重数的纤维和交@eisenbudharris2000。
