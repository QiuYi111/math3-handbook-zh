---
title: 两个平方数的和
---

从素数推广到所有$n$。第一个工具是一个把两个平方和相乘的恒等式。

::: proposition prop:sqs-brahmagupta (两个平方和的乘积)
对所有数 $a, b, c, d$，
$$
(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2 .
$$
两个平方和的乘积仍然是一个平方和。
:::

::: proof
两边都等于$a^2 c^2 + a^2 d^2 + b^2 c^2 + b^2 d^2$，因为右边的交叉项$-2abcd$和$+2abcd$相互抵消。
:::

这是**婆罗摩笈多-斐波那契恒等式**。丢番图在《算术》中用过它，婆罗摩笈多则在628年给出了$x^2 - N y^2$的一般形式[@weil1984]。交换$c, d$后，可得到第二种形式$(ac + bd)^2 + (ad - bc)^2$。例如$5 \cdot 13 = (2^2 + 1^2)(3^2 + 2^2)$给出$65 = 4^2 + 7^2 = 8^2 + 1^2$。

## 准则

一个素数$q \equiv 3 \pmod 4$只能以特殊的方式整除两个平方数之和。

::: lemma lem:sqs-divides-both (模4余3的素数同时整除两项。)
设$q \equiv 3 \pmod 4$为质数。若$q \mid x^2 + y^2$，则$q \mid x$且$q \mid y$。
:::

::: proof
假设$q \nmid y$，设$y'$是$y$模$q$的逆元。则$(x y')^2 \equiv -1 \pmod q$，所以$-1$是模$q$的平方剩余。当$q \equiv 3 \pmod 4$时这不对（@sec:qres-minus-one-two）。所以$q \mid y$，从而$q \mid x^2$，因此$q \mid x$。
:::

::: theorem thm:sqs-two-squares (两个平方数的和)
正整数$n$是两个平方数之和，当且仅当每个满足$q \equiv 3 \pmod 4$的素数在$n$中的指数都是偶数。
:::

::: proof
假设条件成立。那么$n = m^2 k$，其中$k$是质数 2 和一些满足$p \equiv 1 \pmod 4$的质数的乘积，允许$k = 1$。这些质数都是两个平方数之和（@thm:sqs-two-squares-prime）。于是由@prop:sqs-brahmagupta，$k$也是两个平方数之和，记为$k = x^2 + y^2$。从而$n = (mx)^2 + (my)^2$。

反过来，对$n$用强归纳法。设$n = x^2 + y^2$。若没有满足$q \equiv 3 \pmod 4$的素数整除$n$，则无需证明。否则，设$q \equiv 3 \pmod 4$是一个整除$n$的素数。由@lem:sqs-divides-both，$q \mid x$且$q \mid y$。所以$q^2 \mid n$，且$n / q^2 = (x/q)^2 + (y/q)^2$是更小的两个平方数之和。由归纳法，每个满足$q' \equiv 3 \pmod 4$的素数在$n/q^2$中的指数都是偶数，所以它在$n$中的指数也是偶数。
:::

例如，$245 = 5 \cdot 7^2 = 7^2 (2^2 + 1^2) = 14^2 + 7^2$是两个平方数的和，而$21 = 3 \cdot 7$和$63 = 3^2 \cdot 7$不是两个平方数的和。

## 计算表示的个数

设$r_2(n)$是满足$x^2 + y^2 = n$的整数对$(x, y)$的个数，符号和顺序都计入，如@fig:sqs-opening所示。设$\chi(d)$在$d$为偶数时取$0$，在$d \equiv 1 \pmod 4$时取$1$，在$d \equiv 3 \pmod 4$时取$-1$。则$\chi$是完全积性函数。

::: proposition prop:sqs-r2 (表示的个数)
对于每一个 $n \geq 1$，
$$
r_2(n) = 4 \sum_{d \mid n} \chi(d) .
$$
若$n = 2^c \prod p_j^{e_j} \prod q_k^{f_k}$，其中$p_j \equiv 1$且$q_k \equiv 3 \pmod 4$，则当所有$f_k$都是偶数时，它是$4 \prod (e_j + 1)$；否则为$0$。
:::

和式$\sum_{d \mid n} \chi(d)$由@thm:arf-multiplicative-sum可知是积性的。在$p^e$处，当$p \equiv 1$时，它是$e + 1$；在$2^c$处，它是$1$；在$q^f$处，当$q \equiv 3$时，它是$1 - 1 + 1 - \dots$；当$f$为偶数时它等于$1$，当$f$为奇数时它等于$0$。所以两种形式一致。证明它们是在数点的，将在@sec:sqs-gaussian中给出。例如，65 的因数是$1, 5, 13, 65$，都满足$\equiv 1 \pmod 4$，所以$r_2(65) = 16$。@fig:sqs-r2表明，当$n \leq 100$时$r_2(n)$。

::: figure fig:sqs-r2 {fig=t1-sqs-r2 width=0.95}
圆上点的数量$r_2(n)$为$x^2 + y^2 = n$，对于$n \leq 100$，其中57个$n$的值为0。最大值16出现在$65 = 5 \cdot 13$和$85 = 5 \cdot 17$（橙色）。
:::

平均而言，$r_2(n)$是$\pi$：和$\sum_{n \leq x} r_2(n)$统计了$\mathbb{Z}^2$在面积为$\pi x$的圆盘内的点数，而每个点都位于自己的、紧靠圆盘的单位正方形内。

::: check chk:sqs-two-all
1. 用@prop:sqs-brahmagupta把$221 = 13 \cdot 17$写成两个平方数之和，有两种方法。
2. 90、91 和 92 中哪些是两个平方数的和？
3. 用@prop:sqs-r2计算$r_2(50)$，并列出满足$x \geq y \geq 0$的数对。
:::
