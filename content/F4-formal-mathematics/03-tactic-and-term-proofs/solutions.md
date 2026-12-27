---
title: 答案与解法
---

## 各检查题的答案

::: answer chk:tac-state
1. 共两个：`?left : p`和`?right : q`，它们是`And.intro ?left ?right`的参数。两者都有上下文`p q : Prop`、`hp : p`、`hq : q`，Lean 将它们显示为`case left`和`case right`。
2. 错误。`exact`作用于主目标`p`，而`hq`的类型是`q`。Lean 不会去寻找另一个能让`hq`匹配的目标。
3. 这个命题是`∀ (p q : Prop), p → q → p ∧ q`，证明项是`p`、`q`、`hp`和`hq`的函数。目标的上下文列出了该位置的项可以使用的所有名称，不论类型是什么，所以类型为`Prop`的变量也在其中。
:::

::: answer chk:tac-basic
1. 两个目标`p`和`q`，按此顺序：`apply h`写出`h ?m₁ ?m₂`。
2. 没有。`use 3`留下目标`3 + 2 = 5`，然后尝试`rfl`，后者关闭了目标，因为`3 + 2`计算得到`5`。
3. `obtain ⟨hp, hq⟩ | hr := h`。竖线把`∨`分成两种情况，在左边的情况中，括号把`∧`拆开。
:::

::: answer chk:tac-terms
1. `fun h => Or.inl h.1`.
2. 当期望类型是`∃ n : ℕ, n > 3`时，该项是`Exists.intro x hx`，其中`hx : x > 3`：这是一个证明。当期望类型是`{n : ℕ // n > 3}`时，该项是`Subtype.mk x hx`：这是一个自然数，外加一个证明，说明它大于$3$，这个项的类型属于`Type`。
3. 根据期望的类型。Lean 以`(x + y) / 2`为见证，对照`∃ z, x < z ∧ z < y`来详化括号中的写法。因此第二部分必须有类型`x < (x + y) / 2 ∧ (x + y) / 2 < y`，而第一个`by`块得到它的左半部分。
:::

::: answer chk:tac-translate
1. 哪儿都没用。`assumption`尝试了各个假设，为第一个目标找到了`hp`，为第二个目标找到了`hq`。只有它找到的假设会写进项中。
2. 查找需要时间，而且每次检查文件时，Lean 都会重新查找。这条建议还会给出引理的名称，所以读者能看出这一步的理由。而且以后版本的 Mathlib 可能让查找找到别的引理，或者什么也找不到。
3. 目标`p`和`r`，按此顺序。括号表示`⟨?_, ⟨hq, ?_⟩⟩`。
:::

::: answer chk:tac-rewrite
1. 动机（motive）是`fun _a => f _a = f (2 * a)`，新目标是`f (2 * a) = f (2 * a)`，它由`rfl`关闭。
2. `rw [h]`查找目标中的左侧部分`x`，而目标中没有`x`，因此重写失败并报错。`rw [← h]`将`y`重写为`x`，目标变为`x + 1 = 3`。
3. `a < d`。在`=`步和`≤`步之间出现一个`<`步，就使这条链成为`<`链。
:::

::: answer chk:tac-structure
1. 用`have`时，先陈述事实，再说明其应用：

```lean
example (n : ℕ) (h : 3 ≤ n) : 9 ≤ n ^ 2 := by
  have h' : 3 * 3 ≤ n * n := Nat.mul_le_mul h h
  rw [sq]
  exact h'
```

2. `constructor <;> assumption`在`constructor`所创造的每一个目标上运行`assumption`。在`constructor; assumption`中，`;`仅将两个战术分开，就像一条新线一样，因此`assumption`作用于第一个目标，第二个目标则保持开放。
3. `h : Even ((2 * k + 1) ^ 2)`. 这个模式`rfl`将`2 * k + 1`代入`n`，应用于所有假设和结论中。
:::

