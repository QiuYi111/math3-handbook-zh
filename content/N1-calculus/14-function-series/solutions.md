---
title: 答案与解法
---

## 自我检测

::: answer chk:fs-pointwise
1. 在$x = 0$处，每个$f_n(0) = 0$。对$x > 0$，$f_n(x) = 1 - \dfrac{1}{1 + nx}$且$1/(1 + nx) \le 1/(nx) \to 0$，所以$f_n(x) \to 1$。当$x > 0$时，极限在0处为0，在1处为1。它在0处不连续。
2. 在$x = 0$处，极限是1。对于$x \ne 0$、$0 < 1/(1 + nx^2) < 1/(nx^2) \to 0$，所以极限是0。
3. 取高为$2n^2$的帐篷@fig:fs-moving-bump：$f_n$是定义在$[0, 1/n]$上、顶点$2n^2$位于$1/(2n)$的帐篷，而在$[1/n, 1]$上$f_n = 0$。于是$f_n(0) = 0$；对$x > 0$，只要$1/n \le x$，就有$f_n(x) = 0$。三角形的面积是$\tfrac12 \cdot \tfrac1n \cdot 2n^2 = n$。
:::

::: answer chk:fs-uniform
1. 对$x \in [0, 1]$，$x - x^2 = \tfrac14 - (x - \tfrac12)^2 \in [0, \tfrac14]$，并且在$x = \tfrac12$处取到值$\tfrac14$。所以$\lVert x - x^2 \rVert_{[0, 1]} = \tfrac14$。
2. 是的。对于$x \ge 0$，当$x > 0$时为$0 \le \dfrac{x}{1 + nx} \le \dfrac{x}{nx} = \dfrac1n$，在$x = 0$处值为0。所以$\lVert f_n \rVert_{[0, \infty)} \le 1/n \to 0$。
3. 在$\mathbb{R}$上，不一致：$f_n(n) = 1$，所以对每个$n$都有$\lVert f_n \rVert_{\mathbb{R}} \ge 1$。在$[-5, 5]$上，一致：$\lVert f_n \rVert_{[-5, 5]} = 5/n \to 0$。
:::

::: answer chk:fs-continuity
1. 不对。这些函数在$[0, 1]$上连续，因此由@thm:uniform-limit-continuous可知一致极限是连续的，而阶梯函数在$\tfrac12$处不连续。
2. 不一致。点态极限在$[0, 1)$上为0，在$\tfrac12$处为1。它在1处不连续，所以由@cor:fs-jump-not-uniform可知收敛不一致。
3. 函数$x/n$和极限0都在$[0, 1]$上连续，且当$x \ge 0$时$x/(n+1) \le x/n$，所以这个函数列在每一点都递减。@prop:fs-dini给出一致收敛。直接计算得$\lVert f_n \rVert_{[0, 1]} = 1/n$，在$x = 1$处取到。
:::

::: answer chk:fs-integrals-derivatives
1. 对于$x \in [0, \tfrac12]$，
$$ 0 \le x - \frac{x}{1 + x^n} = \frac{x^{n+1}}{1 + x^n} \le x^{n+1} \le 2^{-n-1} , $$
所以收敛是一致的。由@thm:uniform-limit-integral可知，积分趋于$\int_0^{1/2} x\,dx = \tfrac18$。
2. 收敛是一致的，$\lVert x^n/n \rVert_{[0, 1]} = 1/n \to 0$。导数是$f_n'(x) = x^{n-1}$。它们在$[0, 1)$上趋于0，在$x = 1$处趋于1，所以极限不连续，$f_n'$的收敛不一致（@cor:fs-jump-not-uniform）。
3. 用它来定义$f(c)$，这是$f(x) = f(c) + \int_c^x g$的起点。没有它，导数就无法控制函数值的大小。常数函数$f_n = n$满足$f_n' = 0$，它一致趋于0，但$(f_n)$在任何点都没有极限。
:::

