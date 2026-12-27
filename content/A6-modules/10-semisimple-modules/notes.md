---
title: 补充阅读
---

## 历史

马施克于1899年证明：一个具有复系数的有限线性变换群若保持一个子空间不变，则也保持它的一个补空间不变 [@maschke1899]。他1898年的论文证明了这一结论的一个特例 [@maschke1898]。舒尔于1905年为有限群的特征标建立了新的基础 [@schur1905】。其第一步是@thm:ssm-schur引理，用矩阵表述为：交错两个不可约表示的矩阵要么是$0$，要么可逆。

韦德伯恩于1908年研究了任意域上的有限维代数 [@wedderburn1908]。他证明了不含幂零理想的代数是除代数上矩阵代数的乘积，这正是@prop:ssm-matrix-ring在代数情形下的逆命题。诺特于1929年用模的语言重新表述了该理论 [@noether1929]。表示变成了群代数上的模，完全可约性变成了@thm:ssm-equivalent的半单性。

## 后续内容

第11章证明阿廷-韦德伯恩定理：半单环是有限个除环上的矩阵环的乘积。第12章引入雅各布森根，它衡量环离半单有多远。A8 对任意有限群证明马施克定理，并借助特征标分解$\mathbb{C}$上的表示。然后，@prop:ssm-schur-closed是证明特征标正交性的关键一步。

在 Mathlib [@mathlib2026] 中，`IsSimpleModule`是@def:ssm-simple-module，`IsSemisimpleModule`是以补空间形式给出的@def:ssm-semisimple-module，即@thm:ssm-equivalent的第三部分。`sSup_simples_eq_top_iff_isSemisimpleModule`是与第一部分等价的说法，`isSemisimpleModule_of_isSemisimpleModule_submodule`表明半单子模的和仍是半单的。`LinearMap.bijective_or_eq_zero`和`LinearMap.bijective_of_ne_zero`是@thm:ssm-schur，实例`Module.End.instDivisionRing`使$\operatorname{End}_R(S)$成为除环。`Module.End.IsSemisimple`是半单算子，定义为多项式环上的半单模。`Module.End.IsSemisimple.minpoly_squarefree`和`Module.End.isSemisimple_of_squarefree_aeval_eq_zero`给出了@thm:ssm-operator的两个方向。`isotypicComponent`是@def:ssm-isotypic。`IsSemisimpleRing`是@def:ssm-semisimple-ring，`IsSemisimpleRing.isSemisimpleModule`和`Module.projective_of_isSemisimpleRing`分别给出@thm:ssm-ring-modules的第二部分和第三部分，`MonoidAlgebra.Submodule.exists_isCompl`是马斯克定理。文件`Mathlib/RepresentationTheory/Maschke.lean`还给出了`[NeZero (Nat.card G : k)]`下的实例`IsSemisimpleModule k[G] V`和`IsSemisimpleRing k[G]`。它们给出了@thm:ssm-cyclic-group第一部分的“若”这一半和第二部分。只有第一部分的逆命题以及第三部分在$\mathbb{Q}$上的分解是新的。

## 其他书籍

@lam2001用舒尔引理讨论半单模和半单环，并在第6节中以(6.1)的形式证明马斯克定理。@andersonfuller1992讨论半单模、基座和同型分量。
