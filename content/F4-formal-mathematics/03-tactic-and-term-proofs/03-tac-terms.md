---
title: 项模式
---

策略证明会构建一个项。你也可以不用`by`，自己写项。本节介绍证明中最常用的项的形式。

::: definition def:tac-term-proof (项证明) {lean="none: a form of Lean source, not a declaration"}
陈述$B$的**项证明**是一个类型为$B$的项，直接写在`:=`之后，而不是由一系列策略生成。在项证明内部，某部分仍可用策略给出，如`by tac`。
:::

## 对与函数

第二章给出了各连接词的项：表示$\to$和$\forall$的函数，表示$\wedge$和$\exists$的对，以及带有标签的构造子表示$\vee$。有两种记法能让它们更简短。*匿名构造子*`⟨a, b⟩`会应用预期类型的那个构造子，无论它叫什么名字：`And.intro`、`Exists.intro`、`Iff.intro`或结构的构造子。Lean 会读取预期类型，以确定是哪一个。模式`fun`可以一次拆开一个对。

```lean
example (p q : Prop) : p ∧ q → q ∧ p := fun ⟨hp, hq⟩ => ⟨hq, hp⟩
example (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
```

在第一行中，函数的参数是`p ∧ q`的证明，模式`⟨hp, hq⟩`为其两个部分命名。在第二行中，`h.1`和`h.2`是两个投影`And.left h`和`And.right h`。这两个证明与用`intro`、`obtain`和`constructor`写成一行策略证明的内容相同。

匿名构造子可以嵌套。对于$\exists x, P\,x \wedge Q\,x$，项`⟨w, hp, hq⟩`表示`⟨w, ⟨hp, hq⟩⟩`：括号向右分组，与语句的分组方式相同。

## 用 match 分情况

对$p \vee q$分情况的证明就是对证明使用`match`。`match`的每一行给出`Or`的一个构造子以及该情况的项。

```lean
example (p q : Prop) (h : p ∨ q) : q ∨ p :=
  match h with
  | .inl hp => .inr hp
  | .inr hq => .inl hq
```

名字`.inl`和`.inr`前面有一个点：Lean 在预期类型的命名空间中查找它们，这里是`Or`。同样的`match`适用于任何归纳类型，每个构造子对应一行。在`ℕ`上，这些行是`| 0 => ...`和`| n + 1 => ...`，与@sec:typ-recursion中的递归定义相同。

## 用 ▸ 重写

已知`h : a = b`和`P a`的证明，项`h ▸ ha`是`P b`的证明。三角形用方程重写`ha`的类型，方向是使类型一致的方向。

```lean
example (a b : ℕ) (P : ℕ → Prop) (h : a = b) (ha : P a) : P b := h ▸ ha
```

三角形是`rw`的项形式。第3.5节说明了它下面的内容：对类型`Eq`的消去器的一次使用。

## 用 have 和 show 分步

长项拆成有名称的步骤后更易阅读。项`have h : A := t; u`通过`t`证明`A`，然后给出`u`，其中`h`是该证明的名字。项`show B from u`说明`u`必须具有的类型`B`。两者都可单独占一行：

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q :=
  have hqp : q ∧ p := ⟨hq, hp⟩
  show p ∧ q from ⟨hqp.2, hqp.1⟩
```

这是写成项的纸上证明：先写一个事实，再写目标，并给出每一步的理由。@sec:tac-basic中的策略`have`和`show`在策略模式下做同样的事，并构建相同的项。

## 项中的策略

当项的某部分难以写出时，用`by`和一个策略代替。这里见证是一个项，两个不等式留给`linarith`处理。

```lean
example (x y : ℝ) (h : x < y) : ∃ z, x < z ∧ z < y :=
  ⟨(x + y) / 2, by linarith, by linarith⟩
```

Lean 从外向内展开项。它看到预期类型是`∃`，所以括号是`Exists.intro`和`And.intro`。然后它知道每个`by`块的类型：`x < (x + y) / 2`和`(x + y) / 2 < y`。每个`by`块都是一个只有一个目标的小型策略证明，其项取代该块。

::: example ex:tac-two-forms (同一个证明的两种形式)
陈述$(p \to q) \to \neg q \to \neg p$是 F1 的逆否命题。写成项时，它是一个有三个参数的函数，因为$\neg p$是$p \to$`False`：

```lean
example (p q : Prop) : (p → q) → ¬q → ¬p :=
  fun hpq hnq hp => hnq (hpq hp)
```

在策略模式下，同一个证明对每个参数用一个`intro`，并用一个`exact`：

```lean
example (p q : Prop) : (p → q) → ¬q → ¬p := by
  intro hpq hnq hp
  exact hnq (hpq hp)
```

这两个证明给出相同的证明项。策略证明展示了中间的目标；项证明更短，并表明逆否命题是函数的复合。
:::

## 选用哪种形式

实践中有效的规则是：证明的结构与陈述一致时写项，不一致时用策略。项`⟨h.2, h.1⟩`比四个策略更清楚。但需要引理搜索、计算或十步重写的证明，用策略模式更清楚，因为信息视图会显示每一步之后剩下的内容。Mathlib 常用两种形式，而且常在同一证明中混用。短项常出现在`exact`和引理的参数中，策略则体现证明的结构。

::: check chk:tac-terms
1. 写出一个类型为`p ∧ q → p ∨ q`的项。
2. 当预期类型是`∃ n : ℕ, n > 3`时，匿名构造子`⟨x, hx⟩`是什么意思？当预期类型是`{n : ℕ // n > 3}`时，又是什么意思？
3. 在`⟨(x + y) / 2, by linarith, by linarith⟩`中，Lean 怎么知道第一个`by linarith`的目标？
:::
