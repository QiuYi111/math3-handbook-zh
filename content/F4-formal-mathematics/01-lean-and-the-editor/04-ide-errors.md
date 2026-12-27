---
title: 错误及其解读
---

你会看到许多错误消息，大多数很有用。错误消息说明 Lean 在哪里停下来、它期望什么、实际找到了什么。本节讲解最常见的四种错误，然后讲一个词，它能把错误变成警告：`sorry`。

## 消息出现在哪里

编辑器会在有问题的代码下方画波浪线：红色是错误，黄色是警告，蓝色是信息，例如`#eval`的输出。把光标放在该行，信息视图会在“消息”标题下显示完整消息。VS Code 的“问题”列表（Ctrl+Shift+M，Mac 上为 Cmd+Shift+M）收集所有打开文件的消息。

两条规则让信息更易理解。

- 先修文件中的第一个错误。定义有错误时，Lean 仍会添加它，并用空缺代替出错的部分。使用它的陈述随后可能以奇怪的方式失败。只有第一个错误，你才能确信它与你正在看的那一行有关。
- 读完整条消息，再看目标。许多消息在末尾给出出错处的目标。把它与你预期的目标比较。

## 四种错误

@fig:ide-error-kinds展示了四个短文件，每个文件有一个错误，引发错误的行旁边是消息。

::: figure fig:ide-error-kinds {fig=f4-ide-error-kinds width=1.0}
四种错误。每行出错的部分用颜色和下划线标出，Lean 的消息在它右边。（a）类型不匹配。（b）未知标识符。（c）策略失败。（d）未解决的目标。消息只显示第一行。
:::

*类型不匹配。* 每个项都有一个类型，语句中的每个位置都期待一个类型。第一个文件给出了`h`，这是对`0 < x`的证明，但这里期望的是对`0 ≤ x`的证明。完整消息说明了 Lean 得到了什么以及它期望得到什么：`h`的类型是`0 < x`，但期望其类型为`0 ≤ x`。

对你而言，由`0 < x`立刻就能得出`0 ≤ x`。对 Lean 来说，它们是两个不同的陈述，从一个推出另一个需要一个引理。解决方法是`h.le`。点号表示引理`LT.lt.le`，它把`a < b`的证明变成`a ≤ b`的证明。

```lean
example (x : ℝ) (h : 0 < x) : 0 ≤ x := h.le
```

*未知标识符。* Lean 不认识某个名称。通常原因是拼写错误，例如把`add_comm`写成了`add_com`。其他原因包括：名称所在的命名空间没有打开、文件没有导入，以及使用了旧版本 Mathlib 中的名称。

解决方法是使用正确的名称。如果你不知道它，@sec:ide-help和第六章说明了如何找到它。

```lean
example (a b : ℕ) : a + b = b + a := add_comm a b
```

*策略执行失败。* 策略无法完成任务时会失败。这里`rw [h2]`必须用`3`替换`b`，但目标`a = 3`中没有`b`。

消息会指出这个策略，说明它查找了什么，然后展示失败时的整个目标。

```text
Tactic `rewrite` failed: Did not find an occurrence of the pattern
  b
in the target expression
  a = 3

a b : ℕ
h : a = b
h2 : b = 3
⊢ a = 3
```

目标本身显示了解决方法。目标中有`a`，而`h`把`a`变成`b`。所以先用`h`重写，再用`h2`重写。

```lean
example (a b : ℕ) (h : a = b) (h2 : b = 3) : a = 3 := by
  rw [h, h2]
```

*未解决的目标。* 所有策略都执行成功了，但证明结束时仍有一个目标没有关闭。Lean 会在单词`by`下划红线，并列出剩下的目标。这里`constructor`产生了两个目标，而`exact hp`只关闭了第一个。

```text
unsolved goals
case right
p q : Prop
hp : p
hq : q
⊢ q
```

解决方法是证明剩下的那个目标。使用@sec:ide-infoview中的点号写法，每个目标都有各自的行，缺失的情况很容易看出。

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  · exact hp
  · exact hq
```

::: pitfall pit:ide-false-claim (策略失败并不意味着命题是假的，反过来也一样。)
自动策略失败，只说明它没有找到证明。命题可能为真，只是这个策略太弱。命题也可能为假，这时任何策略都无法证明它。下面的文件要求`nlinarith`证明：对实数而言，$x < y$能推出$x^2 < y^2$。

```text
example (x y : ℝ) (h : x < y) : x ^ 2 < y ^ 2 := by
  nlinarith
