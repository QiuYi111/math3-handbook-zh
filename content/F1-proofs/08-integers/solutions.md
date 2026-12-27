---
title: 答案与解法
---

## 自我检测

::: answer chk:div-integers
1. 对于自然数，规则5不成立：不存在自然数$-1$。对于有理数，规则8不成立：正有理数集合没有最小元素。
2. 由规则3得到$(a + b)^2 = (a + b)a + (a + b)b$（用规则1把因子写在左边）。再由规则1和规则3，得到$a^2 + ba + ab + b^2$。由规则1得$ba = ab$，规则2让我们把$ab + ab$括在一起。最后由规则4和规则3得$ab + ab = ab \cdot 1 + ab \cdot 1 = ab(1 + 1) = 2ab$。
3. 由规则1、2和5得$(b + d) - (a + c) = (b - a) + (d - c)$。$b - a$和$d - c$都大于0或等于0。如果都大于0，由规则6，它们的和大于0。如果其中一个是0，和就是另一个。所以和大于0或等于0，也就是说$a + c \leq b + d$。
:::

::: answer chk:div-divides
1. 是的，因为$20 = (-4)(-5)$。不，因为$-4 = 20k$需要$0 < \lvert k \rvert < 1$。是的，因为$0 = 0 \cdot 0$。
2. 18：1，2，3，6，9，18。30：1，2，3，5，6，10，15，30。公有的：1，2，3，6。
3. 如果 $b = ak$，那么 $b^2 = a^2 k^2$。
4. $a = 2$, $b = 1$, $c = 1$.
:::

::: answer chk:div-division
1. $100 = 14 \cdot 7 + 2$，所以 $q = 14$ 和 $r = 2$。$-100 = (-15) \cdot 7 + 5$，所以 $q = -15$ 和 $r = 5$。
2. 取$q = -\lvert a \rvert$使$a - qb = a + \lvert a \rvert b$，而它至少是$a + \lvert a \rvert \geq 0$。当$a = -7$且$b = 5$时：$q = -7$给出$-7 + 35 = 28 \geq 0$，所以$28 \in S$。
3. 如果$n \bmod 2 = 0$，那么$n = 2k$，且$n(n + 1) = 2k(n + 1)$。如果$n \bmod 2 = 1$，那么$n + 1 = 2k + 2 = 2(k + 1)$，且$n(n + 1) = 2n(k + 1)$。两种情况下，积都是2的倍数。
:::

::: answer chk:div-gcd
1. 36的因数有1、2、3、4、6、9、12、18、36，其中能整除84的最大因数是12。按算法：$84 = 2 \cdot 36 + 12$，$36 = 3 \cdot 12 + 0$，所以最大公约数是12。
2. $13 = 0 \cdot 21 + 13$，因此第一轮将$(13, 21)$变为$(21, 13)$。它交换了数值，并多消耗一次除法运算。
3. 在$(55, 34)$上做八次：余数依次是21、13、8、5、3、2、1、0。在$(55, 33)$上做三次：余数依次是22、11、0。
4. 由$n + 1 = 1 \cdot n + 1$，根据@lem:gcd-step得$\gcd(n + 1, n) = \gcd(n, 1) = 1$。
:::

::: answer chk:div-bezout
1. 这些除法是 $21 = 13 + 8$、$13 = 8 + 5$、$8 = 5 + 3$、$5 = 3 + 2$ 和 $3 = 2 + 1$。扩展算法给出 $x = 5$ 和 $y = -8$：$105 - 104 = 1$。
2. $\gcd(6, 15) = 3$。因为$3 \mid 9$，第一个方程有解，例如$x = -6$，$y = 3$。因为$3 \nmid 10$，第二个方程无解（@prop:div-linear-solvable）。
3. $\gcd(21, 6) = 3$，所以 $\operatorname{lcm}(21, 6) = 126 / 3 = 42$。
4. 设$d$是$a$和$a + b$的公因数。那么$d \mid (a + b) - a = b$，所以$d$是$a$和$b$的公因数，且$d \mid 1$。因此$\gcd(a, a + b) = 1$。
:::

