---
title: 结构化证明
---

一个十行的证明可以看作是一份列表。一个五十行的证明则需要结构：读者必须清楚哪些事实已被证明、证明的顺序，以及每个情况的结束位置。Lean 提供了这些工具，而这些工具与纸面上的证明所使用的完全相同：命名步骤、目标的简化，以及分情况讨论。

## 步骤名称：拥有与足够

策略`have h : A := by tac`证明事实`A`，并将其添加到上下文中，命名为`h`。这对应于纸上证明中的“首先我们证明$A$”这一步骤。策略`suffices h : A by tac`则相反：它表示`A`已足够，而块`tac`从`h : A`出发证明了目标。之后，目标变为`A`。

```lean
example (n : ℕ) (h : 3 ≤ n) : 9 ≤ n ^ 2 := by
  suffices h' : 3 * 3 ≤ n * n by
    rw [sq]
    exact h'
  exact Nat.mul_le_mul h h
```

第一个方块说明$3 \cdot 3 \le n \cdot n$已足够，因为$n^2 = n \cdot n$和$3 \cdot 3$计算得$9$。最后一行通过将两个不等式相乘证明了简化后的目标。在纸上这可以表述为“只需证明$9 \le n \cdot n$，而这由$3 \le n$得出”。使用`suffices`表示当简化是证明思路时，使用`have`表示当简化是一个事实时。

两种策略都构建同一类项：一个`A`的证明，以及一个将`h`指向该证明的目标证明。它们的区别在于书写这两个部分的顺序。

## 多个目标同时存在

一个策略产生的目标往往需要相同的证明。两个工具可以避免重复。`all_goals tac`在每个目标上运行`tac`。组合器`t <;> s`运行`t`，然后在每个由`t`生成的目标上运行`s`。

```lean
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : (p ∧ q) ∧ r := by
  refine ⟨⟨?_, ?_⟩, ?_⟩
  all_goals assumption
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : (p ∧ q) ∧ r := by
  refine ⟨⟨?_, ?_⟩, ?_⟩ <;> assumption
```

在`refine`之后，有三个目标，Lean 以使出这些目标的战术来命名它们：

```text
case refine_1
p q r : Prop
hp : p
hq : q
hr : r
⊢ p

case refine_2
p q r : Prop
hp : p
hq : q
hr : r
⊢ q

case refine_3
p q r : Prop
hp : p
hq : q
hr : r
⊢ r
```

策略`assumption`以相同类型的假设关闭一个目标，因此它关闭了全部三个目标。策略`any_goals tac`类似于`all_goals`，但当`tac`在至少一个目标上成功时即可生效。当各个目标相似时，使用这些工具。当每个目标都需要独立证明时，为每个目标设置一个焦点点会更清晰。

## 按姓名分类

策略`case name => tac`聚焦于列表中无论位置如何的名为`name`的目标。使用`induction`和`cases`时，这些名称是构造函数的名称：

```lean
example (n : ℕ) : 0 + n = n := by
  induction n
  case zero => rfl
  case succ k ih => rw [Nat.add_succ, ih]
```

直线`case succ k ih =>`也命名了该情形的变量：`k`的`k + 1`以及归纳假设`ih : 0 + k = k`。没有名称时，Lean会赋予它们无法在证明中使用的名称，这些名称在信息视图中以斜线标出。形式`induction n with`以及第`| zero => ...`和`| succ k ih => ...`行，如同@sec:tac-basic所示，也起到了同样的作用。

## 目标之树

归纳法构成一棵树：根节点是目标，其下方是每种战术留下的子目标。F1 第七章的公式$2 \sum_{i=0}^{n} i = n(n+1)$如下：

```lean
theorem F4.sum_id (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, mul_add, ih]
    ring
```

@fig:tac-goal-tree展示了目标。在情况`succ`中，`Finset.sum_range_succ`将求和的最后一项单独取出，`mul_add`将因子$2$分配到两部分上，`ih`将$2 \sum_{i=0}^{k} i$替换为$k(k + 1)$。剩下的目标是一个多项式恒等式，而`ring`证明了它。

::: figure fig:tac-goal-tree {fig=f4-tac-goal-tree width=1.0}
证明`F4.sum_id`的目标，其中`Finset.range`写作`range`。策略`induction`把目标分成`zero`和`succ`两种情形，情形`succ`带有假设`ih`。每条路径都以没有目标的方框结束。证明文本按从左到右的遍历顺序，列出这棵树中的策略。
:::

## 一个更长的证明

这是F1的引理，也是证明$\sqrt 2$是无理数的第一步：如果$n^2$是偶数，那么$n$也是偶数。

```lean
theorem F4.even_of_sq_even (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  by_contra hn
  have hodd : Odd n := Int.not_even_iff_odd.mp hn
  obtain ⟨k, rfl⟩ := hodd
  have hsq : ¬Even ((2 * k + 1) ^ 2) := by
    rw [Int.not_even_iff_odd]
    exact ⟨2 * k ^ 2 + 2 * k, by ring⟩
  exact hsq h
```

证明的结构与纸上的证明相同。假设$n$不是偶数。那么$n$是奇数，所以$n = 2k + 1$。模式`rfl`在`obtain`中把$2k + 1$放到$n$出现的每一处，因此`h`变成了关于$(2k + 1)^2$的陈述。接下来，$(2k + 1)^2 = 2(2k^2 + 2k) + 1$是奇数，所以它不是偶数。这与`h`矛盾。

每个`have`都陈述一个事实，并给出它的名称和类型，所以读者不需要信息视图也能跟上证明。`hsq`的证明缩进在它下面，读者可以跳过。

## 布局规则

Mathlib 有一套证明风格，它的规则让长证明更容易读：

- 每行一个策略，除非短策略是用`<;>`或`;`连接的。
- 一个策略产生多个目标时，每个目标前加一个焦点点`·`，每个目标的证明缩进在它对应的点下面。
- 为证明中后续使用的每一个假设赋予一个名称，该名称在假设出现的位置给出：在`intro`、`obtain`、`case`或`have`处。
- 读者需要了解的每个事实，都用`have`给出它和它的类型；当思路是对目标做化简时，用`suffices`。
- 完成的证明中不留下`show_term`或`exact?`。

::: check chk:tac-structure
1. 把上面`suffices`的证明改写一遍，用`have`代替`suffices`。
2. `constructor <;> assumption`和`constructor; assumption`有什么区别？
3. 在`F4.even_of_sq_even`的证明中，`obtain ⟨k, rfl⟩ := hodd`之后的`h`是什么？
:::
