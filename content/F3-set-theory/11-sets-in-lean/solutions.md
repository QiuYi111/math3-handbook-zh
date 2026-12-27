---
title: 答案与解法
---

## 自我检测

::: answer chk:stl-types-sets
1. 它的类型是`Set ℕ`，而`6 ∈ {n | n % 3 = 0}`根据定义是陈述`6 % 3 = 0`。
2. 集合`A : Set α`存在于类型`α`中，因此它的补集是`α`中不属于`A`的那些项组成的集合。在 ZFC 中，集合周围没有固定的类型，集合的补集会是真类。
3. 不对。`evens : Set ℕ`的成员是自然数，而`evens`不是自然数，因此`evens ∈ evens`类型不匹配。
:::

::: answer chk:stl-cardinal
1. 在`Type 3`中，由@prop:stl-cardinal-quotient可知。
2. `#ℕ`在`Cardinal.{0}`中，`#(ULift.{1} ℕ)`在`Cardinal.{1}`中，Lean仅比较同一类型的项。必须先提升左侧：`Cardinal.lift.{1} #ℕ = #(ULift.{1} ℕ)`。
3. 类型的可比性，即`Function.Embedding.total`，因此基数上的序是全序。
:::

::: answer chk:stl-ordinal
1. 序数$5$：`Fin 5`上的序是含五个元素的有限线性序。
2. `α`等价于`Type 0`中的某个类型。
3. `Ordinal.univ.{0, 1}`是`Ordinal.{1}`的一项，生活在`Type 2`。`Ordinal.{0}`生活在`Type 1`。
:::

::: answer chk:stl-choice
1. 它用到了来自`Classical.choice`的`h.some`，而 Lean 无法从这条公理计算出值。
2. `propext`，`Classical.choice`和`Quot.sound`。
3. 不是。`decide`计算一个判定过程，`#print axioms`显示这样的证明不含公理。
:::

::: answer chk:stl-zfset
1. 例如，`PSet.mk Bool A`，其中`A false = ∅`且`A true = {∅}`；以及`PSet.mk (Fin 3) B`，其中`B 0 = ∅`、`B 1 = {∅}`和`B 2 = ∅`。第二棵树重复了子节点$\emptyset$，两棵树都给出$\{\emptyset, \{\emptyset\}\}$。
2. 成员相同的两个预集可能作为树而不同，例如索引类型不同。ZFC 需要外延性，所以`ZFSet`把它们视为同一个。
3. 基础公理（@def:zfc-foundation）：每个非空集合都有一个成员与它不相交。
:::

::: answer chk:stl-milestone
1. `False`，在假设`h : 2 ^ ℵ₀ = ℵ_ ω`下。
2. 引理`cof_aleph_omega`会改变。$\aleph_{\omega_1}$的共尾性是$\aleph_1$，所以证明会得到$\aleph_0 < \aleph_1$，这不是矛盾。证明还需要其他信息，而@cor:cof-continuum-not-aleph-omega没有提供这些信息。
3. 引理`cof_omega`只对极限$\alpha$给出$\operatorname{cf} \omega_\alpha = \operatorname{cf} \alpha$。当$\alpha$是后继序数时，$\omega_\alpha$是正则的。
:::

::: answer chk:stl-comparison
1. 类型`Ordinal.{0}`，它位于`Type 1`。
2. `3 : ℕ`和`π : ℝ`是项，不是集合。而`∈`的右边需要一个集合，其成员具有左边的类型。`ℝ`没有成员关系的实例。
3. `Cardinal.{0}`作为`Cardinal.{1}`的基数，是不可数的、正则的强极限基数。
:::

## 练习题

::: solution exr:stl-read
1. 对于同一类型的所有集合$A$和$B$，都有$A \cap B \subseteq A$。这是 F1 中由交集定义得到的事实。
2. $\mathbb{N}$的幂集有基数$2^{\aleph_0}$。证明将$\#\mathcal{P}(\mathbb{N})$重写为$2^{\#\mathbb{N}}$，然后将$\#\mathbb{N}$重写为$\aleph_0$；这部分是@prop:crd-continuum。
3. 每个基数$c$都小于$2^c$：康托尔定理。
:::

::: solution exr:stl-names
```lean
example (c : Cardinal) : c < 2 ^ c := cantor c
example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h := Function.Embedding.schroeder_bernstein hf hg
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ * κ = κ := mul_eq_self h
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
```

这些都是康托尔定理、施罗德-伯诺斯坦定理、@thm:crd-hessenberg以及布拉利-福尔蒂悖论的@prop:stl-not-small形式。
:::

