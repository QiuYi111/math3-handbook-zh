---
title: 练习
---

::: exercise exr:lp-find-goal {level=1}
对每个断言，把目标改写成“设……则……”的形式，写出适合它的证明方法，并写出证明的第一句和最后一句。

1. 对所有整数$a$和$b$，若$a \mid b$，则$a^2 \mid b^2$。
2. 函数$f : \mathbb{R} \to \mathbb{R}$是双射，其中$f(x) = 3x - 7$。
3. 对每一个$n \geq 1$，$1 + 3 + \dots + (2n - 1) = n^2$。
4. 没有最大的偶数。
:::

::: exercise exr:lp-find-fault {level=1}
每个证明都有一处错误。找出有错误的那一行，用@sec:common-faults中的词说出错误的名字，并说明该断言是否正确。

1. 命题：如果$n^2$是奇数，则$n$是奇数。“证明：设$n$是奇数，$n = 2k + 1$。则$n^2 = 4k^2 + 4k + 1$是奇数。”
2. 命题：对所有集合$A$、$B$、$C$，若$A \cup B = A \cup C$，则$B = C$。“证明：从两边去掉$A$。”
3. 断言：$x^2 - 5x + 6 = 0$的解是 2 和 3，没有别的解。“证明：$x^2 - 5x + 6 = (x - 2)(x - 3)$。除以$x - 2$，得到$x = 3$；再除以$x - 3$，得到$x = 2$。”
4. 断言：对每个实数$x > 0$，都有实数$y > 0$使得$y < x$成立，所以存在最小的正实数。“证明：设$x > 0$，并设$y = x / 2$。”
:::

::: exercise exr:lp-words {level=1}
用@sec:writing-proofs的语言改写下面的证明：每句话只写一个断言，每一步都给出理由，不用符号代替文字。“$m$是奇数$\Rightarrow$$m = 2k+1$，$n$是奇数$\Rightarrow$$n = 2k+1$，$m + n = 4k + 2 = 2(2k+1)$$\therefore$是偶数。”然后找出其中与文字无关的第二处错误。
:::

::: exercise exr:lp-lean-odd-square {level=1 lean=true}
完成证明：奇数的平方是奇数。在 Mathlib 中，`Odd n`写作“存在`k`，使得`n = 2 * k + 1`”。

```lean
example (n : ℤ) (h : Odd n) : Odd (n ^ 2) := by
  rcases h with ⟨k, hk⟩
  use sorry
  rw [hk]
  ring
```

先在纸上找出见证人。
:::

::: exercise exr:lp-lean-subset-trans {level=1 lean=true}
用Lean证明$A \subseteq B$和$B \subseteq C$推出$A \subseteq C$。先在纸上写出证明过程，然后使用`intro`和`exact`。

```lean
example {α : Type} (A B C : Set α) (h1 : A ⊆ B) (h2 : B ⊆ C) : A ⊆ C := by
  sorry
```

提示：`h1`是一个将`x ∈ A`的证明转化为`x ∈ B`的证明的函数。
:::

::: exercise exr:lp-rewrite-proof {level=2}
这是一个证明的初稿。请按@sec:writing-proofs的顺序，把它改写成规范的形式。

“断言：$\sqrt{3}$是无理数。我们需要$\sqrt3 \neq a/b$。所以$3b^2 = a^2$，这意味着$3 \mid a^2$，从而$3 \mid a$（质数），所以$a = 3c$，$3b^2 = 9c^2$，$b^2 = 3c^2$，同样，所以$3 \mid b$，但这是最简分数。完毕。”

指出哪一步使用了第八章或第九章中的知识，以及具体是哪个知识点。
:::

::: exercise exr:lp-converse-proof {level=2}
一个学生用下面的推理链证明“对所有实数$x$，$x^2 + 1 \geq 2x$”：“$x^2 + 1 \geq 2x$，所以$x^2 - 2x + 1 \geq 0$，所以$(x - 1)^2 \geq 0$，成立。”

1. 这个学生证明了什么？
2. 写出一个正确的证明，并按正确顺序排列。
3. 找出一个形式相同的断言：它的推理链也属于同一类，最后得到一个真命题，但这个断言是假的。
:::

::: exercise exr:lp-lean-dvd-trans {level=2 lean=true}
将@ex:lp-dvd-trans的证明修改为：若$a \mid b$，则$a \mid bc$，对所有整数$a$、$b$和$c$成立。

```lean
example (a b c : ℤ) (h : a ∣ b) : a ∣ b * c := by
  sorry
```

你用哪个证人配合`use`？
:::

::: exercise exr:lp-lean-decide-omega {level=2 lean=true}
对每个陈述，判断是`decide`还是`omega`能证明它，还是两者都不能，然后在 Lean 中检验你的答案。

