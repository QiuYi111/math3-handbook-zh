---
title: 本章小结
---

- 勒让德映射把速度$v$映到余向量$p = \partial L/\partial v$（@def:hmec-legendre-map）。当$L$正则时，它是局部微分同胚；当$L$超正则时，它是微分同胚$TQ \to T^*Q$（@def:hmec-hyperregular）。自然系统有$p = Wv$，并且是超正则的（@prop:hmec-natural-legendre）。
- 严格凸且增长快于线性函数的函数，其勒让德变换的梯度求逆后就是原函数，再作一次变换回到原函数（@prop:hmec-legendre-involution）。牛顿法需要在解附近有一个区间才安全（@alg:hmec-legendre）。
- 令$H = p \cdot v - L$，拉格朗日方程变为$q' = \partial H/\partial p$和$p' = -\partial H/\partial q$（@thm:hmec-hamilton-equations）。对于自然系统，$H = T + U$。若函数$H$不含$t$，则它是常量。
- 这些方程表示$i_{X_H}\omega = dH$，其中$\omega = -d\lambda$，因此在所有自然坐标卡中形式相同（@prop:hmec-coordinates）。带面积形式的球面也是一个相空间（@prop:hmec-sphere）。
- 运动保持$\omega$和相空间体积，即使$H$依赖于$t$也是如此（@thm:hmec-liouville）。摩擦力$-cp$把体积缩小为乘以因子$e^{-nct}$（@prop:hmec-damped）。
- 一个映射保持不变的有界区域，若该映射保持体积，则区域中的状态会在每个开集中无限次回来（@thm:hmec-poincare-recurrence）。该定理不给出有用的时间。
- 电荷的正则动量为$m\mathbf{v} + e\mathbf{A}$。$\mathbf{A}$加上一个梯度后，只改变$p$，不改变运动（@prop:hmec-magnetic）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{F}L$ | 勒让德映射$TQ \to T^*Q$ | @sec:hmec-opening |
| $p = (p_i)$ | 共轭动量，一个余向量 | @sec:hmec-opening |
| $W$ | $L$对$v$的二阶导数矩阵 | @sec:hmec-opening |
| $f$, $g$ | 一个凸函数及其Legendre变换 | @sec:hmec-legendre |
| $H$ | 哈密顿函数 | @sec:hmec-equations |
| $J$ | 具有 $\mathbf{x}' = J\nabla H$ | @sec:hmec-equations |
| $\nu$, $\ell$ | 小幅摆动的角频率，以及单摆的长度 | @sec:hmec-equations |
| $\lambda$, $\omega$ | 典范一形式，以及$\omega = -d\lambda$ | @sec:hmec-symplectic |
| $X_H$ | 哈密顿向量场 | @sec:hmec-symplectic |
| $\Phi_{t,s}$, $P_{t,s}$ | 从时间$s$到时间$t$的状态映射，以及它定义的状态开集 | @sec:hmec-liouville |
| $\Phi_t$ | 流，当$H$不依赖于$t$时 | @sec:hmec-liouville |
| $\operatorname{vol}$ | 刘维尔体积 | @sec:hmec-liouville |
| $c$ | 阻尼常数 | @sec:hmec-liouville |
| $\Phi$, $V$, $K$ | 保持体积的映射；盒子、立方体或球的体积 | @sec:hmec-recurrence |
| $U_M$ | 角动量$M$对应的有效势能 | @sec:hmec-examples |
| $\mathbf{A}$, $\phi$, $e$, $\chi$ | 势能、电荷以及改变它们的函数 | @sec:hmec-examples |