::: answer chk:fs-m-test
1. 对一切$x \in \mathbb{R}$，$0 < \dfrac{1}{k^2 + x^2} \le \dfrac{1}{k^2}$，而$\sum 1/k^2$由@prop:p-series收敛。M判别法说明在$\mathbb{R}$上一致收敛。每一项都连续，所以由@cor:fs-termwise可知，和在每个$[a, b]$上连续，从而在$\mathbb{R}$上连续。
2. 取$M_k = 1/k^2$，由@eq:fs-m-tail得估计$\sum_{k > 10} 1/k^2$。因为$\dfrac{1}{k^2} < \dfrac{1}{k - 1} - \dfrac1k$，这个和逐项相消后小于$\tfrac{1}{10}$。所以对所有$x \in [-1, 1]$都有$|f(x) - s_{10}(x)| < 0.1$。
3. 在$[-\tfrac12, \tfrac12]$上，是的：$|x^k/k| \le 2^{-k} = M_k$，且$\sum 2^{-k}$收敛。在$[-1, 1]$上，否：最小可能的$M_k$是$\sup_{[-1, 1]} |x^k/k| = 1/k$，且$\sum 1/k$发散。该级数甚至在$x = 1$处发散。
:::

::: answer chk:fs-nowhere-differentiable
1. $T(\tfrac18) = s(\tfrac18) + \tfrac12 s(\tfrac14) + \tfrac14 s(\tfrac12) = \tfrac18 + \tfrac18 + \tfrac18 = \tfrac38$；其他项都是0，因为当$k \ge 3$时$2^k/8$是整数。又有$T(\tfrac34) = s(\tfrac34) + \tfrac12 s(\tfrac32) = \tfrac14 + \tfrac14 = \tfrac12$。
2. 对于$x = 0$我们得到$u_n = 0$和$v_n = 2^{-n}$。对于$k < n$，$s$在$[0, 2^{k-n}]$上的斜率为$+1$，因此每个符号都是$+1$，且$D_1 = 1$、$D_2 = 2$、$D_3 = 3$。直接可得：$T(\tfrac12) = \tfrac12$、$T(\tfrac14) = \tfrac12$和$T(\tfrac18) = \tfrac38$给出$D_1 = \tfrac12 / \tfrac12 = 1$、$D_2 = \tfrac12 / \tfrac14 = 2$和$D_3 = \tfrac38 / \tfrac18 = 3$。
3. 每一项$2^{-k}\cos(3^k \pi x)$都连续，且$|2^{-k}\cos(3^k \pi x)| \le 2^{-k} = M_k$，其中$\sum M_k = 2$。由@cor:fs-termwise可知，和在每个$[a, b]$上连续，从而在$\mathbb{R}$上连续。
:::

::: answer chk:fs-approximation
1. 当$n = 2$时，值$f(0), f(\tfrac12), f(1)$为$\tfrac12, 0, \tfrac12$，在$x = \tfrac12$处的权重为$\tfrac14, \tfrac12, \tfrac14$。所以$B_2 f(\tfrac12) = \tfrac18 + 0 + \tfrac18 = \tfrac14$。当$n = 3$时，值为$\tfrac12, \tfrac16, \tfrac16, \tfrac12$，权重为$\tfrac18, \tfrac38, \tfrac38, \tfrac18$。所以$B_3 f(\tfrac12) = \tfrac{1}{16} + \tfrac{1}{16} + \tfrac{1}{16} + \tfrac{1}{16} = \tfrac14$。
2. 第一轮得到$c = (\tfrac12 \cdot \tfrac12 + \tfrac12 \cdot 0, \tfrac12 \cdot 0 + \tfrac12 \cdot \tfrac12) = (\tfrac14, \tfrac14)$。第二轮得到$\tfrac12 \cdot \tfrac14 + \tfrac12 \cdot \tfrac14 = \tfrac14$。这与第1项一致。
3. 由@eq:fs-moments中的前两个和得$B_n f = 3 B_n 1 - 2 B_n x = 3 - 2x$。伯恩斯坦多项式能还原线性函数。
:::

## 练习题

