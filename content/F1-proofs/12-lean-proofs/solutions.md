---
title: 答案与解法
---

## 检查题的答案

::: answer chk:lp-read
1. 对所有$f \colon A \to B$和$g \colon B \to C$：若$\forall y \in B \; \exists x \in A \; f(x) = y$且$\forall z \in C \; \exists y \in B \; g(y) = z$，则$\forall z \in C \; \exists x \in A \; g(f(x)) = z$。
2. 开头是“假设$p \leq n$”。结尾是“这对一个素数来说是不可能的”，然后“因此$p > n$”说明证明了什么。
3. $m = 6! + 1 = 721 = 7 \cdot 103$。最小的素因子是$p = 7 > 6$；这个证明对$p = 103$也同样成立。
:::

::: answer chk:lp-write
1. 设$n$是奇数。那么对某个整数$k$，有$n = 2k + 1$。因此$n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$，且$2k^2 + 2k$是整数，所以$n^2$是奇数。
2. 开头是“假设”（后接“为了推出矛盾”），结尾是“这与……矛盾”。
3. 第三句：“由于$f$是满射，存在$x \in A$使得$f(x) = y$。”
:::

::: answer chk:lp-faults
1. 它证明的是逆命题：“如果$n$是偶数，那么$n^2$是偶数”。需要证明的是逆否命题：如果$n$是奇数，那么$n^2$是奇数。
2. 素数 2 是偶数。这个证明忘了$2k$的因数 2 可以是这个数本身。
3. 第一个是对的：取$\delta = \varepsilon / 2$。第二个是错的：对每个$\delta > 0$，这个选择下$\varepsilon = \delta$不成立。
:::

::: answer chk:lp-lean
1. 目标是`x ∈ A ∩ B`，上下文中有`hA : x ∈ A`和`hB : x ∈ B`。
2. 执行`rw [hk]`后什么也没变，因为`b`不出现在目标`c = a * (k * l)`中，而`rw`找不到可以重写的内容，就会失败。必须先用`hl`把`b`引进目标。
3. `use 3`.
:::

::: answer chk:lp-find
1. `mul_comm`和`le_of_lt`。
2. 它的命题是`Nat.succ_le_of_lt : n < m → n.succ ≤ m`：如果$n < m$，那么$n + 1 \leq m$。
3. 改变目标：证明一个更一般的命题，或用`constructor`或`have`把目标拆成几部分。试一下`apply?`，它会列出引理，并留下新的目标。用命题的形式查文档，或者查 Loogle、LeanSearch。如果 Mathlib 中没有这样的引理，就自己把它作为一个单独的`theorem`来证明。
:::

::: answer chk:lp-checks
1. 不对。当$n = 0$时，`0 - 1`在`ℕ`中就是`0`，而`0 < 0`不成立。正确的命题是`∀ n : ℕ, 0 < n → n - 1 < n`，可用`omega`证明。
2. 例如`theorem all_primes_odd : ∃ p : ℕ, p.Prime ∧ p % 2 = 1 := ⟨3, by norm_num⟩`。它说的是某个素数是奇数，而不是每个素数都是奇数。
3. 数字 1。数字 0 不行：2 整除 0，而 2 既不是 1 也不是 0。
:::

## 解答

::: solution exr:lp-find-goal
1. 设 $a, b \in \mathbb{Z}$，且 $a \mid b$。则 $a^2 \mid b^2$。这是一个直接证明。第一句：“设 $a \mid b$，不妨写成 $b = ak$，其中 $k \in \mathbb{Z}$。”最后一句：“所以 $b^2 = a^2 k^2$，且 $a^2 \mid b^2$。”
2. 设 $f(x) = 3x - 7$。则 $f$ 既是单射又是满射。可以给出两个直接证明，也可以给出一个利用逆函数 $g(y) = (y + 7)/3$ 的证明。第一句：“我们证明 $g(y) = (y + 7)/3$ 是 $f$ 的逆函数。”最后一句：“所以 $f$ 有逆函数，且 $f$ 是双射。”
3. 设 $n \geq 1$。则 $1 + 3 + \dots + (2n - 1) = n^2$。对 $n$ 使用归纳法。第一句：“我们对 $n$ 使用归纳法，从 $n = 1$ 开始。”最后一句：“由归纳法，该公式对每个 $n \geq 1$ 成立。”
4. 不存在满足 $m \geq n$（对所有偶数 $n$ 成立）的偶数 $m$。这是一个反证法证明。第一句：“假设 $m$ 是最大的偶数。”最后一句：“这与 $m$ 的选取矛盾，因为 $m + 2$ 是偶数，而且更大。”
:::

