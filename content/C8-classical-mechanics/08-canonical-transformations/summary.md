---
title: 本章小结
---

- 标准映射保持辛形式（@def:cano-canonical-transformation）。等价地，对每个$H$，它把$X_{H \circ \Phi}$映射到$X_H$（@prop:cano-fields）。只有一个$H$还不够。
- 四项检验的结果一致：$\Phi^*\bar\omega = \omega$，所有括号都保持不变，$D^{\mathsf T}JD = J$，以及$DJD^{\mathsf T} = J$（@thm:cano-characterization，@prop:cano-linear）。
- 泊松括号是 $\{f, g\} = \omega(X_f, X_g) = X_gf$（@def:cano-poisson-bracket）。它满足雅可比恒等式（@thm:cano-jacobi-identity），并且 $[X_f, X_g] = -X_{\{f, g\}}$（@prop:cano-bracket-fields）。
- 沿运动，$f' = \partial f/\partial t + \{f, H\}$（@prop:cano-first-integral）。两个积分的泊松括号仍是积分，但它可能是已知的积分（@thm:cano-poisson-theorem）。
- $\{M_1, M_2\} = M_3$及其循环形式成立（@prop:cano-angular-brackets）。当$H < 0$时，开普勒积分$\mathbf{M}$和$\mathbf{D}$张成$\mathfrak{so}(4)$的一个副本（@prop:cano-kepler-algebra）。
- 哈密顿流与余切提升都是标准映射（@prop:cano-cotangent-lift）。提升后的对称性所对应的函数是$\langle p, \xi_Q \rangle$（@prop:cano-momentum-map）。
- 在每个点附近，每一个辛形式在某个坐标图中都是$\sum dq^i \wedge dp_i$（@thm:cano-darboux）。在平面上，一个积分给出该坐标图（@prop:cano-darboux-planar）。
- 辛欧拉法和 Störmer-Verlet 法的每一步都是标准映射（@prop:cano-euler-canonical，@prop:cano-verlet-canonical）。在我们的运行中，它们的能量误差在长时间内保持稳定，但位置的误差会增大。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Phi$, $\Phi^*\bar\omega$ | 一个标准映射，以及形式的拉回 | @sec:cano-opening |
| $J$, $P$ | 矩阵的形式，以及一个线性标准映射 | @sec:cano-opening |
| $K_a$, $L_a$ | 一脚踢出与滑移 | @sec:cano-opening |
| $\{f, g\}$ | Poisson括号 | @sec:cano-poisson |
| $\mathbf{M}$, $\mathbf{A}$, $\mathbf{D}$ | 角动量、Runge-Lenz 向量及其缩放形式 | @sec:cano-integrals |
| $D$ | 映射的偏导数矩阵 | @sec:cano-tests |
| $\hat{h}$, $M_\xi$ | 余切提升，以及动量映射的一个分量 | @sec:cano-tests |
| $S_h$ | 斯托默-弗雷特法的一步 | @sec:cano-integrators |
| $\tilde{H}$, $\tilde{H}_h$ | 修改后的哈密顿量，及其第一部分 | @sec:cano-link-c1 |
