---
title: Lean 中的量词
---

## 量词规则作为战术 {#sec:fnd-lean-link link=F4}

本节把本章与 F4 联系起来，本书其余部分不依赖本节。在 Lean 中，关于类型`α`的陈述$\forall x \, P(x)$是依赖函数类型`∀ x : α, P x`（@def:typ-dependent-function-type）：一个证明是一个函数，它接受一个元素`x`并返回`P x`的证明。`∃ x, P x`的证明是一个元素以及关于它的证明组成的一对。本章的规则变成构造这类项的方法，正如第3章的 Lean 小节所做的那样。下表给出每条规则对应的项（@def:tac-term-proof）和策略（@def:tac-tactic-proof）。

| 规则 | Lean 项 | Lean 策略 |
| --- | --- | --- |
| ${\forall}\mathrm{I}$ | `fun x => ...` | `intro x` |
| ${\forall}\mathrm{E}$ | `h t`对于`h : ∀ x, P x` | `exact h t`，`specialize h t` |
| ${\exists}\mathrm{I}$ | `⟨t, hp⟩` 对于 `hp : P t` | `exact ⟨t, hp⟩`, `use t`（Mathlib） |
| ${\exists}\mathrm{E}$ | `Exists.elim h fun x hx => ...` | `obtain ⟨x, hx⟩ := h` |
| ${=}\mathrm{I}$ | `rfl` | `rfl` |
| ${=}\mathrm{E}$ | 关于`h : t = u`的`h ▸ hp` | `rw [h]` |

@fig:fnd-opening的推导和@prop:fnd-exchange的推导如下：前者写成项，后者写成策略证明：

```lean
theorem forall_and_left' (α : Type) (P Q : α → Prop) : (∀ x, P x ∧ Q x) → ∀ x, P x :=
  fun h1 x => (h1 x).left

theorem exchange (α : Type) (R : α → α → Prop) : (∃ x, ∀ y, R x y) → ∀ y, ∃ x, R x y := by
  intro h y
  obtain ⟨x, hx⟩ := h
  exact ⟨x, hx y⟩
```

在第一个项中，`fun h1`是带标签 1 的${\to}\mathrm{I}$，`fun x`是${\forall}\mathrm{I}$，`h1 x`是带项$x$的${\forall}\mathrm{E}$，`.left`是${\wedge}\mathrm{E}$。在第二个证明中，`intro h y`给出${\to}\mathrm{I}$和${\forall}\mathrm{I}$，`obtain`是${\exists}\mathrm{E}$，`hx y`是${\forall}\mathrm{E}$，那一对是${\exists}\mathrm{I}$。命令`#print axioms`报告两个证明都不依赖公理。

## 为什么 Lean 不需要特征变量检验

Lean 检查这些证明时，不需要单独检验特征变量条件，因为该条件由项的构造方式自动满足。每个项都在一个上下文中构造，上下文是作用域中的变量和假设的列表。项`fun x => b`把新变量`x`加入`b`的上下文。上下文中原有的假设在`x`存在之前就已构造，所以不能提到它：开放假设不能以$x$为自由变量。如果上下文中已有名为`x`的变量，新变量就是同名但不同的变量，Lean 将旧变量显示为`x✝`。

对于${\exists}\mathrm{E}$，`Exists.elim`的类型是`(∃ x, p x) → (∀ a, p a → b) → b`。目标`b`在见证`a`存在之前就已固定，所以`b`不能提到它，这正是$x$在$\psi$中不自由出现的条件。试图让见证逃出作用域的策略证明会失败，因为`obtain`只在当前目标的其余部分引入见证。

## Lean 中的喝饮料者

@prop:fnd-drinker的喝饮料者公式需要演算中已内建的两点。Lean 的类型可以为空，对空类型而言该公式为假，所以陈述假设了`[Nonempty α]`。证明是经典的，而`Classical.not_forall`是@prop:fnd-quantifier-negation第 1 部分针对 Lean 自身逻辑的版本：

```lean
theorem drinker (α : Type) [Nonempty α] (D : α → Prop) : ∃ x, D x → ∀ y, D y := by
  by_cases h : ∀ y, D y
  · obtain ⟨a⟩ := ‹Nonempty α›
    exact ⟨a, fun _ => h⟩
  · obtain ⟨y, hy⟩ := Classical.not_forall.mp h
    exact ⟨y, fun hd => absurd hd hy⟩
```

`by_cases`的两种情况就是@fig:fnd-drinker中的两棵树，而`#print axioms drinker`列出了`Classical.choice`。这些是关于 Lean 命题的定理，不是关于本章公式的定理，正如第3章的 Lean 小节所述。要在 Lean 中证明某个公式在我们的演算中可推导，需要把演算作为公式上的归纳定义，而 F4 没有给出这一点。
