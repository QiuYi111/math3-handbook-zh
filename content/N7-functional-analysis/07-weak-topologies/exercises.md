---
title: 练习
---

::: exercise exr:wtop-unit-vectors {level=1}
设$e_n$为单位向量。@prop:wtop-orthonormal表明$e_n \rightharpoonup 0$在$\ell^2$中。

1. 设 $1 < p < \infty$。证明 $e_n \rightharpoonup 0$ 在 $\ell^p$ 中，满足 @thm:bop-dual-ellp。
2. 证明$e_n \rightharpoonup 0$在$c_0$中成立，其中$c_0^* = \ell^1$（@sec:bop-dual）。
3. 证明$(e_n)$在$\ell^1$中不弱收敛。利用由$b = (1, -1, 1, -1, \ldots)$给出、来自$\ell^\infty = (\ell^1)^*$（@thm:bop-dual-ell1）的泛函。
:::

::: exercise exr:wtop-operators {level=1}
设$X$和$Y$为赋范空间，并设$T \in B(X, Y)$。

1. 证明$T$从赋予弱拓扑的$X$到赋予弱拓扑的$Y$是连续的。求$Y$中基本集$U(T x_0; g_1, \dots, g_n; \varepsilon)$的原像。
2. 由此推出$x_n \rightharpoonup x$可推出$T x_n \rightharpoonup T x$。
3. 设$T x = (x_2, x_3, \ldots)$在$\ell^2$上。若$x \in \ell^2$，求$T^n x$的弱极限；再求$T^n e_{n+1}$的弱极限。
:::

::: exercise exr:wtop-dirac-sequence {level=1}
在$C[0, 1]^*$中讨论，即$[0, 1]$上带符号Radon测度的空间（@thm:rmk-dual）。

1. 设$u$满足$|u(x) - u(y)| \le L |x - y|$。证明$|\delta_{1/n}(u) - \delta_0(u)| \le L/n$。对$u(x) = \sqrt{x}$，求$\delta_{1/n}(u) - \delta_0(u)$。所以$\delta_{1/n} \to \delta_0$是弱*收敛，但没有共同的收敛速度。
2. 设$\eta_n = n (\delta_{1/n} - \delta_0)$。证明对每个$u \in C^1[0, 1]$，有$\eta_n(u) \to u'(0)$；且$(\eta_n)$在$C[0, 1]^*$中不弱*收敛。
3. 设$\mu_n = \frac1n \sum_{j=1}^n \delta_{j/n}$，其中$\lambda$为$[0, 1]$上的勒贝格测度。证明$\lVert \mu_n - \lambda \rVert = 2$，尽管$\mu_n \to \lambda$是弱*收敛。
:::

::: exercise exr:wtop-plane-balls {level=1}
画出$\mathbb{R}^2$上关于范数$\lVert \cdot \rVert_1$、$\lVert \cdot \rVert_2$和$\lVert \cdot \rVert_\infty$的闭单位球，并求出它们的极点。在每种情形下，验证该单位球是其极点的凸包。
:::

::: exercise exr:wtop-norms {level=2}
1. 设$H$为希尔伯特空间，并设$x_n \rightharpoonup x$和$\lVert x_n \rVert \to \lVert x \rVert$在$H$中。证明$\lVert x_n - x \rVert \to 0$。用内积展开$\lVert x_n - x \rVert^2$。
2. 在$\ell^2$中，令$x_n = e_1 + t_n e_n$，其中$t_n$为实数。求$(t_n)$满足$x_n \rightharpoonup e_1$、$\lVert x_n \rVert \to 1$和$\lVert x_n - e_1 \rVert \to 0$的条件。与第一部分比较。
3. 在$c_0$中，证明$x_n = e_1 + e_n$弱收敛于$e_1$，且对$n \ge 2$，有$\lVert x_n \rVert = \lVert e_1 \rVert = 1$；但$x_n$不按范数收敛于$e_1$。
:::

::: exercise exr:wtop-ball-c {level=2}
设$c$为带有上确界范数的收敛实序列空间。

