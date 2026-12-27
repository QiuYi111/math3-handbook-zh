---
title: 练习
---

::: exercise exr:dbak-three-fifths {level=1}
由$\mathbb{Q}$的素点以及最小多项式求$h(\frac35)$。
:::

::: exercise exr:dbak-root-two {level=1}
求$h(\sqrt2)$有两种方法。
:::

::: exercise exr:dbak-height-zero {level=1}
证明：$h(\alpha) = 0$当且仅当$\alpha$是$0$或单位根。
:::

::: exercise exr:dbak-mahler-quadratic {level=1}
求$x^2 - 4x + 1$的马尔勒测度及其各根的高度。
:::

::: exercise exr:dbak-height-inverse {level=2 lean=true}
利用该多项式证明：当$\alpha \neq 0$时，$h(1/\alpha) = h(\alpha)$。
:::

::: exercise exr:dbak-largest-coefficient {level=2}
设$P \in \mathbb{C}[x]$的次数为$d$。设$H(P)$为其系数的绝对值的最大值，$L(P)$为其绝对值之和。

1. 证明 $H(P) \leq \binom{d}{\lfloor d/2\rfloor}M(P)$，且对每个 $d$，等号皆可能成立。
2. 证明：当$\lvert a\rvert = 1$时，$\log\lvert z - a\rvert$在单位圆上的平均值为$0$。由此推出$M(P) \leq L(P)$。
:::

::: exercise exr:dbak-height-sum {level=2}
证明$h(\alpha_1 + \dots + \alpha_k) \leq h(\alpha_1) + \dots + h(\alpha_k) + \log k$。$\log k$能用更小的数代替吗？
:::

::: exercise exr:dbak-degree-one {level=2}
有多少个次数为$1$且高度不超过$\log10$的代数数？
:::

::: exercise exr:dbak-trivial {level=2}
设$a, b \geq 1$为整数。证明$\lvert a\log2 - b\log3\rvert > \frac12 3^{-b}$。
:::

::: exercise exr:dbak-integral {level=2}
证明$\int_0^1\frac{dx}{1 + x^3}$是超越数。
:::

::: exercise exr:dbak-pi-log-two {level=2}
证明$\pi + \log2$是超越数。
:::

::: exercise exr:dbak-reduction-fails {level=2}
设$\nu = a + b\tau$，其中$a, b$和$\lvert b\rvert \leq M$是整数。证明：对每个$q$，当@lem:dbak-reduction时都有$\varepsilon \leq 0$。如果$-M \leq b \leq 0$，为什么这并不令人意外？
:::

::: exercise exr:dbak-powers-diverge {level=2}
由@thm:dbak-quantitative（已陈述）可推得$\lvert2^a - 3^b\rvert \to \infty$对$\max(a, b) \to \infty$成立。
:::

::: exercise exr:dbak-constant-shape {level=2}
固定@thm:dbak-matveev（已陈述）中的$K$和$\alpha_1, \dots, \alpha_{n-1}$，只让$\alpha_n$和$b_i$变化。证明$\log\lvert\Gamma\rvert > -C\max(1, h(\alpha_n))(1 + \log B)$，其中数$C$不依赖于$\alpha_n$和$b_i$。因子$\alpha^k$可以看作$\alpha_n = \alpha^k$、$b_n = 1$，或者看作$\alpha_n = \alpha$、$b_n = k$。当$k$很大时，哪一种更好？
:::

::: exercise exr:dbak-nonreciprocal {level=3}
设$P \in \mathbb{Z}[x]$的次数为$d \geq 1$，且满足$P(0) \neq 0$以及$P^* \neq \pm P$（其中$P^*(x) = x^dP(1/x)$）。证明$M(P) \geq \frac{\sqrt5}2$。提示：当$P(0) = \pm1$且首项系数为$1$时，把$P(0)P/P^*$写成幂级数，并写成两个在单位圆上绝对值不超过$1$的函数的商。
:::

::: exercise exr:dbak-alternating {level=3}
找出所有至少两位的斐波那契数，其各位数字的形式为$abab\dots$，且满足$a \neq b$。
:::

::: exercise exr:dbak-two-logs {level=4}
设$\alpha_1, \alpha_2 > 0$是乘法独立的实代数数。用本章的方法证明，存在可计算数$C > 0$，使得
$$ \lvert b_1\log\alpha_1 - b_2\log\alpha_2\rvert > e^{-C(\log B)^9} $$
对所有不同时为$0$且满足$\lvert b_i\rvert \leq B$的整数$b_1, b_2$，其中$B \geq 3$。
:::

::: exercise exr:dbak-near-powers {level=3 compute=true}
使用@thm:dbak-two-logs（已陈述）以及$\frac{\log3}{\log2}$的连分数，求出所有满足$0 < \lvert2^a - 3^b\rvert < 100$的整数$a, b \geq 0$。
:::
