---
title: Lean 中的滤子与俱乐部
---

Mathlib 中有滤子、超滤子、俱乐部和平稳集，并证明了 Fodor 引理。它的定义与我们的定义有两处不同，你需要了解。本节给出本章各结论在 Mathlib 中的表述。所有代码清单都已用 Lean 4 和 Mathlib 检查过。

## 滤子

项`F : Filter α`是类型为`α`的集合族，包含`Set.univ`，并对超集和交集封闭。Mathlib 不要求`∅ ∉ F`。所有集合构成的族是一个滤子，是滤子序中的最小元素`⊥`。类`F.NeBot`表示`F ≠ ⊥`，这是@def:club-filter的性质2。这里的序与我们的相反：`F ≤ G`表示`G`的每个元素都是`F`的元素，所以较小的滤子包含更多元素。

```lean
example (S : Set ℕ) : S ∈ Filter.principal S := Filter.mem_principal_self S

example (A : Set ℕ) : A ∈ (Filter.cofinite : Filter ℕ) ↔ Aᶜ.Finite :=
  Filter.mem_cofinite

example (F : Filter ℕ) (A B : Set ℕ) (hA : A ∈ F) (hB : B ∈ F) : A ∩ B ∈ F :=
  Filter.inter_mem hA hB

example (F : Filter ℕ) (A B : Set ℕ) (hA : A ∈ F) (h : A ⊆ B) : B ∈ F :=
  Filter.mem_of_superset hA h
```

`Filter.principal S`是@def:club-principal的主滤子$\langle S \rangle$，第一个例子说明它包含$S$。`Filter.cofinite`是@def:club-frechet的 Fréchet 滤子，`Aᶜ`是`A`的补集。最后两个例子分别对应@def:club-filter的性质4和性质3。

## 超滤子

```lean
example (U : Ultrafilter ℕ) (A : Set ℕ) : A ∈ U ∨ Aᶜ ∈ U :=
  Ultrafilter.mem_or_compl_mem U A

example (U : Ultrafilter (Fin 5)) : ∃ a, U = pure a :=
  Ultrafilter.eq_pure_of_finite U

example (F : Filter ℕ) [F.NeBot] : ∃ U : Ultrafilter ℕ, ↑U ≤ F :=
  Ultrafilter.exists_le F

example (F : Filter ℕ) [F.NeBot] : ↑(Ultrafilter.of F) ≤ F :=
  Ultrafilter.of_le F

example (A : Set ℕ) (h : A.Finite) : A ∉ Filter.hyperfilter ℕ :=
  Filter.notMem_hyperfilter_of_finite h
```

`Ultrafilter α`是满足`NeBot`的滤子，且在 Mathlib 的序中最小，所以在我们定义的序中最大。第一个例子是@def:club-ultrafilter。第二个例子是五点集合`Fin 5`上的@prop:club-finite-principal：`pure a`是点`a`处的主超滤子。第三个例子是@thm:club-ultrafilter-exists。由于序方向相反，`↑U ≤ F`表示`U`包含`F`的每个元素。`Ultrafilter.of F`用`Classical.choice`选出了这样一个超滤子。`Filter.hyperfilter ℕ`是`Ultrafilter.of`余有限滤子：它是`ℕ`上的非主超滤子，不含任何有限集。

## 俱乐部与平稳集

Mathlib 定义俱乐部时，要求类型`α`是线性序且每个非空集都有最小元素，即类`WellFoundedLT α`（整序）。我们的$\kappa$是小于$\kappa$的序数类型。`IsClub s`要求`s`是余终的（即无界）且封闭的：若`s`的有向子集在`α`中有上确界，则该上确界属于`s`。假设`Order.cof α ≠ ℵ₀`代替了$\operatorname{cf} \kappa > \omega$。`IsStationary s`表示`s`与每个俱乐部相交。

```lean
example {α : Type} [LinearOrder α] [WellFoundedLT α] (s t : Set α)
    (h : Order.cof α ≠ Cardinal.aleph0) (hs : IsClub s) (ht : IsClub t) :
    IsClub (s ∩ t) :=
  IsClub.inter h hs ht

example {α : Type} [LinearOrder α] [WellFoundedLT α] (f : α → α)
    (hf : Order.IsNormal f) : IsClub (Set.range f) :=
  hf.isClub_range

example {α : Type} [LinearOrder α] [WellFoundedLT α] (f : α → α)
    (h : Order.cof α ≠ Cardinal.aleph0) (hf : Order.IsNormal f) :
    IsClub (Function.fixedPoints f) :=
  Order.IsNormal.isClub_fixedPoints h hf

example {α : Type} [LinearOrder α] [WellFoundedLT α] [Nonempty α] (s : Set α)
    (h : Order.cof α ≠ Cardinal.aleph0) (hs : IsClub s) : IsStationary s :=
  hs.isStationary h
```

第一个例子是@thm:club-club-filter中两个俱乐部的情形。对于少于`Order.cof α`个俱乐部的情形，Mathlib 也有`IsClub.sInter`。第二和第三个例子是@prop:club-fixed-points：`Order.IsNormal f`说明`f`是正规函数，而`Function.fixedPoints f`是它的不动点集。最后一个例子说明每个俱乐部都是平稳的。

## Fodor 引理

```lean
example {α : Type} [LinearOrder α] [WellFoundedLT α] [IsRegularCardinalOrder α]
    (s : Set α) (f : α → α) (hcof : Order.cof α ≠ Cardinal.aleph0)
    (hs : IsStationary s) (hf : ∀ x ∈ s, f x < x) :
    ∃ a, IsStationary (s ∩ f ⁻¹' {a}) :=
  exists_isStationary_preimage_singleton hcof hs hf
```

这是@thm:club-fodor。类`IsRegularCardinalOrder α`表示`α`的序型是正则基数，`hcof`表示它不是$\aleph_0$。假设`hf`表示`f`在`s`上是递减的，而`s ∩ f ⁻¹' {a}`是`s`中被`f`映到`a`的点组成的集合。Mathlib 要求对每个`x ∈ s`都有`f x < x`。于是`s`不可能包含`α`的最小点，所以我们的条件$\alpha > 0$是多余的。据我们所知，Mathlib 中没有@thm:club-ulam的现成表述。
