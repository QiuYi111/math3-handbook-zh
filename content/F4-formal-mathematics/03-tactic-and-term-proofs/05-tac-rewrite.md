---
title: 相等与重写
---

计算的大多数步骤都是用一个等于原项的新项来替换原项。在Lean中，这些步骤称为重写，由`rw`完成。本节开启这一主题：它说明等式是第二章中的归纳类型，而重写正是其消去规则的一种应用。

## 类型 Eq

`a = b`这个命题属于`Eq a b`类型。Lean将其定义为一个具有一个构造函数的归纳类型：

```lean
#print Eq
```

```text
inductive Eq.{u_1} : {α : Sort u_1} → α → α → Prop
number of parameters: 2
constructors:
Eq.refl : ∀ {α : Sort u_1} (a : α), a = a
```

构造函数`Eq.refl a`证明了`a = a`，除此之外再无其他。因此，唯一能构建等式证明的方法是`rfl`，仅在计算@sec:typ-defeq时有所不同：`rfl : 2 + 2 = 4`成立是因为`2 + 2`化简为`4`。每一个通过引理或`ring`证明的等式，在本质上都是由`rfl`和消去规则构造出的项。

消去规则说明如何使用`a = b`的证明。用语言来说：如果`a`具有某种性质，且`a = b`也具有该性质，则`b`也具有该性质。这是F1所称的“等量代换”规则。Lean提供了多种形式。`rw`所使用的是`Eq.mpr`，结合`congrArg`：

```lean
#check @Eq.mpr
#check @congrArg
```

```text
@Eq.mpr : {α β : Sort u_1} → α = β → β → α
@congrArg : ∀ {α : Sort u_1} {β : Sort u_2} {a₁ a₂ : α} (f : α → β), a₁ = a₂ → f a₁ = f a₂
```

`congrArg f h` 将 `h : a₁ = a₂` 转化为 `f a₁ = f a₂`：相同的输入产生相同的输出。`Eq.mpr` 接受一个在两种类型 `α = β` 之间的方程，并将 `β` 中的一项转化为 `α` 中的一项。通过 `α` 和 `β` 的陈述，它可以将新陈述的证明转化为旧陈述的证明。

## 什么建筑建造

取目标 `a + 1 = b + 1` 与 `h : a = b`。策略 `rw [h]` 将目标中的每一个 `a` 替换为 `b`。此时目标变为 `b + 1 = b + 1`，而 `rw` 用 `rfl` 关闭它，该操作在每次重写后尝试。`show_term` 显示了该项：

```lean
example (a b : ℕ) (h : a = b) : a + 1 = b + 1 := by
  show_term rw [h]
```

```text
Try this:
  [apply] exact Eq.mpr (id (congrArg (fun _a => _a + 1 = b + 1) h)) (Eq.refl (b + 1))
```

从内部读取术语。函数`fun _a => _a + 1 = b + 1`是带有`a`位置空缺的目标，它是重写的动机。`congrArg`将其应用于`h`，从而得到`(a + 1 = b + 1) = (b + 1 = b + 1)`的证明。`id`没有任何改变。然后`Eq.mpr`将新目标的证明`Eq.refl (b + 1)`转化为旧目标的证明。@fig:tac-rewrite展示了这些步骤。

::: figure fig:tac-rewrite {fig=f4-tac-rewrite width=1.0}
`rw [h]`对`h : a = b`做了什么。通过抽象`a`，目标被变成动机，动机应用于`b`后得到新目标，`rfl`将其关闭。在项中，动机的`congrArg`与`h`构成一个等式，表示旧目标与新目标相等。然后`Eq.mpr`把新目标的证明变成旧目标的证明。
:::

::: proposition prop:tac-rw-is-eq-rec (重写是等式消去子的使用。) {lean="none: a fact about the terms that a tactic builds; the show_term run above shows one case"}
设`h : a = b`，目标为`P a`，其中`P`是将每个`a`抽象后的目标。则`rw [h]`将目标变为`P b`，它在旧目标位置上放入的项是`Eq.mpr (congrArg P h) ?new`，其中`?new : P b`是新的目标。通过`rw [← h]`，`a`与`b`的角色互换。
:::

::: proof
`congrArg P h`具有类型`P a = P b`，而`Eq.mpr`在此方程的作用下，将一个`P b`类型的项转化为一个`P a`类型的项。因此，该项具有旧目标的类型，其一个空位即为新目标。`Eq.mpr`本身由`▸`定义，三角形表示归纳类型`Eq`的归纳子程序`Eq.rec`的应用。对于`rw [← h]`，该战术使用方程`h.symm : b = a`替代`h`。
:::

你可以手写相同的项。以变量`P`作为动机时，该项无需`id`：

```lean
theorem F4.rw_term (P : ℕ → Prop) (a b : ℕ) (h : a = b) (hb : P b) : P a :=
  Eq.mpr (congrArg P h) hb
```

重写列表是一系列这些术语的链条，每个术语对应一个等式。箭头`←`将一个等式从右到左使用：

