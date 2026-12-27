---
title: 补充阅读
---

## 历史

基灵在一系列论文中对单李代数进行了分类，这些论文始于1888年[@killing1888]。所写的整数$\langle\beta, \alpha\rangle$出现在第二篇论文中[@killing1888b]，代数$G_2$也出现在那里，它是第一个超出经典系列的代数。@exr:rsys-killing-g2用这些整数处理秩为$2$的情形。霍金斯在[@hawkins2000]中讲述了这段历史。

反射后来成为一个独立的研究主题。科克斯特研究了所有维度中由反射生成的离散群@coxeter1934，@exr:rsys-coxeter是平面情形。@def:rsys-root-system形式的根系公理出自布尔巴基@bourbaki1968。布尔巴基在开始时并不假定（R2），他把满足（R2）的根系称为简化的根系。简单根的编号，其中$\alpha_1$在$G_2$中是短根，也出自此书。类型所用的字母更早，可追溯到基灵，卡坦对其记号稍作修改@coleman1989。例如，$G_2$在基灵的记号中为 IIC。

## 它去了哪里

第八章研究由反射$s_\alpha$生成的群。该群作用在室上，这解释了室的个数。第九章把基的整数$\langle\alpha_i, \alpha_j\rangle$放在一个矩阵中，对不可约根系进行分类，并回到李代数。在第十一章和第十二章中，基本室和根格描述所有模的权。

在 Mathlib [@mathlib2026] 中，一个`RootPairing`在两个模上具有根与余根，定义在任意交换环上。条件`RootPairing.IsRootSystem`、`RootPairing.IsCrystallographic` 和`RootPairing.IsReduced` 分别对应于（R1）中根与余根的生成部分、（R4）和（R2）。李代数的根是一个`LieAlgebra.IsKilling.rootSystem`，而@thm:rsys-simple-irreducible 是`LieAlgebra.IsKilling.isSimple_iff_isIrreducible`。基是`RootPairing.Base`，且`RootPairing.nonempty_base` 说明基是存在的。基与室的对应关系，以及@thm:rsys-rank-two 形式的秩为$2$ 的列表，尚未包含在 Mathlib 中。

## 其他书籍

[@humphreys1972, Chapter III] 有相同的公理，并在一章中论述了我们第7、8和9章的内容。[@erdmannwildon2006, Chapter 11] 慢慢地讲述相同的内容，并配有平面的图示。[@serre1966] 篇幅简短，从反射开始，且不引入内积。
