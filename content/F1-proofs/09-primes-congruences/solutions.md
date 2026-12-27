---
title: 答案与解法
---

## 自我检测

::: answer chk:pc-primes
1. $51 = 3 \cdot 17$和$57 = 3 \cdot 19$都是合数。53和59是质数：2、3、5、7都不能整除它们，而且$7^2 = 49 \leq 59 < 64 = 8^2$，所以只检验这些质数就够了（@prop:pc-trial-division）。
2. 由于$14^2 = 196 \leq 199 < 225 = 15^2$，需要尝试的质数最大到14：2、3、5、7、11、13。它们都不能整除199，所以199是质数。
3. $a = 4$ 和 $b = 5$。欧几里得引理是关于素数因数的，而10不是素数。
4. 将@thm:euclid-lemma应用于乘积$a \cdot a$：$p \mid a$或$p \mid a$。
:::

::: answer chk:pc-infinite
1. $N = 2 \cdot 7 + 1 = 15 = 3 \cdot 5$。这个证明得到了新的素数3和5。
2. 一个数$N \geq 2$有质因数。数字1没有。
3. 取$n = 7$：从$7! + 2 = 5042$到$7! + 7 = 5047$的这些数。
:::

::: answer chk:pc-fta
1. $1001 = 7 \cdot 11 \cdot 13$，$720 = 2^4 \cdot 3^2 \cdot 5$和$2024 = 2^3 \cdot 11 \cdot 23$。
2. $(4 + 1)(2 + 1)(1 + 1) = 30$.
3. 最大公约数是 $2 \cdot 3^2 = 18$，最小公倍数是 $2^3 \cdot 3^4 \cdot 5 \cdot 7 = 22680$。
4. $k = 1$表示$n$是质数，$l = 1$也表示这一点。质数不能是两个或更多个质数的乘积，因为这样的乘积有一个因数严格大于1、严格小于它本身。
:::

::: answer chk:pc-congruences
1. 三个都成立：$39 - 4 = 35 = 5 \cdot 7$、$-3 - 11 = -14 = -2 \cdot 7$和$100 - 1 = 99 = 9 \cdot 11$。
2. $2^3 = 8 \equiv 1 \pmod{7}$，所以 $2^{20} = (2^3)^6 \cdot 2^2 \equiv 4$。余数是4。
3. $3^4 = 81 \equiv 1 \pmod{10}$和$2026 = 4 \cdot 506 + 2$，所以$3^{2026} \equiv 3^2 = 9$。最后一位是9。
4. 如果$n = 2k$，那么$n^2 = 4k^2 \equiv 0$。如果$n = 2k + 1$，那么$n^2 = 4(k^2 + k) + 1 \equiv 1 \pmod{4}$。
:::

::: answer chk:pc-fermat
1. $4 \cdot 7 = 28 = 3 \cdot 9 + 1$，所以它的逆是 7。
2. 与12互素的剩余类有：1、5、7和11。每个类都是自己的逆元：$5^2 = 25$、$7^2 = 49$和$11^2 = 121$都$\equiv 1 \pmod{12}$。
3. 由费马小定理，$5^{12} \equiv 1 \pmod{13}$，且$100 = 8 \cdot 12 + 4$。所以$5^{100} \equiv 5^4 = 625 = 48 \cdot 13 + 1 \equiv 1$。
4. $\varphi(15) = 8$，其中数的是1、2、4、7、8、11、13、14。
:::

::: answer chk:pc-crt
1. 满足$\equiv 2 \pmod{5}$的数是 2，7，12，17，等等。其中第一个满足$\equiv 1 \pmod{4}$的是 17。所以$x \equiv 17 \pmod{20}$。
2. 模2、3、4、6的条件都由$x \equiv 1 \pmod{12}$推出，所以这个同余组可化为$x \equiv 1 \pmod{60}$和$x \equiv 0 \pmod{7}$。依次试$61, 121, 181, 241, 301$：其中第一个7的倍数是$301 = 43 \cdot 7$。
3. 在1到100的数中，有50个是偶数，20个是5的倍数，其中10个既是偶数又是5的倍数。所以$50 + 20 - 10 = 60$个数与100有公因数，$100 - 60 = 40$个数与100互素。
:::

