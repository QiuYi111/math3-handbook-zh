---
title: Lean 中的范畴
---

本节讲解 Mathlib 的类`Category`、它的记号及其两个宇宙层级。随后给出 Lean 中的四个范畴：类型范畴、预序范畴、幺半群范畴和对偶范畴。

## 类`Category`

Mathlib 将其范畴论内容置于命名空间 `CategoryTheory`中，本章的每一条 Lean 代码均在 `open CategoryTheory Opposite`之后开始。以下是从文件 `Mathlib/CategoryTheory/Category/Basic.lean`中提取的范畴类，已去除注释。

```lean
class Category (obj : Type u) : Type max u (v + 1) extends CategoryStruct.{v} obj where
  id_comp : ∀ {X Y : obj} (f : X ⟶ Y), 𝟙 X ≫ f = f := by cat_disch
  comp_id : ∀ {X Y : obj} (f : X ⟶ Y), f ≫ 𝟙 Y = f := by cat_disch
  assoc : ∀ {W X Y Z : obj} (f : W ⟶ X) (g : X ⟶ Y) (h : Y ⟶ Z), (f ≫ g) ≫ h = f ≫ g ≫ h := by
    cat_disch
```

结构`CategoryStruct`包含数据：态射、恒等态射和复合。该类添加三条公理。

::: definition def:ctml-category (Mathlib 中的范畴)
设`C : Type u`是一个类型。在 Mathlib 中，`C`上的范畴是类`Category.{v} C`的一个实例。它给出所有对象`X`与`Y`之间的态射类型`X ⟶ Y : Type v`，以及恒等态射`𝟙 X : X ⟶ X`，还给出`f : X ⟶ Y`和`g : Y ⟶ Z`的复合`f ≫ g : X ⟶ Z`。公理`id_comp`、`comp_id`和`assoc`分别表示$f \circ 1_X = f$、$1_Y \circ f = f$和$h \circ (g \circ f) = (h \circ g) \circ f$。
:::

::: lean def:ctml-category
:::

复合式`f ≫ g`是书中的$g \circ f$，按照箭头顺序书写：先$f$，再$g$。这是前言部分的记号$f \gg g$。长箭头`⟶`表示态射，与函数类型箭头`→`不同。复合式`≫`是右结合的，因此`f ≫ g ≫ h`表示`f ≫ (g ≫ h)`。每个公理都有默认证明`by cat_disch`；它是一种@sec:ctml-automation策略，所以当这种策略能证明某条公理时，该实例就可以省略这条公理。@fig:ctml-notation把本书的记号与 Lean 的记号并列对照。

::: figure fig:ctml-notation {fig=f6-ctml-notation width=0.95}
对比本书与 Mathlib 的记号，涵盖第 1 章至第 6 章的$12$个概念。Lean 把$f$与$g$的复合写作`f ≫ g`，顺序与箭头一致。Lean 把函子在对象上和在态射上的取值写作`F.obj X`和`F.map f`。在 Lean 中，自然变换是函子范畴中的态射，所以使用表示态射的长箭头。
:::

## 宇宙层级

一个类型在 Lean 中属于一个宇宙 `Type u`，且 `Type u : Type (u + 1)`（@def:stl-universe-level）。类 `Category.{v} C`有两个宇宙层级：`u`用于对象，`v`用于态射：`C : Type u`和`X ⟶ Y : Type v`。Mathlib 区分两种情况。

- 一个小型范畴中，`v = u`：`SmallCategory C` 对于 `C : Type u` 是 `abbrev` 的缩写（`Category.{u} C`）。
- 大范畴的对象位于上一个宇宙层级：对于`C : Type (u + 1)`，`LargeCategory C`是`Category.{u} C`的缩写。

类型范畴是庞大的。它的对象是类型`X : Type u`，因此类型对象的类型是`Type u`，它存在于`Type (u + 1)`中。从`X`到`Y`的态射是`X`到`Y`的函数，这些函数存在于`Type u`中。在单一宇宙层级下，Mathlib必须将每个函数类型提升至`Type (u + 1)`，且每个函数都携带该提升。两个层级可以避免这种情况，Mathlib的定理对所有`v`和`u`成立。@fig:ctml-universes列举了三种情况：一个小范畴、一个大范畴，以及一个其态射存在于对象之上更高层级的范畴。

::: figure fig:ctml-universes {fig=f6-ctml-universes width=0.95}
三种情形下的对象与态射：`Type u`中的对象，以及`Type v`中的态射。左：预序$\mathbb{N}$对应的范畴，对象和态射都在`Type 0`中，因此$u = v = 0$。中：类型范畴，对象是`X : Type 0`，态射是`X ⟶ Y : Type 0`；对象所在的类型就是`Type 0`本身，它位于`Type 1`中，因此$u = 1$和$v = 0$。右：幺半群`M : Type 1`的单对象范畴，对象位于`Type 0`中，态射位于`Type 1`中，因此$u = 0$和$v = 1$。
:::

