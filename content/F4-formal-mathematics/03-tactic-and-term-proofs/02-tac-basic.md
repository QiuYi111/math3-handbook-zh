---
title: 基本策略
---

本书证明中大约有二十个策略承担了大部分工作。本节按逻辑规则的顺序，分组介绍这些策略。对每个策略，本节都给出目标的变化，以及该策略写下的那部分项。这些项来自`show_term`，第 3.4 节会解释它；这里只需能读懂它们就够了。

## intro、exact 与 apply

目标$p \to r$要求一个函数。策略`intro hp`开始构造它：它写下`fun hp => ?m`，并把`hp : p`加入上下文，于是新目标是`r`。当`t`的类型就是目标类型时，策略`exact t`用项`t`关闭目标。策略`apply f`从后往前推理：当`f : q → r`成立且目标是`r`时，它写下`f ?m`，并留下目标`q`，作为参数。

```lean
theorem F4.imp_trans (p q r : Prop) (hpq : p → q) (hqr : q → r) : p → r := by
  intro hp
  apply hqr
  apply hpq
  exact hp
```

`intro hp`之后和`apply hqr`之后的目标如下；@fig:tac-intro-apply展示了变化。

```text
p q r : Prop
hpq : p → q
hqr : q → r
hp : p
⊢ r
p q r : Prop
hpq : p → q
hqr : q → r
hp : p
⊢ q
```

::: figure fig:tac-intro-apply {fig=f4-tac-intro-apply width=1.0}
`intro hp`和`apply hqr`之前与之后的目标，未显示变量`p q r : Prop`。`intro`把箭头左侧移入上下文。`apply hqr`把`hqr : q → r`的末尾`r`与目标匹配，并留下前提`q`作为新目标。
:::

应用`apply hpq`之后，目标是`p`，`exact hp`关闭它。这个项为每个`intro`都有一个`fun`，并为每个`apply`都有一个应用：

```lean
#print F4.imp_trans
```

```text
theorem F4.imp_trans : ∀ (p q r : Prop), (p → q) → (q → r) → p → r :=
fun p q r hpq hqr hp => hqr (hpq hp)
```

当`f`有多个前提时，`apply f`会为每个无法从目标中找到的前提留下一个目标。所以，`apply`就是 F1 中的规则：“要证明$r$，只需证明以$r$结尾的定理的前提”。策略`intro`也适用于目标`∀ x, P x`，因为它也是函数类型：`intro x`引入一个新变量`x`，并留下目标`P x`。它可以一次取多个名字，例如`intro x hx`。

## constructor、refine 与 use

策略`constructor`应用目标类型中匹配的第一个构造函数，并为每个参数留下一个目标。在`p ∧ q`上它写出`And.intro ?left ?right`，如第3.1节所述。在`p ↔ q`上它写出`Iff.intro`，并留下两个方向。

策略`refine t`就是带空缺的`exact t`：`t`中的每个`?_`都变成一个目标。因此，`refine ⟨?_, ?_⟩`对`p ∧ q`所做的，就是`constructor`所做的，并给这些目标命名为`refine_1`和`refine_2`。用`refine`，你可以给出项的一部分，留下其余部分。

策略 `use w` 用见证者 `w` 证明目标 `∃ x, P x`。它留下目标 `P w`，但首先尝试用 `rfl` 关闭该目标。此处目标 `7 * 7 = 49` 立即被关闭：

```lean
example : ∃ n : ℕ, n * n = 49 := by
  use 7
```

该项为`Exists.intro 7 (Eq.refl (7 * 7))`：见证者，且证明`7 * 7`等于自身，此证明成立是因为`7 * 7`计算结果为`49`。

## 拆解假设：obtain 与 rcases

假设`h : ∃ x, P x ∧ (Q x ∨ R x)`包含三部分：一个见证、一个`P x`的证明，以及一个`∨`的证明。策略`obtain`配合一个模式，可在一行中把它拆开。模式`⟨x, hp, hq | hr⟩`给各部分命名，竖线把`∨`分成两种情况。

