---
title: 本章小结
---

- 不出现在$L$中的坐标是循环坐标，它的动量是常量（@prop:symn-cyclic）。
- 对称性是$Q$的一个微分同胚，它的切提升保持$L$不变（@def:symn-symmetry）。对称性把运动映为运动。
- 以$X$为生成元的一参数对称群给出积分$\langle\partial L/\partial v, X\rangle$（@thm:symn-noether）。
- 对李群来说，积分就是动量映射$J$的分量（@thm:symn-momentum-map）。它随群的作用而变化（@prop:symn-equivariance）。对$SO(3)$，它是$\mathbf{M}$（@prop:symn-so3）。
- $N$个具有势能的点，加上伽利略对称性，共有十个积分：$\mathbf{P}$、$\mathbf{M}$、$E$和$m\mathbf{X} - t\mathbf{P}$（@prop:symn-ten-integrals）。
- 以时间为坐标时，$-E$是$t$的动量（@prop:symn-energy）。若$L$改变$df/dt$，则积分为$I_X - f$（@prop:symn-up-to-derivative）。
- 劳斯函数$R = L - cv^1$可以消去一个循环坐标（@prop:symn-routh）。
- 若$U$是$k$次齐次函数，则长度按$c$缩放，时间按$c^{1 - k/2}$缩放（@prop:symn-similarity）。在有界运动中，$2\langle T\rangle = k\langle U\rangle$成立，其中$k \ne -2$（@prop:symn-virial）。
- 在$Q$上不存在能产生Runge-Lenz矢量（@prop:symn-not-from-space）的向量场。

## 记号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $p_i$ | 广义动量 $\partial L/\partial v^i$ | @sec:symn-opening |
| $Th$ | $h$的切提升 | @sec:symn-actions |
| $h_s$, $X$ | 一个一参数群及其生成元 | @sec:symn-actions |
| $I_X$ | $TQ$上的函数$\langle\partial L/\partial v, X\rangle$ | @sec:symn-noether |
| $\xi_Q$, $J$ | $\xi \in \mathfrak{g}$的向量场，以及动量映射 | @sec:symn-momentum-map |
| $\mathbf{P}$, $\mathbf{M}$, $\mathbf{K}$ | 动量、角动量和$m\mathbf{X} - t\mathbf{P}$ | @sec:symn-momentum-map |
| $\hat{L}$, $(w, u)$ | $Q \times \mathbb{R}$上的拉格朗日量及其速度 | @sec:symn-time |
| $c$, $\psi$, $R$ | 固定动量、解出的速度与劳斯函数 | @sec:symn-routh |
| $\langle f\rangle_\tau$, $\langle f\rangle$ | 到 $\tau$ 的平均值，及其极限 | @sec:symn-similarity |
