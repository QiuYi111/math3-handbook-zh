---
title: Lean 中的里程碑
---

本卷的里程碑是定理$2^{\aleph_0} \ne \aleph_\omega$（@cor:cof-continuum-not-aleph-omega）。它依赖于前几章的两个结果：对无穷$\kappa$的$\kappa \cdot \kappa = \kappa$（@thm:crd-hessenberg），以及柯尼希定理（@thm:cof-konig）。Mathlib 证明了这三个结果。

::: theorem thm:stl-milestone (Mathlib 中的里程碑)
Mathlib 证明了以下三个定理。

1. 对每个无穷基数$\kappa$，$\kappa \cdot \kappa = \kappa$。
2. 若对每个$i \in I$都有$\kappa_i < \mu_i$，则$\sum_{i \in I} \kappa_i < \prod_{i \in I} \mu_i$。
3. $2^{\aleph_0} \ne \aleph_\omega$.
:::

::: proof
本节的列表给出了证明：前两个是 Mathlib 的定理`Cardinal.mul_eq_self`和`Cardinal.sum_lt_prod`，第三个是下面的定理`continuum_ne_aleph_omega`。
:::

::: lean thm:stl-milestone
:::

## 一个基数与自身的乘积

```lean
open Cardinal Ordinal

example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ * κ = κ := mul_eq_self h
example (a b : Cardinal) (ha : ℵ₀ ≤ a) (hb : ℵ₀ ≤ b) : a * b = max a b := mul_eq_max ha hb
example (a b : Cardinal) (ha : ℵ₀ ≤ a) : a + b = max a b := add_eq_max ha
```

第一个例子是@thm:stl-milestone的第一部分。Mathlib 如第六章一样，通过定义对的良序来证明它，其余两个例子是该章的推论（@prop:crd-max）。

## 柯尼希定理

```lean
example {ι : Type} (κ μ : ι → Cardinal) (h : ∀ i, κ i < μ i) :
    Cardinal.sum κ < Cardinal.prod μ := sum_lt_prod κ μ h
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ < ((2 : Cardinal) ^ κ).ord.cof :=
  lt_cof_ord_power h one_lt_two
```

第一个例子是@thm:stl-milestone的第2部分。第二个是关于 2 的幂的推论（@cor:cof-cof-power）：$2^\kappa$的共尾数大于$\kappa$。Mathlib 取初始序数`(2 ^ κ).ord`的共尾数，因为`cof`是在序数上定义的。

## 阿列夫 ω 的共尾数

```lean
theorem cof_aleph_omega : (ℵ_ ω).ord.cof = ℵ₀ := by
  rw [ord_aleph, cof_omega isSuccLimit_omega0, cof_omega0]
```

这是@prop:cof-aleph-omega。证明重写了三次。首先，`ord_aleph`把$\aleph_\omega$的初始序数变为$\omega_\omega$。接着，`cof_omega`说明对极限$\alpha$有$\operatorname{cf} \omega_\alpha = \operatorname{cf} \alpha$，而`isSuccLimit_omega0`说明$\omega$是极限。最后，`cof_omega0`说明$\operatorname{cf} \omega = \aleph_0$。

## 连续统不是阿列夫 ω

```lean
theorem continuum_ne_aleph_omega : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ ω := by
  intro h
  have key := lt_cof_ord_power (a := ℵ₀) (b := 2) le_rfl one_lt_two
  rw [h, cof_aleph_omega] at key
  exact lt_irrefl _ key

#print axioms continuum_ne_aleph_omega
```

这是@thm:stl-milestone的第3部分，@fig:stl-milestone-proof展示了其步骤。证明是第8章的逐行推导。

::: figure fig:stl-milestone-proof {fig=f3-stl-milestone-proof width=0.75}
证明$2^{\aleph_0} \ne \aleph_\omega$的 Mathlib 引理链。每个箭头是证明中的一步，标有给出这一步的引理或假设。最后一步得到矛盾。
:::

1. `intro h`假设$2^{\aleph_0} = \aleph_\omega$，记作`h`，并把目标留为`False`。
2. 这一行`have key`把柯尼希定理的推论用于$\kappa = \aleph_0$。它得到$\aleph_0 < \operatorname{cf}(2^{\aleph_0})$。项`le_rfl`证明了$\aleph_0 \le \aleph_0$，而`one_lt_two`证明了$1 < 2$。
3. 用`h`重写，把$2^{\aleph_0}$变成$\aleph_\omega$；用`cof_aleph_omega`重写，把$\operatorname{cf}(\aleph_\omega)$变成$\aleph_0$。现在`key`说明$\aleph_0 < \aleph_0$。
4. `lt_irrefl`指出没有基数小于自身，这完成了证明。

最后一行询问证明用了哪些公理。Lean 列出`propext`、`Classical.choice`和`Quot.sound`。这个证明用了选择公理，就像第8章的证明通过柯尼希定理用到它一样。

::: check chk:stl-milestone
1. `intro h`之后在`continuum_ne_aleph_omega`中的目标是什么？
2. 如果把$\aleph_\omega$替换成$\aleph_{\omega_1}$，证明中哪个引理会改变？证明需要用什么来代替？
3. 为什么`cof_aleph_omega`的证明需要$\omega$是极限这一事实？
:::
