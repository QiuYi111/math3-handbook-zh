---
title: Lean 4 中的一个小型库
---

你可以亲自验证这部分内容。本节有四个简短的 Lean 4 片段，分别关于偏序集、有限函数、Δ-系统和名称。它们与解答中的代码合在一起构成一个文件。Lean 4 配 Mathlib 4.36.0 版本可以通过这个文件，而且`#print axioms`只列出其定理所用的 Lean 三条通常公理。每个片段后面都有一个供你思考的问题，@chk:fpax-library汇总了这四个问题。

不看 Lean 也能读这些片段。先看命题。位于`by`后面的行是给程序的命令。

## 偏序集与通有滤子

```lean
import Mathlib.Order.Ideal
import Mathlib.Order.Zorn
import Mathlib.Data.Set.Countable
import Mathlib.Data.Set.Pairwise.Lattice
import Mathlib.SetTheory.ZFC.Basic

namespace Forcing

section Posets

open Order OrderDual

variable {P : Type*} [Preorder P]

/-- Smaller conditions know more. -/
def IsDense (D : Set P) : Prop := ∀ p, ∃ d ∈ D, d ≤ p

structure IsFilter (G : Set P) : Prop where
  nonempty : G.Nonempty
  up : ∀ q ∈ G, ∀ r, q ≤ r → r ∈ G
  common : ∀ q ∈ G, ∀ r ∈ G, ∃ s ∈ G, s ≤ q ∧ s ≤ r

theorem exists_generic {ι : Type*} [Countable ι] (p : P) (D : ι → Set P)
    (hD : ∀ i, IsDense (D i)) :
    ∃ G : Set P, IsFilter G ∧ p ∈ G ∧ ∀ i, ∃ d ∈ D i, d ∈ G := by
  have := Encodable.ofCountable ι
  let C (i : ι) : Cofinal Pᵒᵈ := ⟨ofDual ⁻¹' D i, fun q => hD i (ofDual q)⟩
  let I := idealOfCofinals (toDual p) C
  have hp : toDual p ∈ I := mem_idealOfCofinals _ C
  refine ⟨toDual ⁻¹' I, ⟨⟨p, hp⟩, ?_, ?_⟩, hp, ?_⟩
  · exact fun q hq r hqr => I.lower (toDual_le_toDual.2 hqr) hq
  · exact fun q hq r hr => I.directed (toDual q) hq (toDual r) hr
  · exact fun i => cofinal_meets_idealOfCofinals _ C i

end Posets
```

这是@lem:fpos-rasiowa-sikorski。稠密集族的指标类型 `ι`可数，且`p`在滤子中。Mathlib 用理想的语言表述这个引理，其中较大的元素包含更多信息，所以证明用`toDual`把序反过来。

*轮到你了。* 两个稠密集不一定相交。在 Lean 中证明：若`D`和`E`稠密，且`D`是开的，即对更强的条件封闭，则`D ∩ E`稠密。

## 有限部分函数

条件是由若干对组成的有限集合，并且是一个函数。Mathlib 的`Finset`把“有限”做成了类型的一部分。

```lean
structure Fn (I J : Type*) where
  graph : Finset (I × J)
  func : ∀ i j k, (i, j) ∈ graph → (i, k) ∈ graph → j = k

namespace Fn

variable {I J : Type*}

instance : Preorder (Fn I J) where
  le q p := p.graph ⊆ q.graph
  le_refl _ := Finset.Subset.refl _
  le_trans _ _ _ h₁ h₂ := Finset.Subset.trans h₂ h₁

open Classical in
/-- The condition `p` with one more pair `(i, j)`, for a new `i`. -/
noncomputable def add (p : Fn I J) (i : I) (j : J) (h : ∀ k, (i, k) ∉ p.graph) : Fn I J where
  graph := insert (i, j) p.graph
  func a b c hb hc := by
    simp only [Finset.mem_insert, Prod.mk.injEq] at hb hc
    rcases hb with ⟨rfl, rfl⟩ | hb <;> rcases hc with ⟨h', rfl⟩ | hc
    · rfl
    · exact absurd hc (h c)
    · exact absurd (h' ▸ hb) (h b)
    · exact p.func a b c hb hc

theorem mem_add (p : Fn I J) (i : I) (j : J) (h) : (i, j) ∈ (p.add i j h).graph := by
  simp [add]

open Classical in
theorem add_le (p : Fn I J) (i : I) (j : J) (h) : p.add i j h ≤ p :=
  Finset.subset_insert _ _

theorem dense_dom [Nonempty J] (i : I) :
    IsDense {p : Fn I J | ∃ j, (i, j) ∈ p.graph} := by
  intro p
  by_cases h : ∃ j, (i, j) ∈ p.graph
  · exact ⟨p, h, le_refl p⟩
  · obtain ⟨j⟩ := ‹Nonempty J›
    exact ⟨p.add i j (not_exists.1 h), ⟨j, mem_add ..⟩, add_le ..⟩

end Fn
```

