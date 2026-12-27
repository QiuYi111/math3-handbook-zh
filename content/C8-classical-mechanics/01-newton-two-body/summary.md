---
title: 本章小结
---

- 伽利略变换保持时间间隔，也保持同时发生的事件之间的距离。每一类变换都是匀速运动、平移和旋转（@prop:nwtn-galilean-structure）。不变性迫使封闭系统的力只依赖于差值（@prop:nwtn-galilean-invariance）。
- 牛顿方程@eq:nwtn-newton对每一个初始状态给出一个运动。一个力成相反对偶的封闭系统保持其线动量（@prop:nwtn-momentum），一个保守的封闭系统保持其总能量（@thm:nwtn-energy）。
- 当只有一个自由度时，周期是积分@eq:nwtn-period。单摆满足$T(A) = 4K(\sin(A/2))$，且$T(\pi/2) = 7.416299$（@prop:nwtn-pendulum-period）。
- 在有心力场中，$\mathbf{M}$是常量，运动在一个平面内（@prop:nwtn-central-planar），且相等时间内扫过的面积相等（@cor:nwtn-areal）。距离的运动满足$U_{\mathrm{eff}}$（@prop:nwtn-effective-potential）。
- 两个物体可以约化为一个物体，其质量为约化质量$\mu$（@thm:nwtn-two-body）。
- 开普勒轨道是圆锥曲线$r = p/(1 + e\cos(\theta - \theta_0))$（@thm:nwtn-kepler-orbit），满足$T = 2\pi\sqrt{ma^3/k}$（@prop:nwtn-third-law）。
- 龙格-楞次向量$\mathbf{A}$是常量（@thm:nwtn-runge-lenz），并给出轨道（@cor:nwtn-orbit-from-a）。在所有有界轨道闭合的情形（$\mathbf{M} \ne \mathbf{0}$（@thm:nwtn-bertrand））中，只有$-k/r$和$ar^2$是可能的。
- 开普勒方程$u - e\sin u = n(t - t_0)$（@prop:nwtn-kepler-equation）只有一个根（@prop:nwtn-kepler-unique），可以用@alg:nwtn-kepler-equation求出。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbf{M}$, $M$ | 角动量及其大小 | @sec:nwtn-central |
| $U_{\mathrm{eff}}$ | 有效势能 | @sec:nwtn-central |
| $\mu$ | 约化质量 | @sec:nwtn-two-body |
| $k$, $p$, $e$ | $-k/r$的常数、参数和偏心率 | @sec:nwtn-kepler |
| $\mathbf{A}$ | 龙格-楞次向量 | @sec:nwtn-runge-lenz |
| $u$, $\ell$, $n$ | 偏近点角、平近点角和平均运动 | @sec:nwtn-kepler-equation |
