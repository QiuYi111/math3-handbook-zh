---
title: exact?、apply? 和 rw?
---

当猜测失败时，让Lean来搜索。策略`exact?`、`apply?`和`rw?`会依次用库中的声明尝试目标。本节说明它们搜索什么、打印什么，以及要花多少时间。

## exact? 会打印什么

用`exact?`代替证明中的一步。这里有四个目标。前三个在本书的服务器上给出了这些答案。

```lean
example (a b c : ℝ) (h : a ≤ b) : a + c ≤ b + c := by exact?
example (p : ℕ) (hp : p.Prime) (h2 : p ≠ 2) : Odd p := by exact?
example (x : ℝ) (hx : 0 < x) (h1 : x ≠ 1) : Real.log x < x - 1 := by exact?
```

```text
Try this:
  [apply] exact add_le_add_left h c
Try this:
  [apply] exact Nat.Prime.odd_of_ne_two hp h2
Try this:
  [apply] exact Real.log_lt_sub_one_of_pos hx h1
```

第四个目标给出了一个答案和一条警告：

```text
example (n : ℕ) (h : 2 ≤ n) : n < 2 ^ n := by exact?
```

```text
Try this:
  [apply] exact Nat.lt_two_pow_self
warning: Variable name `h` is not explicitly referenced.
```

@fig:srch-exact-output显示第一个答案，与编辑器中的显示一致。每个答案都是证明中的一行。点击或复制它，用它代替`exact?`。最后一个答案没有用到假设`h`：搜索找到了一个更强的引理$n < 2^n$，它对所有$n$都成立，随后检查未使用变量的检查器警告说`h`不需要。

::: figure fig:srch-exact-output {fig=f4-srch-exact-output width=0.9}
使用`exact?`后的编辑器和信息视图。目标显示在光标所在处的信息视图中。消息`Try this:`后面是搜索找到的证明行，点击`[apply]`就把这一行放进文件，代替`exact?`。
:::

::: definition def:srch-library-search (库搜索) {lean="none: a procedure of the elaborator, not a declaration"}
**库搜索**针对目标$G$和假设$\Gamma$，尝试作用域内每个类型为$\forall x_1 \ldots x_n, C$形式的声明$c$。它把变量$x_i$换成未知数，并尝试把$C$与$G$统一。成功后，它尝试用$\Gamma$证明$c$的每个剩余假设。当某个声明能证明所有剩余假设时，策略`exact?`成功；`apply?`则列出结论能与$G$统一的声明。
:::

## 搜索是如何工作的

要逐一尝试 Mathlib 的 27 万个定理，每次都做完整的统一，需要好几个小时。Lean 源码@lean2026librarysearch中的搜索分三步完成。

1. **索引。** 在进程中的第一次调用时，搜索读取每个已导入声明的结论，并根据结论的头符号放入一棵树，即判别树。结论中含有`↔`的引理会放三次：一次原样，另两次各对应一个方向。已弃用的名称不放入。
2. **候选。** 目标的头符号从树中选出结论可以匹配的声明。对于`a + c ≤ b + c`，这些是结论形如`_ + _ ≤ _ + _`、`_ ≤ _`以及少数其他形式的引理。有几百个，而不是几十万个。
3. **测试。** 对每个候选，搜索按@fig:srch-unify的方式把结论与目标统一。新的目标就是引理的假设。搜索从上下文中求出这些目标，再次应用引理，深度为6。它还会尝试把目标两边互换。

::: figure fig:srch-unify {fig=f4-srch-unify width=1.0}
`add_le_add_left`的结论与目标`a + c ≤ b + c`一致。引理的未知量`?b`、`?c`和`?a`取目标中的值`a`、`b`和`c`。引理的假设变为新目标`a ≤ b`，由假设`h`闭合。
:::

这些步骤说明了`exact?`能做什么，不能做什么。它会找一个引理，其结论在代入未知量后与目标一致。它不会组合两个权重相同的引理，不会重写目标，也不会拆分目标。因此，对于需要两步的目标，它会失败：

```text
example (a b : ℕ) (h : a < b) : a ^ 2 + 1 < b ^ 2 + 1 := by exact?
```

