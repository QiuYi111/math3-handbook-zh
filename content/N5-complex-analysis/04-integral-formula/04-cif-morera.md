---
title: 莫雷拉定理与极限
---

古尔萨定理指出，全纯函数在每个三角形边界上的积分为$0$。对连续函数，反过来也成立，这正是证明全纯函数的极限仍是全纯函数的工具。

## 莫雷拉定理

::: theorem thm:cif-morera (莫雷拉定理)
设$U$为开集，$f \colon U \to \mathbb{C}$为连续函数。假设对每个闭三角形$T \subseteq U$，都有$\oint_{\partial T} f(z) \, dz = 0$。则$f$在$U$上是全纯的。
:::

::: proof
全纯性是逐点的性质，所以只需对每个圆盘$D \subseteq U$证明。圆盘关于其中心是星形的，所以由@cor:cint-primitive-star，函数$f$在$D$上有原函数$F$，且$F' = f$。于是$F$在$D$上全纯，再由@cor:cif-smooth，其导数$f$也全纯。
:::

::: lean thm:cif-morera
:::

这是**莫雷拉定理**。与古尔萨定理合起来，它说明：连续函数全纯，当且仅当它在小三角形上的积分为零。与复可导不同，这个条件涉及积分，而积分在极限下表现良好。

::: example ex:cif-morera-line (一条直线并不重要)
设$f$在实轴上的点$D$的圆盘上连续，并在$D \setminus \mathbb{R}$上全纯。则$f$在$D$上全纯。设$T \subseteq D$是与实轴相交的闭三角形，令$T_\varepsilon^{\pm}$为$T$中满足$\pm \operatorname{Im} z \ge \varepsilon$的部分。每部分都是凸开集$D \cap \{ \pm \operatorname{Im} z > 0 \}$内的凸多边形，而$f$在其上全纯，所以由@thm:cint-cauchy-disc，它的边界积分为$0$。当$\varepsilon \to 0$时，由$f$在$T$上的一致连续性，这些积分趋于$T$在实轴上下两部分上的积分。两段沿实轴的积分相互抵消，所以它们的和是$\oint_{\partial T} f$。于是可以应用莫雷拉定理。第八章把这一事实用于反射原理。
:::

## 局部一致收敛

几何级数$\sum_n z^n$在$\mathbb{D}$上收敛到$1/(1 - z)$，但不一致收敛：对每个$n$，误差$|z|^n / |1 - z|$在$\mathbb{D}$上无界。在每个较小的圆盘$\bar D(0, \rho)$上（$\rho < 1$），误差至多为$\rho^n/(1 - \rho)$，它趋于$0$。@fig:cif-weierstrass在实线段上画出了这一点。这种收敛是全纯函数的自然收敛方式。

::: figure fig:cif-weierstrass {fig=n5-cif-weierstrass width=0.62}
几何级数的部分和$1 + x + \dots + x^{n-1}$在$x \in [0, 1)$处的误差为$x^n/(1 - x)$，其中$n = 4$、$8$、$16$。在阴影部分$[0, 0.8]$上，最大误差为$0.8^n/0.2$，它趋于$0$。在$1$附近，对每个$n$，误差都是无界的。
:::

::: definition def:cif-locally-uniform (局部一致收敛)
设$U \subseteq \mathbb{C}$为开集，且$f_n$与$f$为定义在$U$上的函数。序列$(f_n)$在$U$上**局部一致收敛**到$f$，当且仅当它在每个紧集$K \subseteq U$（@def:nsp-uniform-convergence）上一致收敛到$f$。级数在局部一致收敛，当且仅当它的部分和序列在局部一致收敛。
:::

::: lean def:cif-locally-uniform
:::

只需检查每一点处的闭圆盘上的一致收敛性。紧集$K \subseteq U$被其各点处的开圆盘覆盖，这些开圆盘的闭包位于$U$内，且序列在这些圆盘上一致收敛。其中有限多个圆盘覆盖$K$，而在有限个集合上的一致收敛就是它们并集上的一致收敛。

::: theorem thm:cif-weierstrass (魏尔斯特拉斯极限定理)
设$U$为开集，设$f_n$在$U$上全纯，且$f_n \to f$在$U$上局部一致成立。则$f$在$U$上全纯，且对每个$k \ge 1$，导数$f_n^{(k)}$在$U$上局部一致收敛到$f^{(k)}$。
:::

::: proof
极限$f$在$U$中的每一个闭圆盘上连续，因为它是连续函数的一致极限（@thm:nsp-uniform-limit），所以它在$U$上连续。设$T \subseteq U$为一个闭三角形。其边界是紧集，因此$f_n \to f$在其上一致成立，且由@prop:cint-uniform-limit和@thm:cint-goursat可知，
$$ \oint_{\partial T} f(z) \, dz = \lim_{n \to \infty} \oint_{\partial T} f_n(z) \, dz = 0 . $$
由@thm:cif-morera可知，$f$是全纯的。

