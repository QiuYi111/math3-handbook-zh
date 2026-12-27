---
title: 补充阅读
---

## 历史

Cartan 与 Eilenberg 在那本为该学科命名的书中，用分解为模的加法函子定义了导出函子[@cartaneilenberg1956]。借助这一定义，他们统一了群、结合代数和李代数的同调理论。第5至第7章遵循他们的方法。

Leray 在第二次世界大战期间作为战俘研究拓扑学，由此发展出层及其上同调，并于1946年发表[@leray1946]。他的定义没有使用单射分解。Grothendieck 发现，空间上的阿贝尔群层构成一个有足够多单射对象的阿贝尔范畴。因此他可以把层上同调定义为导出函子[@grothendieck1957]。δ 函子和万有 δ 函子也源于这篇论文。Godement 的书使松弛层成为标准工具[@godement1958]。该领域更详细的历史见[@weibel1999]。

Milnor 把塔的极限的导出函子定义为$\Delta$的余核，这一构造来自 Steenrod[@milnor1962]。他把它用于递增并的 CW 复形的上同调，在那里出现与@thm:drvf-milnor中相同的正合序列。他提到关于该函子的两项早期研究：Yeh 1959年的学位论文和 Roos 的工作[@roos1961]。条件@def:drvf-mittag-leffler以 Mittag-Leffler 命名，因为他在给定极点函数方面的定理[@mittagleffler1884]。其证明在每个圆盘上用一个函数修正选择，使其在前一个圆盘上接近$0$，而这些修正收敛。

## 它去了哪里

第5章取$F = \operatorname{Hom}(M, -)$和$F = M \otimes -$，其群是 Ext 和 Tor。第6章取任意群的不变量。群$T^1$是@eq:drvf-t1的第一上同调群，对应$C_2$。第10章求复合函子的导出函子，并包含由多个集合构成的覆盖的上同调。在第13章中，复形$F(I)$本身就是导出函子的值，先不取上同调。计划中的关于概形上同调的一卷将使用@sec:drvf-sheaf的层上同调。

Mathlib [@mathlib2026] 为@def:drvf-right提供了`CategoryTheory.Functor.rightDerived`。它用 Ext 群定义层上同调，见`CategoryTheory.Sheaf.H`。松弛层的类是`TopCat.Sheaf.IsFlasque`，@lem:drvf-flasque-sequence的第1部分是`TopCat.Sheaf.IsFlasque.epi_of_shortExact`。

## 其他书籍

@weibel1994第2章讨论导出函子和 δ 函子，其中第3.5节讨论导出极限。@gelfandmanin2003第III章通过导出范畴引入导出函子。@godement1958仍是了解松弛层和软层的好资料。
