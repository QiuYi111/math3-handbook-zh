---
title: 哈代-利特尔伍德极大函数
---

取块$f = 1_{[0, 1]}$和直线上的点$x$。以$x$为中心的哪个区间有$f$的最大平均值？对于$x = 2$，该区间必须延伸到块的左端；以$2$为中心的最佳区间是$(0, 4)$，其平均值是$\frac14$。如果$x$可以位于区间中的任何位置，那么具有小$\varepsilon > 0$的$(0, 2 + \varepsilon)$更好，其平均值可以任意接近$\frac12$。@fig:hmx-opening展示了每个$x$的两个最大平均值。

::: figure fig:hmx-opening {fig=n13-hmx-opening width=0.95}
块$f = 1_{[0, 1]}$，阴影部分，及其最大平均值。左：在中心为$x$的区间上。最大平均值高于$\alpha = \frac14$的集合是$(-1, 2)$，其长度为$3$。右：在包含$x$的所有区间上。该集合是$(-3, 4)$，其长度为$7$。
:::

N6 证明了关于球上最大平均值的两个事实。它仅在测度至多为$3^n \lVert f \rVert_1 / \alpha$的集合上高于$\alpha$，并且对$1 < p \le \infty$，其$L^p$范数至多是$f$范数的常数倍。本书的证明需要更多：用立方体代替球、其他测度、矩形、权，以及在$p = 1$处的精确损失。

## 目标

学完本章后，你可以：

- 用高平均值的最大二进立方体读出带常数$1$的弱界，并将它们与球比较；
- 用函数取大值的集合的大小来度量函数，并使用弱空间$L^p$；
- 证明 Besicovitch 覆盖定理，并证明一个 Radon 测度关于另一个可微；
- 判断$Mf$在球上何时可积，并证明带权的$Mf$的界；
- 证明矩形上平均值的$L^p$界，并说明这些界在哪里失效；
- 通过$Mf$控制一个卷积，并证明泊松扩展具有非切向极限；
- 在线性时间内计算表格的最大函数。

## 预备知识

从N6起，你需要最大函数（@def:ldiff-maximal）及其两个界限（@thm:ldiff-maximal-inequality、@prop:ldiff-maximal-lp），以及勒贝格定理（@thm:ldiff-lebesgue-differentiation）。你还需要分层公式（@prop:fub-layer-cake）、托内利定理（@thm:fub-tonelli）、赫尔德不等式（@thm:lsp-holder）和极坐标（@thm:cvar-polar）。第1.5节使用了拉东测度（@def:rmk-radon、@thm:rmk-regular）和勒贝格分解（@thm:radn-lebesgue-decomposition）。第1.8节使用了来自N8的高斯变换（@thm:ftr-gaussian）。

如同前言所述，$|E|$是$E$的勒贝格测度，$B_r(x)$是以$x$为球心、半径为$r$的开球，且$\omega_n = |B_1(0)|$。$f$的平均值是$|f|$的平均值，因此$f$可以是实数或复数。高度是一个数$\alpha > 0$。
