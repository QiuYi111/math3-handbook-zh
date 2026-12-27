---
title: 杨表与Specht模
---

第8章说明了：对$n$的每个划分$\lambda$，都有一个$S_n$的不可约特征标$\chi^\lambda$，它是$\xi^\lambda$和$\varepsilon\xi^{\lambda'}$的公共成分。但第8章没有给出具有这个特征标的表示。我们能否写出$\chi^\lambda$的一个模，并给出基和显式矩阵？第8章还发现，次数$\chi^\lambda(1)$似乎就是可把$\lambda$的杨图用$1, \dots, n$填充到各行和各列都递增的填法数$f^\lambda$。@fig:ytab-opening给出了$(3, 2)$的5种这样的填法，并且$\chi^{(3, 2)}(1) = 5$。

::: figure fig:ytab-opening {fig=a8-ytab-opening width=0.95}
形状为$(3, 2)$的5个标准杨表。在每个杨表中，数沿各行向右、沿各列向下递增。本章为$\chi^{(3, 2)}$构造一个模，这5个杨表各对应一个基向量。
:::

答案是Specht模$S^\lambda$。它位于第8章的置换模$M^\lambda$中，由带符号的表形和的线性张成，每种杨图的填法对应其中一项。James的子模定理表明：$S^\lambda$不可约，其特征标为$\chi^\lambda$。行、列都递增的填法构成$S^\lambda$的基，因此$\chi^\lambda(1) = f^\lambda$。由此得到三条规则：限制到$S_{n-1}$的分支规则；求$\xi^\mu$的成分的杨规则；计算$\chi^\lambda$的值的Murnaghan–Nakayama规则。钩长公式把$f^\lambda$计算为乘积的商。一个Go包可列出这些表、计算特征标，并写出$S^\lambda$的矩阵。

## 目标

学完本章后，你可以：

- 运用杨表、标准表及其行群和列群；
- 用多表形构造Specht模$S^\lambda$，并证明它不可约、特征标为$\chi^\lambda$；
- 用Garnir关系把多表形化为标准形，并用标准多表形做基表示；
- 用分支规则把$\chi^\lambda$限制到$S_{n-1}$，并用Kostka数和杨规则分解$\xi^\mu$；
- 用钩长公式计算$f^\lambda$，用穆尔纳汉-纳卡亚马规则计算特征标。

## 预备知识

第八章需要了解表格（tabloids）以及模 $M^\lambda$（@def:symr-tabloid，@def:symr-permutation-module）和支配序（@def:symr-dominance）。还需要行与列引理（@lem:symr-row-column）、特征标 $\chi^\lambda$（@thm:symr-irreducibles）、$\xi^\lambda$的三角形式（@prop:symr-triangular）以及杨格（Young's lattice）（@sec:symr-lattice）。第二章需要掌握马斯克定理（@thm:msk-maschke）和正交补（@cor:msk-unitary-complement），第五章需要掌握弗罗贝尼乌斯互反律（@thm:indr-frobenius-reciprocity）。