1. 证明$\overline{B}_c$的极点是满足$x_k \in \{ -1, 1 \}$（对每个$k$）且从某个下标起为常数的序列$x$。由此可得，$c$与$c_0$不同距同构，尽管这两个空间同构（@prop:bsp-c-c0）。
2. 求$\overline{B}_{\ell^\infty}$的极点。
3. 证明$\overline{B}_{\ell^1}$的极点是向量$\pm e_n$。证明$\overline{B}_{\ell^1}$是其凸包在范数下的闭包，并与$\ell^1 = c_0^*$中的@thm:wtop-krein-milman比较。
:::

::: exercise exr:wtop-not-norm {level=2}
设$\nu_n$是定义在$[0, 1]$上的测度，其密度为$\sin(2 \pi n x)$，因此对$u \in C[0, 1]$有$\nu_n(u) = \int_0^1 u(x) \sin(2 \pi n x) \, dx$。

1. 证明对每个$u \in C^1[0, 1]$，有$\nu_n(u) \to 0$。用分部积分。
2. 证明$\lVert \nu_n \rVert = \int_0^1 |\sin(2 \pi n x)| \, dx = \frac{2}{\pi}$，其中用到@prop:radn-density-parts。
3. 由此推出$\nu_n \to 0$在$C[0, 1]^*$中弱*收敛，且$(\nu_n)$不按范数收敛。
:::

::: exercise exr:wtop-sphere-l2 {level=2}
设$S$为该空间的单位球面。

1. 证明@prop:wtop-sphere-dense。先证明$\overline{B}_X$是弱闭的，其中用到@thm:hahn-norming。对$\lVert x_0 \rVert < 1$和基本集$U = U(x_0; f_1, \dots, f_n; \varepsilon)$，取$y \ne 0$，使对每个$i$有$f_i(y) = 0$，并考察$\lVert x_0 + t y \rVert$对$t > 0$的变化。
2. 在$\ell^2$中，令$\lVert x \rVert < 1$。用$\lVert x + t_n e_n \rVert = 1$求出$t_n > 0$，并证明$x + t_n e_n \rightharpoonup x$。因此，球内每一点都是$S$中一个序列的弱极限。
3. 在$\ell^1$中，设$x_n \in S$且$x_n \rightharpoonup x$。利用第7.2节的舒尔定理证明$\lVert x \rVert = 1$。与第1部分比较。这对序列与弱闭包说明了什么？
:::

::: exercise exr:wtop-direct-nearest {level=2}
1. 在$\mathbb{R}^2$上关于$\lVert \cdot \rVert_\infty$，求直线$x_1 = 1$上所有与$0$最近的点。所以，最近点不一定唯一。
2. 在$L^1[0, 1]$中，令$A = \{ f : \int_0^1 t f(t) \, dt = 1 \}$。证明$A$是闭的且为凸集，从$0$到$A$的距离为$1$，且$A$中没有范数为$1$的点。
3. 在$\ell^1$中，令$A = \{ x : \sum_k (1 - 2^{-k}) x_k = 1 \}$。再次证明从$0$到$A$的距离为$1$，且该距离不能达到。比较第2部分与第3部分，并与@prop:wtop-direct-method和@prop:refl-no-nearest比较。
:::

