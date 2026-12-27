---
title: 复数乘法初探
---

方格的$\mathbb{Z}[i]$在乘以四分之一转的$i$时映到自身。三角的$\mathbb{Z}[\omega]$（其中$\omega = (-1 + \sqrt{-3})/2$）在三分之一转的$\omega$（@fig:cmul-opening）作用下映到自身。一般的格没有这种对称性。

::: figure fig:cmul-opening {fig=t4-cmul-opening width=0.95}
左图：$\mathbb{Z}[i]$在圆盘$|z| \le 2.3$中的21个点，以及把点$2 + i$映射到$-1 + 2i$的四分之一转$z \mapsto iz$。右图：$\mathbb{Z}[\omega]$在同一圆盘中的19个点，以及把$2$映射到$2\omega$的$z \mapsto \omega z$次旋转，旋转$120$度。
:::

由第8章，这两个格对应于$\mathbb{C}$上的曲线$y^2 = x^3 - x$和$y^2 = x^3 + 1$，而旋转是$\mathbb{Z}$之外的自同态。具有这类额外自同态的曲线称为具有复乘的曲线。它们的格是$\mathbb{Z} + \mathbb{Z}\tau$，其中$\tau$是二次方程的根，它们的自同态环是虚二次域中的整环。

高斯类数$h(D)$，由二元二次型定义，计数具有给定阶的格点。值$j(\tau)$是次数为$h(D)$的代数整数，仅当有13个阶时为有理数。其中之一解释了为何$e^{\pi\sqrt{163}}$接近$10^{-12}$的整数。在$\mathbb{F}_p$上，复乘法证明了高斯关于$y^2 = x^3 - x$上点数的公式。

## 目标

学完本章后，你可以：

- 求格的同态环，并判断$\mathbb{C}$上的曲线是否具有复乘；
- 计算虚二次域中一个整环的判别式与导子；
- 将一个正定二元二次型约化，列出某一判别式的所有约化型，并求出类数；
- 用$q$-级数计算虚二次域$\tau$的$j(\tau)$，并求小判别式的希尔伯特类多项式；
- 计算$y^2 = x^3 - x$和$y^2 = x^3 + 1$在$\mathbb{F}_p$上的点数，基于$p$的因式分解。

## 预备知识

从第2章，你需要j不变量（@def:glaw-j-invariant）和@thm:glaw-j-classifies。从第6章，你需要弗罗贝尼乌斯自同态（@def:ecff-frobenius）、它的迹（@def:ecff-trace）、哈塞界（@thm:ecff-hasse）和超奇异曲线（@def:ecff-supersingular）。从第8章，你需要位似格（@def:ctor-homothetic）、@thm:ctor-j-agree和环面之间的映射（@thm:ctor-maps）。从第9章，你需要自同态环（@def:isog-endomorphism-ring）及其分类（@thm:isog-endomorphism-classification）。

从N5第13章，你需要模群（@def:ell-modular-group）、它的基本域（@prop:ell-fundamental-domain）和模j不变量（@def:ell-j-invariant）。从A4，你需要二次整数环（@def:idom-quadratic-ring）和理想（@def:rng-ideal）。从T1，你需要高斯整数（@def:sqs-gaussian-integer）和两平方和的计数（@prop:sqs-r2）。从A1，你需要二次型。
