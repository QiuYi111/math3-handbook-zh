---
title: 链接：初等数论中的赋值
---

T1《初等数论》研究整数中素数的指数。学过 T1 的读者可以用本章的语言阅读其中部分内容。后面的章节不依赖本节。

## 指数、提升与两个平方和 {#sec:dede-link-t1-dictionary link=T1}

数 $v_p(n)$ 是 @def:cheb-valuation 在离散赋值环 $\mathbb{Z}_{(p)}$ 的赋值下的值，也就是 $n$ 的值。T1 对非零整数定义了这个值，而 $v_p(a/b) = v_p(a) - v_p(b)$ 把它推广到 $\mathbb{Q}^\times$。当 $\mathbb{Z}$ 时，公式 $n = \pm\prod_p p^{v_p(n)}$ 就是 @thm:dede-factorization。命题 “$m \mid n$ 当且仅当对所有的 $p$，都有 $v_p(m) \le v_p(n)$” 正是 @eq:dede-exponents 之后的比较。

多项式模 $p$ 的根，可能以多种方式提升为模 $p^2$ 的根，也可能无法提升。对于单根，@thm:zn-hensel 能以唯一的方式把它提升到 $p$ 的每一个幂次。这些提升的极限位于 $p$-进整数环 $\mathbb{Z}_p$ 中，它又是一个离散赋值环，其素元为 $p$。这一提升理论在 T1 中讨论。

由@thm:sqs-two-squares可知，一个整数$n \ge 1$是两个平方数之和，当且仅当每个素数$q \equiv 3 \pmod 4$在它的分解中指数为偶数。环$\mathbb{Z}[i]$是主理想整环，因此整数$n = a^2 + b^2$可表为两个平方数之和，当且仅当$\mathbb{Z}[i]$有一个范数为$n$的理想。由@prop:intx-gaussian-fibres知，环$\mathbb{Z}[i]$中的素元范数为$2$，或$p$对于$p \equiv 1 \pmod 4$，或$q^2$对于$q \equiv 3 \pmod 4$。由@thm:dede-factorization和@lem:dede-norm可知，理想的范数是这些数的乘积。在这样的乘积中，每个$q$的指数为偶数，而其他所有素数的指数均出现。这就是定理T1。

对于 $\mathbb{Z}[\sqrt{-5}]$，同样的论证统计的是理想的范数，而不是形如 $a^2 + 5b^2$ 的数。理想 $P$ 的范数为 $2$，但 $2$ 不是这种形式。类群正是障碍所在。
