---
title: 练习
---

::: exercise exr:sql-terms {level=1}
写出每个数列的前五项，画出它的点图，并说明它是否看起来有极限：(a) $a_n = \frac{n - 1}{n + 1}$；(b) $b_n = (-2)^n$；(c) $c_n = \cos(n\pi)$；(d) $d_n = \frac{n + (-1)^n}{n}$。
:::

::: exercise exr:sql-find-n {level=1}
设 $a_n = \frac{n + 2}{n}$。计算 $|a_n - 1|$，找出最小的 $N$，使得对每个 $n \ge N$ 都有 $|a_n - 1| < 0.01$，并证明 $a_n \to 1$。
:::

::: exercise exr:sql-rational {level=1}
求极限，或说明为何不存在：(a) $\frac{7n - 2}{3n + 4}$；(b) $\frac{n^2 + 1}{2n^3 - n}$；(c) $\frac{(2n + 1)^2}{n^2 + 5}$；(d) $\frac{n^3}{n^2 + 1}$。
:::

::: exercise exr:sql-cobweb-draw {level=1}
画出从$x_0 = 0$和$x_0 = 4$出发的$x_{n+1} = \frac{x_n}{2} + 1$的蛛网图，并列出每种情况的前五项。两者都趋近于哪个数？证明$x_n - 2$每一步都减半，并得出$x_n \to 2$。
:::

::: exercise exr:sql-heron5 {level=1}
从$x_0 = 2$出发，使用海伦公式$x_{n+1} = \frac12\left(x_n + \frac{5}{x_n}\right)$计算$x_1$、$x_2$和$x_3$。每个结果算对了$\sqrt5 = 2.236\,067\,977\ldots$的小数点后几位？
:::

::: exercise exr:sql-sign {level=2}
对每个$n$，设$a_n \ge 0$，并设$a_n \to L$。证明$L \ge 0$。若$L < 0$，则取容差$\varepsilon = -L$。再推出：若对每个$n$都有$a_n \le b_n$、$a_n \to A$和$b_n \to B$，则$A \le B$。举例说明：对每个$n$都有$a_n < b_n$，并不能推出$A < B$。
:::

::: exercise exr:sql-squeeze-use {level=2}
用夹逼法求极限：(a) $\frac{2 + \sin n}{n^2}$；(b) $\frac{(-1)^n}{\sqrt{n}}$；(c) $\frac{n + \cos n}{n}$；(d) $\frac{\lfloor 10n/3 \rfloor}{n}$，其中$\lfloor x \rfloor$是不超过$x$的最大整数。
:::

::: exercise exr:sql-conjugate {level=2}
证明 $\sqrt{n^2 + n} - n \to \frac12$。分子和分母同乘 $\sqrt{n^2 + n} + n$，然后分子和分母同除以 $n$。为什么说“$\sqrt{n^2 + n}$ 和 $n$ 都接近 $n$，所以它们的差趋于 0”是错的？
:::

::: exercise exr:sql-infinity {level=2}
从定义出发证明 $n^2 - 3n \to \infty$。然后通过将其写成 $n - 1 + \frac{2}{n + 1}$ 的形式来证明 $\frac{n^2 + 1}{n + 1} \to \infty$。
:::

::: exercise exr:sql-geometric {level=2}
设 $|r| < 1$ 和 $S_n = a + ar + \dots + ar^{n-1} = \frac{a(1 - r^n)}{1 - r}$。用 $r^n \to 0$ 和 @thm:sql-rules 证明 $S_n \to \frac{a}{1 - r}$。这就是 S20 的 @thm:igs-sum，这里用法则再次证明。
:::

::: exercise exr:sql-compare {level=2}
(a) 按增长速度从小到大排序：$n^3$，$3^n$，$n!$，$\sqrt{n}$，$\log_2 n$，$1.5^n$，$n^n$。(b) 求$\frac{2^n}{n^5}$、$\frac{10^n}{n!}$和$\frac{n^2 \cdot 2^n}{3^n}$的极限。
:::

