---
title: 单位
---

具有逆元的类是我们可以除以的类。它们是本卷的核心：第二章的原根、第三和第四章的二次剩余，以及第十一章的RSA，都存在于这些类之中。

::: definition def:zn-unit (模n的单位)
设 $n \geq 2$。一个类 $a$ 关于 $\mathbb{Z}/n\mathbb{Z}$ 是 **单位** 模 $n$，如果 $ab = 1$ 对某个类 $b$ 成立。单位的集合是 $(\mathbb{Z}/n\mathbb{Z})^{\times}$。
:::

由@prop:inverse-mod-n可知，一个单位恰好有一个逆元，我们把它记作$a^{-1}$。F1 找出了哪些类是单位。我们用新的语言把这个结果再叙述一遍。

::: proposition prop:zn-unit-iff-coprime (单位与最大公因数)
设 $n \geq 2$。一个类 $a$ 是模 $n$ 的单位当且仅当 $\gcd(a, n) = 1$。$\mathbb{Z}/n\mathbb{Z}$中的每个非零类要么是单位，要么是零因子，两者不能同时成立。所以 $(\mathbb{Z}/n\mathbb{Z})^{\times}$ 共有 $\varphi(n)$ 个元素。
:::

::: proof
第一个命题是@prop:inverse-mod-n。第二个命题由它和@prop:zn-zero-divisor-gcd推出，因为$\gcd(a, n)$要么等于 1，要么大于 1。与$n$互素的类，就是@def:euler-phi中计数的 $\varphi(n)$ 个数所代表的那些类。
:::

因此，对于素数$p$，$\mathbb{Z}/p\mathbb{Z}$有$p - 1$个（写作$1, \dots, p - 1$），并且每个非零类都可以作除数。模20有$\varphi(20) = 8$个单位。@fig:zn-units-clock把每个单位与它的逆元连起来。

::: figure fig:zn-units-clock {fig=t1-zn-units-clock width=0.45}
模 20 的剩余类排在一个钟面上。八个单位（蓝色）是与 20 互素的类。每条弦连接一个单位与它的逆元：$3 \cdot 7 = 21$和$13 \cdot 17 = 221$模 20 都余 $1$。单位 1、9、11 和 19（带圆环）的逆元是它们自己。
:::

::: proposition prop:zn-units-closed (单位的乘积)
设 $n \geq 2$。如果 $a$ 和 $b$ 是模 $n$ 的单位，那么 $ab$ 和 $a^{-1}$ 也是单位，并且 $(ab)^{-1} = a^{-1} b^{-1}$、$(a^{-1})^{-1} = a$。
:::

::: proof
$(ab)(a^{-1} b^{-1}) = (a a^{-1})(b b^{-1}) = 1$，因为乘积是可交换且结合的。而$a^{-1} a = 1$说明$a$是$a^{-1}$的逆元。
:::

## 简化剩余系

在欧拉定理的证明（@prop:euler-theorem）中，F1 将与 $n$互素的数乘以 $a$。这个集合有个名称。

::: definition def:zn-reduced-system (简化剩余系)
设 $n \geq 2$。如果一组 $\varphi(n)$ 个整数恰好包含每个模 $n$ 的单位类中的一个整数，那么它就是模 $n$ 的**简化剩余系**。
:::

模 12 时，$\{1, 5, 7, 11\}$是简化剩余系，$\{1, 5, -5, -1\}$也是。模质数$p$时，$1, 2, \dots, p - 1$构成一个简化剩余系。如果$\{r_1, \dots, r_n\}$是完全剩余系，那么其中与$n$互素的元素构成简化剩余系。

::: proposition prop:zn-reduced-scale (乘以一个简化剩余系)
设$\{r_1, \dots, r_m\}$是模$n$的简化剩余系，其中$m = \varphi(n)$，且$a$是模$n$的单位。则$\{a r_1, \dots, a r_m\}$是模$n$的简化剩余系。
:::

::: proof
每个$a r_i$都是单位，由@prop:zn-units-closed可知。如果$a r_i \equiv a r_j$，两边同时乘以$a^{-1}$，可得$r_i \equiv r_j$，因此$i = j$。所以，这$m$个数落在$m$个不同的单位类中，而单位类一共只有$m$个。
:::

这是欧拉定理证明的核心：把$m$个同余式$a r_i \equiv r_{\sigma(i)}$相乘，再约去单位$r_1 \cdots r_m$，就得到$a^{\varphi(n)} \equiv 1 \pmod n$。换句话说，映射$x \mapsto ax$会重新排列所有的单位。@fig:zn-opening中单位所在的行展示了$n = 12$时的情形。

::: example ex:zn-reduce-exponent (化简指数)
求 $7^{2026} \bmod 30$。由于 $\gcd(7, 30) = 1$ 和 $\varphi(30) = 8$，欧拉定理给出 $7^8 \equiv 1$。现在 $2026 = 8 \cdot 253 + 2$，所以 $7^{2026} = (7^8)^{253} \cdot 7^2 \equiv 49 \equiv 19 \pmod{30}$。
:::

欧拉定理给出 $a^{\varphi(n)} \equiv 1$，但更小的指数有时也成立。模 12 下，每个单位满足 $a^2 = 1$，尽管 $\varphi(12) = 4$。每个 $a$ 的最小这样的指数是其$a$的阶，这是第二章的内容。

::: check chk:zn-units
1. 列出模 18 的单位，并将每个单位与其逆元配对。
2. 求 13 模 20 的逆元，使用 @fig:zn-units-clock，并验证之。
3. 求 $11^{1001} \bmod 24$。
:::
