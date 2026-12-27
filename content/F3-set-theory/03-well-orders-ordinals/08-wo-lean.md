---
title: Lean 中的良序与序数
---

本节展示 Lean 和 Mathlib 如何表述本章的主要结果。和 F1 一样，不运行 Lean 也能阅读，正文会解释每一行。所有代码清单都已用 Lean 4 和 Mathlib 检验过。

Mathlib 用类型，而本章用集合；Mathlib 在类型`α`上使用关系`r : α → α → Prop`，而本章写作$W$上的$<$。Mathlib 的序数不是冯·诺伊曼的集合：它们是同构意义下的良序，如@sec:wo-order-types所述。冯·诺伊曼序数也出现在本节末尾 Mathlib 的 ZFC 模型中。

## 良序

类 `IsWellOrder α r` 表示 `r` 是 `α` 上的严格线性序，并且是良基的。一个关系是良基的，指的是每个非空集合都有一个元素，其下方没有其他元素。对线性序来说，这就是最小元素，所以这个类表达的就是@def:wo-well-order所说的意思。

```lean
example : IsWellOrder ℕ (· < ·) := inferInstance

example : ¬ WellFounded ((· < ·) : ℤ → ℤ → Prop) := by
  intro h
  obtain ⟨m, -, hm⟩ := h.has_min Set.univ ⟨0, trivial⟩
  exact hm (m - 1) trivial (by omega)
```

第一行要求 Lean 找到 `<` 良序化 $\mathbb{N}$ 的证明，`inferInstance` 在库中找到了它。这就是 F1 的良序原理。第二段是@ex:wo-not-well的第 1 部分，写成了不涉及子集的形式：整个$\mathbb{Z}$没有最小元素。假设`h`表示`<`在`ℤ`上是良基的。`h.has_min`这个引理用于全体整数构成的集合。这个集合非空（它含有 0），由此得到整数`m`，以及证明`hm`：集合中没有元素在`m`之下。但`m - 1`在这个集合中，并且在`m`之下，而策略`omega`证明了`m - 1 < m`。所以`hm`导出矛盾。

## 良序的比较

Mathlib 把初始段嵌入写作`InitialSeg r s`，或`r ≼i s`。它是从`α`到`β`的递增单射，其像是`β`的初始段，可以就是整个`β`。所以`Nonempty (InitialSeg r s)`就是@sec:wo-comparison上的关系$A \preceq B$。Mathlib 通过序数上的序来证明@thm:wo-comparison，下面的清单从中推出这个定理。

```lean
open Ordinal in
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    Nonempty (InitialSeg r s) ∨ Nonempty (InitialSeg s r) := by
  rcases le_total (type r) (type s) with h | h
  · exact Or.inl (type_le_iff.mp h)
  · exact Or.inr (type_le_iff.mp h)

example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] (f g : InitialSeg r s) : f = g :=
  Subsingleton.elim f g
```

这里`type r`是良序`r`的序数，即在@def:wo-order-type意义上的序型。在Mathlib中，序数是线性有序的，而`le_total`给出了$\operatorname{type}(r) \le \operatorname{type}(s)$或其反向。引理`type_le_iff`说明，$\operatorname{type}(r) \le \operatorname{type}(s)$成立当且仅当存在`r`到`s`的一个初始段嵌入。命令`rcases`将两种情况分开，而`Or.inl`和`Or.inr`选择对应的一侧。

第二个例子是定理的唯一性部分，对应@prop:wo-iso-unique。Mathlib 证明了：从`r`到`s`的初始段嵌入类型最多只有一个元素。这种类型的名称是`Subsingleton`，`Subsingleton.elim`说明其中任意两个元素都相等。

## 序型、初始段与极限

```lean
open Ordinal in
example : type ((· < ·) : ℕ → ℕ → Prop) = ω := type_nat_lt

open Ordinal in
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (a : α) :
    typein r a < type r :=
  typein_lt_type r a

open Ordinal in
example (o : Ordinal) : o = 0 ∨ o ∈ Set.range Order.succ ∨ Order.IsSuccLimit o :=
  zero_or_succ_or_isSuccLimit o

open Ordinal in
example : Order.IsSuccLimit ω := isSuccLimit_omega0
```

第一行说明$\mathbb{N}$的类型是$\omega$，如@ex:wo-order-types所示。函数`typein r a`是`a`下方初始段的序型，即@eq:wo-typein中的序数$\operatorname{type}(W_a)$；第二个例子说明它小于整个序的类型。它的逆是`Ordinal.enum r`，把小于`type r`的序数映到`α`中处于该位置的元素。

第三个例子是@prop:wo-three-kinds。一个序数要么是`0`，要么在后继函数`Order.succ`的值域中，要么是极限。Mathlib 把极限称为`Order.IsSuccLimit`，并对任意序关系定义为：既不是最小元、又没有直接在其下方的元素的元素。第四个例子说明$\omega$是极限，这是@ex:wo-limits的第 1 部分。

## 冯·诺伊曼序数与布拉利-福尔蒂悖论

Mathlib 中在 Lean 内部有一个 ZFC 的模型，其类型为 `ZFSet`，其中 `ZFSet.IsOrdinal x` 表明 `x` 是一个冯·诺伊曼序数，如 @def:wo-ordinal 所述。映射 `Ordinal.toZFSet` 将 Mathlib 中的每一个序数映射为其冯·诺伊曼集合。

```lean
example (x y : ZFSet) (hx : x.IsOrdinal) (hy : y ∈ x) : y.IsOrdinal :=
  hx.mem hy

example (x : ZFSet) (hx : x.IsOrdinal) : x.IsTransitive :=
  hx.isTransitive

example (a b : Ordinal) : a.toZFSet ∈ b.toZFSet ↔ a < b :=
  Ordinal.toZFSet_mem_toZFSet_iff

example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
```

第一个例子是@prop:wo-ordinal-elements的第 1 部分：序数的元素是序数。第二个说序数是传递集。第三个说 Mathlib 中序数的序就是它们的冯·诺伊曼集合之间的属于关系，即@prop:wo-ordinal-trichotomy中的命题$\alpha < \beta \iff \alpha \in \beta$。

最后一行是布拉利-福尔蒂悖论，@thm:wo-burali-forti。Lean 没有真类，它采用宇宙层级：0 阶宇宙中的类型扮演集合的角色，而`Ordinal.{0}`，即这些类型的良序的序数，是 1 阶宇宙中的类型。`Small.{0} Ordinal.{0}`会说明这些序数与 0 阶宇宙的某个类型一一对应。引理`not_small_ordinal`说并非如此：集合的序数不构成集合。
