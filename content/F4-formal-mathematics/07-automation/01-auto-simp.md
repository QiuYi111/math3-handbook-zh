---
title: 简单
---

策略`simp`是你用得最多的一个。它用许多引理反复重写目标，直到没有引理可用为止。本节说明它用哪些引理、它做什么计算，以及它可能怎样出错。

## 重写直到不再变化

第 3 章用过`rw [h]`：它在目标中找到等式`h`的左边，并把它换成右边，只换一次。`simp`用一大批引理做同样的事，而且一步之后不会停下。下面是一个关于自然数的目标：

```lean
example (a b : ℕ) : (a + 0) * 1 + 0 * b = a := by simp?
```

问号让`simp`打印它用过的引理：

```text
Try this:
  [apply] simp only [add_zero, mul_one, zero_mul]
```

@fig:auto-simp-rewrite显示这些步骤。`simp`从内向外处理表达式。它用`add_zero`把`a + 0`改写成`a`，用`mul_one`把`a * 1`改写成`a`，用`zero_mul`把`0 * b`改写成`0`，再用`add_zero`把新的`a + 0`改写成`a`。现在目标是`a = a`，`simp`把它改写成`True`，目标就关闭了。

::: figure fig:auto-simp-rewrite {fig=f4-auto-simp-rewrite width=0.6}
`simp`在`(a + 0) * 1 + 0 * b = a`上的步骤。每个箭头是一次重写，标有它用的引理。被重写的部分用颜色标出。最后一步把两边相等的等式变成`True`，目标就关闭了。
:::

这些引理来自 Mathlib 逐步建立的一个集合：带有属性`@[simp]`的引理会加入其中。

::: definition def:auto-simp-set (simp 集) {lean="none: a table of the elaborator, not a mathematical object"}
**simp 集**是未给出列表时`simp`所用的引理集合。每个引理是一个等式`l = r`或一个等价`P ↔ Q`，`simp`按从左到右的方向使用它。陈述为命题`P`而非等式的引理，被当作`P = True`使用。引理以属性`@[simp]`声明时，就会加入 simp 集。
:::

::: definition def:auto-normal-form (范式) {lean="none: a property of an expression with respect to a set of rules"}
设$R$为一组重写规则。当一个表达式中没有任何一个$R$的规则适用于其任一部分时，该表达式称为$R$的**正常形式**。表达式$e$的一个正常形式是指在无限多步重写后能化为$e$的正常形式。
:::

因此，`simp`会尽可能为目标算出 simp 集的范式。目标变为`True`时，目标就关闭了。等式的两边得到相同的范式时，该等式也变为`True`。目标变了但没有变为`True`时，`simp`把新目标留给你。什么都没变时，`simp`以错误`simp made no progress`失败。

每次重写都带有一个证明：引理在正确位置上的应用。`simp`把这些证明组合成目标的一个证明项，内核检查这个项。因此，用`simp`的证明和用`rw`的证明一样安全，理由与第 6.2 节相同。

## simp 留下的东西

`simp`常常改变目标却不关闭它。这里 simp 集把$a + 1 \le b + 1$变成$a \le b$，但它不看假设：

```lean
example (a b : ℕ) (h : a ≤ b) : a + 1 ≤ b + 1 := by
  simp only [add_le_add_iff_right]
  exact h
```

让`simp`使用`h`有三种方法。把它作为规则给出：`simp [h]`，然后`simp`把`a ≤ b`重写成`True`。写`simpa using h`，它同样地简化目标和`h`，然后用`h`关闭目标。或者用`simp at h`简化`h`本身。最后一种在假设内容正确但形式不好时很常见：

```lean
example (x : ℝ) (h : 2 * x + 0 = 6 * 1) : x = 3 := by
  simp only [add_zero, mul_one] at h
  linarith
```

simp 集的一些引理带有假设。这时`simp`只有在能证明这些假设时才使用该引理，而证明假设也是靠简化。对于$x / x = 1$，`simp`需要$x \ne 0$。用`simp [hx]`目标会关闭；只用普通的`simp`时，Lean 会显示剩余的目标：

```text
x : ℝ
⊢ ¬x = 0
```

## simp only 与 simp?