```text
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

使用`exact? using h`时，搜索只保留用到`h`的答案。如果一个更强的引理能以你不希望的方式闭合目标，这很有用。

## `apply?` 和 `rw?`

策略`apply?`会打印第3步中与目标相合的候选项，即使它们的假设还没有被证明。在上述目标上，服务器打印了388个建议。前两个是：

```text
Try this:
  [apply] refine Nat.add_lt_add ?_ ?_
  -- Remaining subgoals:
  -- ⊢ a ^ 2 < b ^ 2
  -- ⊢ 1 < 1
Try this:
  [apply] refine Nat.add_lt_add_right ?_ 1
  -- Remaining subgoals:
  -- ⊢ a ^ 2 < b ^ 2
```

第一个建议留下目标`1 < 1`，它是假的。搜索不会检查新目标能否证明。请查看每个建议的剩余目标，选一个目标为真且更简单的。第二个就很好，`Nat.pow_lt_pow_left h two_ne_zero`随后闭合了`a ^ 2 < b ^ 2`。

策略`rw?`会查找一个方程或一个`↔`，其左端或右端出现在目标中，并打印每条重写后的目标。

```lean
example (a b : ℕ) : a * (b + 1) = a * b + a := by rw?
```

```text
Try this:
  [apply] rw [Nat.mul_add_one]
  -- no goals
```

但`rw?`会尝试目标中的每个子项，即使是很小的项，比如数字`1`。在目标`Real.log (1 + x) = Real.log (x + 1)`上，前两个答案是`rw [Real.ext_cauchy_iff]`，它把两边都变成柯西序列，以及`rw [MonCat.one_of]`，它用范畴论中的常数重写了`1`。你需要的步骤`rw [add_comm]`比它们都短。搜索会尝试所有名称，它不知道哪个是自然的。

## 为什么答案是安全的

搜索是作为内核之外的程序运行的，它使用启发式方法和时间限制。这并不会让证明变得不那么安全。

::: proposition prop:srch-exact-question (搜索不会增加信任) {lean="none: a statement about the tactic, not about a mathematical object"}
如果`exact?`闭合了一个目标，它构建的证明项就是该目标类型的一个项，内核会像检查其他任何项一样检查它。搜索给出的错误答案会被内核拒绝。
:::

::: proof
搜索从声明$c$和作为其参数的项$t_i$构建出项$c\,t_1 \ldots t_n$，再把它赋给目标，这和策略`exact`的做法一样。在声明的末尾，内核会按声明的类型（@def:tac-proof-kernel）检查整个项。搜索只是一个提出项的项序。它不能改变对项的检查。
:::

所以，搜索中的错误只会让它失败或变慢。这就是要保留打印出来的那一行的原因：它完全不依赖搜索，本身就是证明。

## 搜索的代价是什么

进程中第一个`exact?`会建立第1步的索引，它的耗时随导入的声明数量增加而增长。@fig:srch-cost给出了在`ℕ`上针对目标`a + c ≤ b + c`，导入六个大小的模块时，服务器上的耗时。

::: figure fig:srch-cost {fig=f4-srch-cost width=0.85}
在服务器上检查文件的耗时与所导入模块数的关系。空心点：只有导入的文件。实心点：同一个文件加上一个在`a + c ≤ b + c`上的`exact?`。每个点是两次运行中较快的一次。
:::

在`import Mathlib.Order.Basic`下（1509个模块），搜索让一个原本耗时6秒的文件增加了5秒。在`import Mathlib`下（11 125个模块），它让原本25秒的文件增加了73秒。服务器同时还在运行其他任务，所以同一文件的两次运行可能相差两倍，但趋势很明显。同一个文件中后续的搜索会使用第一次的搜索树。在我们的运行中，它耗时0.08到2.6秒（@exr:srch-time-imports）。

不要把`exact?`留在最终文件里。它打印出的那一行检查起来不花时间，而且库变大时它也不会变。

::: check chk:srch-library-search
1. 为什么`exact?`在假设`2 ≤ n`下，为目标`n < 2 ^ n`找到`Nat.lt_two_pow_self`？
2. `apply?`给出的引理会留下目标`1 < 1`。这说明`apply?`检查了什么？
3. 有朋友说`exact?`用启发式方法，所以它的证明不那么可靠。请用@prop:srch-exact-question来回答。
:::