::: answer chk:tac-kernel
1. 该策略构建一个项，内核在声明结束时检查它。检查失败后，Lean 在声明处报告错误，该定理不会进入环境。此缺陷导致证明失败，而非产生错误定理。
2. 一个错误项可能具有类型，但却是错误的。项`Trust`是$p \to q \to q$的一个证明，而不是$p \to q \to r$的证明。仅询问项是否具有类型的检查会接受另一个陈述的证明。
3. `#print axioms`列出了证明所使用的所有引理的公理，且一个引理在存在构造性证明的情况下可以使用选择公理。`F4.prime_97`是`decide`的计算过程，但其列表包含`Classical.choice`，这部分来自Mathlib中关于素数的引理。该列表说明了此证明所依赖的内容，并非说明每个命题证明必须依赖的内容。
:::

## 解法

::: solution exr:tac-ten-facts
战术模式：

```lean
example (p q : Prop) (hp : p) (hq : q) : q ∧ p := by
  constructor
  · exact hq
  · exact hp
example (p q : Prop) (h : p ∧ q) : p := by
  obtain ⟨hp, _⟩ := h
  exact hp
example (p q : Prop) (hp : p) : p ∨ q := by
  left
  exact hp
example (p q : Prop) (h : p ∨ q) : q ∨ p := by
  rcases h with hp | hq
  · right
    exact hp
  · left
    exact hq
example (p q r : Prop) (h : p → q) (h' : q → r) : p → r := by
  intro hp
  exact h' (h hp)
example (p q : Prop) (h : p → q) (hnq : ¬q) : ¬p := by
  intro hp
  exact hnq (h hp)
example (p : Prop) (hp : p) : ¬¬p := by
  intro hnp
  exact hnp hp
example (p q : Prop) : p ∧ q ↔ q ∧ p := by
  constructor
  · rintro ⟨hp, hq⟩
    exact ⟨hq, hp⟩
  · rintro ⟨hq, hp⟩
    exact ⟨hp, hq⟩
example (P : ℕ → Prop) (h : ∀ n, P n) : P 5 := by
  exact h 5
example (P Q : ℕ → Prop) (h : ∃ n, P n ∧ Q n) : ∃ n, Q n := by
  obtain ⟨n, _, hq⟩ := h
  exact ⟨n, hq⟩
```

作为项：

```lean
example (p q : Prop) (hp : p) (hq : q) : q ∧ p := ⟨hq, hp⟩
example (p q : Prop) (h : p ∧ q) : p := h.1
example (p q : Prop) (hp : p) : p ∨ q := Or.inl hp
example (p q : Prop) (h : p ∨ q) : q ∨ p := h.elim Or.inr Or.inl
example (p q r : Prop) (h : p → q) (h' : q → r) : p → r := fun hp => h' (h hp)
example (p q : Prop) (h : p → q) (hnq : ¬q) : ¬p := fun hp => hnq (h hp)
example (p : Prop) (hp : p) : ¬¬p := fun hnp => hnp hp
example (p q : Prop) : p ∧ q ↔ q ∧ p :=
  ⟨fun ⟨hp, hq⟩ => ⟨hq, hp⟩, fun ⟨hq, hp⟩ => ⟨hp, hq⟩⟩
example (P : ℕ → Prop) (h : ∀ n, P n) : P 5 := h 5
example (P Q : ℕ → Prop) (h : ∃ n, P n ∧ Q n) : ∃ n, Q n :=
  let ⟨n, _, hq⟩ := h
  ⟨n, hq⟩
```

第四项使用`Or.elim`，但将其他两项的注入顺序调换。在最后一项中，`let`配合一个模式取代了`obtain`。
:::

::: solution exr:tac-read-state
(a) 使用的策略是`induction n with`，出现在情形`succ k ih`中。原命题是`∀ n : ℕ, 2 ∣ n * (n + 1)`，当前目标是`k + 1`下的命题。(b)`ih`的类型是`k`下的命题。它是归纳假设：递归函数的这一步会把`k`下的证明作为参数传入。(c) 只剩一个目标，即情形`succ`。情形`zero`已经结束，或者位于它自己的`induction n with`块中，而 Lean 只显示光标所在块的目标。(d) 这一步失败了。`ih`的类型是关于`k * (k + 1)`的，而目标关于`(k + 1) * (k + 1 + 1)`，且这两个类型不定义相等。证明时先把目标写成和的形式：

