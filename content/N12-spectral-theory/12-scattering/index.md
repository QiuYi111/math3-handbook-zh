---
title: 散射理论与波算子
---

向势阱发射一个波包。一部分穿过势阱，一部分被反射回来；经过长时间后，这两部分都像自由波包一样运动（@fig:scat-opening）。本章将$|t|$很大时的运动$e^{-itH}$与自由运动$e^{-itH_0}$进行比较。这种比较给出波算子和散射算子，并给出可计算的一维透射系数和反射系数。

::: figure fig:scat-opening {fig=n12-scat-opening width=0.95}
密度$|\psi(x, t)|^2$描述一个平均波数为$0.4$、从$x = -48$出发的波包，它在$H = -\frac{d^2}{dx^2} - \operatorname{sech}^2 x$下演化，各图对应$t = 0, 30, 60, 90, 120$（由下至上）。势阱画在底部。在$t = 120$时，质量$0.736$位于势阱右侧，$0.264$位于左侧。
:::

## 目标

学完本章后，你可以：

- 定义波算子，并证明它们将$H$与$H_0$相互关联；
- 例如通过 Cook 方法证明波算子存在，比如对$V \in L^2(\mathbb{R}^3)$；
- 阐述渐近完备性及其主要定理。
- 计算点相互作用、方阱以及$\operatorname{sech}^2$阱的透射系数和反射系数；
- 把共振当作$t(k)$的极点来求，并用传递矩阵计算透射系数和反射系数。

## 先决条件

第三至第五章：谱子空间 $\mathcal{H}_{ac}$ 和 $\mathcal{H}_{pp}$（@def:spbd-spectral-types），拉普拉斯算子作为乘法算子（@prop:spub-laplacian），Stone 定理与 RAGE 定理（@thm:ston-stone，@thm:ston-rage）。第七章：Kato–Rellich 定理（@thm:krel-kato-rellich）和点相互作用（@prop:krel-delta）。N8：薛定谔核及其色散界（@prop:fpde-dispersion）。

如前，$\langle x, y \rangle$关于$y$是线性的，$-\Delta$是乘法算子$4\pi^2 |\xi|^2$。$H_0 = -\Delta$作用在$H^2(\mathbb{R}^n)$上，所以$u(t) = e^{-itH_0} f$满足$i u_t + \Delta u = 0$。在一维中，平面波为$e^{ikx}$，能量为$k^2$。