::: solution exr:fs-decide
1. 极限为0，且$\lVert x^2/n \rVert_{[0, 2]} = 4/n \to 0$，所以收敛一致。
2. 在$[0, 1]$上，极限在$x = 0$处为1，对$x > 0$为0，因为$1/(1 + nx) \le 1/(nx)$。该极限不连续，所以收敛不一致（@cor:fs-jump-not-uniform）；例如$f_n(1/n) = \tfrac12$。在$[1, 2]$上，极限为0，且$0 < f_n(x) \le 1/(1 + n)$，所以收敛一致。
3. $f_n(x) = x^n(1 - x)$。在 $x = 1$ 处，它为 0；当 $0 \le x < 1$ 时，由 @prop:geometric-sequence-limit 知它趋于 0。导数 $f_n'(x) = x^{n-1}\big(n - (n+1)x\big)$ 在 $x = n/(n+1)$ 之前为正，在此之后为负，所以
$$ \lVert f_n \rVert_{[0, 1]} = f_n\Big(\frac{n}{n+1}\Big) = \Big(\frac{n}{n+1}\Big)^n \frac{1}{n+1} \le \frac{1}{n+1} , $$
并且收敛是一致的。
4. 该极限在每一点上都为 0，但 $f_n(n) = 1$，所以 $\lVert f_n \rVert_{\mathbb{R}} \ge 1$，收敛不是一致的。
:::

::: solution exr:fs-norms
1. 设 $g(x) = x - x^3$。则 $g'(x) = 1 - 3x^2$，它在 $[0, 1/\sqrt3)$ 上为正，在 $(1/\sqrt3, 1]$ 上为负，且在 $[0, 1]$ 上 $g \ge 0$。因此最大值是 $g(1/\sqrt 3) = \dfrac{1}{\sqrt3} - \dfrac{1}{3\sqrt3} = \dfrac{2}{3\sqrt3} = \dfrac{2\sqrt3}{9} \approx 0.385$。
2. $0 < 1/(1 + x^2) \le 1$，在$x = 0$处取值为1。范数为1。
3. 对于 $x \in [-1, 1]$，$|x^2 - x| \le x^2 + |x| \le 2$，且在 $x = -1$ 处的值是 2。范数为 2。
:::

::: solution exr:fs-two-limits
1. 固定 $m$ 时，当 $n \to \infty$ 时 $m/(m + n) \to 0$，所以第一个累次极限为 0。固定 $n$ 时，当 $m \to \infty$ 时 $m/(m + n) = 1/(1 + n/m) \to 1$，所以第二个累次极限为 1。
2. 每个 $f_n$ 在 0 处连续，且 $f_n(0) = 0$，因此 $\lim_{x \to 0^+} f_n(x) = 0$，第一个累次极限为 0。对于 $x > 0$，$n$ 中的极限为 1（@chk:fs-pointwise），因此第二个累次极限为 1。在 $(0, 1]$ 上的收敛不是一致的。若对某个 $n$ 有 $\lVert f_n - 1 \rVert_{(0, 1]} < \tfrac12$，则对所有 $x \in (0, 1]$ 有 $f_n(x) > \tfrac12$，从而 $\lim_{x \to 0^+} f_n(x) \ge \tfrac12$，这是不对的。直接计算可得 $f_n(1/n) = \tfrac12$。
:::

::: solution exr:fs-tent-heights
1. $G_n(0) = 0$。对于 $x > 0$，一旦 $1/n \le x$，就有 $G_n(x) = 0$。因此 $G_n \to 0$ 在每一点成立。三角形的面积是 $\int_0^1 G_n = \tfrac12 \cdot \tfrac1n \cdot c_n = \dfrac{c_n}{2n}$，且 $\lVert G_n \rVert_{[0, 1]} = c_n$。
2. 积分趋于 0 当且仅当 $c_n/n \to 0$。收敛一致当且仅当 $c_n \to 0$。当 $c_n = \sqrt n$ 时，积分为 $1/(2\sqrt n) \to 0$，而 $\lVert G_n \rVert = \sqrt n \to \infty$。因此，即使没有一致收敛，极限的积分也可以等于积分的极限：@thm:uniform-limit-integral 给出的是充分条件，不是必要条件。
:::

