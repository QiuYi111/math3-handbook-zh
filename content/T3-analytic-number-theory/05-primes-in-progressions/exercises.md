---
title: 练习
---

::: exercise exr:anpr-six-k-five {level=1}
用欧几里得的论证证明形如$p \equiv 5 \pmod 6$的素数有无穷多个。你的证明从列表$5, 11$会得到哪个新素数？
:::

::: exercise exr:anpr-three-square {level=1}
对哪些素数$p$，3是模$p$的平方？求这些素数占所有素数的比例的极限。将其与模12的各剩余类在$10^6$以内的计数作比较。
:::

::: exercise exr:anpr-last-digits {level=1}
1. 设$m$是$k$位、以1、3、7或9结尾的数。证明末$k$位为$m$各位数字的素数有无穷多个。对$m = 1111$，求最小的一个。
2. 有多大比例的素数以$m$的数字结尾？
:::

::: exercise exr:anpr-detector-eight {level=1}
用模8的四个特征，写出一个函数：当$n \equiv 1 \pmod 8$时取1，当$n$为其他值时取0。对类3做同样的事。然后用函数$\log L(s, \chi)$写出$\sum_{p \equiv 1 \, (8)} p^{-s}$。
:::

::: exercise exr:anpr-cyclotomic {level=2}
设$q \ge 2$，并设$\Phi_q$为T1的圆多项式（@def:cheb-cyclotomic）。不要用特征。

1. 设$p \nmid q$是整除$\Phi_q(m)$的素数，其中$m$为整数。证明$m$模$p$的阶为$q$，并推出$p \equiv 1 \pmod q$。
2. 推导出有无穷多个素数是$\equiv 1 \pmod q$。
:::

::: exercise exr:anpr-s-version {level=2}
设 $\gcd(a, q) = 1$、$x \ge e$ 和 $s = 1 + \frac{1}{\log x}$。

1. 证明$\sum_{p \equiv a \, (q)} \frac{\log p}{p^s} = \frac{\log x}{\varphi(q)} + O_q(1)$，其中求和取遍该类的所有素数。
2. 推出该类中$\frac{\log p}{p}$对$p \le x$求和的上界。它比@thm:anpr-dirichlet差多少倍？
:::

::: exercise exr:anpr-grouping {level=2}
不用理论，证明模3的非主特征$\chi \ne \chi_0$以及$\chi_5$都满足$L(1, \chi) > 0$。把级数的项分组。
:::

::: exercise exr:anpr-landau-quotient {level=2}
设$\chi \ne \chi_0$为非主实特征。用函数$F(s) = \frac{\zeta(s) L(s, \chi)}{\zeta(2s)}$和兰道引理证明$L(1, \chi) \ne 0$。不得使用@lem:anpr-positive。提示：$F$在$s = \frac12$处会怎样？
:::

::: exercise exr:anpr-neighbours {level=2}
设$k \ge 1$。证明存在无穷多个素数$p$，使$p - 1$和$p + 1$各有超过$k$个不同的素因子。对$k = 2$，求出一个这样的素数。
:::

::: exercise exr:anpr-chi-sum {level=2}
设$\chi \ne \chi_0$为模$q$的特征。

1. 证明$\sum_p \frac{\chi(p)}{p}$收敛，且$p > x$部分等于$O_q\big( \frac{1}{\log x} \big)$。
2. 推出当$x \to \infty$时，$\prod_{p \le x} \big( 1 - \frac{\chi(p)}{p} \big)^{-1} \to L(1, \chi)$。
:::

::: exercise exr:anpr-gaps {level=2}
设$\gcd(a, q) = 1$，设$p_1 < p_2 < \cdots$是模$q$的类$a$中的素数。

1. 证明间隙$p_{n + 1} - p_n$无界。
2. 证明对每个$c < \varphi(q)$，都有无穷多个$n$满足$\frac{p_{n + 1} - p_n}{\log p_n} > c$。
:::

