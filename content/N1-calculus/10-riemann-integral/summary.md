---
title: 本章小结
---

- $[a, b]$的一个划分$P$把它切成若干部分。在每一部分上，有界函数$f$的下确界$m_k$和上确界$M_k$分别给出下和$L(f, P) = \sum m_k \Delta x_k$与上和$U(f, P) = \sum M_k \Delta x_k$（@def:lower-sum，@def:upper-sum）。
- 加细会提高下和、降低上和（@lem:ri-refinement），所以任意一个下和都不超过任意一个上和，这也适用于两个不同的划分（@lem:ri-lower-upper）。
- 下积分$L(f)$是所有下和的上确界，上积分$U(f)$是所有上和的下确界。当它们相等时，函数是黎曼可积的，共同的值就是积分$\int_a^b f$（@def:riemann-integrable，@def:riemann-integral）。
- 黎曼准则：$f$可积当且仅当对于每个$\varepsilon > 0$，都存在一个划分，使$U(f, P) - L(f, P) < \varepsilon$（@thm:riemann-criterion）。当划分等分时，由$\tfrac1n$的间隔可推出$\int_0^1 x^2 \, dx = \tfrac13$。
- 单调函数（@thm:monotone-integrable）和连续函数（@thm:continuous-integrable）都可积。第一个证明采用裂项相消法，第二个证明利用一致连续性。
- 积分是线性的，对区间可加，并保持顺序；且$|f|$可积，并满足$|\int f| \le \int |f|$（@thm:integral-properties）。按照方向约定，对$a$的任意顺序，$\int_a^b = \int_a^c + \int_c^b$、$b$和$c$都成立。
- 连续函数在某一点取到其平均值$\frac{1}{b - a} \int_a^b f$（@prop:mean-value-integral）。若连续函数$f \ge 0$有正值，则其积分为正。
- 任意标签的黎曼和$S(f, P, t) = \sum f(t_k) \Delta x_k$在网格趋于 0 时趋于积分（@thm:riemann-sums-converge）。因此，像$\sum_{k=1}^{n} k^2/n^3$这样的和的极限就是积分。
- 狄利克雷函数是有界的，但不可积（@prop:ri-dirichlet）。有界函数可积当且仅当它的间断点构成一个测度为零的集合（@rem:ri-lebesgue）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L(f, P)$ | 有界函数$f$关于划分$P$的下和$L(f, P)$；只写$f$时，表示下积分$L(f)$，即所有下和的上确界 | @sec:ri-darboux |
| $U(f, P)$ | 有界函数$f$关于划分$P$的上和$U(f, P)$；只写$f$时，表示上积分$U(f)$，即所有上和的下确界 | @sec:ri-darboux |
| $\int_{a}^{b} f$ | $f$从$a$到$b$的黎曼积分，也写作$\int_a^b f(x) \, dx$ | @sec:ri-definition |
| $S(f, P, t)$ | $f$关于带标签$t$的划分$P$的黎曼和 | @sec:ri-riemann-sums |
| $\operatorname{mesh}(P)$ | 划分的网格，即划分中各段的最大宽度 | @sec:ri-riemann-sums |
