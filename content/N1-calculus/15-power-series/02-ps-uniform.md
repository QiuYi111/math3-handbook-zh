---
title: 在较小区间上的一致收敛
---

对于几何级数，部分和 $s_n(x) = 1 + x + \dots + x^n$ 的误差是
$$ \frac{1}{1 - x} - s_n(x) = \frac{x^{n+1}}{1 - x} \qquad\text{for } |x| < 1 . $$
在 $[-\tfrac12, \tfrac12]$ 上，每一点的误差都不超过 $(\tfrac12)^{n+1}/(1 - \tfrac12) = 2^{-n}$，所以一个 $n$ 就够整个区间用了。在 $(-1, 1)$ 上，没有任何 $n$ 能用：当 $x \to 1$ 时，对每个固定的 $n$，误差都趋于 $\infty$。用第14章的话说，部分和在 $[-\tfrac12, \tfrac12]$ 上一致收敛，但在 $(-1, 1)$ 上不一致收敛。

同样的结论适用于每一个幂级数：在每个闭区间$[-r, r]$上以$r < R$收敛。

::: theorem thm:ps-uniform (在半径之内的一致收敛)
设 $\sum c_n x^n$ 的收敛半径为 $R > 0$，在 $(-R, R)$ 上的和为 $f$，并设 $0 < r < R$。

1. 部分和$s_n(x) = \sum_{k=0}^n c_k x^k$在$[-r, r]$上一致收敛于$f$，且
$$ |f(x) - s_n(x)| \le \sum_{k=n+1}^\infty |c_k| r^k \qquad\text{for } |x| \le r . $$ {#eq:ps-tail-bound}
2. 函数$f$在$(-R, R)$上连续。
:::

::: proof
考查第一部分，取 $M_k = |c_k| r^k$。当 $|x| \le r$ 时，有 $|c_k x^k| \le M_k$。级数 $\sum M_k$ 收敛，因为 $r < R$，且由 @prop:ps-radius，该级数在 $x = r$ 处绝对收敛。Weierstrass M判别法（@thm:weierstrass-m-test）给出在 $[-r, r]$ 上的一致收敛性。@eq:ps-tail-bound 由 $|f(x) - s_n(x)| = \bigl|\sum_{k > n} c_k x^k\bigr| \le \sum_{k > n} M_k$ 得出。

考查第二部分，设 $|x_0| < R$，选取 $r$ 使 $|x_0| < r < R$。每个 $s_n$ 都是多项式，因此是连续的。由第一部分和 @thm:uniform-limit-continuous 可知，$f$ 在 $[-r, r]$ 上连续。由于 $x_0$ 在 $(-r, r)$ 内部，函数 $f$ 作为 $(-R, R)$ 上的函数在 $x_0$ 处连续。
:::

::: lean thm:ps-uniform
:::

连续性只要求在每一点处成立，所以只要在每一点附近一致收敛就够了。

::: example ex:ps-uniform-examples (一致收敛及其失效)
1. $\sum x^n/n^2$ 的收敛半径为 $R = 1$，且在 $[-1, 1]$ 上有 $|x^n/n^2| \le 1/n^2$。M判别法给出在 $[-1, 1]$ 上的一致收敛，因此和在那里连续。
2. $\sum x^n$ 的收敛半径为 $R = 1$，但它在 $(-1, 1)$ 上不一致收敛：对每个 $n$，在靠近 1 的点处，误差 $x^{n+1}/(1 - x)$ 大于 1。
:::

界 @eq:ps-tail-bound 是一个停止规则：如果 $\sum |c_k| r^k$ 的尾部小于容差，那么在 $[-r, r]$ 上处处，$s_n$ 与 $f$ 的差都在容差之内。

::: example ex:ps-exp-terms (一个区间上有多少项)
要取 $E(x) = \sum_{k=0}^\infty x^k/k!$ 的多少项，才能使对所有的 $x \in [-1, 1]$，误差都不超过 $10^{-6}$？第16章说明了 $E(x) = e^x$。

在 @eq:ps-tail-bound 中取 $r = 1$。当 $k \ge n + 1$ 时，有 $k! \ge (n + 1)! \, (n + 2)^{k - n - 1}$，所以余项至多为一个几何级数：
$$ \sum_{k=n+1}^\infty \frac{1}{k!} \le \frac{1}{(n + 1)!} \Bigl(1 + \frac{1}{n + 2} + \frac{1}{(n + 2)^2} + \cdots\Bigr) = \frac{1}{(n + 1)!} \cdot \frac{n + 2}{n + 1} . $$
当 $n = 8$ 时，界为 $3.06 \times 10^{-6}$，太大了；当 $n = 9$ 时，界为 $3.03 \times 10^{-7}$。所以 $s_9$（一个 9 次多项式）在整个 $[-1, 1]$ 上与 $E$ 的差都不超过 $10^{-6}$。几何级数在 $[-\tfrac12, \tfrac12]$ 上需要 $n = 20$ 项，在 $[-0.9, 0.9]$ 上需要 $n = 152$ 项。
:::

::: pitfall pit:ps-uniform-closed
对每个 $r < R$，在 $[-r, r]$ 上一致收敛，比在 $(-R, R)$ 上一致收敛要弱。它能保证连续性，但达到所需误差要用的项数可能随 $r \to R$ 无界增大。
:::

::: check chk:ps-uniform
1. 对$[-0.2, 0.2]$上的$\bigl|\frac{1}{1 - x} - (1 + x + x^2 + x^3)\bigr|$给出一个界。
2. 级数 $\sum x^n/n$ 在 $[-\tfrac12, \tfrac12]$ 上一致收敛吗？在 $[-1, 0]$ 上呢？第一个用 M判别法；第二个用交错级数判别法中的界 @eq:ser-alternating-bound。
3. 为什么@thm:ps-uniform不能证明$\sum x^n/n$在$x = -1$处连续？
:::
