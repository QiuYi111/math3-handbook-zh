---
title: 本奇和斯温纳顿-戴尔猜想与模性定理
---

约1960年，本奇和斯温纳顿-戴尔利用剑桥大学的EDSAC计算机，计算了椭圆曲线在多个素数下的点数。他们对直到$X$的所有好素数，作$N_p/p$的乘积，其中$N_p$是模$\mathbb{F}_p$上的点数。当曲线有更多有理点时，这个乘积增长得更快。以$\log\log X$为横坐标作图，其对数落在一条直线上，斜率就是秩（@fig:bsdm-opening）。

::: figure fig:bsdm-opening {fig=t4-bsdm-opening width=0.95}
$\prod_{p \le X} N_p/p$的对数（对好约化素数取乘积），对$\log\log X$作图，取21个界$X = 10^{k/4}$，从$10$到$10^6$。四条曲线的导数分别为11、37、389和5077，秩分别为0、1、2和3。过每条曲线的最后一个点，分别画斜率为0、1、2、3的虚线。
:::

该乘积形式上是曲线的L-函数在$s = 1$处的值。本奇和斯温纳顿-戴尔猜想：$L(E, s)$在$s = 1$处零点的阶数等于秩，他们还预测了首项系数。这个猜想一般情形下尚未证明，它是克雷研究所的千禧年难题之一。

L-函数在$s = 1$处有意义，因为定义在$\mathbb{Q}$上的椭圆曲线是模的：它们的L-函数就是权为2的尖点形式的L-函数。威尔斯、泰勒、布勒伊、康拉德和戴蒙德在1995年至2001年间证明了这一点，其半稳定情形证明了费马大定理。本章陈述这两个结果，在导数为11和37的曲线上进行验证，并概述费马大定理的证明。

## 目标

学完本章后，你将能够：

- 计算好素数和坏素数、小导数情形下的$a_p$，以及本奇和斯温纳顿-戴尔的乘积；
- 写出$L(E, s)$的欧拉乘积，并证明它在$\operatorname{Re} s > 3/2$时收敛。
- 计算$L(E, 1)$和$L'(E, 1)$，并在$y^2 + y = x^3 - x$上验证强形式；
- 定义$\Gamma_0(N)$的权为2的尖点形式，并把11级的形式与一条曲线对应起来；
- 解释弗雷曲线和里贝特定理如何证明费马大定理；
- 指出猜想中的哪些情形已被证明。

## 先决条件

需要第3章中的好约化（@def:tors-good-reduction）和最小Weierstrass方程（@sec:tors-reduction）。需要第4章中的秩（@def:mord-rank）和典范高度（@def:mord-canonical），以及其后定义的调节子。需要第5章中的Selmer群和Tate-Shafarevich群的2-部分（@def:tdsc-sha）。需要第6章中的Frobenius迹$a_p$（@def:ecff-trace）和Hasse界（@thm:ecff-hasse）。需要第8章中的实周期（@def:ctor-real-period）。第9章给出Galois在Tate模上的作用（@prop:isog-galois-gl2），其模$p$的约化就是作用在$E[p]$上。

需要N5第12章中$\zeta$的欧拉乘积（@thm:gz-euler-product）以及解析延拓。还需要伽马函数（@thm:gz-gamma-continuation）和$\zeta$的函数方程（@thm:gz-functional-equation）。需要N5第13章中的模群（@def:ell-modular-group）及其基本域（@prop:ell-fundamental-domain）。需要T1第9章中的费马大定理（@def:dio-flt）及其情形$n = 4$（@prop:dio-flt4）。
