---
title: 欧拉乘积
---

只保留除 2 和 3 以外不含其他质因子的整数。$1 + 2^{-s} + 4^{-s} + \cdots$与$1 + 3^{-s} + 9^{-s} + \cdots$的乘积中，每个数$2^i 3^j$恰好出现一次。若包含所有素数，每个整数都恰好出现一次，因为质因数分解是唯一的。这就是$\zeta(s)$的欧拉乘积（@thm:gz-euler-product）。当系数是乘性的时，同样成立（@def:arf-multiplicative）。

::: theorem thm:ands-euler-product (乘性函数的欧拉乘积)
设$f$为一个乘性函数，且$F(s) = \sum f(n) n^{-s}$在$s$处绝对收敛。则
$$ F(s) = \prod_p \Big( 1 + \frac{f(p)}{p^s} + \frac{f(p^2)}{p^{2s}} + \cdots \Big) , $$ {#eq:ands-euler-product}
其中对素数的乘积绝对收敛。如果$f$是完全乘性的，则
$$ F(s) = \prod_p \frac{1}{1 - f(p) p^{-s}} , $$ {#eq:ands-euler-complete}
和 $F(s) \ne 0$。
:::

::: proof
设 $u_p = \sum_{k \ge 1} f(p^k) p^{-ks}$。素数幂是不同的整数，因此 $\sum_p \lvert u_p \rvert \le \sum_n \lvert f(n) \rvert n^{-\sigma} < \infty$。由 @thm:ent-product-convergence可知，因子的乘积 $1 + u_p$收敛，且仅当其中一个因子为 0 时结果为 0。

设 $N \ge 2$，并将因子与 $p \le N$ 相乘。这是绝对收敛级数的有限乘积，因此我们可以任意乘开并重新排列项。选择 $p \le N$ 的指数 $k_p \ge 0$，得到数值 $f(p^{k_p}) p^{-k_p s}$ 的乘积，其值为 $f(n) n^{-s}$（当 $n = \prod_{p \le N} p^{k_p}$ 时）。由 @thm:fundamental-theorem-arithmetic 知，每个整数 $n$，其所有质因数均不超过 $N$，恰好出现一次。所有 $n \le N$ 均包含其中。因此该有限乘积与 $F(s)$ 的差至多为 $\sum_{n > N} \lvert f(n) \rvert n^{-\sigma}$，而该差值趋于 0。

如果$f$是完全积性的，那么$f(p^k) p^{-ks} = (f(p) p^{-s})^k$。几何级数收敛，所以$\lvert f(p) p^{-s} \rvert < 1$，且该因子为$\frac{1}{1 - f(p) p^{-s}} \ne 0$。
:::

## 一个级数表

求乘法$f$的函数，写出$X = p^{-s}$，并将$p$处因子的级数相加。将其与$\frac{1}{1 - X}$的$\zeta(s)$次幂、$\frac{1}{1 - pX}$的$\zeta(s - 1)$次幂以及$\frac{1}{1 - X^2}$的$\zeta(2s)$次幂进行比较。

::: example ex:ands-two-omega (两个因数)
函数$2^{\omega(n)}$在每个素数幂$p^k$上取值为2，且满足$k \ge 1$。其因子为$1 + 2X + 2X^2 + \cdots = \frac{1 + X}{1 - X} = \frac{1 - X^2}{(1 - X)^2}$。因此，该函数在$\sigma > 1$上为$\frac{\zeta(s)^2}{\zeta(2s)}$。函数$\sigma(n)$在$p^k$处为$1 + p + \cdots + p^k$。$1 + X + X^2 + \cdots$与$1 + pX + p^2X^2 + \cdots$的乘积具有这些系数，因此该级数在$\sigma > 2$上为$\zeta(s)\, \zeta(s - 1)$。
:::

| $f(n)$ | 因子在 $p$，带有 $X = p^{-s}$ | 级数 | 绝对收敛 |
| --- | --- | --- | --- |
| $1$ | $\frac{1}{1 - X}$ | $\zeta(s)$ | $\sigma > 1$ |
| $\mu(n)$ | $1 - X$ | $\frac{1}{\zeta(s)}$ | $\sigma > 1$ |
| $\mu(n)^2$ | $1 + X$ | $\frac{\zeta(s)}{\zeta(2s)}$ | $\sigma > 1$ |
| $\lambda(n)$ | $\frac{1}{1 + X}$ | $\frac{\zeta(2s)}{\zeta(s)}$ | $\sigma > 1$ |
| $\tau(n)$ | $\frac{1}{(1 - X)^2}$ | $\zeta(s)^2$ | $\sigma > 1$ |
| $2^{\omega(n)}$ | $\frac{1 + X}{1 - X}$ | $\frac{\zeta(s)^2}{\zeta(2s)}$ | $\sigma > 1$ |
| $\varphi(n)$ | $\frac{1 - X}{1 - pX}$ | $\frac{\zeta(s - 1)}{\zeta(s)}$ | $\sigma > 2$ |
| $\sigma(n)$ | $\frac{1}{(1 - X)(1 - pX)}$ | $\zeta(s)\, \zeta(s - 1)$ | $\sigma > 2$ |
| $\log n$ | 非乘性 | $-\zeta'(s)$ | $\sigma > 1$ |
| $\Lambda(n)$ | 非乘性 | $-\frac{\zeta'(s)}{\zeta(s)}$ | $\sigma > 1$ |

$\mu(n)^2$和$\lambda(n)$的直线是@exr:ands-squarefree-series。

一个因子$\zeta(2s)$是什么意思？级数$\zeta(2s) = \sum m^{-2s}$在平方项上的系数是1，其余项为0。每一个整数都可以唯一地表示为一个平方数乘以一个无平方因子数，因此$\zeta(s) = \zeta(2s) \cdot \frac{\zeta(s)}{\zeta(2s)}$。分母中的一个因子$\zeta(2s)$会把平方部分去掉，如@fig:ands-table所示。

::: figure fig:ands-table {fig=t3-ands-table width=1}
五个级数的系数为$n \le 30$。黑色方块表示系数$1$，空心方块表示$-1$，圆点表示$0$。最后一行中，较大的系数印在方块内。
:::

## ζ函数的对数

乘积给出对数的一个级数表示，其前几项是关于素数的和。由@eq:gz-log-zeta知，对实数$\sigma > 1$，
$$ \log \zeta(\sigma) = \sum_p \sum_{k = 1}^{\infty} \frac{1}{k p^{k\sigma}} = \sum_p \frac{1}{p^\sigma} + \sum_p \sum_{k \ge 2} \frac{1}{k p^{k\sigma}} . $$ {#eq:ands-log-zeta}
带有$k \ge 2$的双重求和至多为$\sum_p \frac{1}{2 p (p - 1)} < \frac12$，也等于$\sigma = 1$。左边在$1 < \sigma \le 2$下是$\log \frac{1}{\sigma - 1} + O(\sigma - 1)$。因此$\sum p^{-\sigma} = \log \frac{1}{\sigma - 1} + O(1)$，且它在$\sigma \to 1$上无界。欧拉由此看出$\sum \frac1p$发散，而T1另有证明（@prop:cheb-reciprocals）。在@sec:ands-mertens中，同一方程给出了$\frac1p$的和中的常数，该和在$p \le x$下成立。

::: check chk:ands-euler-product
1. 令 $f(n) = 1$ 为奇数 $n$，$f(n) = 0$ 为偶数 $n$。其级数用 $\zeta(s)$ 表示。
2. 哪个乘法函数具有因子 $1 + X^2 + X^4 + \cdots$？
3. 利用表格将$\mu(n)^2$表示为两个函数的卷积。
:::
