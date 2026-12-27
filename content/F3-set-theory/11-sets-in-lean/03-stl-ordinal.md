---
title: 序数是良序的商
---

Mathlib 以构建基数的方式构建序数，也如同第三章定义序型（@def:wo-order-type）那样。序数是同构良序所共有的特性。

## 良序的类型

一个类型`α`上的良序是具有实例`IsWellOrder α r`的关系`r`。它的序数是`Ordinal.type r`。

::: proposition prop:stl-ordinal-quotient (序数作为商集)
在`α`上的良序`r`与在`β`上的良序`s`，其中`α`和`β`属于`Type u`，它们的序数相同，当且仅当存在序同构`r ≃r s`。类型`Ordinal.{u}`是`Type u`中所有良序关于序同构的商，它位于`Type (u + 1)`中。
:::

::: proof
良序的同构是自反的、对称的、传递的，和类型等价一样。Mathlib 将`Ordinal.{u}`定义为这个关系的商，并将`type r`定义为`r`的类。两个类相等，当且仅当对应的良序同构。该商由`Type u`中的所有类型构成，因此它位于`Type (u + 1)`中。
:::

::: lean prop:stl-ordinal-quotient
:::

```lean
open Ordinal

example {α : Type} (r : α → α → Prop) [IsWellOrder α r] : Ordinal.{0} := type r
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    type r = type s ↔ Nonempty (r ≃r s) := type_eq
example : type ((· < ·) : ℕ → ℕ → Prop) = ω := type_nat_lt
```

第二个例子是@prop:stl-ordinal-quotient。第三个说明通常对$\mathbb{N}$的顺序具有类型$\omega$。

## 初始段

在第三章中，每个序数是较小序数的集合，良序中的元素$a$给出$a$之下的段的序型。Mathlib 称这个序数为`typein r a`。映射`enum r`方向相反：它将小于`type r`的序数映射到该位置上的元素。

```lean
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (a : α) :
    typein r a < type r := typein_lt_type r a
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (a b : α) :
    typein r a < typein r b ↔ r a b := typein_lt_typein r
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (o : Ordinal) (h : o < type r) :
    typein r (enum r ⟨o, h⟩) = o := typein_enum r h
```

第一个例子说明，一个恰当的初始段具有更小的类型，如@prop:wo-no-segment-iso所示。第二个例子说明`typein r`是序`r`嵌入到序数中的映射，第三个例子说明`enum r`是它的逆映射。

## 布拉利-福尔蒂悖论

在 ZFC 中，序数不构成集合（@thm:wo-burali-forti）。在 Lean 中，`Type 0`的序数构成一个类型`Ordinal.{0}`，但它位于`Type 1`中。悖论变成了关于宇宙的陈述。如果类型与`Type u`中的某个类型等价，就称该类型为`Small.{u}`。

::: proposition prop:stl-not-small (Lean 中的布拉利-福尔蒂悖论)
类型`Ordinal.{u}`不等价于类型`Type u`中的任何类型。
:::

::: proof
假设 `e : Ordinal.{u} ≃ α`，其中 `α` 在 `Type u` 中。将序数的顺序移到 `α` 沿着 `e`。这在 `α` 上形成一个良序，因而得到一个序数 $o$ 属于 `Ordinal.{u}`，即所有 `Ordinal.{u}` 的序数的类型。小于 $o$ 的序数构成该顺序的一个真初始段，其类型是 $o$ 本身，如同 @thm:wo-burali-forti 的证明所示。因此，该顺序与自身的一个真初始段同构，而这@prop:wo-no-segment-iso 所禁止。
:::

::: lean prop:stl-not-small
:::

```lean
example : Type 1 := Ordinal.{0}
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
example : Ordinal.univ.{0, 1} = type ((· < ·) : Ordinal.{0} → Ordinal.{0} → Prop) :=
  type_lt_ordinal.symm
example (c : Cardinal.{0}) : Cardinal.lift.{1} c < Cardinal.univ.{0, 1} := Cardinal.lift_lt_univ c
```

第二个例子是$u = 0$时的@prop:stl-not-small。最后两个例子考察`Type 1`中所有`Ordinal.{0}`上的序。它的序型是`Ordinal.{1}`中的一个序数，称为`Ordinal.univ.{0, 1}`。同样，`Cardinal.{1}`的基数`Cardinal.univ.{0, 1}`就是`Cardinal.{0}`的基数，并且`Cardinal.{0}`的每个基数提升到`Cardinal.{1}`后都小于它。第三章的证明找到了一个矛盾；Lean 则找到了一个更大的宇宙。

::: check chk:stl-ordinal
1. `type ((· < ·) : Fin 5 → Fin 5 → Prop)`是什么？
2. `Small.{0} α`对类型`α`说了什么？
3. `Ordinal.univ.{0, 1}`位于哪个宇宙，`Ordinal.{0}`又位于哪个宇宙？
:::
