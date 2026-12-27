---
title: Lean 中的流
---

## `Fin n` 上的网络 {#sec:flw-lean-link link=F4}

本节将本章与F4联系起来，其余部分并不依赖于此。目前Mathlib中尚无网络流内容。一个网络在`Fin n`上，其容量和流量是顶点对上的函数。示例使用整数值，适用于@thm:flw-integrality中的网络。这些和为`Finset.sum`，记作`∑ u ∈ S, ...`，而`Sᶜ`是有限集`S`在`Fin n`中的补集。

```lean
open Finset

structure Network (n : ℕ) where
  cap : Fin n → Fin n → ℤ
  s : Fin n
  t : Fin n

def IsFlow {n : ℕ} (N : Network n) (f : Fin n → Fin n → ℤ) : Prop :=
  (∀ u v, 0 ≤ f u v ∧ f u v ≤ N.cap u v) ∧
    ∀ v, v ≠ N.s → v ≠ N.t → ∑ u, f u v = ∑ w, f v w

def value {n : ℕ} (N : Network n) (f : Fin n → Fin n → ℤ) : ℤ :=
  ∑ v, (f N.s v - f v N.s)

def netFlow {n : ℕ} (f : Fin n → Fin n → ℤ) (S : Finset (Fin n)) : ℤ :=
  ∑ u ∈ S, ∑ v ∈ Sᶜ, (f u v - f v u)

def capacity {n : ℕ} (N : Network n) (S : Finset (Fin n)) : ℤ :=
  ∑ u ∈ S, ∑ v ∈ Sᶜ, N.cap u v
```

`IsFlow`是@def:flw-flow，满足容量条件和守恒性；`value`是$|f|$。对于集合`S`，`netFlow f S`是$f(S, T) - f(T, S)$，其中$T = S^c$；而`capacity N S`是@def:flw-cut的$c(S, T)$。

## 穿过一个割集的净流量

@lem:flw-cut-flow的证明分两步。对$S \times S$的求和相互抵消，对$S \times V$的求和拆分为对$S$和对$T$的两部分。代码清单对任意函数`f`都验证了这两步。

```lean
theorem inside_zero {n : ℕ} (f : Fin n → Fin n → ℤ) (S : Finset (Fin n)) :
    ∑ u ∈ S, ∑ v ∈ S, (f u v - f v u) = 0 := by
  simp only [Finset.sum_sub_distrib]
  rw [Finset.sum_comm]
  exact sub_self _

theorem out_minus_in {n : ℕ} (f : Fin n → Fin n → ℤ) (S : Finset (Fin n)) :
    ∑ u ∈ S, ∑ v, (f u v - f v u) = netFlow f S := by
  have h : ∀ u, ∑ v, (f u v - f v u) =
      ∑ v ∈ S, (f u v - f v u) + ∑ v ∈ Sᶜ, (f u v - f v u) :=
    fun u => (Finset.sum_add_sum_compl S _).symm
  rw [Finset.sum_congr rfl (fun u _ => h u), Finset.sum_add_distrib, inside_zero, zero_add]
  rfl

def ex : Network 4 :=
  { cap := fun u v => match u.val, v.val with
      | 0, 1 => 3 | 0, 2 => 2 | 1, 2 => 1 | 1, 3 => 2 | 2, 3 => 3 | _, _ => 0
    s := 0, t := 3 }

def exFlow : Fin 4 → Fin 4 → ℤ := fun u v => match u.val, v.val with
  | 0, 1 => 3 | 0, 2 => 2 | 1, 2 => 1 | 1, 3 => 2 | 2, 3 => 3 | _, _ => 0

#eval (value ex exFlow, netFlow exFlow {0}, netFlow exFlow {0, 1}, netFlow exFlow {0, 2},
  capacity ex {0}, capacity ex {0, 1}, capacity ex {0, 2})
-- (5, 5, 5, 5, 5, 5, 6)

example : IsFlow ex exFlow := by
  refine ⟨fun u v => ?_, fun v hs ht => ?_⟩
  · fin_cases u <;> fin_cases v <;> decide
  · fin_cases v <;> simp_all [ex, exFlow, Fin.sum_univ_four]
```

在`inside_zero`中，引理`Finset.sum_sub_distrib`把差的求和拆成两个二重求和之差。引理`Finset.sum_comm`交换第一个和的求和顺序，于是两个和相等。在`out_minus_in`中，`Finset.sum_add_sum_compl`把每个关于`Fin n`的内层和拆分为关于`S`和`Sᶜ`的两部分，再由`Finset.sum_add_distrib`把这两部分合并起来。由守恒性，`out_minus_in`的左边等于$|f|$，由此得到@lem:flw-cut-flow。

网络`ex`的顶点为$0, 1, 2, 3$，源点为 0，汇点为 3，共有五条弧。流`exFlow`填满每条弧，其值为 5。`#eval`显示三个割的净流量都是 5，正如引理所述。这三个割的容量分别为 5、5 和 6，因此前两个割是最小割，由@prop:flw-weak-duality可知该流是最大流。最后的`example`用`fin_cases`遍历所有顶点对，并用`decide`验证，从而证明`exFlow`是一个流。定义和两个定理都是新的。@thm:flw-max-flow-min-cut和@thm:flw-integrality在撰写本文时尚未收入 Mathlib，本文也没有证明它们。

## Mathlib 中的霍尔定理

Mathlib 以两种形式证明了霍尔定理。第一种形式针对有限集合族`t : ι → Finset α`。条件`#s ≤ #(s.biUnion t)`表示每个子族`s`至少覆盖`#s`个元素，而满足`f x ∈ t x`的单射`f`是一组互不相同的代表元。第二种形式针对二部图`SimpleGraph`，给出的是完美匹配。

```lean
example {ι α : Type*} [DecidableEq α] (t : ι → Finset α) :
    (∀ s : Finset ι, #s ≤ #(s.biUnion t)) ↔
      ∃ f : ι → α, Function.Injective f ∧ ∀ x, f x ∈ t x :=
  Finset.all_card_le_biUnion_card_iff_exists_injective t

example {V : Type*} {G : SimpleGraph V} [G.LocallyFinite] {p₁ p₂ : Set V}
    (h₁ : G.IsBipartiteWith p₁ p₂) (h₂ : ∀ s : Set V, s.ncard ≤ (⋃ x ∈ s, G.neighborSet x).ncard) :
    ∃ M : G.Subgraph, M.IsPerfectMatching :=
  SimpleGraph.exists_isPerfectMatching_of_forall_ncard_le h₁ h₂
```

第一个例子是@prop:flw-hall，其中$U = \iota$、$W = \alpha$和$N(\{x\}) =$为`t x`。Mathlib 用对集合族大小的归纳法证明它，而不是用流。在第二个例子中，条件要求对所有顶点集合$X$，两侧都满足$|N(X)| \ge |X|$，结论是存在完美匹配。
