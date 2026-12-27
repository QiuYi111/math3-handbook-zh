---
title: Lean 中的证明
---

本节用 Lean 写出本章的部分证明。请慢慢读这些代码，把每一行和纸上的证明对照。现在不需要运行它们。在 Lean 里，用`by`引出的证明是一列命令，叫作策略。每个策略都会改变还待证明的内容。

## 目标与上下文

在证明的每一步，Lean 都显示两项内容：上下文，即你已有的对象和假设的清单；目标，即你还需要证明的内容。目标写在符号`⊢`后面。@fig:pf-lean-goal显示的是两个偶数之和的目标与上下文。

::: figure fig:pf-lean-goal {fig=f1-lean-goal-view width=0.9}
Lean 中的上下文与目标。(a) 用`intro`之后：两个整数、两个假设，目标是`Even (m + n)`。(b) 对两个假设都用`rcases`之后：整数$r$和$s$，目标中的$m$和$n$已经替换。
:::

Mathlib 是 Lean 的数学库，其中有词语`Even`和`Odd`。它把`Even n`写成“存在$r$，满足$n = r + r$”，这是$n = 2r$的另一种形式。它把`Odd n`写成“存在$k$，满足$n = 2k + 1$”，与@def:odd的说法相同。

## intro、rcases 与 exact

这里是 Lean 中的@prop:sum-of-odds-even。

```lean
example : ∀ m n : ℤ, Odd m → Odd n → Even (m + n) := by
  intro m n hm hn
  rcases hm with ⟨k, hk⟩
  rcases hn with ⟨l, hl⟩
  exact ⟨k + l + 1, by omega⟩
```

逐行解释：

1. `intro m n hm hn`是“设$m$和$n$为整数，且假设它们是奇数”。它将“对所有”以及目标的假设移入上下文中。
2. `rcases hm with ⟨k, hk⟩`拆解了假设“$m$是奇数”。它给出一个证例`k`和事实`hk : m = 2 * k + 1`。这是“由@def:odd可知，存在一个整数$k$，使得$m = 2k + 1$”。
3. 下一行对$n$做同样的处理，使用字母`l`。Lean 也需要两个字母（@pit:pf-same-letter）。
4. `exact ⟨k + l + 1, by omega⟩`给出了“$m + n$是偶数”的证人$k + l + 1$，以及等式$m + n = (k + l + 1) + (k + l + 1)$的证明。战术`omega`能从假设`hk`和`hl`出发，证明此类关于整数的等式和不等式。

`exact`说：这里是一个目标的完整证明。如果证明不符合目标，Lean 会报错，且该证明不予接受。

## 应用

策略`apply`使用一个结论与目标相匹配的定理。剩余的目标就是该定理的假设。在Mathlib中，`Odd.mul`说明两个奇数的乘积是奇数，正如@prop:pf-odd-product所述。

```lean
example (n : ℤ) (h : Odd n) : Odd (n * n) := by
  apply Odd.mul
  · exact h
  · exact h
```

在`apply Odd.mul`之后有两个目标，`Odd n`和`Odd n`，分别对应每个因式。每个点`·`开始证明一个目标。

## 分类讨论

策略`rcases`也能把“或”拆成两种情况。Mathlib 用`Int.even_or_odd`证明@prop:even-or-odd。这里是@prop:pf-consecutive-product，其中包含@fig:pf-cases-tree的两种情况。

```lean
example (n : ℤ) : Even (n * (n + 1)) := by
  rcases Int.even_or_odd n with ⟨k, hk⟩ | ⟨k, hk⟩
  · exact ⟨k * (2 * k + 1), by rw [hk]; ring⟩
  · exact ⟨(2 * k + 1) * (k + 1), by rw [hk]; ring⟩
```

条形图`|`将两种情形分开。在第一种情形`hk : n = k + k`中，和在第二种情形`hk : n = 2 * k + 1`中。策略`rw [hk]`将`hk`的右边替换为$n$，而`ring`通过代数规则证明该等式成立。

## 逆否命题与反证法

策略`by_contra h`以反证法开始证明。它将目标的否定添加到上下文中作为`h`，新的目标是`False`。以下是@prop:square-even-iff的难点方向。

```lean
example (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  by_contra hn
  rw [Int.not_even_iff_odd] at hn
  have h2 : Odd (n ^ 2) := hn.pow
  rw [← Int.not_even_iff_odd] at h2
  exact h2 h
```

第二行把“$n$不是偶数”改写为“$n$是奇数”，和纸笔证明中的@prop:even-or-odd一样。第三行用到奇数的平方还是奇数。第四行由此得到“$n^2$不是偶数”。最后一行把它与`h`合起来，后者说$n^2$是偶数。从一个命题及其否定可以推出`False`。

@sec:proof-by-contradiction的定理在 Mathlib 中记为 `irrational_sqrt_two`。其陈述为 `Irrational √2`，其中 `Irrational x`表示 $x$不等于任何有理数。Mathlib 中该定理的证明运用了关于素数的更一般事实。

## 反例

在Lean中，反例是一个否定命题的证明。目标`¬ ∀ n, ...`表示“如果这对所有$n$成立，那么`False`”。因此我们假设该命题成立，并将其应用于反例。

```lean
example : ¬ ∀ n : ℕ, Nat.Prime (n ^ 2 + n + 41) := by
  intro h
  have h40 := h 40
  norm_num at h40
```

这里`h 40`说明$40^2 + 40 + 41$是质数。策略`norm_num`计算这个数，找到因子41，从而将`h40`变为`False`。这是@ex:pf-euler-fails的三行代码。

::: check chk:pf-lean
1. 在第一个列表中，位于`rcases hn with ⟨l, hl⟩`行之后的上下文和目标是什么？
2. 在第一个列表中，将该陈述改为`Even (m - n)`。哪一行也必须更改，以及如何更改？
3. 在`apply`的列表中，为什么`apply Odd.mul`之后有两个目标？
:::