::: answer chk:pc-rsa
1. $n = 55$和$\varphi(n) = 4 \cdot 10 = 40$。由于$3 \cdot 27 = 81 = 2 \cdot 40 + 1$，$d = 27$。加密得到$2^3 = 8$，解密得到$8^{27} \bmod 55 = 2$。
2. 本需要找到$e$模$\varphi(n)$的逆元$d$。由@prop:inverse-mod-n，只有当$\gcd(e, \varphi(n)) = 1$时才存在。
3. 费马小定理要求$p \nmid m$，所以情形$p \mid m$需要单独论证。例如：$m = 61$。
:::

## 练习题

::: solution exr:pc-compute-mod
1. $1234 \equiv 1 + 2 + 3 + 4 = 10 \equiv 1 \pmod{9}$，所以 $-1234 \equiv -1 \equiv 8$。也 $1234 = 112 \cdot 11 + 2$，所以 $1234 \equiv 2$ 和 $-1234 \equiv 9 \pmod{11}$。
2. $5 \cdot 8 = 40 = 3 \cdot 13 + 1$，所以 8 是 5 的逆元。乘以 8：$x \equiv 24 \equiv 11$。唯一解是 $x = 11$，且 $5 \cdot 11 = 55 = 4 \cdot 13 + 3$。
3. 若$9 \mid 6x - 4$，则$3 \mid 6x - 4$，因而$3 \mid 6x - (6x - 4) = 4$。这是错误的。
4. $50 = 3 \cdot 16 + 2$，所以 $2^{50} \equiv 2^2 = 4$。平方后：$2^2 \equiv 4$，$2^4 \equiv 2$，$2^8 \equiv 4$，$2^{16} \equiv 2$，$2^{32} \equiv 4$，和 $50 = 32 + 16 + 2$ 得到 $2^{50} \equiv 4 \cdot 2 \cdot 4 = 32 \equiv 4$。
:::

::: solution exr:pc-last-digits
1. $7^4 \equiv 1 \pmod{10}$和$2026 \equiv 2 \pmod{4}$，所以$7^{2026} \equiv 7^2 \equiv 9$。幂次$2^1, 2^2, 2^3, 2^4, \dots$以$2, 4, 8, 6$结尾，然后重复。所以$2^{2026}$以4结尾。
2. $3^{10} = 59049 \equiv 49 \pmod{100}$，所以 $3^{20} \equiv 49^2 = 2401 \equiv 1$。然后 $3^{100} = (3^{20})^5 \equiv 1 \pmod{100}$。
3. 模 5，$2^{2026} \equiv 4$，所以 $2^{2026} + 1 \equiv 0$：是。模 3，$2 \equiv -1$，所以 $2^{2026} + 1 \equiv 1 + 1 = 2$：否。
:::

::: solution exr:pc-factor
1. $2310 = 2 \cdot 3 \cdot 5 \cdot 7 \cdot 11$、$4096 = 2^{12}$和$9999 = 3^2 \cdot 11 \cdot 101$。
2. $2^5 = 32$、$13$和$3 \cdot 2 \cdot 2 = 12$个因数。
3. 最大公约数是 $3 \cdot 11 = 33$，最小公倍数是 $2 \cdot 3^2 \cdot 5 \cdot 7 \cdot 11 \cdot 101 = 699930$。欧几里得：$9999 = 4 \cdot 2310 + 759$，$2310 = 3 \cdot 759 + 33$ 和 $759 = 23 \cdot 33$。
:::

::: solution exr:pc-sieve-hand
由于$13^2 = 169 > 150$，不超过150的合数都有一个不大于11的素因数（@prop:pc-trial-division）。所以划去2、3、5、7、11的倍数。素数是101、103、107、109、113、127、131、137、139和149。这个范围内11的倍数是110、121、132、143。其中110和132是偶数，所以只有$121 = 11^2$和$143 = 11 \cdot 13$是第一次被11划去的。
:::

