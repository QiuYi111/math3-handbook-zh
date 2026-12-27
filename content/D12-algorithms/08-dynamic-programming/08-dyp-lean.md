---
title: Lean 中的递推关系
---

## 斐波那契数列在Mathlib中 {#sec:dyp-lean-link link=F4}

本节把本章与F4联系起来，书中其余部分不依赖它。Mathlib 用循环传递一对数来定义`Nat.fib`，很像`FibTable`的做法，并证明了递推式`Nat.fib_add_two`。代码清单再次把数对版本写成`fibPair`，并证明它算出`Nat.fib`。证明是对$n$的归纳，归纳步就是那个递推式。

```lean
def fibPair : ℕ → ℕ × ℕ
  | 0 => (0, 1)
  | n + 1 => ((fibPair n).2, (fibPair n).1 + (fibPair n).2)

def fastFib (n : ℕ) : ℕ := (fibPair n).1

theorem fibPair_eq (n : ℕ) : fibPair n = (Nat.fib n, Nat.fib (n + 1)) := by
  induction n with
  | zero => simp [fibPair]
  | succ n ih => simp [fibPair, ih, Nat.fib_add_two]

theorem fastFib_eq (n : ℕ) : fastFib n = Nat.fib n := by
  simp [fastFib, fibPair_eq]

#eval fastFib 90
-- 2880067194370816120
```

定理`fibPair_eq`是@sec:dyp-subproblems中循环的不变量：经过$n$步后，数对中存的是$(F_n, F_{n+1})$。第二行每次调用`fibPair`时参数都是同一个$n$。编译后的代码对每个$n$只计算一次数对，所以`#eval fastFib 90`会立即返回。

## 帕斯卡三角形与卡塔兰数

帕斯卡三角形的一行是根据上一行计算出的表格。函数`pascalRow`把这一行与向右平移一位后的自身相加。第一个例子用`decide`将第6行与`Nat.choose`进行核对。第二个是递推关系`Nat.choose_succ_succ`，它给出了填表的规则。第三个是卡塔兰数的递推关系`catalan_succ`，用于计算@sec:dyp-chains中矩阵链乘法的顺序数。

```lean
def pascalRow : ℕ → List ℕ
  | 0 => [1]
  | n + 1 => List.zipWith (· + ·) (0 :: pascalRow n) (pascalRow n ++ [0])

#eval pascalRow 6
-- [1, 6, 15, 20, 15, 6, 1]

example : pascalRow 6 = (List.range 7).map (Nat.choose 6) := by decide

example (n k : ℕ) : (n + 1).choose (k + 1) = n.choose k + n.choose (k + 1) :=
  Nat.choose_succ_succ n k

example (n : ℕ) : catalan (n + 1) = ∑ i : Fin n.succ, catalan i * catalan (n - i) :=
  catalan_succ n

#eval (List.range 8).map catalan
-- [1, 1, 2, 5, 14, 42, 132, 429]
```

## 暴力法求最长公共子序列

定义`lcsLength`直接由@def:dyp-lcs得出。它用`List.sublists`列出`xs`的所有$2^m$子序列，保留其中是`ys`的子序列的那些，再取最大的长度。这是指数级的搜索，@thm:dyp-lcs避开了它；但对于长度为7的单词，只需检查@fig:dyp-lcs-table中的例子即可。

```lean
def lcsLength (xs ys : List Char) : ℕ :=
  ((xs.sublists.filter (fun s => decide (s.Sublist ys))).map List.length).foldr max 0

def x : List Char := ['A', 'L', 'G', 'E', 'B', 'R', 'A']
def y : List Char := ['L', 'I', 'B', 'R', 'A', 'R', 'Y']

#eval lcsLength x y
-- 4

example : ['L', 'B', 'R', 'A'].Sublist x ∧ ['L', 'B', 'R', 'A'].Sublist y := by decide

example : ∀ s ∈ x.sublists, s.Sublist y → s.length ≤ 4 := by decide +kernel

example (s : List Char) : s ∈ x.sublists ↔ s.Sublist x := List.mem_sublists
```

Mathlib 用`List.Sublist s x`表示“$s$是$x$的子序列”，而`List.mem_sublists`说明`x.sublists`恰好列出了这些子序列。第一个例子说明 LBRA 同时是 ALGEBRA 和 LIBRARY 的子序列。第二个例子检查了 ALGEBRA 的全部 128 个子序列，表明长度超过4的子序列都不是 LIBRARY 的子序列。因此$\operatorname{lcs}(\text{ALGEBRA}, \text{LIBRARY}) = 4$，如@fig:dyp-lcs-table所示。选项`decide +kernel`让内核直接求值这一判定过程，对这次搜索来说更快。
