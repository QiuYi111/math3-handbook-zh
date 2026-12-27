---
title: 补充阅读
---

## 历史

索菲斯·李从19世纪70年代起研究连续变换群。他发现，这些群的无穷小变换在括号运算下封闭。他与弗里德里希·恩格尔合著了三卷理论著作，第一卷于1888年出版[@lie1888]。威廉·基林把无穷小变换的代数本身作为研究对象，而不考虑变换群。他在1888年至1890年间发表的四篇论文中研究了这些代数的结构，并找出了$\mathbb{C}$上的单代数[@killing1888]。“李代数”一词出现于20世纪30年代；在那之前，这些对象被称为无穷小群。霍金斯追溯了从李和基林到嘉当和韦伊的这一学科的发展历程[@hawkins2000]，斯蒂尔威尔则从矩阵群出发构建了这一理论[@stillwell2008]。

## 内容安排

第二章给出 $\mathfrak{sl}_2$ 在 $\mathbb{C}$ 上的所有有限维模。第三章研究可解和幂零代数，例如 $\mathfrak{b}_n$、$\mathfrak{n}_n$ 和海森堡代数。第四章介绍基灵型，证明半单代数的每个导子都是内导子，并区分实代数 $\mathfrak{so}_3$ 和 $\mathfrak{sl}_2(\mathbb{R})$。第十章构建万有包络代数，其左模就是第1.7节的李模。

在 Mathlib [@mathlib2026] 中，李代数是交换环上带 `LieRing` 结构的 `LieAlgebra`，Jacobi 恒等式是 `lie_jacobi`。结合环的括号是 `Ring.lie_def`，由此得到 @prop:lalg-associative。叉积是 `crossProduct`，并有 `jacobi_cross`、`leibniz_cross`、`cross_anticomm` 以及实例 `Cross.lieRing`。经典代数是 `LieAlgebra.SpecialLinear.sl`、`LieAlgebra.Orthogonal.so` 和 `LieAlgebra.Symplectic.sp`。其他名称有 `LieSubalgebra`、`LieIdeal`、`LieHom`、`LieAlgebra.center`、`LieDerivation`（对应 `LieDerivation.ad`），以及 `LieModule`、`LieModule.IsIrreducible`、`LieAlgebra.IsSimple` 和 `IsLieAbelian`。@thm:lalg-sl2-simple、@prop:lalg-dim-two 和 @prop:lalg-so4 以这种形式没有收入 Mathlib，海森堡代数和结构常数也没有。

## 其他书籍

[@humphreys1972，第1章] 用十四页讲完本章。[@erdmannwildon2006，第3章] 对 $\mathbb{C}$ 上至多 $3$ 维的李代数进行分类，这正是 @exr:lalg-dim-three 的主题。[@fultonharris1991] 从群出发，[@hall2015，第3章] 用指数映射定义矩阵李群的李代数，如第1.8节所述。
