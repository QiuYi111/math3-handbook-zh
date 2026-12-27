---
title: 二阶变分与邦内-迈尔斯定理
---

本章中$R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$，所以单位球面的曲率为$+1$。每段大圆弧都是测地线。但如果它长于半圈，我们可以把它中点推向一侧，它就会变短（@fig:svar-opening）。

::: figure fig:svar-opening {fig=g8-svar-opening width=1.0}
(a) 单位球面上长为$L = 4$的一段弧，以及三条端点相同的曲线。曲线高出弧的高度为$\varepsilon \sin\frac{\pi t}{L}$，分别对应$\varepsilon = 0.2$、$0.4$和$0.6$。(b) 它们的长度$3.985$、$3.941$和$3.872$，画在长度随$\varepsilon$变化的曲线上。虚线抛物线是二阶项$4 - 0.383 \, \varepsilon^2$。
:::

测地线长度的一阶变分是$0$。二阶变分则能看出不同测地线之间的差别，正曲率会使这个二阶变分为负。因此，正曲率限制了最短曲线的长度，也就限制了空间的大小。本章证明 Bonnet–Myers 定理：若一个完备流形满足$\operatorname{Ric} \ge (n-1)k > 0$，则它是紧致的，其直径至多为$\pi/\sqrt{k}$，且基本群有限。

## 目标

学完本章后，你可以：

- 计算能量与长度的二阶变分，也适用于端点位于子流形的情况；
- 判断共轭点，直至测地线在邻近曲线中为最短路径为止；
- 求一条测地线的指标，它由共轭点确定。
- 求简单空间中一点的割迹，并借此描述流形。
- 证明 Bonnet–Myers 定理，并用它排除某些度量；
- 证明 Synge 和 Frankel 的定理，针对正截面曲率的情形。
- 用程序计算指标和割点。

## 先决条件

第2章：平行移动。第3章：一阶变分（@thm:rgeo-first-variation）与 Gauss 引理（@thm:rgeo-gauss-lemma）。第4章：截面曲率、Ricci 曲率与第二基本形式（@def:rcur-second-form）。第5章：Jacobi 场与共轭点。第6章：Hopf–Rinow 定理（@thm:hori-hopf-rinow）、覆叠空间，以及某一类中的最短闭测地线（@thm:hori-closed-geodesic）。G5：基本群与万有覆叠。
