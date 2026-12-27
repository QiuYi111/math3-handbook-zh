---
title: 首次应用
---

群 $\pi_1(S^1) \cong \mathbb{Z}$ 以及同态诱导的规则已经解决了好几个老问题。本节证明圆盘不能收缩到它的边界上，平面上的 Brouwer 不动点定理，以及代数基本定理。它还证明$S^n$在$n \ge 2$时是单连通的，从而把平面和空间区分开，并证明$S^2$的 Borsuk–Ulam 定理。

## 不能收缩

::: corollary cor:fgrp-no-retraction (圆盘不能收缩到边界上)
不存在从$D^2$到其边界圆$S^1$的收缩映射。
:::

::: proof
设$i \colon S^1 \to D^2$为包含映射，并假设$r \colon D^2 \to S^1$是收缩映射。那么由@sec:fgrp-functor，在$\pi_1(S^1, (1, 0)) \cong \mathbb{Z}$上有$r_* i_* = \mathrm{id}$。但$i_*$映到$\pi_1(D^2, (1, 0))$，而由@ex:fgrp-convex可知它是平凡群。所以$r_* i_*$是平凡群，而$\mathbb{Z}$不是平凡群。
:::

这解决了前几卷中的三个待证命题。G1 在蒂泽定理（@thm:ury-tietze）之后指出，恒等映射$S^1$无法延拓为从$D^2$到$S^1$的映射。F6 指出包含映射$S^1 \to D^2$是$\mathsf{Top}$的单项态射（单态射），但它不能分裂。第一章指出$S^1$不是$D^2$的收缩。由@prop:htpy-nullhomotopic-extends可知，恒等映射$S^1$不是零同伦的，这一点@thm:fgrp-circle也已说明。

## 不动点

::: theorem thm:fgrp-brouwer (平面上的 Brouwer 不动点定理) {lean="none: the proof needs the retraction of the disc onto its boundary along rays, and it is long"}
每个映射$g \colon D^2 \to D^2$都有一个不动点，即一点$x$满足$g(x) = x$。
:::

::: proof
假设对所有$x$都有$g(x) \ne x$。对$x \in D^2$，令$u(x) = (x - g(x)) / |x - g(x)|$，并令$r(x)$为从$g(x)$出发经过$x$的射线离开圆盘的点（@fig:fgrp-brouwer）。于是$r(x) = x + \lambda u(x)$，其中$\lambda \ge 0$满足$|x + \lambda u(x)|^2 = 1$，即$\lambda^2 + 2 \lambda \, x \cdot u(x) + |x|^2 - 1 = 0$。由于$|x| \le 1$，这个二次方程的根是
$$ \lambda(x) = -x \cdot u(x) + \sqrt{(x \cdot u(x))^2 + 1 - |x|^2} \ \ge 0 , $$
这连续依赖于$x$。所以$r \colon D^2 \to S^1$是连续的。令$|x| = 1$。则$x \cdot (x - g(x)) = 1 - x \cdot g(x) \ge 0$，因为$|g(x)| \le 1$，所以$x \cdot u(x) \ge 0$且$\lambda(x) = 0$。于是$r(x) = x$在$S^1$上成立，且$r$是一个收缩，这与@cor:fgrp-no-retraction矛盾。
:::

::: figure fig:fgrp-brouwer {fig=g5-fgrp-brouwer width=0.6}
由一个没有不动点的圆盘映射$g$所构造的收缩。从$g(x)$出发经过$x$的射线与边界圆相交于$r(x)$。圆上的点$y$是其自身的像$r(y)$，所以$r$会将圆盘收缩到圆上。
:::

定理对每个与$D^2$同胚的空间都成立。对于正方形$Q = [-1, 1]^2$，记$\mu(x) = \max(|x_1|, |x_2|)$，并对$x \ne 0$令$\varphi(x) = (|x| / \mu(x)) \, x$，其中$\varphi(0) = 0$。则$\varphi$把$D^2$映满$Q$，其逆映射为$\psi(y) = (\mu(y) / |y|) \, y$。两个映射在$0$处都连续，因为$|\varphi(x)| \le \sqrt{2} \, |x|$且$|\psi(y)| \le |y|$。对映射$g \colon Q \to Q$，$D^2$的映射$\psi \circ g \circ \varphi$有不н动点$x$，于是$\varphi(x)$是$g$的不动点。搅动一杯咖啡，等它平静下来：如果曲面上的每一点都连续地移动到曲面上的某一点，那么有些点仍在原处。在$1$维中，映射$g \colon [0, 1] \to [0, 1]$由介值定理有不动点；把该定理用于$g(x) - x$，它在$0$处$\ge 0$，在$1$处$\le 0$。第 7 章用同调证明$D^n$的定理。