::: exercise exr:sql-nth-root {level=3}
证明 $n^{1/n} \to 1$。把 $n^{1/n} = 1 + d_n$ 写成 $d_n \ge 0$，并保留二项式定理展开 $(1 + d_n)^n$ 中的一项，以此说明对 $n \ge 2$ 有 $n \ge \frac{n(n - 1)}{2}\,d_n^2$。
:::

::: exercise exr:sql-nested {level=3}
设 $x_1 = 1$ 和 $x_{n+1} = \sqrt{2 + x_n}$。用数学归纳法证明对每个 $n$ 都有 $1 \le x_n < x_{n+1} < 2$。用 @thm:sql-monotone 和 @ex:sql-fixed 求极限。如果改成 $x_1 = 3$，会有什么变化？
:::

::: exercise exr:sql-e-squared {level=3}
用@prop:sql-e-limit和法则求$\left(1 + \frac1n\right)^{2n}$与$\left(1 + \frac{1}{2n}\right)^{n}$的极限。对第二个，先证明$a_{2n} \to e$，其中$a_n = \left(1 + \frac1n\right)^n$。
:::

::: exercise exr:sql-fibonacci {level=3}
设$F_n$为斐波那契数列，$r_n = \frac{F_{n+1}}{F_n}$，因此$r_1 = 1$，$r_2 = 2$，$r_3 = 1.5$。证明$r_{n+1} = 1 + \frac{1}{r_n}$和$r_n \ge 1$。设$\varphi = \frac{1 + \sqrt5}{2}$为黄金数，所以$\varphi = 1 + \frac{1}{\varphi}$。证明$|r_{n+1} - \varphi| \le \frac{|r_n - \varphi|}{\varphi}$，并得出$r_n \to \varphi$。
:::

::: exercise exr:sql-outside {level=3}
一个正多边形有$n$条边，外切于单位圆，各边中点与圆相切，其周长的一半为$q_n = n\tan\frac{\pi}{n}$。计算$q_6$和$q_{96}$。用@prop:sql-pi和@prop:sql-inside证明$q_n \to \pi$。阿基米德用$q_{96}$得到$\pi < 3\frac17$。验证$q_{96} < 3\frac17$。
:::

::: exercise exr:sql-cesaro {level=4}
设 $a_n \to 0$ 和 $m_n = \frac{a_1 + a_2 + \dots + a_n}{n}$。证明 $m_n \to 0$。然后说明 $a_n \to L$ 推出 $m_n \to L$，并给出一个例子，其中 $m_n$ 有极限而 $a_n$ 没有极限。
:::

::: exercise exr:sql-sine-button {level=4}
再次按正弦键：$x_{n+1} = \sin x_n$，对任意$x_0$。证明$x_n \to 0$。使用$0 < \sin x < x$代替$0 < x \le 1$，这由@thm:nfo-sinc得出。从$x_0 = 1$开始，各项是$x_{10} = 0.463$和$x_{100} = 0.169$。将此收敛速度与余弦键的@prop:sql-cos进行比较，并解释其差异及证明过程。
:::

## 讨论

1. 朋友说：“$0.999\ldots$永远不会达到1，只会越来越接近1。”用极限的定义和数列$1 - 10^{-n}$，解释小数$0.999\ldots$的含义，以及它为什么等于1。
2. 一个数列的前一百万项足以知道它的极限吗？讨论@pit:sql-table和增长的阶梯。
3. 为什么极限的定义先说“对每一个$\varepsilon$”，再说“存在一个$N$”？如果顺序改变，变成“存在一个$N$，使得对每一个$\varepsilon$”，这个定义会是什么意思？

项目：用电子表格比较四种计算$\sqrt{10}$的方法：从$x_0 = 3$出发的海伦公式、法则$x_{n+1} = \frac{10}{x_n}$、法则$x_{n+1} = \frac{x_n + 10}{x_n + 1}$，以及在区间$[3, 4]$上用二分法。对每种方法，记录 1、2、5 和 10 步后算对了小数点后几位。画出递推法则的蛛网图，并根据图说明哪些法则收敛，哪些不收敛，以及为什么海伦公式最快。
