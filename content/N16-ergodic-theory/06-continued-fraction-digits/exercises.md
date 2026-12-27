---
title: 练习
---

::: exercise exr:gkm-sqrt2 {level=1}
求$\sqrt 2 - 1$的前四位数字。哪些数字出现频率为正？为何这与@cor:gkm-frequencies不矛盾？
:::

::: exercise exr:gkm-interval-111 {level=1}
求区间$I(1, 1, 1)$及其长度和高斯测度。也求$[0, \frac12]$的高斯测度，并与长度比较。
:::

::: exercise exr:gkm-ten {level=1}
几乎每一个数的数字中，至少为$10$的数字占多大比例？与$m \{ a_1 \ge 10 \}$比较。
:::

::: exercise exr:gkm-pair {level=2}
计算几乎每一个数的数字中，数对$(1, 1)$出现的频率。在$1$之后出现$1$的可能性是更大还是更小？
:::

::: exercise exr:gkm-arithmetic {level=2}
证明对几乎每一个$x$成立$\frac1n (a_1 + \dots + a_n) \to \infty$。
:::

::: exercise exr:gkm-harmonic {level=2}
证明：对几乎每个$x$，调和平均$n \big/ \sum_{j \le n} \frac{1}{a_j}$有相同的极限$H$。把$\frac1H$写成级数。它的值是$H = 1.7454\dots$。
:::

::: exercise exr:gkm-error-rate {level=2}
证明对几乎每一个$x$成立$\frac1n \log \lvert x - \frac{p_n}{q_n} \rvert \to - \frac{\pi^2}{6 \log 2}$。
:::

::: exercise exr:gkm-pair-law {level=2}
设$x$服从分布$\mu$。证明：对每个连续函数$f : [0, 1]^2 \to \mathbb{R}$，$f \big( G^n x, \frac{q_{n-1}(x)}{q_n(x)} \big)$的平均值趋于$\int f \, d\widehat\mu$。提示：也随机选取$y$，并使用@prop:gkm-extension。
:::

::: exercise exr:gkm-quadratic {level=3}
设$x \in X$。证明：$x$的数字从某一位开始重复，当且仅当$x$是二次无理数。提示：若$A x^2 + B x + C = 0$，对每个$G^n x$找出一个二次方程，并说明其中的整数保持有界。
:::

::: exercise exr:gkm-periodic {level=3}
设$x$的数字从某一位开始周期重复，周期为$b_1, \dots, b_r$。求这些数字的几何平均值的极限。对每个$M$，找出一个极限大于$M$的二次无理数，以及一个极限与$K_0$相差小于$10^{-6}$的二次无理数。
:::

::: exercise exr:gkm-even {level=3}
几乎每一个数的数字中，偶数占多大比例？把这个比例写成乘积的$\log_2$，并利用公式$\Gamma(s + 1) = s \, \Gamma(s)$和$\frac{\Gamma(n + s)}{\Gamma(n)} n^{-s} \to 1$求出该乘积。
:::

::: exercise exr:gkm-bounded {level=3}
设$x$为无理数且$M = \limsup a_n < \infty$。证明$\frac{1}{M + 2} \le \liminf_{q \to \infty} q^2 \min_p \lvert x - \frac pq \rvert \le \frac1M$。若$a_n \le M$对所有$n \ge 1$成立，则$\lvert x - \frac pq \rvert \ge \frac{1}{(M + 2) q^2}$对所有分数成立。
:::

::: exercise exr:gkm-log {level=3}
证明：对于几乎每一个$x$，都存在无穷多个形如$\lvert x - \frac pq \rvert < \frac{1}{q^2 \log q}$的分数。从@thm:gkm-borel-bernstein和@thm:gkm-levy出发，不使用@thm:gkm-khinchin-approx。
:::

::: exercise exr:gkm-monotone {level=3}
设$P$为@eq:gkm-operator的归一化算子。证明若$f$不减小，则$Pf$不增加。从而对每个$t$，$m \{ G^n x < t \} - \log_2(1 + t)$具有符号$(-1)^{n+1}$或为$0$。
:::

::: exercise exr:gkm-largest {level=4 source=iosifescukraaikamp2002}
设$L_n$为前$n$个数字中的最大值。证明对每个$s > 0$都有$\mu \{ x : L_n(x) \le \frac{s n}{\log 2} \} \to e^{-1/s}$。提示：将$1, \dots, n$分成$k$个带间隔的块，并使用@lem:gkm-contraction。
:::

::: exercise exr:gkm-nearest {level=4 source=nakada1981}
设$T : [0, \frac12] \to [0, \frac12]$，$T0 = 0$，把$x$映射为$\frac1x$到最近整数的距离。证明$T$保持密度为以下形式的概率分布
$$ \frac{1}{\log \varphi} \Big( \frac{1}{\varphi + x} + \frac{1}{\varphi^2 - x} \Big) , \qquad \varphi = \frac{1 + \sqrt 5}{2} . $$
:::

::: exercise exr:gkm-cube-root {level=2 compute=true}
计算$\sqrt[3]{2}$的数字，使其前$10^4$位小数确定。比较数字$1$到$5$的份额、几何平均值$\frac1n \log q_n$以及每位小数的位数与第6.5节的内容。
:::

::: exercise exr:gkm-lean {level=2 lean=true}
设 $a : \mathbb{N} \to \mathbb{Z}$，并由 @eq:gkm-recurrence定义 $p_n$ 和 $q_n$，从 $p_{-1} = 1$、$q_{-1} = 0$、$p_0 = 0$、$q_0 = 1$出发。在 Lean 中使用 Mathlib 证明 $p_{n-1} q_n - p_n q_{n-1} = (-1)^n$。
:::

## 谈谈它

一位朋友计算了一个新常数的连分数，精确到百万位。几何平均值是$2.6855$，朋友说：“因此这个常数符合高斯定律。” 这个计算表明了什么？