::: exercise exr:wtop-mazur {level=3}
1. 由第1部分推出@thm:wtop-mazur的第2部分。先证明$\overline{\operatorname{conv}} \{ x_n, x_{n+1}, \ldots \}$是弱闭的，且对$m \ge n$，它包含$x_m$。
2. 设$u_n \in C[0, 1]$有共同的界，且对每个$t$，有$u_n(t) \to 0$。证明$u_n \rightharpoonup 0$，其中用到@thm:rmk-dual以及关于$|\nu|$的控制收敛定理。
3. 设$u_n$的图像在$[\frac{1}{n+1}, \frac1n]$上是高为$1$的帐篷形，在别处为$0$。求$u_n$的凸组合，使其按范数收敛到$0$，正如@thm:wtop-mazur第2部分所保证的那样。
4. 设$\varphi \colon X \to (-\infty, \infty]$是凸函数，且每个集合$\{ \varphi \le c \}$（其中$c \in \mathbb{R}$）都在范数下是闭的。证明$x_n \rightharpoonup x$可推出$\varphi(x) \le \liminf_n \varphi(x_n)$。将此应用于$\ell^2$上的$\varphi(x) = \sum_k k x_k^2$：证明$\varphi$是其部分和的上确界，所以每个集合$\{ \varphi \le c \}$是闭的；并证明$\varphi$在$0$处不连续，其中$x_n = e_n / \sqrt{n}$。由此推出：$x_n \rightharpoonup x$和$\varphi(x_n) \le C$可推出$\varphi(x) \le C$。
:::

::: exercise exr:wtop-polar-compact {level=3}
1. 设$X$为赋范空间，设$U$是$0$的范数邻域，且满足$\{ \lVert x \rVert < r \} \subseteq U$。证明$U^\circ \subseteq \frac1r \overline{B}_{X^*}$，并证明$U^\circ$是弱*闭的，由此推出它是弱*紧的。
2. 设$X$为巴拿赫空间，设$C \subseteq X^*$是弱*紧的。证明$C$有界。将@thm:baire-uniform-boundedness应用于泛函$f \in C$，并利用：对每个$x$，$f \mapsto f(x)$在$C$上连续。
3. 设$X$是无限维的，且设$x_1, \dots, x_n \in X$。证明$\{ x_1, \dots, x_n \}$的极集包含一个不同于$\{ 0 \}$的子空间，因此它不弱*紧。
4. 设$X$为巴拿赫空间。证明$\overline{B}_{X^*}$是弱紧的，当且仅当$X$是自反的，其中用到@thm:wtop-reflexive-ball和@thm:refl-dual-reflexive。
:::

::: exercise exr:wtop-sequential {level=3}
证明@prop:wtop-sequential。

1. 证明$d$是$\overline{B}_{X^*}$上的一个度量。对于$d(f, g) = 0 \Rightarrow f = g$，利用$x_k$在$\overline{B}_X$中稠密。
2. 证明从赋予弱*拓扑的$\overline{B}_{X^*}$到赋予度量$d$的$\overline{B}_{X^*}$的恒等映射是连续的。由此利用@thm:tcpt-homeomorphism推出第1部分。
3. 由@thm:cpt-sequential-equivalence推导出第2部分。
:::

::: exercise exr:wtop-minkowski {level=3}
1. 设$A$是$\mathbb{R}^n$的一个紧凸子集。对$n$归纳，证明$A$是$\operatorname{ext} A$的凸包，不需要取闭包。对$A$的一个边界点$p$，取点$q_j \notin A$满足$q_j \to p$，并对每个$q_j$用范数为$1$的泛函将它与$A$分离（@thm:hahn-separation-strict）。取这些泛函的某个子列的极限$\psi$。于是$\psi(p) = \max_A \psi$，且$A_\psi = \{ a \in A : \psi(a) = \psi(p) \}$位于一个超平面上。对内部点，用过该点的直线。
2. 在$\mathbb{R}^3$中，设$A$是圆$(x - 1)^2 + y^2 = 1$、$z = 0$以及从$(0, 0, -1)$到$(0, 0, 1)$的线段的凸包。证明$\operatorname{ext} A$不是闭集。
3. 设$A$是$X$中带弱拓扑的紧凸集，或$X^*$中带弱*拓扑的紧凸集。设$F \subseteq A$为闭集，令$A$为$\operatorname{conv} F$的闭包。证明米尔曼逆定理：$\operatorname{ext} A \subseteq F$。对$u \in \operatorname{ext} A \setminus F$，取$0$的闭凸邻域$V$满足$u \notin F + V$，并用有限多个满足$x_i \in F$的集合$x_i + V$覆盖$F$。证明$A$是紧凸集$A_i$的凸包，它们是$\operatorname{conv}(F \cap (x_i + V))$的闭包。
:::