::: solution exr:fs-m-test-apply
1. $|x^k/k^3| \le 1/k^3 = M_k$ 在 $[-1, 1]$ 上成立，且 $\sum 1/k^3$ 收敛（@prop:p-series）。对于 $k \ge 2$，
$$ \frac12 \left( \frac{1}{(k-1)k} - \frac{1}{k(k+1)} \right) = \frac12 \cdot \frac{(k + 1) - (k - 1)}{(k-1)k(k+1)} = \frac{1}{k(k^2 - 1)} > \frac{1}{k^3} . $$
对 $k > n$ 求和可以相消，因此得 $\sum_{k > n} 1/k^3 < \dfrac{1}{2n(n+1)} < \dfrac{1}{2n^2}$，而 @eq:fs-m-tail 在 $[-1, 1]$ 上给出 $|f(x) - s_n(x)| < 1/(2n^2)$。
2. $|(x/2)^k| \le 2^{-k} = M_k$，且 $\sum_{k > n} 2^{-k} = 2^{-n}$。误差至多为 $2^{-n}$。
3. $\left| \dfrac{x^k}{k\,3^k} \right| \le \dfrac{2^k}{k\,3^k} \le \left(\tfrac23\right)^k = M_k$ 在 $[-2, 2]$ 上成立，由 @prop:ser-geometric 得 $\sum_{k > n} (\tfrac23)^k = 2 (\tfrac23)^n$。误差至多为 $2(\tfrac23)^n$。
:::

::: solution exr:fs-sum-product
1. 对于 $x \in D$，$|(f_n + g_n)(x) - (f + g)(x)| \le |f_n(x) - f(x)| + |g_n(x) - g(x)|$，所以由 @prop:fs-norm-rules 得 $\lVert (f_n + g_n) - (f + g) \rVert_D \le \lVert f_n - f \rVert_D + \lVert g_n - g \rVert_D \to 0$。
2. $f_n \to x$ 一致收敛，因为 $\lVert f_n - x \rVert_{\mathbb{R}} = 1/n$。但 $f_n(x)g_n(x) - x^2 = 2x/n + 1/n^2$，它在 $x = n$ 处为 $2 + 1/n^2$。所以对所有 $n$ 都有 $\lVert f_n g_n - x^2 \rVert_{\mathbb{R}} \ge 2$。
3. 写成 $f_n g_n - fg = f_n(g_n - g) + (f_n - f) g$。存在 $N$，使得当 $n \ge N$ 时 $\lVert f_n - f \rVert_D \le 1$，于是 $|f_n(x)| \le \lVert f \rVert_D + 1$。所以当 $n \ge N$ 时，
$$ \lVert f_n g_n - fg \rVert_D \le (\lVert f \rVert_D + 1)\,\lVert g_n - g \rVert_D + \lVert g \rVert_D\,\lVert f_n - f \rVert_D \to 0 . $$
:::

::: solution exr:fs-dini-apply
1. $f_n(x) = 1 - \dfrac{1}{1 + nx}$，且对于 $x \ge 0$，由 $1 + nx \le 1 + (n+1)x$ 得 $f_n(x) \le f_{n+1}(x)$。在 $[1, 2]$ 上，函数 $f_n$ 和极限 1 都连续，区间有界闭，且序列递增，所以由 @prop:fs-dini 得一致收敛。
2. $|f_n(x) - 1| = \dfrac{1}{1 + nx}$ 在 $x = 1$ 处最大，所以 $\lVert f_n - 1 \rVert_{[1, 2]} = \dfrac{1}{1 + n}$。
3. 在 $[0, 1]$ 上，极限在 $x = 0$ 处为 0，对 $x > 0$ 则为 1。它不连续，所以条件“$f$ 连续”不成立。在 $[0, 1]$ 上的收敛不是一致的。
:::

