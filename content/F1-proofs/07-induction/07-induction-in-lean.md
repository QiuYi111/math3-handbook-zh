---
title: 在Lean中的归纳法
---

本节在Lean中证明本章的两个结论：高斯和与奇数之和。和@sec:functions-in-lean一样，不必运行Lean也能读懂。目的是让你看到基础情形和归纳步骤的形式，而这种形式可以由机器检查。你还会看到Lean给出的两个目标的结构。

## Lean 中的自然数

Lean按@def:natural-numbers的方式，用零和后继来定义自然数：

```lean
inductive Nat where
  | zero : Nat
  | succ (n : Nat) : Nat
```

这表示：一个自然数要么是`zero`，要么是`succ n`，其中`n`是一个自然数，且没有其他情况。Lean 将`ℕ`记作`Nat`，将`0`记作`zero`，将`n + 1`记作`succ n`。“没有其他情况”就是归纳公理。基于这个定义，Lean 自身建立了归纳原理`Nat.rec`，并接受关于`ℕ`的递归定义。

## 由递归定义的和

下面是由递归定义的和$0 + 1 + \dots + n$，定义方式与@def:sum-notation相同：

```lean
def sumTo : ℕ → ℕ
  | 0 => 0
  | n + 1 => sumTo n + (n + 1)

#eval sumTo 100   -- 5050
```

带`|`的两行是递归的两个方程：0处的值，以及由$n$处的值得到$n + 1$处的值。Lean检查右边每次调用`sumTo`时数值都更小，因此这个定义确定了一个函数，正如@prop:recursion-unique所述。命令`#eval`算出@sec:induction-proofs故事中的值5050。

## 归纳法策略

现在来看这个函数的高斯和@prop:gauss-sum。我们把它写成不含除法的$2 \cdot \operatorname{sumTo}(n) = n(n + 1)$，因为`ℕ`中的除法会向下取整：

```lean
theorem two_mul_sumTo (n : ℕ) : 2 * sumTo n = n * (n + 1) := by
  induction n with
  | zero => rfl
  | succ k ih =>
    rw [sumTo, mul_add, ih]
    ring
```

策略 `induction n` 把@thm:induction用于目标。它留下两个目标，分别对应`ℕ`定义中的一行。

- 目标`zero`是基础情形：`2 * sumTo 0 = 0 * (0 + 1)`。两边算出来都是0，`rfl`（取自“自反性”）通过计算检查它们相等。
- 目标`succ k ih`是归纳步骤。Lean给它一个数`k`，并给出归纳假设`ih : 2 * sumTo k = k * (k + 1)`。目标是`2 * sumTo (k + 1) = (k + 1) * (k + 1 + 1)`。

`succ`后面的名字`k`和`ih`由我们选择。它们相当于@sec:induction-proofs模板中的“设$k \in \mathbb{N}$，并假设$P(k)$”。

在归纳步骤中，`rw [sumTo]` 用定义中的第二个等式改写`sumTo (k + 1)`，于是目标变成`2 * (sumTo k + (k + 1)) = ...`。然后`mul_add` 展开括号，得到`2 * sumTo k + 2 * (k + 1)`。接着`rw [ih]` 使用归纳假设，把`2 * sumTo k`换成`k * (k + 1)`。剩下的就是等式
$$ k(k + 1) + 2(k + 1) = (k + 1)(k + 2) , $$
这是初等代数。`ring`策略证明由交换环的规则推出的等式，从而完成目标。这就是@prop:gauss-sum证明中的那串步骤。

## 数学库中的求和

Mathlib 将和 $\sum_{i=0}^{n-1} f(i)$ 写作 `∑ i ∈ Finset.range n, f i`。这里 `Finset.range n` 是有限集合 $\{0, 1, \dots, n - 1\}$，共有 $n$ 个元素。引理 `Finset.sum_range_succ` 是 @def:sum-notation 的递归规则：
$$ \sum_{i=0}^{n} f(i) = \left( \sum_{i=0}^{n-1} f(i) \right) + f(n) . $$
借助它，Mathlib 中高斯和的证明具有相同的结构：

```lean
theorem gauss_sum (n : ℕ) :
    2 * (∑ i ∈ Finset.range (n + 1), i) = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, mul_add, ih]
    ring
```

现在基础情形是 `2 * (∑ i ∈ Finset.range 1, i) = 0 * (0 + 1)`，战术 `simp`将两边都化简为 0。奇数之和，@ex:ind-odd-sum，是相同证明但使用了不同的项：

```lean
theorem odd_sum (n : ℕ) :
    ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

这里求和有$n$项，即$1 + 3 + \dots + (2n - 1)$，所以命题不需要错开一位。在归纳步骤中，经过两次重写，目标是$k^2 + (2k + 1) = (k + 1)^2$，`ring`证明了它。

Mathlib用各自的名称收录了本章的许多结果。高斯和为`Finset.sum_range_id_mul_two`，形式是$(\sum_{i < n} i) \cdot 2 = n(n - 1)$；几何和@prop:finite-geometric-sum为`geom_sum_eq`；二项式定理为`add_pow`。阶乘、斐波那契数和二项式系数分别为`Nat.factorial`、`Nat.fib`和`Nat.choose`。Mathlib像@def:binomial-coefficient一样，用帕斯卡法则定义`Nat.choose`，帕斯卡法则是引理`Nat.choose_succ_succ`。从$m$开始的归纳法，如@cor:ind-start-at-m，是`Nat.le_induction`；强归纳法是`Nat.strong_induction_on`。当某个自然数具有某性质时，取@thm:well-ordering中最小的，就是`Nat.find`。

::: check chk:ind-lean
1. `induction n`为陈述`P n`留下了哪两个目标？
2. 在证明`two_mul_sumTo`中，执行`rw [sumTo, mul_add, ih]`之后目标是什么？
3. 为何`two_mul_sumTo`的陈述使用了$2 \cdot \operatorname{sumTo}(n)$而不是$\operatorname{sumTo}(n) = n(n + 1)/2$？
:::
