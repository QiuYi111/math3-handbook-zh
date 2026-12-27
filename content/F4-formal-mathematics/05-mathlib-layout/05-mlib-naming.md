---
title: 命名惯例
---

在Mathlib中，定理的名字是根据其陈述通过固定规则生成的，因此你常常可以猜出一个从未见过的名字，并从名字读出其陈述。

::: definition def:mlib-naming-convention (命名约定) {lean="none: a rule for writers and reviewers, not a declaration"}
Mathlib 的**命名约定**是根据声明的种类和陈述给声明起名的规则。定理的名称用`snake_case`书写，由其结论中符号对应的单词从左到右组成，后面再接`_of_`和其假设对应的单词。
:::

## 名称的大小写

名字的大小写说明声明是哪一类东西。

- 定理，以及所有命题的证明，在`snake_case`中都有名称：`mul_comm`，`le_of_lt`。
- 类型、命题、结构和类在`UpperCamelCase`中都有名称：`Finset`，`LinearMap`，`Module`。
- 函数的大小写与它的返回值相同。`Nat.Prime`返回一个命题，所以用`UpperCamelCase`。`Nat.succ`和`Finset.card`返回数，所以用`lowerCamelCase`。
- `UpperCamelCase`中的一个名称若是定理名称的一部分，则用`lowerCamelCase`标注：`Nat.prime_def_lt`是关于`Nat.Prime`的一个定理。

## 符号如同词语

下表给出常见符号对应的单词。

| 符号 | 词义 | 符号 | 词义 | 符号 | 词义 |
| --- | --- | --- | --- | --- | --- |
| `+` | `add` | `≤` | `le` | `0` | `zero` |
| `*` | `mul` | `<` | `lt` | `1` | `one` |
| `-`（二进制）| `sub`| `=`| `eq`| `⊆`| `subset` |
| `-`（一元） | `neg` | `≠` | `ne` | `∣` | `dvd` |
| `/` | `div` | `¬` | `not` | `∈` | `mem` |
| `⁻¹` | `inv` | `↔` | `iff` | `∑` | `sum` |
| `^` | `pow` | `∧`, `∨` | `and`, `or` | `∘` | `comp` |

关于$0$的一些事实有各自的名称：`pos`用于`0 < a`，`nonneg`用于`0 ≤ a`，`neg`用于`a < 0`，`nonpos`用于`a ≤ 0`，`ne_zero`用于`a ≠ 0`。Mathlib 以`≤`和`<`陈述事实，而非以`≥`和`>`，因此带有`ge`或`gt`的名称较为罕见：`ne_of_gt`是一个例子，其前提为`b < a`。定律的名称通常很简短：`comm`、`assoc`、`refl`、`symm`、`trans`、`antisymm`、`cancel`、`inj`。

词语依照符号的顺序排列，因此`mul_add`是关于`a * (b + c)`，`add_mul`是关于`(a + b) * c`。对于方程，名称通常仅描述左边部分：`zero_add`是`0 + a = a`，`two_mul`是`2 * n = n + n`。

## 结论与假设

名字先给出结论。假设跟在`_of_`后面，按出现的顺序排列。@fig:mlib-name-parts把两个名字拆成若干部分。

::: figure fig:mlib-name-parts {fig=f4-mlib-name-parts width=0.65}
Mathlib 的两个名字拆成的单词。`Nat.succ_le_iff`在命名空间`Nat`中，它的单词是等式左边的符号，然后是`iff`。`le_of_lt`先给结论起名为`le`，然后是`of`，再是它的假设`lt`。
:::

陈述为`↔`的定理先给左边起名，然后是`iff`；如果左边不足以区分该定理，就两边都起名。许多名字省略了从上下文中就能看出的假设。下表给出该版本中的名字及其陈述，按`#check`打印的样子列出。