::: solution exr:pc-n5-n
1. 模2时，$n \equiv 0$或1，两者都满足$n^5 = n$。模3时，由费马小定理的形式$a^p \equiv a$得$n^3 \equiv n$，所以$n^5 = n^3 n^2 \equiv n^3 \equiv n$。模5时就是费马小定理。
2. 所以2、3、5都整除$n^5 - n$。它们两两互素，由@cor:div-coprime-product用两次可得$30 \mid n^5 - n$。
3. 模 7 时这是费马定理。模 3 时，$n^7 = (n^3)^2 n \equiv n^2 \cdot n = n^3 \equiv n$。模 2 时，$n^7 \equiv n$，如第 1 部分所述。由于 $42 = 2 \cdot 3 \cdot 7$，故有 $42 \mid n^7 - n$。
:::

::: solution exr:pc-4k3
1. $(4a + 1)(4b + 1) = 4(4ab + a + b) + 1$。由归纳法，这可推广到任意多个因式。
2. 设$p_1, \dots, p_r$为形如$4k + 3$的素数，且设$N = 4 p_1 \cdots p_r - 1$。则$N \equiv 3 \pmod{4}$，且$N$为奇数，因此$N$的每一个素因子都具有形式$4k + 1$或$4k + 3$。它们不可能全具有形式$4k + 1$，由第1部分可知。所以存在某个素数$q \equiv 3 \pmod{4}$整除$N$。若$q = p_i$，则$q$整除$4 p_1 \cdots p_r - N = 1$，这不可能。因此$q$是一个新的形如$4k + 3$的素数。从列表 3 开始。
3. 数$4k + 1$不一定有形式为$4k + 1$的素因数：例如$21 = 3 \cdot 7$。所以这个论证找不到这种形式的新素数。
:::

::: solution exr:pc-div-tests
1. $10 \equiv 1 \pmod{3}$，所以$10^i \equiv 1$，于是$n = \sum d_i 10^i \equiv \sum d_i$。因此$3 \mid n$当且仅当3整除各位数字之和。
2. $10 \equiv -1 \pmod{11}$，所以$10^i \equiv (-1)^i$，于是$n \equiv \sum (-1)^i d_i$。因此$11 \mid n$当且仅当11整除各位数字的交错和，交错和从末位数字开始取。
3. 各位数字之和是28，$\equiv 1 \pmod{3}$且$\pmod{9}$，所以918082既不能被3整除，也不能被9整除。交错和是$2 - 8 + 0 - 8 + 1 - 9 = -22$，所以11整除它。确实，$918082 = 11 \cdot 83462$。
:::

::: solution exr:pc-lean-euclid
```lean
theorem exists_prime_gt (n : ℕ) : ∃ p, n < p ∧ p.Prime := by
  have hp : (n.factorial + 1).minFac.Prime :=
    Nat.minFac_prime (by have := Nat.factorial_pos n; omega)
  refine ⟨(n.factorial + 1).minFac, ?_, hp⟩
  by_contra h
  push_neg at h
  have h1 : (n.factorial + 1).minFac ∣ n.factorial := (hp.dvd_factorial).mpr h
  have h2 := Nat.minFac_dvd (n.factorial + 1)
  have h3 := (Nat.dvd_add_right h1).mp h2
  exact hp.one_lt.ne' (Nat.dvd_one.mp h3)
```

用文字说：设$p$是$n! + 1$的最小素因数。因为$n! + 1 \neq 1$，它是素数。假设$p \leq n$，那么$p \mid n!$（`h1`）。又有$p \mid n! + 1$（`h2`），所以$p \mid 1$（`h3`）。于是$p = 1$，但素数大于1。
:::