定义`add`里包含一个证明，因为再加一对时，该条件仍必须是函数。带点的四行就是四种情况。在纸上，这只是半句话“由于$i \notin \operatorname{dom}(p)$”。最后一个定理是@prop:fpos-generic-function。若$I$可数，则`exists_generic`给出一个与所有这些集合都相交的滤子，因此它的并集是从$I$到$J$的函数。

*轮到你了。* 设$I$是无限的，$J$有两个元素，$g: I \to J$是一个函数。证明：与$g$在某处不同的条件构成稠密集。

## Δ-系统

命题`delta_system`在@ex:fpax-three-languages中。它在 Lean 中的证明约60行，可在解答中找到。步骤与纸面证明相同。某个$n$是不可数多个成员的大小，所以可以假设所有成员都有$n$个元素。然后对$n$进行归纳。

1. 某个点$x$属于不可数多个成员。取这些成员，从每个成员中去掉$x$。对$n - 1$的归纳假设给出一个根为$R$的 Δ-系统。再把$x$放回去。新的根是$R \cup \{x\}$。
2. 每个点只属于可数多个成员。由佐恩引理，存在一个两两不交的成员的极大族$D$。若$D$可数，则只有可数多个成员会与$D$中的某个成员相交。这样就会有一个成员与它们全都不交，$D$就不是极大的。因此$D$不可数，其根为$\emptyset$。

下面是 Lean 中情形2的开头。假设`h`说每个点属于可数多个成员。

```lean
      obtain ⟨D, hD⟩ := zorn_subset {D | D ⊆ F ∧ D.PairwiseDisjoint id} fun c hc hch =>
        ⟨⋃₀ c, ⟨Set.sUnion_subset fun s hs => (hc hs).1,
          (Set.pairwiseDisjoint_sUnion hch.directedOn).2 fun s hs => (hc hs).2⟩,
          fun s => Set.subset_sUnion_of_mem⟩
```

在纸上写“由佐恩引理”。在这里必须证明，一个链的并是`F`的子族，且成员两两不交。

*你的回合。* 使用 `delta_system` 证明：一个不可数的有限集族中，存在三个不同的成员 $A, B, C$，满足 $A \cap B = A \cap C$。

## 名称及其值

这里的名称只有有限多个条目，而`G`说明哪些条件在滤子中。

```lean
/-- A name with finitely many entries `(name i, cond i)`. -/
inductive Name (P : Type) : Type
  | mk (n : ℕ) (name : Fin n → Name P) (cond : Fin n → P)

namespace Name

variable {P : Type}

noncomputable def value (G : P → Bool) : Name P → ZFSet.{0}
  | mk _ s p => ZFSet.range fun i : {i // G (p i)} => (s i.1).value G

def same (G : P → Bool) : Name P → Name P → Bool
  | mk _ s p, mk _ t q =>
    decide ((∀ i, G (p i) → ∃ j, G (q j) ∧ (s i).same G (t j)) ∧
      ∀ j, G (q j) → ∃ i, G (p i) ∧ (s i).same G (t j))

end Name
```

定义`value`就是@def:fnam-value，其结果是第12.2节定义的集合。这样的集合无法打印出来。函数`same`给出`true`或`false`，该定理说明它的答案是对的。证明对两个名称同时进行归纳，见解答。

```lean
theorem Name.same_iff {P : Type} (G : P → Bool) :
    ∀ σ τ : Name P, σ.same G τ ↔ σ.value G = τ.value G
```

我们可以用计算来证明集合之间的等式。

```lean
inductive Cond
  | one | a | b

def Ga : Cond → Bool
  | .b => false
  | _ => true

def zero : Name Cond := ⟨0, Fin.elim0, Fin.elim0⟩

def ofConds {n : ℕ} (p : Fin n → Cond) : Name Cond := ⟨n, fun _ => zero, p⟩

example : (ofConds ![.a, .b]).value Ga = (ofConds ![.one]).value Ga :=
  (Name.same_iff _ _ _).1 (by decide)
```

偏序集是第5.1节的，滤子包含条件$\mathbb{1}$和$a$，名称是$\{(\emptyset, a), (\emptyset, b)\}$和$\{(\emptyset, \mathbb{1})\}$。

*轮到你了。* 写出表示$\sigma \in \tau$的函数`isIn`，并证明它是对的。

::: check chk:fpax-library
1. 证明对开的`D`有`IsDense (D ∩ E)`。先在纸上：从$p$走到$d \in D$，然后呢？
2. 证明与`g`不同的条件是稠密的。
3. 求出三个成员 `A`、`B` 和 `C`。
4. 写`isIn`，并证明命题`isIn_iff`。
:::