1. `∀ n < 10, n ^ 2 % 3 ≠ 2`
2. `∀ n : ℕ, n % 6 = 5 → n % 3 = 2`
3. `∀ n : ℕ, n ^ 2 % 3 ≠ 2`
4. `(2 : ℕ) ^ 10 = 1024`

对于两者都不能证明的陈述，请在纸上给出证明。
:::

::: exercise exr:lp-lean-fix-statement {level=2 lean=true}
下面每条 Lean 陈述都没有说清其注释里写的内容。说出原因，并改正它。

```lean
-- n - 2 + 2 = n for each natural number n
theorem s1 (n : ℕ) : n - 2 + 2 = n := sorry
-- the square of each real number is at least 0, and 0 only for 0
theorem s2 (x : ℝ) : 0 ≤ x ^ 2 := sorry
-- there are infinitely many even numbers
theorem s3 : ∃ n : ℕ, Even n := sorry
-- a / b * b = a for rational numbers
theorem s4 (a b : ℚ) : a / b * b = a := sorry
```
:::

::: exercise exr:lp-formalize-three {level=3 lean=true}
将每个陈述用 Lean 写出并证明它。

1. 对每个自然数$n$，$3 \mid n^3 + 2n$。使用归纳法，见第七章。
2. 对每个自然数$n$，$n^2 \bmod 3 \neq 2$。分$n$除以 3 的余数三种情况讨论，见@thm:division-algorithm。
3. 对于所有整数 $d$、$a$、$b$、$u$ 和 $v$，如果 $d \mid a$ 且 $d \mid b$，则 $d \mid ua + vb$。这是 @prop:divides-rules 的第三部分。

先在纸上写出每个证明，然后比较两者。
:::

::: exercise exr:lp-intent {level=3}
对每一个陈述，用文字说明它的含义，并判断它是否符合其名称的表述。如果不符合，写出一个更准确的陈述。

1. `theorem sqrt_two_irrational : ¬ ∃ q : ℚ, q = 2 * q`
2. `theorem cantor (f : ℕ → Set ℕ) : ∃ A : Set ℕ, A = A`
3. `theorem pigeonhole (f : Fin 5 → Fin 4) : ∃ i j, f i = f j`
4. `theorem div_cancel (a b : ℕ) : a * b / b = a`
:::

::: exercise exr:lp-find-lemmas {level=3 lean=true}
使用 `exact?`、`#check` 或文档查找这些事实的 Mathlib 名称，并用 `#check` 进行测试。

1. 如果对自然数有$a \mid b$和$b \mid a$，则$a = b$。
2. 对于整数，$\gcd(a, b) \mid a$。
3. 两个正实数的乘积是正数。
4. 每一个自然数$n \geq 2$都有一个质因数。
5. 如果$f$和$g$是单射的，则$g \circ f$也是单射的。
:::

::: exercise exr:lp-infinitely-many-primes {level=4 lean=true source=joyce1996b}
用 Lean 证明素数有无穷多个，不使用`Nat.exists_infinite_primes`，也不使用`Nat.infinite_setOf_prime`。依照欧几里得（《几何原本》第九卷，命题 20）的方法，按@ex:lp-euclid的形式来证明。

1. 证明`∃ p, n < p ∧ p.Prime`对每个`n`成立。取`p`为`(n.factorial + 1).minFac`的最小素因子。可使用`Nat.minFac_prime`、`Nat.minFac_dvd`、`Nat.dvd_factorial`、`Nat.dvd_add_right`和`Nat.dvd_one`。
2. 证明集合`{p : ℕ | p.Prime}`是无限的。使用`Set.infinite_of_not_bddAbove`，它指出：一个没有上界的自然数集合是无限的。
:::

::: exercise exr:lp-my-prime {level=4 lean=true}
修正@sec:what-lean-checks的定义`MyPrime`，加入条件$2 \leq p$，并证明新定义与Mathlib的定义一致：

```lean
def MyPrime' (p : ℕ) : Prop := 2 ≤ p ∧ ∀ d, d ∣ p → d = 1 ∨ d = p

example (p : ℕ) : MyPrime' p ↔ p.Prime := by
  sorry
```

找来引理`Nat.prime_def`，先读一读它的陈述。然后在 Lean 中陈述并证明：`MyPrime`和`MyPrime'`只在$p = 1$处不同。
:::

## 谈谈它

- 从前面的章节中选取一个证明。一人逐行朗读，另一人每听完一行就说明这一行为什么成立。然后互换角色。
- 每人写出一个含有@sec:common-faults中一个错误的错误证明。交换证明，找出对方的错误。
- 哪个对你来说更难：在纸上写证明，还是让 Lean 接受一个你已经理解的证明？为什么？
- Lean 验证证明，但不验证陈述。谁检验 Lean 库中的陈述？如何检验？
