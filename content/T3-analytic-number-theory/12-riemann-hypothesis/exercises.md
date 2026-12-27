---
title: 练习
---

::: exercise exr:anrh-four-points {level=1}
设$\rho$为非平凡零点。在$\rho$、$\bar\rho$、$1 - \rho$和$1 - \bar\rho$中，有多少个不同的数？其中哪些高度相同？
:::

::: exercise exr:anrh-modulus {level=1}
证明：黎曼猜想成立，当且仅当对所有非平凡零点都有$|\rho| = |1 - \rho|$。
:::

::: exercise exr:anrh-robin-values {level=1}
计算$n = 5040$和$n = 10\,080$中@eq:anrh-robin的两边。其中一个数值是否推翻了该假设？
:::

::: exercise exr:anrh-sign-change {level=1}
设$Z(a) Z(b) < 0$，且$0 < a < b$。证明$\zeta$在某个满足$a < t < b$的$\frac12 + it$处有奇数阶零点。直线上哪些零点会被符号变化漏掉？
:::

::: exercise exr:anrh-lcm {level=2}
证明@cor:anrh-equivalents的第4部分与第2部分等价，即使误差项更弱也成立。
:::

::: exercise exr:anrh-liouville {level=2}
设$\lambda(n) = (-1)^{\Omega(n)}$，且$L(x) = \sum_{n \le x} \lambda(n)$。证明$L(x) = \sum_{d \le \sqrt x} M(x/d^2)$，并用$L$表示$M$。由此得出：黎曼猜想等价于对每个$\varepsilon > 0$都有$L(x) = O_\varepsilon(x^{1/2 + \varepsilon})$。
:::

::: exercise exr:anrh-hardy-interval {level=2}
用$[T, T + T^a]$代替$[T, 2T]$，重做@thm:anrh-hardy的证明。对哪些$a < 1$仍能得到零点？由此得到$N_0(T)$的什么下界？
:::

::: exercise exr:anrh-few-zeros {level=2}
设$0 < \delta < \frac12$。利用@lem:anrh-littlewood，对$\zeta$和@thm:anzf-mean-square证明$N(\frac12 + \delta, T) = O_\delta(T)$。不要使用@thm:anrh-density。
:::

::: exercise exr:anrh-density-exponent {level=2}
设$A \ge 2$和$B$为常数，且对$\frac12 \le \sigma \le 1$有$N(\sigma, T) = O(T^{A(1 - \sigma)} \log^B T)$。假设区域@eq:anzr-vinogradov-korobov成立。证明：对每个固定的$\theta$，只要$1 - \frac1A < \theta < 1$，就有@eq:anrh-hoheisel。$A = \frac{12}{5}$给出什么？
:::

::: exercise exr:anrh-lindelof-density {level=2}
假设林德勒夫猜想成立。在@thm:anrh-density的证明中取$X = T$。估计$f$在$\sigma = \frac12$和$\sigma = 1 + \frac{1}{\log T}$上的均方。均方的对数关于$\sigma$近乎是凸函数。概要证明密度猜想[@ingham1937]。
:::

::: exercise exr:anrh-least-prime {level=2}
假设广义黎曼猜想。由@cor:anxf-grh-progressions可知，存在一个绝对常数$C$，使得对$q \ge 2$每个与$q$互素的类，都包含一个素数$p \le C \varphi(q)^2 \log^4 q$。
:::

::: exercise exr:anrh-moments {level=3}
假设林德勒夫猜想成立。固定$\sigma > \frac12$和整数$k \ge 1$。证明
$$ \lim_{T \to \infty} \frac1T \int_1^T |\zeta(\sigma + it)|^{2k} \, dt = \sum_{n = 1}^\infty \frac{d_k(n)^2}{n^{2\sigma}} , $$
其中$d_k(n)$是将$n$写成$k$个因数有序乘积的方法数。从$\sum d_k(n) n^{-s} e^{-n/N}$和$N = T^{1/4}$开始。
:::