::: solution exr:fs-sqrt-bound
1. 由$p_2(x) = x - x^2/8$得$p_2(x)^2 = x^2 - x^3/4 + x^4/64$，且
$$ p_3(x) = p_2(x) + \tfrac12\big(x - p_2(x)^2\big) = \tfrac32 x - \tfrac58 x^2 + \tfrac18 x^3 - \tfrac{1}{128} x^4 . $$
所以 $p_3(1) = \tfrac{192 - 80 + 16 - 1}{128} = \tfrac{127}{128}$。
2. 由 @sec:fs-continuity 得 $0 \le p_n(x) \le \sqrt x$ 和 $\sqrt x - p_{n+1}(x) = (\sqrt x - p_n(x))\big(1 - \tfrac12(\sqrt x + p_n(x))\big)$。因为 $p_n(x) \ge 0$，第二个因子至多为 $1 - \tfrac{\sqrt x}{2}$，也至少为 $1 - \sqrt x \ge 0$。所以 $\sqrt x - p_{n+1}(x) \le (\sqrt x - p_n(x))(1 - \tfrac{\sqrt x}2)$，从 $\sqrt x - p_0(x) = \sqrt x$ 出发用归纳法得到该界。
3. 设 $g(y) = y(1 - y/2)^n$。则 $g'(y) = (1 - y/2)^{n-1}\big(1 - \tfrac{(n+1)y}{2}\big)$，它在 $0 \le y < 2/(n+1)$ 时为正，在 $2/(n+1) < y \le 1$ 时为负。所以 $g(y) \le g\big(2/(n+1)\big) = \dfrac{2}{n+1}\Big(\dfrac{n}{n+1}\Big)^n \le \dfrac{2}{n+1}$ 在 $[0, 1]$ 上成立。取 $y = \sqrt x$，由第 2 部分得 $0 \le \sqrt x - p_n(x) \le 2/(n+1)$。
4. 对于 $t \in [-1, 1]$，取 $x = t^2 \in [0, 1]$。则 $\sqrt x = |t|$，所以 $\big| |t| - p_n(t^2) \big| = \sqrt x - p_n(x) \le 2/(n+1)$。
:::

::: solution exr:fs-integral-limit
1. $f_n(0) = f_n(1) = 0$。对于 $0 < x < 1$，取 $r = 1 - x^2 \in (0, 1)$。则由 @prop:seq-power-over-exp 得 $f_n(x) = x \cdot n r^n \to 0$。
2. $F(x) = -\dfrac{n(1 - x^2)^{n+1}}{2(n+1)}$ 的导数是 $-\dfrac{n(n+1)(1 - x^2)^n(-2x)}{2(n+1)} = nx(1 - x^2)^n$。所以 $\int_0^1 f_n = F(1) - F(0) = \dfrac{n}{2(n+1)} \to \dfrac12$，而极限的积分为 0。
3. 该定理需要一致收敛，但这里不成立：如果成立，积分将趋于 0。对 $h = -1/n^2$ 使用伯努利不等式得 $(1 - 1/n^2)^n \ge 1 - 1/n$，所以当 $n \ge 2$ 时 $f_n(1/n) = (1 - 1/n^2)^n \ge 1 - 1/n \ge \tfrac12$，且 $\lVert f_n \rVert_{[0, 1]} \ge \tfrac12$。
:::

::: solution exr:fs-termwise
1. 乘以 $x$：当 $|x| < 1$ 时，$\sum_{k \ge 1} k x^k = x/(1 - x)^2$。固定 $r < 1$，在 $[-r, r]$ 上讨论。令 $u_k(x) = k x^k$，则 $u_k'(x) = k^2 x^{k-1}$，且 $|u_k| \le k r^k$ 与 $|u_k'| \le k^2 r^{k-1}$。由 @thm:ratio-test，$\sum k r^k$ 与 $\sum k^2 r^{k-1}$ 都收敛，因为比值趋于 $r < 1$。由 @cor:fs-termwise，
$$ \sum_{k \ge 1} k^2 x^{k-1} = \left( \frac{x}{(1 - x)^2} \right)' = \frac{(1 - x)^2 + 2x(1 - x)}{(1 - x)^4} = \frac{1 + x}{(1 - x)^3} $$
对 $|x| \le r$。每个满足 $|x| < 1$ 的 $x$ 都落在这样的区间内。
2. 在 $x = \tfrac12$ 处：$\sum k/2^k = \tfrac12 \sum k (\tfrac12)^{k-1} = \tfrac12 \cdot 4 = 2$，以及 $\sum k^2/2^k = \tfrac12 \cdot \dfrac{3/2}{1/8} = \tfrac12 \cdot 12 = 6$。
:::

