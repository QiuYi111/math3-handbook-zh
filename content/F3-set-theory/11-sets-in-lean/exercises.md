---
title: 练习
---

每道练习都是一段 Lean 代码，其中的`sorry`是待填空的位置。解答可在 Lean 4 和 Mathlib 中编译，顶部带有`open Cardinal Ordinal`。

::: exercise exr:stl-read {level=1 lean=true compute=true}
用文字说出每一个 Lean 陈述，并指出它是本卷的哪个定理。

```lean
example (α : Type) (A B : Set α) : A ∩ B ⊆ A := Set.inter_subset_left
example : #(Set ℕ) = 2 ^ ℵ₀ := by rw [mk_set, mk_nat]
example : ∀ c : Cardinal, c < 2 ^ c := cantor
```
:::

::: lean exr:stl-read
:::

::: exercise exr:stl-names {level=1 lean=true compute=true}
找出每个结果在 Mathlib 中的名称，并用它替换每个`sorry`。可使用第3、6、8章的 Lean 部分，或像 F1 第12章那样搜索 Mathlib。

```lean
example (c : Cardinal) : c < 2 ^ c := sorry
example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h := sorry
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ * κ = κ := sorry
example : ¬ Small.{0} Ordinal.{0} := sorry
```
:::

::: lean exr:stl-names
:::

::: exercise exr:stl-set-ops {level=1 lean=true compute=true}
定义集合`threes`为$3$在$\mathbb{N}$中的倍数，使用集合表示法。然后证明以下三个命题，其中`evens'`是偶数的集合。

```lean
def threes : Set ℕ := sorry
def evens' : Set ℕ := {n | n % 2 = 0}
example : 6 ∈ evens' ∩ threes := sorry
example : 4 ∉ evens' ∩ threes := sorry
example : 3 ∈ evens' ∪ threes := sorry
```
:::

::: lean exr:stl-set-ops
:::

::: exercise exr:stl-card-bool {level=1 lean=true compute=true}
证明`Bool`的基数是$2$，且`Fin 2`与`Bool`的基数相同。对于第二个，在 Mathlib 中找一个等价关系。

```lean
example : #Bool = 2 := sorry
example : #(Fin 2) = #Bool := sorry
```
:::

::: lean exr:stl-card-bool
:::

::: exercise exr:stl-set-ext {level=2 lean=true compute=true}
用`ext`和`simp`证明分配律以及德摩根定律之一。若`simp`在纯逻辑中留下目标，用`tauto`收尾。

```lean
example {α : Type} (A B C : Set α) : A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) := by
  sorry
example {α : Type} (A B : Set α) : (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ := by
  sorry
```
:::

::: lean exr:stl-set-ext
:::

::: exercise exr:stl-set-diff {level=2 lean=true compute=true}
证明关于集合差的两个事实：第一个用项证明，第二个用`ext`。

```lean
example {α : Type} (A B : Set α) : A \ B ⊆ A := sorry
example {α : Type} (A B : Set α) : (A \ B) ∩ B = ∅ := by
  sorry
```
:::

::: lean exr:stl-set-diff
:::

::: exercise exr:stl-card-fin {level=2 lean=true compute=true}
证明`Fin n`在基数上具有$n$个成员，并计算`Fin 3 × Fin 4`的基数。

```lean
example (n : ℕ) : #(Fin n) = n := sorry
example : #(Fin 3 × Fin 4) = 12 := sorry
```
:::

::: lean exr:stl-card-fin
:::

::: exercise exr:stl-aleph0 {level=2 lean=true compute=true}
用 Mathlib 证明$\aleph_0 + \aleph_0 = \aleph_0$和$\aleph_0 \cdot \aleph_0 = \aleph_0$。给出第二个的两个证明：一个用关于$\aleph_0$的引理，一个用@thm:stl-milestone的第1部分。

```lean
example : ℵ₀ + ℵ₀ = ℵ₀ := sorry
example : ℵ₀ * ℵ₀ = ℵ₀ := sorry
example : ℵ₀ * ℵ₀ = ℵ₀ := sorry
```
:::

