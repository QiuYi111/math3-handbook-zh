---
title: 补充阅读
---

## 历史

韦尔需要不位于任何固定射影空间中的代数簇。1946年，他用仿射片段拼出抽象簇，并规定了坐标变换的规则 [@weil1946]。1955年，塞尔为这些片段赋予了函数层，上同调由此成为研究任意特征代数闭域上代数簇的工具 [@serre1955]。同年，谢瓦莱用 *schéma* 一词表示函数域中的一族局部环 [@chevalley1955b]。

格罗滕迪克把所有交换环作为基本构件[@grothendieck1960]。在第一版中，*préschéma* 指我们今天所说的概形，而 *schéma* 指分离概形。后来较短的词胜出。任何非空的拟紧概形总有一个闭点。施魏德通过粘合构造了一个没有闭点的概形[@schwede2005]，而@exr:schm-no-closed-point在赋值环的谱中找到了一个。

## 它去了哪里

第4章研究基上的概形，并构造积。第6章排除了有两个原点的直线。第7章由分次环构造$\mathbb{P}^n_A$，并证明它是适当的。第9章用线丛描述到$\mathbb{P}^n$的态射，这弥补了@thm:schm-local-points在一般环上失效的问题。第12章用所有环中的点来描述概形。@thm:schm-varieties的簇在G7的第12章，其拓扑在A7的第1章。

在Mathlib [@mathlib2026] 中，粘合数据是`AlgebraicGeometry.Scheme.GlueData`。@sec:schm-local-properties的性质对应类`AlgebraicGeometry.IsReduced`、`AlgebraicGeometry.IsIntegral`和`AlgebraicGeometry.IsLocallyNoetherian`，函数域是`AlgebraicGeometry.Scheme.functionField`。@lem:schm-qcqs的最后一句是`AlgebraicGeometry.isLocalization_basicOpen_of_qcqs`。

## 其他书籍

Hartshorne 在第二章第2节和第3节讨论了概形及其基本性质 [@hartshorne1977]。Vakil 以这个名字给出仿射交流引理，并配有许多习题 [@vakil2025】。Görtz 和 Wedhorn 很早就研究了点函子，并在第3章中把簇视为概形 [@gortzwedhorn2010]。Eisenbud 和 Harris 在$\mathbb{Z}$上画出概形 [@eisenbudharris2000]。
