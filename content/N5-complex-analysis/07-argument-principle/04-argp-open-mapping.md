---
title: 局部图像与开映射定理
---

一个非常数实函数，例如$x^2$，可以将一个开区间映射到一个半闭区间：$(-1, 1)$映射到$[0, 1)$。但一个在区域上非常数的全纯函数无法实现这一点。在每个点附近，经过坐标变换后，它看起来像一个幂函数$z \mapsto z^m$，且$z^m$覆盖了关于$0$的一个整个圆盘。

## 局部形式

::: theorem thm:argp-local-form (全纯函数的局部形式)
设$f$在$a$附近全纯，且$f - f(a)$在$a$处有阶为$m \ge 1$的零点。

1. 它有一个圆盘$D(a, \rho)$和一个全纯函数$\varphi$，具有$\varphi(a) = 0$、$\varphi'(a) \ne 0$和$f(z) = f(a) + \varphi(z)^m$。
2. 存在$\varepsilon > 0$和$\delta > 0$，使得每个$w$满足$0 < |w - f(a)| < \delta$时，在$D(a, \varepsilon)$中恰好有$m$个原像，且在每个原像处有$f' \ne 0$。
:::

::: proof
第一部分：由@prop:cif-factor知，$f(z) - f(a) = (z - a)^m g(z)$是全纯的，且$g$和$g(a) \ne 0$。选取$\rho$，使得$g$在$D(a, \rho)$上无零点，且$D(a, \rho)$位于该区域内部。一个圆盘是单连通的，因此由@cor:cint-log-simply-connected可知，在$D(a, \rho)$上存在一个全纯函数$h$，满足$h^m = g$，且$h(a) \ne 0$。函数$\varphi(z) = (z - a) h(z)$具有$\varphi^m = (z - a)^m g$，$\varphi(a) = 0$和$\varphi'(a) = h(a) \ne 0$。

部分2. $f - f(a)$的零点，以及对于$m \ge 2$，$f'$的零点是孤立的（@prop:cif-zeros-isolated）；对于$m = 1$，是（$f'(a) \ne 0$）。因此存在$\varepsilon > 0$，使得$\bar D(a, \varepsilon)$位于定义域内，$f(z) \ne f(a)$对$0 < |z - a| \le \varepsilon$成立，且$f'(z) \ne 0$对$0 < |z - a| \le \varepsilon$成立。令$\delta = \min_{|z - a| = \varepsilon} |f(z) - f(a)| > 0$。对于$|w - f(a)| < \delta$，在$C(a, \varepsilon)$上比较$F = f - f(a)$与$G = f - w$：$|F - G| = |w - f(a)| < \delta \le |F|$。由@thm:argp-rouche知，$f - w$在$D(a, \varepsilon)$中有$m$个零点，计入重数。对于$w \ne f(a)$，其中任何一个都不是$a$，所以在每一点处有$f' \ne 0$，且每个零点都是单零点。因此有$m$个不同的前像。
:::

::: lean thm:argp-local-form
:::

所以在坐标$\zeta = \varphi(z)$中，该映射是$\zeta \mapsto f(a) + \zeta^m$。@fig:argp-local-form展示了$w = z^3$：三个夹角为$2\pi/3$的扇形，在$0$处，被映射到一个去除了中心的圆盘上，且每个$w_0 \ne 0$在每个扇形中都有一个原像。

::: figure fig:argp-local-form {fig=n5-argp-local-form width=1}
(a) 单位圆盘被切成三个夹角为$2\pi/3$的扇形，以及$w_0 = \frac12 e^{0.6 i}$的三个立方根$z_1$、$z_2$、$z_3$。(b) $w = z^3$的像。每个扇形都被映到去掉虚线半径的这个圆盘上，所以每个$w_0 \ne 0$都有三个原像。
:::

## 开映射定理

::: theorem thm:argp-open-mapping (开映射定理)
设$U$为一个区域，$f$在$U$上全纯且非常数。则$f(V)$对每一个开集$V \subseteq U$都是开集。
:::