::: exercise exr:anrh-hardy-theta {level=3}
这是哈代证明其定理的方法。在$s = \frac12 + it$处令$H(t) = \pi^{-s/2} \Gamma(\frac s2) \zeta(s)$，并令$\omega(z) = \sum_{n \ge 1} e^{-\pi n^2 z}$。

1. 证明：对$|\alpha| < \frac\pi4$，有$\int_0^\infty H(t) \cosh(\alpha t) \, dt = 2\pi e^{i\alpha/2} \big( \frac12 + \omega(e^{2i\alpha}) \big) - 2\pi \cos\frac\alpha2$。
2. 证明$\frac12 + \omega(i + \delta) = \delta^{-1/2} \big( \omega(\frac{1}{4\delta}) - \omega(\frac1\delta) \big)$。当$\alpha \to \frac\pi4$时，所有导数会怎样？
3. 假设$H$在$t \ge T_0$上符号不变。求$\int_0^\infty H(t) \, t^{2n} \cosh\frac{\pi t}{4} \, dt$，并推出矛盾。
:::

::: exercise exr:anrh-log-zeta-sharp {level=3}
假设黎曼猜想，并设$\frac12 < \sigma < 1$。证明对$t \ge 2$有$\log \zeta(\sigma + it) = O_{\varepsilon, \sigma}\big( (\log t)^{2 - 2\sigma + \varepsilon} \big)$。
:::

::: exercise exr:anrh-argument {level=3}
假设黎曼猜想。按以下步骤证明对$t \ge 3$有$S(t) = O\big( \frac{\log t}{\log\log t} \big)$。设$y = \sqrt{\log t}$，$\sigma_1 = \frac12 + \frac{2}{\log y}$和$f(\sigma) = \sum_\rho \operatorname{Re} \frac{1}{s - \rho}$。

1. 将$-\frac{\zeta'}{\zeta}(s + w) \, \frac{y^{2w} - y^w}{w^2 \log y}$在$\operatorname{Re} w = 2$上积分，并将直线向左移动。求出关于$n \le y^2$的和，以及关于零点的和。
2. 证明$f(\sigma_1) = O(\log t)$，并对$\sigma \ge \sigma_1$给出$\frac{\zeta'}{\zeta}(s)$的界。
3. 从$\sigma = \frac12$到$\infty$积分。
:::

::: exercise exr:anrh-montgomery {level=4 source=montgomery1973}
1. 证明$\frac{4}{4 + u^2} = \int_{-\infty}^\infty e^{-2|v|} e^{iuv} \, dv$。由此可知，对$\alpha$中的$F(\alpha, T)$、@eq:anrh-pair是实数，且始终非负。
2. 阅读这篇论文。如果黎曼猜想成立，关于$|\alpha| < 1$的定理如何推出至少有三分之二的零点是单零点？
:::

::: exercise exr:anrh-compute {level=2 compute=true}
自行编写@alg:anrh-hardy-z和@alg:anrh-turing的程序。证明$N(200) = 79$、$N(300) = 138$和$N(1000) = 649$。$x_m$必须比$T$高多少？
:::

::: exercise exr:anrh-lean {level=2 lean=true}
Mathlib 将黎曼猜想表述为`RiemannHypothesis`。在 Lean 中证明：它推出$\zeta$的每个满足$0 < \operatorname{Re} s < 1$的零点，其实部都是$\frac12$。
:::

## 谈谈它

- 哪一个论据最让你信服：计算出的零点、哈代定理，还是$N(\sigma, T)$的界？
- 许多论文以“假设黎曼猜想”开头。如果这个假设是错误的，这样的定理又有什么价值？
- 项目：计算较大高度附近的空间间隔@eq:anrh-spacing，并将它们的直方图与@fig:anrh-spacing进行比较。
