---
title: 补充阅读
---

## 历史

I. Z. Ruzsa 和 E. Szemerédi 在1978年的论文 [@ruzsaszemeredi1978] 中证明了关于6个点和3个三元组的定理。这个问题来自 W. G. Brown、P. Erdős 和 V. T. Sós，他们一般地询问函数 $f(n; v, e)$。三角形移除引理包含在这项工作中，后来被单独提出。1986年，P. Erdős、P. Frankl 和 V. Rödl 证明：一个不含 $H$ 的 $n$ 顶点图，当 $r = \chi(H)$ 时，删去 $o(n^2)$ 条边后就不再含 $K_r$ 的副本 [@erdosfranklrodl1986]。D. Conlon 和 J. Fox 的综述把对每个图 $H$ 的首次陈述追溯到1994年 [@conlonfox2013]。Z. Füredi 用该定理找到了直径为2的最大极小图 [@furedi1992]。

K. F. Roth 于1953年证明了他的三项等差数列定理 [@roth1953]。M. Ajtai 和 Szemerédi 于1974年提出角定理，其证明用到了 Szemerédi 定理。J. Solymosi 给出了 @sec:rmvl-corners 的简短证明 [@solymosi2003]。F. A. Behrend 的无等差数列大集合出自1946年的工作 [@behrend1946]。

M. Simonovits 在他1968年起的极值图工作中，用我们所用的最小度方法证明了关于关键边的定理 [@simonovits1968；@simonovits1974]。

## 内容衔接

第11章研究稠密图的序列及其极限。其中有一条计数引理：彼此接近的图，其小子图密度几乎相同。D8《加性组合》继续讨论等差数列：其中有用傅里叶分析对罗特定理的证明、Behrend 集合以及更长等差数列的内容。

## 其他书籍

Y. Zhao 的书 [@zhao2023，第2章] 按同样的顺序讲正则性引理及其应用：三角形、角、图移除、性质检验。R. Diestel [@diestel2017，第7章] 用正则性引理证明了 Erdős–Stone 定理。D. Conlon 和 J. Fox 的综述 [@conlonfox2013] 是了解各种界以及移除引理多种形式的最佳读物。

Mathlib 中有三角形的计数引理和移除引理，分别为 `SimpleGraph.triangle_counting` 和 `SimpleGraph.triangle_removal` [@mathlib2026]。它还有有限阿贝尔群和网格上的角定理，名称为 `corners_theorem` 和 `corners_theorem_nat`，并像我们一样推出罗特定理 `roth_3ap_theorem_nat`。@prop:rmvl-lower 的下界对应于定理 `rothNumberNat_le_ruzsaSzemerediNumberNat`。我们使用的版本没有一般图的移除引理，也没有关键边定理。
