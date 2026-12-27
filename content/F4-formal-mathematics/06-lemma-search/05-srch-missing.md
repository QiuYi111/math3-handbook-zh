---
title: 当引理不存在时
---

Mathlib 体量庞大，但并非包含所有结论。搜索失败可能意味着该引理以另一种形式存在，也可能根本不存在。本节以一个例子来处理第二种情况：证明该事实，使其更一般化，赋予其名称，并将其置于正确的位置。

## 一个缺失的事实

关于多项式$x^2 - x + 1$的证明需要它对每个实数$x$都为正的事实。前几节中的所有搜索均告失败。

```text
example (x : ℝ) : 0 < x ^ 2 - x + 1 := by exact?
```

```text
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

在 Loogle 中，查询`⊢ 0 < _ ^ 2 - _ + 1`在使用这些常量的 143 个声明中一个也没找到，查询`⊢ 0 < ?x * ?x - ?x + 1`在使用这些常量的 200 个声明中也是一个也没找到。这个事实太特殊，不适合作为 Mathlib 的引理。Mathlib 有它可由其推出的更一般的事实，并希望你自行组合这些事实。

## 证明它

首先在纸上找到一个证明。这个多项式是若干平方项的和加上一个正数：
$$
2(x^2 - x + 1) = (x - 1)^2 + x^2 + 1 .
$$
两个平方都不为负，因此右边至少为 $1$。在 Lean 中，第七章的战术 `nlinarith` 通过乘以并添加假设来寻找这样的和。括号中的提示就是这两个平方：

```lean
example (x : ℝ) : 0 < x ^ 2 - x + 1 := by
  nlinarith [sq_nonneg (x - 1), sq_nonneg x]
```

这完成了目标。如果该事实仅需使用一次，证明可以保留在大证明内部作为 `have`，如 F1 所建议。如果需要再次使用，则应将其制成一个引理。

## 使其一般化

在陈述引理之前，应询问证明中使用了$\mathbb{R}$的哪些性质。该恒等式在每个交换环中都成立。其余部分需要平方非负以及$0 < 1$。因此，该性质在每个具有严格顺序且该顺序尊重运算的交换环中成立，这在Mathlib中是`IsStrictOrderedRing`类，建立在`CommRing`和`LinearOrder`之上（第四章）。@fig:srch-generalize展示了特殊情况与一般情况。

```lean
theorem F4.sq_sub_self_add_one_pos {α : Type*} [CommRing α] [LinearOrder α]
    [IsStrictOrderedRing α] (x : α) : 0 < x ^ 2 - x + 1 := by
  nlinarith [sq_nonneg (x - 1), sq_nonneg x]

example (x : ℝ) : 0 < x ^ 2 - x + 1 := F4.sq_sub_self_add_one_pos x
example (n : ℤ) : 0 < n ^ 2 - n + 1 := F4.sq_sub_self_add_one_pos n
example (q : ℚ) : 0 < q ^ 2 - q + 1 := F4.sq_sub_self_add_one_pos q
```

::: figure fig:srch-generalize {fig=f4-srch-generalize width=0.9}
一个特殊事实和一个给出该事实的普遍引理。特殊事实的证明仅使用了交换环的运算法则以及平方非负的顺序关系，因此该引理对具有这些性质的每种类型$\alpha$都成立。对$\mathbb{Z}$、$\mathbb{Q}$和$\mathbb{R}$的具体情形则无需额外工作即可得出它们各自的事实。
:::

一般引理的证明并不需要更多工夫，它同样适用于整数和有理数。这是第 5.6 节的规则：每个事实只陈述一次，并取其最一般的形式。不要超出证明所允许的范围。该事实在$\mathbb{Z}/3$中不成立：取$x = 2$可得$4 - 2 + 1 = 3 = 0$，而这个环没有这一类的序。

## 给它取个名字

依照第5.5节的约定命名这个引理。结论是`0 < x ^ 2 - x + 1`。一个结论`0 < a`以词`pos`结尾，例如`add_pos`和`Real.exp_pos`。该术语读作`sq`、`sub`、`self`（相同的变量再次出现）、`add`和`one`。因此名称是`sq_sub_self_add_one_pos`。在你的项目中，它属于你自己的命名空间，此处为`F4`，以避免与Mathlib后续添加的名称冲突。

然后按这个名称再搜一次。遵循约定的名称就是 Mathlib 会用的名称，所以`#check sq_sub_self_add_one_pos`会告诉你更新的 Mathlib 是否已经添加了它。在该固定版本处，它报告的是`Unknown constant`。

## 放回原处

在自己的项目中，将引理保存到一个引理文件里，主文件导入该文件，或放在使用它的证明之前。为该引理添加一段文档字符串，说明它所陈述的内容。

要把它加入 Mathlib，按第 5.6 节找到它能合理地放进的最底层文件。引理`sq_nonneg`在`Mathlib.Algebra.Order.Ring.Unbundled.Basic`中，所以靠近它的文件就是合适的位置。这么底层的文件不导入`nlinarith`，因此那里的证明必须直接使用引理本身。评审人员还会问：这个事实是否值得单独成为一个引理。对这么特殊的事实，答案往往是否定的，证明就留在你的项目里。@exr:srch-missing-style要求你完整地写出这样一个引理。

::: check chk:srch-missing
1. 为什么引理中写的是`[CommRing α]`而不是`[Ring α]`？交换律是否被恒等式所需要？
2. 依照事实$0 < x^2 + 1$的约定给出名称，并检查 Mathlib 是否有该名称。
3. 为什么 Mathlib 中低层级的引理必须在没有 `nlinarith`的情况下被证明？
:::
