---
title: 练习
---

$C$是康托三分集，而在$C$的练习中，我们有$s = \log 2 / \log 3$。

::: exercise exr:hcov-omega {level=1}
由@eq:hcov-omega计算$\omega_n$，其中$n = 1, \dots, 5$，使用$\Gamma(\frac12) = \sqrt\pi$和$\Gamma(x + 1) = x \Gamma(x)$。证明$\omega_{n+2} = \frac{2\pi}{n+2} \, \omega_n$。
:::

::: exercise exr:hcov-polygon {level=1}
设$P \subset \mathbb{R}^2$是一个闭多边形连同它的内部，面积为$a > 0$，各边总长为$\ell$。求$\mathcal{H}^s(\partial P)$和$\mathcal{H}^s(P)$，其中$s = 1$，$s = 2$。
:::

::: exercise exr:hcov-reuleaux-ratio {level=1}
1. 具有相同直径的鲁尔克斯三角形的面积占圆盘面积的百分之几？
2. 比较两条边界曲线的长度。
:::

::: exercise exr:hcov-half-disc {level=1}
设$H = \{ (x, y) : x^2 + y^2 \le 1, \ y \ge 0 \}$。求$H$沿$(1, 0)$和$(0, 1)$方向的施泰纳对称化图形，以及它们的面积和直径。
:::

::: exercise exr:hcov-besicovitch-line {level=2}
设$A \subset \mathbb{R}$为有限集，且$A$中的每个点都是一个闭区间的中心。

1. 选取尽可能少的这些区间，使得它们仍覆盖$A$。证明没有一点同时属于其中三个区间。
2. 由此得出，两个不相交的区间族就够了。
3. 找一个含两个点的例子，说明一个族不够。
:::

::: exercise exr:hcov-unbounded {level=2}
设$A = \{ 1, 2, 3, \dots \}$，设$\mathcal{F}$为满足$k \in A$的区间$[0, 2k]$组成的族。

1. 证明$\mathcal{F}$中任何有限个不相交区间族都不能覆盖$A$。
2. 如果$A$有界而半径无界，@thm:hcov-besicovitch还成立吗？
:::

::: exercise exr:hcov-jung {level=2}
设$A \subset \mathbb{R}^n$是直径为$1$的集合，凸或不凸都行。我们证明$A$位于一个半径为$\sqrt{n / (2n + 2)}$的闭球内。设$K$为$A$的闭包。

1. 证明存在包含$K$的闭球，使其半径$\varrho$最小。把球心平移到$0$。
2. 证明$0$是$\sum_{i=1}^m \lambda_i x_i$的凸组合，其中$x_i \in K$，$|x_i| = \varrho$，$m \le n + 1$。
3. 计算 $\sum_i \lambda_i |x_i - x_k|^2$ 并得出结论。
4. 证明这个半径是最好的。
:::

::: exercise exr:hcov-isodiametric-equality {level=2}
设$K \subset \mathbb{R}^n$为紧致且凸的，满足$\operatorname{diam} K = 2$和$|K| = \omega_n$。我们证明$K$是一个球。

1. 假设$K^s$是关于$0$的闭单位球，方向为$e$。对$x \in e^\perp$，$|x| \le 1$，设$c(x)$为弦$K_x$的中点。证明$c(x) = c(-x)$。
2. 在条件$H(x) = \sqrt{1 - |x|^2}$下证明$2 |c(x) - c(z)| \, (H(x) + H(z)) \le |x - z|^2 + (H(x) - H(z))^2$，并由此得出$c$是常数。
3. 把@thm:hcov-isodiametric的证明中的$n$次对称化倒过来做。
:::

::: exercise exr:hcov-line-density {level=2}
设$L \subset \mathbb{R}^2$为一条直线，$\mu = \mathcal{H}^1 \llcorner L$。

1. 对每一个$x \in \mathbb{R}^2$和每一个$s \ge 0$，求$\Theta^s(\mu, x)$。
2. 设$x$到直线$L$的距离为$a > 0$。对哪些$r$，有$\mu(\overline{B}(x, r)) > \frac12 \cdot 2r$？
:::

::: exercise exr:hcov-different-densities {level=2}
设$\mu = \mathcal{H}^s \llcorner C$。证明对每个$x \in C$都有$\Theta_*^s(\mu, x) < \Theta^{*s}(\mu, x)$。先考虑构造中区间的端点。
:::

::: exercise exr:hcov-spherical-segment {level=2}
1. 直接从定义证明：对线段$E \subset \mathbb{R}^n$有$\mathcal{S}^1(E) = \mathcal{H}^1(E)$。
2. 设$V \subset \mathbb{R}^n$是维数为$m \ge 1$的线性子空间。证明对任意$A \subset V$都有$\mathcal{S}^m(A) = \mathcal{H}^m(A)$。
:::

