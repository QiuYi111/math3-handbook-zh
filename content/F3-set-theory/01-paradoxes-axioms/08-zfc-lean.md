---
title: Lean 中的公理
---

Mathlib 中有一个类型 `ZFSet`，其元素的行为类似于 ZFC 的集合。本节将本章的公理表述为关于 `ZFSet`的事实。如同 F1 第 10.9 节一样，你无需运行 Lean 即可阅读本内容，文本会逐行解释。所有代码均已使用 Lean 4 和 Mathlib 验证。

## 类型 ZFSet

在 Lean 中，每个对象都有一个类型，而`Set α`意义下的集合是单个类型`α`的对象的集合。这样的集合不能包含自身，因为它的元素与它本身类型不同。这是第1.1节中罗素的办法。为研究策梅洛的集合，Mathlib 构造了一个类型`ZFSet`，它的对象是它自身类型中的对象的集合，并在它们之间定义了成员关系`x ∈ y`。第11章展示了如何由树构造`ZFSet`。这里我们只用它的公理，Mathlib 已将这些公理证明为定理。

```lean
example (x y : ZFSet) (h : ∀ z : ZFSet, z ∈ x ↔ z ∈ y) : x = y :=
  ZFSet.ext h

example (x : ZFSet) : x ∉ (∅ : ZFSet) :=
  ZFSet.notMem_empty x
```

第一个代码是外延公理：由假设`h`（即`x`和`y`有相同的元素），定理`ZFSet.ext`得出`x = y`。第二个说明`ZFSet`的空集`∅`没有元素。`example`一词说明一个事实，并无需命名地证明它，`:=`之后的项就是证明。

## 构成集合的公理

```lean
example (a b z : ZFSet) : z ∈ ({a, b} : ZFSet) ↔ z = a ∨ z = b :=
  ZFSet.mem_pair

example (A y : ZFSet) : y ∈ A.sUnion ↔ ∃ z ∈ A, y ∈ z :=
  ZFSet.mem_sUnion

example (A y : ZFSet) : y ∈ A.powerset ↔ y ⊆ A :=
  ZFSet.mem_powerset

example (A y : ZFSet) (p : ZFSet → Prop) : y ∈ ZFSet.sep p A ↔ y ∈ A ∧ p y :=
  ZFSet.mem_sep
```

每条代码的形式都是“$y$属于新集合当且仅当某条件成立”，这是第1.3节和第1.4节公理的强形式。对集`{a, b}`的元素是`a`和`b`。并集`A.sUnion`，文中记作$\bigcup A$，其元素是`A`的元素的元素。幂集`A.powerset`包含`A`的子集。集合`ZFSet.sep p A`是$\{y \in A : p(y)\}$。这里`p`是集合的任意性质，类型为`ZFSet → Prop`，不只是第1.2节的公式。Lean 可以对性质做量化，所以一个定理`ZFSet.mem_sep`就代替了整个分离模式。

替换公理形式相同。对从集合到集合的函数`f`，`ZFSet.image f A`是集合$f[A]$，而`ZFSet.mem_image`说`y ∈ ZFSet.image f A`当且仅当对某个`z ∈ A`有`f z = y`。Mathlib 要求`f`是可定义的，即一个类实例`ZFSet.Definable₁ f`。对本书中的函数，Lean 会自己找到这个实例，如`ZFSet.image (fun x => ({x} : ZFSet)) A`中那样。

## 无穷与基础

```lean
example : (∅ : ZFSet) ∈ ZFSet.omega :=
  ZFSet.omega_zero

example (n : ZFSet) (h : n ∈ ZFSet.omega) : insert n n ∈ ZFSet.omega :=
  ZFSet.omega_succ h

example (x : ZFSet) (h : x ≠ ∅) : ∃ y ∈ x, x ∩ y = ∅ :=
  ZFSet.regularity x h

example (x : ZFSet) : x ∉ x :=
  ZFSet.mem_irrefl x
```

集合`ZFSet.omega`是$\omega$。前两行说明它是归纳的：它包含`∅`，并且对于每个`n`，它都包含`insert n n`，这即是$n \cup \{n\} = S(n)$。第三行是@def:zfc-foundation形式的基础公理：每个非空`x`都有一个元素`y`，满足$x \cap y = \emptyset$。最后一行是@thm:zfc-no-self-member的第1部分。

## 罗素的论证

第1.1节中罗素悖论的证明只用了关系的逻辑。所以我们可以对任意类型`α`上的任意关系`mem`陈述它，并用两种情况证明。

```lean
theorem no_russell_set {α : Type} (mem : α → α → Prop) :
    ¬ ∃ r, ∀ x, mem x r ↔ ¬ mem x x := by
  rintro ⟨r, hr⟩
  by_cases hrr : mem r r
  · exact (hr r).mp hrr hrr
  · exact hrr ((hr r).mpr hrr)

theorem no_universal_set (U : ZFSet) : ∃ x, x ∉ U := by
  let r := ZFSet.sep (fun x => x ∉ x) U
  refine ⟨r, fun hU => ?_⟩
  by_cases h : r ∈ r
  · exact (ZFSet.mem_sep.mp h).2 h
  · exact h (ZFSet.mem_sep.mpr ⟨hU, h⟩)
```

在`no_russell_set`中，代码行`rintro ⟨r, hr⟩`引入一个`r`和事实`hr`：对每个`x`，`mem x r`当且仅当非`mem x x`。两种情况就是@fig:zfc-russell的两种情况。若`mem r r`，则`(hr r).mp`把它变成`¬ mem r r`，再作用于`hrr`就得出矛盾。若不然，则`(hr r).mpr`给出`mem r r`。

定理`no_universal_set`就是@thm:zfc-no-universal-set。集合`r`是$\{x \in U : x \notin x\}$，`refine`之后的目标是从`hU : r ∈ U`推出矛盾。若`r ∈ r`，则`ZFSet.mem_sep`说明`r ∉ r`。若`r ∉ r`，则`r`属于`U`且满足$x \notin x$，所以`ZFSet.mem_sep`把它放入`r`。Mathlib 也有类，如类型`ZFClass`，并把所有集合构成的类不属于自身证明为`ZFClass.univ_notCMem_univ`。

::: check chk:zfc-lean
1. 本节中哪个定理是分离模式？为什么在 Lean 中一个定理就足够？
2. 在`ZFSet.omega_succ`中，`insert n n`在第1.5节的记号中代表什么？
3. 在`no_universal_set`中，第二种情况用哪个假设来证明`r ∈ r`？
:::
