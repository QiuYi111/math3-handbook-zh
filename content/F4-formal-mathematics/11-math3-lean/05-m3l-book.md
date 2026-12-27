---
title: 从书到 Lean，再回来
---

本节沿两个方向追踪关联：从书中的陈述到它的 Lean 形式，以及从`book.json`回到你读的 PDF。

## 陈述及其关联

在 A1 的 Markdown 中，线性映射的秩–零度定理只是一个带标签的代码块，仅此而已：

```markdown
::: theorem thm:rank-nullity-maps (Rank-nullity theorem)
Let $V$ be a vector space of finite dimension, and let $T \colon V \to W$ be linear. ...
:::
```

在固定提交处的`book.json`中，标签`thm:rank-nullity-maps`属于定理`Math3.A1.finrank_eq_finrank_ker_add_finrank_range`，位于`Math3/A1/Ch06LinearMaps.lean`第 164 至 172 行，状态为`proved`。构建本书时，PDF 在定理后印出一个小标记和这个名称，形式化陈述的附录中也会列出它。

手册的工具`mhb check`从文本一侧检查关联。每个定义、定理、命题、引理和推论都需要在`book.json`中有对应项，或者给出理由`lean="none: ..."`。缺少对应项只是警告，因为 Lean 代码跟着文本走，可能晚些才有。如果对应项的声明含有`sorry`或其他公理，在中学和本科阶段算作错误。本卷许多陈述讲的是 Lean 本身，所以它们带有理由，如@def:m3l-tie所示。

## 从书中到 Lean 的一道习题

标有`lean=true`的习题有三种形式，一个标签把它们连起来。@fig:m3l-exercise-flow展示了 A1 中习题`exr:eig-commuting`的流程。

::: figure fig:m3l-exercise-flow {fig=f4-m3l-exercise-flow width=1.0}
一道习题出现在三个地方。书中用文字表述。库`Exercises`用带同一标签的`def`类型`Prop`表述它，旁边是一个含`sorry`的占位。库`Solutions`用同一标签证明它。`book.json`中该标签有两个条目：状态为`stated`的习题，和状态为`proved`的解答。
:::

下面是一个小习题的同样模式，文件已在固定提交处检验过。陈述带有标签。没有标签的占位含`sorry`。

```lean
import Mathlib.Algebra.BigOperators.Intervals
import Mathlib.Tactic.Ring
import Math3.Core

namespace Math3.Exercises.F4

/-- **Exercise (sum of odd numbers).** The first `n` odd numbers add up to `n ^ 2`. -/
@[book "exr:m3l-odd-sum"]
def OddSum : Prop :=
  ∀ n : ℕ, ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2

end Math3.Exercises.F4
```

```text
/-- Replace `sorry` by your proof. -/
theorem oddSum : OddSum := by
  sorry
```

解答在另一个库和另一个命名空间中，并带有该习题的标签。

```lean
namespace Math3.Solutions.F4

@[book "exr:m3l-odd-sum"]
theorem oddSum : Math3.Exercises.F4.OddSum := by
  intro n
  induction n with
  | zero => simp
  | succ k ih => rw [Finset.sum_range_succ, ih]; ring

end Math3.Solutions.F4
```

`checkaxioms`接受这个占位，因为它在`Exercises`中且没有标签。如果陈述或解答用了`sorry`，它就会拒绝。

## 做练习题

要在 Lean 中完成某一卷的练习，请克隆 math3-lean，运行`lake exe cache get`获取已编译好的 Mathlib，再运行一次`lake build`。然后在`Math3/Exercises/`中打开该章的文件，把一个`sorry`替换成你自己的证明，并用`#print axioms`检查。解答在`Math3/Solutions/`中。请先自己尝试，再阅读解答。

## 绳索的延伸长度

@fig:m3l-coverage按各卷统计：有代码库的卷中，正文正式陈述的总数，以及在固定版本处已与 Lean 声明建立关联的陈述数。

::: figure fig:m3l-coverage {fig=f4-m3l-coverage width=1.0}
各卷在固定版本处与 Lean 声明建立关联的正式陈述，按其状态分为三类：已在`book.json`中关联，附有理由`lean="none: ..."`，或两者皆无。F1、A1、N1、S1、S11 和 S23 的每条陈述都已关联或附有理由。A2、N2 和 D1 有代码库，但尚无关联；P1 已关联到其第 8 章。计数来自手册的 Markdown 及其附带的`book.json`副本。
:::

第一学年的各卷由一位 Lean 编写者在正文定稿后补写 Lean 代码，逐章建立关联（尚未建立的也将按此进行）。本卷也将以同样方式建立它的代码库。

::: check chk:m3l-book
1. 哪个 Lean 声明和文件对应`thm:rank-nullity-maps`？
2. 为什么`checkaxioms`接受占位符，却不接受含有`sorry`的证明？
3. @fig:m3l-coverage中哪些卷有既未关联也未给出理由的陈述？
:::
