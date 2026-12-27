---
title: 补充阅读
---

## 历史

基灵在一系列论文中发现了根，这些论文始于1888年[@killing1888]。对于李代数中的元素$x$，他研究了特征方程$\det(t - \operatorname{ad} x) = 0$，其根是$x$的函数。“根”这个名字就由此而来。他取一个$x$，使$0$的重数最小。根弦和第6.7节中的整数在第二篇论文[@killing1888b]中，代数$G_2$也在那里。他的好几个证明都有漏洞。卡坦在1894年的学位论文[@cartan1894]中给出了完整的证明，子代数$H$现在就以他的名字命名。霍金斯在[@hawkins2000]中讲述了这段历史。共轭定理（@thm:rtsp-conjugacy）是谢瓦莱的成果。

## 后续内容

第七章把@thm:rtsp-euclidean的性质作为根系的定义，不借助李代数来研究这样的向量集合。第八章研究这些反射生成的群。第九章对根系分类，并从根系回到代数。第十章把一个代数中所有括号的信息汇集成一条，第十一章和第十二章研究所有模的权重。

在 Mathlib [@mathlib2026] 中，Cartan 子代数是 `LieSubalgebra.IsCartanSubalgebra`，根空间是 `LieAlgebra.rootSpace`。对于具有非退化 Killing 形式的代数，@thm:rtsp-dim-one 等于 `LieAlgebra.IsKilling.finrank_rootSpace_eq_one`，而 `LieAlgebra.IsKilling.rootSystem` 给出了根作为根系。共轭定理目前尚未包含在 Mathlib 中。

## 其他书籍

[@humphreys1972, 第8节]沿同样的路线，从极大环面子代数走到欧几里得空间，其第15、16节一般地讨论卡坦子代数。[@erdmannwildon2006, 第10章]讲得比较慢，例子很多。[@fultonharris1991, 第III部分]各用独立的讲座计算经典系列中每一个的根和模。
