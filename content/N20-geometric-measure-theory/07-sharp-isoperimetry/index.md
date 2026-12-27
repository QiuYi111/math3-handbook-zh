---
title: 等周不等式
---

在边界长度相同的所有平面图形中，圆盘的面积最大。在体积相同的所有立体中，球的表面积最小。@fig:isop-opening展示了五个周长相同的图形。本章对$\mathbb{R}^n$中所有可测集合证明这一定理，并说明只有球是最优的。

::: figure fig:isop-opening {fig=n20-isop-opening width=0.95}
四个正多边形和一个圆盘。每条边界的长度都是$2\pi$。图中数字是面积，它们逐渐接近圆盘的面积$\pi = 3.142$。
:::

有好几种证明，各有各的用处。对称化让集合逐步变得更规整。两个集合之间的映射把不等式化为算术平均与几何平均之间的不等式。集合之和则从导数的角度给出这个不等式。由该定理还能得到 Sobolev 不等式的最佳常数，以及鼓的最优形状。

## 目标

学完本章后，你可以：

- 沿某个方向对一个集合进行对称化，并比较两个周长；
- 计算两个密度之间的 Knothe 映射；
- 用最佳常数证明等周不等式，并找出所有取等号的集合。
- 证明布鲁恩-闵可夫斯基不等式及普雷科帕-莱因德勒不等式。
- 利用余面积公式，由集合的不等式推导出函数的不等式；
- 将一个函数与其对称重排进行比较，并证明Faber-Krahn不等式。
- 计算周长的第一变分，分别考虑有体积约束和无体积约束的情形；
- 寻找方向依赖的周长下的最优形状；
- 计算多边形的对称化以及多边形的首个特征值。

## 预备知识

来自N6：Tonelli定理和分层公式（@thm:fub-tonelli, @prop:fub-layer-cake），收敛定理（@thm:mct-monotone, @thm:mct-dominated, @thm:mct-fatou），Hölder不等式（@thm:lsp-holder），以及极坐标（@thm:cvar-polar）。来自N2：均值不等式（@prop:lag-am-gm）。来自N3：反函数定理和隐函数定理（@thm:bder-inverse-function, @thm:bder-implicit-function）。来自N11：Sobolev空间（@def:esb-sobolev-space, @prop:esb-local-approximation, @thm:esb-complete）和特征值（@thm:eei-spectrum）。来自N7：弱极限（@thm:wtop-reflexive-ball, @cor:wtop-lower-semicontinuous）。

来自第1章：向量测度的全变差（@thm:hcov-vector-riesz）。来自第3章：水平集与管状邻域（@prop:arco-level-sets、@prop:arco-tubes）。来自第6章：周长及其下半连续性（@def:fper-perimeter、@prop:fper-semicontinuous），集合附近的光滑集合（@cor:fper-smooth-sets），余面积公式（@thm:fper-coarea），以及结构定理（@thm:fper-degiorgi）。

符号约定与第6章一致。特别地，$|E|$是体积，$P(E)$是周长，$\nu_E$是约化边界$\partial^*E$上的外法向量，$\rho_\varepsilon$是磨光核。本章中$n \ge 2$，除非正文另有说明。单位球的表面积为$n \omega_n$，因此$P(B(x, r)) = n \omega_n r^{n-1}$。