::: solution exr:pc-rsa-compute
1. $n = 11413$、$\varphi(n) = 100 \cdot 112 = 11200$和$d = 7467$，因为$3 \cdot 7467 = 22401 = 2 \cdot 11200 + 1$。
2. 遍历所有$m < 11413$未发现失败，因为@prop:pc-rsa-correct作出了保证。
3. 这样的消息有 9 条：0、1、1920、4746、4747、6666、6667、9493 和 11412。总有$0^e = 0$和$1^e = 1$。由于$e$是奇数，所以$(n - 1)^e \equiv (-1)^e = -1 \equiv n - 1$。
4. $\gcd(5, 11200) = 5$，所以 5 在模 11200 下没有逆元，`NewKey`会返回错误。用$e = 5$加密时，不同的消息还会发送到同一个$c$，所以任何$d$都无法还原。
:::

::: solution exr:pc-sqrt-irrational
1. 若$\sqrt{p} = a/b$，则$a^2 = p b^2$。$p$在$a^2$中的指数是偶数，在$p b^2$中的指数是奇数。这与@thm:fundamental-theorem-arithmetic矛盾。
2. 若$n$不是完全平方数，则存在某个质数$p$，它在$n$中的指数为奇数。在$a^2 = n b^2$中，$p$的指数左边是偶数，右边是奇数。
3. 在$a^3 = 2 b^3$中，左边 2 的指数是 3 的倍数，右边则是比 3 的倍数多 1。
:::

::: hint exr:pc-wilson
对于第2部分，$p \mid a^2 - 1 = (a - 1)(a + 1)$，可用欧几里得引理。对于第3部分，数$2, \dots, p - 2$两两配成$\{a, a^{-1}\}$，其中$a \neq a^{-1}$，每对的乘积$\equiv 1$。剩下的是$1 \cdot (p - 1) \equiv -1$。对于第4部分，如果$n = ab$，且$1 < a < n$，那么$a \mid (n - 1)!$，所以$a \nmid (n-1)! + 1$。
:::

::: hint exr:pc-divisor-count
使用@prop:pc-divisors：一个因数是从$0, \dots, a_i$中为每个指数$b_i$各选一个值。对于第2部分，乘积$(a_1 + 1) \cdots (a_r + 1)$是奇数，当且仅当每个$a_i$都是偶数。配对$d \leftrightarrow n/d$有不动点，当且仅当$d^2 = n$。对于第3部分，展开乘积：每一项对应一个因数。$\sigma(28) = 56$，且满足$\tau(n) = 12$的最小$n$是 60。
:::

::: hint exr:pc-necklace-proof
对于第2部分，先旋转$k$，再旋转$k$，相当于旋转$2k$。如果$kx \equiv 1 \pmod{p}$，那么旋转$kx$就相当于旋转 1。对于第4部分，试一试颜色串$A, B, A, B$。
:::

::: hint exr:pc-lean-congr
`congr_iff_modEq`就是`Int.modEq_iff_dvd.symm`。对于`Congr.add`，使用见证`k + l`和`linear_combination hk + hl`。对于`Congr.mul`，写出$bd - ac = c(b - a) + b(d - c)$。这提示使用见证`c * k + b * l`和`linear_combination c * hk + b * hl`。
:::

::: hint exr:pc-phi-formula
对于第1部分，使用@prop:pc-phi-multiplicative和$\varphi(p^k) = p^k (1 - 1/p)$。对于第2部分，每个质数$p \mid n$给出$\varphi(n)$的一个因数$p - 1$，所以$p \in \{2, 3, 5\}$。答案是 5、8、10 和 12。对于第3部分，若因数$p - 1$中$p$是奇数，则该因数是偶数，且$\varphi(2^k) = 2^{k-1}$。对于第4部分，分母为$d$的最简分数是$a/d$，其中$\gcd(a, d) = 1$。
:::

::: hint exr:pc-zagier
对于第2部分，情形$x = y - z$和$x = 2y$不可能发生：它们会分别得到$p = (y + z)^2$或$p = 4y(y + z)$。对于第3部分，不动点出现在中间情形，此时$x = y$，所以$p = x(x + 4z)$，且$x = 1$。对于第5部分，$g$也是$S$上的对合，而奇数个元素的集合上的对合必有不动点。于是$p = x^2 + (2y)^2$。当$p = 13$时得到$9 + 4$，当$p = 29$时得到$25 + 4$。
:::
