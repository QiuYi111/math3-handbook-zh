---
title: 练习
---

::: exercise exr:pf-parity-facts {level=1}
设$m$和$n$为整数。从@def:even和@def:odd中证明每个命题。

1. 如果$m$是偶数，那么$mn$也是偶数。
2. 如果$m$是偶数且$n$是奇数，那么$m + n$是奇数。
3. 如果$n$是奇数，那么$n + 1$是偶数。
4. 如果$m$和$n$是奇数，那么$m - n$是偶数。
5. 如果$n$是偶数，那么$-n$也是偶数。
:::

::: exercise exr:pf-odd-square {level=1}
直接证明奇数的平方是奇数，不使用@prop:pf-odd-product。然后证明：对每个奇整数$n$，$n^2 + 3n$都是偶数。
:::

::: exercise exr:sum-of-two-evens {level=1 lean=true}
证明两个偶数的和仍是偶数。先在纸上写出证明过程。然后完成下面的Lean证明。使用@sec:proofs-in-lean中的第一个示例作为范例。

```lean
example : ∀ m n : ℤ, Even m → Even n → Even (m + n) := by
  intro m n hm hn
  sorry
```

回想一下，Mathlib 将 `Even m`写作“存在一个 `r`满足 `m = r + r`”。
:::

::: exercise exr:pf-write-contrapositive {level=1}
写出每个命题的逆否命题。然后说明这两种形式中哪一种更容易证明，并证明它。

1. 如果$n^2$是奇数，那么$n$是奇数。
2. 如果$3n + 1$是偶数，那么$n$是奇数。
3. 设$x$为一个实数。若$x^2 + x < 0$，则$x < 0$。
:::

::: exercise exr:pf-find-counterexamples {level=1}
给每个命题举一个反例。

1. 对于每一个自然数$n$，数$2^n + 1$是质数。
2. 对所有整数$a$和$b$，若$a$整除$b^2$，则$a$整除$b$。
3. 对每个实数 $x > 0$, $\frac1x \le x$。
4. 每个大于2的偶数都是两个不同质数的和。
:::

::: exercise exr:pf-lean-change-line {level=1 lean=true}
这是@sec:proofs-in-lean的第一个列表。

```lean
example : ∀ m n : ℤ, Odd m → Odd n → Even (m + n) := by
  intro m n hm hn
  rcases hm with ⟨k, hk⟩
  rcases hn with ⟨l, hl⟩
  exact ⟨k + l + 1, by omega⟩
```

修改这个命题，再修改另一行，让证明显示：

1. 两个奇整数的差$m - n$是偶数；
2. $m + n + 4$是偶数当$m$和$n$都是奇数时。
:::

::: exercise exr:pf-sqrt-three {level=2}
证明不存在有理数$x$满足$x^2 = 3$。首先证明：若$n^2$是3的倍数，则$n$也是3的倍数。使用逆否命题，并考虑情形$n = 3k + 1$和$n = 3k + 2$。
:::

::: exercise exr:pf-sqrt-six {level=2}
证明不存在有理数$x$满足$x^2 = 6$。
:::

::: exercise exr:pf-two-and-three {level=2}
证明不存在正整数$a$和$b$满足$2^a = 3^b$。
:::

::: exercise exr:pf-squares-mod-three {level=2}
证明每一个整数的平方都具有形式$3j$或$3j + 1$，其中$j$为一个整数。推得形如$3j + 2$的整数不可能是平方数。
:::

::: exercise exr:pf-fourth-powers {level=2}
证明整数$n$的四次方$n^4$的末位数字是 0、1、5 或 6。像@ex:pf-last-digit那样，用穷举法证明。
:::

::: exercise exr:pf-find-the-error {level=2}
每项“证明”都存在错误。找出错误，并说明该结论是否成立。

1. 断言：两个奇整数的乘积是平方数。证明：设$m = 2k + 1$和$n = 2k + 1$。那么$mn = (2k + 1)^2$，它是一个平方数。
2. 断言：如果$n^2$是 4 的倍数，那么$n$是 4 的倍数。证明：如果$n = 4k$，那么$n^2 = 16k^2 = 4(4k^2)$。
3. 断言：对每个整数$n$，$n^2 \ge n$。证明：当$n = 0, 1, 2, 3$时，我们分别得到$0 \ge 0$、$1 \ge 1$、$4 \ge 2$和$9 \ge 3$。
:::

::: exercise exr:pf-lean-parity {level=2 lean=true}
完成每一个 Lean 证明。用`rcases`拆开假设，用`exact`结合一个具体的数，用`omega`或`ring`来证明等式。

```lean
example (n : ℤ) (h : Odd n) : Odd (n + 2) := by
  sorry

example (n : ℤ) (h : Even n) : Even (n * n) := by
  sorry

example (n : ℤ) : Odd (2 * n + 7) := by
  sorry
```
:::

::: exercise exr:pf-sqrt2-plus-sqrt3 {level=3}
证明$\sqrt2 + \sqrt3$是无理数。你可以使用@thm:no-rational-square-two和@exr:pf-sqrt-six。
:::

::: exercise exr:pf-four-consecutive {level=3}
证明四个连续整数的乘积加一是一个平方数：对每个整数$n$，$n(n + 1)(n + 2)(n + 3) + 1$都是平方数。先对$n = 1, 2, 3$求出这个平方数。
:::

::: exercise exr:pf-sum-of-two-squares {level=3}
证明不存在形如$4j + 3$的整数可以表示为两个整数的平方和。
:::

::: exercise exr:pf-primes-six {level=3}
证明：每个大于 3 的质数都具有$6k + 1$或$6k + 5$的形式，其中$k$是某个整数。反过来也成立吗？
:::

::: exercise exr:pf-irrational-power {level=4 source=jarden1953}
证明存在无理数 $a$ 和 $b$，使得 $a^b$ 为有理数。考虑数 $\sqrt2^{\sqrt2}$。它是有理数或无理数。在每种情况下，求出 $a$ 和 $b$。

然后解释为什么这个证明没有告诉你两种情况中哪一个成立。这种证明方式显示某个对象存在，却并未给出该对象。
:::

## 讨论一下

- 向朋友解释：一百万次检查不能证明两个奇数的和是偶数，而开篇的圆点却可以。
- 从课本里找一个命题，它既可以直接证明，也可以用逆否命题证明。你更喜欢哪一种证明？为什么？
- 一些数学家只在证明提供了该对象时才接受存在性证明。从这一观点来看，讨论@exr:pf-irrational-power。
- 用计算机做穷举证明，可能有上百万种情况。你会相信这样的证明吗？你希望检查什么？
- 与同伴讨论：没有已知证明的命题与假命题有什么区别？
