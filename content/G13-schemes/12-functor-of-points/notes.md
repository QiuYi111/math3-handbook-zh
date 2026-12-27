---
title: 补充阅读
---

## 历史

兰兰1954年的论文是关于模的Ext群@yoneda1954。麦克莱恩将这个引理以他的名字命名。《元素》的第一部分定义了方案在另一个方案中的点@grothendieck1960，第3.4节；第三部分有一节关于可表函子@grothendieck1961，第0章，第8节。1961年5月，格罗滕迪克在布尔巴基研讨会作了关于希尔伯特方案的演讲@grothendieck1961b。该文通过函子构造方案：构造一个相干层商的方案，作为特例即希尔伯特方案。其推论5.3求出了它们的切空间。

1962年，嘉当将代数群定义为从交换代数到群（范畴）的可表函子@cartier1962。这是@sec:fop-groups的观点。

## 后续内容

米田引理与泛元素见F6第4章。G7第10章讨论域上的格拉斯曼流形及其方程。在本卷中，圆一开始是一组解。本章用到了第3章的点、第4章的纤维积、第6章的赋值判别法和第10章的提升性质。这个性质是一条关于函子的陈述：对光滑概形，其点可沿幂零加厚局部提升（@thm:smo-lifting）。

A10讲层上同调，G14把它应用于概形。有了它，就能计算Picard概形的切空间。A11研究仿射群概形，G19把平展映射当作覆盖，G23讨论栈，X6讨论凝聚集。

在Mathlib@mathlib2026中，我们没有找到对应于@thm:fop-grassmannian、@prop:fop-tangent-grassmannian或@prop:fop-points-on-line的定理。文件`Mathlib/AlgebraicGeometry/Sites/Representability.lean`包含关于可表函子的一般定理，文件`AlgebraicGeometry/Group/Affine.lean`比较了仿射群概形与Hopf代数。

## 其他书籍

Eisenbud和Harris的第VI章是对点函子的友好介绍，涉及切空间和希尔伯特概形@eisenbudharris2000。Görtz和Wedhorn从一开始就用函子，其第8章证明了可表函子定理，并构造了格拉斯曼流形@gortzwedhorn2010。Mumford在《红皮书》第II章引入了取值于概形的点@mumford1999。Vakil有许多关于泛性质和格拉斯曼流形的习题@vakil2025。
