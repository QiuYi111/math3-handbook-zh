---
title: 信息视图
---

在纸上写证明时，你知道自己掌握了什么、还缺什么。Lean 把这些记在一个列表里，并在证明的每一步显示这个列表。**信息视图**（infoview）是编辑器中显示光标处 Lean 所知内容的面板。它显示证明状态、对`#check`和`#eval`的回答，以及当前行的消息。你在 F1 的@sec:paper-to-lean中见过它。本节仔细讲解它。

## 目标

信息视图中的重点是目标。F1 用文字描述了它。这里给出定义。

::: definition def:ide-goal (目标) {lean="none: a goal is a state of the elaborator, printed in the infoview, not a declaration"}
一个**目标**是待证明的陈述及其上下文。上下文是一系列名称及其类型列表。类型为某种对象（例如`ℕ`或`Set ℝ`）的名称是变量。类型为陈述的名称是假设：可以使用的事实。待证明的陈述称为目标。Lean将目标以上下文的形式打印出来，每项占一行，然后是符号`⊢`（蕴涵符号）和目标。
:::

策略作用于第一个目标。它或者关闭这个目标，或者把它替换成新目标。在策略模式下，没有目标剩下时，证明就完成了。人们常把“目标”和“靶命题”混用，都指`⊢`后面的陈述。本书用“目标”指整个@def:ide-goal，用“靶命题”指转向符后面的陈述。

@fig:ide-goal-anatomy显示了一个标出各部分名称的目标。它是@fig:ide-opening在`use a + b`这一行之后的目标。

::: figure fig:ide-goal-anatomy {fig=f4-ide-goal-anatomy width=1.0}
一个目标及其各部分。第一行是情形名称。接着是变量`m`、`n`、`a`和`b`，类型为`ℕ`，以及假设`ha`和`hb`，它们是等式。带转向符`⊢`的那一行是靶命题。右边的花括号说明你可以用什么、必须证明什么。
:::

图中三个小细节能帮你快速读出目标。

- 同类型的名称显示在一行：`m n a : ℕ`表示`m : ℕ`、`n : ℕ`和`a : ℕ`三行。
- 上下文的顺序就是名称进入的顺序。这里`a`和`ha`来自同一个策略，`b`和`hb`来自下一个策略。
- 第一行`case h`是目标的名称。当一个策略产生多个目标时，或者当它填上陈述的一部分时，Lean 会给目标命名。只有按名称选择目标时，才需要这个名称。

## 每行之后的目标

下面的证明来自@fig:ide-opening。把它输入，并依次把光标放到每一行的末尾。

```lean
example (m n : ℕ) (hm : Even m) (hn : Even n) : Even (m + n) := by
  obtain ⟨a, ha⟩ := hm
  obtain ⟨b, hb⟩ := hn
  use a + b
  rw [ha, hb]
  ring
```

在第一行末尾，即`by`之后，信息视图显示第一个策略应用前的目标。变量`m`和`n`以及假设`hm : Even m`和`hn : Even n`在上下文中，靶命题是`Even (m + n)`。在 Mathlib 中，`Even m`表示存在一个`r`，满足`m = r + r`。策略`obtain ⟨a, ha⟩ := hm`把这个结构拆开，正如 F1 中`rcases`所做的那样。它去掉`hm`，换成数`a`和等式`ha`。

```text
m n : ℕ
hn : Even n
a : ℕ
ha : m = a + a
⊢ Even (m + n)
```

@fig:ide-goal-steps展示了其余部分。每一行是证明中的一行，其右侧是该行改变的目标部分。

::: figure fig:ide-goal-steps {fig=f4-ide-goal-steps width=1.0}
一个证明，以及每一行之后的目标。两条`obtain`行各在上下文中放入一个数和一条等式。`use a + b`这一行给出见证，靶命题变成等式。`rw [ha, hb]`这一行用`a + a`代替`m`，用`b + b`代替`n`。`ring`这一行关闭目标，不再有目标剩下。
:::

从上往下读图，用文字说出每一步。“设$m = a + a$和$n = b + b$。取$a + b$作为见证，所以要证明$m + n = (a + b) + (a + b)$。用$a$和$b$表示，这就是$(a + a) + (b + b) = (a + b) + (a + b)$，由代数可知它成立。”这就是纸上的证明，信息视图展示了其中每一步。

## 一个承载新知识的目标

策略`have`把一个事实连同它的证明加入上下文。目标不变，但上下文更大了。

```lean
example (x : ℝ) (h : 0 < x) : 0 < x ^ 2 + x := by
  have h2 : 0 < x ^ 2 := by positivity
  linarith
```

在`have`行之后，信息视图显示了新的假设`h2`。

```text
x : ℝ
h : 0 < x
h2 : 0 < x ^ 2
⊢ 0 < x ^ 2 + x
```

现在，把`h`和`h2`相加就得到靶命题，`linarith`能找到这一点。策略`positivity`根据表达式的形式证明它是正的（或非负的）：这里是某个非零数的平方。第七章将更多地介绍这两个策略。

## 几个目标

有些策略会产生两个或更多目标。策略`constructor`把目标`p ∧ q`拆成`p`的目标和`q`的目标。信息视图随后显示所有目标，策略作用于第一个。

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  · exact hp
  · exact hq
```

在`constructor`之后，信息视图显示两个目标，名称分别为`left`和`right`。

```text
case left
p q : Prop
hp : p
hq : q
⊢ p

case right
p q : Prop
hp : p
hq : q
⊢ q
```

点`·`（输入`\.`）开始证明一个目标。点后面缩进的行必须完全关闭这个目标；否则 Lean 会报错。当策略产生多个目标时，每个目标前用一个点。这样，证明的形状就显示了各种情形，正如纸上的“第一种情形”。

## 预期类型与悬停效果

信息视图不只显示目标。当光标位于项内部时，信息视图显示预期类型：该处的项必须具有的类型。看到一个简便办法是在项的一部分写`_`。Lean 随后会告诉你这个空缺应是什么。

```text
example (x : ℝ) (h : 0 < x) : 0 ≤ x := le_of_lt _
```

引理`le_of_lt`把`a < b`的证明变成`a ≤ b`的证明。所以空缺处必须是`0 < x`的证明，错误消息也这样说：它无法填补空缺，并显示空缺处的目标。

```text
don't know how to synthesize placeholder for argument `hab`
context:
x : ℝ
h : 0 < x
⊢ 0 < x
```

现在`h`填补了空缺，`le_of_lt h`就是一个证明。

悬停提示是另一种随时可用的帮助。把鼠标悬停在名称、策略或符号上，弹出框就会显示它是什么。对名称，显示类型和文档字符串；对策略，显示文档字符串；对符号，显示缩写。按住 Ctrl（Mac 上为 Cmd）单击名称，会打开定义该名称的文件。信息视图和悬停提示一起，回答了大多数“这是什么？”的问题。

::: check chk:ide-infoview
1. 在目标`x y : ℝ`、`hx : 0 < x`、`hxy : x < y`、`⊢ 0 < y`中，哪些名称是变量，哪些是假设？靶命题是什么？
2. 在上述证明中，`obtain ⟨a, ha⟩ := hm`之后，假设`hm`不再在上下文中。为什么证明不需要它？
3. 目标为`⊢ p ∧ q ∧ r`。用一个`constructor`之后，有多少个目标？它们的靶命题是什么？
:::
