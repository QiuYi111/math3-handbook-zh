---
title: 练习
---

::: exercise exr:argp-rouche-polynomials {level=1}
求函数$z^4 - 5z + 1$与$z^6 + 4z^2 - 1$在单位圆盘及环域$1 < |z| < 2$内的零点个数。
:::

::: exercise exr:argp-index-picture {level=1}
设$f(z) = (z - 1/2)(z + 2i/5)(z - 9/5)$，函数为@fig:argp-count。根据图示，当$w = 2$、$w = -0.3$和$w = 4$取值时，方程$f(z) = w$在单位圆盘内有多少个解。
:::

::: exercise exr:argp-residues {level=1}
求$f'/f$在$f(z) = \frac{(z - 1)^2 (z + i)}{(z^2 + 1)^3}$、在$f(z) = \frac{\sin z}{z^3}$和在$f(z) = \cos(\pi z)$时的极点与留数。
:::

::: exercise exr:argp-quintic {level=2}
证明$z^5 + 15z + 1$在$|z| < 1/2$中有一个零点，在$3/2 < |z| < 2$中有四个零点。
:::

::: exercise exr:argp-exp-power {level=2}
设 $n \ge 1$。证明方程 $e^{z} = 3 z^n$在单位圆盘内有 $n$个解，且这些解均为单根。
:::

::: exercise exr:argp-injective-entire {level=2}
设$f$是单射的整函数。

1. 使用@thm:argp-open-mapping证明$f(1/z)$在$0$处没有本质奇点。提示：比较$\mathbb{D}$与$\{ |z| > 1 \}$的像，并使用@thm:laur-casorati-weierstrass。
2. 推出$f$是多项式，并结合@prop:argp-univalent-derivative得出：当$a \ne 0$时，$f(z) = az + b$。
:::

::: exercise exr:argp-open-z2 {level=2}
1. 直接证明$z \mapsto z^2$将区域$D(0, r)$映射到$D(0, r^2)$，并将半圆盘$\{ |z| < 1, \operatorname{Re} z > 0 \}$映射到单位圆盘减去半直线$(-1, 0]$。
2. 设$a \ne 0$和$0 < r \le |a|$。证明$D(a, r)$的像包含$D(a^2, r(2|a| - r))$。
3. 证明$x \mapsto x^2$不是从$\mathbb{R}$到$\mathbb{R}$的开映射。证明@thm:argp-open-mapping时，哪一步没有实数情形下的对应步骤？
:::

::: exercise exr:argp-stable-cubic {level=2}
用@thm:argp-routh-hurwitz判断哪些多项式是稳定的：$z^3 + 4z^2 + 5z + 2$、$z^3 + z^2 + 4z + 30$和$z^4 + 2z^3 + 3z^2 + 2z + 1$。对第二个多项式，从$p(iy)$的辐角变化求出@prop:argp-imaginary-axis的$L$和$R$。
:::

::: exercise exr:argp-one-root {level=2}
设 $\lambda > 1$。证明 $z e^{\lambda - z} = 1$在单位圆盘内有且仅有一个解，且该解为实数且为正数。
:::