```

```text
linarith failed to find a contradiction
x y : ℝ
h : x < y
a✝ : y ^ 2 ≤ x ^ 2
⊢ False
failed
```

消息展示了这个策略是如何工作的。它把目标的否定作为假设加入，并试图推导出`False`。带匕首符号的名称`a✝`是 Lean 生成的名字，你不能使用。策略失败是因为命题为假：$x = -3$且$y = 1$就是一个反例，即 F1 的“缺失情况”。自动策略失败时，在寻找更好的策略之前，先用小数值检验一下这个命题。
:::

## 用 sorry 留出空白

长证明是分部分写的。在你写其中一部分时，你希望 Lean 暂时接受其他部分。单词`sorry`就可以做到这一点。

::: definition def:ide-sorry (没关系。) {lean="none: sorry is a word of the language; it elaborates to the axiom sorryAx"}
**sorry 占位符**就是写在证明或项的位置上的单词`sorry`。Lean 接受它作为任何命题的证明和任何类型的项，并在每个包含它的声明处给出警告。
:::

下面，$n < 2^n$的证明留到以后再写。第二个定理使用了第一个定理。

```lean
theorem later (n : ℕ) : n < 2 ^ n := by
  sorry

theorem uses_later : 3 < 2 ^ 3 := later 3

#print axioms later
#print axioms uses_later
```

Lean 接受该文件。它在名称`later`处给出一个警告，两行`#print axioms`各给出一个答案。

```text
warning: declaration uses `sorry`
'later' depends on axioms: [propext, sorryAx]
'uses_later' depends on axioms: [propext, sorryAx]
```

`uses_later`处没有警告，尽管它的证明并不比`later`的证明更好。这就是`#print axioms`的意义所在。它追踪证明中用到的每个名称，以及这些名称本身用到的名称，一直追溯到公理。公理`propext`是 Mathlib 的三个公理之一，第三章说明了它陈述了什么。公理`sorryAx`是`sorry`留下的痕迹。

::: proposition prop:ide-sorry-warning (sorry 是通过`#print axioms`找到的)
假设某个声明中包含`sorry`。那么 Lean 会接受该文件，并在该声明处给出警告。对于每个证明中用到了它的声明（无论是直接使用，还是通过其他声明间接使用），`#print axioms`都会列出`sorryAx`。
:::

::: proof
Lean 把单词`sorry`读作由常量`sorryAx`构成的项，其类型为期望的类型。这个常量被声明为公理：对每个类型`α`，它给出一个类型为`α`的项。所以包含`sorry`的项类型正确，Lean 接受该声明。添加一个自身项中通过单词`sorry`含有`sorryAx`的声明时，Lean 会给出警告。使用`later`的声明只包含名称`later`，所以不会收到警告。命令`#print axioms d`收集`d`的项中的常量，再收集这些常量的项中的常量，依此类推，并列出其中是公理的那些常量。由于`later`的项中含有`sorryAx`，所以每个用到`later`的声明，其列表中都会出现`sorryAx`。
:::

找到证明后，用证明替换`sorry`。Mathlib 中有该命题的引理`Nat.lt_two_pow_self`。

```lean
theorem later_done (n : ℕ) : n < 2 ^ n := Nat.lt_two_pow_self

#print axioms later_done
```

现在 Lean 回答`'later_done' depends on axioms: [propext]`，公理`sorryAx`也消失了。你提交的文件，或者进入 Mathlib 的文件，不包含`sorry`，其主定理的`#print axioms`也不列出`sorryAx`。本书中每个有 Lean 证明的定理都通过了这项测试。

::: check chk:ide-errors
1. 每行分别会产生哪种错误？(i) `example : (2 : ℕ) ≤ 3 := Nat.le_refl 3`。(ii) `example (a : ℕ) : a + 0 = a := add_zeroo a`。(iii) `example (p q : Prop) (hp : p) : p ∨ q := by left`。
2. 一个文件在第 12、30 和 31 行有错误。你应该先看哪一行？为什么？
3. 一个定理`main`没有警告，但`#print axioms main`列出了`sorryAx`。这说明了什么，你该如何找出原因？
:::
