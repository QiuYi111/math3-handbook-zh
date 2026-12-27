---
title: 练习
---

::: exercise exr:div-gcd-by-hand {level=1}
对每一对数，用@alg:euclid求最大公约数，再用扩展算法找出整数$x$和$y$，使$ax + by = \gcd(a, b)$成立。检验每一个答案。

1. $a = 84$, $b = 60$.
2. $a = 1001$, $b = 221$.
3. $a = 377$，$b = 233$。（它们都是斐波那契数；数一数进行了多少次除法。）
:::

::: exercise exr:div-division-practice {level=1}
1. 对$(a, b) = (47, 6)$、$(-47, 6)$、$(0, 6)$和$(6, 47)$这四种情形，分别求$a$除以$b$的商和余数。
2. 对于$b < 0$，存在唯一的$q$和$r$，使$a = qb + r$且$0 \leq r < \lvert b \rvert$。用@thm:division-algorithm证明这一点，并对$a = 47$和$b = -6$，分别求出$q$和$r$。
:::

::: exercise exr:div-true-false {level=1}
判断真假。对每个正确的命题，用@def:divides证明；对每个错误的命题，给出反例。

1. 若$a \mid b$，则$a \mid bc$对每个整数$c$成立。
2. 如果 $a \mid b + c$，那么 $a \mid b$ 或 $a \mid c$。
3. 如果$a \mid b$和$c \mid d$，那么$ac \mid bd$。
4. 如果$a \mid c$和$b \mid c$，那么$ab \mid c$。
5. 如果 $a^2 \mid b^2$，那么 $a \leq b$。
:::

::: exercise exr:div-bases-convert {level=1}
1. 把 100 写成二进制、五进制和十六进制。
2. 把$(2101)_3$、$(777)_8$和$(BEEF)_{16}$转换成十进制。
3. 把$(1011)_2 + (111)_2$在二进制中逐位相加（注意进位），再用十进制验算结果。
:::

::: exercise exr:int-order-proofs {level=1}
用@def:integers和@def:int-order中的规则，证明@prop:int-order-rules的第 1、2、4 部分。
:::

::: exercise exr:div-gcd-scaling {level=2}
设$a$和$b$为整数，不同时为0，且设$d = \gcd(a, b)$。

1. 证明：对每个整数$k \geq 1$，$\gcd(ka, kb) = k \gcd(a, b)$。用@thm:bezout和@cor:div-divides-gcd。
2. 证明 $\gcd(a/d, b/d) = 1$。
3. 用第1部分的结果计算$\gcd(4200, 3600)$，不使用欧几里得算法。
:::

::: exercise exr:div-fibonacci-coprime {level=2}
设$F_n$是@def:fibonacci中的斐波那契数。

1. 由数学归纳法证明：$\gcd(F_{n+1}, F_n) = 1$对每个$n \geq 1$成立。
2. 证明：对每个$n \geq 1$，@alg:euclid对$(F_{n+2}, F_{n+1})$恰好进行$n$次除法。
:::

::: exercise exr:div-remainders {level=2}
1. 证明每一个奇整数的平方除以8的余数都是1。
2. 证明：对每个整数$n$，$n^3 - n$都能被 6 整除。可以按$n \bmod 6$分类讨论，或用@cor:div-coprime-product给出更简短的证明。
3. 证明：不存在形如$8k + 7$的整数能写成三个平方数之和。（先求出平方数除以 8 的余数。）
:::

::: exercise exr:div-gcd-sum {level=2}
证明对所有整数 $\gcd(a, b) = \gcd(a, b + ka)$、$a$、$b$ 和 $k$，式子成立。然后计算每个整数 $n \geq 1$ 对应的 $\gcd(n, 2n + 1)$ 和 $\gcd(2n + 1, 3n + 1)$。
:::

::: exercise exr:div-lean-division {level=2 lean=true}
在 Lean 中，整数的商和余数分别是`a / b`和`a % b`。Mathlib 证明了`Int.mul_ediv_add_emod a b : b * (a / b) + a % b = a`、`Int.emod_nonneg a : b ≠ 0 → 0 ≤ a % b`和`Int.emod_lt_of_pos a : 0 < b → a % b < b`。用它们证明@thm:division-algorithm的存在性部分：

```lean
theorem div_alg (a b : ℤ) (hb : 0 < b) :
    ∃ q r : ℤ, a = q * b + r ∧ 0 ≤ r ∧ r < b := by
  sorry
```

用`refine ⟨a / b, a % b, ?_, ?_, ?_⟩`给出见证项，并用`linear_combination`完成第一个目标。
:::

::: exercise exr:div-steps-compute {level=2 compute=true}
使用@sec:gcd中的 Go 函数`GCD`，它还会返回除法的次数。

