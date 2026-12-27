---
title: 补充阅读
---

## 历史

理查德·布劳尔从20世纪30年代起建立模表示论 [@curtis1999]。他与塞西尔·内斯比特合写了论文《关于群的模特征》[@brauernesbitt1941]，这篇论文研究了本章的特征。柯蒂斯讲述了弗罗贝尼乌斯、伯恩赛德、舒尔和布劳尔的模理论的故事 [@curtis1999]。

## 后续内容

A15 有限群论涉及块、缺陷群以及布劳尔的主要定理。

在 Mathlib [@mathlib2026] 中，马施克定理是`MonoidAlgebra.Submodule.exists_isCompl`，其假设为`NeZero (Nat.card G : k)`，而这正是这里不成立的条件。恒等式$(x + y)^p = x^p + y^p$是`add_pow_char`，并且$\mathbb{Z}/p$中的$p = 0$是`ZMod.natCast_self`。@prop:modr-cyclic-p、@thm:modr-number-simples、@thm:modr-cdc和@thm:modr-defect-zero尚未收入 Mathlib。

## 其他书籍

[@serre1977，第三部分]证明了@thm:modr-brauer-nesbitt、@thm:modr-cdc以及格的存在性，用到完备离散赋值环。[@webb2016]处理射影模、布劳尔特征、矩阵$D$和$C$以及块，并给出许多小例子。[@alperin1986】从根基出发，讲到顶点、源、格林对应和亏群。