```lean
example (n : ℕ) : 2 ∣ n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    have h : (k + 1) * (k + 1 + 1) = k * (k + 1) + 2 * (k + 1) := by ring
    rw [h]
    exact dvd_add ih (dvd_mul_right 2 _)
```
:::

::: solution exr:tac-intro-apply
```lean
theorem F4.ex_s (p q r : Prop) : (p → q → r) → (p → q) → p → r := by
  intro hpqr hpq hp
  apply hpqr
  · exact hp
  · apply hpq
    exact hp
#print F4.ex_s
theorem F4.ex_all (P Q : ℕ → Prop) (h : ∀ n, P n → Q n) (hP : ∀ n, P n) : ∀ n, Q n := by
  intro n
  apply h
  exact hP n
#print F4.ex_all
theorem F4.ex_neg (p q : Prop) (h : p → ¬q) : q → ¬p := by
  intro hq hp
  apply h hp
  exact hq
#print F4.ex_neg
```

```text
theorem F4.ex_s : ∀ (p q r : Prop), (p → q → r) → (p → q) → p → r :=
fun p q r hpqr hpq hp => hpqr hp (hpq hp)
theorem F4.ex_all : ∀ (P Q : ℕ → Prop), (∀ (n : ℕ), P n → Q n) → (∀ (n : ℕ), P n) → ∀ (n : ℕ), Q n :=
fun P Q h hP n => h n (hP n)
theorem F4.ex_neg : ∀ (p q : Prop), (p → ¬q) → q → ¬p :=
fun p q h hq hp => h hp hq
```

在`F4.ex_s`中，`intro`写了`fun hpqr hpq hp =>`，`apply hpqr`写了`hpqr ?_ ?_`，第一个`exact`用`hp`填满了第一个洞，而`apply hpq`用它的`exact`填满了第二个洞，用了`hpq hp`。在`F4.ex_neg`中，目标`¬p`是`p → False`，所以`intro`也取了`hp`，并且`apply h hp`写了`h hp ?_`，其中有一个类型为`q`的洞。
:::

::: solution exr:tac-rcases
```lean
example (P Q : ℕ → Prop) (h : ∃ x, P x ∧ Q x) : ∃ x, Q x ∧ P x := by
  obtain ⟨x, hp, hq⟩ := h
  exact ⟨x, hq, hp⟩
example (p q r : Prop) (h : (p ∧ q) ∨ (p ∧ r)) : p := by
  obtain ⟨hp, _⟩ | ⟨hp, _⟩ := h
  · exact hp
  · exact hp
example (h : ∃ n : ℕ, 0 < n ∧ n < 1) : False := by
  obtain ⟨n, h0, h1⟩ := h
  omega
```

在上一个证明中，`omega`发现没有自然数$n$同时满足$0 < n$和$n < 1$。第 7 章说明了它是怎么做到的。
:::

::: solution exr:tac-show-term
Lean 打印了这五个项。

```text
Try this:
  [apply] exact And.casesOn h fun hp hq => ⟨hq, hp⟩
Try this:
  [apply] exact fun a => hq
Try this:
  [apply] exact Or.casesOn h (fun h1 => absurd h1 hp) fun h2 => h2
Try this:
  [apply] exact Eq.refl (n + 0)
Try this:
  [apply] exact Eq.mpr (id (congrArg (fun _a => b = _a) h)) (Eq.refl b)
```

(1)`obtain`写出`And.casesOn h fun hp hq =>`，`exact`写出这个二元组。(2)`intro _`写出`fun a =>`，其中名字由 Lean 生成；`exact`写出`hq`。(3)`rcases`写出`Or.casesOn h`和这两个函数，每个`exact`写出其中一个函数的主体。(4)`rfl`写出`Eq.refl (n + 0)`：内核接受它，因为`n + 0`化简为`n`。(5)`rw [h]`写出整个项。目标动机是`fun _a => b = _a`；改写后，目标`b = b`由`Eq.refl b`结束。
:::

