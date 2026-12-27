---
title: 集合作为谓词
---

F1 第四章把集合看作一组对象，以元素关系为基本概念。Lean 没有单独的集合概念。自然数的集合是自然数的一个性质：它对某些元素成立，对其他元素不成立。本节展示 Mathlib 如何基于这一想法构造集合，以及 F1 中的恒等式如何变成简短的证明。

## 一个集合是某个类型的谓词。

在本书的固定版本（pin）中，Mathlib 把 `Set`定义为一个只有一个字段的结构：

```lean
#print Set
```

```text
structure Set.{u} (α : Type u) : Type u
number of parameters: 1
fields:
  Set.Mem : α → Prop
constructor:
  Set.ofPred.{u} {α : Type u} (Mem : α → Prop) : Set α
```

::: definition def:sfq-set-as-predicate (作为谓词的集合) {lean="none: the structure Set of Mathlib, printed above"}
对于类型`α`，一个**作为谓词的集合**（set as a predicate）是`α`上的一个项`s : Set α`。它有一个谓词字段`s.Mem : α → Prop`，而`x ∈ s`表示`s.Mem x`。集合构造项`{x | p x}`就是`Set.ofPred p`。
:::

每个集合都属于一种类型。偶数集合是`Set ℕ`的一个项，它的所有元素都是自然数。不存在同时包含数字 1 和集合$\{1\}$的集合，不像 F1 中那样，因为`1 : ℕ`和`{1} : Set ℕ`的类型不同。F3 以另一种方式用集合建立数学，只以元素关系为基本概念。

本章开头的@fig:sfq-opening用三种方式画出一个集合：作为类型中的区域、作为谓词，以及作为它自己的类型（第 8.5 节）。

较早版本的 Mathlib 和许多 Lean 教材把`Set α`定义为函数类型`α → Prop`本身。这样集合就可以作用于元素，`s x`和`x ∈ s`是同一回事。在本书的固定版本中，`s x`会报错：

```text
error: Function expected at
  s
but this term has type
  Set α

Note: Expected a function because this term is being applied to the argument
  x
```

用`x ∈ s`代替`s x`。两个版本的思路相同：集合是谓词，给出集合就是给出其元素的性质。

## 成员关系与集合构造记号

在`{x | p x}`中，成员关系按定义就是`p x`，所以证明`p x`就是证明成员关系：

```lean
example : (4 : ℕ) ∈ {x : ℕ | Even x} := ⟨2, rfl⟩
example : (4 : ℕ) ∈ {x : ℕ | Even x} := by decide
example (p : ℕ → Prop) (x : ℕ) : (x ∈ {y | p y}) = p x := rfl
```

第一个证明使用了`Even 4`按定义是`∃ r, 4 = r + r`。把集合构造式中的成员关系化成性质的引理是`Set.mem_ofPred_eq`。它的旧名称`Set.mem_setOf_eq`在本书的固定版本中仍然有效，但会有弃用警告：

```text
warning: `Set.mem_setOf_eq` has been deprecated: Use `Set.mem_ofPred_eq` instead
```

这就是第 6.6 节的情况：使用另一版本 Mathlib 的工具或书籍，可能给出与固定版本不同的名称。这里的警告给出了新引理的名称。

## 包含、并集、交集

F1 中的运算由属于它的元素的逻辑来定义。下面每一行都由`Iff.rfl`证明，所以每一行都按定义成立：

```lean
example (α : Type) (s t : Set α) (x : α) : x ∈ s ∪ t ↔ x ∈ s ∨ x ∈ t := Iff.rfl
example (α : Type) (s t : Set α) (x : α) : x ∈ s ∩ t ↔ x ∈ s ∧ x ∈ t := Iff.rfl
example (α : Type) (s : Set α) (x : α) : x ∈ sᶜ ↔ x ∉ s := Iff.rfl
example (α : Type) (s t : Set α) : s ⊆ t ↔ ∀ x, x ∈ s → x ∈ t := Iff.rfl
```

补集`sᶜ`是在类型`α`中取的。在 F1 中，补集需要全集；这里类型就是全集。整个类型是`Set.univ : Set α`，空集是`∅`。

要证明`s ⊆ t`，取一个元素以及它属于`s`的证明：

```lean
example (α : Type) (s t : Set α) : s ∩ t ⊆ s ∪ t := by
  intro x hx
  exact Or.inl hx.1
```

证明`hx : x ∈ s ∩ t`是合取命题的证明，所以`hx.1 : x ∈ s`。接着`Or.inl`给出析取命题`x ∈ s ∨ x ∈ t`的左支。

## 外延性与 F1 的恒等式

两个集合相等当且仅当它们含有相同的元素。在 Lean 中，这由引理 `Set.ext`表示：

```lean
#check @Set.ext
```

```text
@Set.ext : ∀ {α : Type u_1} {a b : Set α}, (∀ (x : α), x ∈ a ↔ x ∈ b) → a = b
```

策略`ext x`应用它并引入`x`。此时目标是关于一个元素的等价，第 3 章的逻辑即可证明。这是 F1 的分配律@prop:distributive-sets，先手写证明：

```lean
example (α : Type) (s t u : Set α) : s ∩ (t ∪ u) = (s ∩ t) ∪ (s ∩ u) := by
  ext x
  constructor
  · rintro ⟨hs, ht | hu⟩
    · exact Or.inl ⟨hs, ht⟩
    · exact Or.inr ⟨hs, hu⟩
  · rintro (⟨hs, ht⟩ | ⟨hs, hu⟩)
    · exact ⟨hs, Or.inl ht⟩
    · exact ⟨hs, Or.inr hu⟩
```

`rintro`的模式把证明拆开：`⟨hs, ht | hu⟩`先拆分合取，再把析取分成两种情况。证明逐行对应 F1 中的证明。当逻辑推理是常规的，第 7 章的策略就能完成：

```lean
example (α : Type) (s t u : Set α) : s ∩ (t ∪ u) = (s ∩ t) ∪ (s ∩ u) := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_union]
  tauto

example (α : Type) (s t : Set α) : (s ∪ t)ᶜ = sᶜ ∩ tᶜ := by
  ext x
  simp
```

第一个`simp only`把成员关系变成`∧`和`∨`，`tauto`证明剩下的命题逻辑命题。德摩根定律只需`simp`。Mathlib 把这些定律都作为引理提供，例如`Set.inter_union_distrib_left`和`Set.compl_union`，第 6 章介绍如何找到它们。

为什么`Set.ext`成立？集合是只有一个字段的结构，所以两个集合相等当且仅当它们的谓词相等。两个谓词相等当且仅当它们在每个`x`处相等，而在`x`处的两个命题相等当且仅当它们等价。这两步是函数和命题的外延性，即第 8.7 节的主题。Lean 发现`Set.ext`用到了两个公理：

```lean
#print axioms Set.ext
```

```text
'Set.ext' depends on axioms: [propext, Quot.sound]
```

::: check chk:sfq-sets
1. `{x : ℕ | x < 5}`是什么类型？按定义，`3 ∈ {x : ℕ | x < 5}`是什么意思？
2. 为何在Lean中不存在同时包含`1`和`{1}`的集合？
3. 在目标`ext x`上加上`s = t`与`s t : Set α`，新的目标是什么？
:::
