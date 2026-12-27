---
title: 基数作为类型的商
---

在第6章中，集合的基数是初始序数（@def:crd-cardinal）。Mathlib采取另一条路径，接近康托尔本人的想法：基数是等势的类型所共有的东西。它把类型分组为类，一个类型的类就是它的基数。@fig:stl-cardinal-quotient展示了其中三个类。

::: figure fig:stl-cardinal-quotient {fig=f3-stl-cardinal-quotient width=0.9}
按等价关系分组的类型。同一椭圆内的类型之间有虚线表示的等价关系，因此它们具有相同的基数。这里的椭圆代表$2$、$\aleph_0$和$2^{\aleph_0}$的类。
:::

## 宇宙

类型本身也是项，因此它们也有类型。Lean 为此有一系列层次。

::: definition def:stl-universe-level (宇宙层级)
Lean对每个**宇宙层级**`u`都有一个宇宙`Type u`，层级包括$0, 1, 2, \dots$和代表层级的变量。每个宇宙都是下一个宇宙中的类型：`Type u : Type (u + 1)`。对`Type u`中所有类型进行量化的类型位于`Type (u + 1)`中。
:::

宇宙`Type 0`，也写作`Type`，包含日常数学中的类型，如`ℕ`、`ℝ`和`Set ℕ`。`Type u`不是自身的成员，这条规则相当于ZFC中“所有集合构成的类不是集合”这一规则。@fig:stl-universes展示了前三个宇宙。

::: figure fig:stl-universes {fig=f3-stl-universes width=0.85}
宇宙 `Type 0`、`Type 1` 和 `Type 2`。彩色的类型 `Ordinal.{0}`、`Cardinal.{0}` 和 `ZFSet.{0}`，由 `Type 0` 中的所有类型构建而成，因此它们存在于 `Type 1`。
:::

```lean
universe u v
open Cardinal

example : Type (u + 1) := Type u
example : Type (u + 1) := Cardinal.{u}
example (α : Type u) : Cardinal.{u} := #α
```

## 类型的基数

一个类型 `α` 的基数是 `Cardinal.mk α`，记作 `#α`。

::: proposition prop:stl-cardinal-quotient (基数作为商集)
对于`Type u`中的类型`α`和`β`，“存在等价`α ≃ β`”是一个等价关系，`Cardinal.{u}`是`Type u`关于它的商。因此，$\#\alpha = \#\beta$当且仅当存在从`α`到`β`的双射。类型`Cardinal.{u}`位于`Type (u + 1)`中。
:::

::: proof
等价`α ≃ β`是一个连同其逆映射一起给出的双射。恒等映射是等价，等价的逆仍是等价，两个等价可以复合。因此，该关系是自反的、对称的和传递的。Mathlib把`Cardinal.{u}`定义为`Type u`关于此关系的商，把`#α`定义为`α`的类。两个类相等当且仅当它们的类型相关，这正是要证明的命题。商由`Type u`的所有类型构成，因此位于`Type (u + 1)`中。
:::

::: lean prop:stl-cardinal-quotient
:::

```lean
example (α β : Type) (e : α ≃ β) : #α = #β := mk_congr e
example (α β : Type) : #α = #β ↔ Nonempty (α ≃ β) := Cardinal.eq
example (n : ℕ) : #(Fin n) = n := mk_fin n
example : #ℕ = ℵ₀ := mk_nat
```

第二个例子是@prop:stl-cardinal-quotient。命题`Nonempty (α ≃ β)`说存在一个等价，但未具体指出哪一个。类型`Fin n`有$n$个成员$0, \dots, n - 1$，所以它的基数是自然数$n$，看作基数。

## 提升

一个`Cardinal.{0}`型基数和一个`Cardinal.{1}`型基数属于不同种类，因此Lean无法直接比较它们。映射`Cardinal.lift`将一个基数提升到更高层次的宇宙中。它把`#α`映射为`ULift α`型基数，即`α`在更高宇宙中的一个副本。

```lean
example (α : Type u) : Cardinal.lift.{v} #α = #(ULift.{v} α) := (mk_uLift α).symm
example (α : Type u) (β : Type v) :
    Cardinal.lift.{v} #α = Cardinal.lift.{u} #β ↔ Nonempty (α ≃ β) := lift_mk_eq'
example : Cardinal.lift.{1} ℵ₀ = ℵ₀ := lift_aleph0
```

第二个例子比较了两个宇宙中的类型：将基数提升到同一个宇宙中。第三个说法是$\aleph_0$在每个宇宙中都相同。

## 基数比较

```lean
example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h :=
  Function.Embedding.schroeder_bernstein hf hg
example (α β : Type) : Nonempty (α ↪ β) ∨ Nonempty (β ↪ α) := Function.Embedding.total α β
example (a b : Cardinal) : a ≤ b ∨ b ≤ a := le_total a b
```

Mathlib 依照 $\#\alpha \le \#\beta$ 对基数进行排序，当存在从 `α` 到 `β` 的单射时成立。第一个例子是施罗德-伯诺斯坦定理，因此该序关系是反对称的。第二个例子是集合的可比性，这需要选择公理（@thm:cho-equivalence）。有了选择公理，基数的序关系是全序的，正如第三个例子所述。

::: check chk:stl-cardinal
1. `Cardinal.{2}`位于哪个宇宙？
2. 为什么 Lean 不能直接按现在的形式陈述`#ℕ = #(ULift.{1} ℕ)`？
3. 本节中哪个定理使用了选择公理？
:::
