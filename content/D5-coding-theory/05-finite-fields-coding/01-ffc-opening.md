---
title: 可相乘的字节
---

基于字节字母表的线性码需要一个含256个元素的域。模256的余数不可行，因为在那里$2 \cdot 128 = 0$。A5用$\mathbb{F}_2$上次数小于8的多项式构造了$\mathbb{F}_{256}$，乘积对8次不可约多项式取模。加法是异或，而@alg:ffld-arith通过八次移位求乘积。

::: example ex:ffc-bytes (乘积取决于多项式)
取十六进制的字节$\texttt{57}$和$\texttt{83}$。用密码算法AES的多项式$x^8 + x^4 + x^3 + x + 1$，它们的乘积是$\texttt{C1}$。二维码使用$x^8 + x^4 + x^3 + x^2 + 1$，在那里相同字节的乘积是$\texttt{31}$。这两个域同构，但双方必须使用相同的多项式。
:::

## 本章用到的A5结论

本章中$q$是素数幂，且$m \ge 1$。由@thm:ffld-existence和@thm:ffld-uniqueness可知，在同构意义下只有一个域$\mathbb{F}_{q^m}$。由@thm:ffld-subfields可知，它有一个含$q$个元素的子域，即$a$中满足$a^q = a$的元素全体。这就是$\mathbb{F}_q$。我们再用三个事实。

1. 在$\mathbb{F}_{q^m}[x]$中，多项式$x^{q^m} - x$是所有$a \in \mathbb{F}_{q^m}$（@prop:ffld-roots-xq）的因子$x - a$的乘积。
2. 群$\mathbb{F}_{q^m}^\times$是$q^m - 1$阶循环群。生成元$g$的幂$g^k$是生成元，当且仅当$\gcd(k, q^m - 1) = 1$。元素$a \ne 0$是生成元，当且仅当对整除$q^m - 1$的每个素数$\ell$，都有$a^{(q^m - 1)/\ell} \ne 1$（@prop:ffld-generators）。
3. 映射$a \mapsto a^q$是$\mathbb{F}_{q^m}$的自同构，是弗罗贝尼乌斯自同构的幂。它恰好固定$\mathbb{F}_q$的元素。$a, a^q, a^{q^2}, \dots$是$a$在$\mathbb{F}_q$上的共轭元。

A5对素数$q$由共轭元求出了$a$的最小多项式（@prop:ffld-conjugates）。每个$q$都需要这一点。设$d \ge 1$是满足$a^{q^d} = a$的最小正整数。那么$a$在$\mathbb{F}_q$上的最小多项式是
$$ (x - a)(x - a^q) \cdots (x - a^{q^{d-1}}) , \qquad \text{and } d \text{ divides } m . $$ {#eq:ffc-minpoly}

证明相同。$d$个因子互不相同，映射$a \mapsto a^q$置换它们。因此乘积的系数属于$\mathbb{F}_q$。若$\mathbb{F}_q$上的多项式有根$a$，则它有根$a^q$，所以它能被该乘积整除。由于$a^{q^m} = a$，最小周期$d$整除$m$。

::: check chk:ffc-opening
1. $\mathbb{F}_{16}$中哪些元素在$\mathbb{F}_2$上有两个不同的共轭，哪些元素在$\mathbb{F}_4$上有两个不同的共轭？
2. 为什么字节$\texttt{02}$在模$\mathbb{F}_{256}$下有逆元，而在模256下没有逆元？
3. 群$\mathbb{F}_{256}^\times$有多少个生成元？
:::
