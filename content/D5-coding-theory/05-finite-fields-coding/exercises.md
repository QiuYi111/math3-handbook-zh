---
title: 练习
---

::: exercise exr:ffc-log-f8 {level=1}
设$g^3 = g + 1$在$\mathbb{F}_8$中。列出每个非零元素的对数表，用它求$(g^2 + 1)(g^2 + g)$和$g + 1$的逆元。
:::

::: exercise exr:ffc-cosets-nine {level=1}
求 2 模 9 的循环陪集，并求$x^9 - 1$在$\mathbb{F}_2$上的因式分解。$x^9 - 1$在哪个最小的域上分解为一次因式？
:::

::: exercise exr:ffc-trace-f4 {level=1}
求每个$\mathbb{F}_4$中的元素在$\mathbb{F}_2$上的迹，以及每个$\mathbb{F}_8$中的元素在@exr:ffc-log-f8记号下的迹。
:::

::: exercise exr:ffc-primitive-three {level=1}
求$\mathbb{F}_3$上所有次数为2的本原多项式，方法见@alg:ffc-primitive-test。
:::

::: exercise exr:ffc-primitive-mersenne {level=2}
设$2^m - 1$为素数。证明：$\mathbb{F}_2$上每个次数为$m$的不可约多项式都是本原的。利用$m = 11$的两种计数，说明仅$m$为素数还不够。
:::

::: exercise exr:ffc-coset-count {level=2}
设$\gcd(n, q) = 1$。证明：模$n$下$q$的循环陪集数等于对所有整除$n$的$d$求和得到的$\varphi(d)/e_d$之和，其中$e_d$是$q$模$d$的阶。$x^{63} - 1$在$\mathbb{F}_2$上有多少个不可约因式？
:::

::: exercise exr:ffc-trace-kernel {level=2}
设$\operatorname{Tr}$是从$\mathbb{F}_{q^m}$到$\mathbb{F}_q$的迹。证明：$\operatorname{Tr}(a) = 0$当且仅当存在某个$b \in \mathbb{F}_{q^m}$使$a = b^q - b$。由此推出：$x^2 + x + c$在$\mathbb{F}_{2^m}$中有根当且仅当$c$在$\mathbb{F}_2$上的迹为 0。
:::

::: exercise exr:ffc-reciprocal {level=2}
设$f$是$\mathbb{F}_q$上次数为$m \ge 1$的首一多项式，且$f(0) \ne 0$。证明：$f^{*} = x^m f(1/x)/f(0)$是本原的当且仅当$f$是本原的。把序列$u$按@eq:ffc-recurrence反向读取时，它满足哪个递推关系？证明：当$m \ge 3$时，$\mathbb{F}_2$上次数为$m$的本原多项式的个数为偶数。
:::

::: exercise exr:ffc-fourier-product {level=2}
设$U$和$V$分别是$u$和$v$在$F^n$中的变换。证明：以$u_i v_i$为字母的词，其变换的各个分量为$\frac{1}{n} \sum_{k=0}^{n-1} U_k V_{j-k}$。$V$的变换是什么？
:::

::: exercise exr:ffc-m-sequence {level=2}
设$f$是$\mathbb{F}_2$上次数为$m$的本原多项式，序列$u$满足@eq:ffc-recurrence且不全为零。证明：在一个长度为$2^m - 1$的周期内，数字1出现$2^{m-1}$次。
:::

::: exercise exr:ffc-repeated-roots {level=3}
设$q$为素数$p$的幂，$n = p^a n'$，其中$p$不整除$n'$。求$x^n - 1$在$\mathbb{F}_q$上的因式分解以及它的首一因式个数。将结果应用于$n = 14$和$q = 2$。
:::

::: exercise exr:ffc-dual-power-basis {level=3}
设$\alpha \in \mathbb{F}_{q^m}$在$\mathbb{F}_q$上的最小多项式是次数为$m$的$f$，且$f(x)/(x - \alpha) = b_0 + b_1 x + \dots + b_{m-1} x^{m-1}$。证明：$1, \alpha, \dots, \alpha^{m-1}$的迹对偶基由元素$b_i/f'(\alpha)$组成。对$\mathbb{F}_4$验证这一结论。
:::

::: exercise exr:ffc-idempotents {level=3}
设$n$为奇数。证明满足$v * v = v$的$v \in \mathbb{F}_2^n$中字的个数为$2^s$，其中$s$是2模$n$的循环陪集的个数。求出$n = 7$时的这些字。
:::

::: exercise exr:ffc-zech-large {level=4 source=lidl1997}
设$g$生成$q = 2^m$时的$\mathbb{F}_q^\times$，并设$i \ne 0$模$q - 1$。

1. 证明$Z(Z(i)) = i$、$Z(2i) = 2Z(i)$和$Z(-i) = Z(i) - i$。
2. 设$q = 32$和$g^5 = g^2 + 1$。证明$Z(1) = 18$，且这个值决定了整张表。求$Z(3)$。
3. 三条规则把余数$i \ne 0$归成若干类，每类只需一个值。用程序对$q = 64$、$256$和$2^{11}$分别统计这些类的个数。
:::

::: exercise exr:ffc-degree-eight {level=2 compute=true}
列出$\mathbb{F}_2$上次数为8的30个不可约多项式，并写出$x$对每个多项式的阶。哪些阶会出现？各出现几次？
:::

::: exercise exr:ffc-lean-pow-card {level=2 lean=true}
在 Lean 4 中使用 Mathlib，证明元素个数为$q$的有限域中的每个元素$a$都满足$a^q = a$。使用`FiniteField.pow_card`。然后从`FiniteField.pow_card_sub_one_eq_one`再证一次，并对$a = 0$的情形单独讨论。
:::