::: solution exr:tac-calc
```lean
example (a b : ℝ) : (a + b) ^ 2 ≤ 2 * (a ^ 2 + b ^ 2) := by
  calc (a + b) ^ 2 = 2 * (a ^ 2 + b ^ 2) - (a - b) ^ 2 := by ring
    _ ≤ 2 * (a ^ 2 + b ^ 2) := by
      have h := sq_nonneg (a - b)
      linarith
example (a b : ℝ) (ha : 0 ≤ a) (h : a ≤ b) : a ^ 3 ≤ b ^ 3 := by
  have hb : 0 ≤ b := ha.trans h
  calc a ^ 3 = a * a * a := by ring
    _ ≤ b * b * b := by gcongr
    _ = b ^ 3 := by ring
```

在第二个证明中，`gcongr`需要$0 \le b$和$0 \le b \cdot b$才能完成这一步，因为两个不等式相乘只在两个因子都非负时才成立。如果没有`have hb`那一行，它就会留下这两个附加目标。
:::

::: solution exr:tac-ext
```lean
example (f : ℕ → ℕ) (A B : Set ℕ) : f ⁻¹' (A ∩ B) = f ⁻¹' A ∩ f ⁻¹' B := by
  ext x
  constructor
  · rintro ⟨ha, hb⟩
    exact ⟨ha, hb⟩
  · rintro ⟨ha, hb⟩
    exact ⟨ha, hb⟩
```

在`ext x`之后，目标是`x ∈ f ⁻¹' (A ∩ B) ↔ x ∈ f ⁻¹' A ∩ f ⁻¹' B`。两边展开得`f x ∈ A ∧ f x ∈ B`，因此两个方向的证明相同。F1的纸面证明也具有相同的两个方向。
:::

::: solution exr:tac-rw-term
```lean
example (a b : ℕ) (h : a = b) : a * 2 = b * 2 :=
  Eq.mpr (congrArg (fun x => x * 2 = b * 2) h) rfl
example (a b : ℕ) (h : a = b) : a * 2 = b * 2 := by
  show_term rw [h]
```

```text
Try this:
  [apply] exact Eq.mpr (id (congrArg (fun _a => _a * 2 = b * 2) h)) (Eq.refl (b * 2))
```

两个项具有相同的动机，只是变量有另一个名称。项`rw`多了一个`id`，它用`Eq.refl (b * 2)`代替了`rfl`来关闭目标`b * 2 = b * 2`。
:::

::: solution exr:tac-structure
```lean
example (p q r : Prop) (h : p ∧ (q ∨ r)) : (p ∧ q) ∨ (p ∧ r) := by
  obtain ⟨hp, hq | hr⟩ := h
  · left
    exact ⟨hp, hq⟩
  · right
    exact ⟨hp, hr⟩
example (p q r : Prop) (h : p ∧ (q ∨ r)) : (p ∧ q) ∨ (p ∧ r) :=
  match h with
  | ⟨hp, .inl hq⟩ => .inl ⟨hp, hq⟩
  | ⟨hp, .inr hr⟩ => .inr ⟨hp, hr⟩
```

这些点表示`obtain`产生了两个目标，并且每种情况都有一个两行的证明。`match`以模式的形式展示了同样的两种情况。
:::

::: solution exr:tac-term-or-tactic
```lean
example (p q r : Prop) : (p ∧ q → r) → p → q → r := by
  intro h hp hq
  exact h ⟨hp, hq⟩
example (P : ℕ → Prop) (h : ∀ n, P n → P (n + 1)) (h0 : P 0) : P 2 :=
  h 1 (h 0 h0)
```

第一个命题的项更短，它把整个证明写在一行里：先构造数对，再对它应用`h`。第二个命题的项也很短，但读者必须自己找出参数`1`和`0`，它们是`apply`通过统一（unification）找到的。对于这样一长串步骤，策略证明更容易读，因为每一步都显示它的目标。
:::

::: hint exr:tac-push-neg
执行`push Not`之后，假设是`y < x`。对一半的差$(x - y)/2$应用`h`。
:::

::: solution exr:tac-push-neg
在纸上：假设 $x > y$。设 $\varepsilon = (x - y)/2 > 0$。则 $x \le y + (x - y)/2$，所以 $x - y \le (x - y)/2$，而这在 $x - y > 0$时为假。

