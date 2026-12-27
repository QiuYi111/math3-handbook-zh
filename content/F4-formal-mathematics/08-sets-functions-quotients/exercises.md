---
title: 练习
---

::: exercise exr:sfq-membership {level=1 lean=true}
把每个命题证明两次：一次用项或`intro`，另一次在适用时用`decide`或`simp`。

```text
example : (6 : ℕ) ∈ {x : ℕ | x % 3 = 0} := sorry
example : (7 : ℕ) ∉ {x : ℕ | x % 2 = 0} := sorry
example : {x : ℕ | x < 3} ⊆ {x : ℕ | x < 5} := sorry
```
:::

::: exercise exr:sfq-set-identities {level=1 lean=true}
对于集合`s t : Set α`，用`ext`和`rintro`证明`s ∩ (s ∪ t) = s`，不使用`simp`。然后以任何方式证明`(s ∩ t)ᶜ = sᶜ ∪ tᶜ`和`s \ t = s ∩ tᶜ`。
:::

::: exercise exr:sfq-finset-eval {level=1 lean=true}
猜每行代码会打印什么。然后运行它并进行对比。

```text
#eval ({5, 1, 5, 2} : Finset ℕ)
#eval ({5, 1, 5, 2} : Finset ℕ).card
#eval (Finset.range 6).filter (fun n => n % 2 = 1)
#eval ∑ i ∈ Finset.range 4, i ^ 2
#eval (Finset.univ : Finset (Fin 3))
```
:::

::: exercise exr:sfq-image-laws {level=2 lean=true}
证明@thm:sfq-image-preimage的第 5 部分`f '' (s₁ ∩ s₂) ⊆ f '' s₁ ∩ f '' s₂`。然后证明`f '' s ⊆ t ↔ s ⊆ f ⁻¹' t`，并在 Mathlib 中查找它的名称。
:::

::: exercise exr:sfq-interval-images {level=2 lean=true}
证明`(fun x : ℝ => x + 1) '' Set.Icc 0 1 = Set.Icc 1 2`。然后证明`(fun x : ℝ => x ^ 2) '' Set.Icc (-1) 1 = Set.Icc 0 1`。对于第二部分，`y`的输入是`Real.sqrt y`，你需要`Real.sq_sqrt`、`Real.sqrt_nonneg`和`Real.sqrt_le_one`。
:::

::: exercise exr:sfq-comp-injective {level=2 lean=true}
用 Lean 证明 F1 中的@prop:comp-surjective：满射的复合仍是满射。然后证明：当`g ∘ f`是单射时，`f`是单射。再举一个文字描述的例子：其中`g ∘ f`是单射，而`g`不是。
:::

::: exercise exr:sfq-bool-equiv {level=2 lean=true}
构造一个等价`F4.boolFin : Bool ≃ Fin 2`，使它将`false`映射到`0`，并将`true`映射到`1`。对布尔值分情况证明`left_inv`，用`fin_cases`证明`right_inv`。用`#eval`验证`F4.boolFin true`和`F4.boolFin.symm 0`。
:::

::: exercise exr:sfq-odd-sum {level=2 lean=true}
对`n`进行数学归纳，证明`∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2`。
:::

::: exercise exr:sfq-finite-set {level=2 lean=true}
证明集合`{n : ℕ | n ^ 2 < 50}`是有限的。先证明它是`{n : ℕ | n < 8}`的子集，再用`Set.Finite.subset`和`Set.finite_lt_nat`。
:::

::: exercise exr:sfq-subtype-injon {level=2 lean=true}
证明`Set.InjOn (fun x : ℝ => x ^ 2) {x | x ≤ 0}`和`Set.MapsTo (fun x : ℝ => x ^ 2) {x | x ≤ 0} {x | 0 ≤ x}`。然后解释：为什么第一句话不能直接由第8.5节的例子得出，而没有新的证明。
:::

::: exercise exr:sfq-propext {level=2 lean=true}
对`p : Prop`，用`propext`证明`(p ∨ False) = p`，再用`simp`证明一次。用`#print axioms`检验每个证明使用了哪些公理。
:::

::: exercise exr:sfq-mod-add {level=3 lean=true}
依照第8.6节的定义，用`Quotient.lift₂`定义`F4.Mod.add`和`F4.Mod.mul`。用`Int.ModEq.add`和`Int.ModEq.mul`证明它们是良定义的。然后证明`F4.Mod.add (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2`和`F4.Mod.mul (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2`。
:::

::: exercise exr:sfq-frac-add {level=3 lean=true}
依照第8.6节的定义，在`F4.Q`上定义加法`F4.Q.add`，规则为$\frac{a}{b} + \frac{c}{d} = \frac{ad + cb}{bd}$，并证明该加法是良定义的。将此证明与F1中@prop:rat-pair-field-ops的第一部分的证明进行比较。
:::

::: exercise exr:sfq-pigeonhole {level=3 lean=true}
(a) 设`s : Finset ℕ`有 6 个元素。证明`s`中存在`x ≠ y`，使得`(5 : ℤ) ∣ (x : ℤ) - y`。(b) 证明 5 个元素不够：`Finset.range 5`中任意两个不同的元素除以 5 的余数都不同。
:::

::: exercise exr:sfq-parity-equiv {level=3 lean=true}
依照第8.6节的定义，构造一个等价`F4.Mod 2 ≃ Bool`。映射到`Bool`的映射是`fun a => decide (a % 2 = 1)`的提升，其逆映射将`false`映到`0`的等价类，将`true`映到`1`的等价类。用`Quotient.ind`和`Int.emod_two_eq_zero_or_one`处理`left_inv`。
:::

::: exercise exr:sfq-multiset-sum {level=3 lean=true}
(a) 将多重集的元素个数`F4.mlen : Multiset ℕ → ℕ`定义为`List.length`的提升，并证明`F4.mlen [3, 1, 4] = 3`。(b) 说明首个元素`List.head?`在多重集上不是良定义的：给出两个互为排列的列表，它们的首个元素不同。
:::

::: exercise exr:sfq-funext {level=4 source=avigad2024tpil lean=true}
在 Lean 中从`Quot.sound`证明函数外延性，遵循@prop:sfq-funext-from-quot的证明过程。将其表述为`F4.funext'`，用于`f g : (x : α) → β x`，并给出`α : Type`和`β : α → Type`，且不使用`funext`或策略`funext`。用`#print axioms`检查你的证明只使用了`Quot.sound`。
:::

::: exercise exr:sfq-cantor {level=4 source=mathlib2020 lean=true}
证明 F1 中关于类型的@thm:cantor-power-set：没有函数`f : α → Set α`是满射的。使用集合`{a | a ∉ f a}`。然后找到 Mathlib 中的定理，并将其陈述与你的陈述进行比较。
:::
