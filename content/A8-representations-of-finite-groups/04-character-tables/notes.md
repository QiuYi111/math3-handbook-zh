---
title: 补充阅读
---

## 历史

弗罗贝尼乌斯在1896年的论文中首次写出了字符表@frobenius1896b。他从类常数$a_{ijk}$出发得到各字符，如@thm:ctab-class-constants倒着读那样，并给出了四面体、八面体和二十面体的旋转群的表格。实际上，他解出了方程$\omega(z_i)\omega(z_j) = \sum_k a_{ijk}\omega(z_k)$，这就是@sec:ctab-dixon的方法。本在自己的著作第二版中把这种方法确立为标准工具@burnside1911，给出了@sec:ctab-dixon的类矩阵，还附上了许多小群的表格。迪克森于1967年把它发展成一个程序@dixon1967。他采用模素数运算，以避免舍入误差，并按照@alg:ctab-dixon所述的那样，从模$p$的值中恢复出复数值。施耐德后来通过选择更合适的类矩阵使这种方法更快。计算机代数系统至今仍在使用本和迪克森的方法。

更大群的表格需要更多理论，其中大部分内容在第5章至第7章。1985年，康威、柯蒂斯、诺顿、帕克和威尔逊出版的《有限群图谱》给出了散在单群和其他许多单群的表格。由于行数据不能确定幂映射，该书在每个表格旁都列出了@sec:ctab-limits的幂映射。

## 本章内容的位置

第5章通过从子群诱导来构造新特征标，由此得到较大群特征标表的大部分行。第7章证明$\chi(1)$整除$|G|$，这正是@alg:ctab-check所检验的事实，并用@sec:ctab-class-algebra的类常数证明关于阶为$p^aq^b$的群的Burnside定理。第8章求出$S_n$的特征标表，其各列是循环类型。@sec:ctab-kernels的核在A15的有限群论中再次出现，例如在关于核的Frobenius定理中。本书范围内，该表可直接读出A3的事实：类方程（A3，@thm:act-class-equation）、$A_5$的单性（A3，@thm:alt-a5-simple）、阿贝尔群$G/G'$（A3，@thm:fab-structure）以及可解性（A3，@prop:solv-composition）。

在 Mathlib [@mathlib2026] 中，共轭类是 `ConjClasses G`，@prop:ctab-commuting-pairs 是 `card_comm_eq_card_conjClasses_mul_card`，用于 @exr:ctab-lean-commuting。类方程，其各项在 @sec:ctab-columns 的列中给出，是 `Group.nat_card_center_add_sum_card_noncenter_eq_card`。群 $A_5$ 是 `alternatingGroup (Fin 5)`，其单正是 `alternatingGroup.isSimpleGroup_five`。@thm:ctab-a5 的表格不在 Mathlib 中，@thm:ctab-column-orthogonality、@thm:ctab-normal-subgroups 和 @thm:ctab-class-constants 也不在其中。

## 其他书籍

@serre1977章给出了循环群和二面体群$A_4$和$S_4$，以及立方体群的简明表。@fultonharris1991第2和第3讲给出了$S_4$、$A_4$、$S_5$和$A_5$的表，配有大量图表，并包含对称平方和外平方。@jamesliebeck2001第16至18章及第25至27章提供了最详尽的表格，其中包括阶为$pq$的群、某些$p$-群以及阶为$168$的单群的表格。其第17章介绍了正规子群及其在表中的提升。@isaacs1976第2和第3章证明了@sec:ctab-kernels和@sec:ctab-class-algebra对任意有限群的结果，涉及第7章的类常数与整性。
