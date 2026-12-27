---
title: 风格与检查工具
---

一个由数百人编写的 240 万行的库，只有风格统一才能保持可读。Mathlib 有风格指南，其中大部分规则由称为*linters*（检查工具）的程序检查，它们在每个拉取请求上运行。有些 linter 在你输入时就运行，另一些则用命令`#lint`按需运行。

## 形式的规则

每个文件都以第 5.3 节的文件头开头，每个定义都有文档字符串，也就是说明它是什么的注释`/-- ... -/`。每行最多 100 个字符。用策略写的证明在陈述那一行的末尾以`by`开头，其中的策略缩进两个空格。函数写作`fun x ↦ x + 1`，用箭头`↦`。

检查风格的 linters 在 Mathlib 中默认开启，在其他项目中默认关闭，除非你手动打开。开启行长检查后，超过 100 个字符的陈述会给出如下警告：

```text
warning: This line exceeds the 100 character limit, please shorten it!

Note: This linter can be disabled with `set_option linter.style.longLine false`
```

其他检查器是Lean的一部分，处处可用。未使用变量的检查器会警告某个假设在证明中未被使用，如`h`在`theorem F4.foo (n : ℕ) (h : 0 < n) : 0 ≤ n := Nat.zero_le n`所示。删除此类假设：每个定理的使用者都必须重新证明该假设。

## 命令 #lint

命令`#lint`在当前文件的声明上运行库的检查工具。该文件有三个错误。

```text
namespace F4

def triple (n : ℕ) : ℕ := 3 * n

theorem triple_pos (n : ℕ) (h : 0 < n) (k : ℕ) : 0 < triple n := by
  unfold triple
  omega

@[simp] theorem triple_zero_add (n : ℕ) : triple (0 + n) = 3 * n := by
  simp [triple]

end F4

#lint only docBlame unusedArguments simpNF
```

该命令会找出全部三项。其报告为错误，因此项目若存在缺陷则无法构建。

```text
-- Found 3 errors in 3 declarations (plus 2 automatically generated ones) in the current file with 3 linters

/- The `docBlame` linter reports:
DEFINITIONS ARE MISSING DOCUMENTATION STRINGS:
This linter can be disabled with `@[nolint docBlame]`. -/
#check F4.triple /- definition missing documentation string -/

/- The `simpNF` linter reports:
SOME SIMP LEMMAS ARE NOT IN SIMP-NORMAL FORM.
Please change the lemma to make sure their left-hand sides are in simp normal form.
To learn about simp normal forms, see
https://leanprover-community.github.io/extras/simp.html#simp-normal-form
and https://lean-lang.org/doc/reference/latest/The-Simplifier/Simp-Normal-Forms/.
This linter can be disabled with `@[nolint simpNF]`. -/
#check F4.triple_zero_add /- Left-hand side simplifies from
  F4.triple (0 + n)
to
  F4.triple n
using
  simp only [*, @zero_add]
Try to change the left-hand side to the simplified term! -/

/- The `unusedArguments` linter reports:
UNUSED ARGUMENTS.
This linter can be disabled with `@[nolint unusedArguments]`. -/
#check F4.triple_pos /- 1 unused argument:
  argument 3: (k : ℕ) -/
```

第一个和最后一个错误是显而易见的：`triple` 没有文档字符串，而 `triple_pos` 有一个它从未使用的参数 `k`。第二个问题需要对 `simp` 作一点说明。属性 `@[simp]` 为战术 `simp` 增加了一个定理，该战术从左到右进行重写。一个项的简化正规形是 `simp` 对其的处理结果。如果一个简化规则的左边不在简化正规形中，则该规则是无用的：`simp` 首先用 `zero_add` 将 `0 + n` 重写为 `n`，之后左边 `triple (0 + n)` 便不再出现。第7章解释了 `simp`。以下是修复了这三个错误的文件。现在 `#lint` 报告所有检查均已通过。

```lean
namespace F4

/-- Three times a natural number. -/
def triple (n : ℕ) : ℕ := 3 * n

theorem triple_pos (n : ℕ) (h : 0 < n) : 0 < triple n := by
  unfold triple
  omega

@[simp] theorem triple_add (m n : ℕ) : triple (m + n) = triple m + triple n := by
  unfold triple
  ring

end F4

#lint only docBlame unusedArguments simpNF
```

## 弃用

数学库中的名称会发生变化，例如第5.5节中的`add_le_add_left`所示。名称更改会破坏使用旧名称的每一个项目，因此旧名称会保留几个月作为*已弃用*的别名。在锚点处，关于素数有无穷多个的定理获得了新名称，文件`Mathlib/Data/Nat/PrimeFin.lean`通过以下这行代码保留了旧名称：

```text
@[deprecated (since := "2026-07-09")] alias infinite_setOf_prime := infinite_setOfPred_prime
```

一个使用旧名称的证明仍然成立，但需附带警告说明新的名称：

```text
example : {p | Nat.Prime p}.Infinite := Nat.infinite_setOf_prime
```

```text
warning: `Nat.infinite_setOf_prime` has been deprecated: Use `Nat.infinite_setOfPred_prime` instead

Hint: Replace the deprecated name:
  Nat.infinite_setOfP̲r̲e̲d̲_prime
```

```lean
example : {p | Nat.Prime p}.Infinite := Nat.infinite_setOfPred_prime
```

日期说明旧名称可以被移除的时间。一个迁移到 Mathlib 新版本的项目，应首先移除每一个弃用警告，然后再进行后续操作。在锚点处，Mathlib 持有 5820 个已弃用的名称，这是通过类似第 5.1 节中测试每个声明是否带有属性 `deprecated`的程序统计得出的。

## 每个事实一个位置。

Mathlib 每个事实仅在最一般的形式下，于其成立的最低文件中声明一次。事实 `a < b → a ≤ b` 等价于 `le_of_lt` 对每个序关系，在 `Order` 文件夹中声明，而不是为 `ℕ`、`ℤ` 和 `ℝ` 分别声明一个定理。拥有 `h : (2 : ℝ) < 3` 的用户会写出 `h.le`，而第 4 章的类实例会找到 `ℝ` 的序关系。两个相同事实的副本会将依赖于它们的定理分割开，每个用户都必须了解两个版本。

一位审稿人询问一个新定理：它是否已存在于库中，或许以更一般的形式存在？它的文件是否足够基础，能被所有需要它的文件所使用？它是否导入了超过实际所需的内容？

::: check chk:mlib-style
1. 为何`#lint`显示错误而非警告？
2. 一个简单规则的左边是`x * 1`。为什么它没有用？
3. 为什么 Mathlib 会持续保留某些已废弃的名称几个月，而不是立即移除？
:::
