---
title: 策略状态
---

策略模式下的证明以`by`开头，在`by`之后是一串策略。在两个策略之间，Lean 会记录还剩什么要证明。信息视图显示这个记录，而策略正是作用于它。

## 目标与假设

下面是一个从$p$和$q$推出$p \wedge q$的简短证明。命令`trace_state`会打印出其所在位置的状态，因此你可以同时在消息中和信息视图里查看状态。

```lean
theorem F4.and_intro' (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  trace_state
  constructor
  trace_state
  · exact hp
  · exact hq
```

第一个`trace_state`打印一个目标，第二个打印两个：

```text
p q : Prop
hp : p
hq : q
⊢ p ∧ q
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

每个目标有两个部分。在符号`⊢`上方的是假设：证明可以使用的名称，每个都带有类型。变量`p q : Prop`也属于这种假设，因为假设就是带类型的名称，而证明也和其他项一样是项。符号下方是目标，即需要一个项来证明的类型。目标可以有名称，例如`case left`，这是生成它的策略所选的。

::: definition def:tac-tactic-state (策略状态) {lean="none: an object of the elaborator, not a declaration"}
一个**策略状态**是一个目标列表。每个目标有一个上下文和一个目标类型。上下文是一个假设列表$x_1 : A_1, \dots, x_n : A_n$，目标类型是一个类型$B$。类型$A_i$可以使用$x_1, \dots, x_{i-1}$，而$B$可以使用所有这些假设。*关闭*一个目标，就是在其上下文中给出一个类型为$B$的项。列表中的第一个目标是*主目标*。
:::

一个策略作用于主目标。它可以关闭主目标，也可以把它变成一个目标，或者变成多个目标。上面的策略`constructor`把目标`p ∧ q`替换为两个目标`p`和`q`，而每个`exact`各自关闭一个目标。当列表为空时，信息视图显示“无目标”，证明就完成了。@fig:tac-state-machine展示了这个证明的各个状态。

::: figure fig:tac-state-machine {fig=f4-tac-state-machine width=1.0}
`F4.and_intro'`的证明状态。每个方框是一个状态，每条箭头是一个策略。`constructor`把一个目标变成两个目标，每个目标都有相同的假设，每个`exact`关闭主目标。当目标列表为空时，证明结束。
:::

## 目标是项中的空缺

一种策略的作用不仅在于改变目标，还在于修改一个项。证明开始时，该项是一个未知量，记为`?m`，其类型为`p ∧ q`。策略`constructor`将其替换为构造函数`And.intro`，并产生两个新的未知量：`And.intro ?left ?right`。这两个新目标分别是这些未知量的类型。接着，`exact hp`将`hp`置于`?left`的位置上，而`exact hq`则将`hq`置于`?right`的位置上。

Lean 把这些未知量称为*元变量*，并用问号表示它们。策略状态中的一个目标是一个元变量，连同它的类型和上下文。所以，策略状态是一个尚未完成的项中留下的空缺列表。当没有空缺时，项就完成了，Lean 把它存为证明。命令`#print`显示它：

```lean
#print F4.and_intro'
```

```text
theorem F4.and_intro' : ∀ (p q : Prop), p → q → p ∧ q :=
fun p q hp hq => ⟨hp, hq⟩
```

项`⟨hp, hq⟩`在第 2 章的括号表示法下是`And.intro hp hq`。参数`p q hp hq`成为了一个`fun`的变量，因为命题`∀ (p q : Prop), p → q → p ∧ q`是一个函数类型。

::: definition def:tac-proof-term (证明项) {lean="none: a term of Lean in a role, not a declaration"}
**证明项**是定理对应的、不含元变量的项，Lean 将其作为该定理的证明存储。它的类型就是定理的陈述。无论证明是如何书写的，证明项都是 Lean 检查的对象。
:::

::: definition def:tac-tactic-proof (策略证明) {lean="none: a form of Lean source, not a declaration"}
命题$B$的一个**策略证明**，是写在`by`之后的一串策略。Lean 把它作用在只有一个目标$B$的状态上。每个策略都改变状态，并填上证明项的一些空缺。当状态中没有目标时，证明就完整了，这时填好的项就是证明项。
:::

策略证明是一个程序，证明项是它的输出。写证明时不需要看这个项，但有些关于证明的问题，其实是关于它的项的问题：它有多长，用了哪些引理，需要哪些公理。

## 多个目标与焦点点

当一个策略产生多个目标时，下一个策略作用于其中的第一个目标。在`F4.and_intro'`的证明中，`exact hp`和`exact hq`这两行完全不用点也能成功：第一行关闭`case left`，然后`case right`就成为主目标。点让结构清晰可见。一行`· tac`会*聚焦*于主目标：点之后缩进更深的策略只能看到这个目标，而且必须关闭它。如果没能关闭，Lean 会在点处报错。

一个未闭合目标的证明在`by`处出错。这里`constructor`产生两个目标，仅有一个被闭合：

```text
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  exact hp
```

```text
error: unsolved goals
case right
p q : Prop
hp : p
hq : q
⊢ q
```

错误信息会列出剩下的目标及其名称。有了焦点点，证明的每一部分都能说明自己在哪里结束。第 3.6 节会再次讨论长证明的布局。

::: check chk:tac-state
1. 在`F4.and_intro'`的证明中，`constructor`之后有哪些元变量？它们的类型是什么？
2. 一个状态中有目标`case left ⊢ p`和`case right ⊢ q`，下一行是`exact hq`。会发生什么？
3. 为什么`p q : Prop`会被列为这个目标的假设？
:::
