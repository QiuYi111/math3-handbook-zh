---
title: 定义相等
---

有些等式 Lean 能用`rfl`证明，有些则需要证明。两者的分界并不等于容易与困难的分界：`n + 0 = n`是`rfl`，而`0 + n = n`不是。本节说明这条分界在哪里，以及为什么。

## 由计算得到相等

Lean 按照少数几条规则对项进行计算。用`def`定义的名称可以替换为它的定义。作用于`a`的函数`fun x => b`会变成`b`，其中用`a`替换`x`。作用于由构造器构造出的项的递归器，会变成该构造器对应的情况。当这些规则把两个项化为同一个项时，这两个项就通过计算相等。

::: definition def:typ-definitional-equality (定义相等) {lean="none: a relation of the kernel, not a proposition of Lean"}
当计算规则（展开定义、把`fun`应用于它的参数、对构造器计算递归器）把两个项化为同一个项时，这两个项就是**定义相等**的。内核在检查类型时判定这种关系。如果`a`和`b`是定义相等的，那么`rfl : a = b`。
:::

@fig:typ-defeq-unfold展示了`2 + 2`的计算步骤。`ℕ`上的加法通过对第二个参数递归来定义，规则是`m + 0 = m`和`m + (n + 1) = (m + n) + 1`。所以`2 + 2`计算为`4`，而`rfl`证明`2 + 2 = 4`。

::: figure fig:typ-defeq-unfold {fig=f4-typ-defeq-unfold width=1.0}
项`2 + 2`逐步计算。第二个参数`2`是`succ 1`，所以关于`succ`的规则适用，得到`succ (2 + 1)`。同一条规则得到`succ (succ (2 + 0))`，而关于`0`的规则得到`succ (succ 2)`，也就是`4`。每一步都只是一条计算规则。
:::

```lean
example : 2 + 2 = 4 := rfl
example (n : ℕ) : n + 0 = n := rfl
example (n : ℕ) : n + 1 = Nat.succ n := rfl
example : (fun x : ℕ => x * x) 7 = 49 := rfl
```

在第二行中，`n`是一个变量，但关于`0`的规则仍然适用，因为它只看第二个参数。同一条规则对`0 + n`没有帮助：第二个参数`n`既不是数字`0`，也不是形如`succ`的项，所以计算停止。

```text
example (n : ℕ) : 0 + n = n := rfl
```

Lean 以错误拒绝这一行。

```text
error: Type mismatch
  rfl
has type
  ?m.9 = ?m.9
but is expected to have type
  0 + n = n
```

项`?m.9`是 Lean 未能填补的洞：没有任何单个项`a`能通过计算使`a = a`与`0 + n = n`相同。

## 归纳法证明

`0 + n = n`对每个`n`都成立，但它的证明需要归纳：两边对每个`n`的值都相等，但在`n`未知时不能通过计算得到。

::: proposition prop:typ-zero-add (左边的零)
对每一个`n : ℕ`，`0 + n = n`。
:::

::: proof
对`n`作归纳。当`0`时，由计算得`0 + 0 = 0`。若`0 + k = k`，则`0 + (k + 1)`计算为`(0 + k) + 1`，由归纳假设它等于`k + 1`。作为项，这是带动机`fun n => 0 + n = n`的`Nat.rec`，如@sec:typ-recursion所述；作为策略证明，则是`induction`。

```lean
theorem F4.zero_add (n : ℕ) : 0 + n = n :=
  Nat.rec (motive := fun n => 0 + n = n) rfl
    (fun _ ih => congrArg (· + 1) ih) n

theorem F4.zero_add' (n : ℕ) : 0 + n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [Nat.add_succ, ih]
```
:::

在项证明的步骤中，`congrArg (· + 1) ih`的类型是`0 + k + 1 = k + 1`，目标是`0 + (k + 1) = k + 1`。这两个类型不同，但它们定义相等，所以内核接受这个项。证明助手的大部分工作都花在这类检查上。

## 两种相等

所以 Lean 有两种相等。定义相等是内核通过计算判定的关系，你从不需要证明它，而是直接使用它，常常并未察觉。相等关系`a = b`是一个命题，是`Prop`中的一个类型，并有证明：当两边定义相等时用`rfl`，否则要用更长的证明。每个定义相等都给出该命题的一个证明，但不是该命题的每个证明都来自定义相等。

定义的选择决定这条分界在哪里。如果加法改为对第一个参数递归定义，那么`0 + n = n`就是`rfl`，而`n + 0 = n`就需要归纳。Mathlib 把它需要的等式陈述为引理，例如`Nat.zero_add`和`Nat.add_zero`，这样证明就不依赖这种选择。用`rfl`进行计算，用引理陈述事实。

## 通过计算来判定

命令`#reduce`显示计算的结果，策略`decide`证明一个可以计算其真假的命题。该策略为命题找到一个算法，在内核中运行它，并检查答案为"真"。

```lean
#reduce (fun x : ℕ => x + 1) 2
#reduce fun n : ℕ => n + 0
example : 10 ∣ 100 := by decide
example : ∀ k < 5, k * k < 30 := by decide
```

```text
3
fun n => n
```

关于所有自然数的陈述没有这样的算法，`decide`不能证明它；那是归纳的工作。计算也可能对内核算得太久。Lean 的内核以二进制计算数值，所以`2 ^ 64`很快，但`decide`在涉及一千多个情况的命题上仍可能超时。第7章介绍能更好地完成这类工作的策略。

::: check chk:typ-defeq
1. `rfl`能证明下面哪些命题：`3 * 1 = 3`，`1 * n = n`且`n : ℕ`，`n * 1 = n`且`n : ℕ`？`ℕ`上的乘法通过对第二个参数递归来定义，规则是`m * 0 = 0`和`m * (n + 1) = m * n + m`。
2. 为什么`rfl`不能证明`0 + n = n`，尽管该命题对每个`n`的值都成立？
3. `decide`能证明`∀ n : ℕ, n + 0 = n`吗？为什么？
:::