::: exercise exr:anpr-local-root {level=3}
1. 证明$f(X) = (X^2 + 1)(X^2 - 2)(X^2 + 2)$在模每个素数下都有根，但没有有理根，也没有模8的根。
2. 证明$g(X) = (X^2 - 13)(X^2 - 17)(X^2 - 221)$模每个整数$m \ge 1$都有根，但没有有理根。
3. 证明：多项式$X^2 - n$，以及两个这样的多项式的乘积，都不会在模每个素数下都有根；除非它有整数根。
:::

::: exercise exr:anpr-error-constant {level=3}
@thm:anpr-dirichlet的误差如何依赖于$q$？设$q \ge 3$和$T_\chi(x) = \sum_{d \le x} \frac{\chi(d) \Lambda(d)}{d}$。这里所有常数都是绝对常数。

1. 证明对$\chi \ne \chi_0$，$L(1, \chi)\, T_\chi(x) = O(\log^2 q)$。对内层关于$m > \sqrt q \log q$的求和用@thm:anch-polya-vinogradov，其余用平凡界。
2. 对实$\chi$，推出$T_\chi(x) = O(\sqrt q \, \log^3 q)$。
3. 证明对复$\chi$，$|L(1, \chi)| \ge \frac{c}{\log^7 q}$。用$t = 0$情况下的@eq:anpr-three-four-one，以及@prop:anch-near-one。
4. 证明@eq:anpr-dirichlet的误差为$O(\log^9 q)$。为什么因子$\sqrt q$消失了？
:::

::: exercise exr:anpr-first-digits {level=3}
设$D$为首位数字是$d$的素数集合，设$D(x)$为$D$中满足$p \le x$的素数个数。

1. 对$d = 1$，证明$\frac{D(x)}{\pi(x)}$沿$x = 2 \cdot 10^k$趋于$\frac59$，沿$x = 10^k$趋于$\frac19$。
2. 证明 $\frac{1}{\log\log x} \sum_{p \le x,\, p \in D} \frac1p \to \log_{10} \big( 1 + \frac1d \big)$。
:::

::: exercise exr:anpr-mobius-classes {level=3}
设$M(x; q, a)$为$\mu(n)$在满足$n \equiv a \pmod q$的$n \le x$上的和。证明：对$x \to \infty$，对每个$q \ge 1$和整数$a$，$M(x; q, a) = o(x)$。要从$\gcd(a, q) = 1$和数$1 + \mu(n) \ge 0$开始。
:::

::: exercise exr:anpr-dirichlet-memoir {level=4 source=dirichlet1837}
阅读1837年的论文。其英文译本在arXiv上，编号为0808.1408。

1. Dirichlet先取素数模。当$p = 4k + 3$或者$p = 4k + 1$时，他如何证明实特征模$p$满足$L(1, \chi) \ne 0$？用我们的记号写出两个证明。
2. 他如何处理复特征？
3. 对于非素数模的实特征，他说了什么？
:::

::: exercise exr:anpr-races {level=2 compute=true}
把@alg:anpr-race写成一个程序。对$q = 3, 4, 5, 8$，运行所有与$q$互素的类的竞赛，直到$10^8$。

1. 对每个$q$，求变号次数，以及各类领先的素数个数。
2. 在模4下，求出$10^6$之后类1领先的区间。
3. 模8的类1是否曾领先？
:::

::: exercise exr:anpr-lean {level=2 lean=true}
Mathlib 中有狄利克雷定理，形式为 `Nat.infinite_setOfPred_prime_and_eq_mod`。在 Lean 中证明：

1. 对$\gcd(a, q) = 1$和每个$n$，存在素数$p > n$满足$p \equiv a \pmod q$；
2. 对每个$n$，存在素数$p > n$，它是两个平方数之和。
:::

## 谈谈它

- 向朋友解释为什么复特征是容易的情形。
- 报纸写道：“质数更喜欢末位数字3和7。”这句话中哪些是对的，哪些是错的？
- 项目：选一个1有许多平方根的模数$q$，例如24。运行所有类的竞赛，并把缩放后的差与@prop:anpr-squares比较。