::: solution exr:stl-set-ops
```lean
def threes : Set ℕ := {n | n % 3 = 0}
def evens' : Set ℕ := {n | n % 2 = 0}
example : 6 ∈ evens' ∩ threes := ⟨rfl, rfl⟩
example : 4 ∉ evens' ∩ threes := fun h => absurd (show 4 % 3 = 0 from h.2) (by decide)
example : 3 ∈ evens' ∪ threes := Or.inr rfl
```

交集的一个成员是一对证明，因此`⟨rfl, rfl⟩`证明了`6 % 2 = 0`和`6 % 3 = 0`。对于第二点，`h.2`会证明`4 % 3 = 0`，而`decide`驳斥了这一点。并集的一个成员是某一边的证明；`Or.inr`取右边。
:::

::: solution exr:stl-card-bool
```lean
example : #Bool = 2 := by simp
example : #(Fin 2) = #Bool := mk_congr finTwoEquiv
```

`simp`能确定有限类型的基数。`finTwoEquiv`是`Fin 2`与`Bool`之间的等价，而`mk_congr`根据@prop:stl-cardinal-quotient把它变成基数的相等。
:::

::: solution exr:stl-set-ext
```lean
example {α : Type} (A B C : Set α) : A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_union]
  tauto
example {α : Type} (A B : Set α) : (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ := by
  ext x
  simp
```

执行`ext x`后，目标是`x ∈ A ∩ (B ∪ C) ↔ x ∈ A ∩ B ∨ x ∈ A ∩ C`。`simp only`步骤把成员关系变成“且”和“或”，`tauto`证明剩下的逻辑定律。在第二部分，`simp`完成这两步。
:::

::: solution exr:stl-set-diff
```lean
example {α : Type} (A B : Set α) : A \ B ⊆ A := fun _ hx => hx.1
example {α : Type} (A B : Set α) : (A \ B) ∩ B = ∅ := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_sdiff, Set.mem_empty_iff_false, iff_false]
  tauto
```

`x ∈ A \ B`的证明由两部分组成：一个`x ∈ A`的证明和一个`x ∉ B`的证明。因此`hx.1`是第一个证明。在第二个证明中，`simp only`之后的目标是`¬ ((x ∈ A ∧ x ∉ B) ∧ x ∈ B)`。
:::

::: solution exr:stl-card-fin
```lean
example (n : ℕ) : #(Fin n) = n := by simp
example : #(Fin 3 × Fin 4) = 12 := by simp
```

`simp`运用`mk_fin`和规则$\#(\alpha \times \beta) = \#\alpha \cdot \#\beta$，并计算基数之间的$3 \cdot 4 = 12$。
:::

::: solution exr:stl-aleph0
```lean
example : ℵ₀ + ℵ₀ = ℵ₀ := aleph0_add_aleph0
example : ℵ₀ * ℵ₀ = ℵ₀ := aleph0_mul_aleph0
example : ℵ₀ * ℵ₀ = ℵ₀ := mul_eq_self le_rfl
```

在第三个证明中，`mul_eq_self`需要$\aleph_0 \le \aleph_0$，而`le_rfl`提供了它。
:::

::: solution exr:stl-card-set-nat
```lean
example : #(Set ℕ) = 2 ^ ℵ₀ := by rw [mk_set, mk_nat]
example : #ℕ < #(Set ℕ) := by rw [mk_set]; exact cantor _
```

执行`rw [mk_set]`之后，目标是$\#\mathbb{N} < 2^{\#\mathbb{N}}$，这正是康托尔定理。
:::

::: solution exr:stl-continuum-omega-omega
```lean
theorem cof_aleph_omega_add : (ℵ_ (ω + ω)).ord.cof = ℵ₀ := by
  rw [ord_aleph, cof_omega (isSuccLimit_add ω isSuccLimit_omega0),
    cof_add _ omega0_ne_zero, cof_omega0]
example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ (ω + ω) := by
  intro h
  have key := lt_cof_ord_power (a := ℵ₀) (b := 2) le_rfl one_lt_two
  rw [h, cof_aleph_omega_add] at key
  exact lt_irrefl _ key
```

序数$\omega + \omega$是极限序数，由`isSuccLimit_add`可知，所以$\operatorname{cf} \omega_{\omega + \omega} = \operatorname{cf}(\omega + \omega)$。由`cof_add`可知，$\operatorname{cf}(\omega + \omega) = \operatorname{cf} \omega = \aleph_0$。其余部分就是第11.6节的证明，只是把$\omega$换成了$\omega + \omega$。
:::

