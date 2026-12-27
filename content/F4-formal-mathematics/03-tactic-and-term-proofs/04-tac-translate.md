---
title: 从一种形式到另一种形式
---

本节用到两个工具：`show_term`把策略转换为项，`exact?`在 Mathlib 中搜索能闭合目标的项。

## 策略块的项

策略`show_term tac`运行`tac`，然后以“试试这个”的形式打印`tac`构建出的项。这个块可以是一条策略，也可以是多行，缩进在`show_term`下面。

```lean
example (p q r : Prop) (hpq : p → q) (hqr : q → r) : p → r := by
  show_term
    intro hp
    apply hqr
    apply hpq
    exact hp
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  show_term constructor <;> assumption
```

```text
Try this:
  [apply] exact fun hp => hqr (hpq hp)
Try this:
  [apply] exact ⟨hp, hq⟩
```

第一个项是@fig:tac-opening的项。第二行使用第3.6节的组合子`<;>`：它对`constructor`生成的每个目标运行`assumption`。`assumption`所做的搜索在项中不留痕迹，项就是对`⟨hp, hq⟩`。在编辑器中，点击建议会把`exact ⟨hp, hq⟩`放到`show_term`行的位置。

所以策略证明的项可能比它的搜索短得多，也可能比它的源码长得多。`rw`的项使用了`Eq.mpr`和`congrArg`，第3.5节对此有所说明。读这类项可以了解策略做了什么，但不要把它们粘贴到文件中：作为源码，策略更清楚。

## 在库中搜索

证明中的大多数小目标都是 Mathlib 中已有的事实。策略`exact?`在库中搜索能闭合目标的项：一个引理，应用于目标的假设和变量。策略`apply?`也返回结论与目标匹配的引理，依据这些引理会留下新的目标。

```lean
example (n : ℕ) : n ≤ n + 1 := by
  exact?
example (a b : ℕ) : a + b = b + a := by
  exact?
example (x : ℝ) : 0 ≤ x ^ 2 := by
  apply?
```

```text
Try this:
  [apply] exact Nat.le_add_right n 1
Try this:
  [apply] exact Nat.add_comm a b
Try this:
  [apply] exact sq_nonneg x
```

每条建议给出一个引理的名字，这个名字就是有用的输出。`Nat.le_add_right`表明$n \le n + k$对所有$n$和$k$成立。`sq_nonneg`表明在有序环中，平方数非负。把建议放到文件中`exact?`的位置。搜索要花时间，而 Lean 每次检查文件时都会再搜索一遍。

搜索找不到时，`exact?`会报错。这可能是因为 Mathlib 中没有这种形式的事实，也可能是因为目标为假，或者需要上下文中没有的假设。F1 中的@sec:finding-lemmas给出查找引理的其他方法：按命名规则查引理名，以及查阅 Mathlib 的搜索页面。

## 在策略证明中使用项

两种形式可通过`exact`、`refine`和`have`在每一步混用。因此，用项还是用策略是逐行决定的，而不是为整个证明一次决定。

```lean
example (p q r : Prop) (hp : p) (hqr : q ∧ r) : (p ∧ q) ∧ r := by
  refine ⟨⟨hp, ?_⟩, ?_⟩
  · exact hqr.1
  · exact hqr.2
```

这里，项`⟨⟨hp, ?_⟩, ?_⟩`确定了证明的结构，并给出了已知的部分。两个空洞依次是目标`q`和`r`，每个都用一个投影闭合。好的证明常是这种形式：用项给出框架，用策略填补需要处理的地方。

::: check chk:tac-translate
1. `show_term`会打印`constructor <;> assumption`的`exact ⟨hp, hq⟩`。`assumption`的搜索在项中去了哪里？
2. 为什么要把`exact?`的建议放到文件中`exact?`的位置？
3. 目标是`p ∧ q ∧ r`，`hq : q`是一个假设。执行`refine ⟨?_, hq, ?_⟩`后，还剩哪些目标？
:::