::: solution exr:fs-takagi-values
1. $s(-y) = s(y)$，且对每个整数 $m$ 有 $s(y + m) = s(y)$。所以逐项可得 $s(2^k(1 - x)) = s(2^k - 2^k x) = s(-2^k x) = s(2^k x)$。
2. $T(x/2) = s(x/2) + \sum_{k \ge 1} \dfrac{s(2^{k-1}x)}{2^k} = s(x/2) + \dfrac12 \sum_{j \ge 0} \dfrac{s(2^j x)}{2^j} = s(x/2) + \tfrac12 T(x)$，且当 $x/2 \in [0, \tfrac12]$ 时 $s(x/2) = x/2$。
3. $T(\tfrac16) = \tfrac16 + \tfrac12 T(\tfrac13) = \tfrac16 + \tfrac13 = \tfrac12$。$T(\tfrac38) = \tfrac38 + \tfrac12 T(\tfrac34) = \tfrac38 + \tfrac14 = \tfrac58$。由第 1 部分得 $T(\tfrac23) = T(\tfrac13) = \tfrac23$。
:::

::: solution exr:fs-one-sided-chords
1. $\left| \dfrac{f(h) - f(0)}{h} \right| = |h \sin(1/h)| \le |h| \to 0$，所以 $f'(0) = 0$。
2. $\sin(1/u_n) = \sin(2\pi n + \pi/2) = 1$ 和 $\sin(1/v_n) = \sin(2\pi n - \pi/2) = -1$。
3. 令 $a = 2\pi n$。则 $v_n - u_n = \dfrac{\pi}{a^2 - \pi^2/4}$ 与 $u_n^2 + v_n^2 = \dfrac{(a - \pi/2)^2 + (a + \pi/2)^2}{(a^2 - \pi^2/4)^2} = \dfrac{2a^2 + \pi^2/2}{(a^2 - \pi^2/4)^2}$。所以
$$ \frac{f(v_n) - f(u_n)}{v_n - u_n} = -\frac{u_n^2 + v_n^2}{v_n - u_n} = -\frac{2a^2 + \pi^2/2}{\pi(a^2 - \pi^2/4)} \to -\frac{2}{\pi} . $$
没有矛盾：$0 < u_n < v_n$，因此弦不跨越 0，且@lem:fs-straddle不适用。
:::

::: solution exr:fs-bernstein-errors
1. 在由1001个点组成的网格中，最大误差出现在$x = \tfrac12$处：

| $n$ | 误差 | $1/\sqrt{2\pi n}$ |
|---:|---:|---:|
| 10 | 0.1230469 | 0.1261566 |
| 40 | 0.0626853 | 0.0630783 |
| 160 | 0.0314899 | 0.0315392 |
| 640 | 0.0157634 | 0.0157696 |

相邻误差的比值为 1.963、1.991 和 1.998，所以次数变为 4 倍时，误差减半。
2. 误差为 $x(1 - x)/n$，最大值为 $1/(4n)$，在 $x = \tfrac12$ 处取得：$0.025$、$0.00625$、$0.0015625$ 和 $0.000390625$。这里次数变为 4 倍时，误差除以 4。
3. 取 $\delta = 0.005$ 时，只要 $|x - y| < \delta$ 成立，就有 $|f(x) - f(y)| \le |x - y| < 0.005 = \varepsilon/2$。该界要求 $n > M/(\varepsilon\delta^2) = 0.5/(0.01 \cdot 0.000025) = 2\,000\,000$。计算表明 $n \ge 1592$ 就够了：在 $\tfrac12$ 处的误差，当 $n = 1590$ 时为 $0.0100033$，当 $n = 1592$ 时为 $0.0099970$。该界对所有连续的 $f$ 都成立，所以对这个函数来说它远不是最优的。
:::