收缩不需要同胚。设$C \subseteq \mathbb{R}^2$是紧致、凸且非空的。每个$x \in \mathbb{R}^2$在$C$中都有最近点$\nu(x)$，因为$C$是紧致的。它是唯一的：如果$y \ne y'$都在$C$中，且到$x$的距离都是最小值$d$，那么它们的中点$m$在$C$中，且$|x - m|^2 = d^2 - \frac14 |y - y'|^2 < d^2$。对每个$k \in C$都有$(x - \nu(x)) \cdot (k - \nu(x)) \le 0$；否则，$C$中$\nu(x) + t (k - \nu(x))$的点在$t > 0$很小时会离$x$更近。将这一结论用于$x$与$k = \nu(y)$，以及$y$与$k = \nu(x)$，再把两式相加。这给出$|\nu(x) - \nu(y)|^2 \le (x - y) \cdot (\nu(x) - \nu(y)) \le |x - y| \, |\nu(x) - \nu(y)|$，所以$|\nu(x) - \nu(y)| \le |x - y|$，且$\nu$连续。现在设$g \colon C \to C$是映射，$D$是包含$C$的闭圆盘。映射$g \circ \nu \colon D \to D$由定理有不动点$x$，因为$D$与$D^2$同胚。点$x = g(\nu(x))$在$C$中，所以$\nu(x) = x$且$g(x) = x$。因此，平面上的每个紧凸集到自身都有不动点。

::: example ex:fgrp-positive-matrix (正特征向量)
设$M$是一个所有元素均为正的$3 \times 3$矩阵。三角形$\Delta = \{ x \in \mathbb{R}^3 : x_1, x_2, x_3 \ge 0, \ x_1 + x_2 + x_3 = 1 \}$紧致且凸，位于一个平面内，该平面是$\mathbb{R}^2$的一个副本。对$x \in \Delta$，向量$M x$的所有分量均为正数。因此$g(x) = M x / ((M x)_1 + (M x)_2 + (M x)_3)$是从$\Delta$到$\Delta$的映射，并且有不动点$x$。于是$M x = \kappa x$，其中$\kappa = (M x)_1 + (M x)_2 + (M x)_3 > 0$，而$x = M x / \kappa$的所有分量均为正数。所以$M$有一个正特征值，其对应的特征向量的所有分量均为正数。这是佩龙-弗罗贝尼乌斯定理的一部分；A2 用线性代数证明了该定理对于$n \times n$矩阵的情形（@thm:man-perron-frobenius）。
:::

::: example ex:fgrp-vector-field (一个指向外的向量场)
设$v \colon D^2 \to \mathbb{R}^2$是映射，对每个$x \in S^1$满足$x \cdot v(x) > 0$，所以$v$在边界上指向外。则对某个$x \in D^2$有$v(x) = 0$。假设不成立。则$u = v / |v|$把$D^2$映到$S^1$，所以它在$S^1$上的限制可延拓到$D^2$，且由@prop:htpy-nullhomotopic-extends可知它是零同伦的。对$x \in S^1$和$t \in I$，有$x \cdot ((1 - t) x + t u(x)) = (1 - t) + t \, x \cdot u(x) > 0$，所以$(1 - t) x + t u(x) \ne 0$。因此
$$ H(x, t) = \frac{(1 - t) x + t u(x)}{|(1 - t) x + t u(x)|} $$
是一个从恒等映射到$u$的、在$S^1$上的同伦。所以$S^1$的恒等映射是零同伦的，这与@thm:fgrp-circle矛盾。当$v$指向内部时，对$-v$应用同样的论证。第 8 章用球面映射的度数证明：偶维球面不存在非零切向量场。
:::

