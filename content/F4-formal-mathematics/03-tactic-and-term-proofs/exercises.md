---
title: 练习
---

::: exercise exr:tac-ten-facts {level=1 lean=true}
把 F1 第一章的每个事实证明两次：一次用策略模式，一次写成不用`by`的项。

```lean
example (p q : Prop) (hp : p) (hq : q) : q ∧ p := sorry
example (p q : Prop) (h : p ∧ q) : p := sorry
example (p q : Prop) (hp : p) : p ∨ q := sorry
example (p q : Prop) (h : p ∨ q) : q ∨ p := sorry
example (p q r : Prop) (h : p → q) (h' : q → r) : p → r := sorry
example (p q : Prop) (h : p → q) (hnq : ¬q) : ¬p := sorry
example (p : Prop) (hp : p) : ¬¬p := sorry
example (p q : Prop) : p ∧ q ↔ q ∧ p := sorry
example (P : ℕ → Prop) (h : ∀ n, P n) : P 5 := sorry
example (P Q : ℕ → Prop) (h : ∃ n, P n ∧ Q n) : ∃ n, Q n := sorry
```
:::

::: exercise exr:tac-read-state {level=1}
这里是一个战术状态。

```text
case succ
k : ℕ
ih : 2 ∣ k * (k + 1)
⊢ 2 ∣ (k + 1) * (k + 1 + 1)
```

（a）哪个策略产生了这个目标，命题是什么？（b）`ih`的类型是什么，它为什么在那里？（c）共有几个目标？（d）`exact ih`在这里起什么作用？
:::

::: exercise exr:tac-intro-apply {level=1 lean=true}
只用`intro`、`apply`和`exact`证明每个命题。然后用`#print`打印该项，并把项的每一部分与一个策略对应起来。

```lean
theorem F4.ex_s (p q r : Prop) : (p → q → r) → (p → q) → p → r := sorry
theorem F4.ex_all (P Q : ℕ → Prop) (h : ∀ n, P n → Q n) (hP : ∀ n, P n) : ∀ n, Q n := sorry
theorem F4.ex_neg (p q : Prop) (h : p → ¬q) : q → ¬p := sorry
```
:::

::: exercise exr:tac-rcases {level=1 lean=true}
用一个`obtain`和几个策略证明每个命题。

```lean
example (P Q : ℕ → Prop) (h : ∃ x, P x ∧ Q x) : ∃ x, Q x ∧ P x := sorry
example (p q r : Prop) (h : (p ∧ q) ∨ (p ∧ r)) : p := sorry
example (h : ∃ n : ℕ, 0 < n ∧ n < 1) : False := sorry
```
:::

::: exercise exr:tac-show-term {level=2 lean=true}
在每个策略块前加上`show_term`，读出它打印的项。对每一项，指出每个策略写了该项的哪一部分。

```lean
example (p q : Prop) (h : p ∧ q) : q ∧ p := by
  obtain ⟨hp, hq⟩ := h
  exact ⟨hq, hp⟩
example (p q : Prop) (hq : q) : p → q := by
  intro _
  exact hq
example (p q : Prop) (h : p ∨ q) (hp : ¬p) : q := by
  rcases h with h1 | h2
  · exact absurd h1 hp
  · exact h2
example (n : ℕ) : n + 0 = n := by
  rfl
example (a b : ℕ) (h : a = b) : b = a := by
  rw [h]
```
:::

::: exercise exr:tac-calc {level=2 lean=true}
用`calc`链证明每个不等式。每一步都单独给出证明。

```lean
example (a b : ℝ) : (a + b) ^ 2 ≤ 2 * (a ^ 2 + b ^ 2) := sorry
example (a b : ℝ) (ha : 0 ≤ a) (h : a ≤ b) : a ^ 3 ≤ b ^ 3 := sorry
```
:::

::: exercise exr:tac-ext {level=2 lean=true}
证明 F1 第五章的命题：交集的原像等于原像的交集。从`ext x`开始，使用`constructor`和`rintro`。

```lean
example (f : ℕ → ℕ) (A B : Set ℕ) : f ⁻¹' (A ∩ B) = f ⁻¹' A ∩ f ⁻¹' B := sorry
```
:::

