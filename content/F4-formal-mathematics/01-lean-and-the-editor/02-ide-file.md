---
title: 一个 Lean 文件
---

一个Lean文件是名称以`.lean`结尾的文本文件。Lean从上到下逐条读取该文件，一条命令一条命令地处理。每条命令可以使用其上方命令所生成的内容，但不能使用其下方命令的内容。本节将逐条解析一个简短的文件。

## 导入与注释

文件从导入开始。第`import Mathlib`行使Mathlib全部可用，本书的示例代码均从该行开始。导入必须出现在文件中所有其他命令之前。

```lean
import Mathlib

-- A comment runs to the end of the line.
/- A block comment
   can take many lines. -/

/-- The sum of the first `n` odd numbers. -/
def oddSum (n : ℕ) : ℕ := ∑ i ∈ Finset.range n, (2 * i + 1)
```

Lean 不会读取注释。以 `/--` 开头的注释不同：它是一个文档字符串，属于其下方的声明。当你在文件中任意位置将鼠标悬停在名称 `oddSum` 上时，编辑器会显示文档字符串以及类型。Mathlib 为每个定义提供文档字符串，而 @sec:ide-help 的文档正是由此生成的。

命令 `def` 给出一个定义。这里 `oddSum` 是一个从 `ℕ` 到 `ℕ` 的函数。`n` 处的值是对 `Finset.range n`（即集合 $\{0, 1, \dots, n - 1\}$）中的数 $i$ 取 $2i + 1$ 后求和的结果。因此 `oddSum n` 等于 $1 + 3 + \dots + (2n - 1)$，即前 $n$ 个奇数之和。

## 向 Lean 提问

有四个命令以`#`开头。它们不会向文件添加任何内容，只是向 Lean 提问。光标放在这一行时，答案会显示在信息视图里。

- `#check e`打印`e`的类型。
- `#eval e`计算`e`的值并打印它。
- `#print n`打印名称`n`的定义。
- `#print axioms n`打印`n`所依赖的公理（@sec:ide-errors）。

在定义下面写上下面这几行。在阅读后面的答案之前，先猜一猜每个答案。

```lean
#check oddSum
#eval oddSum 10
#check (2 : ℝ)
#check 2 + 2 = 4
#eval (7 : ℤ) - 10
#eval (7 : ℕ) - 10
```

Lean 对每个命令各回答一行，如下所示。

```text
oddSum (n : ℕ) : ℕ
100
2 : ℝ
2 + 2 = 4 : Prop
-3
0
```

第一行说明`oddSum`接受一个自然数`n`，并返回一个自然数。第二行是$1 + 3 + \dots + 19 = 100$。第三行中，记号`(2 : ℝ)`要求把数字 2 当作实数，返回的类型是`ℝ`。第四行有个意外：`2 + 2 = 4`在这里不是真也不是假，它是一个对象，类型为`Prop`。在 Lean 中，一个命题就是类型为`Prop`（命题类型）的对象。第二章会把这个想法讲清楚。

最后两行展示了一个你在 F1 中见过的事实：@sec:what-lean-checks。在`ℤ`中，$7 - 10 = -3$。在`ℕ`中没有$-3$，Lean 定义$7 - 10$为$0$。`7`这两个数看起来一样，但类型不同，所以减法也是不同的函数。做减法或除法时，一定要清楚数的类型。

## 命题与证明

命令`example`和`theorem`都陈述一个事实并证明它。`theorem`有名字，后面的命令可以按名字使用它。`example`没有名字。用`example`来试验一个想法，用`theorem`来保存以后还要用的事实。

```lean
example : oddSum 4 = 16 := by decide

theorem oddSum_eq (n : ℕ) : oddSum n = n ^ 2 := by
  induction n with
  | zero => simp [oddSum]
  | succ k ih =>
    rw [oddSum, Finset.sum_range_succ, ← oddSum, ih]
    ring
```

每次的形式都一样：名字（如果有）、括号里的变量、冒号、陈述，然后是`:=`和证明。以`by`开头的证明是一串策略，和 F1 中一样。第一个证明只有一个策略`decide`，它计算等式两边。第二个证明是一行一行地执行 F1、第7章中的归纳法。在归纳步中，`Finset.sum_range_succ`把求和的最后一项拆出来，`← oddSum`把其余部分收拢回`oddSum k`，再用`ih`把它换成`k ^ 2`。接着`ring`证明$k^2 + (2k + 1) = (k + 1)^2$。

Lean 在读入每个证明时都会检查它。如果证明有错，名字`oddSum_eq`仍然会被创建，但会附带错误（@sec:ide-errors）。现在向 Lean 询问这些结果。

```lean
#check oddSum_eq
#check @Nat.add_comm
#print oddSum
```

答案如下。前两行是陈述句，最后一行是Lean中存储的定义，其中`fun n =>`表示“将`n`映射到的函数”。

```text
oddSum_eq (n : ℕ) : oddSum n = n ^ 2
Nat.add_comm : ∀ (n m : ℕ), n + m = m + n
def oddSum : ℕ → ℕ :=
fun n => ∑ i ∈ Finset.range n, (2 * i + 1)
```

名称前的符号`@`让`#check`完整显示该陈述，并把每个变量列在`∀`之后。名称`Nat.add_comm`分为两部分：`Nat`是命名空间，`add_comm`是该命名空间内的名称。第五章讲解Mathlib中名称的构成方式。

## 输入符号

Lean 文件使用了许多键盘上没有的符号：`ℕ`、`→`、`∀`、`≤`。在 VS Code 和网页编辑器中，你输入一个反斜杠和一个短词，再按空格，编辑器就会把符号替换进去。因此，`\N`得到`ℕ`，`\to`得到`→`。@fig:ide-unicode列出了本书最常用的二十个符号。

::: figure fig:ide-unicode {fig=f4-ide-unicode width=1.0}
二十个 Lean 符号及其输入缩写，分为四组。输入反斜杠和字母，再按空格。有些符号有多个缩写；表中给出一个容易记住的。
:::

你不必背下这张表。把鼠标悬停在文件中的符号上，编辑器就会显示如何输入它。有些符号也有普通字母写法：可用`->`写`→`，用`<=`写`≤`；在`fun`之后，用`=>`写`↦`。Mathlib 本身使用这些符号，本书也是如此。

::: example ex:ide-ascii (同一个陈述的两种形式)
下面两行陈述的是同一个事实，一行用符号，一行用普通字母表示箭头和顺序。Lean 对两行的理解相同。

```lean
example (f : ℕ → ℕ) (h : ∀ n, f n ≤ f (n + 1)) : f 0 ≤ f 1 := h 0
example (f : ℕ -> ℕ) (h : ∀ n, f n <= f (n + 1)) : f 0 <= f 1 := h 0
```

证明`h 0`不是策略证明。它把对每个`n`都成立的假设`h`用到数`0`上。第二章解释为什么这是证明。
:::

::: check chk:ide-file
1. `#eval (3 : ℕ) - 5 + 5`会打印什么，`#eval (3 : ℤ) - 5 + 5`会打印什么？
2. 本节中哪些命令会为文件添加名称，哪些仅提出问题？
3. 你如何输入`∀ x ∈ s, x ≤ 3`？
:::
