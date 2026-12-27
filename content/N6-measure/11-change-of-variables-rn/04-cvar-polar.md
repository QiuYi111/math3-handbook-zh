---
title: 极坐标与球面
---

在平面中，映射 $P(r, \theta) = (r \cos\theta, r \sin\theta)$是$C^1$到平面去掉半直线$\{ (x, 0) : x \ge 0 \}$的$(0, \infty) \times (0, 2\pi)$的微分同胚，且$\det DP(r, \theta) = r$成立。@fig:cvar-polar展示了一个单元及其像。半直线是零测集，因此@thm:cvar-change-of-variables与托内利定理给出
$$ \int_{\mathbb{R}^2} f \, dm = \int_0^\infty \int_0^{2\pi} f(r \cos\theta, r \sin\theta) \, d\theta \; r \, dr $$ {#eq:cvar-polar-plane}
对每一个可测函数$f \ge 0$和每一个在$\mathbb{R}^2$上可积的函数$f$。N2 证明了该公式适用于两极曲线之间的连续函数（@thm:polar-integral），以及在$\mathbb{R}^3$中的球坐标系公式（@thm:spherical-integral）。这里$f$可以是任意可测函数，下一定理则在每一维空间中都实现了这一点（$n$）。

::: figure fig:cvar-polar {fig=n6-cvar-polar width=0.9}
左：$(r, \theta)$平面上的网格以及单元格$W = [2, 2.5] \times [\frac{\pi}{4}, \frac{\pi}{3}]$，面积为$0.5 \cdot \frac{\pi}{12} \approx 0.131$。右：在$P(r, \theta) = (r \cos\theta, r \sin\theta)$作用下的像。扇形$P(W)$的面积为$\frac{2.5^2 - 2^2}{2} \cdot \frac{\pi}{12} \approx 0.295$，等于$W$的面积乘以中间半径$2.25$。
:::

在$\mathbb{R}^n$中，我们使用单位球$S^{n-1} = \{ \xi \in \mathbb{R}^n : |\xi| = 1 \}$及其博雷尔集。我们用$\omega_n = m(B(0, 1))$表示单位球的体积，该值由N2通过递推关系（@thm:volume-ball）计算得出。由@prop:omeas-jordan可知，球的勒贝格测度等于其乔丹内容。每个$x \ne 0$都是$x = r\xi$与$r = |x| > 0$和$\xi = x / |x| \in S^{n-1}$的乘积。以$A \subseteq S^{n-1}$为底的锥体是$C_A = \{ r\xi : 0 < r < 1, \ \xi \in A \}$。

::: example ex:cvar-sector (弧与扇形)
在平面中，设$A$为单位圆上角度在$(0, \theta)$内的弧段，其中$0 < \theta \le 2\pi$。其长度为$\theta$。锥体$C_A$是半径为$1$、角度为$\theta$的开扇形，且@eq:cvar-polar-plane给出$m(C_A) = \int_0^1 \theta \, r \, dr = \frac{\theta}{2}$。因此，$A$的长度为$2 \, m(C_A)$。
:::

在$\mathbb{R}^n$中，因子$2$变为$n$，正如薄壳理论中N2所求得的（@rem:cov-sphere-area）。

::: definition def:cvar-surface-measure (表面积测度)
**表面测度**在$S^{n-1}$上对$A \subseteq S^{n-1}$中的博雷尔集是$\sigma(A) = n \, m(C_A)$。
:::

映射$x \mapsto (|x|, x / |x|)$是连续的，所以$C_A$是博雷尔集。不相交的集合$A$有不相交的锥，所以$\sigma$是一个测度，且$\sigma(S^{n-1}) = n \, m(B(0, 1) \setminus \{0\}) = n \omega_n$。对于$n = 2$，@ex:cvar-sector表明$\sigma$是弧长。

下一个定理，**极坐标下的积分**，将对$\mathbb{R}^n$的积分分解为对半径的积分和对球面的积分。

::: theorem thm:cvar-polar (极坐标中的积分)
对于每一个博雷尔函数 $f : \mathbb{R}^n \to [0, \infty]$，
$$ \int_{\mathbb{R}^n} f \, dm = \int_0^\infty \Big( \int_{S^{n-1}} f(r\xi) \, d\sigma(\xi) \Big) r^{n-1} \, dr . $$ {#eq:cvar-polar}
同样的结论适用于每一个可积的博雷尔测度$f$。测度$\sigma$在旋转下不变：$\sigma(R(A)) = \sigma(A)$对每一个线性变换$R$，当$|Rx| = |x|$对所有$x$成立。
:::

::: proof
该计划有三个步骤。将 $m$ 表示为作用于 $(0, \infty) \times S^{n-1}$ 的图像测度。通过检验集合 $[a, b) \times A$ 并利用测度的唯一性，证明其等于一个乘积测度。然后对乘积应用 Tonelli 定理。

设$\Pi(x) = (|x|, x / |x|)$在$\mathbb{R}^n \setminus \{0\}$上，是映射到$(0, \infty) \times S^{n-1}$的同胚，其逆为$(r, \xi) \mapsto r\xi$。设$\mathcal{A}$为$(0, \infty)$与$S^{n-1}$的Borel σ-代数的积。由于$\Pi$是连续的，故像测度$\mu = \Pi_* m$在$\mathcal{A}$（@def:mfn-image）上定义。设$\rho$为$(0, \infty)$上的测度，且满足$\rho(I) = \int_I r^{n-1} \, dr$。

对于$0 < a < b$及一个贝氏集$A \subseteq S^{n-1}$，集合$\Pi^{-1}([a, b) \times A)$是$b C_A \setminus a C_A$。由@prop:omeas-dilation，
$$ \mu([a, b) \times A) = (b^n - a^n) \, m(C_A) = \frac{b^n - a^n}{n} \, \sigma(A) = (\rho \otimes \sigma)([a, b) \times A) . $$
这些集合构成一个π系统，生成$\mathcal{A}$，集合$[\frac1k, k) \times S^{n-1}$具有有限测度且单调增加到整个空间。由@prop:salg-sigma-finite-uniqueness得$\mu = \rho \otimes \sigma$。

逆映射的每个坐标$r \xi_i$都是两个$\mathcal{A}$可测函数的乘积，因此由@prop:fub-borel-plane可知函数$F(r, \xi) = f(r\xi)$是$\mathcal{A}$可测的。点$0$是零点，所以由@prop:lint-translation及勒贝格控制收敛定理
$$ \int_{\mathbb{R}^n} f \, dm = \int F \, d\mu = \int_0^\infty \int_{S^{n-1}} F(r, \xi) \, d\sigma(\xi) \, d\rho(r) , $$
这就是@eq:cvar-polar由@prop:radn-chain-rule得出。对于可积的$f$，使用$f^+$和$f^-$。最后，$R(C_A) = C_{R(A)}$，因此$\sigma(R(A)) = \sigma(A)$由@prop:cvar-rotation得到。
:::

::: definition def:cvar-radial (径向函数)
一个函数$f$在$\mathbb{R}^n$上是**径向的**，当且仅存在一个函数$f_0$在$(0, \infty)$上，满足$f(x) = f_0(|x|)$对所有$x \ne 0$成立。
:::

对于一个径向的博雷尔测度$f \ge 0$，式@eq:cvar-polar中的内积分是$f_0(r) \, \sigma(S^{n-1})$，所以
$$ \int_{\mathbb{R}^n} f \, dm = n \omega_n \int_0^\infty f_0(r) \, r^{n-1} \, dr . $$ {#eq:cvar-radial}

::: proposition prop:cvar-power-integrable ($|x|$的幂)
设 $a \in \mathbb{R}$。函数 $|x|^{-a}$在单位球 $B(0, 1)$上可积当且仅当 $a < n$，此时其积分值为 $\frac{n \omega_n}{n - a}$。它在 $\{ |x| > 1 \}$上可积当且仅当 $a > n$，此时其积分值为 $\frac{n \omega_n}{a - n}$。
:::

::: proof
由@eq:cvar-radial可知，球域上的积分等于$n \omega_n \int_0^1 r^{n - 1 - a} \, dr$，当且仅当$n - 1 - a > -1$成立。$\{ |x| > 1 \}$上的积分等于$n \omega_n \int_1^\infty r^{n - 1 - a} \, dr$，当且仅当$n - 1 - a < -1$成立。
:::

所以$|x|^{-1}$在平面上于$0$附近可积，但在直线上不可积。在$0$附近的空间越大，它所能容纳的奇异性就越强。

::: check chk:cvar-polar
1. 使用@eq:cvar-polar-plane求半径为$R$的圆盘的面积。
2. 对于哪些$a$，$|x|^{-a}$在$\mathbb{R}^n$上可积？
3. 求半球$A = \{ \xi \in S^{n-1} : \xi_n > 0 \}$的$\sigma(A)$。
:::