::: proof
设$a \in V$。若$f - f(a)$在以$a$为中心的圆盘上恒为$0$，则由@thm:cif-identity知$f$在$U$上为常数。因此$f - f(a)$在$a$处有某个有限阶$m \ge 1$的零点。从@thm:argp-local-form中取$\varepsilon$和$\delta$，使$\varepsilon$足够小，满足$D(a, \varepsilon) \subseteq V$。$D(f(a), \delta)$中的每个$w$在$D(a, \varepsilon)$中都有一个原像，故$D(f(a), \delta) \subseteq f(V)$。
:::

::: lean thm:argp-open-mapping
:::

我们称@thm:argp-open-mapping为**全纯函数的开映射定理**。@fig:argp-open显示了该证明在像中给出的圆盘。

::: figure fig:argp-open {fig=n5-argp-open width=1}
(a) 单位圆盘内的点$a = 0.3 + 0.3i$和圆盘$D(a, 0.25)$。(b) 单位圆在$f(z) = z^2 + z$下的像，$C(a, 0.25)$的像，以及圆盘$D(f(a), \delta)$，其中$\delta \approx 0.36$是从$f(a)$到该像的距离。小圆盘的像包含$D(f(a), \delta)$。
:::

该定理再次给出最大模原理（@thm:cif-maximum-modulus）。如果$|f|$在$a \in U$处取得最大值，开集$f(U)$将包含以$f(a)$为中心的圆盘，而该圆盘内存在模更大的点。同样地，$\operatorname{Re} f$和$\operatorname{Im} f$在$U$上没有局部最大值，也没有局部最小值，除非$f$为常数。

## 单叶函数及其反函数

::: definition def:argp-univalent (单叶函数)
开集$U$上的**单叶函数**是单射的全纯函数$f \colon U \to \mathbb{C}$。
:::

::: lean def:argp-univalent
:::

::: proposition prop:argp-univalent-derivative (单叶函数的导数) {lean="none: needs the exact number of the preimages near a zero of the derivative; the proof is long"}
若$f$在$U$上单叶，则$f'(z) \ne 0$对所有$z \in U$成立。
:::

::: proof
设 $a \in U$。函数 $f$在 $a$附近不是常数，因为它是一对一的。若 $f'(a) = 0$，则 $f - f(a)$在 $a$处有阶为 $m \ge 2$的零点，且由 @thm:argp-local-form知，每个接近 $f(a)$但不同于 $f(a)$的值，在 $a$附近被取到 $m$次。这与单射性矛盾。
:::

实函数$x^3$是单射，但$(x^3)' = 0$在$0$处成立，因此该命题没有实数情形。逆命题不成立：$(e^z)' \ne 0$，但$e^z$只在较小的集合上单叶，例如带形$|\operatorname{Im} z| < \pi$。

::: theorem thm:argp-inverse (单叶函数的反函数) {lean="none: rests on prop:argp-univalent-derivative"}
设$f$在开集$U$上单叶。则$V = f(U)$是开集，其反函数$f^{-1} \colon V \to U$是全纯的，且
$$ (f^{-1})'(w) = \frac{1}{f'(f^{-1}(w))} . $$ {#eq:argp-inverse-derivative}
:::

::: proof
在$U$的每个连通分支上，函数$f$都不是常数，因此可在该分支上应用开映射定理。故$V$是开集，且$f$把$U$的每个开子集映入一个开集。这说明$g = f^{-1}$是连续的。设$w_0 \in V$且$z_0 = g(w_0)$。对满足$w \ne w_0$的$w \to w_0$，有$z = g(w) \to z_0$满足$z \ne z_0$，且
$$ \frac{g(w) - g(w_0)}{w - w_0} = \frac{z - z_0}{f(z) - f(z_0)} \to \frac{1}{f'(z_0)} , $$
因为由@prop:argp-univalent-derivative知$f'(z_0) \ne 0$。
:::

N3的逆函数定理（@thm:bder-inverse-function）要求导数可逆，并给出局部逆。这里，在$U$上的单射性给出了在整个$f(U)$上的逆，而导数条件自动满足。

::: check chk:argp-open-mapping
1. 证明$f(z) = z^2$在任何包含$0$的圆盘上都不是单叶的，但它在右半平面上是单叶的。
2. 设$f$在区域$U$上全纯，且$|f|$为常数。利用@thm:argp-open-mapping可证$f$为常数。
3. 求单位圆盘在$z \mapsto z^2$作用下的像，并验证该像为开集。
:::