```lean
example (P Q R : ℕ → Prop) (h : ∃ x, P x ∧ (Q x ∨ R x)) :
    ∃ x, P x ∧ (R x ∨ Q x) := by
  obtain ⟨x, hp, hq | hr⟩ := h
  · exact ⟨x, hp, Or.inr hq⟩
  · exact ⟨x, hp, Or.inl hr⟩
```

执行`obtain`之后，有两个目标，分别对应`∨`的两侧，如@fig:tac-rcases-pattern所示：

```text
case inl
P Q R : ℕ → Prop
x : ℕ
hp : P x
hq : Q x
⊢ ∃ x, P x ∧ (R x ∨ Q x)

case inr
P Q R : ℕ → Prop
x : ℕ
hp : P x
hr : R x
⊢ ∃ x, P x ∧ (R x ∨ Q x)
```

::: figure fig:tac-rcases-pattern {fig=f4-tac-rcases-pattern width=1.0}
模式`⟨x, hp, hq | hr⟩`如何拆开`h : ∃ x, P x ∧ (Q x ∨ R x)`。括号把`∃`和`∧`分成三部分，并给它们命名。竖线把`∨`分成两个目标`inl`和`inr`，二者只在最后一个假设上不同。
:::

这个项使用了这三种类型的消去规则，一层套一层：

```text
Try this:
  [apply] exact Exists.casesOn h fun x h =>
    And.casesOn h fun hp right =>
      Or.casesOn right (fun hq => Exists.intro x ⟨hp, Or.inr hq⟩) fun hr => Exists.intro x ⟨hp, Or.inl hr⟩
```

策略`rcases h with ⟨x, hp, hq | hr⟩`与`obtain`那一行相同。形式`obtain ⟨x, hx⟩ := t`也会拆开一个尚不是假设的项`t`，例如一个有参数的引理应用。

## left、right 与 exfalso

在目标`p ∨ q`上，策略`left`选择左边，`right`选择右边。它们分别写下`Or.inl ?m`和`Or.inr ?m`。在任何目标上，`exfalso`都把目标改为`False`：它写下`False.elim ?m`，因为`False`的证明可以证明任何命题。

```lean
example (p q : Prop) (hq : q) : p ∨ q := by
  right
  exact hq
example (p q : Prop) (hp : p) (hnp : ¬p) : q := by
  exfalso
  exact hnp hp
```

这两个项是`Or.inr hq`和`False.elim (hnp hp)`。在第二个证明中，`hnp : ¬p`是一个从`p`的证明到`False`的证明的函数，所以`hnp hp : False`。

## by_contra 与 push Not

策略`by_contra h`开始用反证法证明：它把目标的否定作为`h`加入，并把目标改为`False`。这里要证明：对每个正数$\varepsilon$，都有一个不超过$0$的数。

```lean
example (x : ℝ) (h : ∀ ε > 0, x ≤ ε) : x ≤ 0 := by
  by_contra hx
  push Not at hx
  have h2 := h (x / 2) (by linarith)
  linarith
```

在`by_contra hx`之后，该假设为`hx : ¬x ≤ 0`。策略`push Not at hx`通过否定规则F1将否定推向内部，并得到`hx : 0 < x`：

```text
x : ℝ
h : ∀ ε > 0, x ≤ ε
hx : ¬x ≤ 0
⊢ False
x : ℝ
h : ∀ ε > 0, x ≤ ε
hx : 0 < x
⊢ False
```

然后`h2 : x ≤ x / 2`由`h`在$\varepsilon = x/2$时得到，而`linarith`找到它与$0 < x$的矛盾。

`by_contra`的项是`Classical.byContradiction fun hx => ?m`，或者，当命题有判定过程时，是`Decidable.byContradiction`；这里`ℝ`上的序关系有判定过程，由经典逻辑保证。这个证明其余部分的项很长。`show_term`为它打印了 200 行，其中几乎全是`linarith`和`ring`所找到的步骤。一个简短的策略可以代表一个很长的项。

## specialize、have 与 show