1. 对于每一个$n \leq 100$，找出在$a > b \geq 1$的配对之间满足$a \leq n$的最大除法次数，并验证该数值恰好在斐波那契数处上升，如@fig:gcd-steps-cost所示。
2. 求所有数对 $1 \leq b < a \leq N$ 在 $N = 100$、1000 和 10000 中的平均除法次数。它如何随 $N$ 增长？
3. 对于$a = 10^{18}$，找出一个$b < a$，使算法进行的除法次数尽可能多，并与@prop:div-euclid-halving给出的上界作比较。
:::

::: exercise exr:div-lame {level=3}
本题证明拉梅定理。设$F_n$为斐波那契数。

1. 假设@alg:euclid对一对数$a > b \geq 1$进行了$n \geq 1$次除法。对$n$归纳，证明$b \geq F_{n+1}$且$a \geq F_{n+2}$。
2. 对$n \geq 2$，用$F_{n+5} > 10 F_n$说明：$b$的除法次数最多是它十进制位数的五倍。
:::

::: exercise exr:div-all-solutions {level=3}
设$a$和$b$为整数，且不同时为0，设$d = \gcd(a, b)$，设$(x_0, y_0)$为方程$ax + by = c$的一个整数解。

1. 证明：整数解恰好是满足$t \in \mathbb{Z}$的数对$x = x_0 + (b/d) t$、$y = y_0 - (a/d) t$。用@exr:div-gcd-scaling和@lem:div-coprime-divides。
2. 求$3x + 5y = 1$及$252x + 198y = 36$的所有整数解。
3. 求$7x + 11y = 100$的所有满足$x, y \geq 0$的解。
:::

::: exercise exr:div-gcd-of-powers {level=3}
1. 证明：若$m = qn + r$，则$2^m - 1 = (2^n - 1) \cdot s + (2^r - 1)$对整数$s$成立。
2. 由此推出$m, n \geq 1$时$\gcd(2^m - 1, 2^n - 1) = 2^{\gcd(m, n)} - 1$成立：对指数应用欧几里得算法。
3. 计算 $\gcd(2^{36} - 1, 2^{24} - 1)$。
:::

::: exercise exr:div-balanced-ternary {level=3}
证明：每个整数$n$（包括负整数）在$n \neq 0$时都能唯一地写成$n = \sum_{i=0}^{k} d_i 3^i$，其中$d_i \in \{-1, 0, 1\}$且$d_k \neq 0$。用除以 3 的带余除法，但余数取$-1, 0, 1$而不是$0, 1, 2$。用这种形式写出 10 和$-10$。这些表示说明了什么？用 1 克、3 克、9 克和 27 克的砝码和双盘天平称物体时，它们说明了什么？
:::

::: exercise exr:div-lean-gcd {level=3 lean=true}
下面是 Lean 中的欧几里得算法，以及证明它会停止的证明：每次调用时第二个参数都会减小。

```lean
def euclidGcd (a b : ℕ) : ℕ :=
  if h : b = 0 then a else euclidGcd b (a % b)
termination_by b
decreasing_by exact Nat.mod_lt a (Nat.pos_of_ne_zero h)

#eval euclidGcd 252 198   -- 18

theorem euclidGcd_eq_gcd (a b : ℕ) : euclidGcd a b = Nat.gcd a b := by
  sorry
```

用随定义进行的归纳法`induction a, b using euclidGcd.induct`证明该定理。在第二种情形中，使用`Nat.gcd_rec`（即 Mathlib 中@lem:gcd-step的形式）和`Nat.gcd_comm`。@thm:euclid-algorithm的哪一部分由`decreasing_by`行证明？
:::

::: exercise exr:div-frobenius {level=4 source=ramirezalfonsin2005}
设$a$和$b$是互质的整数，且$a, b \geq 2$。若某个自然数$n$可以写成$n = ax + by$，其中$x$和$y$是自然数，则称它为可支付的。就像@ex:ind-stamps中用$a$分和$b$分的邮票付邮资那样。

1. 证明$ab - a - b$不可支付。
2. 证明：每个$n > ab - a - b$都可支付。先求$ax + by = n$的一个整数解，再用@exr:div-all-solutions把$x$移到范围$0 \leq x < b$内。
3. 证明恰好有$(a - 1)(b - 1)/2$个自然数无法支付。将$n$与$ab - a - b - n$配对。
:::

## 谈谈它

- @def:integers中的规则对有理数也成立。在$\mathbb{Q}$中，带余除法和最大公约数会出什么问题？
- @thm:bezout的证明显示$x$和$y$存在，且扩展算法能够找到它们。你更偏好哪一个证明？为什么数学家可能希望同时拥有这两个证明？
- 电脑为什么用二进制（基数为2）存数字，而不用十进制（基数为10）？如果改用十进制，本章的算法会有什么变化？
- @prop:div-euclid-halving说明最多大约需要$2 \log_2 a$次除法，而拉梅定理给出了更好的界。为什么计算的代价随数字的位数增长，而不是随数字本身的大小增长，这一区别为什么重要？
