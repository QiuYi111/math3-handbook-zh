---
title: σ-代数与测度
---

取八个点分成三个单元格，如@fig:salg-opening所示，假设我们只能看到某一点所在的单元格。此时我们可以确定的集合是八个单元格的并集，这些集合对补集和并操作封闭。测度需要这样的集合族，其中并操作替换为可数并。第一章表明，若长度要满足可数可加性和平移不变性，则该集合族不能是$\mathbb{R}$的所有子集。

::: figure fig:salg-opening {fig=n6-salg-opening width=0.95}
左：集合$X = \{1, \dots, 8\}$分成的三个单元格$A = \{1, 2, 3\}$、$B = \{4, 5\}$和$C = \{6, 7, 8\}$。右：单元格的$8$个并，每个并都连向一个多含一个单元格的并。
:::

本章建立后续各章使用的语言。σ-代数是对补集和可数并封闭的集合族（@sec:salg-algebras）。包含所有开集的最小σ-代数是博雷尔集（@sec:salg-generated）。测度是σ-代数上可数可加的“大小”，可数可加性给出取极限所需的连续性（@sec:salg-measures）。零测集引出完备测度的概念及其完备化（@sec:salg-complete）。@sec:salg-pi-lambda的π-λ定理进而证明，测度由它在一小族集合上的值确定，例如区间$(a, b]$（@sec:salg-uniqueness）。

## 目标

学完本章后，你可以：

- 判断一个集合族是代数、σ-代数、π-系统还是Dynkin系统，并由有限集合族通过原子列出它生成的σ-代数；
- 举出几个生成$\mathbb{R}$和$\mathbb{R}^n$的博雷尔集的集合族，并把$\mathbb{R}^n$中的开集写成可数个二进方块的并；
- 验证σ-代数上的函数是否为测度，并会处理计数测度、狄拉克测度和点质量的和；
- 使用单调性、可数次可加性以及下连续性和上连续性，并在测度为无穷时给出反例；
- 构造测度的完备化；
- 证明π-λ定理，并用它证明两个测度相等。

## 先决条件

F1 中需要幂集（@def:power-set）、可数集（@def:countable、@prop:card-countable-union、@thm:rationals-countable）和康托尔定理（@thm:cantor-power-set）。G1 中需要拓扑空间（@def:tsp-topology）。N3 中需要把$\mathbb{R}$的开集写成区间的并（@exr:mtop-open-sets-of-r）、$G_\delta$集和$F_\sigma$集（@def:baire-g-delta、@def:baire-f-sigma、@prop:baire-rationals），以及零测集（@def:leb-measure-zero、@def:leb-almost-everywhere）。第 1 章中需要长度的要求清单和维塔利集。