对于导数，设$\bar D(a, 2\rho) \subseteq U$，并设$\varepsilon_n$是$|f_n - f|$在该闭圆盘上的最大值。对于$|z - a| \le \rho$，闭圆盘$\bar D(z, \rho)$位于$\bar D(a, 2\rho)$内。对$f_n - f$在$C(z, \rho)$上应用柯西估计式@eq:cif-estimates，得到
$$ |f_n'(z) - f'(z)| \le \frac{\varepsilon_n}{\rho} \to 0 . $$
所以 $f_n' \to f'$ 在$\bar D(a, \rho)$上一致成立，因此在$U$上局部一致成立。把$f_n'$换作$f_n$再应用这一结论，并对$k$进行归纳。
:::

::: lean thm:cif-weierstrass
:::

该定理在实线上没有类似结论。根据N3中的魏尔斯特拉斯定理（@thm:sw-weierstrass），函数$|x|$在$[-1, 1]$上是多项式的一致极限，但它在$0$处不可导。实可导函数的一致极限可以处处不可导。对于全纯函数，取极限后仍然保持全纯函数的全部性质。

::: corollary cor:cif-series (解析函数的级数)
设$f_n$在$U$上全纯，并假设$U$的每一点都有一个闭圆盘$\bar D \subseteq U$，使$\sum_n \max_{\bar D} |f_n| < \infty$成立。则$f = \sum_n f_n$在$U$上全纯，且对每个$k$有$f^{(k)} = \sum_n f_n^{(k)}$。
:::

::: proof
由M判别法可知，该级数在每个这样的圆盘上一致收敛，因此局部一致收敛。将@thm:cif-weierstrass应用于部分和。
:::

::: lean cor:cif-series
:::

::: example ex:cif-zeta (zeta 函数)
对于整数$n \ge 1$，令$n^{-z} = e^{-z \ln n}$。这是整函数，且满足$|n^{-z}| = n^{-\operatorname{Re} z}$。在半平面$\operatorname{Re} z \ge \sigma$上取$\sigma > 1$，各项的绝对值不超过$n^{-\sigma}$，且$\sum_n n^{-\sigma} < \infty$。半平面$\operatorname{Re} z > 1$的每一点都有一个闭圆盘，落在某个这样的半平面内。于是由@cor:cif-series可知，
$$ \zeta(z) = \sum_{n = 1}^{\infty} \frac{1}{n^z} $$
它只在$\operatorname{Re} z > 1$时全纯，并有$\zeta'(z) = -\sum_n (\ln n) \, n^{-z}$。第12章会把$\zeta$延拓到$\mathbb{C} \setminus \{1\}$。
:::

## 由积分定义的函数

许多函数是依赖于参数的积分：拉普拉斯变换、傅里叶变换，以及第12章的伽马函数。莫雷拉定理表明，它们在参数上是全纯的。

::: proposition prop:cif-integral-holomorphic (含有全纯参数的积分)
设$U$为开集，设$[\alpha, \beta]$为紧致区间，设$\varphi \colon [\alpha, \beta] \times U \to \mathbb{C}$为连续函数，且对每个$t$，$z \mapsto \varphi(t, z)$在$U$上全纯。则
$$ F(z) = \int_\alpha^\beta \varphi(t, z) \, dt $$
在$U$处是全纯的。
:::

::: proof
在闭圆盘$\bar D \subseteq U$上，函数$\varphi$在紧集$[\alpha, \beta] \times \bar D$上一致连续（@thm:mcont-heine-cantor），因此$F$在$\bar D$上连续，从而在$U$上也连续。设$T \subseteq U$为一个闭三角形。$\partial T$的每条边都是线段$z(s)$，其中$0 \le s \le 1$。在正方形$[\alpha, \beta] \times [0, 1]$上，函数$\varphi(t, z(s)) z'(s)$连续。对它的实部和虚部分别用菲比尼定理（@thm:fubini-box），可以交换积分次序：
$$ \oint_{\partial T} F(z) \, dz = \int_\alpha^\beta \oint_{\partial T} \varphi(t, z) \, dz \, dt = 0 , $$
对每个$t$都可由@thm:cint-goursat得到。因此$F$是全纯的，依据是@thm:cif-morera。
:::

::: lean prop:cif-integral-holomorphic
:::

例如，$F(z) = \int_0^1 e^{tz} \, dt$是整函数。对于$z \neq 0$，它等于$(e^z - 1)/z$，因此该商式可延拓为一个整函数，在$0$处取值为$1$。

::: check chk:cif-morera
1. $f_n(z) = z^n$在$\mathbb{D}$上是否局部一致收敛？在$\bar{\mathbb{D}}$上是否局部一致收敛？在$\mathbb{D}$上的极限是什么？
2. 证明$\sum_{n \ge 1} z^n / n^2$在$\mathbb{D}$上是全纯的，并将其导数表示为级数。
3. 设 $f(x) = \sum_{n \ge 1} 2^{-n} \cos(4^n x)$ 在 $\mathbb{R}$ 上。为何 @thm:cif-weierstrass 不能说明 $f$ 可导？
:::
