---
title: Lean 中的选择公理
---

在ZFC中，选择公理是其他公理之一（@def:zfc-choice）。在Lean中，它是Mathlib添加到类型理论的三个公理之一，且Mathlib的大部分内容都使用了它。

## 公理

公理`Classical.choice`接收一个“某类型非空”的证明，并返回该类型的一个成员。

```lean
noncomputable example (α : Sort _) (h : Nonempty α) : α := Classical.choice h
example (p : Prop) : p ∨ ¬ p := Classical.em p

noncomputable def pick (s : Set ℕ) (h : s.Nonempty) : ℕ := h.some
example (s : Set ℕ) (h : s.Nonempty) : pick s h ∈ s := h.some_mem
```

证明`Nonempty α`说明`α`有一个成员，但并没有指出是哪一个。该公理无论如何都会指定一个成员，这就是选择公理的内容。第二个例子是排中律。Lean 的核心库用 Diaconescu 的论证从选择公理推出排中律，因此 Lean 中的经典逻辑来自选择公理。

使用选择公理的定义无法计算，Lean 要求你把它标记为`noncomputable`，第一个例子和`pick`都是这样。函数`pick`返回一个非空自然数集合中的某个元素，最后一个例子说明这个值属于该集合。Lean 无法计算`pick`，但可以证明关于它的命题。

## 三个公理

命令`#print axioms`列出定理所使用的公理，包括其证明中调用的所有引理所依赖的公理。

```lean
theorem two_ne_three : (2 : ℕ) ≠ 3 := by decide
#print axioms two_ne_three

theorem em_example (p : Prop) : p ∨ ¬ p := Classical.em p
#print axioms em_example
```

对于`two_ne_three`，Lean 回答该定理不依赖任何公理：`decide`算出了这个答案。对于`em_example`，Lean 列出`propext`、`Classical.choice`和`Quot.sound`。它们就是 Mathlib 所用的三个公理。第一个公理说明：等价的命题相等。第三个公理说明：在商中相关的成员属于同一个类；Lean 由此证明：取值处处相等的函数相等。第 11.2、11.3 和 11.5 节中的商都依赖这个公理。

## 佐恩引理

```lean
example {α : Type} (S : Set (Set α))
    (h : ∀ c ⊆ S, IsChain (· ⊆ ·) c → ∃ ub ∈ S, ∀ s ∈ c, s ⊆ ub) :
    ∃ m, Maximal (· ∈ S) m :=
  zorn_subset S h
#print axioms Function.Embedding.total
```

第一个例子是关于集合族的佐恩引理（@thm:cho-zorn）。第七章证明了：在 ZF 的基础上，选择公理、佐恩引理和良序定理彼此等价（@thm:cho-equivalence）。Mathlib 假定选择公理，因此它证明了另外两个结论，但没有陈述等价性。最后一行表明，第 11.2 节中类型的可比性用到了全部三个公理。

::: check chk:stl-choice
1. 为何必须将`pick`的定义标注为`noncomputable`？
2. 说出`#print axioms`显示的大多数 Mathlib 定理所依赖的三个公理。
3. 用`decide`证明关于自然数的命题时，会用到选择公理吗？
:::
