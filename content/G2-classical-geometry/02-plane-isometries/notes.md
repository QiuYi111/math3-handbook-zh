---
title: 补充阅读
---

## 历史

欧几里得把一个三角形放在另一个三角形上，证明了第一个全等定理，即第一卷命题4。托马斯·希思详细讨论了这种叠合法[@heath1908]。欧几里得未加命名就使用的运动，就是本章的等距变换。米歇尔·夏尔在1830年证明，刚体在空间中的每个位移都是螺旋运动，即绕某一轴旋转后沿此轴平移[@chasles1830]。其平面形式是@thm:ipl-chasles，空间形式是@exr:ipl-chasles-motion。

马祖尔和乌拉姆于1932年证明，一个实赋范空间到另一个实赋范空间的每个等距变换都是仿射变换[@mazurulam1932]。在带有点积的平面上，@thm:ipl-affine的证明更短。赫尔曼·魏尔在1952年的对称讲座中，把有限平面等距变换群的列表称为达·芬奇群[@weyl1952]。达·芬奇曾用这些群把礼拜堂安排在中央建筑的周围。魏尔的书还讲了第4章中的饰带图案和墙纸图案。

## 后续章节

第3章求空间的等距变换：那里至多需要四个反射，并且出现@exr:ipl-chasles-motion中的螺旋运动。第4章求带有两个方向平移的平面等距变换的离散群，即十七个墙纸群。第5章去掉对$A$的正交条件，研究所有仿射映射$x \mapsto Ax + b$。第7章研究球面的等距变换，它们是$O(3)$中的元素。第11章在直线反射之外加入圆反演，得到莫比乌斯变换，它们推广了@prop:ipl-complex-form的复数形式。第12章证明三反射定理在双曲平面和椭圆平面上也成立。

## 其他书籍

[@armstrong1988]从群论角度讨论平面等距变换和有限对称群。[@martin1982]以反射的乘积为基础建立平面几何，其中有许多@sec:ipl-composition风格的练习。[@hartshorne2000，第17节]“刚体运动与SAS”把平面的刚体运动与边角边全等公理联系起来。在Mathlib[@mathlib2026]中，仿射子空间的反射是`EuclideanGeometry.reflection`，其反射律和等距律分别是`EuclideanGeometry.reflection_reflection`和`EuclideanGeometry.dist_reflection`。马祖尔-乌拉姆定理是`IsometryEquiv.toRealAffineIsometryEquiv`；矩阵群$O(n)$和$SO(n)$分别是`Matrix.orthogonalGroup`和`Matrix.specialOrthogonalGroup`。位似变换是`AffineMap.homothety`。
