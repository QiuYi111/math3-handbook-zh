---
title: 狄利克雷特征
---

是否有无穷多个质数的末位数字是$7$？狄利克雷需要一种方法，从所有质数的和中挑出某一剩余类中的质数。

设$q \ge 1$。模$q$的剩余类$a$中，满足$\gcd(a, q) = 1$的类在乘法下构成群$(\mathbb{Z}/q\mathbb{Z})^\times$。它有$\varphi(q)$个元素（@def:euler-phi）。当$q = 1$时，它是只有一个元素的群。

::: definition def:fagr-dirichlet-character (狄利克雷特征)
设$\chi$是$(\mathbb{Z}/q\mathbb{Z})^\times$的一个特征。在$\mathbb{Z}$上定义函数，仍记为$\chi$，
$$ \chi(n) = \begin{cases} \chi(n \bmod q) & \text{if } \gcd(n, q) = 1 , \\ 0 & \text{otherwise} \end{cases} $$ {#eq:fagr-dirichlet-character}
它是模$q$的**狄利克雷特征**。
:::

::: lean def:fagr-dirichlet-character
:::

一个狄利克雷特征的周期是 $q$，且对所有整数 $m, n$，有 $\chi(mn) = \chi(m)\chi(n)$：如果其中一个与 $q$ 有大于 $1$ 的公因数，那么 $mn$ 也有，且两边都等于 $0$。由 @eq:fagr-dual-size 知，模 $q$ 共有 $\varphi(q)$ 个狄利克雷特征。来自平凡特征的那个是 $\chi_0$。它在与 $\gcd(n, q) = 1$ 互素的 $n$ 上取值为 $1$，而在其他情况下取值为 $0$。

::: example ex:fagr-mod-five (模 5 的特征)
$2$模$5$的幂依次是$2^0 = 1$、$2^1 = 2$、$2^2 = 4$、$2^3 = 3$，然后又是$2^4 = 1$。因此$m \mapsto 2^m$是从$\mathbb{Z}/4\mathbb{Z}$到$(\mathbb{Z}/5\mathbb{Z})^\times$的同构。由@prop:fagr-cyclic-characters，特征由$\chi_k(2^m) = i^{km}$给出，其中$k = 0, 1, 2, 3$：

| $n \bmod 5$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| $\chi_0(n)$ | $0$ | $1$ | $1$ | $1$ | $1$ |
| $\chi_1(n)$ | $0$ | $1$ | $i$ | $-i$ | $-1$ |
| $\chi_2(n)$ | $0$ | $1$ | $-1$ | $-1$ | $1$ |
| $\chi_3(n)$ | $0$ | $1$ | $-i$ | $i$ | $-1$ |

特征$\chi_2$在平方数$1$和$4$处取值为$1$，在$2$和$3$处取值为$-1$。@fig:fagr-dirichlet显示了两个周期。
:::

::: figure fig:fagr-dirichlet {fig=n8-fagr-dirichlet width=0.9}
模$5$的四个狄利克雷特征在$n = 0, \dots, 9$处的取值，由$(\mathbb{Z}/5\mathbb{Z})^\times$的生成元$2$构造，它的幂遍历所有单位。相等的值颜色相同，在$5$的倍数处取值为$0$。每五列重复一次。
:::

::: proposition prop:fagr-progression (用特征的线性组合表示剩余类)
设 $\gcd(a, q) = 1$。对每一个整数 $n$
$$ \frac{1}{\varphi(q)} \sum_{\chi} \overline{\chi(a)} \, \chi(n) = \begin{cases} 1 & \text{if } n \equiv a \pmod q , \\ 0 & \text{otherwise,} \end{cases} $$ {#eq:fagr-progression}
其中$\chi$遍历模$q$的$\varphi(q)$个狄利克雷特征。
:::

::: proof
如果$\gcd(n, q) = 1$，对$a$和$n$的类，它就是在群$G = (\mathbb{Z}/q\mathbb{Z})^\times$上的@eq:fagr-dual-orthogonality。如果$\gcd(n, q) > 1$，那么所有$\chi(n) = 0$，而$n \equiv a$不可能，因为$\gcd(a, q) = 1$。
:::

::: lean prop:fagr-progression
:::

对于$q = 5$和$a = 2$，值$\overline{\chi_k(2)}$分别是$1, -i, -1, i$。在$n = 2$处，和为$\frac14(1 + 1 + 1 + 1) = 1$；在$n = 3$处，和为$\frac14(1 - 1 + 1 - 1) = 0$。

## 等差数列中的质数

狄利克雷定理说，对于$\gcd(a, q) = 1$，有无穷多个质数$p \equiv a \pmod q$[@dirichlet1837]。我们说明特征如何进入，而不去证明那个困难步骤。对实数$s > 1$，质数上的级数$\sum_p p^{-s}$收敛。把$n = p$处的@eq:fagr-progression乘以$p^{-s}$，再对所有质数求和。所有级数都绝对收敛，所以
$$ \sum_{p \equiv a \, (q)} \frac{1}{p^s} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_p \frac{\chi(p)}{p^s} . $$ {#eq:fagr-prime-sum}
含$\chi_0$的项是$\frac{1}{\varphi(q)} \sum_{p \nmid q} p^{-s}$。当$s \to 1$时它趋于无穷，因为由欧拉的一个定理，$\sum_p \frac1p$发散。如果其余各项保持有界，左边也趋于无穷，这样它不可能只有有限项。

对于$\chi \ne \chi_0$，狄利克雷把内层和与下面这个量的对数作了比较：
$$ L(s, \chi) = \sum_{n=1}^\infty \frac{\chi(n)}{n^s} . $$ {#eq:fagr-l-series}
由正交性，$\chi$在一个周期内的值之和为$0$。因此$\chi(n)$的部分和有界，由分部求和，该级数对所有$s > 0$收敛到连续函数。@eq:fagr-prime-sum中质数上的和与$L(s, \chi)$的对数相差一个有界量。因此只要满足下面的条件，它在$s \to 1$时保持有界：
$$ L(1, \chi) \ne 0 \quad \text{for every } \chi \ne \chi_0 . $$ {#eq:fagr-nonvanishing}
这是困难的一步。模$5$的特征$\chi_2$的值为$1 - \frac12 - \frac13 + \frac14 + \cdots = 0.4304\ldots$。初等数论卷T1不用特征证明了定理中$a = 1$的情形，解析数论卷T3则是证明@eq:fagr-nonvanishing的地方。

不超过$1000$的$168$个质数中，有$5$本身，以及模$5$的$1, 2, 3, 4$类中的质数$40$、$47$、$42$、$38$。到$10^6$为止，这四个数是$19617$、$19622$、$19665$和$19593$，因此各类的分配几乎相等。对于末位数字$7$，取$q = 10$和$a = 7$。

::: check chk:fagr-dirichlet
1. 模$12$有多少个狄利克雷特征？
2. 对哪个$n$，有$\chi_1(n) = -1$？其中$\chi_1$是表中模$5$的特征。
3. 当$\gcd(a, q) > 1$且$n = a$时，@eq:fagr-progression为什么失效？
:::
