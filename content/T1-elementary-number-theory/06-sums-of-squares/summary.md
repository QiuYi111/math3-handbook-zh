---
title: 本章小结
---

- 一个奇素数能表示为两个平方数的和，当且仅当它$\equiv 1 \pmod 4$（@thm:sqs-two-squares-prime）。一种证明用了Thue引理（@thm:sqs-thue）和$-1$的一个平方根；Zagier的证明用了一个对合（@prop:sqs-zagier-involution）。
- 婆罗摩笈多-斐波那契恒等式（@prop:sqs-brahmagupta）给出判别准则：$n$是两个平方数的和，当且仅当每个素数$q \equiv 3 \pmod 4$整除它时，其幂次为偶数（@thm:sqs-two-squares）。表示的个数为$r_2(n) = 4 \sum_{d \mid n} \chi(d)$（@prop:sqs-r2）。
- 高斯整数具有带余除法（@prop:sqs-gaussian-division）、欧几里得算法和唯一分解。它们的素数是$1 + i$、素数$q \equiv 3 \pmod 4$，以及素数$p \equiv 1 \pmod 4$的因子$a \pm bi$（@thm:sqs-gaussian-primes）。$p$与$a + i$的最大公因数可以写成$p$，即$x^2 + y^2$，很快（@alg:sqs-two-squares）。
- 每个非负整数都是四个平方数的和（@thm:sqs-four-squares），由欧拉恒等式（@prop:sqs-euler-identity）和下降法得出。形如$4^a(8b + 7)$的数不是三个平方数的和（@prop:sqs-three-squares-obstruction），其余的数都是（@prop:sqs-three-squares）。
- 在华林问题中，$g(2) = 4$，$g(3) = 9$，$g(4) = 19$，并且对每个$k$，$g(k)$都是有限的。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $r_2(n)$ | 整数对 $(x, y)$ 的个数，满足 $x^2 + y^2 = n$ | @sec:sqs-two-all |
| $\chi(d)$ | $d$ 为偶数时取 0，$d \equiv 1 \pmod 4$时取 1，$d \equiv 3 \pmod 4$时取 $-1$ | @sec:sqs-two-all |
| $\mathbb{Z}[i]$ | 高斯整数环 $a + bi$ | @sec:sqs-gaussian |
| $N(\alpha)$ | 高斯整数 $a + bi$ 的范数 $a^2 + b^2$ | @sec:sqs-gaussian |
| $r_4(n)$ | 四个整数的平方和等于 $n$ 的四元组个数 | @sec:sqs-four |
| $g(k)$ | 最小的 $s$，使得每一个正整数都可以表示为 $s$ 个指数为 $k$ 的幂的和 | @sec:sqs-three-waring |
