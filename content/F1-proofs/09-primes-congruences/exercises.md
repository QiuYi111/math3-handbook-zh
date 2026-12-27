---
title: 练习
---

::: exercise exr:pc-compute-mod {level=1}
1. 求1234和$-1234$除以9、除以11的余数。
2. 求所有满足$x$的$0 \leq x < 13$和$5x \equiv 3 \pmod{13}$。使用模13下5的逆元。
3. 证明$6x \equiv 4 \pmod{9}$无解。
4. 用两种方法求$2^{50} \bmod 7$：一种用$2^3 \equiv 1$，另一种用@alg:modpow。
:::

::: exercise exr:pc-last-digits {level=1}
1. 求$7^{2026}$和$2^{2026}$的个位数字。
2. 证明$3^{100}$以两位数字01结尾。在模100下运算，并从$3^{10} = 59049$开始。
3. $2^{2026} + 1$能否被 5 整除？能否被 3 整除？
:::

::: exercise exr:pc-factor {level=1}
1. 求 2310、4096 和 9999 的素因数分解。
2. 使用@prop:pc-divisors来计算每个数的正因数个数。
3. 根据素因数分解求出$\gcd(2310, 9999)$和$\operatorname{lcm}(2310, 9999)$，并用欧几里得算法检验最大公约数。
:::

::: exercise exr:pc-sieve-hand {level=1}
用手工对从 100 到 150 的数进行埃拉托斯特尼筛法。你需要用哪些质数来划去合数？它们为什么足够？列出你找到的质数。这个范围内哪些数是第一次被 11 划去的？
:::

::: exercise exr:pc-n5-n {level=2}
1. 证明对每个整数$n$，$n^5 \equiv n \pmod{2}$、$\pmod{3}$和$\pmod{5}$都成立。
2. 由此可得，对每个整数$n$，$30 \mid n^5 - n$。
3. 用同样的方法证明$42 \mid n^7 - n$。
:::

::: exercise exr:pc-4k3 {level=2}
1. 证明形如$4k + 1$的数的乘积仍具有形式$4k + 1$。
2. 证明存在无穷多个形如$4k + 3$的质数。给定这样的质数$p_1, \dots, p_r$，考虑$N = 4 p_1 \cdots p_r - 1$。
3. 为什么同样的思路对形如$4k + 1$的质数不成立？
:::

::: exercise exr:pc-div-tests {level=2}
设$n$的十进制数字为$d_k \dots d_1 d_0$。

1. 证明$n \equiv d_k + \dots + d_1 + d_0 \pmod{3}$，并给出 3 的整除判别法。
2. 证明$n \equiv d_0 - d_1 + d_2 - \dots + (-1)^k d_k \pmod{11}$，并给出 11 的整除判别法。
3. 用这些判别法检验 918082。它能被 3 整除吗？能被 9 整除吗？能被 11 整除吗？
:::

::: exercise exr:pc-lean-euclid {level=2 lean=true}
这是在 Lean 中给出的@thm:infinitely-many-primes的欧几里得证明，其中有两处空缺。对于每个$n$，它找到一个质数$p > n$，也就是$n! + 1$的最小质因数`(n.factorial + 1).minFac`。

```lean
theorem exists_prime_gt (n : ℕ) : ∃ p, n < p ∧ p.Prime := by
  have hp : (n.factorial + 1).minFac.Prime := by
    sorry
  refine ⟨(n.factorial + 1).minFac, ?_, hp⟩
  by_contra h
  push_neg at h
  -- now h : (n.factorial + 1).minFac ≤ n
  sorry
```

1. 第一个空缺填入`Nat.minFac_prime : n ≠ 1 → n.minFac.Prime`。你需要$n! + 1 \neq 1$，它由`Nat.factorial_pos n`和`omega`得出。
2. 填第二个空缺。Mathlib 中有`Nat.Prime.dvd_factorial : p.Prime → (p ∣ n ! ↔ p ≤ n)`、`Nat.minFac_dvd n : n.minFac ∣ n`和`Nat.dvd_add_right : k ∣ m → (k ∣ m + n ↔ k ∣ n)`。证明该质数整除 1，并由`hp.one_lt`得出矛盾。
3. 将每一步Lean证明写成@sec:infinitely-many-primes中的证明句子。
:::

::: exercise exr:pc-rsa-compute {level=2 compute=true}
使用@sec:rsa包与$p = 101$、$q = 113$和$e = 3$。

1. 求$n$、$\varphi(n)$和$d$。
2. 验证对每一个消息$0 \leq m < n$，解密操作能恢复加密结果。
3. 统计满足$m^e \bmod n = m$的消息，即加密后没有改变的消息。说明为什么 0、1 和$n - 1$总是其中的消息。
4. 用相同的素数尝试 $e = 5$。会出什么问题，为什么？
:::

::: exercise exr:pc-sqrt-irrational {level=2}
1. 设$p$为质数。通过统计$a^2 = p b^2$两边质因数$p$的个数，证明$\sqrt{p}$是无理数。
2. 证明对每个不是完全平方数的自然数$n$，$\sqrt{n}$都是无理数。
3. 证明$\sqrt[3]{2}$是无理数。
:::

::: exercise exr:pc-wilson {level=3}
设$p$为质数。证明威尔逊定理：$(p - 1)! \equiv -1 \pmod{p}$。

