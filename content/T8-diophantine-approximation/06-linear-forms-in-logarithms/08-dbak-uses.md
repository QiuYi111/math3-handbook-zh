---
title: 这些界给出了什么
---

还有哪些问题变成了有限计算？本节的每个例子中，一个解都会使一个对数线性形式变得很小，而下界限制了它的大小。这些大结果只作陈述，并给出各自用到的线性形式。

## 多项式值的素因数

数 $n = 1, 2, 3, 8$ 具有这样的性质：$n(n + 1)$ 的素因数只有 $2$ 和 $3$。还有别的吗？

::: proposition prop:dbak-smooth (素因数很小的相邻数) {lean="none: rests on the stated quantitative theorem"}
假设@thm:dbak-quantitative。设$p_1, \dots, p_s$为素数。使$n(n + 1)$的所有素因数都在其中的正整数$n \geq 1$只有有限多个，并且它们有一个可以计算出来的上界。
:::

::: proof
设 $n \geq 2$。我们有 $\frac{n+1}n = p_1^{b_1}\cdots p_s^{b_s}$，其中 $b_i$ 为整数。由于 $p_i^{\lvert b_i\rvert} \leq n + 1$，得到 $\lvert b_i\rvert \leq B$，其中 $B = 2\log(n + 1)$，且 $B \geq 2$。令 $\Lambda = b_1\log p_1 + \dots + b_s\log p_s = \log(1 + \frac1n)$。则 $0 < \Lambda < \frac1n$。由@eq:dbak-quantitative，$\frac1n > B^{-C}$，所以 $\log n < C\log(2\log(n + 1))$。对所有大于某个仅依赖于 $C$ 的界的 $n$，这都不成立。
:::

这是一个普遍事实的特例。

::: theorem thm:dbak-largest-prime (Shorey 与 Tijdeman 的定理（已陈述）) {lean="none: not in the pinned Mathlib"}
设 $f \in \mathbb{Z}[x]$ 至少有两个不同的复根。存在可计算的数 $c > 0$ 和 $n_0$，它们只依赖于 $f$，使得对每个整数 $n \geq n_0$，$f(n)$ 的最大素因数至少为 $c\log\log n$。
:::

这来自 [@shoreytijdeman1976]。像 $x^2$ 这样的多项式必须排除，因为它在 $2$ 的幂次处的值仍是 $2$ 的幂次。

## 次数以下的一个指数

刘维尔定理（@thm:aclo-liouville）给出：对于次数为$d \geq 2$的代数数$\alpha$，有$\lvert\alpha - \frac pq\rvert > cq^{-d}$，并且$c$可以计算出来。指数能不能更小，同时常数仍然可以计算？对数线性形式理论对$d \geq 3$给出了这一点：存在可计算的数$c > 0$和$\kappa < d$，它们依赖于$\alpha$，使得对所有分数都有$\lvert\alpha - \frac pq\rvert > cq^{-\kappa}$。其思路经过方程$F(x, y) = m$，其中$F$是次数为$d$的形式。比较它的两个一次因子，其商是一个固定数乘以单位幂的乘积。这个乘积的对数是线性形式。第10章的第10.2节给出了这一过程。第9章的定理有最好的指数，但没有常数。

## 类数为一

::: remark rem:dbak-class-number-one (九个域)
恰好有九个类数为一的虚二次域（@thm:qfld-class-number-one，已陈述）。1948年，格尔丰德和林尼克发现，如果三个对数的线性形式有可计算的下界，就只剩下有限多个域，所以贝克1966年的论文给出了一个解答。斯塔克1967年的证明[@stark1967]用了另一种方法，而最早的证明是海格纳的[@heegner1952]。1971年，贝克只用了两个对数[@masser2021]。如果$\mathbb{Q}(\sqrt{-D})$的类数为一且$D$很大，那么一个解析公式给出
$$ \Bigl\lvert h_D\log\frac{5 + \sqrt{21}}2 - \frac{32}{21}\pi\sqrt D\Bigr\rvert < e^{-\pi\sqrt D/100} , $$ {#eq:dbak-class-number}
其中整数$h_D$是$\mathbb{Q}(\sqrt{-21D})$的类数。因为$\pi = -i\log(-1)$，左边是以$\frac{5+\sqrt{21}}2$和$-1$的对数为变量、系数为代数数的线性形式。根据格尔丰德–施奈德定理，它不等于$0$。当$D$很大时，形如@eq:dbak-first-bound的界远大于右边。所以$D$有界。
:::

## 卡塔兰方程

1844年，卡塔兰断言$8$和$9$是唯一的连续幂[@catalan1844]。

::: theorem thm:dbak-tijdeman (蒂德曼定理（已陈述）) {lean="none: not in the pinned Mathlib"}
存在一个可计算数$C$，使得所有满足$x^p - y^q = 1$的整数$x, y, p, q \geq 2$都小于$C$。
:::

这来自[@tijdeman1976]。这里用的是哪种线性形式？只需考虑素数$p \neq q$，主要情形是两者都是奇数。由卡塞尔定理，$p$整除$y$，$q$整除$x$。数$x - 1$和$\frac{x^p-1}{x-1}$的乘积是$y^q$，最大公约数是$p$，而且$p^2$不整除第二个数。所以$x - 1 = p^{q-1}r^q$，其中$r$是整数；同理$y + 1 = q^{p-1}s^p$。现在$x^p$和$y^q$几乎相等，所以$(x - 1)^p$和$(y + 1)^q$彼此接近。因此
$$ \Lambda = p(q - 1)\log p - q(p - 1)\log q + pq\log\frac rs $$ {#eq:dbak-catalan}
很小。它包含三个对数，系数至多为$pq$，而且只有最后一个高度不小。这类形式的下界给出了$p$和$q$的界；当$p$和$q$固定时，贝克的另一个定理给出了$x$和$y$的界。米哈伊莱斯库2004年用分圆域完全证明了卡塔兰的断言[@mihailescu2004]。

::: check chk:dbak-uses
1. 求所有$n \leq 100$，使得$n(n + 1)$的质因数只有$2$和$3$。
2. 为什么@thm:dbak-largest-prime需要两个不同的根？
3. 对于$3^2 - 2^3 = 1$，素数是$p = 2$和$q = 3$。卡塞尔的两个整除条件中，哪些在这里成立？
:::