| 名称 | 陈述 | 读法 |
| ------------------------ | ---------------------------------- | ------------------------------------ |
| `le_of_lt` | `a < b → a ≤ b` | `le`，来自`lt` |
| `lt_of_le_of_lt` | `a ≤ b → b < c → a < c` | `lt`，由`le`和`lt`得出 |
| `mul_pos` | `0 < a → 0 < b → 0 < a * b` | `a * b`为正数 |
| `sq_nonneg` | `0 ≤ a ^ 2` | 平方不为负 |
| `ne_of_gt` | `b < a → a ≠ b` | `ne`，来自`gt` |
| `Nat.succ_le_iff` | `m.succ ≤ n ↔ m < n` | 左侧，然后 `iff` |
| `not_lt` | `¬a < b ↔ b ≤ a` | 只取左边 |
| `lt_iff_le_and_ne` | `a < b ↔ a ≤ b ∧ a ≠ b` | 两边 |
| `Nat.pos_of_ne_zero` | `n ≠ 0 → 0 < n` | `pos`，来自`ne_zero` |
| `Finset.card_le_card` | `s ⊆ t → s.card ≤ t.card` | 只看结论 |
| `Nat.Prime.two_le` | `Nat.Prime p → 2 ≤ p` | 在假设的命名空间中 |
| `Odd.add_odd` | `Odd a → Odd b → Even (a + b)` | 在第一个假设的命名空间内 |

最后两行展示了点记法中的名称构造：该定理位于其第一个前提类型的命名空间中，因此`hp.two_le`适用于`hp : p.Prime`，如第5.4节所述。

依照这些规则，你可以从一个猜想出发写出证明，而Lean会立刻告诉你这个猜想是否错误：

```lean
example (a b : ℝ) (ha : 0 < a) (hb : 0 < b) : 0 < a * b := mul_pos ha hb
example (a : ℝ) : 0 ≤ a ^ 2 := sq_nonneg a
example (m n : ℕ) (h : m < n) : m.succ ≤ n := Nat.succ_le_iff.mpr h
example (a b : ℤ) (h : a < b) : a ≤ b := le_of_lt h
example (a b c : ℝ) (hc : 0 < c) (h : a * c ≤ b) : a ≤ b / c := (le_div_iff₀ hc).mpr h
```

## 左、右、素数和下标

当两个定理仅在项的两侧不同时，`left`和`right`指明了哪一侧。减法的两个消去定律：

```lean
#check add_sub_cancel_left
#check add_sub_cancel_right
```

```text
add_sub_cancel_left.{u_3} {G : Type u_3} [AddCommGroup G] (a b : G) : a + b - a = b
add_sub_cancel_right.{u_1} {G : Type u_1} [AddGroup G] (a b : G) : a + b - b = a
```

单词指的是哪一项，各个定理族的选择不同，而且选择可能改变。2023 年末，`add_le_add_left`陈述的是`b ≤ c → a + b ≤ a + c`，固定项`a`在左边。在当前版本中，它陈述的是另一种形式：

```lean
#check add_le_add_left
```

```text
add_le_add_left.{u_1} {α : Type u_1} {b c : α} [Add α] [LE α] [i : AddRightMono α] (bc : b ≤ c) (a : α) :
  b + a ≤ c + a
```

所以用之前先用`left`或`right`查一下这个名字。撇号`'`标记某个定理的变体，去掉撇号就是该定理本身的名字，通常假设不同或类型类更弱。下标`₀`标记适用于带零的结构（如带零的域或带零的群）的版本：`le_div_iff₀`需要`0 < c`，并且对任何有序的`GroupWithZero`都成立。

## 查找名称

当规则得出的名字不存在时，Lean 会提示`Unknown identifier`。这时，第 1.6 节的策略`exact?`会在库中搜索能完成目标的定理。第 6 章介绍这种搜索和其他搜索方式：按陈述的形式查找，以及按文字描述查找。

::: check chk:mlib-naming
1. 猜一猜定理`a * b = b * a`和定理`0 ≤ a → 0 ≤ b → 0 ≤ a + b`的名字。
2. 读出`Nat.lt_succ_iff`的陈述。
3. `div_self`说的是什么？它必须有什么假设？
:::
