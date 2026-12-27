---
title: 稀疏部分和
---

第三章表明，傅里叶级数的部分和$S_N f$在$L^p(\mathbb{T})$中收敛于$f$，对于$1 < p < \infty$。几乎处处收敛是卡尔森与亨特定理（@rem:hht-carleson），此处不给出证明。对于阶数为$2^j$的部分和，平方函数提供了一个简明的证明。

首先需要圆上的平方函数。设$f \in L^1(\mathbb{T})$的傅里叶系数为$c_k$。对于$j \ge 0$，令
$$ \Delta_j f = \sum_{k \in \mathbb{Z}} \hat\psi(2^{-j} k) \, c_k \, e_k , \qquad V_j f = \sum_{k \in \mathbb{Z}} \hat\Phi(2^{-j} k) \, c_k \, e_k . $$ {#eq:hlp-circle-pieces}
这些和都是有限的，并且由@eq:hlp-telescope可得$V_j f = c_0 + \sum_{0 \le i \le j} \Delta_i f$。我们把$f$看作$\mathbb{R}$上的周期为$1$的函数。积分$\int_{\mathbb{R}} f(x - y) \, \psi_{2^{-j}}(y) \, dy$绝对收敛，因为$\psi$衰减很快；由富比尼定理，它的傅里叶系数为$\hat\psi(2^{-j} k) c_k$。所以，在$\mathbb{R}$上$\Delta_j f = f * \psi_{2^{-j}}$和$V_j f = f * \Phi_{2^{-j}}$作为卷积成立。

::: lemma lem:hlp-circle (圆上的平方函数) {lean="none: new; Mathlib has no Littlewood-Paley decomposition"}
设 $1 < p < \infty$。存在一个绝对常数 $C$，使得
$$ \Big\lVert \Big( \sum_{j \ge 0} |\Delta_j f|^2 \Big)^{1/2} \Big\rVert_p \le C \max(p, p') \lVert f \rVert_p \qquad (f \in L^p(\mathbb{T})) . $$ {#eq:hlp-circle}
如果$c_0 = 0$，那么也$\lVert f \rVert_p \le C \max(p, p') \, \big\lVert \big( \sum_{j \ge 0} |\Delta_j f|^2 \big)^{1/2} \big\rVert_p$。
:::

周期为$1$的函数不属于$L^p(\mathbb{R})$。我们把它在远处截断，并应用直线上的定理。远离截断两端处，各部分变化很小。

::: proof
设$R \ge 2$为一个偶数整数，设$F = f 1_{(-R, R)}$在$\mathbb{R}$上，固定$J$。对于$|x| \le \frac R2$和$0 \le j \le J$
$$ |\Delta_j f(x) - \Delta_j F(x)| \le \int_{|y| \ge R} |f(y)| \, |\psi_{2^{-j}}(x - y)| \, dy \le C_J \int_{|y| \ge R} \frac{|f(y)|}{y^2} \, dy \le \frac{C'_J}{R} \lVert f \rVert_1 , $$
因为那里$|x - y| \ge \frac12 |y|$。区间$(-\frac R2, \frac R2)$包含$R$个周期，而$(-R, R)$包含$2R$个。所以@thm:hlp-littlewood-paley的第一部分给出
$$ R^{1/p} \Big\lVert \Big( \sum_{j \le J} |\Delta_j f|^2 \Big)^{1/2} \Big\rVert_{L^p(\mathbb{T})} \le C \max(p, p') \, (2R)^{1/p} \lVert f \rVert_{L^p(\mathbb{T})} + R^{1/p} \, \frac{(J + 1) \, C'_J}{R} \lVert f \rVert_1 . $$
除以$R^{1/p}$，令$R \to \infty$，然后$J \to \infty$。这就是@eq:hlp-circle。

设$c_0 = 0$，并设$h$是$\mathbb{T}$上的有界函数，满足$\lVert h \rVert_{p'} \le 1$。定义$\tilde\Delta_j = \Delta_{j-1} + \Delta_j + \Delta_{j+1}$，其中$\Delta_{-1} = 0$。则$\Delta_j f = \tilde\Delta_j \Delta_j f$与直线上一样成立。由帕塞瓦尔公式和@eq:hlp-circle，对$p'$，
$$ \Big| \int_{\mathbb{T}} (V_J f) \, \overline h \, dx \Big| = \Big| \sum_{j=0}^J \int_{\mathbb{T}} \Delta_j f \, \overline{\tilde\Delta_j h} \, dx \Big| \le 3 C \max(p, p') \, \Big\lVert \Big( \sum_{j \ge 0} |\Delta_j f|^2 \Big)^{1/2} \Big\rVert_p . $$
由@lem:hip-converse，$V_J f$的范数有相同的界。由于$V_J f \to f$在$L^p$中，按@prop:hlp-decomposition第二部分的论证，结论成立。
:::

::: theorem thm:hlp-lacunary (阶数为$2^j$的部分和) {lean="none: new; Mathlib has convergence of Fourier series in L2 but not almost everywhere"}
设$1 < p < \infty$和$f \in L^p(\mathbb{T})$。则当$j \to \infty$时，$S_{2^j} f \to f$几乎处处成立，且
$$ \Big\lVert \sup_{j \ge 0} |S_{2^j} f| \Big\rVert_p \le C_p \lVert f \rVert_p . $$ {#eq:hlp-lacunary}
:::

我们把$S_{2^j}$与光滑和$V_j$比较，后者由极大函数控制。差$V_j f - S_{2^j} f$的频率在一个倍频程内。所以所有$j$的差的平方和有限。在@fig:hlp-lacunary中，部分和在除一点外的每一点都收敛。

::: proof
*部分和列表。* 对于$N_j \ge 1$和$f_j \in L^p(\mathbb{T})$
$$ \Big\lVert \Big( \sum_j |S_{N_j} f_j|^2 \Big)^{1/2} \Big\rVert_p \le C_p \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p . $$ {#eq:hlp-circle-list}
由@eq:hht-modulation-circle，$|S_N f|$至多为$\frac12 |(e_N f)^\sim| + \frac12 |(e_{-N} f)^\sim| + \frac12 |c_N(f)| + \frac12 |c_{-N}(f)|$。前两项用@prop:hlp-marcinkiewicz-zygmund和共轭函数，它在$L^p(\mathbb{T})$上有界，界为@prop:hht-conjugate。其余两项由$\ell^2$中的闵可夫斯基不等式得到
$$ \Big( \sum_j |c_{\pm N_j}(f_j)|^2 \Big)^{1/2} \le \int_{\mathbb{T}} \Big( \sum_j |f_j|^2 \Big)^{1/2} dx \le \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p . $$

*差值。* $V_j$的符号在$|k| \le 2^j$时为$1$。对于$2^j < |k| < 2^{j+1}$，有$\hat\Phi(2^{-j} k) = \hat\psi(2^{-j} k)$，因为此时$\hat\Phi(2^{1-j} k) = 0$。所以
$$ V_j f - S_{2^j} f = \Delta_j f - S_{2^j} \Delta_j f \qquad (j \ge 0) . $$ {#eq:hlp-difference}
设$G = \big( \sum_{j \ge 0} |V_j f - S_{2^j} f|^2 \big)^{1/2}$。由@eq:hlp-circle-list（取$f_j = \Delta_j f$），并结合@lem:hlp-circle，得$\lVert G \rVert_p \le C_p \lVert f \rVert_p$。

*光滑和。* 由@thm:hmx-majorant可知$|V_j f| \le C Mf$，其中$Mf$是周期为$1$的函数在$\mathbb{R}$上的极大函数。当$0 < x < 1$时，以$x$为中心、半径为$r \le 1$的区间位于$(-1, 2)$内。当$r > 1$时，它至多跨越$2r + 2 \le 4r$个周期，因此其上$|f|$的均值不超过$2 \lVert f \rVert_1$。所以在$(0, 1)$上有$Mf \le M(f 1_{(-1, 2)}) + 2 \lVert f \rVert_1$，极大定理给出$\lVert Mf \rVert_{L^p(0,1)} \le C_p \lVert f \rVert_p$。因此
$$ \sup_{j \ge 0} |S_{2^j} f| \le \sup_{j \ge 0} |V_j f| + G \le C Mf + G , $$
这就证明了@eq:hlp-lacunary。对于三角多项式，当$j$很大时$S_{2^j} h = h$成立。三角多项式是稠密的，所以由@prop:hht-maximal-principle可得几乎处处收敛。
:::

::: figure fig:hlp-lacunary {fig=n13-hlp-lacunary width=0.95}
函数$f(x) = -\log |2 \sin \pi x| = \sum_{k \ge 1} \frac{\cos 2\pi k x}{k}$（虚线）及其部分和$S_4 f$、$S_{16} f$与$S_{64} f$。在奇点$0$处，它们的值分别为$2.0833$、$3.3807$和$4.7439$，且无界增长。在其他每一点处，它们都收敛到$f$。
:::

## 稀疏级数

::: definition def:hlp-lacunary-sequence (稀疏序列) {lean="none: Mathlib has no name for these sequences"}
一个正整数序列$k_1 < k_2 < \cdots$是**稀疏序列**，如果存在$q > 1$，使得对所有$j$都有$k_{j+1} \ge q \, k_j$。
:::

$2$的幂与斐波那契数列是空隙型的，而平方数则不是。具有空隙型频率的和在所有$L^p$中的范数相当，如同拉德马赫函数的和一样。

::: proposition prop:hlp-lacunary-series (稀疏级数) {lean="none: new; Mathlib has no Littlewood-Paley decomposition"}
设 $q > 1$ 和 $0 < p < \infty$。存在 $c, C > 0$，其仅依赖于 $p$ 和 $q$，使得对所有有限和 $f = \sum_j a_j e_{k_j}$，其中 $k_j$ 和 $k_{j+1} \ge q \, k_j$ 为正整数，对所有 $j$ 成立。
$$ c \Big( \sum_j |a_j|^2 \Big)^{1/2} \le \lVert f \rVert_{L^p(\mathbb{T})} \le C \Big( \sum_j |a_j|^2 \Big)^{1/2} . $$ {#eq:hlp-lacunary-series}
:::

::: proof
设$\sigma^2 = \sum |a_j|^2 = \lVert f \rVert_2^2$。取$m$与$q^m \ge 4$。将$f$分成$m$个和，其中第$i$个和取$j$与$j \equiv i$模$m$。设$f^{(i)}$为其中之一。其频次至少增长$4$倍，因此$\Delta_l f^{(i)}$至多有一个项$\hat\psi(2^{-l} k_j) \, a_j e_{k_j}$，且其模为常数。由@eq:hlp-sum-of-squares
$$ \sum_{l \ge 0} |\Delta_l f^{(i)}(x)|^2 = \sum_{j \equiv i} |a_j|^2 \sum_{l \ge 0} \hat\psi(2^{-l} k_j)^2 \le \sigma^2 \qquad \text{for each } x . $$

*$p \ge 2$的情形。* 由@lem:hlp-circle$\lVert f^{(i)} \rVert_p \le C p \, \sigma$可知，故$\lVert f \rVert_p \le m C p \, \sigma$。另外$\lVert f \rVert_p \ge \lVert f \rVert_2 = \sigma$。

*$p < 2$的情形。* 这里 $\lVert f \rVert_p \le \lVert f \rVert_2 = \sigma$。如同证明 @thm:hlp-khinchin、$\sigma^2 \le \lVert f \rVert_p^{p/2} \, \lVert f \rVert_{4-p}^{(4-p)/2}$一样，最后一项最多为 $C \sigma$（由第一种情形可知）。因此 $\lVert f \rVert_p \ge c \, \sigma$。
:::

若$\sum |a_j|^2 < \infty$，则部分和在每个$L^p(\mathbb{T})$（$p < \infty$）中都是柯西列，且级数满足@eq:hlp-lacunary-series。对$p = \infty$，此结论不成立：和有界的稀疏级数满足$\sum |a_j| < \infty$（见@exr:hlp-riesz-products）。

::: check chk:hlp-lacunary
1. @thm:hlp-lacunary的证明在哪里用到了阶是$2$的幂？它对$S_{3^j}$还成立吗？
2. 证明平方数不是一个空隙序列。
3. 为何$p = 1$被排除在@thm:hlp-lacunary之外？
:::
