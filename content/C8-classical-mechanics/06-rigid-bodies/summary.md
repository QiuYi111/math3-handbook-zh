---
title: 本章小结
---

- 具有固定点的刚体的位置构成$SO(3)$（@def:rigb-rigid-body）。欧拉角是远离两个圆的坐标（@prop:rigb-euler-chart）。
- 速度$R'$是一个向量，具有两组分量，$\boldsymbol{\Omega}$是物体中的分量，$\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$是空间中的分量（@prop:rigb-angular-velocity）。
- 惯性张量给出$T = \frac12\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega}$和$\mathbf{M} = \mathbb{I}\boldsymbol{\Omega}$。其特征值满足三角不等式（@prop:rigb-triangle）。
- 对于自由体，$\mathbf{M}_s$在空间中为常数，因此在体内的$\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$（@thm:rigb-euler-equations）。$E$和$\lvert\mathbf{M}\rvert^2$为常数（@prop:rigb-integrals）。
- 若三个转动惯量不同，关于最大或最小转动惯量轴的转动在刚体中是稳定的，而关于中间转动惯量轴的转动则不稳定（@thm:rigb-stability）。两次翻转之间的时间是一个椭圆积分（@prop:rigb-quadrature）。
- 惯性椭球在固定平面上无滑动地滚动（@prop:rigb-poinsot）。
- 兰兰顶部有三个积分（@prop:rigb-top-integrals）。其轴在两个圆之间摆动并进动（@prop:rigb-top-reduction）。
- 一个陀螺恰好可以睡觉当且仅当 $I_3^2\Omega_3^2 \ge 4I_1mgl$ (@prop:rigb-sleeping-top)。
- 旋转的乘积保持在$SO(3)$，而和一般不会（@alg:rigb-lie-step）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $R$, $\mathbf{b}$, $\mathbf{x} = R\mathbf{b}$ | 身体的位置，以及身体内与空间中的一个点 | @sec:rigb-opening |
| $\varphi, \theta, \psi$ | 欧拉角 | @sec:rigb-opening |
| $\boldsymbol{\Omega}$, $\boldsymbol{\Omega}_s$ | 机体中的角速度与空间中的角速度 | @sec:rigb-angular-velocity |
| $\mathbb{I}$, $I_1, I_2, I_3$ | 惯性张量和主惯性矩 | @sec:rigb-inertia |
| $\mathbf{M}$, $\mathbf{M}_s$ | 机体内的角动量与空间中的角动量 | @sec:rigb-inertia |
| $\sigma$ | 中轴线上$\lvert\boldsymbol{\Omega}\rvert = 1$的增长率 | @sec:rigb-euler-poinsot |
| $T_f$ | 两次抛掷之间的时间 | @sec:rigb-quadrature |
| $\boldsymbol{\gamma}$, $l$ | 身体中的向上方向，质心的距离 | @sec:rigb-top |
| $M_3$, $M_z$, $E_*$ | 拉格朗日陀螺的常数 | @sec:rigb-top |
