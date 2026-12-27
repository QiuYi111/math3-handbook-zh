---
title: 柯西积分公式及其推论
---

设$f$在闭单位圆盘的一个邻域内全纯，且$z$为单位圆内的一个点。将柯西定理应用于商式$f(\zeta)/(\zeta - z)$，可得值$f(z)$作为圆周上的积分。该积分是$f$在圆周上取值的平均，权重为$1/(\zeta - z)$，而@fig:cif-opening说明了这些权重。在中心处，圆周上所有点的贡献相等。靠近圆周时，最接近中心的点的值权重最大。

::: figure fig:cif-opening {fig=n5-cif-opening width=1}
(a) 单位圆和它内部的三点$z = 0$、$0.5$、$0.8$。(b) 对$\zeta = e^{it}$，该公式把$f(\zeta) \, d\zeta$乘以$1/(\zeta - z)$，三个点处的模如后所示。$z = 0$时，圆上所有点权重相同。当$z$向圆周移动时，靠近$z$的$f$值权重增大，最大可达$1/(1 - z)$，而远侧各点的权重减小。
:::

这一个公式改变了整个理论。变量$z$只出现在因子$1/(\zeta - z)$中，而该因子是关于$z$的几何级数。因此，全纯函数在其定义域内的每个圆盘上都有各阶导数和泰勒级数。积分估计给出了各阶导数的估计。由此可得 Liouville 定理、代数基本定理的证明、零点的孤立性、恒等定理以及最大模原理。本章最后给出 Dixon 关于循环的柯西定理的证明，以及一个由圆周上的函数值计算泰勒系数的程序。

## 目标

学完本章后，你可以：

- 用柯西公式计算形如$\oint f(\zeta) (\zeta - z)^{-n-1} \, d\zeta$的积分，其中涉及$f$及其导数；
- 证明一个全纯函数是解析的，并从到最近奇点的距离求出其泰勒级数的收敛半径。
- 用柯西估计证明利奥维尔定理及其多项式形式，并证明代数基本定理；
- 用 Morera 定理证明一个函数是（即证明函数）全纯，并证明全纯函数的局部一致极限也是全纯的；
- 求零点的阶，并利用恒等定理将实轴上的恒等式扩展到平面；
- 用最大模原理求$|f|$在紧集上的最大值和最小值；
- 陈述并证明循环的柯西定理及公式，使用迪克森论证。
- 用离散柯西公式计算泰勒系数，并依据混叠误差和舍入误差选择半径和点数。

## 先决条件

第3章中需要用到：围道积分及其估计、带一个例外点的圆盘上的柯西定理、Goursat 定理和曲线的指数（@thm:cint-estimate，@thm:cint-cauchy-disc，@thm:cint-goursat，@def:cint-index，@thm:cint-index-integer，@thm:cint-general）。第2章中需要用到：幂级数及其导数（@thm:cps-holomorphic，@prop:cps-m-test）。第1章中需要用到：全纯函数和柯西-黎曼方程（@def:hol-holomorphic，@thm:hol-cauchy-riemann）。N3 中需要用到：紧致性、连通性和一致收敛性（@thm:cpt-heine-borel，@def:mcon-connected，@thm:mcont-heine-cantor，@def:nsp-uniform-convergence，@thm:nsp-uniform-limit）。
