---
title: 弱星拓扑
---

一个范数空间的对偶$X^*$也是一个范数空间，因此它本身具有弱拓扑，即所有$\xi \in X^{**}$所诱导的初始拓扑。作用在$X^*$上的一个更小的函数族是典范嵌入（@def:hahn-bidual）的像$J(X)$：即在点$x \in X$处的取值函数$f \mapsto f(x)$。该拓扑更粗，且包含更多的紧集。

::: definition def:wtop-weak-star (弱星拓扑)
设$X$为赋范空间。$X^*$的**弱*拓扑**是映射$f \mapsto f(x)$的初始拓扑，针对$x \in X$。网$(f_\alpha)$在$X^*$中弱*收敛于$f$，当且仅当对每个$x \in X$，都有$f_\alpha(x) \to f(x)$。
:::

::: lean def:wtop-weak-star
:::

如同第7.2节所述，这些集合
$$ V(f_0; x_1, \dots, x_n; \varepsilon) = \{ f \in X^* : |f(x_i) - f_0(x_i)| < \varepsilon \text{ for } i = 1, \dots, n \} $$ {#eq:wtop-basic-star}
$x_1, \dots, x_n \in X$与$\varepsilon > 0$构成$f_0$的弱星邻域基。网的收敛是指该函数网在$X$的每一点上的点态收敛。因此，弱星拓扑是$X$上点态收敛的拓扑，但仅限制在$X^*$上。加法与数量乘法在此拓扑下连续，因为它们在每个点$x$处连续。

弱星拓扑是 Hausdorff 的。如果 $f \ne g$ 在 $X^*$ 中，则 $f(x) \ne g(x)$ 对某个 $x \in X$ 成立，且集合 $V(f; x; \varepsilon)$ 和 $V(g; x; \varepsilon)$ 在 $\varepsilon = \frac12 |f(x) - g(x)|$ 下互不相交。每个映射 $f \mapsto f(x)$ 都是 $J x \in X^{**}$，因此在 $X^*$ 的弱拓扑下是连续的。故弱星拓扑比 $X^*$ 的弱拓扑更粗，而后者又比范数拓扑更粗。若 $J(X) = X^{**}$，则 $X^*$ 的弱拓扑与弱星拓扑相等。

两种拓扑在$\ell^1 = c_0^*$（@sec:bop-dual）处不同。单位向量$e_n \in \ell^1$作用于$x \in c_0$的方式为$e_n(x) = x_n$，其趋向于$0$。因此$e_n \to 0$在弱*意义下成立。在$\ell^1$的弱拓扑中，序列$(e_n)$没有极限，正如@exr:wtop-unit-vectors所示。所以$\ell^1$的弱*拓扑严格比其弱拓扑更粗。

## 测度

设$K$是紧 Hausdorff 空间。由@thm:rmk-dual，每个$f \in C(K)^*$对$K$上唯一的有符号 Radon 测度$\nu$有$f(u) = \int_K u \, d\nu$，且$\lVert f \rVert = |\nu|(K)$。像@sec:bop-measures中那样，我们把$f$与$\nu$等同。于是测度序列$\nu_n$弱*收敛到$\nu$，当且仅当
$$ \int_K u \, d\nu_n \to \int_K u \, d\nu \qquad \text{for each } u \in C(K) . $$ {#eq:wtop-measures}
对于正测度而言，这是测度的弱收敛@def:rmk-weak-convergence，因为$K$上的每个连续函数都是有界的。由@prop:rmk-riemann-sums可知，黎曼和$\frac1n (\delta_{1/n} + \dots + \delta_{n/n})$弱*收敛于$[0, 1]$上的勒贝格测度。

::: proposition prop:wtop-dirac (Dirac 测度)
设$K$为紧致豪斯多夫空间。

1. 映射$t \mapsto \delta_t$从$K$到$C(K)^*$，在弱星拓扑下是连续的，并且是$K$到其像上的同胚。
2. 如果 $s \ne t$，那么 $\lVert \delta_s - \delta_t \rVert = 2$。
:::

::: proof
设$t_\alpha \to t$是$K$中的收敛网。对每个$u \in C(K)$，$\delta_{t_\alpha}(u) = u(t_\alpha) \to u(t) = \delta_t(u)$，所以$\delta_{t_\alpha} \to \delta_t$弱星收敛。由@thm:fil-continuity-nets可知该映射是连续的。由第2部分可知，它是一一的。紧空间到豪斯多夫空间的连续一一映射是其像上的同胚（@thm:tcpt-homeomorphism）。

对第二部分，$|u(s) - u(t)| \le 2 \lVert u \rVert_\infty$，所以$\lVert \delta_s - \delta_t \rVert \le 2$。乌雷松引理（@thm:ury-urysohn）给出一个连续函数$u \colon K \to [-1, 1]$，满足$u(s) = 1$和$u(t) = -1$。于是$(\delta_s - \delta_t)(u) = 2$。
:::

::: lean prop:wtop-dirac
:::

在$C[0, 1]^*$中，点质量$\delta_{1/n}$因此弱*收敛于$\delta_0$，而对每个$n$都有$\lVert \delta_{1/n} - \delta_0 \rVert = 2$。@fig:wtop-dirac展示了一个函数$u$及其取值$u(1/n)$。

::: figure fig:wtop-dirac {fig=n7-wtop-dirac width=0.95}
$[0, 1]$上的连续函数$u$，以及在$1/n$处画成尖峰的点质量$\delta_{1/n}$（$n = 1, \dots, 8$）。配对$\delta_{1/n}(u) = u(1/n)$是$u$在每个尖峰处的高度，它趋于$u(0)$。
:::

## 极集

::: definition def:wtop-polar (极集)
设$A$是赋范空间$X$的一个子集。$A$的**极集**是
$$ A^\circ = \{ f \in X^* : |f(x)| \le 1 \text{ for each } x \in A \} . $$
:::

::: lean def:wtop-polar
:::

极集是集合$\{ f : |f(x)| \le 1 \}$（对$x \in A$）的交集。每个集合都是弱*闭且凸的，因此$A^\circ$是弱*闭且凸的。集合越大，极集越小。由范数$X^*$的定义，闭单位球的极集是$\overline{B}_X^\circ = \overline{B}_{X^*}$。球$\{ \lVert x \rVert \le r \}$的极集是球$\{ \lVert f \rVert \le 1/r \}$。

## 对偶中的分离

$X^*$中的弱*闭凸集，可以用$X$中的点将它和集外的每个点分开，而不必只用$X^{**}$中的点。设$C \subseteq X^*$为凸集，且弱*闭，并设$f_0 \in X^* \setminus C$。那么存在$x \in X$，使得
$$ \sup_{f \in C} f(x) < f_0(x) . $$ {#eq:wtop-separation}

为说明这一点，取一个缺少$C$的基本集合$V(f_0; x_1, \dots, x_n; \varepsilon)$。令$Q f = (f(x_1), \dots, f(x_n))$为从$X^*$到$\mathbb{R}^n$的线性映射。则$Q(C)$是凸的，且其各点在最大范数下到$Q f_0$的距离至少为$\varepsilon$。因此$Q f_0$不在$Q(C)$的闭包$D$中，而该闭包是闭且凸的。@thm:hahn-separation-strict在$\mathbb{R}^n$中，结合集合$D$和$\{ Q f_0 \}$，给出数$a_1, \dots, a_n$满足$\sup_{y \in D} \sum_i a_i y_i < \sum_i a_i f_0(x_i)$。点$x = \sum_i a_i x_i$满足@eq:wtop-separation，因为$f(x) = \sum_i a_i f(x_i)$。

::: check chk:wtop-weak-star
1. 设$f_n = n e_n$在$\ell^1 = c_0^*$中。$(f_n)$是否弱*收敛？它是否有界？
2. 设$\nu_n$是在$[0, \frac1n]$上密度为$n$的测度，在$[0, 1]$的其余部分为$0$。求$\lim_n \int u \, d\nu_n$在$u \in C[0, 1]$上的值，以及$\nu_n$的弱*极限。
3. 求集合$\{ e_1, e_2 \}$在$(\mathbb{R}^2)^*$中的极集，将泛函$f(x) = a x_1 + b x_2$表示为点$(a, b)$。
:::