::: lean exr:stl-aleph0
:::

::: exercise exr:stl-card-set-nat {level=2 lean=true compute=true}
证明$\#\mathcal{P}(\mathbb{N}) = 2^{\aleph_0}$，并证明$\mathbb{N}$比其幂集小。

```lean
example : #(Set ℕ) = 2 ^ ℵ₀ := sorry
example : #ℕ < #(Set ℕ) := sorry
```
:::

::: lean exr:stl-card-set-nat
:::

::: exercise exr:stl-continuum-omega-omega {level=3 lean=true compute=true}
证明 $2^{\aleph_0} \ne \aleph_{\omega + \omega}$。首先计算 $\aleph_{\omega + \omega}$ 的紧致性，然后按照 `continuum_ne_aleph_omega` 的证明进行。引理 `Ordinal.cof_add` 可能有帮助。

```lean
theorem cof_aleph_omega_add : (ℵ_ (ω + ω)).ord.cof = ℵ₀ := by
  sorry
example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ (ω + ω) := by
  sorry
```
:::

::: lean exr:stl-continuum-omega-omega
:::

::: exercise exr:stl-omega-transitive {level=3 lean=true compute=true}
证明`ZFSet.omega`是传递的。Mathlib 将其定义为预集`PSet.omega`组成的类，其在索引`n`处的成员是`PSet.ofNat n`，且满足`PSet.ofNat (n + 1) = insert (PSet.ofNat n) (PSet.ofNat n)`。先对`n`作归纳，证明该引理。

```lean
theorem mem_ofNat_mem_omega (n : ℕ) (z : ZFSet) (hz : z ∈ ZFSet.mk (PSet.ofNat n)) :
    z ∈ ZFSet.omega := by
  sorry
example : ZFSet.omega.IsTransitive := by
  sorry
```
:::

::: lean exr:stl-omega-transitive
:::

::: exercise exr:stl-not-small {level=3 lean=true compute=true}
证明`Ordinal.{0}`不是小集合，再证明没有任何`Type 0`中的类型与它等价。说明为什么第二个结论就是第三章的 Burali-Forti 悖论。

```lean
example : ¬ Small.{0} Ordinal.{0} := sorry
example : ¬ ∃ α : Type, Nonempty (Ordinal.{0} ≃ α) := by
  sorry
```
:::

::: lean exr:stl-not-small
:::

::: exercise exr:stl-pset-equal {level=3 lean=true compute=true}
预集`PSet.mk Bool (fun _ => ∅)`有两个子节点。证明它给出的`ZFSet`是$\{\emptyset\}$，并说明这依赖于外延性。

```lean
example : ZFSet.mk (PSet.mk Bool (fun _ => ∅)) = {∅} := by
  sorry
```
:::

::: lean exr:stl-pset-equal
:::

::: exercise exr:stl-axioms {level=4 source=mathlib2020 lean=true compute=true}
阅读 Mathlib 论文中关于 Lean 及其逻辑的叙述。然后在下面的定理上运行`#print axioms`，并在你从本卷 Lean 部分自选的两个定理上也运行它。其中哪些用到了`Classical.choice`？对用到的一个，找出证明中用到它的地方。

```lean
theorem pow_example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ₀ := (cantor ℵ₀).ne'
#print axioms pow_example
```
:::

::: lean exr:stl-axioms
:::

::: exercise exr:stl-ch-formal {level=4 source=han2020 lean=true compute=true}
关于`Cardinal.{0}`的连续统假设是 Lean 中的一个命题。把它写成一个定义，并检查第二行。然后阅读 Han 和 van Doorn 关于连续统假设独立性形式化证明的论文。说明为什么该结果针对的是作为一阶逻辑理论的 ZFC，而不是针对下面这个`CH`。

```lean
def CH : Prop := (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1
example : CH ↔ (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1 := Iff.rfl
```
:::

::: lean exr:stl-ch-formal
:::
