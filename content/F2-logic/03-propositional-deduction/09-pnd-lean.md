---
title: Lean中的自然演绎
---

## 规则作为Lean中的项 {#sec:pnd-lean-link link=F4}

本节把本章与F4联系起来，本书其余部分不依赖本节。在Lean中，命题是一个类型，它的证明是该类型的一个项（命题即类型，@def:typ-propositions-as-types）。自然演绎的每条规则都变成一种构造项的方式，推导则变成一个项证明（@def:tac-term-proof）。下表给出@fig:pnd-rule-chart中的规则及其在Lean中的形式，这里假设`hp : p`、`hq : q`等。

| 规则 | 倾斜术语 |
| --- | --- |
| ${\wedge}\mathrm{I}$ | `And.intro hp hq` |
| ${\wedge}\mathrm{E}$ | `h.left`、`h.right`用于`h : p ∧ q` |
| ${\to}\mathrm{I}$ | `fun hp => ...`，假设的函数 |
| ${\to}\mathrm{E}$ | `h hp`对于`h : p → q`，该函数应用 |
| ${\vee}\mathrm{I}$ | `Or.inl hp`, `Or.inr hq` |
| ${\vee}\mathrm{E}$ | `Or.elim h f g` 为 `f : p → r`、`g : q → r` |
| ${\bot}\mathrm{E}$ | `False.elim h`对于`h : False`，或`absurd hp hnp` |
| RAA | 对`h : ¬p → False`用`Classical.byContradiction h` |

规则${\to}\mathrm{I}$是一个函数：`fun hp => t`接受`p`的一个证明`hp`，返回`q`的一个证明`t`。名称`hp`起标签的作用，假设在`fun`结束时被释放。在Lean中，`¬p`就是`p → False`，如@sec:pnd-or-negation所示。规则${\vee}\mathrm{E}$把两种情形作为两个函数，每个函数释放它自己的假设。

这里把@fig:pnd-opening的推导写成一个项。名字`h3`、`h2`和`h1`与图中的标签一致：

```lean
theorem contra (p q : Prop) : (p → q) → (¬q → ¬p) :=
  fun h3 h2 h1 => h2 (h3 h1)
```

从里往外读这个项。`h3 h1`是用$p \to q$和$p$由${\to}\mathrm{E}$得到的，所以它是$q$的证明。`h2 (h3 h1)`是用$\neg q$和$q$由${\to}\mathrm{E}$得到的，所以它是`False`的证明。三个`fun`就是${\to}\mathrm{I}$的三个步骤。命令`#print axioms contra`报告该证明不依赖任何公理：它是直觉主义的。

F1（@def:tactic）的策略逐步构造同一个项。策略`intro`就是把${\to}\mathrm{I}$从下往上写，而`exact`给出项的其余部分：

```lean
example (p q : Prop) : (p → q) → (¬q → ¬p) := by
  intro h3 h2 h1
  exact h2 (h3 h1)
```

@fig:pnd-raa的右树是一个不含公理的项；而皮尔士定律需要`Classical.byContradiction`，它依赖公理`Classical.choice`：

```lean
example (p : Prop) : ¬¬(p ∨ ¬p) :=
  fun h1 => h1 (Or.inr fun h2 => h1 (Or.inl h2))

example (p q : Prop) : ((p → q) → p) → p :=
  fun h1 => Classical.byContradiction fun h2 => h2 (h1 fun h3 => absurd h3 h2)
```

在第二个项中，`h2 : ¬p`是RAA所释放的假设，`fun h3 => absurd h3 h2`是借助${\bot}\mathrm{E}$从它推出$p \to q$的，正如@prop:pnd-peirce的证明那样。推导与项的这种对应，就是W. A. Howard [@howard1980]的命题即类型对应。该术语是定理（@def:tac-proof-term）的证明项，而Lean的检查器起的正是@alg:pnd-check的作用。
