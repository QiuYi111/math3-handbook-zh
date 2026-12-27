---
title: 类型与集合
---

在ZFC中，一切皆集合，任意两个集合$x$和$y$都给出一个命题$x \in y$。Lean则不同。每个项都有一个类型，关于一个项的命题必须与其类型相符。数字`3 : ℕ`和实数`π : ℝ`是不同的类型，而`3 ∈ π`根本不是命题。所以类型不是ZFC中的集合。它更接近日常数学中“自然数”或“实数”这样的对象类别。

## 集合作为谓词

Lean仍需要自然数集、实数集等。Mathlib对类型`α`定义`Set α`为一个只有一个字段的结构：一个`α`上的谓词，即从`α`到`Prop`（命题类型）的函数。构造子`Set.ofPred`由谓词`p`构成一个集合，`x ∈ A`是`A`的谓词在`x`处的命题。@fig:stl-set-as-predicate用这样一个函数表示偶数集。

::: figure fig:stl-set-as-predicate {fig=f3-stl-set-as-predicate width=0.6}
$\mathbb{N}$的一个子集作为到`Prop`的函数。偶数集合将$n$映射到陈述`n % 2 = 0`。以颜色标出的成员是那些使陈述为真的数字。
:::

```lean
example (p : ℕ → Prop) (n : ℕ) : n ∈ Set.ofPred p ↔ p n := Iff.rfl

def evens : Set ℕ := {n | n % 2 = 0}

example : 4 ∈ evens := show 4 % 2 = 0 from rfl

example : 3 ∉ evens := by simp [evens]
```

第一行说明`Set.ofPred p`的成员是满足`p n`的`n`；证明`Iff.rfl`要求Lean展开定义。集合构造记号`{n | n % 2 = 0}`是谓词`Set.ofPred`，该谓词把`n`送到`n % 2 = 0`。因此`4 ∈ evens`是命题`4 % 2 = 0`，而`rfl`通过计算证明它。对于`3 ∉ evens`，策略`simp`展开`evens`并计算`3 % 2`。

## 运算

集合上的运算就是对命题逐点进行的运算。

```lean
variable {α : Type} (A B C : Set α) (x : α)

example : x ∈ A ∩ B ↔ x ∈ A ∧ x ∈ B := Iff.rfl
example : x ∈ A ∪ B ↔ x ∈ A ∨ x ∈ B := Iff.rfl
example : x ∈ A \ B ↔ x ∈ A ∧ x ∉ B := Iff.rfl
example : x ∈ Aᶜ ↔ x ∉ A := Iff.rfl
example : A ⊆ B ↔ ∀ y, y ∈ A → y ∈ B := Iff.rfl
```

每个证明都是`Iff.rfl`：两边由定义相等。交集是“且”，并集是“或”，差集是“且非”，补集`Aᶜ`是“非”。与ZFC不同，这里补集有意义，因为类型为`Set α`的集合位于固定的类型`α`之内。

## 外延性与幂集

```lean
example (h : ∀ y, y ∈ A ↔ y ∈ B) : A = B := Set.ext h
example : A ∈ 𝒫 B ↔ A ⊆ B := Set.mem_powerset_iff A B
example : A ∩ (B ∪ C) = A ∩ B ∪ A ∩ C := Set.inter_union_distrib_left A B C
```

第一个例子是`Set α`的外延公理（@def:zfc-extensionality）。在Lean中，它是一条定理`Set.ext`，由Lean的两条公理推出：值相等的函数相等，等价的命题相等。幂集`𝒫 B`的类型是`Set (Set α)`。最后一个例子是分配律，Mathlib对所有类型一次性地证明了它。

## 带类型的属于关系

```lean
example : evens ∈ ({evens, Set.univ} : Set (Set ℕ)) := Or.inl rfl
example (s : Set ℕ) : s ∈ (Set.univ : Set (Set ℕ)) := trivial
```

自然数集的集合具有类型`Set (Set ℕ)`，其成员是自然数集。类型使不同层级互不混淆。类型为`Set ℕ`的集合只包含数，绝不包含数的集合，因此不会出现“$3 \in 3$？”这样的问题。F1第12章用`intro`、`exact`和`ext`证明了关于`Set α`的事实；本节说明这些集合是什么。代价是，对每个类型`α`都存在全集`Set.univ : Set α`，而ZFC没有全集（@thm:zfc-no-universal-set）。这两点并不矛盾：`Set.univ`只包含`α`的项。

::: check chk:stl-types-sets
1. `{n | n % 3 = 0}`的类型是什么？由定义，命题`6 ∈ {n | n % 3 = 0}`是什么？
2. 为什么Lean能形成集合的补集`Aᶜ`，而ZFC中没有集合的补集？
3. 你能在Lean中写出`evens ∈ evens`吗？说明能或不能的理由。
:::
