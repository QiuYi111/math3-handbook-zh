---
title: 链接：绕数
---

N2用线积分计算闭合曲线绕一点转的次数，N5和N10则各用自己的方法计算曲线或圆映射的转数。本节说明，这些计数都是@sec:fgrp-circle的度。后面的章节不依赖这个结果。

## 度就是绕数 {#sec:fgrp-link-winding link=N2,N5,N10}

N2把轨迹外一点$\mathbf{p}$绕闭合分段光滑曲线$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$的绕数$w(\boldsymbol{\gamma}, \mathbf{p})$定义为角度场线积分的$1/2\pi$倍（@def:winding-number，@eq:li-winding）。设$\hat{\gamma}(s) = \boldsymbol{\gamma}(a + s(b - a)) - \mathbf{p}$，它是$\mathbb{R}^2 \setminus \{ 0 \}$中的回路。

::: proposition prop:fgrp-winding-degree (绕数与度) {lean="none: the statement uses the winding number of a loop in the plane around a point, which Mathlib does not have"}
$w(\boldsymbol{\gamma}, \mathbf{p}) = \deg \hat{\gamma}$，即$\hat{\gamma}$绕$0$的度。
:::

::: proof
@thm:winding-integer的证明构造了一个连续函数$\theta \colon [a, b] \to \mathbb{R}$，满足$\boldsymbol{\gamma}(t) - \mathbf{p} = r(t)(\cos\theta(t), \sin\theta(t))$，其中$r(t) > 0$，并且$\theta(b) - \theta(a) = 2\pi \, w(\boldsymbol{\gamma}, \mathbf{p})$。所以$s \mapsto \theta(a + s(b - a)) / 2\pi$是回路$\hat{\gamma} / |\hat{\gamma}|$的一个提升，这里的“提升”是@sec:fgrp-circle中定义的。由@def:fgrp-loop-degree可知，它的度是$(\theta(b) - \theta(a)) / 2\pi = w(\boldsymbol{\gamma}, \mathbf{p})$。
:::

因此，度把绕数推广到线积分没有意义的连续闭合曲线。它也解释了$w$的变化规律。把$\mathbf{p}$沿一条不经过轨迹的路径$\mathbf{q}(t)$移动。用$\mathbf{q}(t)$代替$\mathbf{p}$得到的回路$\hat{\gamma}$构成一个同伦，同伦中每个回路都在$\mathbb{R}^2 \setminus \{ 0 \}$中，所以由@lem:fgrp-degree-homotopy可知它们的度相同。于是$w(\boldsymbol{\gamma}, \cdot)$在轨迹补集的每个路径连通分支上取常值。对@fig:li-winding-number中的蚶线，它分别取$2$、$1$和$0$。

N5用@def:cint-index的指标$n(\gamma, a) = \frac{1}{2\pi i} \oint_\gamma dz / (z - a)$来计算零点。对$a = 0$，写成$z = x + i y$。那么$dz / z = (x \, dx + y \, dy) / (x^2 + y^2) + i (-y \, dx + x \, dy) / (x^2 + y^2)$。它的实部是$\log |z|$的梯度，所以沿闭合曲线的积分为$0$，虚部则是角度场。所以$n(\gamma, 0) = w(\gamma, 0)$。于是幅角原理（@thm:argp-argument-principle）写成@eq:argp-winding的形式，说明$f$在$\gamma$内部的零点数减去极点数，等于回路$f \circ \gamma$绕$0$的度。@cor:fgrp-algebra的证明对多项式和一个大圆用了这个计数，只是用同伦代替积分。

N10把圆写成$\mathbb{S} = \mathbb{R}/\mathbb{Z}$，并用满足$F(x + 1) = F(x) + d$的提升$F$来定义圆映射$f$的度$d$（@def:orb-degree）。在N10中由$p$诱导的同胚$\mathbb{S} \cong S^1$下，$F$在$I$上的限制就是回路$s \mapsto f(p(s))$的提升。所以N10的度是$F(1) - F(0)$，也就是这个回路的度。

::: example ex:fgrp-cubic (三次多项式的零点计数)
设$g(z) = z^3 + \frac12 z$，并设$\gamma_r(s) = r e^{2\pi i s}$。在圆周$|z| = \frac12$上有$|z^3| = \frac18 < \frac14 = |\frac12 z|$。所以对$t \in I$，$g_t(z) = t z^3 + \frac12 z$在圆周上没有零点；仿照@cor:fgrp-algebra的证明可得$\deg(g \circ \gamma_{1/2}) = \deg(\frac12 \gamma_{1/2}) = 1$。在圆周$|z| = 1$上有$|\frac12 z| = \frac12 < 1 = |z^3|$，同伦$z^3 + \frac{t}{2} z$给出$\deg(g \circ \gamma_1) = \deg \omega_3 = 3$。由幅角原理，$g$在圆盘$|z| < \frac12$内有一个零点，在$|z| < 1$内有三个零点（计重数）。这与它的零点$0$、$\pm i / \sqrt{2}$一致，其中$1 / \sqrt{2} \approx 0.707$。比较这两项，就是鲁歇定理（@thm:argp-rouche）的思想。测试`TestCubicImage`在每条像曲线上取$64$个点，连成多边形回路，两种算法得到相同的度：$1$和$3$。
:::

::: check chk:fgrp-link-n2
1. 设$\boldsymbol{\gamma}$绕单位圆两圈。$w(\boldsymbol{\gamma}, (\tfrac12, 0))$和$w(\boldsymbol{\gamma}, (2, 0))$分别是多少？
2. 设$f(z) = z^3$，设$\gamma$为单位圆。$f \circ \gamma$的次数是多少？幅角原理说明了什么？
:::