::: hint exr:fs-integrable-limit
设 $\varepsilon > 0$，选取 $n$ 使 $\lVert f_n - f \rVert < \varepsilon/(3(b - a))$。划分 $P$ 的每个子区间上，$f$ 的上确界与下确界同 $f_n$ 的上确界与下确界之差至多为 $\varepsilon/(3(b - a))$，所以 $U(f, P) - L(f, P) \le U(f_n, P) - L(f_n, P) + \tfrac23 \varepsilon$。选 $P$ 用于 $f_n$。于是积分的极限同 @thm:uniform-limit-integral 的证明中一样得出。
:::

::: hint exr:fs-derivative-mvt
由 @thm:mean-value 得 $|(f_n - f_m)(x) - (f_n - f_m)(y)| \le |x - y|\,\lVert f_n' - f_m' \rVert$。取 $y = c$ 可看出 $(f_n)$ 是一致柯西的，因此 @prop:uniform-cauchy 成立。第 2 部分中，同一不等式表明差商在 $y$ 中一致柯西。然后把 $\left|\frac{f(y) - f(x)}{y - x} - g(x)\right|$ 分成三项，如同 @thm:uniform-limit-continuous 的证明中那样。
:::

::: hint exr:fs-takagi-modulus
在 $k = m$ 处把 @eq:fs-takagi 拆开。由 $|s(2^k x) - s(2^k y)| \le 2^k|x - y|$ 可知，每个 $k < m$ 的项改变至多 $|x - y|$。每个 $k \ge m$ 的项落在 $[0, 2^{-k-1}]$ 中，所以改变至多 $2^{-k-1}$，加起来至多为 $2^{-m}$。最后一部分用 $T(2^{-n}) = n\,2^{-n}$，即在 $x = 0$ 处计算 $D_n$。
:::

::: hint exr:fs-bernstein-lipschitz
如同 @thm:weierstrass-approximation 的证明中那样，$|f(x) - B_n f(x)| \le K \sum_k |x - k/n|\, b_{n,k}(x)$。对每个 $h > 0$，$|t| \le \frac12(t^2/h + h)$，因为 $(|t| - h)^2 \ge 0$。利用 @eq:fs-moments 的第三个和 $x(1 - x) \le \tfrac14$，并取 $h = 1/(2\sqrt n)$。对于 $|x - \tfrac12|$，该界为 $0.5/\sqrt n$，而算出的误差接近 $0.4/\sqrt n$。
:::

::: hint exr:fs-polynomials-on-r
由@prop:uniform-cauchy可知，存在一个$N$，使$n \ge N$时$\lVert p_n - p_N \rVert_{\mathbb{R}} \le 1$成立。在$\mathbb{R}$上有界的多项式是常数，因为$|x|$很大时，最高次项占主导地位。因此$p_n = p_N + c_n$，其中常数$c_n = p_n(0) - p_N(0)$收敛。对于$|x|$：若一个多项式对一切$x > 0$都等于$x$，则它就是多项式$x$。
:::

::: hint exr:fs-weierstrass-nowhere
由 M 判别法及$M_k = a^k$可得连续性。对于$x$处的导数，固定$m$，令$\alpha_m$为满足$b^m x - \alpha_m \in [-\tfrac12, \tfrac12)$的整数，并把$W$在$x$处的值与$W$在$y_m = (\alpha_m \pm 1)/b^m$处的值作比较。在$k = m$处把和拆开。由@thm:mean-value，$k < m$的项的变化至多为$\pi a^m b^m/(ab - 1)$乘$|y_m - x|$。对于$k \ge m$，$b$为奇数时$\cos(b^k \pi y_m) = -(-1)^{\alpha_m}$成立，所以这些项的符号都相同，而且其中第一项本身就至少贡献$\tfrac23 a^m b^m$乘$|y_m - x|$。条件$ab > 1 + \tfrac{3\pi}{2}$保证第二部分占上风，于是两侧的斜率符号相反，且无界增大[@duboisreymond1875]。
:::