```lean
example (x y : ℝ) (h : ∀ ε > 0, x ≤ y + ε) : x ≤ y := by
  by_contra hxy
  push Not at hxy
  have h1 := h ((x - y) / 2) (by linarith)
  linarith
```

第一个`linarith`由`hxy`推出$(x - y)/2 > 0$，第二个发现`hxy`与`h1`之间的矛盾。
:::

::: solution exr:tac-odd-sum
```lean
theorem F4.odd_sum (n : ℕ) : ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

这棵树的形状与@fig:tac-goal-tree相同。`induction`产生两个目标。`simp`关闭了`zero`这一情况，此时求和为空。在`succ`这种情况中，重写把目标变成`k ^ 2 + (2 * k + 1) = (k + 1) ^ 2`，然后由`ring`关闭。
:::

::: hint exr:tac-bernoulli
在该步骤中，将归纳假设乘以$1 + x \ge 0$。额外项$k x^2$不是负数。
:::

::: solution exr:tac-bernoulli
```lean
theorem F4.bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := by
  induction n with
  | zero => simp
  | succ k ih =>
    have h1 : 0 ≤ 1 + x := by linarith
    have h2 : 0 ≤ (k : ℝ) * x ^ 2 := by positivity
    calc 1 + ((k + 1 : ℕ) : ℝ) * x ≤ (1 + k * x) * (1 + x) := by
          push_cast
          nlinarith
      _ ≤ (1 + x) ^ k * (1 + x) := by gcongr
      _ = (1 + x) ^ (k + 1) := by ring
```

第一步是$1 + (k+1)x \le 1 + (k+1)x + kx^2 = (1 + kx)(1 + x)$。`push_cast`在`ℝ`中把`k + 1`的类型转换变成`k + 1`，`nlinarith`使用`h2`。第二步是把`ih`乘以$1 + x$，`gcongr`为附加目标使用`h1`。
:::

::: solution exr:tac-axioms
```lean
#print axioms Nat.mul_comm
#print axioms Finset.sum_range_succ
#print axioms Nat.exists_infinite_primes
#print axioms funext
#print axioms Set.ext
```

```text
'Nat.mul_comm' does not depend on any axioms
'Finset.sum_range_succ' depends on axioms: [propext, Classical.choice, Quot.sound]
'Nat.exists_infinite_primes' depends on axioms: [propext, Classical.choice, Quot.sound]
'funext' depends on axioms: [Quot.sound]
'Set.ext' depends on axioms: [propext, Quot.sound]
```

`Nat.mul_comm` 是从定义出发的归纳法证明，因此不需要公理。`funext` 是 Lean 中的一个定理，由 `Quot.sound` 证明得出：一个函数与其值相等的类是相同的。`Set.ext` 使用 `funext` 处理谓词，使用 `propext` 使两个等价命题相等。其余两个证明使用了 Mathlib 中的引理，这些引理在证明过程中涉及 `Classical.choice`。每个证明在不使用选择公理的情况下都存在，但 `#print axioms` 表明了这些证明所依赖的内容，如 @chk:tac-kernel 所示。
:::

::: hint exr:tac-diaconescu
对于 (a)，拆开`U u`和`V v`。如果`u = True`且`v = False`，则`u ≠ v`。在其他各种情况下，`p`都成立。对于 (b)，在`U = V`之后，`Classical.choose`的两个项只在证明上不同，而同一个命题的两个证明是相等的。
:::

::: solution exr:tac-diaconescu
```lean
theorem F4.em' (p : Prop) : p ∨ ¬p := by
  let U (x : Prop) : Prop := x = True ∨ p
  let V (x : Prop) : Prop := x = False ∨ p
  have exU : ∃ x, U x := ⟨True, Or.inl rfl⟩
  have exV : ∃ x, V x := ⟨False, Or.inl rfl⟩
  have u_def : U (Classical.choose exU) := Classical.choose_spec exU
  have v_def : V (Classical.choose exV) := Classical.choose_spec exV
  have not_uv_or_p : Classical.choose exU ≠ Classical.choose exV ∨ p := by
    rcases u_def with hut | hp
    · rcases v_def with hvf | hp
      · left
        rw [hut, hvf]
        exact true_ne_false
      · exact Or.inr hp
    · exact Or.inr hp
  have p_implies_uv : p → Classical.choose exU = Classical.choose exV := by
    intro hp
    have hpred : U = V := by
      funext x
      exact propext ⟨fun _ => Or.inr hp, fun _ => Or.inr hp⟩
    have h₀ : ∀ eU eV, @Classical.choose _ U eU = @Classical.choose _ V eV := by
      rw [hpred]
      intros
      rfl
    exact h₀ _ _
  rcases not_uv_or_p with hne | hp
  · exact Or.inr (fun hp => hne (p_implies_uv hp))
  · exact Or.inl hp
#print axioms F4.em'
```

