---
title: 哪些映射是稳定的
---

模型从不完全精确，任何从中得出的结论只有在模型发生微小变化时仍能成立才具有价值。本节对映射中的“微小变化”和“保持成立”作出严格定义，并说明变化的大小必须通过导数来衡量。

## C¹ 距离

我们研究闭区间上的映射，研究圆周$S^1 = \mathbb{R}/\mathbb{Z}$、环面$T^2 = \mathbb{R}^2/\mathbb{Z}^2$和$\mathbb{R}^n$的开集上的映射。在圆周和环面上，一个映射由提升（@def:orb-lift）来描述，且次数相同的两个映射，其提升之差具有周期性。

::: definition def:sst-c1-distance (C¹ 距离)
设$f$和$g$是$C^1$映射，定义在闭区间或开集$U \subseteq \mathbb{R}^n$上。它们的**C¹距离**是
$$ d_1(f, g) = \sup_x \lVert f(x) - g(x) \rVert + \sup_x \lVert Df(x) - Dg(x) \rVert , $$ {#eq:sst-c1-distance}
其中上确界在定义域上取，可能为无穷大。对于$S^1$或$T^2$上的映射，$d_1(f, g)$是在$f$和$g$的提升$F$和$G$满足$F - G$具有周期性的条件下，取@eq:sst-c1-distance的最小值。若不存在这样的提升，则$d_1(f, g) = \infty$。
:::

第一项衡量函数值的移动，第二项衡量导数的移动。对于区间上的映射，取$f(x) = \frac x2$和$g(x) = \frac x2 + 0.01 \sin 10x$时，第一项为$0.01$，第二项为$0.1$（@exr:sst-c1-distance）。对于圆周，对提升的条件说明$f$和$g$次数相同，而取出所有提升中的最小值，就消除了对整数选择的影响。

## 结构稳定性

由@thm:orb-conjugacy-keeps可知，共轭将轨道映射为轨道，将周期点映射为具有相同周期的周期点，并保持密度与收敛性。两个共轭映射在不同坐标下具有相同的动力学行为。当每个接近它的映射都具有这种相同的动力学行为时，称该映射是稳定的。

::: definition def:sst-structurally-stable (结构稳定性)
设$M$为一个闭区间，$S^1$或$T^2$。一个$C^1$映射$f$：$M$是**结构稳定的**，如果存在一个$\varepsilon > 0$，使得每一个$C^1$映射$g$：$M$，且满足$d_1(f, g) < \varepsilon$，都与$f$通过$M$的一个同胚（@def:orb-conjugacy）共轭。对于微分同胚，$g$取遍$M$的所有微分同胚。
:::

共轭是同胚，而不是微分同胚。光滑共轭会保持所有周期点的乘子，而对$f$做微小改变会使乘子发生变化，因此光滑共轭的要求过严，无法保证稳定性。

圆周上的旋转不是结构稳定的。若$\alpha$是有理数，则$R_\alpha$的每个点都是周期的；若$\alpha$是无理数，则没有周期点（@thm:orb-irrational-rotation）。每个旋转$R_\alpha$旁边都有另一类旋转$R_\beta$，$\beta$为另一类，并且可以任意接近它，当$|\alpha - \beta| \le \frac12$时距离为$d_1(R_\alpha, R_\beta) = |\alpha - \beta|$。$[0, 1]$上的恒等映射也不稳定：每个点都是不动点，而$x \mapsto x + \varepsilon x(1 - x)$的不动点只有$0$和$1$。

## 导数必须接近的原因

能否只用@eq:sst-c1-distance的第一项，即$C^0$距离，来衡量$f$的变化？下一个例子表明，这样允许的变化太大了。

::: example ex:sst-c0-too-weak (接近的值，许多不动点)
设$f(x) = \frac x2$定义在$\mathbb{R}$上，并且对$0 < \varepsilon < 1$令
$$ g_\varepsilon(x) = \frac x2 + \varepsilon \sin \frac{x}{\varepsilon^2} . $$
于是$\sup |g_\varepsilon - f| = \varepsilon$，所以$g_\varepsilon \to f$在$C^0$距离下。映射$f$有一个不动点，即汇点$0$。$g_\varepsilon$的不动点满足$\frac x2 = \varepsilon \sin(x/\varepsilon^2)$，因此位于$[-2\varepsilon, 2\varepsilon]$内。在这个区间上，正弦函数大约经过$4\varepsilon / (2\pi\varepsilon^2) = 2/(\pi\varepsilon)$个周期。直线$\frac x2$与每个周期相交两次，除两端的周期外，因此$g_\varepsilon$大约有$4/(\pi\varepsilon)$个不动点。共轭保持不动点的个数，所以$g_\varepsilon$与$f$不共轭。导数$g_\varepsilon'(x) = \frac12 + \varepsilon^{-1} \cos(x/\varepsilon^2)$的最大值可达$\varepsilon^{-1}$，所以$d_1(f, g_\varepsilon) = \varepsilon + \varepsilon^{-1}$很大。
:::

$C^1$距离排除了这样的映射，因为导数的微小变化不可能把一个满足$|f'| \le \frac12$的映射变成斜率达$\pm\varepsilon^{-1}$的映射。

## 本章计划

@sec:sst-persistence表明，双曲不动点在映射发生微小的$C^1$变化后仍然存在，由此得到区间上的结构稳定性。环面上的猫映射（@sec:sst-cat-map）和圆周上的扩张映射（@sec:sst-expanding）有无穷多个周期点，却仍然稳定。最后两节讨论平面和曲面上的流（@sec:sst-peixoto），以及任意维数中的Morse-Smale系统（@sec:sst-morse-smale）。

::: check chk:sst-idea
1. 求$f(x) = x^2$和$g(x) = x^2 + 0.1x$在$[0, 1]$上的$d_1(f, g)$。
2. 兰兰映射$x \mapsto 2x$在$\mathbb{R}$上是否与$x \mapsto 3x$共轭？这是否与光滑共轭保持乘数这一说明相矛盾？
3. 证明：对圆周上的每个旋转，在$C^1$距离下都有任意接近它、但不与它共轭的旋转。
:::