::: answer chk:div-bases
1. $45 = (101101)_2 = (140)_5$.
2. $(2101)_3$: $2 \to 2 \cdot 3 + 1 = 7 \to 7 \cdot 3 + 0 = 21 \to 21 \cdot 3 + 1 = 64$. $(777)_8$: $7 \to 63 \to 511$.
3. $2^{20} = (1 0 \dots 0)_2$，后面有二十个零，所以有21位。$2^{20} = 4^{10}$，所以在四进制下有11位。
:::

## 习题

::: solution exr:div-gcd-by-hand
1. $84 = 60 + 24$，$60 = 2 \cdot 24 + 12$，$24 = 2 \cdot 12$。所以最大公约数是12，且$84 \cdot (-2) + 60 \cdot 3 = -168 + 180 = 12$。
2. $1001 = 4 \cdot 221 + 117$，$221 = 117 + 104$，$117 = 104 + 13$，$104 = 8 \cdot 13$。所以最大公约数是13，且$1001 \cdot 2 + 221 \cdot (-9) = 2002 - 1989 = 13$。
3. 除最后一个外，所有商都是1，余数沿斐波那契数列递减：144，89，55，…，1，0。算法做了12次除法，最大公约数是1，且$377 \cdot 89 - 233 \cdot 144 = 33553 - 33552 = 1$。
:::

::: solution exr:div-division-practice
1. $47 = 7 \cdot 6 + 5$; $-47 = (-8) \cdot 6 + 1$; $0 = 0 \cdot 6 + 0$; $6 = 0 \cdot 47 + 6$.
2. 将@thm:division-algorithm应用于$a$和$\lvert b \rvert = -b > 0$：存在唯一的$q'$和$r$，满足$a = q' (-b) + r$和$0 \leq r < \lvert b \rvert$。令$q = -q'$。则$a = qb + r$。若还有$a = q_1 b + r_1$且$0 \leq r_1 < \lvert b \rvert$，则$a = (-q_1)(-b) + r_1$，由定理的唯一性可得$-q_1 = q'$和$r_1 = r$。对于$a = 47$和$b = -6$：$47 = (-7)(-6) + 5$，所以$q = -7$和$r = 5$。
:::

::: solution exr:div-true-false
1. 对。如果$b = ak$，那么$bc = a(kc)$。
2. 错误：$2 \mid 1 + 1$，但$2 \nmid 1$。
3. 对。如果$b = ak$和$d = cl$，那么$bd = (ac)(kl)$。
4. 错误：$4 \mid 12$且$6 \mid 12$，但$24 \nmid 12$。对比@cor:div-coprime-product，它需要$\gcd(a, b) = 1$。
5. 错误：由$a = 5$和$b = 0$得$25 \mid 0$，由$a = 2$和$b = -2$得$4 \mid 4$。对于正的$a$和$b$，由@prop:divides-rules第4部分和@prop:int-order-rules可知此说法成立。
:::

::: solution exr:div-bases-convert
1. $100 = (1100100)_2 = (400)_5 = (64)_{16}$.
2. $(2101)_3 = 64$, $(777)_8 = 511$, $(BEEF)_{16} = 11 \cdot 4096 + 14 \cdot 256 + 14 \cdot 16 + 15 = 48879$.
3. $(1011)_2 + (111)_2 = (10010)_2$。十进制：$11 + 7 = 18 = 16 + 2$。
:::

::: solution exr:int-order-proofs
1. $c - a = (c - b) + (b - a)$是两个正整数的和，因此根据规则6，它是正数。
2. $(b + c) - (a + c) = b - a$，为正数。
4. $b - a$是正数，由规则7，$-c$也是正数。由规则6，它们的积$(b - a)(-c) = ac - bc$是正数，所以$bc < ac$。
:::

::: solution exr:div-gcd-scaling
1. 设$d = \gcd(a, b)$，$e = \gcd(ka, kb)$。数$kd$能整除$ka$和$kb$，所以$kd \leq e$。由@thm:bezout得$d = ax + by$，所以$kd = (ka)x + (kb)y$。由于$e$能整除$ka$和$kb$，它也能整除$kd$，由@prop:divides-rules第4部分得$e \leq kd$。因此$e = kd$。
2. 写$a = d a'$和$b = d b'$。对$k = d$用第1部分，得$d = \gcd(a, b) = d \gcd(a', b')$，所以$\gcd(a', b') = 1$。
3. $4200 = 600 \cdot 7$和$3600 = 600 \cdot 6$，所以最大公约数是$600 \gcd(7, 6) = 600$。
:::

