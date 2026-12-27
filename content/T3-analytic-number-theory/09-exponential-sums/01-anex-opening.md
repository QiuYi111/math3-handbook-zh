---
title: 各项会抵消多少？
---

一个**指数和**是形如
$$ S = \sum_{n \in I} a_n \, e(f(n)) $$ {#eq:anex-sum}
其中$I$是区间，求和遍及该区间内的所有整数，复系数为$a_n$，实函数$f$称为它的*相位*。通常所有$a_n$都为1。此时每一项的绝对值都为1，且$|S|$至多等于项数。这称为*平凡界*。

## 三种规模

这张表接着列出 @fig:anex-opening 在 $\alpha = \frac{\sqrt 5 - 1}{2}$ 中的三次行走。最后一列是素数 $p \le N$ 及其权重 $\log p$。由素数定理，它的平凡界约为 $N$。

| $N$ | $\sqrt N$ | $\lvert \sum_{n \le N} e(n\alpha) \rvert$ | $\lvert \sum_{n \le N} e(n^2\alpha) \rvert$ | $\lvert \sum_{p \le N} \log p \; e(p\alpha) \rvert$ |
| --- | --- | --- | --- | --- |
| $10^3$ | 31.6 | 0.11 | 32.83 | 64.4 |
| $10^4$ | 100.0 | 0.94 | 45.97 | 167.2 |
| $10^5$ | 316.2 | 1.02 | 62.19 | 882.4 |

第一个和有界。第二个和除以 $\sqrt N$ 后依次是 1.038、0.460 和 0.197。第三个和更大，但比起 $N$ 来仍然很小。现在把 $\alpha$ 换成 $\frac13$。三个项组成一块，给出 $1 + 2e(\frac13) = i\sqrt3$。所有块都指向同一方向；当 $N = 10^4$ 时，和的大小为 $5774 = 0.577 N$。

在本章中，一个和只有在有原因时才会大，而这原因就是一个分母很小的分数。

## 通常大小是平方根

在 $\alpha$ 上取平均，可以看出这样的和对大多数 $\alpha$ 有多大。

::: proposition prop:anex-mean-square (均方)
设$m_1, \dots, m_N$为不同的整数，$a_1, \dots, a_N$为复数。则
$$ \int_0^1 \Big|\sum_{n = 1}^N a_n \, e(m_n \alpha) \Big|^2 d\alpha = \sum_{n = 1}^N |a_n|^2 . $$ {#eq:anex-mean-square}
:::

::: proof
它的平方是 $\sum_{n, k} a_n \overline{a_k} \, e((m_n - m_k) \alpha)$。$e(m\alpha)$ 在 $[0, 1]$ 上的积分，当 $m = 0$ 时为 1，对其他整数 $m$ 都为 0。只有 $n = k$ 的项留下。
:::

取 $m_n = n^2$ 和 $a_n = 1$ 时，$|S|^2$ 的平均值是 $N$。对于带权重 $\log p$ 的素数，平均值是 $\sum_{p \le N} \log^2 p$，约为 $N \log N$。所以不能指望有一个小于 $\sqrt N$、且对所有 $\alpha$ 都成立的界。接近 $\sqrt N$ 的界常常只是猜想。

## 省一点就够了

像 $|S| \le N^{0.99}$ 这样的界，比起 $\sqrt N$ 来显得弱。但它已经能证明定理，因为在许多问题中，这个和是误差项，而主项的大小是 $N$。

- $x_1, x_2, \dots$ 在模 1 意义下均匀分布，如果对每个整数 $h \neq 0$ 都有 $\frac1N \sum_{n \le N} e(h x_n) \to 0$（@sec:anex-primes）。任何界 $o(N)$ 都够用。
- 在第一章中，$\tau(n)$ 对 $n \le x$ 的求和的误差是 $O(\sqrt x)$。这是一个约含 $\sqrt x$ 项的形如 $\{\frac xn\} - \frac12$ 的和。我们达到指数 $\frac13$。
- 在直线 $\sigma = \frac12$ 上，我们把 $\zeta(s)$ 写成 $n \le t$ 中各项 $n^{-1/2} e({-\frac{t}{2\pi}} \log n)$ 的和。平凡界给出 $O(t^{1/2})$，我们得到 $t^{1/6} \log t$。

::: check chk:anex-opening
1. 求 $\sum_{n \le N} e(\frac n4)$ 在 $N = 100$ 和 $N = 102$ 时的值。
2. $|S|^2$在$\alpha$上的平均值为$N$。$|S(\alpha)| \le 1$是否对$[0, 1]$中的所有$\alpha$（其中$N \ge 2$）都成立？
:::
