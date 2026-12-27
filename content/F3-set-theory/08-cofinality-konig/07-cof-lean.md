---
title: Lean 中的共尾度
---

Mathlib 定义了序数的共尾度、正则基数和强极限基数，并证明了 König 定理及其推论。本节给出该章结果在 Mathlib 中的形式，最后以五行完成@cor:cof-continuum-not-aleph-omega的证明。所有代码均已用 Lean 4 和 Mathlib 验证。

## 序数的共尾度

```lean
open Cardinal Ordinal

example : Ordinal.cof 0 = 0 := cof_zero
example (α : Ordinal) : (α + 1).cof = 1 := cof_add_one α
example : Ordinal.cof ω = ℵ₀ := cof_omega0
example (α : Ordinal) : α.cof ≤ α.card := cof_le_card α

theorem cof_aleph_omega : (ℵ_ ω).ord.cof = ℵ₀ := by
  rw [ord_aleph, cof_omega isSuccLimit_omega0, cof_omega0]
```

在 Mathlib 中，`Ordinal.cof α`是一个基数，而不是序数：它是`α`的一个共尾子集的最小大小。由@prop:cof-cof-cof可知，这与@def:cof-cofinality是同一回事。四个例子给出了$0$、一个后继基数和$\omega$的共尾度，以及上界$\operatorname{cf} \alpha \le |\alpha|$。在定理中，`ord_aleph`将`(ℵ_ ω).ord`化为初始序数$\omega_\omega$，而`cof_omega`说明对极限序数$\alpha$有$\operatorname{cf} \omega_\alpha = \operatorname{cf} \alpha$。这就是@prop:cof-aleph-omega。

## 正则基数

```lean
open Cardinal

example : Cardinal.IsRegular ℵ₀ := isRegular_aleph0
example : (ℵ_ 1).IsRegular := isRegular_aleph_one
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : (Order.succ κ).IsRegular :=
  isRegular_succ h
```

`Cardinal.IsRegular κ`说明$\kappa$是无限基数，且$\kappa \le \operatorname{cf} \kappa$，正如@def:cof-regular所述。第三个例子是@thm:cof-successor-regular：`Order.succ κ`是$\kappa$之上最小的基数，即后继基数$\kappa^+$。

## König 定理

```lean
open Cardinal

example {ι : Type} (κ μ : ι → Cardinal) (h : ∀ i, κ i < μ i) :
    Cardinal.sum κ < Cardinal.prod μ :=
  sum_lt_prod κ μ h

example (κ : Cardinal) : κ < 2 ^ κ := cantor κ
```

第一个例子是@thm:cof-konig，其中`Cardinal.sum`和`Cardinal.prod`是基数族的和与积（@def:crd-family-sum）。第二个例子是康托尔定理，@prop:cof-cantor-special从 König 定理推出它。

## 推论

```lean
open Cardinal

example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ < κ ^ κ.ord.cof :=
  lt_power_cof_ord h

example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ < ((2 : Cardinal) ^ κ).ord.cof :=
  lt_cof_ord_power h one_lt_two
```

第一个例子是@thm:cof-power-cof。Mathlib 取初始序数`κ.ord`的共尾度，因为`cof`只在序数上定义。第二个例子是对$2^\kappa$的@cor:cof-cof-power：$2^\kappa$的共尾度大于$\kappa$。

## 连续统不是阿列夫-ω

```lean
open Cardinal

theorem continuum_ne_aleph_omega : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ ω := by
  intro h
  have key := lt_cof_ord_power (a := ℵ₀) (b := 2) le_rfl one_lt_two
  rw [h, cof_aleph_omega] at key
  exact lt_irrefl _ key
```

这是@cor:cof-continuum-not-aleph-omega，证明就是第 8.4 节的证明。假设$2^{\aleph_0} = \aleph_\omega$。König 定理的推论给出$\aleph_0 < \operatorname{cf} 2^{\aleph_0}$。重写把右边化为$\operatorname{cf} \aleph_\omega$，再由第一个列表中的定理`cof_aleph_omega`化为$\aleph_0$。于是得到$\aleph_0 < \aleph_0$，而这是假的。