::: exercise exr:tac-rw-term {level=2 lean=true}
用一个使用`Eq.mpr`和`congrArg`的项证明以下命题，不用任何策略。然后用`rw [h]`证明它，并比较你的项与`show_term`打印的项。

```lean
example (a b : ℕ) (h : a = b) : a * 2 = b * 2 := sorry
```
:::

::: exercise exr:tac-structure {level=2 lean=true}
下面的证明正确，但它没有显示出结构。用聚焦点重写它。然后把它写成一个使用`match`的项。

```lean
example (p q r : Prop) (h : p ∧ (q ∨ r)) : (p ∧ q) ∨ (p ∧ r) := by
  obtain ⟨hp, hq | hr⟩ := h
  left
  exact ⟨hp, hq⟩
  right
  exact ⟨hp, hr⟩
```
:::

::: exercise exr:tac-term-or-tactic {level=2 lean=true}
第一个证明用策略模式写，第二个写成项。对于每个证明，哪种形式更清楚，为什么？

```lean
example (p q r : Prop) : (p ∧ q → r) → p → q → r :=
  fun h hp hq => h ⟨hp, hq⟩
example (P : ℕ → Prop) (h : ∀ n, P n → P (n + 1)) (h0 : P 0) : P 2 := by
  apply h
  apply h
  exact h0
```
:::

::: exercise exr:tac-push-neg {level=3 lean=true}
用`by_contra`和`push Not`证明：若实数$x$对每个$\varepsilon > 0$都不超过$y + \varepsilon$，则它不超过$y$。先像 F1 那样在纸上写出证明。

```lean
example (x y : ℝ) (h : ∀ ε > 0, x ≤ y + ε) : x ≤ y := sorry
```
:::

::: exercise exr:tac-odd-sum {level=3 lean=true}
用数学归纳法证明 F1 第七章中前$n$个奇数之和的公式。像@fig:tac-goal-tree那样画出你证明的目标树。

```lean
theorem F4.odd_sum (n : ℕ) : ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := sorry
```
:::

::: exercise exr:tac-bernoulli {level=3 lean=true}
对$n$用数学归纳法证明 Bernoulli 不等式$1 + nx \le (1 + x)^n$，其中$x \ge -1$。把归纳这一步写成`calc`链。

```lean
theorem F4.bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := sorry
```
:::

::: exercise exr:tac-axioms {level=3 lean=true}
在 Lean 和 Mathlib 中运行 `#print axioms`，针对这五个定理。对每个定理，说明它所使用的公理，并给出该定理的证明为何需要这些公理或不需要这些公理的理由。

```lean
#print axioms Nat.mul_comm
#print axioms Finset.sum_range_succ
#print axioms Nat.exists_infinite_primes
#print axioms funext
#print axioms Set.ext
```
:::

::: exercise exr:tac-diaconescu {level=4 lean=true source=diaconescu1975}
由 Lean 的公理推出排中律，采用 Diaconescu 的论证。对`x : Prop`，设`U x`为`x = True ∨ p`，`V x`为`x = False ∨ p`。这两个命题都对某个`x`成立，所以`Classical.choose`选出使`U u`成立的`u`，以及使`V v`成立的`v`。（a）由这两个事实证明`u ≠ v ∨ p`。（b）证明`p`由`funext`和`propext`推出`U = V`，从而得到`u = v`。（c）得出`p ∨ ¬p`。用`#print axioms`检查你的证明是否用了三条公理。

```lean
theorem F4.em' (p : Prop) : p ∨ ¬p := sorry
```
:::

::: exercise exr:tac-native-decide {level=4 lean=true source=demoura2021}
分别用`native_decide`和`norm_num`证明`Nat.Prime 1000003`，并比较两种证明的`#print axioms`输出。然后尝试`decide`。解释`decide`为何出错，以及内核为何不能自己检查用`native_decide`得到的证明。要接受用`native_decide`得到的证明，你必须信任什么？
:::

::: exercise exr:tac-goal-engine {level=2 compute=true}
`examples/F4/goals`的引擎有策略`Intro`、`Apply`、`Split`和`Exact`。添加一个策略`Assumption`，它用类型为目标命题的假设来关闭第一个目标，没有这样的假设时则失败。用它证明$(p \times q) \to p \to p$，并用`stlc.Check`检查该项。为什么引擎不需要`Assumption`正确的证明？
:::
