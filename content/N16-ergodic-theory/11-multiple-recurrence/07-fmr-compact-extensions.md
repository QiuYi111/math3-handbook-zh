---
title: 紧延拓
---

在紧致情形下，$f$的轨道保持在有限多个函数附近。相对于一个因子，我们要求在每个纤维上都满足这一点，并且所有纤维具有相同的有限列表。如前所述，$\mu_x$是不变σ-代数$\mathcal{Y}$的条件测度。我们记$\lVert f \rVert_x$为$f$在$L^2(\mu_x)$中的范数。由@eq:edc-fiber-norm可知，对几乎每一个$x$
$$ \lVert U^n f \rVert_x = \lVert f \rVert_{T^n x} \qquad \text{for all } n \in \mathbb{Z} . $$ {#eq:fmr-move-fiber}

::: definition def:fmr-compact-extension (紧扩张)
1. 一个有界可测函数$f$是**条件几乎周期函数**在$\mathcal{Y}$上，如果对每一个$\varepsilon > 0$，都存在有界函数$g_1, \dots, g_r$，使得对几乎每一个$x$成立。
$$ \min_{1 \le i \le r} \lVert U^n f - g_i \rVert_x < \varepsilon \qquad \text{for all } n \in \mathbb{Z} . $$ {#eq:fmr-cap}
2. 具有$\mathcal{Y} \subseteq \mathcal{Z}$的不变 σ-代数$\mathcal{Z}$称为$\mathcal{Y}$的**紧扩张**，如果$L^2(X, \mathcal{Z}, \mu)$中的条件几乎周期函数在这个空间中稠密。
:::

列表$g_1, \dots, g_r$是$f$的一个 ε-网（误差为$\varepsilon$）——它不依赖于$x$或$n$，但最近的$g_i$的指数会变。对平凡的$\mathcal{Y}$，该条件说明$f$的轨道完全有界。在零测集上改变$f$不会有任何影响，见@lem:edc-constant的第 1 部分。

::: example ex:fmr-skew-net (斜积的网)
设$F(x, y) = (x + \alpha, y + x)$，设$\mathcal{Y}$为第一坐标的 σ-代数，且$f(x, y) = e^{2\pi i y}$。测度$\mu_x$是关于$x$的圆周上的均匀测度。由@eq:fmr-skew-powers知$U^n f = z \, e^{2\pi i y}$，其中$z = e^{2\pi i (nx + n(n-1)\alpha/2)}$，且$z$在此圆周上为常数。取$r$个函数$g_i = e^{2\pi i \cdot i/r} \, e^{2\pi i y}$。则$\lVert U^n f - g_i \rVert_x = \lvert z - e^{2\pi i \cdot i/r} \rvert$。存在某个$i$使这个量至多为$2 \sin \frac{\pi}{2r}$。当$r = 7$时该值为$0.445\ldots$，因此这 7 个函数构成误差为$\frac12$的网。在$L^2(\mu)$中，$f$的轨道没有有限网，因为函数$U^n f$彼此正交。
:::

::: lemma lem:fmr-ap-algebra (一个代数)
在$\mathcal{Y}$上的条件几乎周期函数构成一个向量空间，它包含所有有界$\mathcal{Y}$-可测函数。有了$f$和$f'$，它还包含$f f'$、$\overline{f}$、$U f$和$U^{-1} f$。
:::

::: proof
*因子的函数。* 设$h$为$\mathcal{Y}$-可测且满足$\lvert h \rvert \le c$。对几乎每个$x$和所有$n \in \mathbb{Z}$，函数$U^n h$关于$\mu_x$几乎处处为常数（@lem:edc-constant），且该常数位于半径为$c$的圆盘内。这个圆盘内的有限多个数，作为常值函数，构成$h$的一个网。

*和、共轭与平移。* 两个网的函数之和构成$f + f'$的网，误差相加。一个网的倍数构成$f$的倍数的网。一个网的共轭构成$\overline{f}$的网。因为@eq:fmr-cap对所有$n \in \mathbb{Z}$成立，$f$的网也是$Uf$和$U^{-1}f$的网。

*乘积。* 设$\lvert f \rvert \le c$和$\lvert f' \rvert \le c'$。设$g_1, \dots, g_r$是$f$的网。把$g_i$的每个值替换为半径为$c$的圆盘中最近的点。这不会增大到圆盘中任一点的距离，所以新函数仍是具有相同误差的网。因此可设$\lvert g_i \rvert \le c$。设$g'_1, \dots, g'_s$是$f'$的网。则
$$ \lVert U^n f \, U^n f' - g_i g'_j \rVert_x \le c' \, \lVert U^n f - g_i \rVert_x + c \, \lVert U^n f' - g'_j \rVert_x . $$
所以乘积$g_i g'_j$构成$f f'$的网，误差可以任意小。
:::

$L^2(X, \mathcal{Z}, \mu)$中的指示函数仅接近于条件几乎周期函数。如果我们去掉某些纤维，它就是其中之一。

::: lemma lem:fmr-smaller-set (一个更小的集合)
设$\mathcal{Z}$是$\mathcal{Y}$的紧扩张，且设$A \in \mathcal{Z}$满足$\mu(A) > 0$。则存在集合$D \in \mathcal{Y}$，使得$A' = A \setminus D$的测度为$\mu(A') \ge \frac12 \mu(A)$，且$1_{A'}$在$\mathcal{Y}$上为条件几乎周期。
:::

::: proof
*集合。* 对每个$l \ge 1$，选取一个条件几乎周期的$f_l$，满足$\lVert 1_A - f_l \rVert^2 \le \frac{\mu(A)}{l^2 2^{l+1}}$。令$q_l = \mathbb{E}[\lvert 1_A - f_l \rvert^2 \mid \mathcal{Y}]$和$D_l = \{ q_l \ge \frac{1}{l^2} \}$。由马尔可夫不等式得$\mu(D_l) \le l^2 \int q_l \, d\mu \le 2^{-l-1} \mu(A)$。集合$D_l$的并$D$属于$\mathcal{Y}$，且$\mu(D) \le \frac12 \mu(A)$。

*网。* 设$\varepsilon > 0$，取$l$满足$\frac2l \le \varepsilon$。设$g_1, \dots, g_r$是$f_l$的网，误差为$\frac1l$。我们证明$0, g_1, \dots, g_r$是$1_{A'}$的网，误差为$\varepsilon$。下列结论对几乎每个$x$和所有$n \in \mathbb{Z}$成立。由@eq:fmr-move-fiber，可在$T^n x$的纤维上计算$U^n(\,\cdot\,)$关于$\mu_x$的范数。函数$1_D$在该纤维上为常数。

- 若$T^n x \in D$，则关于$\mu_{T^n x}$，$1_{A'} = 0$几乎处处成立。因此$\lVert U^n 1_{A'} - 0 \rVert_x = 0$。
- 若$T^n x \notin D$，则关于$\mu_{T^n x}$，$1_{A'} = 1_A$几乎处处成立。因此$\lVert U^n 1_{A'} - U^n f_l \rVert_x^2 = \lVert 1_A - f_l \rVert_{T^n x}^2 = q_l(T^n x) < \frac{1}{l^2}$。对某个$i$，有$\lVert U^n f_l - g_i \rVert_x < \frac1l$，于是$\lVert U^n 1_{A'} - g_i \rVert_x < \frac2l \le \varepsilon$。
:::

现在固定一点$x$。对$j = 0, 1, 2, \dots$的集合$T^{-jn}A$，在$x$的纤维上接近有限多个函数。于是用最接近的函数给数$j$着色。同色的两个数给出在纤维上几乎相等的集合，而范德瓦尔登定理会找出一种颜色的等差数列（@fig:fmr-compact-extension）。

::: figure fig:fmr-compact-extension {fig=n16-fmr-compact-extension width=0.95}
@ex:fmr-skew-net在一条纤维上的网，其中$\alpha = \sqrt2 - 1$、$x = 0$、$n = 1$。$U^j f$的角度是$j(j-1)\alpha/2$模$1$。$j$的颜色是$7$个等间距角度中最接近的那个。带圈的点是第一个三项同色等差数列。
:::

::: theorem thm:fmr-compact-extension (紧延拓)
设$(X, \mathcal{B}, \mu, T)$为标准的、可逆的且遍历的。设$\mathcal{Z}$是$\mathcal{Y}$的紧延拓。若$\mathcal{Y}$是SZ，则$\mathcal{Z}$是SZ。
:::

::: proof
设$A \in \mathcal{Z}$，$\mu(A) > 0$，并设$k \ge 2$。当$k = 1$时无需证明。在@eq:fmr-positive中，若取更小的集合，平均值不会增大。所以由@lem:fmr-smaller-set，可设$1_A$是条件几乎周期的。

*选择。* 设$\delta = \mu(A)$，并选$\varepsilon > 0$满足$16(k-1)\varepsilon^2 \le \delta$。设$g_1, \dots, g_r$是$1_A$的网，误差为$\varepsilon$。设$K = W(r, k)$为范德瓦尔登数（@cor:prc-vdw-finite）：对$\{0, 1, \dots, K - 1\}$的任意$r$种颜色的染色，存在$a \ge 0$和$d \ge 1$，使得$a, a + d, \dots, a + (k-1)d$小于$K$且同色。令$B = \{ \mathbb{E}[1_A \mid \mathcal{Y}] > \frac\delta2 \}$。这是$\mathcal{Y}$的一个集合。由于$\delta = \int \mathbb{E}[1_A \mid \mathcal{Y}] \, d\mu \le \mu(B) + \frac\delta2$，故有$\mu(B) > 0$。

*一条纤维。* 设$n \ge 1$和$V_n = B \cap T^{-n}B \cap \dots \cap T^{-(K-1)n}B$。对几乎每个$x \in V_n$和所有$j < K$，有$\mu_x(T^{-jn}A) = \mu_{T^{jn}x}(A) > \frac\delta2$。若$i$是满足$\lVert U^{jn} 1_A - g_i \rVert_x < \varepsilon$的最小下标，就给$j$染上颜色$i$。设$a, a + d, \dots, a + (k-1)d$是单色等差数列。则对$s < k$
$$ \mu_x\big( T^{-an}A \mathbin{\triangle} T^{-(a+sd)n}A \big) = \lVert U^{an} 1_A - U^{(a+sd)n} 1_A \rVert_x^2 < 4\varepsilon^2 . $$
我们从$T^{-an}A$中去掉在其他$k - 1$个集合中至少有一个缺失的点。由此得到
$$ \mu_x\Big( \bigcap_{s<k} T^{-(a+sd)n}A \Big) \ge \frac\delta2 - 4(k-1)\varepsilon^2 \ge \frac\delta4 . $$ {#eq:fmr-one-fiber}

*所有纤维。* 数对$(a, d)$依赖于$x$。所以我们对所有满足$a \ge 0$、$d \ge 1$和$a + (k-1)d < K$的数对求和。对几乎每个$x \in V_n$，@eq:fmr-one-fiber左端之和至少为$\frac\delta4$。我们关于$V_n$积分。令$p(m) = \mu(A \cap T^{-m}A \cap \dots \cap T^{-(k-1)m}A)$。因为$T^{an}$保持$\mu$，$(a, d)$对应项的积分至多为$p(dn)$。对每个$d$，数$a$至多有$K$个，所以
$$ K \sum_{d=1}^{K-1} p(dn) \ge \frac\delta4 \, \mu(V_n) . $$ {#eq:fmr-all-fibers}

*平均值。* 对$n = 1, \dots, N$把这些加起来。每个整数$m \le KN$都可写成$dn$的形式，至多有$K$个数对$(d, n)$满足$d < K$。所以
$$ \frac{1}{KN} \sum_{m=1}^{KN} p(m) \ge \frac{\delta}{4K^3} \cdot \frac1N \sum_{n=1}^{N} \mu(V_n) . $$ {#eq:fmr-compact-bound}
由于$\mathcal{Y}$是 SZ，且$\mu(B) > 0$，右端的下极限为正：对$B$和长度$K$应用@eq:fmr-positive。$KN$以外其他数处$p$的平均值与这些平均值相差一个趋于$1$的因子。所以$p(n)$的平均值的下极限为正。
:::

为了得到$\mathcal{Z}$中$k$项等差数列，我们用的是$\mathcal{Y}$中$W(r, k)$项等差数列。这就是 SZ σ-代数的定义要一次性涉及所有长度的原因。

::: check chk:fmr-compact-extensions
1. 设 $\mathcal{Y} = \mathcal{B}$。哪些函数是条件几乎周期函数？
2. 设$\delta = 0.1$和$k = 3$。证明中$\varepsilon$可以有多大？在@ex:fmr-skew-net中，有多少个函数$g_i$能给出这个误差？
3. 为什么证明中共对所有数对$(a, d)$求和，而不只是对与$x$对应的那个数对求和？
:::
