---
title: 补充阅读
---

## 历史

狄利克雷于1842年4月向柏林科学院宣读了他的论文[@dirichlet1842]。他用抽屉原理处理一个线性型，然后说同样的论证也适用于线性型组。

克罗内克1884年的论文研究了带目标的线性型组，并描述了这些数之间可能的关系@kronecker1884。闵可夫斯基的著作包含凸体的两个定理@minkowski1896。辛钦于1926年发现了传递不等式@khinchin1926b，雅尼克用两篇论文证明了这些不等式是精确的@jarnik1936。马勒证明了凸体与其极体的极小值之间的不等式，其中含常数$(n!)^2$，并由此推出了辛钦定理@mahler1939。

LLL 算法于1982年提出，当时是用于分解多项式的一种方法中的一步[@lenstralenstralovasz1982]。

## 后续内容

第二章详细研究一个数。第九章研究随参数变化的凸体的极小值，并用对偶格。第十一章讨论坏逼近点集有多大。C9 密码学用 LLL 算法攻击弱密钥系统。

Mathlib [@mathlib2026] 中，狄利克雷定理（一个数）记为`Real.exists_int_int_abs_mul_sub_le`，闵可夫斯基第一定理记为`MeasureTheory.exists_ne_zero_mem_lattice_of_measure_mul_two_pow_lt_measure`。

## 其他书籍

Cassels 的小册子[@cassels1957]是该领域的简短入门。他的《数的几何》一书用精确常数证明了第二定理[@cassels1997，第八章]。[@schmidt1980，第2章和第4章]讨论了同时逼近和平行多面体中的整点。[@hardy2008，第XXIII章]证明了克罗内克定理。[@miccianciogoldwasser2002]研究格上的困难问题。