```lean
example (a b c : ℕ) (h1 : a = b) (h2 : c = b) : a = c := by
  rw [h1, ← h2]
```

在`rw [h1]`之后，目标是`b = c`。在`rw [← h2]`之后，每个`b`都被替换为`c`，因此目标变为`c = c`，而`rfl`将其关闭。当等式左边在目标中未出现时，重写操作会失败。它还会在所有出现左边表达式的地方进行替换，这可能多于你期望的次数。`nth_rw`和`conv`用于选择具体位置，当这很重要时。

## 相等函数与相等集合

两个函数在每一点都相等时称为相等。这称为「函数扩展性」法则，而战术 `funext x` 就应用了该法则：它将目标 `f = g` 变为 `f x = g x`，引入一个新的变量 `x`。

```lean
example : (fun x : ℕ => x + 0) = (fun x => x) := by
  funext x
  rfl
```

在 Lean 4 中，函数扩展性是一个定理，`funext`。它由第 3.7 节的公理 `Quot.sound`证明得出。在第 2 章的类型理论中，若不引入任何公理，则无法证明该定理。

对于集合，策略`ext x`也做同样的事：两个集合相等当且仅当它们有相同的元素。它将`A = B`转化为`x ∈ A ↔ x ∈ B`，这是通过“一个集合中的每个元素都是另一个集合的元素”来证明F1的。

```lean
example (A B : Set ℕ) : A ∩ B = B ∩ A := by
  ext x
  constructor
  · rintro ⟨ha, hb⟩
    exact ⟨hb, ha⟩
  · rintro ⟨hb, ha⟩
    exact ⟨ha, hb⟩
```

在`ext x`之后，目标是：

```text
A B : Set ℕ
x : ℕ
⊢ x ∈ A ∩ B ↔ x ∈ B ∩ A
```

策略`rintro`是`intro`后接`rcases`，在新假设下：`x ∈ A ∩ B`是一对，因此模式`⟨ha, hb⟩`命名其两个部分。策略`ext`适用于Mathlib中具有扩展性引理的任意类型：函数、集合、对、矩阵、线性映射。

策略`congr`方向相反。它将目标`f x = f y`转化为`x = y`，通过`congrArg`实现。以数字为例，它会向下移动相应层级：

```lean
example (f : ℕ → ℕ) (a b : ℕ) (h : a = b) : f (a + 1) = f (b + 1) := by
  congr 1
  rw [h]
```

在`congr 1`之后，目标是`a + 1 = b + 1`。一个裸露的`congr`进一步推进到`a = b`，并以假设`h`结束。在函数不相同时要注意`congr`：从`f x = g y`可使目标变为`f = g`和`x = y`，而前者在方程成立时可能为假。

## 链条与计算

纸上计算是一条链$a = b \le c = d$，每一步都有其理由。在Lean中，同样的链条是一个`calc`块。每行都给出下一个项、关系以及该步骤的证明：

```lean
example (a b : ℝ) : 2 * a * b ≤ a ^ 2 + b ^ 2 := by
  calc 2 * a * b = 2 * a * b + 0 := by ring
    _ ≤ 2 * a * b + (a - b) ^ 2 := by gcongr; positivity
    _ = a ^ 2 + b ^ 2 := by ring
```

行首的`_`代表该行之前的右边部分。莱恩通过关系的传递性引理将各步骤连接起来：`=`接着`≤`得到`≤`，`≤`接着`<`得到`<`。@fig:tac-calc-chain展示了这条链条。中间步骤使用了`gcongr`，它将$2ab + 0 \le 2ab + (a - b)^2$化为$0 \le (a - b)^2$，而`positivity`证明了正方形不是负数。

::: figure fig:tac-calc-chain {fig=f4-tac-calc-chain width=1.0}
`calc` 的证明过程为 $2ab \le a^2 + b^2$。每行包含一个关系、一个项及其证明。首尾两步是通过 `ring` 证明的等式，中间一步是不等式。在等式中有一个 `≤`，使得整个链条构成一个 `≤`。
:::

一个步骤也可以是一个项。在接下来的证明中，这两个步骤是 Mathlib 的引理，应用于前提：

```lean
example (a b : ℝ) (hab : 0 ≤ a) (h : a ≤ b) : a * a ≤ b * b :=
  calc a * a ≤ b * a := mul_le_mul_of_nonneg_right h hab
    _ ≤ b * b := mul_le_mul_of_nonneg_left h (hab.trans h)
```

第一步把`a ≤ b`的右边乘以`a ≥ 0`，第二步把它的左边乘以`b ≥ 0`，其中`hab.trans h : 0 ≤ b`由传递性得到。`calc`块本身是一个项，所以这个证明不使用`by`。

::: check chk:tac-rewrite
1. 目标是`f (a + a) = f (2 * a)`，以及`h : a + a = 2 * a`。`rw [h]`的动机是什么？新的目标是什么？
2. 为什么`rw [h]`与`h : x = y`在目标`y + 1 = 3`上失败？`rw [← h]`会给出什么？
3. 链 `a < b`、`b = c`、`c ≤ d`证明了什么关系？
:::
