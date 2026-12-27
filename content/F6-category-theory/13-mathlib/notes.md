---
title: 补充阅读
---

## 历史

2020年的Mathlib论文介绍了Lean 3中的这个库@mathlib2020。2019年12月，其文件夹`category_theory`有$6299$行代码和$1560$个声明，涵盖极限与余极限、单子伴随和单式范畴。论文解释了@sec:ctml-bundled中的选择：以半捆绑形式`group X`定义结构类，并把态射与其证明捆绑在一起。论文还提到了@sec:ctml-automation的自动化。范畴论库中许多结构的公理带有自动参数`obviously`，它会运行策略`tidy`，这样就可以省略函子性和自然性的证明。属性`reassoc`为`simp`生成`_assoc`引理。

Mathlib 随后被移植到 Lean 4，该书附带了 Lean 4 库的一个版本 [@mathlib2026]。其中，公理的默认证明是 `cat_disch`，它运行 `aesop_cat`，这是一个战术 `aesop` 的规则集。`Type u` 及捆绑范畴的态射是围绕函数和同态的结构，例如 `TypeCat.Hom` 和 `GrpCat.Hom`。一个 `TypeCat.Hom` 包含一个 `TypeCat.Fun`，这是一个单字段结构，用于保存函数。

## 它去了哪里

F7 类型理论阐述了 Lean 检查的规则，其中包括@sec:ctml-categories的宇宙。F24 大规模形式化处理了像 Mathlib 这样的大型库的管理。`Math3/F6`的 Lean 文件将书籍的每一章与该章的名称关联起来。要继续阅读 Mathlib，可从@fig:ctml-map文件开始，并跟随其导入内容。

## Mathlib（玛斯利布）

每节都列出自己的定义。这些定义的对应关系如下：`CategoryTheory.Category`对应@def:ctml-category；`CategoryTheory.Bundled`、`CategoryTheory.ConcreteCategory`和`GrpCat`对应@def:ctml-bundled；`CategoryTheory.Limits.HasLimit`对应@def:ctml-has-limit。结果的对应关系如下：`CategoryTheory.Limits.Types.limitCone`对应@prop:ctml-types-limits，`GrpCat.adj`对应@thm:ctml-free-group-adjunction，以及`CategoryTheory.yonedaEquiv`对应@thm:ctml-yoneda。该项目将`Monotone.functor`与@prop:ctml-functor-monotone关联，将`GaloisConnection.adjunction`与@thm:ctml-galois-adjunction关联。

## 其他书籍

Mathlib 论文 [@mathlib2020] 由同一位作者撰写，介绍了该库的设计，包括它的类型类和命名约定。由本书固定版本的源码生成的 Mathlib 文档 [@mathlib2026]，列出了本章的每个名称及其陈述和所在文件。
