---
title: Lean 中的基数
---

本节展示 Mathlib 如何表述本章的内容。与之前一样，你无需运行 Lean 即可阅读此部分内容，文本会解释每一行。所有代码示例均经 Lean 4 和 Mathlib 验证。

数学库并未将基数定义为初始序数。其类型`Cardinal`是所有类型在等基数意义下的类型，而`#α`是类型`α`的类。数学库随后证明，每个基数都是某个初始序数的大小，由`Cardinal.ord`得出。因此，它从类推导到序数，与我们的顺序相反。它将`ℵ_ o`和`ℶ_ o`写作$\aleph_o$和$\beth_o$，将`ℵ₀`写作$\aleph_0$，将`ω_ o`写作初始序数$\omega_o$，并将`𝔠`写作$\mathfrak{c}$。每个列表都会打开命名空间`Cardinal`，以便使用简短名称。

## 大小与比较

```lean
open Cardinal in
example (α β : Type) (f : α → β) (hf : Function.Injective f) : #α ≤ #β :=
  mk_le_of_injective hf

example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h :=
  Function.Embedding.schroeder_bernstein hf hg

open Cardinal in
example (a : Cardinal) : a < 2 ^ a := cantor a
```

第一个例子是@prop:crd-compare的第二部分的一半：一个单射得到$|A| \le |B|$。第二个例子是施罗德-伯恩斯坦定理，即@thm:schroeder-bernstein，包含两个相反方向的单射，结果是一个双射。第三个例子是以$\kappa < 2^\kappa$形式呈现的康托尔定理，即@sec:crd-exponentiation。在Lean中，`Cardinal`上的序关系是全序的，因为Mathlib在整个过程中假定了选择公理。

## 哈托格斯与阿列夫数

```lean
open Cardinal in
example (α : Type) : ∃ o : Ordinal.{0}, ¬ (o.card ≤ #α) :=
  ⟨(Order.succ #α).ord, by rw [card_ord]; exact not_le.mpr (Order.lt_succ #α)⟩

open Cardinal in
example : ℵ_ 0 = ℵ₀ := aleph_zero

open Cardinal in
example (o₁ o₂ : Ordinal) : ℵ_ o₁ < ℵ_ o₂ ↔ o₁ < o₂ := aleph_lt_aleph

open Cardinal in
example (o : Ordinal) : ℵ_ (o + 1) = Order.succ (ℵ_ o) := (succ_aleph o).symm

open Cardinal Ordinal in
example (o : Ordinal) : (ℵ_ o).ord = ω_ o := ord_aleph o
```

第一个例子是一个不能单射到`α`的序数，如@thm:crd-hartogs所示。术语`Order.succ #α`是后继基数$|A|^+$，而`.ord`是它的初始序数。引理`card_ord`将该序数的大小还原为$|A|^+$，而`Order.lt_succ`说明了$|A| < |A|^+$。证明使用了Mathlib中的后继基数，Mathlib通过选择公理构建该后继基数。我们对@thm:crd-hartogs的证明不依赖选择公理。接下来三个例子是@def:crd-aleph以及@prop:crd-alephs的第一部分，包含后继情形。最后一个例子说明$\aleph_o$的初始序数是$\omega_o$，如我们的定义所示。

## 和与积

```lean
open Cardinal in
example (α β : Type) : #(α ⊕ β) = #α + #β := by simp

open Cardinal in
example (α β : Type) : #(α × β) = #α * #β := by simp

open Cardinal in
example (c : Cardinal) (h : ℵ₀ ≤ c) : c * c = c := mul_eq_self h

open Cardinal in
example (a b : Cardinal) (ha : ℵ₀ ≤ a) (hb : b ≤ a) : a + b = a := by
  rw [add_eq_max ha, max_eq_left hb]

open Cardinal in
example (a b : Cardinal) (ha : ℵ₀ ≤ a) (hb : ℵ₀ ≤ b) : a * b = max a b := mul_eq_max ha hb
```

类型`α ⊕ β`包含`α`的一个副本和`β`的一个副本，所以第一个例子是@def:crd-sum。第二个是@def:crd-product。策略`simp`找出 Mathlib 的引理`mk_sum`和`mk_prod`。第三个例子`mul_eq_self`就是@thm:crd-hessenberg。最后两个是@prop:crd-max。引理`add_eq_max`给出$a + b = \max(a, b)$；当$b \le a$时，`max_eq_left`把$\max(a, b)$化为$a$。

## 幂与连续统

```lean
open Cardinal in
example (α β : Type) : #α ^ #β = #(β → α) := power_def α β

open Cardinal in
example (α : Type) : #(Set α) = 2 ^ #α := mk_set

open Cardinal in
example (a b c : Cardinal) : a ^ (b + c) = a ^ b * a ^ c := power_add a b c

open Cardinal in
example (a b c : Cardinal) : a ^ (b * c) = (a ^ b) ^ c := power_mul

open Cardinal in
example : #ℝ = 𝔠 := mk_real

open Cardinal in
example : ℵ₀ ^ ℵ₀ = 𝔠 := by
  rw [power_self_eq le_rfl]; rfl
```

第一个例子是@def:crd-power，涉及从`β`到`α`的函数。第二个是$|\mathcal{P}(A)| = 2^{|A|}$，因为`Set α`是`α`的子集的类型。接着两个是@prop:crd-power-laws的第1部分和第2部分。最后两个是@prop:crd-continuum。引理`power_self_eq`说明，对无限基数$\kappa$，$\kappa^\kappa = 2^\kappa$。目标变为$2^{\aleph_0} = \mathfrak{c}$，它由`𝔠`的定义成立，因此`rfl`即可完成证明。

## 并集与beth数

```lean
open Cardinal in
example {α ι : Type} (f : ι → Set α) : #(⋃ i, f i) ≤ #ι * ⨆ i, #(f i) := mk_iUnion_le f

open Cardinal in
example : ℶ_ 0 = ℵ₀ := beth_zero

open Cardinal in
example (o : Ordinal) : ℶ_ (o + 1) = 2 ^ ℶ_ o := beth_add_one o

open Cardinal in
example : ℶ_ 1 = 𝔠 := by
  rw [← zero_add (1 : Ordinal), beth_add_one, beth_zero, two_power_aleph0]
```

第一个例子是@thm:crd-union-bound，其中`⨆ i, #(f i)`表示大小的上确界。接下来两个例子是@def:crd-beth中的情况1和情况2。在最后一个例子中，`rw`将$1$写成$0 + 1$，应用两种情形，最终得到`two_power_aleph0`，它说明了$2^{\aleph_0} = \mathfrak{c}$。Mathlib 中没有关于$|C(\mathbb{R})| = \mathfrak{c}$、@prop:crd-continuous-functions的引理，我们也不给出它的列表。
