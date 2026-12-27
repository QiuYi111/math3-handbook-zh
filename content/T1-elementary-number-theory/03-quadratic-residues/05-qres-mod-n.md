---
title: 模n的二次同余式
---

本节求解$a x^2 + b x + c \equiv 0$模任意$n$。中国剩余定理将问题化为素数幂的情形，如@prop:zn-root-count，而配方法将其化为$x^2 \equiv d$。

## 配方法

设$p$为奇素数，且$p \nmid a$。将同余式两边乘以单位$4a$：
$$
4a(a x^2 + b x + c) = (2 a x + b)^2 - (b^2 - 4ac).
$$
所以当且仅当$y = 2ax + b$满足$y^2 \equiv D$时，$a x^2 + b x + c \equiv 0 \pmod p$成立，其中判别式$D = b^2 - 4ac$。每个$y$对应一个$x$，因为$2a$是单位。因此解的个数是$1 + \left(\frac{D}{p}\right)$，与实二次方程根据$D$的符号决定解的个数的情况相同。

例如，$x^2 + x + 1 \equiv 0 \pmod 7$有$D = -3 \equiv 4 = 2^2$。然后$2x + 1 \equiv \pm 2$，所以$x \equiv 4$或$x \equiv 2$，而且确实$4^2 + 4 + 1 = 21$和$2^2 + 2 + 1 = 7$。同余式$3x^2 + 5x + 1 \equiv 0 \pmod 7$有$D = 13 \equiv -1$，这是一个模7的非剩余，所以它没有解。

该公式需要$p$为奇数，因为它要除以2。模2时，检验$x = 0$和$x = 1$。

## 奇素数幂

设$p$为奇素数，且$p \nmid d$。方程$x^2 \equiv d \pmod p$的根可通过赫尔曼引理（@thm:zn-hensel）提升至$p^k$，因为导数$2x$在模$p$下不等于$\equiv 0$。因此，若$\left(\frac{d}{p}\right) = 1$，则$x^2 \equiv d \pmod{p^k}$有恰好两个解；若$\left(\frac{d}{p}\right) = -1$，则无解。

例如，$x^2 \equiv -1 \pmod{25}$。模 5，$x \equiv 2$。设 $x = 2 + 5t$：则 $x^2 = 4 + 20t + 25t^2 \equiv -1 \pmod{25}$表示 $5 + 20t \equiv 0$，即 $1 + 4t \equiv 0 \pmod 5$，且 $t \equiv 1$。所以 $x = 7$，且 $49 \equiv -1 \pmod{25}$。另一个根是 $-7 \equiv 18$。

## 2的幂

模2的幂时，亨泽尔引理不适用，因为导数$2x$是偶数。答案取决于$d$模8的值。

::: proposition prop:qres-mod-2k (奇数的平方模2的幂)
设$d$为奇数且$k \geq 1$。

1. 对于$k = 1$，$x^2 \equiv d \pmod 2$始终有唯一解$x \equiv 1$。
2. 对于$k = 2$，若$d \equiv 1 \pmod 4$则有两个解，否则无解。
3. 对于$k \geq 3$，若$d \equiv 1 \pmod 8$则有四个解，否则无解。
:::

::: proof
第1部分和第2部分可以手工检验：模4时，奇数的平方都同余于$1^2 \equiv 3^2 \equiv 1$。对于第3部分，设$x$是奇数。那么$x^2 - 1 = (x - 1)(x + 1)$是两个连续偶数的乘积，其中一个是4的倍数，所以$8 \mid x^2 - 1$。因此有解时必有$d \equiv 1 \pmod 8$。

现在设$d \equiv 1 \pmod 8$。我们用对$k \geq 3$的归纳证明有解。当$k = 3$时，取$x = 1$。设$x^2 = d + 2^k m$，其中$x$是奇数。如果$m$是偶数，那么$x$是模$2^{k+1}$的解。如果$m$是奇数，令$y = x + 2^{k-1}$：
$$
y^2 = x^2 + 2^k x + 2^{2k-2} \equiv d + 2^k (m + x) \pmod{2^{k+1}},
$$
因为$2k - 2 \geq k + 1$。这里$m + x$是偶数，所以$y^2 \equiv d \pmod{2^{k+1}}$。