::: solution exr:div-fibonacci-coprime
1. 当$n = 1$时：$\gcd(F_2, F_1) = \gcd(1, 1) = 1$。在归纳步骤中：$F_{n+2} = 1 \cdot F_{n+1} + F_n$，所以由@lem:gcd-step和归纳假设得$\gcd(F_{n+2}, F_{n+1}) = \gcd(F_{n+1}, F_n) = 1$。
2. 当$n = 1$时，数对是$(2, 1)$，而$2 = 2 \cdot 1 + 0$是一步除法。设$n \geq 2$。则$0 < F_n < F_{n+1}$，所以第一步是$F_{n+2} = 1 \cdot F_{n+1} + F_n$，剩下数对$(F_{n+1}, F_n)$。由$n - 1$的归纳假设，这个数对还需$n - 1$步。共$n$步。
:::

::: solution exr:div-remainders
1. 写$n = 2k + 1$。然后写$n^2 = 4k(k + 1) + 1$。$k$和$k + 1$之中有一个是偶数，所以$8 \mid 4k(k + 1)$。
2. $n^3 - n = (n - 1)n(n + 1)$。相邻两个整数中有一个是偶数，所以2能整除它们的积。由带余除法$n = 3q + r$，其中$r \in \{0, 1, 2\}$，进而$3$能整除$n$、$n - 1$或$n + 1$，所以3能整除这个积。由于$\gcd(2, 3) = 1$，由@cor:div-coprime-product得$6 \mid n^3 - n$。
3. 由$n = 8q + r$，$n^2$的余数就是$r^2$的余数；取$r^2$，其中$r = 0, \dots, 7$，得到余数0, 1, 4, 1, 0, 1, 4, 1。从$\{0, 1, 4\}$中任取三个数相加，和为0, 1, 2, 3, 4, 5, 6, 8, 9或12。它们除以8的余数分别是0, 1, 2, 3, 4, 5, 6, 0, 1和4。余数7从不出现。
:::

::: solution exr:div-gcd-sum
若$d \mid a$且$d \mid b$，则$d \mid b + ka$。若$d \mid a$且$d \mid b + ka$，则$d \mid (b + ka) - ka = b$。所以两个数对有相同的公因数，最大公约数也相同。于是$\gcd(n, 2n + 1) = \gcd(n, 1) = 1$，且$\gcd(2n + 1, 3n + 1) = \gcd(2n + 1, n) = \gcd(1, n) = 1$。
:::

::: solution exr:div-lean-division
```lean
theorem div_alg (a b : ℤ) (hb : 0 < b) :
    ∃ q r : ℤ, a = q * b + r ∧ 0 ≤ r ∧ r < b := by
  refine ⟨a / b, a % b, ?_, ?_, ?_⟩
  · have h := Int.mul_ediv_add_emod a b
    linear_combination -h
  · exact Int.emod_nonneg a hb.ne'
  · exact Int.emod_lt_of_pos a hb
```

第一个目标是$a = (a / b) b + a \bmod b$。它与`h`只在乘积的顺序和等号两边上不同；`linear_combination -h`用环的运算验证了两个方程的差为0。第二个目标需要$b \neq 0$，由`hb.ne'`得到。
:::

::: solution exr:div-steps-compute
1. 最大的计数在$a = 2, 3, 5, 8, 13, 21, 34, 55, 89$处增加一，到达$a \leq 100$时为9，如@fig:gcd-steps-cost所示。
2. $N = 100$约为3.5，$N = 1000$约为5.4，$N = 10000$约为7.3。每扩大10倍，平均值约增加1.9，所以它近似于常数乘以$\log N$。
3. 选取的$b$若接近$a / \varphi$，就有$\varphi = (1 + \sqrt{5})/2$，这样很多轮的商都是1。在$b = 618033988749894848$附近搜索可找到$b = 618033988749894611$，需要67步除法。@prop:div-euclid-halving给出的上界约为$2 \log_2 10^{18} \approx 120$，拉梅定理（@exr:div-lame）给出$5 \cdot 18 = 90$。这对斐波那契数$(F_{87}, F_{86})$都小于$10^{18}$，需要85步除法。
:::

