---
title: 本章小结
---

- 一个全纯约束是某个在正则值处成立的方程 $\mathbf{g}(\mathbf{x}) = \mathbf{c}$。位置构成一个流形 $Q$，广义坐标是它的坐标图（@def:lagm-configuration-space，@def:lagm-generalized-coordinates）。
- 理想约束对虚位移不做功。当$m\mathbf{x}'' - \mathbf{F}$垂直于$Q$（@thm:lagm-dalembert）时，此结论成立。乘子给出力（@prop:lagm-constraint-force）。
- 以$L = T - U$为前提，该原理变为拉格朗日方程@eq:lagm-lagrange，每种坐标对应一个方程（@prop:lagm-lagrange-equations）。
- 拉格朗日量是定义在$TQ$上的函数。这些方程在每一个坐标系中形式相同（@thm:lagm-coordinate-free）。如果$W$可逆，则它们构成$TQ$上的一个向量场（@prop:lagm-second-order-field）。
- 能量函数在$L$不依赖于$t$（@thm:lagm-energy）时为常数。对于自然系统而言，它是$T + U$。
- 转向架加入科里奥利力和离心力（@prop:lagm-rotating-frame）。环上的珠子在$\Omega^2 > g/R$时离开底部（@prop:lagm-hoop）。
- 一个项$e\,\mathbf{A} \cdot \mathbf{v}$给出磁力（@prop:lagm-lorentz）。一个项$df/dt$不产生力（@prop:lagm-gauge）。
- 能量与残差检验计算运动（@alg:lagm-double-pendulum，@alg:lagm-residual）。它们不能消除双摆的敏感依赖性。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $Q$, $q = (q^i)$ | 配置空间及其坐标 | @sec:lagm-opening |
| $\mathbf{X}$ | 坐标函数的位置 | @sec:lagm-opening |
| $\mathbf{F}$, $\mathbf{R}$ | 已知力与约束力 | @sec:lagm-dalembert |
| $T$, $U(q)$, $L$ | 动能、势能和拉格朗日量 | @sec:lagm-equations |
| $W$, $Z$ | $v$中二阶导数的矩阵，以及在$TQ$上的场 | @sec:lagm-tq |
| $E$ | 能量函数 | @sec:lagm-energy |
| $\Omega$, $\boldsymbol{\Omega}$ | 转向速率及其矢量 | @sec:lagm-rotating |
| $\mathbf{A}$, $\phi$, $e$ | 向量势、电势和电荷 | @sec:lagm-magnetic |