::: exercise exr:argp-principle-direct {level=3}
不借助留数定理，证明@eq:argp-inside对圆$\gamma = C(c, r)$成立。在圆盘$D(c, r')$上（$r' > r$），把$f = g \prod_j (z - a_j) / \prod_k (z - b_k)$写成$g$全纯且无零点的形式，并使用@eq:argp-log-rules和@thm:cint-cauchy-disc。
:::

::: exercise exr:argp-rouche-symmetric {level=3}
设$f$、$g$、$U$和$\Gamma$如@thm:argp-rouche所述，但仅假设
$$ |f(z) - g(z)| < |f(z)| + |g(z)| \qquad \text{for all } z \in \Gamma^* . $$
证明@thm:argp-rouche的结论仍然成立。提示：证明$\Gamma^*$上的$g/f$不取$(-\infty, 0]$中的任何值，并使用对数函数的主支。
:::

::: exercise exr:argp-open-minimum {level=3}
不使用辐角原理证明@thm:argp-open-mapping。设$f$在$\bar D(a, r)$附近全纯且为非常数，在$C(a, r)$上有$f(z) \ne f(a)$，并设$\delta = \frac12 \min_{C(a, r)} |f - f(a)|$。对$|w - f(a)| < \delta$，把@cor:cif-minimum-modulus应用于$D(a, r)$上的$f - w$，以证明$f - w$在$D(a, r)$内有零点。
:::

::: exercise exr:argp-hurwitz-integral {level=3}
不使用鲁歇定理，证明@thm:argp-hurwitz的第1部分。证明$f_n'/f_n \to f'/f$在$C(a, r)$上一致成立，且有@thm:cif-weierstrass，并由此推出：整数序列$\frac{1}{2\pi i} \oint_{C(a, r)} f_n'/f_n \, dz$的极限等于$f$的零点个数。
:::

::: exercise exr:argp-szego {level=4 source=szego1924}
设 $s_n(w) = \sum_{k = 0}^{n} w^k/k!$。

1. 设 $|z| > 1$。证明当$n \to \infty$时，$\frac{n!}{(nz)^n} s_n(nz) \to \frac{1}{1 - 1/z}$在$|z| > 1$上局部一致成立。提示：从最后一项开始写这个和式，并使用控制收敛定理。
2. 设 $|z| < 1$。证明 $\frac{n!}{(nz)^n} \big( e^{nz} - s_n(nz) \big) \to \frac{z}{1 - z}$，在 $|z| < 1$上局部一致成立。
3. 利用斯特林公式证明$\big| (nz)^n / (n! \, e^{nz}) \big|^{1/n} \to |z e^{1 - z}|$。
4. 设$K$是一个避开圆$|z| = 1$和曲线$|z e^{1 - z}| = 1$、$|z| \le 1$的紧集。推得当$n$充分大时，$s_n(nz)$在$K$内无零点。
:::

::: exercise exr:argp-delves-lyness {level=4 source=delveslyness1967}
设$f$在$D(0, R)$上全纯，其零点为$a_1, \dots, a_m$，位于$D(0, r)$内，不在$C(0, r)$上，且在$D(0, \rho)$内无其他零点，其中$r < \rho \le R$。

1. 设 $\omega = e^{2\pi i/N}$ 和 $|a| < r$。证明 $\frac{1}{N} \sum_{k = 0}^{N - 1} \frac{(r\omega^k)^{p + 1}}{r\omega^k - a} = \frac{a^p}{1 - (a/r)^N}$ 对于 $0 \le p < N$ 成立。
2. 把$z^{p} f'/f = \sum_j z^p/(z - a_j) + z^p h(z)$写成$h$在$D(0, \rho)$上全纯的形式。利用第1部分和@prop:cif-trapezoid-error，证明对每个$\rho' < \rho$，@eq:argp-trapezoid的误差至多是一个常数乘以$\max_j (|a_j|/r)^{N} + (r/\rho')^{N}$。
3. 说明：当$s_0$大于几个单位时，为什么德尔夫斯和莱因斯要细分圆盘，以及为什么他们要让圆周远离所有零点。
:::

::: exercise exr:argp-count-compute {level=2 compute=true}
设 $f(z) = e^{z} - 5z^2$。其模小于 $20$的零点为 $-0.3714$、$0.6053$、$4.7079$、$6.2633 \pm 8.1095 i$ 和 $7.2119 \pm 14.8012 i$。

1. 用@alg:argp-count的 Go 函数，对$n = 1$和$n = 4$所给的每条边的初始步数，统计$f$在方形区域$|\operatorname{Re} z|, |\operatorname{Im} z| < h$中分别当$h = 1$、$5$、$8$和$9$时的零点个数。
2. 去掉函数中的二分操作，再分别用 $n = 1$、$2$、$4$ 和 $8$ 重复计算。
3. 用@sec:argp-counting中关于对半规则的说明来解释结果。
:::

::: exercise exr:argp-lean {level=2 lean=true}
用Lean结合Mathlib证明：非常数的整函数$f \colon \mathbb{C} \to \mathbb{C}$的值域是开集。对`Set.univ`应用`AnalyticOnNhd.is_constant_or_isOpen`。
:::

::: lean exr:argp-lean
:::