1. 对$p = 2, 3, 5, 7$进行检验。
2. 证明$a^2 \equiv 1 \pmod{p}$只对$a \equiv 1$和$a \equiv -1$成立。
3. 将每个$2, 3, \dots, p - 2$与其模$p$的逆元配对，并完成证明。
4. 证明逆命题：如果$n \geq 2$和$(n - 1)! \equiv -1 \pmod{n}$，则$n$是质数。
:::

::: exercise exr:pc-divisor-count {level=3}
设 $n = p_1^{a_1} \cdots p_r^{a_r}$，设 $\tau(n)$为 $n$的正因数个数，$\sigma(n)$为其因数之和。

1. 证明 $\tau(n) = (a_1 + 1) \cdots (a_r + 1)$。
2. 证明$\tau(n)$为奇数当且仅当$n$是完全平方数。给出第二个证明，将每个因数$d$与$n / d$配对。
3. 证明 $\sigma(n) = \prod_i (1 + p_i + \dots + p_i^{a_i})$，并计算 $\sigma(28)$。
4. 求最小的$n$，满足$\tau(n) = 12$。
:::

::: exercise exr:pc-necklace-proof {level=3}
写出由@sec:fermat-euler中$a^p \equiv a \pmod{p}$的计数证明。字符串是颜色排成的一个列表$(c_0, \dots, c_{p-1})$，把它循环移位$k$位，得到$(c_k, c_{k+1}, \dots, c_{k-1})$，其中下标按模$p$计算。

1. 证明关系“一个字符串是另一个的循环移位”是等价关系。
2. 假设按$k$旋转$0 < k < p$步后字符串保持不变。证明按$1$旋转后它也不变，因此该字符串只用一种颜色。使用$k$模$p$的逆元。
3. 由此可知，含两种或更多颜色的字符串所在的等价类恰好有$p$个字符串。完成证明。
4. 证明中在哪里用到了$p$是质数？找出一个 4 颗珠子的字符串，它只有 2 种旋转。
:::

::: exercise exr:pc-lean-congr {level=3 lean=true}
这本书定义了自身的同余关系，然后将其与 Mathlib 中的 `Int.ModEq`联系起来，写作 `a ≡ b [ZMOD n]`：

```lean
def Congr (n a b : ℤ) : Prop := n ∣ b - a

theorem congr_iff_modEq (n a b : ℤ) : Congr n a b ↔ a ≡ b [ZMOD n] := by
  sorry

theorem Congr.add {n a b c d : ℤ} (h1 : Congr n a b) (h2 : Congr n c d) :
    Congr n (a + c) (b + d) := by
  sorry

theorem Congr.mul {n a b c d : ℤ} (h1 : Congr n a b) (h2 : Congr n c d) :
    Congr n (a * c) (b * d) := by
  sorry
```

1. 用`Int.modEq_iff_dvd : a ≡ b [ZMOD n] ↔ n ∣ b - a`证明`congr_iff_modEq`。
2. 证明`Congr.add`。用`obtain ⟨k, hk⟩ := h1`把见证拆开，再用`linear_combination`关闭目标。
3. 用同样的方法证明`Congr.mul`。需要哪个见证？与@prop:pc-congruence-arithmetic的证明作比较。
:::

::: exercise exr:pc-phi-formula {level=3}
1. 证明 $\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$，其中乘积取遍整除 $n$的所有素数。
2. 求所有满足$n$的$\varphi(n) = 4$。
3. 证明对每个$n \geq 3$，$\varphi(n)$都是偶数。
4. 验证$\sum_{d \mid 12} \varphi(d) = 12$，其中$d$取遍 12 的正因数。用把分数$1/12, 2/12, \dots, 12/12$按最简分母分类来理解它。
:::

::: exercise exr:pc-zagier {level=4 source=zagier1990}
设$p = 4k + 1$为质数。本题通过扎吉尔（Zagier）的论证证明：$p = x^2 + y^2$对某些自然数$x$和$y$成立。
$$ S = \{ (x, y, z) \in \mathbb{N}^3 : x, y, z \geq 1, \; x^2 + 4yz = p \} . $$

1. 证明$S$是有限的。
2. 在$S$上定义$f$如下：
$$ f(x, y, z) = \begin{cases} (x + 2z, \, z, \, y - x - z) & \text{if } x < y - z, \\ (2y - x, \, y, \, x - y + z) & \text{if } y - z < x < 2y, \\ (x - 2y, \, x - y + z, \, y) & \text{if } x > 2y. \end{cases} $$
证明三种情况涵盖$S$，$f$将$S$映射到$S$，且对每个$s \in S$成立$f(f(s)) = s$。
3. 证明$f$恰好有一个不动点，即$(1, 1, k)$。
4. 一个对合会将非不动点的点两两配对。因此，$S$的元素个数为奇数。
5. 用对合$g(x, y, z) = (x, z, y)$找出一个满足$y = z$的点，并完成证明。
6. 求点$p = 13$和点$p = 29$。
:::

## 谈谈它

- 欧几里得证明了质数有无穷多个，但没有说明如何找到下一个。证明某物存在，是否不如证明能把它找出来有用？
- 模$n$的整数具有自己的加法和乘法。$\mathbb{Z}_7$在哪些方面与$\mathbb{Q}$相似？在哪些方面与$\mathbb{Z}_{10}$不同？
- RSA 只有在因数分解困难时才安全，而没有人能证明这一点。我们是否应该信任一种建立在信念上的系统？如果有人找到了快速分解的方法，会发生什么变化？
- 数论长期以来被视为数学中最纯粹、没有用处的部分。如今，费马定理在每一部手机中运行。这告诉我们该学习哪些数学？