策略`specialize h a`把假设`h : ∀ x, P x`替换为`h : P a`。它不写入新的项：在最终的项中，证明用到`h`的地方仍然是`h a`。

```lean
example (f : ℕ → ℕ) (h : ∀ n, f n = n + 1) : f 2 = 3 := by
  specialize h 2
  exact h
```

在`specialize h 2`之后，假设是`h : f 2 = 2 + 1`，而`exact h`关闭了目标`f 2 = 3`，因为`2 + 1`化简为`3`。该项是`h 2`。

策略`have h : A := t`添加一个假设`h : A`，其证明为`t`；策略`have h : A := by tac`则添加一个带有策略证明的假设。策略`show B`将目标更改为`B`，该目标必须与当前目标在计算上等价。这是一项供读者检查的验证，当`B`与目标不一致时会失败：

```lean
example (a b : ℕ) (h1 : a ≤ b) (h2 : b ≤ a + 0) : a = b := by
  have h3 : b ≤ a := by simpa using h2
  show a = b
  omega
```

用`show b = a`代替`show a = b`，Lean 就会停下来：

```text
error: `show` tactic failed, pattern
  b = a
is not definitionally equal to target
  a = b
```

## cases 与 induction

策略`cases n`按类型`n`的构造子分情况讨论。对自然数，情况是`zero`和`succ k`。策略`induction n`做同样的事，并在情况`succ`中加入归纳假设。它的项是对@sec:typ-recursion的递归器的应用；`#print`展示`Nat.recAux`，这是`Nat.rec`的一种形式。在形式`induction n with`中，每一行写一个情况及其变量：

```lean
theorem F4.lt_two_pow (n : ℕ) : n < 2 ^ n := by
  induction n with
  | zero => norm_num
  | succ k ih =>
    rw [pow_succ]
    omega
```

在`succ`的情况下，改写前后的目标是：

```text
case succ
k : ℕ
ih : k < 2 ^ k
⊢ k + 1 < 2 ^ (k + 1)
case succ
k : ℕ
ih : k < 2 ^ k
⊢ k + 1 < 2 ^ k * 2
```

引理`pow_succ`指出$a^{n+1} = a^n \cdot a$。重写之后，`omega`将`2 ^ k`视为一个未知量$y$。由$k < y$得到$k + 1 \le y$，而$y \ge 1$给出$k + 1 < 2y$。策略`cases`适用于任何归纳类型以及假设：`cases h`对`h : p ∨ q`产生两种情况`inl`和`inr`。

## 策略及其对应项

下表列出本节各策略及每个策略写出的项的片段。`?m`是一个新目标。

| 策略 | 之前的目标 | 项中片段 |
| --- | --- | --- |
| `intro h` | `A → B` | `fun h => ?m` |
| `exact t` | `A` | `t` |
| `apply f` | `B`，且`f : A → B` | `f ?m` |
| `constructor` | `A ∧ B` | `And.intro ?left ?right` |
| `refine ⟨?_, ?_⟩` | `A ∧ B` | `⟨?m₁, ?m₂⟩` |
| `use w` | `∃ x, P x` | `Exists.intro w ?m` |
| `obtain ⟨x, hx⟩ := h` | 任意 | `Exists.casesOn h fun x hx => ?m` |
| `left`, `right` | `A ∨ B` | `Or.inl ?m`, `Or.inr ?m` |
| `exfalso` | 任意 | `False.elim ?m` |
| `by_contra h` | `A` | `byContradiction fun h => ?m` |
| `specialize h a` | 任意 | 用`h a`替换`h` |
| `induction n` | `P n` | `Nat.rec`的应用 |

策略`rw`和`calc`见第3.5节；搜索类策略（如`simp`、`linarith`和`omega`）见第7章。

::: check chk:tac-basic
1. 在`apply h`之后，当`h : p → q → r`且目标是`r`时，还剩哪些目标？
2. 目标是`∃ n : ℕ, n + 2 = 5`。`use 3`之后剩什么？
3. 写出一个`obtain`模式，把`h : (p ∧ q) ∨ r`分成两种情况。
:::
