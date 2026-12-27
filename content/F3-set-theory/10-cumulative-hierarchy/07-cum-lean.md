---
title: Lean 中的层级结构
---

Mathlib 在它自己的 ZFC 模型`ZFSet`内构造累积层级，第11章对此有描述。阶段$V_\alpha$是`ZFSet.vonNeumann α`，记号写作`V_ α`，集合的秩用`ZFSet.rank`表示。所有代码都用 Lean 4 和 Mathlib 检验过。

## 阶段

```lean
example : V_ 0 = ∅ := ZFSet.vonNeumann_zero

example (o : Ordinal) : V_ (o + 1) = ZFSet.powerset (V_ o) := ZFSet.vonNeumann_add_one o

example (o : Ordinal) (h : IsSuccPrelimit o) : V_ o = ⋃ a : Set.Iio o, V_ a.1 :=
  ZFSet.vonNeumann_of_isSuccPrelimit h

example (o : Ordinal) : (V_ o).IsTransitive := ZFSet.isTransitive_vonNeumann o

example (a b : Ordinal) (h : a ≤ b) : V_ a ⊆ V_ b := ZFSet.vonNeumann_subset_of_le h
```

前三个例子是@eq:cum-stages的三种情形。Mathlib 对每个满足`IsSuccPrelimit o`的`o`陈述了极限情形，这包括$0$。最后两个是@prop:cum-stage-transitive的第1和第2部分。

## 秩

```lean
example (x : ZFSet) (o : Ordinal) : x ⊆ V_ o ↔ ZFSet.rank x ≤ o := ZFSet.subset_vonNeumann

example (x : ZFSet) (o : Ordinal) : x ∈ V_ o ↔ ZFSet.rank x < o := ZFSet.mem_vonNeumann

example (x : ZFSet) : ∃ o, x ∈ V_ o := ZFSet.exists_mem_vonNeumann x

example (x : ZFSet) : ZFSet.rank (ZFSet.powerset x) = succ (ZFSet.rank x) := ZFSet.rank_powerset x

example (x y : ZFSet) (h : y ∈ x) : ZFSet.rank y < ZFSet.rank x := ZFSet.rank_lt_of_mem h
```

Mathlib 用$\in$-递归来定义`ZFSet.rank`，方法见@prop:cum-rank-properties的第3部分。第一个例子说明我们的@def:cum-rank给出相同的秩。第二个是@prop:cum-rank-properties的第1部分，第三个是@thm:cum-foundation-hierarchy。第四个例子是@exr:cum-rank-powerset。

## 基础公理与 ∈-归纳法

```lean
example (x : ZFSet) (h : x ≠ ∅) : ∃ y ∈ x, x ∩ y = ∅ := ZFSet.regularity x h

example (p : ZFSet → Prop) (h : ∀ x, (∀ y ∈ x, p y) → p x) (x : ZFSet) : p x :=
  ZFSet.inductionOn x h

example (x : ZFSet) : x ∉ x := fun h => lt_irrefl _ (ZFSet.rank_lt_of_mem h)
```

`ZFSet.regularity`是基础公理，是关于模型`ZFSet`的定理。`ZFSet.inductionOn`是@thm:cum-epsilon-induction对谓词`p`的情形。最后一个例子是@ex:cum-no-cycles，用秩一行就证明了。

## 不可达基数

```lean
example (κ : Cardinal) : κ.IsInaccessible ↔ ℵ₀ < κ ∧ κ.IsRegular ∧ κ.IsStrongLimit :=
  Cardinal.isInaccessible_def

example (κ : Cardinal) (h : κ.IsInaccessible) (μ : Cardinal) (hμ : μ < κ) : 2 ^ μ < κ :=
  h.isStrongLimit.isStrongPrelimit hμ

example (κ : Cardinal.{0}) (h : κ.IsInaccessible) : ZFSet.card (V_ κ.ord) = κ := by
  rw [ZFSet.card_vonNeumann, h.preBeth_ord]

example : Cardinal.IsInaccessible Cardinal.univ.{0, 1} := Cardinal.IsInaccessible.univ
```

第一个例子是@def:cum-inaccessible。第三个例子计算$|V_\kappa| = \kappa$，如第10.5节所示；`κ.ord`是$\kappa$的初始序数。最后一个例子展示了 Lean 的一个特性。基数`Cardinal.univ.{0, 1}`是所有宇宙`Type 0`的基数类型的大小。它位于下一个宇宙中，在那里它是不可达的。因此，Lean 的宇宙起着第10.5节中不可达基数的作用。第11章将再次讨论这一点。

反射原理是一组定理的模式，每条对应一个公式，Mathlib 并未明确陈述它。要表述这一原理，需要定义公式类型以及在`V_ o`中定义真，正如 F2 对一阶逻辑所给出的那样。
