---
title: Lean 中的量词
---

在@sec:lean中，一个$p \wedge q$的证明是一对，而一个$p \Rightarrow q$的证明是一台机器，它能将一个$p$的证明转化为一个$q$的证明。量词也遵循同样的思想。一个“对所有”的证明是一台机器，它接受一个对象并返回关于该对象的证明。一个“存在”的证明是一对：一个见证对象及其关于该见证对象的证明。本节以简洁的Lean代码展示这两种情况。与之前一样，这些代码是为阅读而设计的。你可以将其输入到网页编辑器中，观察Lean如何接受它们。

## 对所有是函数

在 Lean 中，$\forall n \in \mathbb{N}, \; P(n)$写作`∀ n : ℕ, P n`。Lean 写作`P n`时，用空格代替$P(n)$；冒号说明该字母属于哪个类型。你输入`∀`为`\forall`，输入`ℕ`为`\N`。下面是一个带证明的命题：

```lean
example : ∀ n : ℕ, n + 0 = n := fun n => rfl
```

证明`fun n => rfl`是一个函数。给定自然数`n`，它通过计算返回`rfl`，即`n + 0 = n`的证明。这就是含“对所有”的命题@sec:for-all-there-exists的证明：任取一个`n`，并证明它满足该命题。在 Lean 中，任意对象就是函数的输入。@fig:quant-lean-forall把`∀ n, P n`的证明`h`画成一台机器，它把每个数送到一个证明。

::: figure fig:quant-lean-forall {fig=f1-lean-forall width=0.75}
$\forall n, \; P\,n$的证明`h`是一个函数：它把每个自然数$n$送到$P\,n$的一个证明。$\exists n, \; n \cdot n = 49$的证明由一个见证值 7 和一份证明该见证值成立的材料组成。
:::

要使用“对所有”的证明，就将其应用于一个对象，就像将函数应用于一个数一样。如果`h`证明`∀ n : ℕ, 0 < n + 1`，那么`h 5`证明`0 < 5 + 1`：

```lean
example (h : ∀ n : ℕ, 0 < n + 1) : 0 < 5 + 1 := h 5
```

## 存在一对

`∃ n : ℕ, P n`的证明是一对尖括号：先是被选出的对象（见证值），然后是证明该对象具有该性质的证明。

```lean
example : ∃ n : ℕ, n * n = 49 := ⟨7, rfl⟩
```

证人是 7，且`rfl`通过计算证明了`7 * 7 = 49`。要使用“存在”的证明`h`，需将该对拆开。第`let ⟨n, hn⟩ := h`行给证人赋予名称`n`，并为其证明赋予名称`hn`。你对`n`一无所知，除了`hn`所陈述的内容。以下是@prop:exists-forall-implies-forall-exists在 Lean 中的表达，用于定义一个关于两个域`α`和`β`的二元谓词`P`：

```lean
theorem exists_forall_imp {α β : Type} (P : α → β → Prop)
    (h : ∃ y, ∀ x, P x y) : ∀ x, ∃ y, P x y :=
  let ⟨y, hy⟩ := h
  fun x => ⟨y, hy x⟩
```

用文字来读它。由`h`得到对象`y`和证明`hy`，即`∀ x, P x y`的证明。现在要证明`∀ x, ∃ y, P x y`，于是对`x`给出一个函数。对每个`x`，它返回对象`y`和证明`hy x`，即`P x y`的证明。对象`y`对每个`x`都相同。这就是开头提到的主卡。

游戏@ex:quant-game-integers也是一条短线。证明者的规则，答案$-x$，是证明中的函数，而`by ring`检验代数$x + (-x) = 0$：

```lean
example : ∀ x : ℤ, ∃ y : ℤ, x + y = 0 := fun x => ⟨-x, by ring⟩
```

## 否定与“非”运算

Mathlib 中有交换律 @sec:negating-quantifiers，其名称为 `not_forall` 和 `not_exists`：

```lean
example (P : ℕ → Prop) : (¬ ∀ n, P n) ↔ ∃ n, ¬ P n := not_forall

example (P : ℕ → Prop) : (¬ ∃ n, P n) ↔ ∀ n, ¬ P n := not_exists
```

对于较长的陈述，Mathlib 提供了一个名为 `push Not` 的战术，它会将每个 `¬` 尽可能深入地推入，每遇到量词时应用交换规则。Mathlib 早期版本将此战术称为 `push_neg`。战术是能够改变目标（即尚需证明的陈述）的命令。单词 `by` 开始一个战术列表。以下是一个证明：并非每一个自然数都小于 5。

```lean
example : ¬ ∀ n : ℕ, n < 5 := by
  push Not
  exact ⟨5, le_refl 5⟩
```

在`push Not`之后，目标是`∃ n, 5 ≤ n`。代码行`exact`给出这一对：对象 5 和证明`le_refl 5`，即`5 ≤ 5`的证明。同样，@ex:quant-game-integers中的第二局变成要证明：对每个整数$x$，不存在整数$y$满足$x + y = 0$：

```lean
example : ¬ ∃ y : ℤ, ∀ x : ℤ, x + y = 0 := by
  push Not
  intro y
  exact ⟨1 - y, by omega⟩
```

在`push Not`之后，目标是`∀ y, ∃ x, x + y ≠ 0`。战术`intro y`取一个任意的`y`。然后`exact`给出怀疑者的答案$x = 1 - y$，而`omega`，一种针对整数线性算术的战术，检验$(1 - y) + y \ne 0$。第三章会进一步介绍战术。

## 恰好一个

Lean 把$\exists! \, x$写作`∃! x`。它的证明由三部分组成：一个对象，一份证明它成立的材料，以及一个函数；这个函数把每一个其他解变成“它等于该对象”的证明。

```lean
example : ∃! x : ℕ, x + 2 = 5 := ⟨3, rfl, fun y hy => by omega⟩
```

这三部分对应@def:unique-existence：对象 3，`3 + 2 = 5`的证明`rfl`，以及对每个满足`hy : y + 2 = 5`的`y`，用`omega`给出的`y = 3`的证明。

::: check chk:quant-lean
1. 用本书的符号写出陈述 `∀ x : ℤ, ∃ y : ℤ, y > x`。它为真吗？
2. `⟨4, rfl⟩ : ∃ n : ℕ, n + n = 8`中的见证是什么？
3. 在`push Not`之后，`¬ ∃ n : ℕ, ∀ m : ℕ, m ≤ n`的目标是什么？
:::
