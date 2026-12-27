---
title: 补充阅读
---

## 历史

安德烈·韦伊1946年的著作通过仿射空间中的代表及其间的双有理对应来定义“抽象簇”@weil1946。他需要这样的簇来在任意特征下构造曲线的雅可比簇。1955年，让-皮埃尔·塞尔通过开集上的函数环来描述一个簇@serre1955。@sec:vspc-spaces遵循这一思想。

周炜良引理出自周炜良1957年的论文@chow1957。永田雅宜于1962年证明每个簇都是一个完备簇的开部分@nagata1962b。同年，广中平祐在一篇论文中用到过一个维数为$3$的非射影完备光滑簇@hironaka1962。有限群的不变环在任意特征下都有限生成，其证明用到了整元素和有限模，这是艾米·诺特1926年的结果@noether1926。

## 延伸方向

A11 代数群：用闭子群对一个线性群作商。G13 概形：用环的元素代替函数。

在 Mathlib@mathlib2026中，本章的对象是特殊的概形。概形的类型是`AlgebraicGeometry.Scheme`，粘合数据为`AlgebraicGeometry.Scheme.GlueData`，性质`AlgebraicGeometry.Scheme.IsSeparated`为分离性。文件`Mathlib/AlgebraicGeometry/Normalization.lean`处理概形相对于一个态射的正规化。群的不变量是`FixedPoints.subalgebra`，而`Algebra.IsInvariant.isIntegral`说明一个环在有限群的不变量上是整的。我们未找到@def:vspc-space意义下、$k$值空间与函数构成的空间的定义。

## 其他书籍

马姆福德在第一章第五、六、九节定义了预簇、积、簇和完备簇@mumford1999。沙法列维奇在第二章第五节讨论正规簇，在第一、二章的例题中讨论有限群作用下作商@shafarevich2013。哈茨霍恩在第二章第6节比较除子与线丛@hartshorne1977。塞尔关于代数群与类域论的书中，第三章讨论簇在有限群作用下的商@serre1959。