为了数出解的个数，注意满足$d \equiv 1 \pmod 8$的奇数是模$2^k$的$2^{k-3}$个$2^{k-1}$单位，并且每个都是平方。如果$y^2 \equiv d$成立，那么$x^2 \equiv d$的解就是满足$u^2 \equiv 1$的$x = y u$。所以所有平方的根的个数都相同，这个数目是$2^{k-1}/2^{k-3} = 4$。
:::

模 $2^k$、$k \geq 3$时，1 的四个平方根是 $\pm 1$ 和 $\pm 1 + 2^{k-1}$。这与 @prop:ord-two-power 一致：单位是 $\pm 5^j$，平方是 $5^{2j}$。@fig:qres-mod-2k 展示了 $2^5 = 32$ 的情形。

::: figure fig:qres-mod-2k {fig=t1-qres-mod-2k width=0.95}
奇数的平方模 32。所有十六个箭头都指向 1、9、17 或 25，即 $\equiv 1 \pmod 8$ 的类，且每一类都接收到四个箭头。
:::

## 任意模数

中国剩余定理把各素数幂组合起来。

::: proposition prop:qres-mod-n-count (模 n 的平方根)
设 $n = 2^e p_1^{e_1} \cdots p_r^{e_r}$，其中 $p_1, \dots, p_r$ 为互不相同的奇素数，且 $e_i \geq 1$。设 $d$ 是模 $n$ 的单位。同余式 $x^2 \equiv d \pmod n$ 的解的个数是
$$
N_2 \cdot \prod_{i=1}^{r} \Bigl( 1 + \left(\frac{d}{p_i}\right) \Bigr),
$$
其中，当 $e \leq 1$ 时 $N_2 = 1$；当 $e = 2$ 时，为 $N_2 = 2$ 或 $0$；当 $e \geq 3$ 时，为 $N_2 = 4$ 或 $0$，如 @prop:qres-mod-2k 所示。
:::

::: proof
由 @prop:zn-root-count，模 $n$ 的解的个数等于模 $2^e$ 的解的个数与每个模 $p_i^{e_i}$ 的解的个数的乘积。模 $p_i^{e_i}$ 时，解的个数为 $1 + \left(\frac{d}{p_i}\right)$，如上用 Hensel 引理所示。
:::

所以，$x^2 \equiv d \pmod n$ 有解当且仅当 $d$ 是模 $n$ 的每个奇素数的剩余，且 $d$ 在模 4 或模 8 下属于正确的类。这时根的个数是 2 的幂。对于 $n = 77$ 和 $d = 15$：$15 \equiv 1 \pmod 7$ 和 $15 \equiv 4 \pmod{11}$ 都是剩余，所以有四个根。它们分别满足 $x \equiv \pm 1 \pmod 7$ 和 $x \equiv \pm 2 \pmod{11}$，由此得到 $x = 13, 20, 57, 64$。确实，$13^2 = 169 = 2 \cdot 77 + 15$。

当模 $n = pq$ 的两个素因数都很大时，知道 $p$ 和 $q$ 的程序可以用 Tonelli-Shanks 算法和中国剩余定理求出四个根。不知道因数时，目前还没有已知的快速方法。事实上，若两个根 $x$ 和 $y$ 满足 $y \not\equiv \pm x$，就能得到因数 $\gcd(x - y, n)$，因为 $n \mid (x - y)(x + y)$。对于 $n = 77$，有 $\gcd(57 - 13, 77) = 11$。所以，计算模 $n$ 的平方根与分解 $n$ 一样难。Rabin 密码系统就基于这一点，第 11 章将用到它。

::: check chk:qres-mod-n
1. $x^2 + 3x + 1 \equiv 0 \pmod{11}$有多少个解？
2. 下列数中哪些是模 32 的平方数？17，21，25。
3. $x^2 \equiv 1 \pmod{120}$有多少个解？
:::