## 代数学基本定理

::: corollary cor:fgrp-algebra (代数基本定理)
每个复系数多项式$g(z) = z^n + c_{n-1} z^{n-1} + \dots + c_1 z + c_0$只要$n \ge 1$，就有根在$\mathbb{C}$中。
:::

::: proof
假设$g$没有根。对$\rho \ge 0$，令$\gamma_\rho(s) = g(\rho e^{2\pi i s})$，这是$\mathbb{C} \setminus \{ 0 \}$中的一个环。令$R > 1$且$R > |c_0| + \dots + |c_{n-1}|$。映射$(s, t) \mapsto \gamma_{tR}(s) / |\gamma_{tR}(s)|$满足@lem:fgrp-degree-homotopy的条件，所以$\deg \gamma_R = \deg \gamma_0 = 0$，因为$\gamma_0$是常值映射。现在对$t \in I$令$g_t(z) = z^n + t (c_{n-1} z^{n-1} + \dots + c_0)$。对$|z| = R$，
$$ |c_{n-1} z^{n-1} + \dots + c_0| \le (|c_{n-1}| + \dots + |c_0|) R^{n-1} < R^n = |z^n| , $$
所以$g_t$在圆$|z| = R$上没有根。由@lem:fgrp-degree-homotopy再次可知，环$\gamma_R = g_1(R e^{2\pi i s})$的度等于$g_0(R e^{2\pi i s}) = R^n e^{2\pi i n s}$的度，即$\deg \omega_n = n$。所以$n = 0$，矛盾。
:::

证明计算大圆的像绕$0$转的圈数。S23 用$|g|$的最小值证明该定理（@thm:fta-fundamental），N5 则用刘维尔定理证明它。

## 球面与空间的维数

::: proposition prop:fgrp-sphere (球面是单连通的) {lean="none: this library has not stated it yet"}
对于$n \ge 2$，球面$S^n$是单连通的。
:::

该证明是@exr:fgrp-sphere。遗漏$S^n$中一点$N$的圈位于$S^n \setminus \{ N \}$中，由@prop:tcpt-sphere的证明中的球极投影，它同胚于$\mathbb{R}^n$，所以由@ex:fgrp-convex它与常值道路道路同伦。但有些圈经过$S^2$上每一点（空间填充曲线），这里不构造它们。所以先把圈推离一个点。由@thm:cpt-lebesgue-number把$I$切成若干小段，使每段都映入一个开半球。在一个半球中，把每段换成端点相同的大圆弧。半球向切平面的中心投影把这些弧映成线段，所以每次替换都是道路同伦。新圈位于有限多条大圆上。对于$n \ge 2$，这些大圆不覆盖$S^n$，所以新圈遗漏一点（@fig:fgrp-sphere-loop）。由该命题，球面$S^2$、环面和圆周的群分别为$1$、$\mathbb{Z}^2$和$\mathbb{Z}$，所以由@thm:fgrp-homotopy-invariance，它们中没有两个是同伦等价的。

::: figure fig:fgrp-sphere-loop {fig=g5-fgrp-sphere-loop width=0.85}
把$S^2$上的圈推离一点。(a) 位于$x_0$且经过点$N$的圈。(b) 每小段被大圆弧替换后的圈。新圈遗漏$N$，它收缩到$x_0$，这一收缩所在的$S^2 \setminus \{ N \}$与平面同胚。
:::

::: corollary cor:fgrp-plane-not-space (平面不是空间) {lean="none: the proof needs that the spheres are simply connected, which this library has not stated yet"}
对$n \ge 3$，平面$\mathbb{R}^2$不与$\mathbb{R}^n$同胚。
:::

::: proof
设$h \colon \mathbb{R}^2 \to \mathbb{R}^n$是同胚，并令$y = h(0)$。则$h$限制为从$\mathbb{R}^2 \setminus \{ 0 \}$到$\mathbb{R}^n \setminus \{ y \}$的同胚。由@prop:htpy-punctured-space和@thm:fgrp-homotopy-invariance，第一个空间的群是$\pi_1(S^1) \cong \mathbb{Z}$，第二个空间的群是$\pi_1(S^{n-1})$；由@prop:fgrp-sphere，后者是平凡群，因为$n - 1 \ge 2$。由@sec:fgrp-functor，同胚的空间有同构的群，所以这不可能。
:::