::: hint exr:div-lame
1. 当$n = 1$时：$b \geq 1 = F_2$，且$a > b$，所以$a \geq 2 = F_3$。在归纳步骤中，第一步除法$a = qb + r$得到数对$(b, r)$，它还需要$n - 1$步除法。所以$b \geq F_{n+1}$且$r \geq F_n$，又因$q \geq 1$，得$a \geq b + r$。
2. 若$b$有$k$位，则$F_{n+1} \leq b < 10^k$。从$F_7 = 13 > 10$开始，反复应用$F_{m+5} > 10 F_m$，可证$F_{5k+2} > 10^k$。所以$n + 1 < 5k + 2$。
:::

::: hint exr:div-all-solutions
1. 如果$(x, y)$是解，则$a(x - x_0) = -b(y - y_0)$。除以$d$，并使用$\gcd(a/d, b/d) = 1$与@lem:div-coprime-divides得到$(b/d) \mid x - x_0$。
2. 对于$3x + 5y = 1$：$x = 2 + 5t$，$y = -1 - 3t$。对于第二个，将$252 \cdot 4 - 198 \cdot 5 = 18$乘以2。
3. 一个解是 $x = 8$, $y = 4$。通解是 $x = 8 + 11t$, $y = 4 - 7t$，只有 $t = 0$ 给出 $x, y \geq 0$。
:::

::: hint exr:div-gcd-of-powers
1. $2^m - 1 = 2^r (2^{qn} - 1) + (2^r - 1)$，且$2^n - 1$将$2^{qn} - 1 = (2^n)^q - 1$除以@prop:finite-geometric-sum的几何和。
2. 由第1部分及@lem:gcd-step可知，对每个$q$和$r$，当满足$a = qb + r$时，有$\gcd(2^m - 1, 2^n - 1) = \gcd(2^n - 1, 2^r - 1)$。这些步骤与对$(m, n)$施行欧几里得算法相同。对$n$进行强归纳法。
3. $2^{12} - 1 = 4095$.
:::

::: hint exr:div-balanced-ternary
每个整数$n$都能唯一写成$n = 3q + d$的形式，其中$d \in \{-1, 0, 1\}$。对$\lvert n \rvert$用强归纳法证明存在性：当$\lvert n \rvert \geq 2$时$\lvert q \rvert < \lvert n \rvert$。例如$10 = 9 + 1$的数字是$1, 0, 1$，$-10$的数字是$-1, 0, -1$。在天平上，数字1表示把砝码放在物品对面，数字$-1$表示把砝码放在物品同侧。用1克、3克、9克和27克的砝码，可以称出1到40克的任何整数克重。
:::

::: hint exr:div-lean-gcd
```lean
theorem euclidGcd_eq_gcd (a b : ℕ) : euclidGcd a b = Nat.gcd a b := by
  induction a, b using euclidGcd.induct with
  | case1 a => simp [euclidGcd]
  | case2 a b hb ih =>
    rw [euclidGcd]
    simp only [hb, ↓reduceDIte]
    rw [ih, Nat.gcd_comm a b, Nat.gcd_rec b a, Nat.gcd_comm]
```

`decreasing_by`线证明了该算法会终止：每次调用时第二个数都会减少，这正是@thm:euclid-algorithm的第一部分。
:::

::: hint exr:div-frobenius
1. 假设$ab - a - b = ax + by$且$x, y \geq 0$。则$ab = a(x + 1) + b(y + 1)$。所以$a \mid b(y + 1)$，由@lem:div-coprime-divides得$a \mid y + 1$，所以$y + 1 \geq a$。同理$x + 1 \geq b$。于是$ab \geq ab + ab$，这是错误的。
2. 选取满足$0 \leq x \leq b - 1$的解。则$by = n - ax > (ab - a - b) - a(b - 1) = -b$，所以$y > -1$。
3. 对于$0 \leq n \leq ab - a - b$，证明$n$和$ab - a - b - n$中恰有一个能支付。取@ex:ind-stamps、$a = 4$和$b = 5$，不能支付的数是1, 2, 3, 6, 7和11，共六个，并且$3 \cdot 4 / 2 = 6$。
:::