::: solution exr:stl-omega-transitive
```lean
theorem mem_ofNat_mem_omega (n : ℕ) (z : ZFSet) (hz : z ∈ ZFSet.mk (PSet.ofNat n)) :
    z ∈ ZFSet.omega := by
  induction n generalizing z with
  | zero => exact absurd hz (ZFSet.notMem_empty z)
  | succ n ih =>
    have e : ZFSet.mk (PSet.ofNat (n + 1)) =
        insert (ZFSet.mk (PSet.ofNat n)) (ZFSet.mk (PSet.ofNat n)) := rfl
    rw [e, ZFSet.mem_insert_iff] at hz
    rcases hz with rfl | hz
    · exact ⟨⟨n⟩, PSet.Equiv.rfl⟩
    · exact ih z hz

example : ZFSet.omega.IsTransitive := by
  intro y hy z hz
  induction y using Quotient.inductionOn with
  | h x =>
    obtain ⟨⟨n⟩, h⟩ := hy
    rw [ZFSet.mk_eq, ZFSet.sound h] at hz
    exact mem_ofNat_mem_omega n z hz
```

在纸上：$\omega$的成员是集合$n$，$n + 1 = n \cup \{n\}$的成员是$n$，$n$的成员是$n$。通过关于$n$的归纳法，每个$\omega$的成员都是`PSet.ofNat 0`的成员。在Lean中，`PSet.ofNat n`的集合是空集，它没有成员。在步骤中，该成员是集合`ZFSet.omega`在索引`n`处的元素，或者根据归纳假设是它的成员。对于该定理，`y`是`ZFSet.omega`的成员，它在扩展意义上等于某个`PSet.ofNat n`，因此`z`是`y`的成员。
:::

::: solution exr:stl-not-small
```lean
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
example : ¬ ∃ α : Type, Nonempty (Ordinal.{0} ≃ α) := by
  rintro ⟨α, ⟨e⟩⟩
  exact not_small_ordinal (Small.mk' e)
```

一个与`Type 0`类型的类型等价的类型使`Ordinal.{0}`变“小”，由`Small.mk'`可知，这与`not_small_ordinal`矛盾。在第三章中，矛盾在于序数会构成一个集合。这里，`Type 0`的所有序数构成的类型确实存在，但它不能是`Type 0`类型，这相当于把同一个论证提高一层（@prop:stl-not-small）。
:::

::: solution exr:stl-pset-equal
```lean
example : ZFSet.mk (PSet.mk Bool (fun _ => ∅)) = {∅} := by
  apply ZFSet.ext
  intro z
  rw [ZFSet.mem_singleton]
  induction z using Quotient.inductionOn with
  | h x =>
    rw [ZFSet.mk_eq, ZFSet.mk_mem_iff]
    constructor
    · rintro ⟨b, h⟩
      exact ZFSet.sound h
    · intro h
      exact ⟨true, ZFSet.exact h⟩
```

由外延性可知，只需证明：集合`z`属于左侧，当且仅当`z = ∅`。把`z`写成预集`x`的集合。那么`x`属于该预集，当且仅当`x`与它的两个子节点之一外延相等，而两个子节点都是`∅`。所以这个属于关系说的是`x`与`∅`外延相等，也就是命题`ZFSet.mk x = ∅`。`ZFSet.sound`和`ZFSet.exact`在两种写法之间转换。
:::

::: solution exr:stl-axioms
```lean
theorem pow_example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ₀ := (cantor ℵ₀).ne'
#print axioms pow_example
```

关于Mathlib的论文指出，该库采用依赖类型的基础，并侧重于经典数学。Lean的逻辑是一种类型论，该库在此基础上使用了三个公理。对于`pow_example`，Lean列出了`propext`、`Classical.choice`和`Quot.sound`。大多数关于基数的定理都用到这三个公理，因为基数上的序关系要用到选择公理：它的全序性来自`Function.Embedding.total`（第11.2节）。用`decide`在自然数上证明的定理，如第11.4节的`two_ne_three`，不用任何公理。
:::

::: solution exr:stl-ch-formal
```lean
def CH : Prop := (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1
example : CH ↔ (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1 := Iff.rfl
```

Han和van Doorn在Lean中定义了一阶逻辑的公式，并把ZFC理论定义为一个由这类公式组成的集合。连续统假设是该语言中的一个公式。他们的定理指出，连续统假设及其否定都不能由ZFC形式地推出，他们用在Lean中借助力迫法构造的布尔值模型证明了这一点。这里的命题`CH`并不是该语言中的公式：它是Lean中关于类型`Cardinal.{0}`的命题。所以他们的定理讲的是形式理论ZFC中的可证性，它本身并不能确定Lean中的`CH`。
:::
