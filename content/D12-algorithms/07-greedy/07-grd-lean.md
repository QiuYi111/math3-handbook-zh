---
title: Lean 中的拟阵
---

## 数学库中的公理 {#sec:grd-lean-link link=F4}

本节将本章与F4联系起来，其余部分并不依赖于此。Mathlib 在类型 `α` 上定义了一个结构 `Matroid α`。该结构有一个底集 `M.E : Set α` 和一个谓词 `M.Indep : Set α → Prop`，而 `M.IsBase B` 表明 `B` 是一个基。底集可能是无限的，因此 Mathlib 用 `Set.encard` 表述交换公理，其中集合的大小以 $\mathbb{N} \cup \{\infty\}$ 中的自然数形式表示。列表中陈述了 @def:grd-matroid 和 @def:grd-matroid-base 的事实，每个证明都是 Mathlib 的一个引理。

```lean
example {α : Type*} (M : Matroid α) : M.Indep ∅ :=
  M.empty_indep

example {α : Type*} (M : Matroid α) {I J : Set α} (hJ : M.Indep J) (hIJ : I ⊆ J) :
    M.Indep I :=
  hJ.subset hIJ

example {α : Type*} (M : Matroid α) {I J : Set α} (hI : M.Indep I) (hJ : M.Indep J)
    (h : I.encard < J.encard) : ∃ e ∈ J \ I, M.Indep (insert e I) :=
  hI.exists_insert_of_encard_lt hJ h

example {α : Type*} (M : Matroid α) {I : Set α} (hI : M.Indep I) :
    ∃ B, M.IsBase B ∧ I ⊆ B :=
  hI.exists_isBase_superset

example {α : Type*} (M : Matroid α) {B₁ B₂ : Set α} (h₁ : M.IsBase B₁) (h₂ : M.IsBase B₂) :
    B₁.encard = B₂.encard :=
  h₁.encard_eq_encard_of_isBase h₂
```

前三个例子是@def:grd-matroid的三个性质。引理`Matroid.Indep.exists_insert_of_encard_lt`是交换公理。第四个例子说明每个独立集都包含在一个基中，第五个例子说明所有基的大小相同。Mathlib 并未用这三个性质来定义拟阵。对于无限的基底集合，这三个性质是不够的，因此`Matroid`还要求有关于极大独立集的公理。

## 由独立集定义的拟阵

对于有限拟阵，三个性质已足够。函数`IndepMatroid.ofFinset`根据定义在有限集合上的谓词以及三个性质的证明，构建一个拟阵；函数`.matroid`将结果转化为一个`Matroid`。该列表在`Fin n`上构建均匀拟阵$U_{k,n}$。

```lean
def uniform (k n : ℕ) : IndepMatroid (Fin n) :=
  IndepMatroid.ofFinset Set.univ (fun I => I.card ≤ k)
    (by simp)
    (fun _ _ hJ hIJ => (Finset.card_le_card hIJ).trans hJ)
    (fun I J _ hJ hlt => by
      obtain ⟨e, heJ, heI⟩ := Finset.exists_mem_notMem_of_card_lt_card hlt
      exact ⟨e, heJ, heI, by rw [Finset.card_insert_of_notMem heI]; omega⟩)
    (fun _ _ => Set.subset_univ _)

theorem uniform_indep {k n : ℕ} (I : Finset (Fin n)) : (uniform k n).Indep I ↔ I.card ≤ k :=
  IndepMatroid.ofFinset_indep _ _ _ _ _ _

example : (uniform 2 5).Indep (({1, 3} : Finset (Fin 5)) : Set (Fin 5)) :=
  (uniform_indep _).2 (by decide)

example : ¬ (uniform 2 5).Indep (({0, 1, 3} : Finset (Fin 5)) : Set (Fin 5)) := by
  rw [uniform_indep]; decide

#check (uniform 2 5).matroid
-- (uniform 2 5).matroid : Matroid (Fin 5)
```

交换公理的证明是@sec:grd-matroids中的论证。若$|I| < |J|$，则引理`Finset.exists_mem_notMem_of_card_lt_card`给出一个元素$e \in J \setminus I$。然后$|I \cup \{e\}| = |I| + 1 \le |J| \le k$，且`omega`完成计数。集合$\{1, 3\}$是贪心算法为$U_{2,5}$在权重$3, 9, 1, 7, 5$下找到的基。定义`uniform`和定理`uniform_indep`是新的，因为写作时 Mathlib 中还没有均匀拟阵。

## 森林与贪婪调度

Mathlib 提供了用于`SimpleGraph`的树和无环图，但写作时还没有图拟阵。下面第一个例子来自 D1，是树的边数统计。函数`schedule`是@alg:grd-interval-scheduling。它用`List.mergeSort`按结束时间对区间排序，并逐一保留那些起始时间不早于上一个结束时间的区间。

```lean
example {V : Type*} [Fintype V] (G : SimpleGraph V) [Fintype G.edgeSet] (h : G.IsTree) :
    G.edgeFinset.card + 1 = Fintype.card V :=
  h.card_edgeFinset

example {V : Type*} : (⊥ : SimpleGraph V).IsAcyclic :=
  SimpleGraph.isAcyclic_bot

def schedule (iv : List (ℕ × ℕ)) : List (ℕ × ℕ) :=
  ((iv.mergeSort (fun a b => a.2 ≤ b.2)).foldl
    (fun acc x => if acc.2 ≤ x.1 then (acc.1 ++ [x], x.2) else acc) ([], 0)).1

#eval schedule [(0, 4), (1, 3), (2, 7), (3, 5), (4, 8), (5, 7), (6, 10), (8, 11), (9, 13),
  (11, 14), (12, 17), (14, 16)]
-- [(1, 3), (3, 5), (5, 7), (8, 11), (11, 14), (14, 16)]
```

`SimpleGraph.IsAcyclic`表明该图没有环，因此其边集是独立的。空图`⊥`是无环的，因为空集是独立的。在@fig:grd-opening的十二个区间上，`schedule`返回了图中的六个区间。该函数是新的，这里只是一次计算，并非证明。贪心算法的最优性，即@thm:grd-interval-scheduling、@thm:grd-huffman和@thm:grd-rado-edmonds，在此处的 Lean 中并未陈述。
