---
title: 本章小结
---

- 在 Mathlib 中，范畴是 `Category.{v} C` 对 `C : Type u` 的实例，其态射为 `X ⟶ Y : Type v`（@def:ctml-category）。它具有恒等态射 `𝟙 X` 和复合态射 `f ≫ g`，箭头顺序书写。小范畴具有 `v = u`，而大范畴，例如 `Type u`，其对象属于上一个宇宙层级。
- 序关系是一个薄范畴，由`homOfLE`和`leOfHom`（@prop:ctml-preorder-thin）决定。一个幺半群给出`SingleObj M`，其对偶范畴是`Cᵒᵖ`，具有`op`和`unop`。
- 群、环、模和空间构成诸如`GrpCat`、`RingCat`、`ModuleCat R`和`TopCat`这样的捆绑范畴，其对象包含一种类型及其实例，其态射包裹一个同态（@def:ctml-bundled）。类别`ConcreteCategory`给出`f.hom`，函子`forget`也相应地给出。
- 函子与自然变换是结构。策略`cat_disch`默认证明它们的公理，所用的`simp`引理有`Category.assoc`、`Functor.map_comp`，以及由`@[reassoc]`生成的`_assoc`引理。
- 极限锥带有数据`IsLimit`，而`HasLimit F`是一个命题，由此选取`limit F`（@def:ctml-has-limit）。类型的极限就是截面的类型，依据`Types.limitCone`（@prop:ctml-types-limits）。
- 伴随结构包含单位、余单位以及三角恒等式。自由群伴随是 `GrpCat.adj`（@thm:ctml-free-group-adjunction），Yoneda 引理是 `yonedaEquiv`（@thm:ctml-yoneda），一般的伴随函子定理还要求 `D`为局部小。
- 在书签处，文件夹`Mathlib/CategoryTheory`中有$1140$个文件。第8章到第12章的名称分别在`Monad`、`Preadditive`、`Abelian`、`Monoidal`、`Functor/KanExtension`、`Sites`和`Mathlib/Topology/Sheaves`中。
- 单调映射由`Monotone.functor`（@prop:ctml-functor-monotone）得到函子，伽罗瓦连接由`GaloisConnection.adjunction`（@thm:ctml-galois-adjunction）得到伴随。它的三角恒等式由`Subsingleton.elim`成立。

## 符号

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $f \gg g$ | 一个范畴中两个态射的复合，按箭头顺序先左后右 | @sec:ctml-categories |