::: solution exr:lp-find-fault
1. 这个证明证明的是逆命题：“如果$n$是奇数，那么$n^2$是奇数”。该命题成立：它的逆否命题“如果$n$是偶数，那么$n^2$是偶数”可以直证。
2. “去掉$A$”不是并集的运算法则；这种说法把$\cup$当成了$+$。该说法是错的：$A = \{1\}$、$B = \{1\}$、$C = \varnothing$得出$A \cup B = A \cup C = \{1\}$，但$B \neq C$。
3. 除以$x - 2$要以$x \neq 2$为前提，除以$x - 3$要以$x \neq 3$为前提。该说法正确。一个正确的证明：乘积为 0，当且仅当某个因数为 0，所以$x = 2$或$x = 3$。
4. 量词顺序错了。该证明证明了$\forall x > 0 \; \exists y > 0 \; y < x$，这是真的。但它没有给出最小的正实数，而且这样的数根本不存在：同样的证明表明，每个正数都有一个比它更小的正数。
:::

::: solution exr:lp-words
“设$m$和$n$为奇整数。那么对某些整数$k$和$l$，有$m = 2k + 1$和$n = 2l + 1$。因此$m + n = 2k + 2l + 2 = 2(k + l + 1)$。因为$k + l + 1$是整数，所以$m + n$是偶数。”第二个错误是把字母$k$同时用来表示两个数；这样一来，这个证明只在$m = n$（@pit:pf-same-letter）时才证明该结论。
:::

::: solution exr:lp-lean-odd-square
在纸上计算：$(2k + 1)^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$，因此要用的数是 $2k^2 + 2k$：

```lean
example (n : ℤ) (h : Odd n) : Odd (n ^ 2) := by
  rcases h with ⟨k, hk⟩
  use 2 * k ^ 2 + 2 * k
  rw [hk]
  ring
```
:::

::: solution exr:lp-lean-subset-trans
在纸上计算：设 $x \in A$。则 $x \in B$，因为 $A \subseteq B$；因此 $x \in C$，因为 $B \subseteq C$。

```lean
example {α : Type} (A B C : Set α) (h1 : A ⊆ B) (h2 : B ⊆ C) : A ⊆ C := by
  intro x hx
  exact h2 (h1 hx)
```

这里`h1 hx`是`x ∈ B`的证明，`h2 (h1 hx)`是`x ∈ C`的证明。
:::

::: solution exr:lp-rewrite-proof
*命题.* $\sqrt3$是无理数。

*证明.* 用反证法，假设 $\sqrt3 = \frac{a}{b}$=a/b，其中 $a$ 和 $b > 0$ 是整数，且这个分数已约分到最简形式。于是 $a^2 = 3b^2$，所以 $3 \mid a^2$。因为 3 是质数，所以 $3 \mid a$。设 $a = 3c$。那么 $9c^2 = 3b^2$，所以 $b^2 = 3c^2$，同理可得 $3 \mid b$。因此 3 同时整除 $a$ 和 $b$，这与分数已约分到最简形式矛盾。所以 $\sqrt3$ 是无理数。

步骤“$3 \mid a^2$得到$3 \mid a$”用到了这一点：质数整除一个乘积时，必整除其中一个因子（@thm:euclid-lemma）。不用这个性质，也可以像@thm:division-algorithm那样，检查 $a$ 除以 3 的三种余数：不是 3 的倍数的数，其平方除以 3 余 1。最简形式的存在性用到了第 8 章的最大公约数。
:::

::: solution exr:lp-converse-proof
1. 该学生证明了：如果$x^2 + 1 \geq 2x$，那么$(x - 1)^2 \geq 0$。
2. *证明.* 设 $x \in \mathbb{R}$。则 $(x - 1)^2 \geq 0$，因为平方数非负。展开得 $x^2 - 2x + 1 \geq 0$，再加上 $2x$ 得 $x^2 + 1 \geq 2x$。
3. 命题：对每个实数$x$，$x = -x$。推理链：“$x = -x$，所以$x^2 = (-x)^2$，所以$x^2 = x^2$，成立。” 每一步都对，但该命题在$x = 1$时不成立。第一步不能反过来推：$a^2 = b^2$推不出$a = b$。两边同乘 0 的步骤也会以同样的方式出错。
:::