Mathlib 的 simp 集有数千个引理，而且每周都在增加。今天能用的`simp`证明，在 Mathlib 更新后可能失效，因为新引理会把目标重写成另一种形式。用`simp only [add_zero, mul_one, zero_mul]`的证明只使用列出的引理，因此不依赖 simp 集，而且更快。

通常的做法是：先写`simp`，确认它能关闭目标。再写`simp?`，并用它打印出来的那一行替换这次调用。只有在证明某个分支的末尾、用它关闭目标时，才直接用`simp`。第 7.6 节还会讲到这一点。

## 你自己的 simp 引理

如果引理的右边比左边简单，每次重写都能让目标更接近范式，它就是好的 simp 引理。下面给一个定义配一个展开它的引理：

```lean
def F4.double (n : ℕ) : ℕ := n + n

@[simp] theorem F4.double_eq (n : ℕ) : F4.double n = 2 * n := by
  unfold F4.double
  omega

example (n : ℕ) : F4.double n + F4.double 0 = 2 * n := by
  simp only [F4.double_eq, mul_zero, add_zero]
```

最后一行用了`simp?`，Lean 打印出的正是`simp only [F4.double_eq, mul_zero, add_zero]`这一行。Mathlib 遵循一套它称为 simp 范式的约定：对每个概念选定一种形式作为范式，simp 引理把其他形式改写成它。例如，`¬ (a = b)`是范式，`a ≠ b`会被改写成它。这就是上面那个目标被打印成`¬x = 0`的原因。

## 循环

一组规则可能永远重写下去。下面是两个来回互相改写的引理：

```lean
def F4.f (n : ℕ) : ℕ := n
def F4.g (n : ℕ) : ℕ := n
theorem F4.f_eq (n : ℕ) : F4.f n = F4.g n := rfl
theorem F4.g_eq (n : ℕ) : F4.g n = F4.f n := rfl
```

两个引理都成立，但合在一起没有范式：`F4.f n`变成`F4.g n`，又变回`F4.f n`（@fig:auto-simp-loop）。对目标`F4.f n = n`调用`simp [F4.f_eq, F4.g_eq]`会给出两个警告和一个错误：

```text
warning: Possibly looping simp theorem: `F4.f_eq`

Note: Possibly caused by: `F4.g_eq`

Hint: You can disable a simp theorem from the default simp set by passing `- theoremName` to `simp`.
error: Tactic `simp` failed with a nested error:
maximum recursion depth has been reached
use `set_option maxRecDepth <num>` to increase limit
use `set_option diagnostics true` to get diagnostic information
```

（`F4.g_eq`的警告中，名字已互换。）解决办法是只保留一个方向。选一个你想要的标准形式，只给出能重写成它的引理。绝不用`@[simp]`同时标注两个方向。如果 simp 集合中的某个引理导致了循环，就在一次调用中用`simp [-F4.g_eq]`把它移除。

::: figure fig:auto-simp-loop {fig=f4-auto-simp-loop width=0.7}
两个引理会来回重写。每个引理单独使用时都有标准形式，但合在一起就会形成循环，于是`simp`在达到递归上限时停下。
:::

交换律看似会让单个引理形成循环：`add_comm`把`a + b`重写成`b + a`，然后再重写回来。`simp`用特殊方式处理这类只置换变量的引理。它只在结果按固定的项序比原来的项更小时才使用它。因此，`a + b`会被重写成`b + a`，也可能不被重写，但绝不会重写回来。有了`add_comm`和`add_left_comm`，等式两边的和都会排成相同的顺序：

```lean
example (a b c : ℕ) : a + b + c = c + b + a := by
  simp only [add_comm, add_left_comm]
example (a b c : ℕ) : a + b + c = c + b + a := by ac_rfl
```

没有这两个引理，`simp`在这里会失败，并报出`simp made no progress`，因为 simp 集合里不含它们。策略`ac_rfl`可以证明只需结合律和交换律的等式，而第 7.3 节的`ring`能做更多事。

::: check chk:auto-simp
1. 当`simp`得到一个不是`True`的标准形式时，它会对目标做什么？
2. 为什么`@[simp] theorem foo (n : ℕ) : 2 * n = F4.double n`是一个糟糕的 simp 引理，而上文的`F4.double_eq`却在 simp 集合中？
3. 你在证明中间写了`simp`，更新 Mathlib 后证明就中断了。你应该怎么写？
:::
