---
title: p - 1 的因数
---

$p - 1$平均有多少个因数？这是蒂奇马什在1930年提出的问题，他需要广义黎曼假设来得到答案[@titchmarsh1930]。

## 一个小例子和一张表

当$x = 20$时，$p - 1$这些数是$1, 2, 4, 6, 10, 12, 16, 18$。它们的因数个数之和为$1 + 2 + 3 + 4 + 4 + 6 + 5 + 6 = 31$。$\tau(n)$在$n \le 20$中的平均值是3.3，对$p - 1$则是3.9。

| $x$ | $\sum_{p \le x} \tau(p - 1)$ | 除以 $x$ |
| --- | --- | --- |
| $10^4$ | 19069 | 1.9069 |
| $10^5$ | 191593 | 1.9159 |
| $10^6$ | 1926814 | 1.9268 |

素数的个数约为$\frac{x}{\log x}$，所以$\tau(p - 1)$的平均值约为$1.9 \log x$。对全体整数来说，它约为$\log x$。当$p > 2$时，数$p - 1$总是偶数，并且对一半的素数能被3整除。一般地，$d$整除$p - 1$的概率是$\frac{1}{\varphi(d)}$，不整除的概率是$\frac1d$。在极限中，和$\sum_{d \le y} \frac{1}{\varphi(d)}$与$\sum_{d \le y} \frac1d$的商为$C = 1.9436$。

::: theorem thm:anbv-titchmarsh (蒂奇马什的除数问题)
对$x \ge 10$
$$ \sum_{p \le x} \tau(p - 1) = \frac{\zeta(2) \zeta(3)}{\zeta(6)} \, x + O\Big( \frac{x \log\log x}{\log x} \Big) . $$ {#eq:anbv-titchmarsh}
:::

求这个和就是**蒂奇马什除数问题**。

## 双曲线

这个和统计的是正整数对$(d, m)$，使得$dm + 1$是素数$p \le x$。这些点位于@fig:anbv-hyperbola中双曲线$dm = x - 1$的下方。图形是对称的，所以我们把满足$d < m$的数对计算两次。对于这些数对有$d < \sqrt x$，而这差不多正是巴巴恩-达文波特-哈伯斯塔姆定理适用的范围。

::: figure fig:anbv-hyperbola {fig=t3-anbv-hyperbola width=0.75}
满足$dm = p - 1$并对应素数$p \le 200$的数对$(d, m)$，两个坐标都不超过60。直线$d = m$是虚线。阴影带是$d$接近$\sqrt x$的那部分，巴巴恩-达文波特-哈伯斯塔姆定理覆盖不到这里。
:::

::: proof
设$L = \log x$。对有界的$x$无需证明，所以$x$可以任意大。

*第一步：对称性。* 对于一个素数 $p \le x$，$p - 1$的因数是 $d$，其中包含 $d^2 < p - 1$，对应数值为 $\frac{p - 1}{d}$，这些 $d$，以及 $\sqrt{p - 1}$，如果 $p - 1$是完全平方数。条件 $d^2 < p - 1$意味着 $p > d^2 + 1$。所以
$$ \sum_{p \le x} \tau(p - 1) = 2 \sum_{d < \sqrt x} \big( \pi(x; d, 1) - \pi(\min(x, d^2 + 1); d, 1) \big) + O(\sqrt x) . $$ {#eq:anbv-symmetry}

*第2步：角落部分。* 我们估计 $\pi(d^2 + 1; d, 1)$ 的和。对于 $d \le x^{1/4}$，满足 $j \ge 1$ 的整数 $1 + jd \le d^2 + 1$ 至多有 $d$ 个，这些 $d$ 至多贡献 $\sqrt x$。对于 $x^{1/4} < d < \sqrt x$，我们在区间 $(0, d^2 + 1]$ 上使用 @thm:anls-brun-titchmarsh。由于 $\log \frac{d^2 + 1}{d} \ge \frac L4$，需计数的项数为 $O\big( \frac{d^2}{\varphi(d) L} \big)$。由于 $\frac{d^2}{\varphi(d)} \le \sqrt x \, \frac{d}{\varphi(d)}$，由 @lem:anbv-phi-sum 的第一部分，在 $d$ 上的和为 $O\big( \frac xL \big)$。因此角落部分不影响主要结论，只需估计 $2 \sum_{d < \sqrt x} \pi(x; d, 1)$。

*第3步：可达的模数范围。* 设 $D_0 = \sqrt x \, L^{-6}$。由 @cor:anbv-pi-form 取 $A = 1$ 和同余类 $a = 1$
$$ \sum_{d \le D_0} \pi(x; d, 1) = \operatorname{li}(x) \sum_{d \le D_0} \frac{1}{\varphi(d)} + O\Big( \frac xL \Big) = \operatorname{li}(x) \big( C \log D_0 + O(1) \big) + O\Big( \frac xL \Big) . $$
这里 $\log D_0 = \frac L2 - 6 \log L$。把对 $\frac{1}{\log^2 t}$ 的积分在 $\sqrt x$ 处拆开，分部积分一次即得 $\operatorname{li}(x) = \frac xL + O\big( \frac{x}{L^2} \big)$。因此该和为 $\frac C2 x + O\big( \frac{x \log L}{L} \big)$。

*第4步：中间区间。* 对 $D_0 < d < \sqrt x$ 有 $\log \frac xd \ge \frac L2$，而 @thm:anls-brun-titchmarsh 给出 $\pi(x; d, 1) = O\big( \frac{x}{\varphi(d) L} \big)$。由 @lem:anbv-phi-sum 的第二部分
$$ \sum_{D_0 < d < \sqrt x} \frac{1}{\varphi(d)} = C \log \frac{\sqrt x}{D_0} + O(1) = O(\log L) . $$ {#eq:anbv-gap}
所以中间区间贡献 $O\big( \frac{x \log L}{L} \big)$。我们把各部分相加，再乘以2。
:::

在中间区间，一个量级合适的上界就够了，因为这个区间在 $\log d$ 的尺度上很短。

@fig:anbv-titchmarsh显示了缓慢趋近的趋势，这正是误差项所预示的：对 $x = 10^6$，$\frac{\log\log x}{\log x}$ 仍为0.19。证明只用到了同余类 $a = 1$。对某个固定同余类，可以突破 $\sqrt x$，此时误差会小得多（见 @sec:anbv-level）。

::: figure fig:anbv-titchmarsh {fig=t3-anbv-titchmarsh width=0.85}
实线：$\frac1x \sum_{p \le x} \tau(p - 1)$ 随 $x$ 从 $10^2$ 到 $10^6$ 的变化，对数坐标轴。虚线：极限 $1.9436$。
:::

::: check chk:anbv-titchmarsh
1. 写出 $p = 13$ 时的各数对 $(d, m)$。按 @eq:anbv-symmetry，在乘以2之前计数了其中哪几个？
2. 为什么 $\frac xd$ 不足以作为中间区间上 $\pi(x; d, 1)$ 的上界？
3. 这个证明对 $\sum_{p \le x} \tau(p + 1)$ 给出了什么？
:::
