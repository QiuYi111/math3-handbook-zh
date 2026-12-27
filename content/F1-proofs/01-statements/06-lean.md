---
title: 初识 Lean
---

证明是写给读者看的，读者会检查每一步。如果我们把证明写成计算机能读的语言，计算机也能检查证明。Lean 就是这样一种语言，也是一个这样的程序[@demoura2021]。数学家把它和一个大型的、经过验证的数学库 Mathlib 一起使用[@mathlib2026]。本书把一些用 Lean 写的证明和用文字写的证明并排放在一起。这一节教你读懂 Lean 中每一行的结构。你不需要安装任何东西：live.lean-lang.org 上的网页编辑器可以在浏览器里运行 Lean，你可以在那里输入示例。

## 命题与证明

这里是一行Lean代码。

```lean
theorem two_plus_two : 2 + 2 = 4 := rfl
```

它有四个部分，@fig:stmt-lean-anatomy在一条较长的行上把它们标了出来。`theorem`这个词开始一个陈述。接着是一个名字`two_plus_two`，后面的行可以用它来引用这个结果。冒号后面是命题`2 + 2 = 4`。`:=`后面是证明。这里的证明是`rfl`，是“自反性”的意思：等号两边算出同一个数，Lean 通过计算来验证这一点。Lean 接受这一行时，不显示任何消息。如果命题是假的，证明就会失败：

```lean
example : 2 + 2 = 5 := rfl
```

Lean 用一条错误回答这一行，说`rfl`不能证明`2 + 2 = 5`。`example`这个词提出一个不带名字的陈述。只有证明恰好证明了该命题，Lean 才接受这一行；它也绝不接受假命题的证明。

::: figure fig:stmt-lean-anatomy {fig=f1-lean-anatomy width=1}
Lean 一行的各部分：关键词、结论的名字、带名字的前提、冒号后面的命题，以及`:=`后面的证明。
:::

## Lean 中的连接词

在 Lean 中，命题的类型是`Prop`，是 proposition 的缩写。本章的连接词使用下表中的符号。在网页编辑器里，输入一个反斜杠加一个词就能打出符号：`\and`得到`∧`，`\or`得到`∨`，`\not`得到`¬`，`\to`得到`→`，`\iff`得到`↔`。

| 本书中的写法 | Lean 中的写法 | 输入方式 |
| --- | --- | --- |
| $\neg p$ | `¬p` | `\not` |
| $p \wedge q$ | `p ∧ q` | `\and` |
| $p \vee q$ | `p ∨ q` | `\or` |
| $p \Rightarrow q$ | `p → q` | `\to` |
| $p \Leftrightarrow q$ | `p ↔ q` | `\iff` |

Lean 用细箭头表示蕴含。一个$p \wedge q$的证明是一个二元组：一个是$p$的证明，一个是$q$的证明。如果`h`是`p ∧ q`的证明，那么`h.1`是`p`的证明，而`h.2`是`q`的证明。我们用尖括号构成二元组。所以这一行证明了$p \wedge q$蕴含$q \wedge p$：

```lean
theorem swap_parts (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
```

从左到右读。设`p`和`q`是命题。假设`h`是`p ∧ q`的证明。那么`q ∧ p`成立，其证明就是由`h.2`——`q`的证明——和`h.1`——`p`的证明——组成的二元组。冒号前圆括号里的是前提，每个前提都有一个名字。

$p \Rightarrow q$的证明像一台机器：给它一个$p$的证明，它就给出一个$q$的证明。要用这台机器，要把它写在它的输入前面。所以从@prop:stmt-argument-forms出发的肯定式推理只用一行：

```lean
theorem mp_example (p q : Prop) (hp : p) (hpq : p → q) : q := hpq hp
```

否定后件式要多走一步。在 Lean 中，`¬q`的证明是一台机器，它把一个`q`的证明变成矛盾。要证明`¬p`，我们构建一台机器：它接收`p`的证明`hp`，再把`q`的证明`hpq hp`交给`hnq`：

```lean
theorem mt_example (p q : Prop) (hpq : p → q) (hnq : ¬q) : ¬p :=
  fun hp => hnq (hpq hp)
```

`fun`这个词构建一台机器：`fun hp => ...`的意思是“给定`hp`，返回……”。如果这一行现在看起来很奇怪，不用担心。第三章会借助 Lean 一步步写证明，每一步都能看到当前目标。

## 从库中引用的定律

Mathlib 按名称收录了@sec:equivalence中的定律。德摩根第二定律是`not_or`，第一定律是`not_and_or`。排中律是`Classical.em`。证明可以按名称引用一条定律：

```lean
example (p q : Prop) : ¬(p ∨ q) ↔ ¬p ∧ ¬q := not_or

example (p : Prop) : p ∨ ¬p := Classical.em p
```

“经典”一词表明我们作出了一种选择。我们的真值表假设每个命题非真即假，因此$p \vee \neg p$是永真式。有些逻辑学家不作这个假设，Lean 也把使用该假设的证明与其他证明分开。本书中的所有数学都是经典的，实际使用的数学大多也是如此。

Lean 检查证明，但不会告诉你一个命题为什么为真。用文字写出的证明给出理由，这部分是你必须读的。Lean 代码行表明文字证明没有遗漏，并把论证的结构简明地展示出来。

::: check chk:stmt-lean
1. 在`theorem mp_example (p q : Prop) (hp : p) (hpq : p → q) : q := hpq hp`这一行中，名称、前提、命题和证明分别是什么？
2. 用本书的符号写出`example (p q : Prop) (h : p ∧ q) : p := h.1`这一行所证明的命题。
3. Lean 接受`example : 3 + 4 = 7 := rfl`吗？接受`example : 3 + 4 = 8 := rfl`吗？
:::