::: exercise exr:wtop-not-metrizable {level=3}
设$X$为无限维的赋范空间。证明$X$的弱拓扑不可度量化。

1. 设$f, f_1, \dots, f_n \in X^*$，且设$f = 0$在$f_i$的核的交集上成立。证明$f$是$f_i$的线性组合。
2. 假设一个度量给出弱拓扑。每个以$0$为心、半径为$\frac1m$的球包含一个基本集$U(0; f_{m, 1}, \dots, f_{m, k_m}; \varepsilon_m)$。证明每个$f \in X^*$都是$f_{m, i}$的线性组合。
3. 所以$X^*$是可数多个有限维子空间的并。用@prop:bop-dual-complete和@thm:baire-category证明这是错的。
:::

::: exercise exr:wtop-alaoglu-1940 {level=4 source=alaoglu1940}
阿劳古于1940年证明了@thm:wtop-alaoglu。用超滤子重新证明它，不用蒂科诺夫定理。

1. 设$\mathcal{U}$是定义在$\overline{B}_{X^*}$上的超滤子，且设$x \in X$。证明$\mathcal{U}$在$h \mapsto h(x)$下的像恰好收敛于$[-\lVert x \rVert, \lVert x \rVert]$中的一个点，且满足@prop:fil-image-ultrafilter与@thm:fil-compact-ultrafilters。称该点为$f(x)$。
2. 证明$f$关于$\lVert f \rVert \le 1$是线性的。对于$\varepsilon > 0$，找出一个$g \in \overline{B}_{X^*}$，使其满足$|g(z) - f(z)| < \varepsilon$，对$z = x$、$y$和$x + y$成立。
3. 证明 $\mathcal{U}$ 在弱星拓扑下收敛于 $f$，并推导出 @thm:wtop-alaoglu。
:::

::: exercise exr:wtop-de-branges-1959 {level=4 source=debranges1959}
兰兰的方法用于求一个不分离点的代数的闭包。设$K$为紧豪斯多夫空间，设$\mathcal{A}$为$C(K)$的一个子代数，且包含常数函数，设$u \in C(K)$满足对所有$s, t$有$u(s) = u(t)$，且对每个$h \in \mathcal{A}$有$h(s) = h(t)$。

1. 设$W$为@thm:wtop-de-branges的证明中的集合，设$\mu$是$W$的一个极点，且不等于$0$。证明$|\mu|$位于一个集合$P$上，在该集合上每个$h \in \mathcal{A}$都取常值，并由此推出$\int u \, d\mu = 0$。
2. 用@thm:wtop-krein-milman证明：对每个$\nu \in W$，都有$\int u \, d\nu = 0$。
3. 推出$u$属于$\mathcal{A}$的闭包，并描述$\mathcal{A}$的闭包。证明这再次得到@thm:wtop-de-branges。
:::

::: exercise exr:wtop-empirical-compute {level=2 compute=true}
使用@alg:wtop-empirical与$x_0 = 0$。

1. 对于$\theta = \sqrt2$，计算$c_1, \dots, c_5$在$n = 10^2$、$10^3$和$10^4$处的值，并与上界@eq:wtop-geometric进行比较。
2. 对含$\sin(2 \pi k x)$的和，同样的界也成立。推出经验测度的每个弱*极限都是勒贝格测度，并且对圆上的三角多项式有@thm:sw-stone-weierstrass。
3. 对$\theta = \frac25$和$n = 10^3$，计算$c_1, \dots, c_5$。在这种情况下，求经验测度的弱*极限。
:::

::: exercise exr:wtop-lean {level=2 lean=true}
在 Lean 中用 Mathlib，设`E`为实赋范空间。证明其对偶空间的闭单位球在弱*拓扑中是紧的，如同@thm:wtop-alaoglu中的证明。使用`WeakDual.isCompact_closedBall (𝕜 := ℝ) 0 1`。
:::
