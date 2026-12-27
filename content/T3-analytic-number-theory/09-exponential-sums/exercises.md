---
title: 练习
---

::: exercise exr:anex-root-of-unity {level=1}
设$q \ge 2$。求$|\sum_{n \le N} e(\frac nq)|$关于$N$的函数。当$N$取哪些值时它为 0？当$q$为偶数时，它的最大值是多少？
:::

::: exercise exr:anex-distance-period {level=1}
设$\gcd(a, q) = 1$。证明当$q$为偶数时$\sum_{n = 1}^q \lVert \frac{an}{q} \rVert$等于$\frac q4$，当$q$为奇数时等于$\frac{q^2 - 1}{4q}$。
:::

::: exercise exr:anex-real {level=1}
证明$S(a, b; q)$是实数，并且$S(a, b; q) = S(b, a; q)$。
:::

::: exercise exr:anex-near-half {level=1}
设$f'$在$[a, b]$上单调，且$|f'(x) - \frac12| \le \frac14$。证明$|\sum_{n = a}^b e(f(n))| \le 1 + \sqrt2$。当$f' = \frac12$时，它的可能取值是多少？
:::

::: exercise exr:anex-weyl-two {level=2}
设 $f(x) = \alpha x^2 + \beta x$，且设 $\alpha$ 和 $\frac aq$ 如 @thm:anex-weyl 所述。证明 $|\sum_{n \le N} e(f(n))|^2 \le 12 (\frac{N^2}{q} + N + q) \log 8q$。
:::

::: exercise exr:anex-squares-rate {level=2}
设 $S_k = \sum_{n \le N} e(kn^2\alpha)$，且设 $\alpha$ 和 $\frac aq$ 如 @thm:anex-weyl 所述。

1. 证明对整数$H, N \ge 1$，有$\sum_{k \le H} |S_k|^2 = O_\varepsilon((HNq)^\varepsilon (\frac{HN^2}{q} + HN + q))$。
2. 设$\alpha = \sqrt2$和$0 \le c < d \le 1$。证明在$n \le N$的$(d - c) N + O_\varepsilon(N^{1/2 + \varepsilon})$个数中，有$c \le \{n^2 \sqrt2\} < d$个满足条件。
:::

::: exercise exr:anex-heilbronn {level=2}
证明：对任意实数$\alpha$、$N \ge 1$和$\varepsilon > 0$，存在$n \le N$使$\lVert n^2\alpha \rVert = O_\varepsilon(N^{-1/2 + \varepsilon})$成立。使用@exr:anex-squares-rate以及$\max(0, 1 - K \lVert x \rVert)$的傅里叶级数。
:::

::: exercise exr:anex-difference-theorem {level=2}
对每个整数$h \ge 1$，设序列$x_{n + h} - x_n$模 1 均匀分布。证明$x_n$模 1 均匀分布。
:::

::: exercise exr:anex-zeta-block {level=2}
证明当$t \ge 1$时$|\sum_{N < n \le 2N} n^{it}| \le 2.4 \sqrt t + 30.1 \frac{N}{\sqrt t}$成立。在哪些$N$下，这（相差常数倍）优于平凡界，又在哪些$N$下@thm:anex-kusmin-landau更好？
:::

::: exercise exr:anex-mobius-sum {level=2}
设$N$、$\alpha$和$\frac aq$如@thm:anex-vinogradov所述。用@lem:anex-vaughan-mobius和$U = V = \lfloor N^{1/3} \rfloor$证明
$$ \sum_{n \le N} \mu(n) e(n\alpha) = O\Big( \Big( \frac{N}{\sqrt q} + N^{5/6} + \sqrt{Nq} \Big) \log^3 N \Big) . $$
:::

::: exercise exr:anex-last-digit {level=2}
设$\alpha$为无理数。证明对末位数字为 3 的素数$p$，数$p\alpha$模 1 均匀分布。
:::

::: exercise exr:anex-small-inverses {level=2}
设$p$为素数且$1 \le M, N < p$。证明满足$mn \equiv 1 \pmod p$的$\frac{MN}{p} + O(p^{3/4} \log^2 p)$把$(m, n)$（$m \le M$）与$n \le N$配对。
:::

::: exercise exr:anex-zeta-one {level=3}
证明当$t \ge 3$时，$\zeta(1 + it) = O\big( \frac{\log t}{\log\log t} \big)$成立。
:::

::: exercise exr:anex-piltz {level=3}
设$\tau_3(n)$为满足$abc = n$的$(a, b, c)$的个数。证明：对$x \ge 2$，存在次数为2的多项式$P$，使$\sum_{n \le x} \tau_3(n) = x P(\log x) + O(x^{3/5} \log x)$成立。写出$\tau_3 = \tau * \mathbf 1$，并使用@thm:anex-divisor。
:::

::: exercise exr:anex-kloosterman-powers {level=3}
1. 设 $\gcd(q, r) = 1$、$r \bar r \equiv 1 \pmod q$ 和 $q \bar q \equiv 1 \pmod r$。证明 $S(a, b; qr) = S(a \bar r, b \bar r; q) \, S(a \bar q, b \bar q; r)$。
2. 设$p$为奇素数，$p \nmid ab$和$q = p^{2m}$满足$m \ge 1$。证明$|S(a, b; q)| \le 2 \sqrt q$。
:::

::: exercise exr:anex-exponent-pairs {level=4 source=vandercorput1922}
若$f'$的大小为$D \ge 1$且$f$与某个幂相似，总有$\sum_{N < n \le 2N} e(f(n)) = O(D^\kappa N^\lambda)$，则称$(\kappa, \lambda)$为「指数对」。

1. 阅读范德科普1922年的论文。他在除数问题中证明了哪个指数？
2. 这两个过程分别把$(\kappa, \lambda)$变为$\big( \frac{\kappa}{2\kappa + 2}, \frac{\kappa + \lambda + 1}{2\kappa + 2} \big)$和$(\lambda - \frac12, \kappa + \frac12)$。用@eq:anex-difference-step解释第一个公式。
3. 从$(0, 1)$开始。你能求出$\zeta(\frac12 + it)$的哪些指数？
:::

::: exercise exr:anex-discrepancy {level=2 compute=true}
对于$\alpha = \frac{\sqrt5 - 1}{2}$、$\sqrt2$和$\sqrt3$，求$d - c$与满足$c \le \{p\alpha\} < d$的素数$p \le 10^6$所占比例之间的最大差值。并与素数个数的$-\frac12$次幂作比较。
:::

::: exercise exr:anex-lean {level=2 lean=true}
在Lean中为整数$0 \le n < N$证明@lem:anex-geometric。
:::

## 谈谈它

- 用一张图向朋友解释：为什么步长为$e(n\alpha)$的行走始终留在圆盘内。
- “素数看不到黄金比例。”这是哪条定理说的？
- 项目：把$e(n^2\alpha)$的部分和做成动画，取$\alpha$在$\frac13$附近。你看到了什么？