::: solution exr:lp-lean-dvd-trans
在纸上计算：如果 $b = ak$，那么 $bc = a(kc)$，所以要用的数是 $kc$。

```lean
example (a b c : ℤ) (h : a ∣ b) : a ∣ b * c := by
  rcases h with ⟨k, hk⟩
  use k * c
  rw [hk]
  ring
```
:::

::: solution exr:lp-lean-decide-omega
1. `decide`能证明它：共有十种情况，每种都是一次计算。
2. `omega`能证明它：这是带余数的线性算术，而且 $n \bmod 6 = 5$ 推出 $n = 6q + 5 = 3(2q + 1) + 2$。
3. 两者都不行：`decide`无法检查无穷多种情况，而`omega`处理不了$n^2$，因为它不是线性的。在纸上计算：$n$ 除以 3 的余数可能是 0、1 或 2，对应的$n^2$除以 3 的余数分别是 0、1 或 1。
4. `decide`能证明它，因为两边都算出来了。（`norm_num`也能。）
:::

::: solution exr:lp-lean-fix-statement
1. `s1`在 $n = 0$ 和 $n = 1$ 时不成立，这时 `n - 2` 等于 0。加上假设 `(h : 2 ≤ n)`；然后`omega`就能证明它。
2. `s2`只说了前半部分。补上后半部分：`0 ≤ x ^ 2 ∧ (x ^ 2 = 0 ↔ x = 0)`。
3. `s3`只说明存在一个偶数。无穷多个：`∀ n : ℕ, ∃ m, n < m ∧ Even m`。
4. `s4`在 $b = 0$ 时不成立，这时 `a / 0 * 0 = 0`。加上假设 `(hb : b ≠ 0)`。

修改后的命题及其证明：

```lean
theorem s1 (n : ℕ) (h : 2 ≤ n) : n - 2 + 2 = n := by omega
theorem s2 (x : ℝ) : 0 ≤ x ^ 2 ∧ (x ^ 2 = 0 ↔ x = 0) := ⟨sq_nonneg x, by simp⟩
theorem s3 : ∀ n : ℕ, ∃ m, n < m ∧ Even m :=
  fun n => ⟨2 * n + 2, by omega, ⟨n + 1, by ring⟩⟩
theorem s4 (a b : ℚ) (hb : b ≠ 0) : a / b * b = a := by field_simp
```
:::

## 提示

::: hint exr:lp-formalize-three
1. 在纸上计算：$(k + 1)^3 + 2(k + 1) = (k^3 + 2k) + 3(k^2 + k + 1)$。在 Lean 中，`rcases ih with ⟨c, hc⟩` 之后，用 `use c + k ^ 2 + k + 1`，并按这个恒等式改写；该恒等式可用`ring`证明：

```lean
theorem three_dvd (n : ℕ) : 3 ∣ n ^ 3 + 2 * n := by
  induction n with
  | zero => norm_num
  | succ k ih =>
    rcases ih with ⟨c, hc⟩
    use c + k ^ 2 + k + 1
    rw [show (k + 1) ^ 3 + 2 * (k + 1) = (k ^ 3 + 2 * k) + 3 * (k ^ 2 + k + 1) by ring, hc]
    ring
```

2. 用 `omega` 按三种余数分类，再用`Nat.pow_mod`化简：

```lean
theorem sq_mod_three (n : ℕ) : n ^ 2 % 3 ≠ 2 := by
  rcases (by omega : n % 3 = 0 ∨ n % 3 = 1 ∨ n % 3 = 2) with h | h | h <;>
    simp [Nat.pow_mod, h]
```

符号`<;>`让下一条策略在三个目标上各执行一次。

3. @ex:lp-dvd-trans 的两个见证，以及`use u * k + v * l` 的证明：

```lean
theorem dvd_lin (d a b u v : ℤ) (ha : d ∣ a) (hb : d ∣ b) : d ∣ u * a + v * b := by
  rcases ha with ⟨k, hk⟩
  rcases hb with ⟨l, hl⟩
  use u * k + v * l
  rw [hk, hl]
  ring
```
:::

