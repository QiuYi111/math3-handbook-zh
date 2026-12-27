---
title: Lean中的选择公理
---

Lean的基础体系与ZF不同，选择公理在其中以另一种方式出现。Lean的逻辑包含公理`Classical.choice`：它接受一个类型非空的证明，并返回该类型的一个元素。Mathlib随意使用它。因此在Mathlib中，@thm:cho-equivalence中的每个命题都是定理，而这个等价关系本身没什么可说的：Mathlib并没有在无选择公理的理论中证明这个等价关系。本节展示Mathlib如何陈述本章的事实。所有代码都用Lean 4和Mathlib验证过。

## 选择函数与右逆函数

```lean
example (ι α : Type) (A : ι → Set α) (h : ∀ i, (A i).Nonempty) :
    ∃ f : ι → α, ∀ i, f i ∈ A i :=
  ⟨fun i => (h i).some, fun i => (h i).some_mem⟩

example (α β : Type) (f : α → β) (hf : Function.Surjective f) :
    ∃ g : β → α, ∀ b, f (g b) = b :=
  ⟨Function.surjInv hf, Function.rightInverse_surjInv hf⟩
```

第一个例子是@prop:cho-forms的第1部分，其中的族以`ι`为索引。项`(h i).some`是`A i`中的一个元素，由`Classical.choice`选出，而`(h i).some_mem`说明它属于`A i`。第二个例子是第3部分：`Function.surjInv`是用同一公理构造的满射的右逆。

## Zorn引理

```lean
example (α : Type) [PartialOrder α]
    (h : ∀ c : Set α, IsChain (· ≤ ·) c → BddAbove c) :
    ∃ m : α, IsMax m :=
  zorn_le h

example (α : Type) (S : Set (Set α))
    (h : ∀ c ⊆ S, IsChain (· ⊆ ·) c → ∃ ub ∈ S, ∀ s ∈ c, s ⊆ ub) :
    ∃ m, Maximal (· ∈ S) m :=
  zorn_subset S h
```

第一个例子是@thm:cho-zorn。`IsChain (· ≤ ·) c`说明$c$是一条链，`BddAbove c`说明它有上界，`IsMax m`说明$m$是极大元。第二个例子是第7.4节和第7.5节所用的集合族形式：如果$S$中每条由成员组成的链在$S$中都有上界，那么$S$有一个极大元。

## 良序与可比性

```lean
example (α : Type) : IsWellOrder α WellOrderingRel := inferInstance

example (α β : Type) : Nonempty (α ↪ β) ∨ Nonempty (β ↪ α) :=
  Function.Embedding.total α β
```

`WellOrderingRel`是每个类型上的良序，所以第一个例子是@thm:cho-well-ordering。第二个例子是@thm:cho-equivalence的第4部分：`α ↪ β`是从`α`到`β`的单射的类型。

## 线性扩展与可数并集

```lean
example (α : Type) (r : α → α → Prop) [IsPartialOrder α r] :
    ∃ s : α → α → Prop, IsLinearOrder α s ∧ r ≤ s :=
  extend_partialOrder r

example (α : Type) (A : ℕ → Set α) (h : ∀ n, (A n).Countable) :
    (⋃ n, A n).Countable :=
  Set.countable_iUnion h
```

第一个例子是@thm:cho-szpilrajn：`extend_partialOrder`给出一个包含`r`的全序`s`，其中`r ≤ s`说明每一对`r`都是`s`中的一对。第二个例子是@prop:cho-countable-union。Mathlib用完整的选择公理证明了它，因此没有展示这个证明所需的较弱公理。