## 类型范畴

实例`CategoryTheory.types`使`Type u`成为一个范畴。

```lean
example : Category.{u} (Type u) := inferInstance
example : LargeCategory (Type u) := inferInstance
example (X Y : Type u) (f : X → Y) : X ⟶ Y := ↾f
```

项`inferInstance`会要求 Lean 查找相应实例，这和策略`infer_instance`的作用相同；所以前两行表达的是同一件事。在本书所固定的版本中，类型之间的态射`X ⟶ Y`并不是函数类型`X → Y`本身，而是`TypeCat.Fun`外层包着的结构`TypeCat.Hom`；该结构只有一个字段，用来存放这个函数。记号`↾f`的输入方式是`\upr`，它把函数`f : X → Y`转成态射；而态射`f : X ⟶ Y`仍可作用于`x : X`，得到`f x`。这两种类型之间的双射是`TypeCat.homEquiv : (X ⟶ Y) ≃ (X → Y)`。有了这层包装，`Type u`的行为就与@sec:ctml-bundled中采用捆绑方式定义的范畴类似。

## 预序、幺半群与对偶范畴

预序是任意两个对象之间至多有一个态射的范畴（@ex:cat-preorder-category）。在 Mathlib 中，实例`Preorder.smallCategory`为每个预序`α`赋予一个小型范畴，其中
```lean
Hom U V := ULift (PLift (U ≤ V))
```
命题`U ≤ V`存在于`Prop`中，所以`PLift`将其转化为一个类型，而`ULift`将该类型提升到`α`的宇宙中。函数`homOfLE`和`leOfHom`在`U ≤ V`的证明与`U ⟶ V`的态射之间进行传递。

::: proposition prop:ctml-preorder-thin (预序是细范畴)
设`α`为一个预序。在范畴`Preorder.smallCategory α`中，存在态射`U ⟶ V`当且仅当`U ≤ V`，且任意两个态射`U ⟶ V`相等。
:::

::: proof
函数`homOfLE`将`U ≤ V`的证明映射为一个态射，函数`leOfHom`将一个态射映射为一个证明。一个态射是在两个封装器内部的`U ≤ V`的证明。在Lean中，一个命题的两个证明是相等的，因此两个态射也是相等的，Mathlib将这一点记录为实例`Preorder.subsingleton_hom`。
:::

::: lean prop:ctml-preorder-thin
:::

```lean
example (m n : ℕ) (h : m ≤ n) : m ⟶ n := homOfLE h
example (m n : ℕ) (f : m ⟶ n) : m ≤ n := leOfHom f
example (m n : ℕ) (f g : m ⟶ n) : f = g := Subsingleton.elim f g
```

该命题适用于：带`≤`的自然数、带`⊆`的类型`Set X`中所有集合，以及`Fin n`——即小于$n$的数。项目@sec:ctml-project用到`Fin 4`和`Fin 8`。

幺半群$M$是只有一个对象的范畴$\mathsf{B}M$（@ex:cat-monoid-category）。Mathlib 把它叫作`SingleObj M`：这个范畴的对象是`SingleObj.star M`，态射是$M$中的元素。引理`SingleObj.comp_as_mul`说明`f ≫ g = g * f`；把它按 Lean 的顺序写出，就是书中的规则$g \circ f = gf$。类型`SingleObj M`只有一个元素，因此它的对象位于`Type 0`中，而它的态射位于$M$所在的宇宙中。对于加法幺半群$\mathbb{N}$，Lean 写作`SingleObj (Multiplicative ℕ)`，因为`SingleObj`使用的是乘积`*`。另外两个实例分别是循环群`Multiplicative (ZMod 3)`，以及由映射`X → X`构成的幺半群`Function.End X`。

对偶范畴$\mathcal{C}^{\mathrm{op}}$（@def:cat-opposite）是`Cᵒᵖ`。它的对象可以看作`C`中对象的一份副本：结构`Opposite C`把对象`X`包成`op X`，而`unop`把它拆开。态射`f : X ⟶ Y`给出`f.op : op Y ⟶ op X`。

```lean
example (C : Type u) [Category.{v} C] (X : C) : unop (op X) = X := rfl
example (C : Type u) [Category.{v} C] {X Y : C} (f : X ⟶ Y) : op Y ⟶ op X := f.op
```

证明`rfl`表示两边依定义相等。相反的相反是一个复制的复制：`op (op X)`是`Cᵒᵖᵒᵖ`的对象，而不是`C`的对象。函子`opOp C : C ⥤ Cᵒᵖᵒᵖ`与等价`opOpEquivalence C`关联了两个范畴。

::: check chk:ctml-categories
1. `Category.{2, 3} C`的对象与态射分别位于哪些宇宙？
2. 将$k \circ (h \circ g)$用最少括号的形式写成Lean的表示法。
3. 在预序$\mathbb{N}$对应的范畴中，若`f : (3 : ℕ) ⟶ 5`，那么`leOfHom f`证明什么？
:::