这兑现了@prop:tcon-r-r2之后对 G1 的承诺和@ex:mcon-line-plane之后对 N3 的承诺：割点区分$\mathbb{R}$和$\mathbb{R}^2$，穿孔空间的基本群区分$\mathbb{R}^2$和$\mathbb{R}^n$。从$\mathbb{R}^m$和$\mathbb{R}^n$中去掉一点，当$3 \le m < n$时两种情形都留下单连通空间。第7章用同调区分它们。

## 球面的 Borsuk-Ulam 定理

一个映射$h \colon S^1 \to S^1$在所有$z$上满足$h(-z) = -h(z)$时称为奇映射。

::: lemma lem:fgrp-odd-degree (圆上的奇映射) {lean="none: the statement uses the degree of a map of the circle, which this library has not defined yet"}
奇映射$h \colon S^1 \to S^1$的度数为奇数。
:::

::: proof
设$\tilde{f}$是$h \circ \omega_1$的一个提升。对于$s \in [0, \frac12]$，有$\omega_1(s + \frac12) = -\omega_1(s)$，因此$p(\tilde{f}(s + \frac12)) = h(-\omega_1(s)) = -h(\omega_1(s)) = p(\tilde{f}(s) + \frac12)$。于是对每个$s \in [0, \frac12]$，$\tilde{f}(s + \frac12) - \tilde{f}(s) - \frac12$都是整数。它连续依赖于$s$，所以由@lem:fgrp-unique-lift证明中的论证可知，它是常数$k$。然后
$$ \deg h = \bigl( \tilde{f}(1) - \tilde{f}(\tfrac12) \bigr) + \bigl( \tilde{f}(\tfrac12) - \tilde{f}(0) \bigr) = (k + \tfrac12) + (k + \tfrac12) = 2k + 1 . $$
:::

::: theorem thm:fgrp-borsuk-ulam-two (球面上的 Borsuk-Ulam 定理) {lean="none: the proof needs that an odd map of the circle has odd degree, which this library has not stated yet"}
每个映射$f \colon S^2 \to \mathbb{R}^2$都有点$x$满足$f(x) = f(-x)$。
:::

::: proof
假设$f(x) \ne f(-x)$对所有$x$成立。则$g(x) = (f(x) - f(-x)) / |f(x) - f(-x)|$是映射$S^2 \to S^1$，具有$g(-x) = -g(x)$。其在赤道$\{ (x_1, x_2, 0) \}$上的限制$h$，是圆周$S^1$的一个副本，是奇函数，因此$\deg h$是奇函数（由@lem:fgrp-odd-degree）。但$h$可延拓到上半球，而投影$(x_1, x_2, x_3) \mapsto (x_1, x_2)$将上半球同胚地映射到$D^2$。所以$h$是平凡同伦的（由@prop:htpy-nullhomotopic-extends），其度数为$0$（由@lem:fgrp-degree-homotopy）。零是偶数，矛盾。
:::

设地球表面的温度和气压随位置连续变化。那么映射$x \mapsto (\text{temperature}, \text{pressure})$从$S^2$到$\mathbb{R}^2$，所以存在一对对径点，温度和气压都相同。在$1$维时，由介值定理同样成立。对映射$f \colon S^1 \to \mathbb{R}$，函数$d(z) = f(z) - f(-z)$满足$d(-z) = -d(z)$。所以它在半圆上变号或为$0$，从而在这半圆上有零点。所以在赤道上存在一对对径点，温度相同。该定理还表明，平面中没有子集与$S^2$同胚：若单射$S^2 \to \mathbb{R}^2$，则对所有$x$都有$f(x) \ne f(-x)$。

::: check chk:fgrp-applications
1. 每个从圆环$1 \le |x| \le 2$到自身的映射都有不动点吗？
2. 在证明@cor:fgrp-algebra时，哪个$R$的值适用于$g(z) = z^2 + 1$？
3. 在@cor:fgrp-plane-not-space的证明中，哪一步对$\mathbb{R}^3$和$\mathbb{R}^4$不成立？
:::