::: hint exr:lp-intent
1. 它说没有有理数$q$满足$q = 2q$，这是错的（$q = 0$），而且它说的不是$\sqrt2$。更好的说法是：`Irrational (Real.sqrt 2)`，或`¬ ∃ q : ℚ, q * q = 2`。
2. 它是真的，因为对每个集合$A$都有$A = A$，而且它没有说到$f$。更好的说法是：`∃ A : Set ℕ, ∀ n, f n ≠ A`，或`¬ Function.Surjective f`。
3. 把$i = j$代入时它成立。更好的说法：`∃ i j, i ≠ j ∧ f i = f j`。
4. 它在$b = 0$时不成立，这时 `a * 0 / 0 = 0`。更好的说法：加上`(hb : 0 < b)`。
:::

::: hint exr:lp-find-lemmas
各个名字，以及`#check`打印出的语句：

```text
@Nat.dvd_antisymm : ∀ {m n : ℕ}, m ∣ n → n ∣ m → m = n
Int.gcd_dvd_left : ∀ (a b : ℤ), ↑(a.gcd b) ∣ a
@mul_pos : ∀ {α : Type u_1} [inst : MulZeroClass α] {a b : α} [inst_1 : Preorder α]
  [PosMulStrictMono α], 0 < a → 0 < b → 0 < a * b
@Nat.exists_prime_and_dvd : ∀ {n : ℕ}, n ≠ 1 → ∃ p, Nat.Prime p ∧ p ∣ n
@Function.Injective.comp : ∀ {α : Sort u_1} {β : Sort u_2} {γ : Sort u_3} {g : β → γ}
  {f : α → β}, Function.Injective g → Function.Injective f → Function.Injective (g ∘ f)
```

在第 2 部分，Mathlib 中两个整数的 gcd 是自然数，箭头`↑`把它转成整数。在第 3 部分，该引理对每个有序环都成立，所以它有很多方括号里的参数，由 Lean 自己去寻找。在第 4 部分，假设是$n \neq 1$，它比$n \geq 2$弱：0 也有质因数。
:::

::: hint exr:lp-infinitely-many-primes
第 1 部分是@ex:lp-euclid的分步证明。策略`by_contra h`给出`h : ¬ n < p`，`not_lt.mp h`把它变成`p ≤ n`：

```lean
theorem exists_prime_gt' (n : ℕ) : ∃ p, n < p ∧ p.Prime := by
  have hm : n.factorial + 1 ≠ 1 := by
    have := Nat.factorial_pos n
    omega
  have hp := Nat.minFac_prime hm
  refine ⟨(n.factorial + 1).minFac, ?_, hp⟩
  by_contra h
  have h1 : (n.factorial + 1).minFac ∣ n.factorial :=
    Nat.dvd_factorial hp.pos (not_lt.mp h)
  have h2 : (n.factorial + 1).minFac ∣ n.factorial + 1 := Nat.minFac_dvd _
  have h3 : (n.factorial + 1).minFac ∣ 1 := (Nat.dvd_add_right h1).mp h2
  exact hp.one_lt.ne' (Nat.dvd_one.mp h3)
```

这一行 `refine ⟨(n.factorial + 1).minFac, ?_, hp⟩` 给出了所说的数和它是质数的证明，并把不等式留作目标。第 2 部分：假设这个集合有上界$N$，并对$N$应用第 1 部分：

```lean
theorem primes_infinite' : {p : ℕ | p.Prime}.Infinite := by
  apply Set.infinite_of_not_bddAbove
  rintro ⟨N, hN⟩
  rcases exists_prime_gt' N with ⟨p, hlt, hp⟩
  have := hN hp
  omega
```

`#print axioms primes_infinite'`仅显示了三个标准公理。
:::

::: hint exr:lp-my-prime
`Nat.prime_def`说明`p.Prime`就是`2 ≤ p ∧ ∀ m, m ∣ p → m = 1 ∨ m = p`。所以`rw [Nat.prime_def]`把目标变成`MyPrime'`的定义，而`rfl`就完成了证明。对于第 2 部分，`MyPrime 0`在$d = 2$时不成立：

```lean
theorem myPrime_iff (p : ℕ) (hp : p ≠ 1) : MyPrime p ↔ MyPrime' p := by
  constructor
  · intro h
    refine ⟨?_, h⟩
    by_contra h2
    have h0 : p = 0 := by omega
    have h3 := h 2 (by rw [h0]; exact dvd_zero 2)
    omega
  · intro h
    exact h.2
```
:::
