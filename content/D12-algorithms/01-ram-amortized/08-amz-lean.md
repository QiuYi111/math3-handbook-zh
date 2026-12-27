---
title: 精益中的成本
---

兰兰不知道“RAM”这个词，Mathlib 也没有程序运行时间的概念。通常的做法是，在算法旁边写出步骤计数函数，并证明关于该函数的事实。本节对欧几里得算法和二进制计数器采用这种方式，并验证动态数组副本的总和。这些代码使用 Lean 4.36.0 和 Mathlib 编译通过。本章中的潜在方法及界限目前未包含在 Mathlib 中。

## 步数计数器

函数`euclidSteps a b`计算循环@alg:euclid的迭代次数。它在$(b, a \bmod b)$上递归调用自身，正如循环所做。Lean仅接受具有每次调用都递减的度量的递归，而@prop:amz-euclid-variant就是这种度量。第`termination_by b`行命名该度量，第`decreasing_by`行证明当$b \neq 0$成立时，$a \bmod b < b$成立。

```lean
/-- The number of passes of Euclid's loop on `(a, b)`. -/
def euclidSteps (a b : ℕ) : ℕ :=
  if h : b = 0 then 0 else 1 + euclidSteps b (a % b)
termination_by b
decreasing_by exact Nat.mod_lt a (Nat.pos_of_ne_zero h)

#eval euclidSteps 89 55   -- 9

theorem euclidSteps_le (a b : ℕ) : euclidSteps a b ≤ b := by
  induction b using Nat.strong_induction_on generalizing a with
  | _ b ih =>
    rw [euclidSteps]
    split_ifs with h
    · omega
    · have hr := Nat.mod_lt a (Nat.pos_of_ne_zero h)
      have := ih (a % b) hr b
      omega
```

斐波那契数对（89, 55）需要 9 次操作。该定理是@prop:amz-euclid-variant的第一个上界，最多$b$次操作，由强归纳法（@thm:strong-induction）对$b$进行证明。策略`rw [euclidSteps]`展开定义的一步，而`split_ifs`给出两种情形$b = 0$和$b \neq 0$。在第二种情形中，归纳假设在$a \bmod b < b$处给出，第一次操作后最多有$a \bmod b$次操作，而`omega`再加 1。上界$2 \lfloor \log_2 b \rfloor + 2$需要@prop:div-euclid-halving，并进行两次操作的归纳。

## 计数器

计数器是一个按最低位优先排列的位列表。函数`incr`返回新的列表以及翻转的位数，函数`run n`返回在$n$递增之后的位以及总的翻转次数。

```lean
/-- One increment of a binary counter, lowest bit first.
It returns the new bits and the number of bits flipped. -/
def incr : List Bool → List Bool × ℕ
  | [] => ([true], 1)
  | false :: bs => (true :: bs, 1)
  | true :: bs => (false :: (incr bs).1, (incr bs).2 + 1)

/-- The bits after `n` increments from zero, and the total number of flips. -/
def run : ℕ → List Bool × ℕ
  | 0 => ([], 0)
  | n + 1 => ((incr (run n).1).1, (run n).2 + (incr (run n).1).2)

#eval run 16   -- ([false, false, false, false, true], 31)

example : ∀ n < 65, (run n).2 + (run n).1.count true = 2 * n := by decide
```

输出指出，16 次增量使位模式 10000 不变，并翻转 31 个位，如@fig:amz-counter所示。最后一行是形式为$\text{flips} + s(n) = 2n$的@thm:amz-counter，其中`count true`是“1”的个数$s(n)$。策略`decide`对每个$n < 65$进行判断，因此检查了 65 种情况。这只是一个测试，而非对所有$n$的证明。对所有$n$的证明将遵循@ex:amz-counter-potential的潜在论证，其中“1”的个数为$\Phi$。

## 对数与数组的复制

Mathlib 中对自然数定义了两个二进制对数。`Nat.log 2 n`是$\lfloor \log_2 n \rfloor$，而`Nat.clog 2 n`是$\lceil \log_2 n \rceil$。@thm:amz-dynamic-array的证明将副本$1 + 2 + \dots + 2^j$与$2^j \le n - 1$相加，下一个列表验证这个和小于$2n$。

```lean
/-- 1 + 2 + 4 + ⋯ + 2^(k-1) = 2^k - 1. -/
theorem sum_pow_two (k : ℕ) : ∑ j ∈ Finset.range k, 2 ^ j + 1 = 2 ^ k := by
  induction k with
  | zero => simp
  | succ k ih => rw [Finset.sum_range_succ, pow_succ]; omega

/-- The doubling array copies 2^j items for each 2^j ≤ n - 1: fewer than 2n in all. -/
theorem copies_lt (n : ℕ) (hn : 2 ≤ n) :
    ∑ j ∈ Finset.range (Nat.log 2 (n - 1) + 1), 2 ^ j < 2 * n := by
  have h1 : ∑ j ∈ Finset.range (Nat.log 2 (n - 1) + 1), 2 ^ j < 2 ^ (Nat.log 2 (n - 1) + 1) :=
    Nat.geomSum_lt le_rfl (fun k hk => Finset.mem_range.mp hk)
  have h2 : 2 ^ Nat.log 2 (n - 1) ≤ n - 1 := Nat.pow_log_le_self 2 (by omega)
  rw [pow_succ] at h1
  omega

example (n : ℕ) : n < 2 ^ (Nat.log 2 n + 1) := Nat.lt_pow_succ_log_self (by norm_num) n
example (n : ℕ) : n ≤ 2 ^ Nat.clog 2 n := Nat.le_pow_clog (by norm_num) n

#eval (Nat.log 2 1000, Nat.clog 2 1000)   -- (9, 10)
```

第一个定理是等比求和，用`Finset.sum_range_succ`对n做归纳证明。第二个不用它。它用上界`Nat.geomSum_lt`，即互不相同的2的幂$2^j$（满足$j < k$）之和小于$2^k$，以及事实`Nat.pow_log_le_self`，即$2^{\lfloor \log_2 m \rfloor} \le m$。然后`omega`收尾，因为对最大的$j$有$2^{j+1} = 2 \cdot 2^j \le 2(n - 1)$。最后两个例子是Mathlib中对取整和取顶的定义，末行表明$2^9 \le 1000 \le 2^{10}$。
