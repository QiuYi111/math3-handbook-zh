---
title: 补充阅读
---

## 历史

实二次域的情形是佩尔方程，T1讲述了它的悠久历史。Lenstra介绍了今天如何对大数解这个方程[@lenstra2002]。1846年，狄利克雷确定了代数整数$\vartheta$对应的环$\mathbb{Z}[\vartheta]$的单位[@dirichlet1846]。他此前已处理过三次情形。他的通报只是一份概要，细节后来由他的学生巴赫曼补上。Elstrodt讲述了这个故事，还提到库默尔的一句话：狄利克雷在罗马西斯廷教堂听复活节音乐时，想到了证明的思路[@elstrodt2007]。雅可比称该定理是数论中最重要的定理之一，也是最棘手的定理之一。狄利克雷用抽屉原理来产生单位。通过凸体这一思路依赖于闵可夫斯基定理[@minkowski1896]，如第5章所述。

克罗内克关于所有共轭都在单位圆盘内的代数整数的定理出自1857年[@kronecker1857]。在本章中，它给出对数的核，以及CM域中的商$u/\bar u$。

@lem:unth-artin 的界限源自埃米尔·阿廷1956年和1957年的讲座 [@artin1959, 第169-170页]。

Remak问：对哪些域，调整子控制判别式[@remak1952]？他发现，恰好必须排除CM域。他的论文于1938年提交，1952年在他去世后印出。

单位方程$x + y = 1$追溯到Siegel[@siegel1921a]；对$\mathbb{Q}$中有限多个素数的情形，追溯到Mahler[@mahler1933]。Parry 1950年的定理包含数域中$S$-单位的情形[@parry1950]。Evertse和Győry叙述了后来的发展，一直到有限生成整环以及可计算的界[@evertsegyory2013]。

## 下文去向

第8章回到实二次域。在那里，基本单位就是约化形式的一个循环转一圈。第9章描述$\mathbb{Q}(\zeta_p)$的许多单位，并用到每个单位都是单位根乘以一个实单位。在第10章，调整子与类数并列出现在$K$的ζ函数在1处留数的公式中。对于椭圆曲线上的下降法，T4需要本卷的两个事实：类群有限，以及$S$-单位构成有限生成群。

在 Mathlib [@mathlib2026] 中，单位的对数嵌入是 `NumberField.Units.logEmbedding`。它省略了一个嵌入，所以其取值填满一个空间 $\mathbb{R}^r$，而不是一个超平面。单位格是 `NumberField.Units.unitLattice`，其秩为 `NumberField.Units.unitLattice_rank`。形式 $u = \zeta\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}$ 等于 `NumberField.Units.exist_unique_eq_mul_prod`，调节数是 `NumberField.Units.regulator`。对于 CM 域，指数是 $1$ 或 $2$（由 `NumberField.IsCMField.indexRealUnits_eq_one_or_two` 给出）。

## 其他书籍

@marcus2018和@stewarttall2015以类似的详略程度证明了单位定理，并附有许多习题。@neukirch1999第一章给出了一种让类群和单位一同出现的证明。@cohen1993说明了如何对高次域计算单位和类群。