::: exercise exr:hcov-lost-mass {level=2}
1. 在$\Omega = (0, 1)$上，设$\mu_j$具有密度$j \, 1_{(0, 1/j)}$。求$\Omega$中的弱星极限。在$\mathbb{R}$中的极限是什么？
2. 设$\mu_j \to \mu$是开集$\Omega$上取值于$[0, \infty)$的弱*收敛 Radon 测度。假设对每个$\varepsilon > 0$，存在紧集$K \subset \Omega$，使得对一切$j$都有$\mu_j(\Omega \setminus K) \le \varepsilon$。证明$\mu_j(\Omega) \to \mu(\Omega)$。
:::

::: exercise exr:hcov-greedy-random {level=2 compute=true}
1. 在中心位于单位正方形内、半径在$0$和$0.1$之间的$m$个随机圆盘上运行@alg:hcov-greedy，分别取$m = 100$、$1000$和$10000$。你需要多少个族？
2. 第1步先放最小的圆盘，再取$j = 1, \dots, m$中半径为$3^{-j}$、圆心为$(3^{-j}, 0)$的圆盘。比较两种顺序。
:::

::: exercise exr:hcov-counting {level=2}
设$\lambda$为勒贝格测度，$\kappa$为$\mathbb{R}$上博雷尔集构成的计数测度。

1. 证明由$\kappa(B) = 0$可以推出$\lambda(B) = 0$。
2. 证明不存在贝尔函数$f \ge 0$满足$\lambda(B) = \int_B f \, d\kappa$对所有$B$成立。
3. $\kappa$违背了@thm:radn-radon-nikodym和@thm:hcov-differentiation中的哪一条假设？
:::

::: exercise exr:hcov-cantor-densities {level=3}
设$\mu = \mathcal{H}^s \llcorner C$，于是由@ex:hcov-cantor-value得到$\mu(C) = \omega_s 2^{-s}$。

1. 证明对每个$x \in C$都有$\Theta^{*s}(\mu, x) \ge 2^{-s} = 0.6458$，且在$x = 0$处取等号。
2. 证明对每一个$x \in C$都成立$\Theta^{*s}(\mu, x) \le (\frac34)^s = 0.8340$。
3. 证明第2部分中，对$\mu$-几乎处处$x$取等号。
4. @thm:hcov-density-comparison给出了$\mu(C)$和$\mathcal{H}^s(C)$之间的哪些界？这两个数在这里相等。两个常数都是$1$吗？
:::

::: exercise exr:hcov-cubes {level=3}
设 $Q(x, r) = x + [-r, r]^n$，设 $\mu$ 和 $\nu$ 为开集 $\Omega \subset \mathbb{R}^n$ 上的 Radon 测度。

1. 证明对于立方体$Q(x, r)$，@thm:hcov-besicovitch成立，常数$9^n$不变。
2. 证明$\lim_{r \to 0} \nu(Q(x, r)) / \mu(Q(x, r)) = D_\mu \nu(x)$对$\mu$-几乎处处$x$成立。
:::

::: exercise exr:hcov-lean {level=3 lean=true}
在Mathlib中，测度`μH[d]`没有常数，类型`Fin 2 → ℝ`具有距离$\max_i |x_i - y_i|$。

1. 用 Lean 证明在该类型上`μH[2]`就是体积。为什么没有出现因子？
2. 用 Lean 证明@eq:hcov-omega对公式$\omega_2 2^{-2} = \frac\pi4$成立。
:::

::: exercise exr:hcov-many-balls {level=4 source=furediloeb1994}
假设@thm:hcov-besicovitch的第1部分在$\mathbb{R}^n$中成立，常数为$N(n)$。我们证明$N(n) \ge (2/\sqrt3)^n$。设$P$是单位球面上彼此距离大于$1$的一组点，点数尽可能多。

1. 证明$N(n) \ge \kappa$，其中$\kappa$是$P$中点的个数。考察以$P$中各点为中心的闭单位球。
2. 证明球面上每一点，从$0$观察时，都与某个$p \in P$成至多$60$度的角。
3. 证明单位球中在$p$周围$60$度圆锥内的部分位于半径为$\frac{\sqrt3}2$的球内，并得出结论。
:::

## 讨论

1. 你用小块来量一个国家的面积。如果只数小块的个数，你选哪种形状？如果只数直径，又选哪种形状？
2. 贝西科维奇定理对圆心不在$A$中的球不成立。本章中我们哪里需要用到圆心未知的球？
3. 一个测度序列在取极限时失去了它的振荡。除了极限，你还可以保存什么来记住它？

项目：编写一个程序，像@fig:hcov-fill那样一轮一轮地用互不相交的圆盘填充你选的图形。每轮之后剩下面积的哪一部分？把它和$1 - \frac\pi4$比较，并试着用六边形代替正方形。