```text
'F4.em'' depends on axioms: [propext, Classical.choice, Quot.sound]
```

在 (b) 中，`rw [hpred]`在命题`h₀`中把`U`变成`V`，该命题关于任意两个证明`eU`和`eV`。之后，两边都是对`V`应用`Classical.choose`，所用的两个证明都是对`∃ x, V x`的证明，而`rfl`利用证明的定义相等来证明目标。对于 (c)：如果`u ≠ v`，那么`p`不成立，因为`p`可以推出`u = v`。Lean 自己对`Classical.em`的证明也采用同样的思路。
:::

::: solution exr:tac-native-decide
```lean
theorem F4.prime_nd : Nat.Prime 1000003 := by native_decide
theorem F4.prime_nn : Nat.Prime 1000003 := by norm_num
#print axioms F4.prime_nd
#print axioms F4.prime_nn
```

```text
'F4.prime_nd' depends on axioms: [propext, Classical.choice, Quot.sound, F4.prime_nd._native.native_decide.ax_1_1]
'F4.prime_nn' depends on axioms: [propext, Classical.choice, Quot.sound]
```

用`decide`时，Lean停止：

```text
error: maximum recursion depth has been reached
use `set_option maxRecDepth <num>` to increase limit
use `set_option diagnostics true` to get diagnostic information
```

`decide`请内核依据其定义相等规则，将素性测试简化为`true`。该测试一项项尝试多个除数。每一步对内核而言都较慢，且递归深度超出限制。`native_decide`将该测试编译为机器代码并运行它。内核无法验证该运行过程：它只能看到一个新公理，即此处的`F4.prime_nd._native.native_decide.ax_1_1`，该公理说明测试得出`true`。要接受此证明，你必须信任Lean的编译器、其调用的代码以及计算机本身。`norm_num`从Mathlib中的引理和若干算术步骤构建出证明，而内核会验证其中所有内容。因此，它的证明列表仅包含三个通常的公理。
:::

::: solution exr:tac-goal-engine
该策略从最后一条假设开始，依次向前搜索，正如Lean的`assumption`所做。

```go file=examples/F4/goals/goals.go region=assumption
// Assumption closes the first goal with a hypothesis whose type is the
// target. It searches the context from the last hypothesis to the first.
func (s *State) Assumption() error {
    g, err := s.first()
    if err != nil {
        return err
    }
    for i := len(g.Hyps) - 1; i >= 0; i-- {
        if stlc.Equal(g.Hyps[i].Type, g.Target) {
            s.fill[g.Hole] = stlc.Var(g.Hyps[i].Name)
            s.Goals = s.Goals[1:]
            return nil
        }
    }
    return fmt.Errorf("assumption: no hypothesis has type %s", g.Target)
}
```

```go file=examples/F4/goals/goals_test.go region=assumption-run
target := stlc.Arrow(stlc.Prod(p, q), stlc.Arrow(p, p))
s := Start(target)
s.Intro("h")
s.Intro("hp")
err := s.Assumption()
term, _ := s.Term()
a, _ := stlc.Check(stlc.Context{}, term)
fmt.Println(err, Show(term), stlc.Equal(a, target))
```

```text
<nil> fun h => fun hp => hp true
```

引擎不需要证明`Assumption`是正确的，因为最后一步会用`stlc.Check`来检验该表达式。如果`Assumption`在空位中填错了名称，检验就会失败或产生另一种类型，就像测试`trust`中的@sec:tac-kernel所示。
:::
