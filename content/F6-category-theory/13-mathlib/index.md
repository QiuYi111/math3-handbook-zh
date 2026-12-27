---
title: 数学库中的范畴论
---

Mathlib是证明助手Lean的数学库，其中有一个庞大的范畴论库。它定义了范畴、函子、自然变换、极限、伴随、单子、阿贝尔范畴、单式范畴、Kan扩张和层。本书每一章的定义都在其中，@fig:ctml-map列出了它们的位置。这些定义在实质上与本书一致，只是形式不同。Lean按箭头的顺序写复合，会追踪宇宙层级，并把群和它的运算打包成范畴中的一个对象。

::: figure fig:ctml-map {fig=f6-ctml-map width=0.95}
本书每一章对应Mathlib中存放其主要定义的文件和文件夹。路径相对于Mathlib/CategoryTheory文件夹，第12章除外，它的空间上的层位于Mathlib/Topology/Sheaves。以斜杠结尾的路径是文件夹。第5章和第8至12章各占一两个文件夹，其余各章各占一两个文件。
:::

本章解读这个库。它展示Mathlib如何表述第1至12章的定义，以及如何用自动化证明公理。它还说明如何在库中查找名称。最后一节构建一个小项目：有限偏序集的范畴、单调映射作为函子，以及伽罗瓦连接作为伴随。

本章用到的每个Mathlib名称都已对照本书锁定的Mathlib版本核查过，该版本为Mathlib v4.36.0，提交为`fc4f59e5`[@mathlib2026]。Mathlib中的名称会随版本变化，较新的版本可能重命名其中一些。

## 目标

学完本章后，你能够：

- 读懂类`Category`及其宇宙层级，以及记号`⟶`、`≫`和`𝟙`；
- 在Lean中使用类型宇宙的范畴、预序的范畴、幺半群的范畴和反范畴；
- 使用`GrpCat`、`RingCat`和`TopCat`等捆绑范畴及其态射；
- 定义函子和自然变换，并让自动化证明它们的公理；
- 区分数据`IsLimit`和命题`HasLimit`，并使用`limit.lift`和`limit.hom_ext`；
- 在Lean中陈述伴随、自由群伴随和Yoneda引理；
- 用`#check`和`exact?`在库中查找名称；
- 把有限偏序集之间的伽罗瓦连接变成伴随，并验证它的三角恒等式。

## 先决条件

本章使用宇宙层级和F3中的类型`Type u`（@def:stl-universe-level），并按F1中的Lean读法来读。它使用范畴和反范畴（@def:cat-category，@def:cat-opposite），以及函子和自然变换（@def:fnt-functor，@def:fnt-natural）。它还使用Yoneda引理（@thm:yon-lemma）和极限（@def:lim-limit）。第6章和第7章中，它使用伴随和伽罗瓦连接（@def:adj-adjunction，@def:adj-galois），以及一般伴随函子定理（@thm:aft-general）。
