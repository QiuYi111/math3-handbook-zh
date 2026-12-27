---
title: 拉东测度与里斯表示定理
---

$\mathbb{R}$上的测度$\mu$在紧集上有限。它把在某个有界集外为零的连续函数$f$变成一个数$\int f \, d\mu$。这个映射是线性的，并且在函数$f \ge 0$上$\ge 0$。本章证明其逆：每个这样的映射都恰好来自一个正则型测度。证明的思路是先看该映射在接近集合指示函数的函数上的取值，据此求出集合的测度。@fig:rmk-opening对区间$[1, 2]$演示了这一点。

::: figure fig:rmk-opening {fig=n6-rmk-opening width=0.95}
映射$\Lambda f = \int_0^3 f(x) \, dx + \frac12 f(2)$是$[0, 3]$上的勒贝格测度再加上一个点质量$\frac12$，该点质量位于$2$（茎部）。左图：帐篷函数$T_h$，对$h = \frac12, \frac14, \frac18$，它在$[1, 2]$上取$1$，在$(1 - h, 2 + h)$外取$0$；帐篷函数$t_h$（虚线），对$h = \frac18, \frac1{16}$，它在$[1 + h, 2 - h]$外取$0$，在$[1 + 2h, 2 - 2h]$上取$1$。右图：对$h = 2^{-k}$，$k = 2, \dots, 10$，有$\Lambda T_h = \frac32 + h$和$\Lambda t_h = 1 - 3h$。它们从上方趋于$\mu([1, 2]) = \frac32$，从下方趋于$\mu((1, 2)) = 1$。
:::

这些集合位于局部紧豪斯多夫空间中，所讨论的测度是拉东测度（@sec:rmk-radon）。检验函数是紧支集连续函数，它们由乌雷松引理保证存在（@sec:rmk-cc）。映射是正线性泛函（@sec:rmk-functionals），而@sec:rmk-theorem证明了该定理。在$\mathbb{R}^n$上，紧集上有限的测度都是拉东测度，且连续函数在$L^p$中稠密（@sec:rmk-regularity）。最后两节求在无穷远处消失的连续函数空间的对偶，涉及测度的弱收敛（@sec:rmk-dual），以及群上的不变测度（@sec:rmk-haar）。

## 目标

学完本章后，你可以：

- 说出一个 Borel 测度何时是拉东测度，并用例子检验该定义；
- 在紧集与开集之间构造紧支集连续函数，并构造单位分解；
- 证明正线性泛函的里斯表示定理，并求出该泛函对应的测度。
- 证明在$\mathbb{R}^n$上，紧集上有限的测度是正则的，并用连续函数逼近$L^p$函数；
- 陈述$C_0(X)$的对偶，检验测度的弱收敛，并在群上寻找不变测度。

## 先决条件

由 G1 你需要局部紧空间、一点紧化、正规空间、乌雷松引理和单位分解（@def:tcpt-locally-compact、@thm:tcpt-one-point、@thm:sax-compact-normal、@thm:ury-urysohn、@thm:ury-partition）。由 N3 你需要$C[a, b]$上的里斯表示定理（@thm:bv-riesz）。由本卷你需要卡拉泰奥多里定理、勒贝格测度的正则性、收敛定理、$L^p$空间和带号测度（@thm:omeas-caratheodory、@thm:omeas-regularity、@thm:mct-monotone、@thm:mct-dominated、@thm:lsp-dense、@def:radn-signed）。
